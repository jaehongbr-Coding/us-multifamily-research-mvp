# Classification Quality Report

Generated: 2026-12-23 03:08:00

## Classification Summary

- Total articles classified: 90
- Topic distribution: transaction_market: 18; development_pipeline: 17; supply_demand: 12; gp_activity: 11; capital_markets: 10; other: 9; institutional_capital: 8; macro_financing: 4
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- transaction_market: 18 article(s), high 5, medium 8, low 5, unknown 0. Top markets: Other / Unknown (3); Atlanta / Georgia (3); Phoenix / Arizona (2); Seattle (2); New York (2).
- development_pipeline: 17 article(s), high 1, medium 5, low 11, unknown 0. Top markets: Other / Unknown (8); Miami / Florida (3); Los Angeles / California (2); New York (1); Atlanta / Georgia (1).
- supply_demand: 12 article(s), high 0, medium 1, low 11, unknown 0. Top markets: National (6); Other / Unknown (4); Phoenix / Arizona (1); Washington DC (1).
- gp_activity: 11 article(s), high 0, medium 0, low 0, unknown 11. Top markets: Other / Unknown (4); National (2); New York City / New York (1); Tennessee (1); Phoenix / Arizona (1).
- capital_markets: 10 article(s), high 4, medium 6, low 0, unknown 0. Top markets: Other / Unknown (3); Miami / Florida (2); Tampa / Florida (2); New York City / New York (1); Atlanta / Georgia (1).
- other: 9 article(s), high 0, medium 0, low 0, unknown 9. Top markets: San Francisco / California (4); Los Angeles / California (3); Santa Monica / California (1); Beverly Hills / California (1).
- institutional_capital: 8 article(s), high 4, medium 3, low 1, unknown 0. Top markets: Phoenix / Arizona (2); New York City / New York (1); Miami / Florida (1); Los Angeles / California (1); Atlanta / Georgia (1).
- macro_financing: 4 article(s), high 0, medium 0, low 0, unknown 4. Top markets: Other / Unknown (4).
- research_data: 1 article(s), high 0, medium 0, low 0, unknown 1. Top markets: Los Angeles / California (1).

## Low Confidence / Unknown Articles

- Phoenix's Apartment Market Eyes Recovery As Demand Outpaces New Supply (Bisnow, Phoenix / Arizona): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- Women-Owned Developer Files Plans to Build 218 Apartments in East Harlem (Commercial Observer, New York City / New York): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Taix redevelopment starts to take shape at 1911 Sunset Blvd. in Echo Park (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: redevelopment. Primary topic set to development_pipeline; confidence low.
- Eight-story, 137-unit apartment building planned at 1637 Stanford St. in Santa Monica (Urbanize LA, Santa Monica / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 44 apartments slated for 4529 Don Ricardo Dr. in Baldwin Hills (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Affordable housing slated for 431 S. Crocker St. in DTLA (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Affordable housing under construction at 11943 Culver Blvd. in Del Rey (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: under_construction. Primary topic set to development_pipeline; confidence low.
- OC Streetcar completion nears, Destination Crenshaw lawsuit, and more (Urbanize LA, Miami / Florida): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- 12-story housing complex proposed at 845 N. Alfred St. in Beverly Grove (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Northwind Closes $77.5M Financing for Biscayne Bay Condos/Hotel (Connect CRE South Florida, Miami / Florida): Development-stage terms detected: redevelopment. Primary topic set to development_pipeline; confidence low.
- 400-Unit Mesa, AZ Apartment Community Trades for $120M (Connect CRE Phoenix, Phoenix / Arizona): Capital event keywords detected: joint_venture, disposition. Primary topic set to institutional_capital; confidence low.
- Building Permit Filed For 1223 33rd Avenue, Oakland (SF YIMBY, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: permit. Primary topic set to development_pipeline; confidence low.
- Multifamily Starts Pull Back as Construction Costs Ease, but Optimism Persists Over Longer Term (NMHC News, Washington DC): Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- Formal Application For 770 Golden Gate Avenue, San Francisco (SF YIMBY, San Francisco / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 240-Unit Apartment Project Set To Break Ground: The Chicago Deal Sheet (Bisnow, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Softer Markets, Slower Starts: Rates, Supply and the Road Ahead (NMHC News, National): Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- 3 multifamily projects start in Seattle, Chicago, Tennessee (Multifamily Dive, Tennessee): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- High Street Greenlit for 350 Atlanta Apartment Units (Connect CRE Atlanta, Atlanta / Georgia): Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- Multifamily transactions nose-dived 47% YOY in November (Multifamily Dive, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- 334-Unit Luxury Apartment Community Opens at Phoenix Mall Redevelopment (Connect CRE Phoenix, Phoenix / Arizona): Development-stage terms detected: delivery, redevelopment. Primary topic set to development_pipeline; confidence low.
- Additional low/unknown rows omitted: 33

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.