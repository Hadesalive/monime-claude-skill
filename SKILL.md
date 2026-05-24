---
name: monime-integration
description: Integrate Monime (Sierra Leone payments — mobile money, card, bank) into a Node/Next.js application. Covers hosted Checkout Sessions, HMAC-SHA256 webhook verification, event handling, intent matching, and production gotchas. Use when wiring up Monime payments for the first time, debugging webhook 401s, or extending an existing Monime integration.
---

# Monime payment integration

A production playbook for integrating Monime — Sierra Leone payments (mobile money, card, bank) — into a Node.js or Next.js application.

**Official docs:** https://docs.monime.io
**Webhook signing reference:** https://docs.monime.io/guide/webhook/hmac-verification
**API host:** `https://api.monime.io`
**Pinned API version:** `caph.2025-08-23`

---

## 0. Critical gotchas (read first)

A few details that aren't immediately obvious from the API responses. Each of these is the kind of thing that costs an afternoon if you miss it.

1. **Webhook signed payload uses `_` (underscore), NOT `.` (period).** Stripe and many providers use a period — Monime uses an underscore. The signed string is `${t}_${rawBody}`, not `${t}.${rawBody}`. The HMAC docs page has a `<Warning>` callout about this for good reason.
2. **Token environment is determined by token prefix.** `mon_test_*` for test mode, `mon_*` for live mode. Test-mode tokens currently 401 on `/v1/*` endpoints in some setups — verify with Monime support if you see "authenticates at `/` but 401s on `/v1/*`."
3. **Tokens are scoped per-action.** A token may have `POST /v1/checkout-sessions` permission but not `GET /v1/checkout-sessions`. If reads fail while writes succeed, regenerate with broader scopes.
4. **Space IDs may have a `.test` suffix** (`spc-xxxxx.test`) for test-mode spaces. Use the exact value from the dashboard — don't normalize.
5. **A scope failure returns 401 `not_authenticated`** — same code/reason as a bad token. To disambiguate, hit the root: `GET /` returns `{"isAuthenticated": true}` if the token itself is valid.
6. **Webhooks don't follow HTTP redirects.** If your domain canonical-redirects (apex → www or vice versa), register the canonical URL with Monime. A 307 response = the webhook is silently dropped after retries.
7. **External-URL `redirect()` from Next.js Server Actions inside `startTransition` doesn't navigate.** The action runs, side effects happen, but the browser stays put. Return the URL to the client and use `window.location.href` instead.

---

## 1. Environment variables

```env
PAYMENT_PROVIDER=monime
MONIME_ACCESS_TOKEN=mon_xxxxxxxxxxxx     # mon_test_* for test, mon_* for live
MONIME_SPACE_ID=spc-xxxxxxxxxxxx         # may include `.test` suffix
MONIME_FINANCIAL_ACCOUNT_ID=fac-xxxxxx   # optional; defaults to main FA
MONIME_WEBHOOK_SECRET_CURRENT=...        # 32–100 chars, from webhook dashboard
MONIME_WEBHOOK_SECRET_PREVIOUS=          # empty unless mid-rotation
APP_URL=https://www.yourdomain.com       # canonical URL for success/cancel redirects
```

The webhook secret comes from the webhook configuration page — not your API key. They're different credentials.

---

## 2. Required HTTP headers (every API call)

```
Authorization: Bearer <MONIME_ACCESS_TOKEN>
Monime-Space-Id: <MONIME_SPACE_ID>
Monime-Version: caph.2025-08-23
Content-Type: application/json        # for POST/PATCH
Idempotency-Key: <stable-key>         # REQUIRED on POST /v1/checkout-sessions
```

`Idempotency-Key` must be ≤64 characters. A SHA-256 of `${intentId}:${endpoint}` truncated to 64 hex characters works well — deterministic, unique per intent, easy to regenerate on retry.

---

## 3. Auth smoke test (run this FIRST when integrating)

```bash
curl -i 'https://api.monime.io/v1/financial-accounts?limit=1' \
  -H "Authorization: Bearer $MONIME_ACCESS_TOKEN" \
  -H "Monime-Space-Id: $MONIME_SPACE_ID" \
  -H "Monime-Version: caph.2025-08-23"
```

Outcomes:

- **200 with FA list** — token, space, and scopes all good.
- **200 with empty list** — space has no financial account. Create one in the dashboard first.
- **401 `not_authenticated`** — token is bad, OR token works but lacks the read scope. Disambiguate:
  ```bash
  curl 'https://api.monime.io/' -H "Authorization: Bearer $MONIME_ACCESS_TOKEN"
  ```
  If that returns `{"isAuthenticated": true}`, the token itself is valid → it's a scope problem. Get a token with broader scopes from the dashboard.
- **400 `invalid_request` "Space-Id header must be included"** — the `Monime-Space-Id` value is malformed (e.g. wrong `.test` presence). Confirm with the dashboard.

---

## 4. Create a checkout session

```bash
curl -i 'https://api.monime.io/v1/checkout-sessions' \
  -X POST \
  -H "Authorization: Bearer $MONIME_ACCESS_TOKEN" \
  -H "Monime-Space-Id: $MONIME_SPACE_ID" \
  -H "Monime-Version: caph.2025-08-23" \
  -H "Idempotency-Key: $(openssl rand -hex 32)" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Order #123",
    "successUrl": "https://www.yourdomain.com/checkout/success?intent=abc",
    "cancelUrl":  "https://www.yourdomain.com/checkout/cancelled?intent=abc",
    "reference":     "your-order-id-uuid",
    "callbackState": "your-intent-uuid",
    "financialAccountId": "fac-xxx",
    "lineItems": [
      {
        "type": "custom",
        "name": "Order item",
        "quantity": 1,
        "price": { "currency": "SLE", "value": 100 }
      }
    ],
    "metadata": {
      "intent_id":  "your-intent-uuid",
      "order_id":   "your-order-id"
    }
  }'
```

Successful response:
```json
{
  "success": true,
  "result": {
    "id": "scs-xxxxxxxxxxxx",
    "status": "pending",
    "redirectUrl": "https://checkout.monime.io/scs-xxxxxxxxxxxx",
    "expireTime": "...",
    "createTime": "..."
  }
}
```

Send the customer to `result.redirectUrl`. Store `result.id` (the `scs-…` checkout session id) on your payment intent so the webhook handler can match by `provider_intent_id`.

**Currency:** Only `SLE` is supported. Amounts are in **minor units** (cents). `100` = SLE 1.00.

**Round-trip your intent id** through `callbackState` AND `metadata.intent_id`. Webhook events carry these back; some channels (notably mobile money) reproduce metadata at `data.channel.metadata` rather than `data.metadata`, so checking both paths makes matching robust.

---

## 5. Webhook HMAC verification

**Header format:** `Monime-Signature: t=<unix-seconds>,v1=<base64-32-bytes>`

**Verification formula:**
```
signed_payload = `${t}_${rawBody}`    // UNDERSCORE separator. Not period.
v1 = base64( HMAC-SHA256(secret_utf8, signed_payload_utf8) )
```

**Replay window:** reject if `(now - t) > 300` OR `(t - now) > 60`.

### Reference implementation (TypeScript / Node)

```ts
import { createHmac, timingSafeEqual } from "node:crypto";

const MAX_AGE_SECONDS = 300;
const MAX_FUTURE_SECONDS = 60;

export function verifyMonimeWebhook(
  rawBody: string,
  signature: string | null,
): boolean {
  if (!signature) return false;

  const { t, v1 } = parseSignatureHeader(signature);
  if (!t || !v1) return false;

  const tNum = Number(t);
  if (!Number.isFinite(tNum)) return false;
  const now = Math.floor(Date.now() / 1000);
  if (now - tNum > MAX_AGE_SECONDS) return false;
  if (tNum - now > MAX_FUTURE_SECONDS) return false;

  const current  = process.env.MONIME_WEBHOOK_SECRET_CURRENT;
  const previous = process.env.MONIME_WEBHOOK_SECRET_PREVIOUS;
  if (!current && !previous) return false;

  let sigBuf: Buffer;
  try { sigBuf = Buffer.from(v1, "base64"); } catch { return false; }

  const signedPayload = `${t}_${rawBody}`;       // ← UNDERSCORE
  for (const secret of [current, previous]) {
    if (!secret) continue;
    const expected = createHmac("sha256", secret).update(signedPayload).digest();
    if (expected.length !== sigBuf.length) continue;
    try { if (timingSafeEqual(expected, sigBuf)) return true; } catch {}
  }
  return false;
}

function parseSignatureHeader(header: string) {
  const out: { t?: string; v1?: string } = {};
  for (const part of header.split(",")) {
    const eq = part.indexOf("=");
    if (eq === -1) continue;
    const key = part.slice(0, eq).trim();
    const value = part.slice(eq + 1).trim();
    if (key === "t")  out.t  = value;
    if (key === "v1") out.v1 = value;
  }
  return out;
}
```

### CRITICAL: read raw body BEFORE any JSON parsing

If your framework auto-parses (`express.json()`, Next.js default body parser, etc.), the bytes get re-serialized and the signature won't match. Use:
- Express: `express.raw({ type: 'application/json' })`
- Next.js App Router route handler: `await req.text()` (gives you raw bytes)
- Next.js Pages API: `export const config = { api: { bodyParser: false } }` + manual read

### Header name caveat

Node's `Headers` interface lowercases keys. `req.headers.get('monime-signature')` works. Don't search with case-sensitive equality.

### Two-key rotation window

When rotating the webhook secret:
1. Create a NEW webhook with a new secret. Put the new secret in `MONIME_WEBHOOK_SECRET_CURRENT`, old in `_PREVIOUS`.
2. Deploy. Verifier tries CURRENT first, falls back to PREVIOUS.
3. Wait ~24 hours for in-flight retries signed with the old secret to drain.
4. Clear `_PREVIOUS`. Disable or delete the old webhook in the dashboard.

---

## 6. Event taxonomy (what Monime sends, what to act on)

| Event name | Action |
|---|---|
| `payment.completed` | ✅ Flip intent to `succeeded`. Has full `data.amount` etc. |
| `payment.processing_completed` | ✅ Same as `payment.completed` — Monime fires either depending on the rail. Treat both as completion. |
| `payment.created` | Informational — pending state. Ignore. |
| `payment.processing_started` | Informational. Ignore. |
| `checkout_session.completed` | Same state transition as `payment.completed`, but data shape differs (no top-level `amount` — it's nested in `lineItems[].price`). Easier to act on the `payment.*` completion events instead. |
| `checkout_session.expired` | Customer abandoned. Optionally mark intent as `failed/timeout`; otherwise let your reconciliation cron handle it. |
| `financial_transaction.created` | Ledger entry. Metadata you set on the payment lives at `data.ownershipGraph.owner.metadata`, not `data.metadata`. Ignore unless you need ledger reconciliation. |

**Rule of thumb:** subscribe to ALL events when configuring the webhook (no downside — extras are dropped), but only ACT on `payment.completed` + `payment.processing_completed`.

---

## 7. Matching the webhook event back to your intent

Three strategies, in order:

```ts
// Strategy 1: explicit intent_id from metadata you set on checkout creation
const dataMeta    = (data.metadata ?? {}) as Record<string, unknown>;
const channelMeta = ((data.channel as any)?.metadata ?? {}) as Record<string, unknown>;
for (const id of [dataMeta.intent_id, channelMeta.intent_id]) {
  if (typeof id === "string" && id.length > 0) {
    // SELECT FROM payment_intents WHERE id = $1
  }
}

// Strategy 2: checkout_session events — the object IS the scs-id
if (evt.object.type === "checkout_session") {
  // SELECT FROM payment_intents WHERE provider_intent_id = evt.object.id
}

// Strategy 3: ownership graph walk (for payment & financial_transaction events)
let node = data.ownershipGraph?.owner;
for (let depth = 0; node && depth < 5; depth++) {
  if (node.type === "checkout_session" && typeof node.id === "string") {
    // SELECT FROM payment_intents WHERE provider_intent_id = node.id
  }
  node = node.owner;
}
```

Walk to depth 5 — `financial_transaction` events chain through `payment → checkout_session` via nested `ownershipGraph.owner.owner...`.

---

## 8. Webhook handler skeleton (Next.js App Router)

```ts
export async function POST(req: Request) {
  // 1. Raw body BEFORE parsing
  const rawBody = await req.text();
  const signature = req.headers.get("monime-signature");

  // 2. Verify HMAC (return 401 with NO db writes if bad)
  if (!verifyMonimeWebhook(rawBody, signature)) {
    return new Response("invalid signature", { status: 401 });
  }

  // 3. Parse + validate envelope
  const evt = JSON.parse(rawBody);

  // 4. Idempotency: INSERT ON CONFLICT DO NOTHING on event.id
  const inserted = await upsertWebhook({
    provider_event_id: evt.event.id,
    event_type: evt.event.name,
    payload: evt,
    processing_status: "received",
  });
  if (!inserted) return new Response("ok (duplicate)", { status: 200 });

  // 5. Skip non-completion events early
  const COMPLETION = new Set(["payment.completed", "payment.processing_completed"]);
  if (!COMPLETION.has(evt.event.name)) {
    await markIgnored(inserted.id);
    return new Response("ok (non-completion)", { status: 200 });
  }

  // 6. Match intent (3 strategies above)
  const intent = await matchIntent(evt);
  if (!intent) {
    await markIgnored(inserted.id);
    return new Response("ok (no intent match)", { status: 200 });
  }

  // 7. Verify amount + currency match what we expected
  if (evt.data.amount.value !== intent.amount_cents ||
      evt.data.amount.currency !== intent.currency) {
    await markFailed(inserted.id, "AMOUNT_MISMATCH");
    return new Response("amount mismatch", { status: 500 });
  }

  // 8. Status-guarded UPDATE to prevent race with timeout sweeps
  await db.update("payment_intents", {
    where: { id: intent.id, status: { in: ["created", "processing"] } },
    set:   { status: "succeeded" },
  });

  // 9. Propagate to parent (invoice, order, etc.)
  await markParentPaid(intent);

  // 10. Queue receipt email, mark webhook processed, revalidate paths
  await markProcessed(inserted.id);
  return new Response("ok", { status: 200 });
}
```

---

## 9. Domain / URL gotchas

- **Canonical domain matters.** Most hosting platforms redirect apex → www (or vice versa). Whichever side is canonical is where the webhook MUST point. The 307 redirect IS the failure mode — webhook clients don't follow it.
- **Verify reachability before registering:**
  ```bash
  curl -i -X POST https://www.yourdomain.com/api/webhooks/monime -d '{}'
  # Expect: 401 "invalid signature"  (NOT 307, 404, or DNS error)
  ```
- **Webhook subscription is via Monime dashboard.** Pick the API Release that includes `caph.2025-08-23`. Subscribe to all events.

---

## 10. Next.js Server Action redirect pattern

External-URL `redirect()` calls from Server Actions invoked via `startTransition` + `await` get silently swallowed. Pattern that works:

```ts
// In the server action — return the URL, don't redirect():
return { ok: true, data: { redirectUrl: monimeRedirectUrl } };
```

```tsx
// In the client form handler:
startTransition(async () => {
  const result = await submitDonation(formData);
  if (result?.ok && result.data.redirectUrl) {
    window.location.href = result.data.redirectUrl;
    return;
  }
  // ... error handling ...
});
```

For INTERNAL redirects (your own success/cancel pages), `redirect()` from the action works fine.

For `<form action={serverAction}>` direct submission (no `startTransition` wrapper), `redirect()` to external URLs also works fine — but you lose client-side state management.

---

## 11. Diagnostic logging recipe

If a webhook returns 401 and you can't tell why, drop this into the handler temporarily:

```ts
const headerDump: Record<string, string> = {};
req.headers.forEach((v, k) => { headerDump[k] = v; });
console.warn({
  tag: "monime_webhook_diag",
  headers: headerDump,
  body_b64: Buffer.from(rawBody, "utf8").toString("base64"),
  body_length: rawBody.length,
  body_byte_length: Buffer.byteLength(rawBody, "utf8"),
  signature_header_value: signature,
});
```

Trigger one webhook, pull logs (e.g. `npx vercel logs --json`), decode the body_b64, and feed `(secret, t, body, expected_v1)` into a local Node script that recomputes the HMAC. If your local computation matches → handler bug. Doesn't match → secret mismatch between dashboard and env.

---

## 12. Database schema sketch

Minimal tables needed:

```sql
CREATE TABLE payment_intents (
  id                  uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  amount_cents        bigint NOT NULL,
  currency            text NOT NULL DEFAULT 'SLE',
  provider            text NOT NULL,                  -- 'monime', 'stub', etc.
  provider_intent_id  text,                            -- the scs- checkout session id
  status              text NOT NULL CHECK (status IN ('created','processing','succeeded','failed','cancelled')),
  metadata            jsonb DEFAULT '{}'::jsonb,
  order_id            uuid REFERENCES orders(id),     -- adapt to your domain
  created_at          timestamptz DEFAULT now(),
  updated_at          timestamptz DEFAULT now()
);

CREATE TABLE payment_webhooks (
  id                  uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  provider            text NOT NULL,
  provider_event_id   text NOT NULL UNIQUE,           -- evt.event.id — the dedup anchor
  event_type          text NOT NULL,
  payload             jsonb NOT NULL,
  intent_id           uuid REFERENCES payment_intents(id) ON DELETE SET NULL,
  processing_status   text NOT NULL CHECK (processing_status IN ('received','processed','ignored','failed')),
  processed_at        timestamptz,
  created_at          timestamptz DEFAULT now()
);
```

The `UNIQUE` on `provider_event_id` is your idempotency anchor for webhook retries. `INSERT ... ON CONFLICT (provider_event_id) DO NOTHING RETURNING id` — if nothing returned, you've already processed this event.

---

## 13. Refund flow

As of `caph.2025-08-23`, refunds are not exposed via API and no webhook fires for them. Pattern:
1. Admin issues the refund in the Monime dashboard.
2. Admin records it in your admin UI: refund id (optional), amount, reason, refunded_at.
3. Reporting subtracts recorded refunds from net totals.

Plan for manual reconciliation here. Verify the current state with Monime support when integrating.

---

## 14. Implementation notes & assumptions

These are details the integrator should confirm with Monime support if they aren't documented:

- Idempotency-Key TTL window for `POST /v1/checkout-sessions`
- Token scope catalogue — which scopes are needed for which endpoints
- Webhook signing scheme for `checkout_session.completed` events (presumed identical to `payment.*`)
- Whether refund or dispute events ever fire on webhooks
- Sandbox/test-mode behavior for end-to-end testing

---

## 15. Integration checklist

- [ ] Token + space id + financial account id obtained from Monime
- [ ] Auth probe (`GET /v1/financial-accounts?limit=1`) returns 200
- [ ] Webhook created in dashboard, HMAC S256 selected, subscribed to all events
- [ ] Webhook URL points to canonical domain (www. or apex — whichever your platform redirects TO)
- [ ] `MONIME_WEBHOOK_SECRET_CURRENT` set in env, deployment refreshed
- [ ] Raw request body preserved before any parsing middleware
- [ ] Verifier uses **underscore** separator and **base64** encoding
- [ ] Replay window: 300s past + 60s future
- [ ] Timing-safe comparison of signature bytes
- [ ] Idempotency: webhook handler dedups on `event.id` via UNIQUE constraint
- [ ] Amount + currency double-check before flipping intent status
- [ ] Status-guarded UPDATE (`WHERE status IN ('created','processing')`)
- [ ] Server actions: external redirects return URL to client; internal redirects use `redirect()`
- [ ] Live-mode aware: smoke tests don't accidentally move real money beyond minimum SLE
