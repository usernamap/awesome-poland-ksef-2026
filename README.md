# Awesome Poland KSeF 2026 & EU Peppol E-Invoicing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated developer guide to **Poland's Mandatory National e-Invoicing System (Krajowy System e-Faktur — KSeF 2.0 / FA(3))** rolling out in **2026** (mandatory from Feb 1, 2026 for large taxpayers > 200M PLN and Apr 1, 2026 for all Polish B2B VAT taxpayers), Polish **NIP** validation, **EU VIES Art. 138** proofs, and cross-border **OpenPeppol (ICD `9945`) / EN 16931** interoperability.

> **Pure Documentation & Curated Links Repository:** No local binaries are distributed here.

---

## Contents

- [Official Polish Ministry of Finance (CIRFMF) Specifications & SDKs](#official-polish-ministry-of-finance-cirfmf-specifications--sdks)
- [Open-Source KSeF 2.0 Libraries (Python, PHP, C#, Java)](#open-source-ksef-20-libraries-python-php-c-java)
- [Hosted NIP, EU VIES, Peppol 9945 & EN 16931 Validation APIs & MCP](#hosted-nip-eu-vies-peppol-9945--en-16931-validation-apis--mcp)
- [Cross-Border EU 2026 E-Invoicing Interoperability (FR, BE, DE, NL)](#cross-border-eu-2026-e-invoicing-interoperability-fr-be-de-nl)
- [Related Curated European 2026 E-Invoicing Hubs](#related-curated-european-2026-e-invoicing-hubs)

---

## Official Polish Ministry of Finance (CIRFMF) Specifications & SDKs

- [CIRFMF/ksef-api](https://github.com/CIRFMF/ksef-api) — Official Ministry of Finance KSeF OpenAPI documentation and integration reference.
- [CIRFMF/ksef-client-csharp](https://github.com/CIRFMF/ksef-client-csharp) — Official .NET / C# client for KSeF authentication, session management, and invoice submission.
- [CIRFMF/ksef-client-java](https://github.com/CIRFMF/ksef-client-java) — Official Java client library for KSeF 2.0 APIs.
- [CIRFMF/ksef-pdf-generator](https://github.com/CIRFMF/ksef-pdf-generator) — Official KSeF FA(3) XML-to-PDF visualization generator.

## Open-Source KSeF 2.0 Libraries (Python, PHP, C#, Java)

- [stacking-hq/ksef2](https://github.com/stacking-hq/ksef2) — Modern Python SDK and developer tools for Poland's KSeF v2.0 API.
- [N1ebieski/ksef-php-client](https://github.com/N1ebieski/ksef-php-client) — PHP client library for integrating Polish ERPs and e-commerce stores with KSeF.
- [OpenPeppol/peppol-bis-invoice-3](https://github.com/OpenPeppol/peppol-bis-invoice-3) — Official Peppol BIS Billing 3.0 EN 16931 specifications for cross-border EU B2B invoices (`9945:<PL_NIP>`).

## Hosted NIP, EU VIES, Peppol 9945 & EN 16931 Validation APIs & MCP

**Wypróbuj fakturę testową.** Otwórz [podgląd faktur KSeF](https://compliance.bltech.tech/pl/podglad-faktury-ksef-xml) i porównaj kwotę brutto oraz saldo z danymi w pliku XML. Konwersja nie wysyła dokumentów do KSeF.

BLTECH operates the API. [Check limits and plans](https://compliance.bltech.tech/pricing). The readiness check can send a VAT number to VIES and a participant identifier to OpenPeppol. A failed lookup leaves the answer open.

- [EU/FR 2026 B2B Compliance & KSeF NIP Validator (`compliance.bltech.tech`)](https://compliance.bltech.tech/pl/ksef-2026-nip-api) — Stateless, deterministic + live-registry REST API (`OpenAPI 3.1`), Remote MCP server (`https://compliance.bltech.tech/mcp`, 27 tools), and A2A.
  - **Polish NIP (`PL` weighted Mod-11) + Live EU VIES Art. 138 + OpenPeppol `9945` Readiness**: [`/pl/ksef-2026-nip-api`](https://compliance.bltech.tech/pl/ksef-2026-nip-api) & [`/vat/pl`](https://compliance.bltech.tech/vat/pl)
  - **Bulk CSV Counterparty Audit (Stripe / Odoo / HubSpot / Excel auto-column detector, check the current batch and live lookup limits before submitting)**: [`/tools/batch-validator?mode=readiness`](https://compliance.bltech.tech/tools/batch-validator?mode=readiness)
  - **Universal EN 16931 E-Invoice Viewer & ERP JSON Parser (Peppol UBL / XRechnung 3.0 / Factur-X CII / Hybrid PDF/A-3)**: [`/tools/einvoice-viewer`](https://compliance.bltech.tech/tools/einvoice-viewer)
  - **Bidirectional Cross-Border E-Invoice Converter (Peppol UBL ↔ XRechnung 3.0 ↔ Factur-X CII ↔ Hybrid PDF/A-3 + EPC SEPA QR)**: [`/tools/ubl-to-facturx`](https://compliance.bltech.tech/tools/ubl-to-facturx)
  - **ISO 20022 SEPA `pain.001` XML Generator & Bank Rejection Pre-Flight Validator**: [`/tools/sepa-validator`](https://compliance.bltech.tech/tools/sepa-validator)
  - **Documentation, Claude Code Plugin, n8n & Postman v2.1 Kit**: [usernamap/eu-b2b-compliance-mcp](https://github.com/usernamap/eu-b2b-compliance-mcp) · [Pricing](https://compliance.bltech.tech/pricing)

```bash
# Check readiness using the sample identifier. Inspect the status of each registry.
curl -q -fsS -X POST https://compliance.bltech.tech/v1/readiness/einvoice-2026 \
  -H "Content-Type: application/json" \
  -d '{"identifier":"PL5260001246"}'
```

## Cross-Border EU 2026 E-Invoicing Interoperability (FR, BE, DE, NL)

Polish B2B exporters invoicing clients in **Belgium** (Peppol mandatory since Jan 2026), **France** (Factur-X / PA mandatory reception Sept 2026), **Germany** (XRechnung 3.0 / ZUGFeRD mandatory reception live since Jan 2025), and the **Netherlands** can validate foreign tax IDs, Peppol reachability, and EN 16931 XML payloads in one stateless pipeline:

- **Belgium Peppol (`0208` KBO & OGM/VCS)**: [`/be/peppol-readiness-check`](https://compliance.bltech.tech/be/peppol-readiness-check) · [`/nl/peppol-check-belgie`](https://compliance.bltech.tech/nl/peppol-check-belgie)
- **France Factur-X 2026 (INSEE SIRENE + PA)**: [`/fr/test-eligibilite-facture-electronique-2026`](https://compliance.bltech.tech/fr/test-eligibilite-facture-electronique-2026)
- **Germany E-Rechnung (XRechnung 3.0 + ZUGFeRD)**: [`/de/xrechnung-viewer-online`](https://compliance.bltech.tech/de/xrechnung-viewer-online) · [`/de/e-rechnung-check-2026`](https://compliance.bltech.tech/de/e-rechnung-check-2026)

## Related Curated European 2026 E-Invoicing Hubs

- [usernamap/awesome-eu-peppol-einvoicing-2026](https://github.com/usernamap/awesome-eu-peppol-einvoicing-2026) — Pan-EU Peppol BIS 3.0, EN 16931, ViDA & SEPA 2026 resources.
- [usernamap/awesome-france-facturx-2026](https://github.com/usernamap/awesome-france-facturx-2026) — France Sept 2026 Factur-X, PA/PDP & INSEE SIRENE resources.
- [usernamap/awesome-germany-erechnung-xrechnung-zugferd-2026](https://github.com/usernamap/awesome-germany-erechnung-xrechnung-zugferd-2026) — Germany XRechnung 3.0, ZUGFeRD 2.3 & Leitweg-ID resources.
- [usernamap/awesome-belgium-peppol-2026](https://github.com/usernamap/awesome-belgium-peppol-2026) — Belgium Jan 2026 Peppol (`0208`) & OGM/VCS resources.
- [usernamap/eu-b2b-compliance-mcp](https://github.com/usernamap/eu-b2b-compliance-mcp) — Remote MCP server, Claude Code plugin, n8n/Postman kits & OpenAPI 3.1 examples.

## License

CC0 1.0 Universal (documentation & links).

- **Podgląd & Konwerter KSeF FA(2)/FA(3) XML -> JSON / Peppol UBL / PDF/A-3**: [Podgląd Faktury KSeF Online](https://compliance.bltech.tech/pl/podglad-faktury-ksef-xml) (`POST /v1/parse/einvoice` & `POST /v1/convert/einvoice`).
