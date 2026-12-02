# UtilityOS — product research and implementation map

Reviewed 2 December 2026. Sources are the providers' own public descriptions; statements are not independent verification of capability, market coverage or performance. No affiliation is implied. UtilityOS uses its own design and implementation, not competitor assets or source code.

| Reference | Relevant public proposition | Included in UtilityOS |
| --- | --- | --- |
| [HelloBill](https://www.hellobill.com/) | Household bill assistant: bill checking, dates, provider complaints, approved switching; several capabilities advertised as coming soon | Guided business assistant, invoice-review workflow, renewal dates, query drafts and explicit approval controls. Live autonomous actions are not implemented. |
| [Bionic](https://bionic.co.uk/) | Business energy, insurance, connectivity and finance comparison with assisted switching/renewals | Service-category comparison, transparent estimates, provider shortlist, service records and renewal workflow. Finance is outside this MVP. |
| [RYE](https://www.rye.energy/) | Multi-site retail/hospitality utility procurement, new connections, meter upgrades, tenancy changes, cost benchmarking and usage forecasting | Locations, opening wizard/checklists, meter-reading task, central service portfolio, site budgets and cost insights. Live metering and market benchmarking require data partnerships. |
| [Utility Umbrella](https://utilityumbrella.com/) | Combined business phones, payments, broadband, energy, websites and POS | Opening service package covering electricity, gas, water, connectivity, waste, insurance, payments, phones, security, cleaning, EPOS and maintenance. Product procurement is represented by requests, not fulfilled contracts. |
| [Helios Utilities](https://heliosutilities.co.uk/) | Business-services broker serving restaurants, pubs, hotels, shops and multi-site groups. Its portal describes contracts across sites, renewal and notice reminders, stored documents, meter-reading reminders and quote progress; it also offers utilities, waste, telecoms, card machines, cash advance and insurance. Quote checks start from recent bills, with electricity and gas kept separate and rates, standing charges and taxes compared line by line. | UtilityOS now brings contract and notice dates into a portfolio view, supports per-site meter-reading records and export, keeps a document register, and has a bill review and provider request workflow. Its distinctive product direction remains the opening-to-operations plan plus location cost and accounts workflows. Readings, documents, quotes and prices in this demo are local or illustrative; there is no live supplier connection or active quote service. |
| [Derive on Xero App Store](https://apps.xero.com/us/app/derive) | Multi-entity purchasing/AP, approvals, invoice data, account coding and Xero workflows | Invoice records, approval/dispute states, duplicate import checks, account codes, location tags, activity history and approved-bill CSV export. No direct accounting sync or purchase-order matching. |

## Market hypothesis

The market is not empty. Helios already describes a multi-service business portal for contracts, sites, notices, documents, meter readings and quote requests, and targets many of the same hospitality and high-street customers. UtilityOS should not position a contract portal or supplier consolidation alone as unique. The opportunity to validate is a stronger end-to-end premises workflow: plan a new opening → coordinate the services and opening tasks → organise bills and location costs → manage renewals → hand off clean records to accounts. UtilityOS needs real provider and accounting integrations, clear comparison methodology and reliable fulfilment before it can claim to outperform an established broker portal.

Start with small hospitality and retail operators opening a first or additional location. Test whether opening coordination and ongoing invoice control produce enough value to justify a subscription, a disclosed procurement fee, or supplier commission. Do not claim whole-market coverage, guaranteed cheapest prices, savings, verified supplier partnerships or customer traction without evidence.

## Useful next research

- Interview 10–15 operators and several accountants about recent openings, supplier changes and invoice reconciliation.
- Validate regional water eligibility, supplier data access, meter/tenancy processes and installation lead times.
- Select supplier partners and publish comparison coverage and fee disclosures.
- Establish integration depth for specific Xero, QuickBooks and Sage products; these have different authorisation and data requirements.
- Conduct UK brand/domain clearance for UtilityOS before commercial launch; the name has not been cleared.
