# Classification Quality Report

Generated: 2026-12-21 01:52:11

## Classification Summary

- Total articles classified: 93
- Topic distribution: development_pipeline: 21; transaction_market: 18; gp_activity: 13; supply_demand: 13; capital_markets: 10; other: 6; institutional_capital: 5; macro_financing: 5
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- development_pipeline: 21 article(s), high 1, medium 11, low 9, unknown 0. Top markets: Other / Unknown (9); New York City / New York (2); Miami / Florida (2); Houston / Texas (2); Dallas / Texas (1).
- transaction_market: 18 article(s), high 8, medium 5, low 5, unknown 0. Top markets: Other / Unknown (4); Atlanta / Georgia (2); Phoenix / Arizona (2); Houston / Texas (1); Austin / Texas (1).
- gp_activity: 13 article(s), high 0, medium 0, low 0, unknown 13. Top markets: Other / Unknown (4); National (4); Los Angeles / California (1); Tennessee (1); Phoenix / Arizona (1).
- supply_demand: 13 article(s), high 0, medium 1, low 12, unknown 0. Top markets: National (5); Other / Unknown (5); Florida (2); Dallas / Texas (1).
- capital_markets: 10 article(s), high 4, medium 6, low 0, unknown 0. Top markets: National (2); Miami / Florida (2); Atlanta / Georgia (1); Colorado (1); West Palm Beach / Florida (1).
- other: 6 article(s), high 0, medium 0, low 0, unknown 6. Top markets: Los Angeles / California (3); San Francisco / California (2); Other / Unknown (1).
- institutional_capital: 5 article(s), high 1, medium 2, low 2, unknown 0. Top markets: Miami / Florida (1); Phoenix / Arizona (1); Tampa / Florida (1); Florida (1); New York City / New York (1).
- macro_financing: 5 article(s), high 0, medium 0, low 0, unknown 5. Top markets: Other / Unknown (4); Los Angeles / California (1).
- research_data: 2 article(s), high 0, medium 0, low 0, unknown 2. Top markets: Los Angeles / California (1); Other / Unknown (1).

## Low Confidence / Unknown Articles

- United American Land Plans 812 Apartments in Downtown Brooklyn (Commercial Observer, New York City / New York): Development-stage terms detected: planning_commission, zoning. Primary topic set to development_pipeline; confidence low.
- OC Streetcar completion nears, Destination Crenshaw lawsuit, and more (Urbanize LA, Miami / Florida): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- 12-story housing complex proposed at 845 N. Alfred St. in Beverly Grove (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- State awards more than $300M for L.A. area affordable housing projects (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- L.A. Should Build Ambitious Housing for Vets on its VA Campus (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 232 apartments on the rise at 2859 W. Francis Ave. in Westlake (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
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
- Multifamily transactions nose-dived 47% YOY in November (Multifamily Dive, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- King County Buys Converted Kirkland Motel for $27.8M (Connect CRE, Colorado): Capital event keywords detected: acquisition. Primary topic set to transaction_market; confidence low.
- 334-Unit Luxury Apartment Community Opens at Phoenix Mall Redevelopment (Connect CRE Phoenix, Phoenix / Arizona): Development-stage terms detected: delivery, redevelopment. Primary topic set to development_pipeline; confidence low.
- Interra Realty Brokers Highest-Priced Multifamily Transaction of 2026 in Chicago’s Lakeview Neighborhood (Yield PRO, Other / Unknown): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Additional low/unknown rows omitted: 34

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.