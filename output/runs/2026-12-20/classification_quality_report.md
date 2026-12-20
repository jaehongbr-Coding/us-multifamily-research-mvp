# Classification Quality Report

Generated: 2026-12-20 01:43:07

## Classification Summary

- Total articles classified: 96
- Topic distribution: development_pipeline: 21; transaction_market: 21; gp_activity: 13; supply_demand: 12; capital_markets: 11; institutional_capital: 5; macro_financing: 5; other: 5
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- development_pipeline: 21 article(s), high 1, medium 10, low 10, unknown 0. Top markets: Other / Unknown (9); New York City / New York (2); Miami / Florida (2); California (2); Dallas / Texas (1).
- transaction_market: 21 article(s), high 8, medium 6, low 7, unknown 0. Top markets: Atlanta / Georgia (3); Other / Unknown (3); Seattle (2); Phoenix / Arizona (2); New York City / New York (2).
- gp_activity: 13 article(s), high 0, medium 0, low 0, unknown 13. Top markets: Other / Unknown (4); National (4); Los Angeles / California (1); Tennessee (1); Phoenix / Arizona (1).
- supply_demand: 12 article(s), high 0, medium 1, low 11, unknown 0. Top markets: National (5); Other / Unknown (5); Florida (1); Dallas / Texas (1).
- capital_markets: 11 article(s), high 4, medium 6, low 1, unknown 0. Top markets: National (2); Miami / Florida (2); Florida (1); Atlanta / Georgia (1); Colorado (1).
- institutional_capital: 5 article(s), high 2, medium 1, low 2, unknown 0. Top markets: Miami / Florida (1); Phoenix / Arizona (1); Tampa / Florida (1); San Francisco / California (1); New York City / New York (1).
- macro_financing: 5 article(s), high 0, medium 0, low 0, unknown 5. Top markets: Other / Unknown (4); Los Angeles / California (1).
- other: 5 article(s), high 0, medium 0, low 0, unknown 5. Top markets: Los Angeles / California (3); Other / Unknown (1); San Francisco / California (1).
- research_data: 3 article(s), high 0, medium 0, low 0, unknown 3. Top markets: Los Angeles / California (1); Santa Monica / California (1); Other / Unknown (1).

## Low Confidence / Unknown Articles

- JLL Capital Markets Arranges $49.1M Refinancing for The Vantage Apartments in Jacksonville (Yield PRO, Florida): Capital event keywords detected: refinancing. Primary topic set to capital_markets; confidence low.
- Kidder Mathews Arranges Off-Market Sale of 448-Unit Bellevue Washington Apartment Community (Yield PRO, Seattle): Capital event keywords detected: acquisition, disposition. Primary topic set to transaction_market; confidence low.
- United American Land Plans 812 Apartments in Downtown Brooklyn (Commercial Observer, New York City / New York): Development-stage terms detected: planning_commission, zoning. Primary topic set to development_pipeline; confidence low.
- OC Streetcar completion nears, Destination Crenshaw lawsuit, and more (Urbanize LA, Miami / Florida): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- 12-story housing complex proposed at 845 N. Alfred St. in Beverly Grove (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- State awards more than $300M for L.A. area affordable housing projects (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- L.A. Should Build Ambitious Housing for Vets on its VA Campus (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 232 apartments on the rise at 2859 W. Francis Ave. in Westlake (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 54-unit affordable housing complex underway at 29125 Agoura Rd. (Urbanize LA, Santa Monica / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Permits Filed For 2632 28th Street in Curtis Park, Sacramento (SF YIMBY, California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: permit. Primary topic set to development_pipeline; confidence low.
- Jarbou Ronnisch Breaks Ground on $8.6M Multifamily Development in Detroit (REBusiness Online, Other / Unknown): Development-stage terms detected: construction_start, zoning. Primary topic set to development_pipeline; confidence low.
- 400-Unit Mesa, AZ Apartment Community Trades for $120M (Connect CRE Phoenix, Phoenix / Arizona): Capital event keywords detected: joint_venture, disposition. Primary topic set to institutional_capital; confidence low.
- Mixed-use building underway at 7111 W. Manchester Ave. in Westchester (Urbanize LA, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Building Permit Filed For 1223 33rd Avenue, Oakland (SF YIMBY, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: permit. Primary topic set to development_pipeline; confidence low.
- Atto Properties Advances $118M Mixed-Use Development in L.A.’s Koreatown (Connect CRE California, Los Angeles / California): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Softer Markets, Slower Starts: Rates, Supply and the Road Ahead (NMHC News, National): Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- 3 multifamily projects start in Seattle, Chicago, Tennessee (Multifamily Dive, Tennessee): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Marcus & Millichap Brokers Sale, Arranges Financing for Lake Highlands Apartment Sale (Connect CRE Texas, Dallas / Texas): Supply/demand terms detected: occupancy. Primary topic set to supply_demand; confidence low.
- High Street Greenlit for 350 Atlanta Apartment Units (Connect CRE Atlanta, Atlanta / Georgia): Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- Burnham-Ward, Intracorp Break Ground on 16-Acre Mixed-Use Project in Tustin (Connect CRE California, California): Development-stage terms detected: redevelopment. Primary topic set to development_pipeline; confidence low.
- Additional low/unknown rows omitted: 37

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.