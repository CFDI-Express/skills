# CFDI Express Skills

AI agent skill for integrating the [CFDI Express API](https://cfdi.express/docs/api) — a REST API for Mexican CFDI 4.0 (PUE/PPD/global invoices in MXN or foreign currency, donatarias, credit notes, egresos for public-entity aid payouts, REP payment complements, nómina, retenciones for digital platforms, several branches per RFC, cancellations and signed webhooks) with Stripe-style conventions.

Install it and your AI assistant gets the full context to implement the API in your system: auth, idempotency, error handling, the endpoint map and pointers to the live docs.

## Install

```bash
npx skills add CFDI-Express/skills
```

Or install only this skill / target a specific agent:

```bash
npx skills add CFDI-Express/skills --skill cfdi-express-api
npx skills add CFDI-Express/skills -g -a claude-code
```

Works with Claude Code, Cursor, Codex, OpenCode and any agent supported by [skills](https://github.com/vercel-labs/skills).

## Skills

### `cfdi-express-api`

Everything an integrator needs:

- Base URL, bearer-key auth and `sk_test_` vs `sk_live_` modes
- Idempotency keys, cursor pagination, RFC 7807 error codes, rate limits
- The 4-step integration flow (issuer → CSD → stamp → deliver XML/PDF)
- Previews: validate and render any invoice, credit note, REP or nómina as a watermarked PDF before stamping it
- Full v1 endpoint map for invoices, credit notes, REPs, nómina, retenciones, issuers, branches, SAT catalogs, webhooks and billing
- Invoice options that trip integrators up: global vs nominativa `XAXX010101000`, foreign receptor, serie/folio, back-dated `fecha`, pedimentos, cuentas prediales, 6-decimal conceptos, Complemento Donatarias
- Credit notes: how they reduce a PPD invoice's balance, and `purpose: "public_disbursement"` for public-entity aid payouts without a related CFDI
- Branches (sucursales): one RFC issuing from several places, each with its own CP and optional serie and CSD; which branch each document comes from
- Nómina `fecha`: payroll paid one day and stamped the next, and how it differs from `fechaPago`
- Webhook signature verification and delivery semantics
- Links to the authoritative sources so agents fetch exact schemas instead of guessing:
  - OpenAPI spec: https://api.cfdi.express/openapi.json
  - Interactive docs: https://api.cfdi.express/docs
  - Per-endpoint markdown: https://cfdi.express/docs/api/llms.txt

## License

MIT
