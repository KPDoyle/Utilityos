# UtilityOS — product research and implementation map

Reviewed 22 November 2026. Sources are the providers' own public descriptions; statements are not independent verification of capability, market coverage or performance. No affiliation is implied. UtilityOS uses its own design and implementation, not competitor assets or source code.

| Reference | Relevant public proposition | Included in UtilityOS |
| --- | --- | --- |
| [HelloBill](https://www.hellobill.com/) | Household bill assistant: bill checking, dates, provider complaints, approved switching; several capabilities advertised as coming soon | Guided business assistant, invoice-review workflow, renewal dates, query drafts and explicit approval controls. Live autonomous actions are not implemented. |
| [Bionic](https://bionic.co.uk/) | Business energy, insurance, connectivity and finance comparison with assisted switching/renewals | Service-category comparison, transparent estimates, provider shortlist, service records and renewal workflow. Finance is outside this MVP. |
| [Helios Utilities](https://heliosutilities.co.uk/) | Multi-service business broker for single and multi-site shops, cafés, pubs and hotels, with a portal for contracts, documents, meter readings and renewal dates | Location-based service records, opening checklist, bill review, renewals and provider/accounting handoff. UtilityOS aims to add the venue-opening workflow and a deeper authorised supplier/accounting data layer; live integrations are not implemented. |
| [RYE](https://www.rye.energy/) | Multi-site retail/hospitality utility procurement, new connections, meter upgrades, tenancy changes, cost benchmarking and usage forecasting | Locations, opening wizard/checklists, meter-reading task, central service portfolio, site budgets and cost insights. Live metering and market benchmarking require data partnerships. |
| [Utility Umbrella](https://utilityumbrella.com/) | Combined business phones, payments, broadband, energy, websites and POS | Opening service package covering electricity, gas, water, connectivity, waste, insurance, payments, phones, security, cleaning, EPOS and maintenance. Product procurement is represented by requests, not fulfilled contracts. |
| [Derive on Xero App Store](https://apps.xero.com/us/app/derive) | Multi-entity purchasing/AP, approvals, invoice data, account coding and Xero workflows | Invoice records, approval/dispute states, duplicate import checks, account codes, location tags, activity history and approved-bill CSV export. No direct accounting sync or purchase-order matching. |

## Market hypothesis

The market is not empty. Helios already provides a multi-service business portal and supplier handling; comparison brokers, procurement groups and accounts-payable platforms cover other parts of the need. UtilityOS should not compete on a contracts list alone. The opportunity to validate is a simpler opening-to-operations workflow for independent retail and hospitality: define the venue and opening date → select required services → coordinate provider requests and opening tasks → keep invoices and renewals attached to the site → hand off approved, coded records to accounts. Over time, authorised supplier and accounting connections could reduce duplicate entry; these are product goals, not features in this demo.

Start with small hospitality and retail operators opening a first or additional location. Test whether opening coordination and ongoing invoice control produce enough value to justify a subscription, a disclosed procurement fee, or supplier commission. Do not claim whole-market coverage, guaranteed cheapest prices, savings, verified supplier partnerships or customer traction without evidence.

## Useful next research

- Interview 10–15 operators and several accountants about recent openings, supplier changes and invoice reconciliation.
- Validate regional water eligibility, supplier data access, meter/tenancy processes and installation lead times.
- Select supplier partners and publish comparison coverage and fee disclosures.
- Establish integration depth for specific Xero, QuickBooks and Sage products; these have different authorisation and data requirements.
- Conduct UK brand/domain clearance for UtilityOS before commercial launch; the name has not been cleared.
