# Classification Quality Report

Generated: 2026-12-29 04:34:40

## Classification Summary

- Total articles classified: 81
- Topic distribution: transaction_market: 17; development_pipeline: 14; supply_demand: 12; gp_activity: 10; macro_financing: 8; other: 8; capital_markets: 7; institutional_capital: 4
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- transaction_market: 17 article(s), high 2, medium 9, low 6, unknown 0. Top markets: Seattle (4); California (3); Other / Unknown (3); Atlanta / Georgia (3); Phoenix / Arizona (2).
- development_pipeline: 14 article(s), high 0, medium 5, low 9, unknown 0. Top markets: Other / Unknown (9); Los Angeles / California (1); Miami / Florida (1); California (1); Atlanta / Georgia (1).
- supply_demand: 12 article(s), high 0, medium 0, low 12, unknown 0. Top markets: National (6); Other / Unknown (4); Phoenix / Arizona (1); Washington DC (1).
- gp_activity: 10 article(s), high 0, medium 0, low 0, unknown 10. Top markets: Other / Unknown (4); Miami / Florida (2); National (2); Tennessee (1); Phoenix / Arizona (1).
- macro_financing: 8 article(s), high 0, medium 0, low 0, unknown 8. Top markets: Other / Unknown (4); Los Angeles / California (2); San Francisco / California (1); Dallas / Texas (1).
- other: 8 article(s), high 0, medium 0, low 0, unknown 8. Top markets: Los Angeles / California (5); Other / Unknown (1); San Francisco / California (1); California (1).
- capital_markets: 7 article(s), high 3, medium 4, low 0, unknown 0. Top markets: Miami / Florida (3); Tampa / Florida (1); New York City / New York (1); Austin / Texas (1); Atlanta / Georgia (1).
- institutional_capital: 4 article(s), high 1, medium 3, low 0, unknown 0. Top markets: Miami / Florida (1); Los Angeles / California (1); Phoenix / Arizona (1); Virginia (1).
- research_data: 1 article(s), high 0, medium 0, low 0, unknown 1. Top markets: California (1).

## Low Confidence / Unknown Articles

- Phoenix's Apartment Market Eyes Recovery As Demand Outpaces New Supply (Bisnow, Phoenix / Arizona): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- Residential tower approved at 6409 Sunset Blvd. in Hollywood (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: entitlement. Primary topic set to development_pipeline; confidence low.
- Exterior takes shape at 8500 Santa Monica Blvd. in West Hollywood (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Jamboree Housing to build affordable housing at 2400 Huntington Dr. in Duarte (Urbanize LA, California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Fresh renderings for One San Pedro and Alveare affordable housing (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- 66 apartments in the works at 324 Douglas St. in Echo Park (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- SFYIMBY Year in Review: September 2026 (SF YIMBY, San Francisco / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- U.S. Multifamily is Set for Continuing Recovery in 2027 (Connect CRE Apartments, National): Supply/demand terms detected: effective_rent_growth, vacancy, supply_pressure. Primary topic set to supply_demand; confidence low.
- Northwind Closes $77.5M Financing for Biscayne Bay Condos/Hotel (Connect CRE South Florida, Miami / Florida): Development-stage terms detected: redevelopment. Primary topic set to development_pipeline; confidence low.
- Marcus & Millichap Arranges Sale and Financing of Multifamily Apartments in Dallas (Yield PRO, Dallas / Texas): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Multifamily Starts Pull Back as Construction Costs Ease, but Optimism Persists Over Longer Term (NMHC News, Washington DC): Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- Marcus & Millichap Tampa Office Brokers Sale of Vintage Multifamily Property in Florida (Yield PRO, Tampa / Florida): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Interra Realty Brokers $42M Lakeview Multifamily Transaction (Connect CRE Apartments, Other / Unknown): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- 240-Unit Apartment Project Set To Break Ground: The Chicago Deal Sheet (Bisnow, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Softer Markets, Slower Starts: Rates, Supply and the Road Ahead (NMHC News, National): Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- Rendering vs. Reality: 43 apartments at 3527 S. Hughes Ave. in Palms (Urbanize LA, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 3 multifamily projects start in Seattle, Chicago, Tennessee (Multifamily Dive, Tennessee): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- High Street Greenlit for 350 Atlanta Apartment Units (Connect CRE Atlanta, Atlanta / Georgia): Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- Institutional Property Advisors Closes Multifamily Asset Sale for $17.5M in Washington (Yield PRO, Seattle): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Multifamily transactions nose-dived 47% YOY in November (Multifamily Dive, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Additional low/unknown rows omitted: 34

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.