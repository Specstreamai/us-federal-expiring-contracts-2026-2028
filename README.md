[![SpecStream DA](https://api.specstream.ai/v1/badge/authority?domain=specstream.ai)](https://specstream.ai/tools/backlink-checker)

# US federal expiring contracts, 2026 to 2028

SpecStream, the live web data engine.

The 10,000 highest value active US federal prime contracts whose current period ends between 2026-12-02 and 2028-12-31, with the incumbent contractor, awarding agency and sub agency, NAICS code and sector, obligated and potential value, place of performance, set aside, business size, start date and the award on USAspending.gov. Together they carry $2.16 trillion of potential value. Each one is a recompete: capture teams, teaming partners, subcontractors and investors use it to see which incumbent is up, where and when.

## In numbers

| | |
|---|---|
| Contracts | 10,000 |
| Potential value | $2.16 trillion |
| Median potential value | $51.6M (smallest $22.3M) |
| Agencies | 41 |
| Incumbent contractors | 3,528 |
| Ending in 2026, 2027, 2028 | 1,033, 7,250, 1,717 |

## What the data shows

* Department of Defense holds 50.3% of the potential value.
* The largest incumbent is LOCKHEED MARTIN CORPORATION with $142.4B expiring; the top 10 incumbents hold 31.7%.
* Facilities Support Services is the largest NAICS sector by value.
* 33.9% of these contracts sit with a small business.
* Top agencies by value: Department of Defense $1.09 trillion; Department of Energy $370.7B; Department of Veterans Affairs $120.0B; General Services Administration $116.5B; National Aeronautics and Space Administration $100.0B.
* Top incumbents by value: LOCKHEED MARTIN CORPORATION $142.4B; THE BOEING COMPANY $108.7B; TRIWEST HEALTHCARE ALLIANCE CORP $79.8B; FLUOR MARINE PROPULSION, LLC $59.0B; NATIONAL TECHNOLOGY & ENGINEERING SOLUTIONS OF SANDIA, LLC $56.7B.

## Columns

| Column | What it holds |
|---|---|
| award_id | Federal award (PIID) |
| expiration_date | End of the current period of performance |
| potential_end | End date if every option is exercised |
| incumbent_contractor, uei | Prime contractor and its SAM.gov Unique Entity ID |
| agency, sub_agency | Awarding department and sub agency |
| naics, naics_sector | NAICS code and its title |
| total_obligated_usd, potential_value_usd | Dollars obligated so far and the total with all options |
| place_city, place_state | Place of performance |
| set_aside, business_size | Set aside type and the contractor's size |
| start_date | Start of performance |
| source | The award on USAspending.gov |

## Live lookup, full list and API

* Free lookup of any agency, incumbent or NAICS code: https://specstream.ai/tools/expiring-contract-lookup
* The full list of 305,035 expiring contracts, refreshed daily: https://specstream.ai/data/expiring-contracts
* Monthly Pro Pass: $49 a month for 5,000 rows a month across every ready list, plus $49 of API credit: https://specstream.ai/data/expiring-contracts
* The same rows by API: `GET https://api.specstream.ai/v1/data/lists/rows`. New accounts get $2 of credit, no card: https://specstream.ai/signup

## Sources and license

USAspending.gov prime award data, a US government work. Contract descriptions and every contact field are left out; contractors are companies and institutions only. This sample is released under CC BY 4.0: credit SpecStream (https://specstream.ai).

Also on Hugging Face: https://huggingface.co/datasets/SpecStreamAI/us-federal-expiring-contracts-2026-2028 and Kaggle: https://www.kaggle.com/datasets/specstream/us-federal-expiring-contracts-2026-2028

## Related data and plans

* Expiring contracts refreshed daily: [specstream.ai/data/expiring-contracts](https://specstream.ai/data/expiring-contracts)
* Open sample with a DOI: [US federal expiring contracts and EU UK public tenders 2026](https://zenodo.org/records/24808928)
* API reference, quickstarts and the MCP server: [specstream.ai/docs](https://specstream.ai/docs)
* Every request ready to run in Postman: [SpecStream API collection](https://www.postman.com/specstream-9463290/specstream/collection/b1o0cmn/specstream-api)
* Ready datasets searched in plain words: [dataset finder](https://specstream.ai/tools/dataset-finder)
* Current offers: [specstream.ai/deals](https://specstream.ai/deals)
* Monthly plans: Starter $49, Growth $199 and Scale $499, each fee paid back as API credit; Enterprise from $2,500 a month. Every new account starts with $2 of credit, no card: [specstream.ai/pricing](https://specstream.ai/pricing)
