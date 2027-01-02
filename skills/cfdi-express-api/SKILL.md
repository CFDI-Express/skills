---
name: cfdi-express-api
description: >-
  Integrate the CFDI Express REST API to issue Mexican CFDI 4.0 documents from
  any system: PUE/PPD/global invoices in MXN or foreign currency (USD, EUR, …
  with TipoCambio), donation receipts (Complemento Donatarias), credit notes, egresos for public-entity aid payouts (dispersión de apoyos), payment complements (REP / Pagos 2.0), payroll receipts (nómina / Nómina 1.2), CFDI de Retenciones 2.0
  for digital platforms (plataformas tecnológicas), cancellations with SAT
  acknowledgment, issuer (RFC/CSD) and branch (sucursal) management, SAT catalogs, prepaid balance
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

One RFC that issues from several stores or offices is still **one** issuer:
add a branch per place instead of registering the RFC again (see "Branches").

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
  assigned at stamping.
- `fecha` comes back in the local time of the lugar de expedición: the body's
  `fecha` converted from Mexico City time (invoices, credit notes and, since
  v1.79.0, nómina), or the preview time minus 5 minutes. REPs take no `fecha`.
- Invoice, credit note and REP previews take `branch` and return `branchId`,
  `lugarExpedicion` and `noCertificado`, like the stamped document.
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
- `branch` (since v1.78.0): the branch that issues it. With `branch`, "the
  issuer's zip" for a generic RFC means that branch's `zip`. See "Branches".
- **Foreign receptor**: `XEXX010101000` with `receiver.residenciaFiscal`
  (c_Pais, never `MEX`) and `receiver.numRegIdTrib`; `S01`, `616`, issuer zip.
- `serie` / `folio`: per-document serie (1–25 chars, no `|`) and your own
  folio; the internal folio sequence is shared across series.
- `fecha`: back-date up to 70 hours, Mexico City local time
  `YYYY-MM-DDTHH:mm:ss`. Nómina takes it too (see "Payroll").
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
régimen `603` and ZIP `62661`; `receiver.zip` must be **your** issuer's ZIP
(the branch's, if you send `branch`).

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

## Branches (sucursales): one RFC, several places of issue

Since v1.78.0 an issuer can have several branches, each with its own CP
(stamped as `LugarExpedicion`), an optional serie and an optional CSD. It is
for restaurants, franchises and chains that invoice from many locations under
a single RFC: each CFDI carries the CP of the store that issued it, without
registering the RFC more than once. No cost, no limit, no special plan.

**Optional**: every issuer has a default branch (the first one is named
"Principal"), used whenever a request has no `branch`. An issuer that doesn't
use branches stamps exactly as before. The issuer resource returns its id in
`defaultBranchId`.

Create a branch, then send its id as `branch`:

```json
POST /v1/merchants/{id}/branches
{ "name": "Tijuana Centro", "zip": "22000", "serie": "TIJ" }
```

```json
{
  "id": "br_tijuana",
  "object": "branch",
  "livemode": false,
  "merchantId": "mer_...",
  "name": "Tijuana Centro",
  "zip": "22000",
  "serie": "TIJ",
  "isDefault": false,
  "csd": null,
  "usesIssuerCsd": true,
  "createdAt": "2027-01-04T17:30:00.000Z"
}
```

```json
POST /v1/invoices
{
  "merchantId": "mer_...",
  "branch": "br_tijuana",
  "metodoPago": "PUE",
  "formaPago": "03",
  "usoCfdi": "G03",
  "receiver": { "rfc": "URE180429TM6", "name": "UNIVERSIDAD ROBOTICA ESPAÑOLA", "zip": "86991", "regimenFiscal": "601" },
  "items": [{ "productCode": "90101501", "unitCode": "E48", "description": "Consumo de alimentos", "quantity": 1, "unitPrice": 1000, "ivaRate": 0.16 }]
}
```

The invoice (excerpt; ids and certificate number are made up):

```json
{
  "id": "inv_A",
  "object": "invoice",
  "status": "stamped",
  "serie": "TIJ",
  "folio": 128,
  "fecha": "2027-01-04T09:40:00",
  "total": 1160,
  "merchantId": "mer_...",
  "branchId": "br_tijuana",
  "lugarExpedicion": "22000",
  "noCertificado": "30001000000500000000"
}
```

Which branch issues each document:

| Document | `branch` | Without it |
|---|---|---|
| `POST /v1/invoices` (also global) and previews | optional | the default branch |
| `POST /v1/credit_notes` and previews | optional | the related invoice's branch |
| `POST /v1/invoices/{id}/payments`, `POST /v1/payments` and previews | optional | the invoice's branch; with several invoices, the first one's |
| `POST /v1/receivers/validate` | optional | the default branch |
| Nómina, retenciones | not accepted (ignored if sent) | always the default branch |

A credit note or REP falls back to the default branch when that invoice was
imported, isn't in the account, or its branch was deleted.

- **Comes from the branch**: `LugarExpedicion`, the time zone `Fecha` is
  written in, the CSD, the serie of invoices and globals, and the receiver CP
  that generic RFCs must carry. When the API copies a generic receiver from
  the related invoice (credit notes, REPs) it sets that CP itself.
- **Serie and folio**: a document's own `serie` wins, then the branch's, then
  the issuer's. The internal folio is **one sequence per issuer**, so a
  branch's folios aren't consecutive; send your own `folio` if you need that.
  Credit notes and REPs keep `NC` and `CP`.
- **Responses**: documents and previews return `branchId`, `lugarExpedicion`
  and `noCertificado` (`null` on imported documents and on those from before
  v1.78.0).
- **Default branch**: it mirrors the issuer. Its `zip` and CSD are the
  issuer's, whichever endpoint changes them, and `/v1/merchants/{id}/csd`
  works as always. `PATCH …/branches/{branchId}` with `{ "isDefault": true }`
  moves the default, and with it what nómina, retenciones and every request
  without `branch` stamp: confirm with the user first.
- Changing a branch never alters documents already accepted. `DELETE` is a
  soft delete: its documents stay, its own CSD is removed.

CSD rules (`/v1/merchants/{id}/branches/{branchId}/csd`; same body,
validations and errors as `/v1/merchants/{id}/csd`):

- A branch without its own CSD stamps with the issuer's (`usesIssuerCsd:
  true`). Nothing to upload.
- The issuer needs its CSD before another branch can upload one (else
  `csd_missing`), because cancellations are always signed with the issuer's.
- Only the default branch's CSD is registered with the PAC. With another
  branch's own CSD, CFDI Express seals the CFDI and the PAC only certifies it,
  so that CSD returns `registeredWithPac: false`. That is expected.

| `subcode` | HTTP | When |
|---|---|---|
| `branch_not_found` | 404 | It doesn't exist, was deleted or belongs to another issuer |
| `branch_zip_invalid` | 400 | The CP isn't in the SAT's c_CodigoPostal |
| `branch_csd_missing` | 400 | Neither the branch nor the issuer has a CSD |
| `csd_missing` | 400 | The default branch has no CSD, or you uploaded another branch's before the issuer's |
| `csd_expired` | 400 | The CSD has expired, including when making default a branch whose own CSD expired |
| `branch_is_default` | 400 | Deleting the default branch; make another one the default first |
| `documents_in_flight` | 400 | Deleting a branch, or its CSD, while it has documents `stamping` |

If a branch's stored CSD can't be used to seal, the document ends in
`stamp_failed` with `failure.code` `branch_csd_unusable` and the timbre is
refunded; upload that CSD again. A `409 conflict` on `PATCH` means another
request changed the default: read the branches again and retry.

Guides: https://cfdi.express/docs/api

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

### `fecha`: payroll paid one day, stamped the next

Since v1.79.0 `POST /v1/nominas`, `/v1/nominas/preview` and
`/v1/nominas/preview/pdf` take an optional `fecha`, the emission date of the
CFDI, with the same rules as `POST /v1/invoices`. It is for payroll paid one
day and stamped the next: paid on December 31 and stamped on January 1, the
receipt can still be issued on December 31, which is the date accountants
search by in the SAT portal.

| Field | What it is | Where it goes |
|---|---|---|
| `fecha` (`YYYY-MM-DDTHH:mm:ss`, optional) | When the CFDI is issued | `Comprobante.Fecha` |
| `fechaPago` (`YYYY-MM-DD`, required) | The day the employee was paid | `FechaPago`, inside the complemento Nómina |

Neither one changes the other. Don't infer one from the other; ask the user.

```json
POST /v1/nominas
{
  "merchantId": "mer_...",
  "fecha": "2026-12-31T18:00:00",
  "fechaPago": "2026-12-31",
  "fechaInicialPago": "2026-12-16",
  "fechaFinalPago": "2026-12-31",
  "numDiasPagados": 15,
  "registroPatronal": "B5510768108",
  "employee": {
    "rfc": "XOJI740919U48", "name": "INGRID XODAR JIMENEZ", "zip": "76028", "curp": "XEXX010101HNEXXXA4",
    "numSeguridadSocial": "12345678901", "fechaInicioRelLaboral": "2015-01-01", "tipoContrato": "01",
    "tipoJornada": "01", "tipoRegimen": "02", "numEmpleado": "120", "riesgoPuesto": "1",
    "periodicidadPago": "04", "salarioDiarioIntegrado": 146.47, "claveEntFed": "JAL"
  },
  "percepciones": [{ "tipoPercepcion": "001", "clave": "00500", "concepto": "Sueldos", "importeGravado": 2808.8, "importeExento": 2191.2 }],
  "deducciones": [{ "tipoDeduccion": "002", "clave": "00302", "concepto": "ISR", "importe": 100 }],
  "otrosPagos": [{ "tipoOtroPago": "002", "clave": "00402", "concepto": "Subsidio para el empleo", "importe": 0, "subsidioAlEmpleo": { "subsidioCausado": 0 } }]
}
```

Stamped on January 1 (excerpt; the employee and employer data are for testing
only):

```json
{
  "id": "nom_A",
  "object": "nomina",
  "status": "stamped",
  "fecha": "2026-12-31T18:00:00",
  "fechaPago": "2026-12-31",
  "total": 4900,
  "stampedAt": "2027-01-01T16:05:12.000Z"
}
```

- **Range**: Mexico City time, up to 70 hours back, never in the future, and
  within the validity of the CSD. Otherwise `400 validation_error` with
  `subcode: "fecha_out_of_range"`, nothing stamped or charged.
- **On the CFDI**: the same instant in the local time of the default branch's
  CP, the only one that issues nómina (12:00:00 in Mexico City is 11:00:00 in
  Sonora).
- **Omitted**: the moment of stamping minus 5 minutes. A `fecha` within the
  last 5 minutes is also adjusted to that.
- **Responses**: create, `GET`, list, previews and the `nomina.*` webhooks
  return `fecha` as written on the CFDI. While `status` is `stamping` it may
  still be the one you requested, in Mexico City time, or `null`.
- **Retries**: `fecha` is checked before the `Idempotency-Key`. Replaying the
  same key and body once `fecha` is more than 70 hours old returns `400
  fecha_out_of_range` instead of the original response; it doesn't stamp or
  charge again. Use `GET /v1/nominas` to look the receipt up.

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
`csd.expiring` and `csd.expired` warn about a CSD's expiry. Each notice covers
one certificate, and `data.object.branches` lists the branches (`id`, `name`)
it belongs to.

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
| Branches (sucursales) | `GET/POST /v1/merchants/{id}/branches` · `GET/PATCH/DELETE /v1/merchants/{id}/branches/{branchId}` · `POST/PUT/GET/DELETE /v1/merchants/{id}/branches/{branchId}/csd` |
| Receivers | `POST /v1/receivers/validate` (checks a customer's fiscal data; no stamp, no charge) |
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
`https://api.cfdi.express/mcp` (sandbox: `/mcp/test`): 36 tools covering
invoices, credit notes, REPs, nómina, retenciones, cancellations, queries,
issuers and branches, catalogs and balance, plus report prompts (`cierre_de_mes`,
`cuentas_por_cobrar`). Auth via API key or OAuth 2.1; each OAuth connection
is bound to one workspace. Guide: https://cfdi.express/docs/api/mcp

`preview_invoice`, `preview_credit_note`, `preview_payment` and
`preview_nomina` take the `create_*` arguments and, in hosts that support MCP
Apps (Claude, ChatGPT), render the watermarked document in the chat with
**Autorizar y timbrar**, **Descargar PDF** and **Pedir cambios**. The button
stamps with the preview's `idempotency_key`; when the user approves in the
chat instead, call `create_*` with the same arguments plus that key, so the
document is stamped once.

Branches: `list_branches`, `get_branch`, `create_branch`, `update_branch` and
`delete_branch`, plus `branch` on the `create_*` / `preview_*` tools of
invoices, credit notes and payments and on `validate_receiver`. Call
`list_branches` only when the user names a store or place of issue; otherwise
omit `branch`. A CSD is never uploaded through MCP, neither the issuer's nor a
branch's: use the REST API or the dashboard. The Meta Muse connector has no
branch or nómina tools.

`create_nomina` and `preview_nomina` take `fecha` with the same rules as the
REST API.
