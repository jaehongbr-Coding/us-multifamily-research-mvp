# Classification Quality Report

Generated: 2026-12-31 03:26:48

## Classification Summary

- Total articles classified: 84
- Topic distribution: transaction_market: 17; capital_markets: 13; development_pipeline: 13; supply_demand: 12; gp_activity: 10; macro_financing: 7; other: 7; institutional_capital: 4
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- transaction_market: 17 article(s), high 2, medium 9, low 6, unknown 0. Top markets: Seattle (4); Phoenix / Arizona (3); Other / Unknown (3); Atlanta / Georgia (3); Los Angeles / California (2).
- capital_markets: 13 article(s), high 6, medium 6, low 1, unknown 0. Top markets: Miami / Florida (6); New York City / New York (2); Austin / Texas (1); Atlanta / Georgia (1); Other / Unknown (1).
- development_pipeline: 13 article(s), high 0, medium 5, low 8, unknown 0. Top markets: Other / Unknown (8); Los Angeles / California (1); Miami / Florida (1); New York (1); Atlanta / Georgia (1).
- supply_demand: 12 article(s), high 0, medium 0, low 12, unknown 0. Top markets: National (6); Other / Unknown (4); Phoenix / Arizona (1); Washington DC (1).
- gp_activity: 10 article(s), high 0, medium 0, low 0, unknown 10. Top markets: Other / Unknown (4); Miami / Florida (2); National (2); Tennessee (1); Phoenix / Arizona (1).
- macro_financing: 7 article(s), high 0, medium 0, low 0, unknown 7. Top markets: Other / Unknown (4); Los Angeles / California (2); San Francisco / California (1).
- other: 7 article(s), high 0, medium 0, low 0, unknown 7. Top markets: Los Angeles / California (4); California (2); San Francisco / California (1).
- institutional_capital: 4 article(s), high 0, medium 4, low 0, unknown 0. Top markets: Miami / Florida (1); Los Angeles / California (1); Florida (1); Virginia (1).
- research_data: 1 article(s), high 0, medium 0, low 0, unknown 1. Top markets: California (1).

## Low Confidence / Unknown Articles

- JLL Arranges Refinancing for Upper East Miami Multifamily Property (Yield PRO, Miami / Florida): Capital event keywords detected: refinancing. Primary topic set to capital_markets; confidence low.
- Phoenix's Apartment Market Eyes Recovery As Demand Outpaces New Supply (Bisnow, Phoenix / Arizona): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- Urbanize LA: 2026 in Review (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- City reverses course, clearing 398 homes for Woodland Hills Country Club (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Here are Urbanize LA's top 10 most read posts of 2026 (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Supportive housing takes shape at 728 Lagoon Ave. in Wilmington (Urbanize LA, California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Residential tower approved at 6409 Sunset Blvd. in Hollywood (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: entitlement. Primary topic set to development_pipeline; confidence low.
- Exterior takes shape at 8500 Santa Monica Blvd. in West Hollywood (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Jamboree Housing to build affordable housing at 2400 Huntington Dr. in Duarte (Urbanize LA, California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Formal Application For 414 California Avenue, Palo Alto (SF YIMBY, California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- SFYIMBY Year in Review: September 2026 (SF YIMBY, San Francisco / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- U.S. Multifamily is Set for Continuing Recovery in 2027 (Connect CRE Apartments, National): Supply/demand terms detected: effective_rent_growth, vacancy, supply_pressure. Primary topic set to supply_demand; confidence low.
- Northwind Closes $77.5M Financing for Biscayne Bay Condos/Hotel (Connect CRE South Florida, Miami / Florida): Development-stage terms detected: redevelopment. Primary topic set to development_pipeline; confidence low.
- Multifamily Starts Pull Back as Construction Costs Ease, but Optimism Persists Over Longer Term (NMHC News, Washington DC): Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- Marcus & Millichap Brokers Sale of Multifamily Property in Hollywood California (Yield PRO, Los Angeles / California): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Interra Realty Brokers $42M Lakeview Multifamily Transaction (Connect CRE Apartments, Other / Unknown): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- 240-Unit Apartment Project Set To Break Ground: The Chicago Deal Sheet (Bisnow, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Softer Markets, Slower Starts: Rates, Supply and the Road Ahead (NMHC News, National): Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- 3 multifamily projects start in Seattle, Chicago, Tennessee (Multifamily Dive, Tennessee): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- High Street Greenlit for 350 Atlanta Apartment Units (Connect CRE Atlanta, Atlanta / Georgia): Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- Additional low/unknown rows omitted: 32

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.