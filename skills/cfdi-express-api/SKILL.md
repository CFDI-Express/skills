---
name: cfdi-express-api
description: >-
  Integrate the CFDI Express REST API to issue Mexican CFDI 4.0 documents from
  any system: PUE/PPD/global invoices in MXN or foreign currency (USD, EUR, …
  with TipoCambio), donation receipts (Complemento Donatarias), credit notes, egresos for public-entity aid payouts (dispersión de apoyos), payment complements (REP / Pagos 2.0), payroll receipts (nómina / Nómina 1.2), CFDI de Retenciones 2.0
  for digital platforms (plataformas tecnológicas), cancellations with SAT
  acknowledgment, issuer (RFC/CSD) management, SAT catalogs, prepaid balance
  and signed webhooks. Stripe-style conventions. Use when the user needs to
  stamp, list, fetch or cancel CFDIs (including recibos de nómina and
  constancias de retenciones), register issuers or upload CSD certificates,
  search SAT product/unit/usos/regimen/nómina/retenciones codes, preview a
  document (watermarked PDF) before stamping it, check balance and usage, or
  receive webhooks about stamped documents against api.cfdi.express.
metadata:
  short-description: Integrate the CFDI Express invoicing REST API
---

# CFDI Express API

REST API that stamps CFDI 4.0 documents against the SAT from any system that
speaks HTTPS: PUE, PPD and global invoices, credit notes, payment complements
(REP), payroll receipts (nómina), retenciones for digital platforms and
cancellations with acknowledgment. Stripe-style conventions: secret keys,
idempotency keys, cursor pagination, RFC 7807 errors, signed webhooks.

$1 MXN per stamp, prepaid balance, free unlimited sandbox.

## Authoritative sources — always fetch exact schemas, never guess

- OpenAPI spec (generate clients from it): https://api.cfdi.express/openapi.json
- Interactive docs (try endpoints live): https://api.cfdi.express/docs
- Agent-friendly reference index: https://cfdi.express/docs/api/llms.txt —
  includes a section per feature release (serie, fecha, pedimentos, foreign
  receptor, retenciones, lineDecimals, foreign currency…)
- Per-endpoint markdown: append `/llms.txt` to any guide URL,
  e.g. https://cfdi.express/docs/api/timbrar-factura/llms.txt

Read the relevant `llms.txt` page before writing code against an endpoint.
This skill is the map; those pages hold every field and SAT rule.

## Base URL and auth

- Base: `https://api.cfdi.express`, all v1 endpoints under `/v1`. HTTPS only.
- Every request: `Authorization: Bearer sk_test_...` or `sk_live_...`
- `sk_test_` stamps in the PAC sandbox for free; `sk_live_` issues real
  CFDIs. Modes never share balance, issuers or documents (`livemode` field).
- Keys are secret: server-side only, never browsers or mobile apps.
- Each account is a workspace that can have several members; an API key
  belongs to one workspace, so integrations need no extra header.
- Get keys at https://dash.cfdi.express

```bash
curl https://api.cfdi.express/v1/balance \
  -H "Authorization: Bearer sk_test_..."
```

## Core rules

- **Idempotency**: stamping/cancel endpoints require an `Idempotency-Key`
  header with a stable value per logical operation (your order id, etc.).
  Replays return the original response with `Idempotency-Replayed: true`.
  Same key + different body → `422`; concurrent same key → `409`.
- **Sync with fallback**: stamping waits for the SAT (typically a few
  seconds) and returns `201`. Under load it returns `202` with
  `status: "stamping"` — poll `GET` on the resource or use webhooks.
- **Errors**: `application/problem+json` with stable `code`:
  `validation_error` (400, includes `errors[]` with field paths and, for some
  rules, a `subcode` such as `overpay`, `fecha_out_of_range`,
  `merchant_archived`, `csd_missing`, `cancel_reps_first`),
  `unauthorized` (401), `forbidden` (403), `not_found` (404),
  `insufficient_credits` / `monthly_limit_reached` (402),
  `request_in_flight` (409), `conflict` (409; with `subcode`
  `credit_note_in_flight` or `payment_in_flight`, wait a few seconds and
  retry), `idempotency_key_reuse` / `sat_rejected` (422),
  `rate_limited` (429, honor `Retry-After`),
  `pac_unavailable` / `billing_unavailable` / `pdf_unavailable` (503, safe to
  retry with the same key), `internal_error` (500).
- **Pagination**: cursor-based. `limit` (max 100) + `starting_after=<last id>`
  while `has_more` is `true`.
- **Limits**: 300 req/min per account; 1 MB body; 1,000 concepts per invoice.
- **Signed URLs**: XML/PDF/ZIP/acknowledgment URLs expire after 15 minutes —
  refetch the resource when you need fresh ones.
- **Balance**: prepaid, in MXN centavos (`GET /v1/balance` returns
  `balanceCentavos` and `timbresRemaining`). Each stamp reserves its price and
  commits it on UUID issuance; SAT rejection or PAC failure auto-refunds.
  Cancellations also consume one stamp.

## Integration flow

1. Register an issuer: `POST /v1/merchants` (RFC, régimen fiscal, ZIP, serie)
2. Upload its CSD: `POST /v1/merchants/{id}/csd` (.cer/.key base64 + password)
3. Stamp: `POST /v1/invoices` (the tax engine computes IVA/IEPS/retentions)
4. Deliver XML/PDF via signed URLs from `GET /v1/invoices/{id}`, or receive
   them in an `invoice.stamped` webhook

## Previews — show the document before stamping it

Since v1.53.0 (invoices) and v1.54.0 (credit notes, REPs, nómina) every
stamping endpoint has a preview twin. It takes **the same body**, runs **the
same validations**, and builds the CFDI exactly as it would be stamped — but
never stamps, charges, reserves a folio or stores anything (REP previews
don't touch invoice saldos). Use it to let a person approve a document in
your app before you spend a timbre.

| Stamps | Preview (JSON) | Preview (PDF) |
|---|---|---|
| `POST /v1/invoices` | `POST /v1/invoices/preview` | `POST /v1/invoices/preview/pdf` |
| `POST /v1/credit_notes` | `POST /v1/credit_notes/preview` | `POST /v1/credit_notes/preview/pdf` |
| `POST /v1/payments` | `POST /v1/payments/preview` | `POST /v1/payments/preview/pdf` |
| `POST /v1/nominas` | `POST /v1/nominas/preview` | `POST /v1/nominas/preview/pdf` |

- **JSON preview** returns the computed totals (`subtotal`, `discount`,
  `total`; `monto` and `documents[]` with parcialidad and saldos for REPs;
  percepciones/deducciones/neto for nómina), the receiver, `cfdi` (the CFDI
  data as it would be sent to the PAC, unsealed) and `html`: the printed
  representation — same template as the stamped PDF — watermarked `PREVIEW`,
  with placeholders for the UUID, seals and QR. Render `html` in your app
  (an iframe or sandboxed container) or show your own summary.
- **PDF preview** returns the watermarked PDF (`application/pdf`,
  `Content-Disposition: attachment`). With `?delivery=url` it returns JSON
  `{ object, filename, url, expiresAt }` with a temporary link (~15 min)
  instead — useful when the client can't receive bytes.
- **No `Idempotency-Key`** and no charge: preview as often as you need.
  Previews count toward the rate limit like any request.
- A preview that passes means the stamp won't fail on CFDI Express rules; the
  SAT can still reject at stamping (`sat_rejected`).
- `folio` is **projected** (`folioIsProjected: true`) unless you send your own
  `folio`: other documents stamped first move it. REP folios are always
  assigned at stamping. `fecha` is the preview time unless the body sets one.
- REP previews use the `POST /v1/payments` body; a single invoice is one
  `documents` entry.
- Retenciones have no preview yet.

Typical flow: build the body → `POST …/preview` → show `html` (or the PDF) →
on approval send **the same body** to the stamping endpoint with your
`Idempotency-Key`.

```bash
curl -X POST https://api.cfdi.express/v1/invoices/preview/pdf \
  -H "Authorization: Bearer sk_test_..." \
  -H "Content-Type: application/json" \
  -d @invoice.json -o preview.pdf
```

## Invoices — options worth knowing

All on `POST /v1/invoices`; most also on `POST /v1/credit_notes`:

- **PUE vs PPD**: PUE needs the real `formaPago`; PPD requires `formaPago`
  `99` and leaves a `saldoPendiente` for payment complements.
- **Público en general (global)**: receiver `XAXX010101000`, name
  `PUBLICO EN GENERAL`, `usoCfdi` `S01`, `regimenFiscal` `616`, zip = the
  issuer's, plus `informacionGlobal`. `XAXX010101000` with the customer's own
  name is a nominativa invoice and takes no `informacionGlobal`.
- **Foreign receptor**: `XEXX010101000` with `receiver.residenciaFiscal`
  (c_Pais, never `MEX`) and `receiver.numRegIdTrib`; `S01`, `616`, issuer zip.
- `serie` / `folio`: per-document serie (1–25 chars, no `|`) and your own
  folio; the internal folio sequence is shared across series.
- `fecha`: back-date up to 70 hours, Mexico City local time
  `YYYY-MM-DDTHH:mm:ss`.
- `items[].pedimentos` (InformacionAduanera) and `items[].cuentasPrediales`
  (CuentaPredial, for leases).
- `lineDecimals: 6` (default `2`, since v1.44.0): concepto `ValorUnitario`,
  `Importe` and tax `Base`/`Importe` keep 6 decimals (Anexo 20 allows up to
  6); `SubTotal`, `Total` and comprobante tax totals still round to 2. Pair it
  with `pricesIncludeTax: true` to make tax-inclusive prices close exactly:
  674.00 at IVA 16% → Importe `581.034483` + IVA `92.965517`, Total `674.00`.
  With 2 decimals the same line stamps 581.03 + 92.96 = Total `673.99`, a
  centavo short of what the customer paid. It does not change the
  currency: amounts are still in `currency`, and a REP prorates the stamped
  bases, so it works with any `lineDecimals`.
- **Foreign currency** (since v1.49.0): `currency` (c_Moneda, default `MXN`)
  + `exchangeRate` (TipoCambio: MXN per 1 unit, ≤ 6 decimals). See below.
- `logoUrl`: per-document PDF logo overriding the issuer's.
- **Donatarias autorizadas** (since v1.64.0): optional `donatarias
  { noAutorizacion, fechaAutorizacion, leyenda? }` on `POST /v1/invoices`,
  its previews and the MCP `create_invoice` / `preview_invoice` stamps the
  Complemento Donatarias 1.1 (`donat:Donatarias`) for a deductible donation
  receipt.
  - `noAutorizacion`: the SAT oficio de autorización number, exactly as on
    the oficio (no `|`, ≤ 100). `fechaAutorizacion`: that oficio's (or its
    renewal's) date, `YYYY-MM-DD`. **Ask the user for both — never invent
    them.**
  - `leyenda` (optional, no `|`, ≤ 2000, not blank): omitted ⇒ the official
    SAT leyenda ("Este comprobante ampara un donativo, …"). The resource and
    previews return `donatarias` with the resolved leyenda; the PDF shows a
    Donatarias block.
  - Hard rules (else `400 validation_error` before stamping, no timbre
    spent): `metodoPago` `PUE`; every item `taxable: false` (ObjetoImp 01;
    no `ivaExempt`/`ivaRate`/`iepsRate`) and no `shipping`; `usoCfdi` `D04`
    for a persona física (13-char RFC), `G03` for a persona moral (12),
    `S01` for a global invoice or a generic RFC.
  - Recommended by the [SAT 2026 guide](https://www.sat.gob.mx/minisitio/DonatariasAutorizadas/documentos/CFDI_Donatarias2026.pdf),
    not validated: cash donation → `productCode` `84101600`, `unitCode` `M4`,
    quantity 1, description = the donation's purpose; global cash donations →
    `01010101` / `ACT`; in-kind donation → `formaPago` `12` with each good's
    own keys.
  - Income invoices only: since v1.64.1 `POST /v1/credit_notes` (and its
    previews / MCP tools) rejects `donatarias` with `400 validation_error`.
  - Cuotas de recuperación don't take the complemento: invoice them as a
    normal CFDI (IVA exento), without `donatarias`.

  ```json
  {
    "merchantId": "mer_...",
    "metodoPago": "PUE",
    "formaPago": "03",
    "usoCfdi": "D04",
    "receiver": { "rfc": "GADP801005Q25", "name": "PERLA GARNICA DUARTE", "zip": "23300", "regimenFiscal": "605" },
    "items": [{ "productCode": "84101600", "unitCode": "M4", "unit": "Valor monetario", "description": "Donativo para el cuidado del medio ambiente", "quantity": 1, "unitPrice": 6000, "taxable": false }],
    "donatarias": { "noAutorizacion": "600-01-06-00-00-2023-1234", "fechaAutorizacion": "2023-09-15" }
  }
  ```

Credit notes (`POST /v1/credit_notes`) relate to the original via
`relatedInvoiceId` (stamped here; receiver copied) or `relatedUuid` +
`receiver` (stamped elsewhere). They are invoice resources with
`kind: "credit_note"`. The one case without a related CFDI is a public
entity's aid payout (see below). Full reference:
https://cfdi.express/docs/api/crear-nota-de-credito

### Credit notes and the balance of a PPD invoice

Since v1.76.1 a stamped credit note with `tipoRelacion` `01` or `03` reduces
the `saldoPendiente` of its PPD invoice, whether the invoice was stamped here
or imported (also with `previousPayments`):

`saldoPendiente` = total − credit notes `01`/`03` in force − REPs in force,
never below 0 and whatever the order they were stamped in.

- A credit note is **not a parcialidad**: it doesn't move `numParcialidad`.
  The next REP carries the already reduced `ImpSaldoAnt`.
- Cancelling the credit note or the REP restores the balance. The part of a
  note that didn't fit is used if there is balance again: invoice 1,160, REP
  1,000, credit note 232 → balance 0; cancel the REP → balance 928.
- `07` (anticipos) never reduces it, and a credit note whose related invoice
  isn't in the account touches no balance.
- A credit note stamped here by `relatedUuid` before its invoice was imported
  is always deducted at import, even if you declare
  `previousPayments.saldoInsoluto`.
- While a REP of that invoice is still `stamping`, a `01`/`03` credit note (or
  its preview) gets `409 conflict` with `subcode: "payment_in_flight"`.
  Nothing is charged; retry once the REP is stamped or failed. The same
  `Idempotency-Key` works.

### Egreso without a related CFDI: public-entity aid payouts

Since v1.77.0 `purpose: "public_disbursement"` on `POST /v1/credit_notes`,
its previews (`/preview`, `/preview/pdf`) and the MCP `create_credit_note` /
`preview_credit_note` stamps a CFDI de Egreso (TipoDeComprobante E) with no
`CfdiRelacionados`, one per aid paid out (dispersión de recursos; SAT guide
for public entities, apéndice 5). **Only for a public entity paying out aid —
never to get around a missing related invoice on a normal credit note.**

```json
POST /v1/credit_notes
{
  "merchantId": "mer_...",
  "purpose": "public_disbursement",
  "serie": "AP",
  "folio": "1",
  "formaPago": "03",
  "usoCfdi": "S01",
  "currency": "MXN",
  "receiver": { "rfc": "XAXX010101000", "name": "BENEFICIARIO DE PRUEBA UNO", "zip": "62661", "regimenFiscal": "616" },
  "items": [{ "productCode": "93161700", "quantity": 1, "unitCode": "C62", "unit": "ACT", "noIdentificacion": "APOYO-0001", "description": "Apoyo social conforme al articulo 8 del reglamento municipal de ejemplo", "unitPrice": 1500, "taxable": false }]
}
```

The example assumes the SAT test issuer `IIA040805DZ4` registered with
régimen `603` and ZIP `62661`; `receiver.zip` must be **your** issuer's ZIP.

- **Issuer**: persona moral (12-character RFC) with `regimenFiscal` `603`,
  else `400` with `subcode: "disbursement_issuer_not_allowed"`.
- **No relation**: sending `relatedInvoiceId`, `relatedUuid` or
  `tipoRelacion` is `400` `disbursement_relation_not_allowed`.
- **`receiver` is required**: the beneficiary, with their real RFC, régimen
  and ZIP. Without an RFC: `XAXX010101000`, the beneficiary's name,
  `regimenFiscal` `616` and zip = the issuer's (CFDI40149). Bad receiver data
  is still `invalid_receiver`.
- `usoCfdi` `S01` and `currency` `MXN` (or omit both); `formaPago` = how the
  money was handed over (`02` cheque nominativo, `03` transferencia, …),
  never `99` or `30`. MetodoPago is always PUE.
- **Exactly one item**: `productCode` `93161700`, `quantity` `1`, `unitCode`
  `C62`, `unit` `ACT`, `noIdentificacion` (your id of the aid, required),
  `taxable: false` and no tax fields (`ivaRate`, `ivaExempt`, `iepsRate`,
  retentions). `description` states the aid and its legal basis; the API
  doesn't check that text. **Ask the user for the legal basis — never invent
  it.**
- Any other mismatch is `400` `disbursement_invalid_field`, with every wrong
  field in `errors[]`. Nothing is filled in or corrected for you, and these
  errors come before any balance or folio is reserved.
- The response is still `kind: "credit_note"`, with
  `purpose: "public_disbursement"` and `tipoRelacion`, `relatedUuid` and
  `relatedInvoiceId` `null`. It never changes any invoice's balance. The PDF
  is titled "Comprobante de egreso".
- If the issuer stops being `603` between the request and the stamp, the
  document ends in `stamp_failed` with `failure.code`
  `disbursement_issuer_not_allowed` and the charge is refunded.
- To correct one, cancel it with motivo `02` and stamp a new one.

Without `purpose`, credit notes work as before.

## Foreign currency (USD, EUR, …)

Since v1.49.0 an invoice can be stamped in a currency other than pesos:

```json
POST /v1/invoices
{
  "merchantId": "mer_...",
  "metodoPago": "PUE",
  "formaPago": "03",
  "usoCfdi": "G03",
  "currency": "USD",
  "exchangeRate": 18.6140,
  "receiver": { "rfc": "URE180429TM6", "name": "UNIVERSIDAD ROBOTICA ESPAÑOLA", "zip": "86991", "regimenFiscal": "601" },
  "items": [{ "productCode": "81112101", "unitCode": "E48", "description": "Servicio", "quantity": 1, "unitPrice": 116, "ivaRate": 0.16 }],
  "pricesIncludeTax": true
}
```

- `currency`: MXN, USD, EUR, CAD, GBP, CHF, AUD, NZD, CNY, HKD, SGD, SEK, NOK,
  DKK, BRL, ARS, COP, PEN or GTQ (2-decimal c_Moneda keys); anything else is
  `400`. Stamped as `Moneda`.
- `exchangeRate`: Mexican pesos per 1 unit on the document date, up to 6
  decimals; required when `currency` isn't MXN, omitted (or `1`) for MXN —
  MXN with another value is `400`. Stamped as `TipoCambio` (omitted for MXN).
  Use the Banxico FIX published in the DOF for USD, Banxico's equivalence
  table for other currencies. The SAT doesn't range-check it yet (CFDI40118
  isn't in force), so a wrong rate is stamped as sent — it's the issuer's
  responsibility; never hard-code or guess it.
- **Every amount is in `currency`**: `unitPrice`, `shipping`, `cartDiscount`
  and the resource's `subtotal`/`total`/`saldoPendiente`. Nothing is converted
  at stamping. The resource returns `currency` and `exchangeRate` (`1` for
  MXN, including documents stamped before v1.49.0); the PDF shows the rate
  and the MXN equivalent.
- Global invoices (`XAXX010101000` + `informacionGlobal`) accept any
  supported currency too.
- **Credit notes** take the related invoice's currency (`relatedInvoiceId`:
  omit `currency` or send the same one — another is `400`; `relatedUuid`:
  defaults to MXN) and their own `exchangeRate` of the credit note date.
- **REPs** are in the related invoices' currency: `monto`/`importePagado` in
  that currency, plus `exchangeRate` = TipoCambioP **of the payment date**
  (not the invoice's), required when the invoices aren't MXN. The API emits
  `EquivalenciaDR="1"` and converts the Pagos 2.0 `Totales` to MXN. Paying an
  invoice in a different currency (e.g. a USD invoice in pesos) isn't
  supported yet.
- **Behavior change in v1.49.0**: `currency`/`exchangeRate` used to be
  ignored and the CFDI stamped in MXN. They are honored now, so
  `"currency": "USD"` without `exchangeRate` returns `400` instead of
  silently stamping pesos.

## Payment complements (REP)

For PPD invoices, stamp a REP per payment received:
`POST /v1/invoices/{id}/payments` with `monto`, the real `formaPago` (not
`99`), optional `fechaPago` and, for non-MXN invoices, `exchangeRate` of the
payment date. `numParcialidad`, `saldoAnterior` and
`saldoInsoluto` are computed server-side; overpaying returns `400` with
`subcode: "overpay"`. A PPD invoice with live REPs can't be cancelled until
its REPs are (`cancel_reps_first`); cancelling a REP restores the balance.

Since v1.76.1 credit notes `01`/`03` also reduce the invoice's
`saldoPendiente` (see "Credit notes and the balance of a PPD invoice"), so
read it from `GET /v1/invoices/{id}` before computing `monto`: a REP above the
reduced balance is rejected with `overpay` before stamping, and once the
balance is 0 any REP is a `400 validation_error` without `subcode`. While a
`01`/`03` credit note of the invoice is still `stamping`, both REP endpoints
and the REP previews return `409 conflict` with
`subcode: "credit_note_in_flight"`. Nothing is charged; retry with the same
`Idempotency-Key` once the note is stamped or failed.

**One payment settling several invoices** → one REP, not one per invoice:
`POST /v1/payments` stamps a single CFDI with one DoctoRelacionado per invoice.
The invoices must share issuer, receiver RFC and currency; `monto` is optional
and, if sent, must equal the sum of `importePagado`. Each invoice gets its own
`numParcialidad` and saldos (returned in `documents[]`).

```json
POST /v1/payments
{
  "formaPago": "03",
  "fechaPago": "2026-10-30T12:00:00",
  "monto": 5.80,
  "documents": [
    { "invoiceId": "inv_A", "importePagado": 2.32 },
    { "invoiceId": "inv_B", "importePagado": 2.32 },
    { "invoiceId": "inv_C", "importePagado": 1.16 }
  ]
}
```

`GET /v1/payments?invoiceId=` finds every REP relating an invoice, and
cancelling the REP restores each invoice's balance.

## Payroll (nómina)

`POST /v1/nominas` stamps one recibo de nómina (CFDI N + complemento Nómina
1.2) per employee and pay period — send `employee`, `percepciones`,
`deducciones` (ISR = tipo 002), `otrosPagos` (subsidio al empleo = tipo 002)
and the API derives every SAT total; claves come from
`GET /v1/catalogs/nomina/{catalog}`. Never invent registro patronal, NSS or
ISR amounts.

## Retenciones (digital platforms)

`POST /v1/retenciones` stamps a CFDI de Retenciones 2.0 with the complemento
Servicios de Plataformas Tecnológicas: one constancia per provider per month
(`merchantId`, `ejercicio`, `mes`, `tipoServicio`, `receiver`, `servicios[]`
with `fecha`, `formaPago`, `precioSinIva`, `comision`). The API derives IVA,
ISR and IVA retenido from the service type, year and provider; look up
`tipoServicio` in `GET /v1/catalogs/retenciones/tipo-servicio` — never guess
it. Guide: https://cfdi.express/docs/api/timbrar-retencion/llms.txt

## Webhooks

Register an endpoint with `POST /v1/webhook_endpoints` (`url` + event types;
catalog at `GET /v1/webhook_event_types`). Events:
`{invoice,payment,nomina,retencion}.{stamped,stamp_failed,cancelled}` — credit
notes arrive as `invoice.*`. `data.object` is the same resource the `GET`
endpoint returns, with file URLs presigned per delivery attempt.

- Verify `CFDI-Signature: t=<unix>,v1=<hex>[,v1=<hex>]`:
  `hex(HMAC_SHA256(secret, "{t}.{raw body}"))` over the raw request bytes
  (re-serialized JSON won't match). Accept if any `v1` matches (two during a
  secret rotation) and reject `t` older than 5 minutes.
- Answer `2xx` within 10 seconds (redirects count as failures); do the work
  after responding.
- Dedupe on the `CFDI-Delivery` header or the event `id`; events can arrive
  out of order (compare `created`). Failed deliveries retry for ~46 hours.
- Delivery log and replays: `GET /v1/webhook_endpoints/{id}/deliveries`,
  `POST /v1/webhook_deliveries/{id}/retry`, `POST /v1/webhook_endpoints/{id}/test`.

## Endpoints

| Resource | Endpoints |
|---|---|
| Previews | `POST /v1/{invoices,credit_notes,payments,nominas}/preview` · `POST /v1/{invoices,credit_notes,payments,nominas}/preview/pdf` (`?delivery=file\|url`) |
| Invoices | `POST /v1/invoices` · `GET /v1/invoices` · `GET /v1/invoices/{id}` · `POST /v1/invoices/{id}/cancel` |
| Credit notes | `POST /v1/credit_notes` (read, list and cancel through the invoice endpoints) |
| Payments (REP) | `POST /v1/invoices/{id}/payments` · `POST /v1/payments` (several invoices) · `GET /v1/payments` · `GET /v1/payments/{id}` · `POST /v1/payments/{id}/cancel` |
| Nómina (payroll) | `POST /v1/nominas` · `GET /v1/nominas` (filters `employeeRfc`, `fechaPagoFrom/To`) · `GET /v1/nominas/{id}` · `POST /v1/nominas/{id}/cancel` |
| Retenciones | `POST /v1/retenciones` · `GET /v1/retenciones` (filters `receiverRfc`, `ejercicio`, `mes`) · `GET /v1/retenciones/{id}` · `POST /v1/retenciones/{id}/cancel` |
| Issuers | `GET/POST /v1/merchants` · `GET/PATCH/DELETE /v1/merchants/{id}` · `POST /v1/merchants/{id}/archive` · `POST /v1/merchants/{id}/unarchive` · `POST/PUT/GET/DELETE /v1/merchants/{id}/csd` · `PUT/DELETE /v1/merchants/{id}/logo` |
| SAT catalogs | `GET /v1/catalogs/{products,units,usos-cfdi,regimenes,formas-pago}` · `GET /v1/catalogs/nomina/{catalog}` · `GET /v1/catalogs/retenciones/{tipo-servicio,subtipo-servicio,forma-pago-servicio,periodicidad,tipo-pago-retencion,entidad-federativa}` |
| Webhooks | `GET /v1/webhook_event_types` · `GET/POST /v1/webhook_endpoints` · `GET/PATCH/DELETE /v1/webhook_endpoints/{id}` · `POST /v1/webhook_endpoints/{id}/rotate_secret` · `POST /v1/webhook_endpoints/{id}/test` · `GET /v1/webhook_endpoints/{id}/deliveries` · `GET /v1/webhook_deliveries/{id}` · `POST /v1/webhook_deliveries/{id}/retry` |
| Balance & billing | `GET /v1/balance` · `POST /v1/billing/checkout_sessions` · `POST /v1/billing/portal_sessions` · `GET /v1/billing/usage` · `GET /v1/billing/transactions` |
| Meta | `GET /health` · `GET /ready` |

Archived issuers are hidden from `GET /v1/merchants` by default and can't
stamp (`merchant_archived`) until unarchived. Cancellation motivo `01`
requires `folioSustitucion` (the replacing UUID).

Guide for each endpoint: https://cfdi.express/docs/api (append `/llms.txt` for markdown).

## Alternative for AI agents: MCP

Instead of raw REST, agents can connect to the MCP server at
`https://api.cfdi.express/mcp` (sandbox: `/mcp/test`): 26 tools covering
invoices, credit notes, REPs, nómina, retenciones, cancellations, queries,
catalogs and balance, plus report prompts (`cierre_de_mes`,
`cuentas_por_cobrar`). Auth via API key or OAuth 2.1; each OAuth connection
is bound to one workspace. Guide: https://cfdi.express/docs/api/mcp

`preview_invoice`, `preview_credit_note`, `preview_payment` and
`preview_nomina` take the `create_*` arguments and, in hosts that support MCP
Apps (Claude, ChatGPT), render the watermarked document in the chat with
**Autorizar y timbrar**, **Descargar PDF** and **Pedir cambios**. The button
stamps with the preview's `idempotency_key`; when the user approves in the
chat instead, call `create_*` with the same arguments plus that key, so the
document is stamped once.
