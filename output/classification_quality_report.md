# Classification Quality Report

Generated: 2027-01-01 03:33:00

## Classification Summary

- Total articles classified: 82
- Topic distribution: transaction_market: 17; development_pipeline: 14; supply_demand: 13; capital_markets: 10; gp_activity: 10; macro_financing: 6; other: 6; institutional_capital: 5
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- transaction_market: 17 article(s), high 5, medium 8, low 4, unknown 0. Top markets: Other / Unknown (4); Atlanta / Georgia (3); Seattle (3); Phoenix / Arizona (2); California (2).
- development_pipeline: 14 article(s), high 0, medium 5, low 9, unknown 0. Top markets: Other / Unknown (9); Phoenix / Arizona (2); Los Angeles / California (1); Miami / Florida (1); Atlanta / Georgia (1).
- supply_demand: 13 article(s), high 0, medium 0, low 13, unknown 0. Top markets: National (7); Other / Unknown (4); Phoenix / Arizona (1); Washington DC (1).
- capital_markets: 10 article(s), high 6, medium 4, low 0, unknown 0. Top markets: Miami / Florida (3); New York City / New York (2); Austin / Texas (1); Atlanta / Georgia (1); Other / Unknown (1).
- gp_activity: 10 article(s), high 0, medium 0, low 0, unknown 10. Top markets: Other / Unknown (4); Miami / Florida (2); National (2); Tennessee (1); Phoenix / Arizona (1).
- macro_financing: 6 article(s), high 0, medium 0, low 0, unknown 6. Top markets: Other / Unknown (4); Los Angeles / California (2).
- other: 6 article(s), high 0, medium 0, low 0, unknown 6. Top markets: Los Angeles / California (4); California (1); San Francisco / California (1).
- institutional_capital: 5 article(s), high 2, medium 3, low 0, unknown 0. Top markets: Other / Unknown (2); Miami / Florida (1); Los Angeles / California (1); Virginia (1).
- research_data: 1 article(s), high 0, medium 0, low 0, unknown 1. Top markets: California (1).

## Low Confidence / Unknown Articles

- Phoenix's Apartment Market Eyes Recovery As Demand Outpaces New Supply (Bisnow, Phoenix / Arizona): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- Greystar and Whitman Peterson Break Ground on 227-Unit North Las Vegas Development (Connect CRE, Phoenix / Arizona): Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- Urbanize LA: 2026 in Review (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- City reverses course, clearing 398 homes for Woodland Hills Country Club (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Here are Urbanize LA's top 10 most read posts of 2026 (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Supportive housing takes shape at 728 Lagoon Ave. in Wilmington (Urbanize LA, California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Residential tower approved at 6409 Sunset Blvd. in Hollywood (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: entitlement. Primary topic set to development_pipeline; confidence low.
- Exterior takes shape at 8500 Santa Monica Blvd. in West Hollywood (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Jamboree Housing to build affordable housing at 2400 Huntington Dr. in Duarte (Urbanize LA, California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- U.S. Multifamily is Set for Continuing Recovery in 2027 (Connect CRE Apartments, National): Supply/demand terms detected: effective_rent_growth, vacancy, supply_pressure. Primary topic set to supply_demand; confidence low.
- Northwind Closes $77.5M Financing for Biscayne Bay Condos/Hotel (Connect CRE South Florida, Miami / Florida): Development-stage terms detected: redevelopment. Primary topic set to development_pipeline; confidence low.
- NMHC: Construction Starts Pull Back in Late 2026 (Connect CRE, National): Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- Multifamily Starts Pull Back as Construction Costs Ease, but Optimism Persists Over Longer Term (NMHC News, Washington DC): Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- 240-Unit Apartment Project Set To Break Ground: The Chicago Deal Sheet (Bisnow, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Softer Markets, Slower Starts: Rates, Supply and the Road Ahead (NMHC News, National): Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- 3 multifamily projects start in Seattle, Chicago, Tennessee (Multifamily Dive, Tennessee): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- High Street Greenlit for 350 Atlanta Apartment Units (Connect CRE Atlanta, Atlanta / Georgia): Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- Multifamily transactions nose-dived 47% YOY in November (Multifamily Dive, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- 334-Unit Luxury Apartment Community Opens at Phoenix Mall Redevelopment (Connect CRE Phoenix, Phoenix / Arizona): Development-stage terms detected: delivery, redevelopment. Primary topic set to development_pipeline; confidence low.
- Landmark to Develop 1,115-Bed Student Housing Community Near University of Miami (REBusiness Online, Miami / Florida): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Additional low/unknown rows omitted: 29

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.