# Classification Quality Report

Generated: 2026-12-17 03:02:36

## Classification Summary

- Total articles classified: 80
- Topic distribution: transaction_market: 22; development_pipeline: 16; gp_activity: 9; supply_demand: 9; macro_financing: 7; capital_markets: 6; other: 6; institutional_capital: 4
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- transaction_market: 22 article(s), high 5, medium 6, low 11, unknown 0. Top markets: Other / Unknown (7); California (3); Phoenix / Arizona (2); Seattle (2); Atlanta / Georgia (2).
- development_pipeline: 16 article(s), high 1, medium 7, low 8, unknown 0. Top markets: Other / Unknown (9); Colorado (1); Miami / Florida (1); Atlanta / Georgia (1); California (1).
- gp_activity: 9 article(s), high 0, medium 0, low 0, unknown 9. Top markets: Other / Unknown (4); Los Angeles / California (2); Florida (1); Phoenix / Arizona (1); Kentucky (1).
- supply_demand: 9 article(s), high 0, medium 0, low 9, unknown 0. Top markets: Other / Unknown (4); National (3); Dallas / Texas (1); Austin / Texas (1).
- macro_financing: 7 article(s), high 0, medium 0, low 0, unknown 7. Top markets: Other / Unknown (3); Los Angeles / California (2); Dallas / Texas (1); New York City / New York (1).
- capital_markets: 6 article(s), high 4, medium 2, low 0, unknown 0. Top markets: Miami / Florida (3); Connecticut (1); New York (1); Atlanta / Georgia (1).
- other: 6 article(s), high 0, medium 0, low 0, unknown 6. Top markets: California (2); Los Angeles / California (1); Santa Monica / California (1); Other / Unknown (1); Colorado (1).
- institutional_capital: 4 article(s), high 2, medium 1, low 1, unknown 0. Top markets: Phoenix / Arizona (1); Las Vegas / Nevada (1); Seattle (1); Other / Unknown (1).
- research_data: 1 article(s), high 0, medium 0, low 0, unknown 1. Top markets: Santa Monica / California (1).

## Low Confidence / Unknown Articles

- 232 apartments on the rise at 2859 W. Francis Ave. in Westlake (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 54-unit affordable housing complex underway at 29125 Agoura Rd. (Urbanize LA, Santa Monica / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- 400-Unit Mesa, AZ Apartment Community Trades for $120M (Connect CRE Phoenix, Phoenix / Arizona): Capital event keywords detected: joint_venture, disposition. Primary topic set to institutional_capital; confidence low.
- Kennedy Wilson plans 100 apartments at 1543 7th St. in Santa Monica (Urbanize LA, Santa Monica / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Affordable housing breaks ground at 1756 Colorado Blvd. in Pasadena (Urbanize LA, Colorado): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: construction_start. Primary topic set to development_pipeline; confidence low.
- Meeting Today For Financing Oak Hill Apartments, San Quentin (SF YIMBY, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Marcus & Millichap Arranges Sale and Financing of 64-Unit Soho Apartments in Dallas Texas (Yield PRO, Dallas / Texas): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Drew Capital Arranges $70M in Financing for Newark Apartment Complex (REBusiness Online, New York City / New York): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Atto Properties Advances $118M Mixed-Use Development in L.A.’s Koreatown (Connect CRE California, Los Angeles / California): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Redmond Active Adult Community Fetches $112.5M (Connect CRE, California): Capital event keywords detected: acquisition. Primary topic set to transaction_market; confidence low.
- Jarbou Ronnisch Construction Breaks Ground on Detroit Multifamily Development (Connect CRE Apartments, Other / Unknown): Development-stage terms detected: construction_start. Primary topic set to development_pipeline; confidence low.
- Marcus & Millichap Brokers Sale, Arranges Financing for Lake Highlands Apartment Sale (Connect CRE Apartments, Dallas / Texas): Supply/demand terms detected: occupancy. Primary topic set to supply_demand; confidence low.
- High Street Greenlit for 350 Atlanta Apartment Units (Connect CRE Atlanta, Atlanta / Georgia): Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- Burnham-Ward, Intracorp Break Ground on 16-Acre Mixed-Use Project in Tustin (Connect CRE California, California): Development-stage terms detected: redevelopment. Primary topic set to development_pipeline; confidence low.
- Marcus & Millichap Arranges Sale of 102-Unit Multifamily Property in Chippewa Falls Wisconsin (Yield PRO, Other / Unknown): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Lincoln Property, Prospect Ridge Buy 108-Unit 515 Ninth Avenue for $54M (Commercial Observer, New York City / New York): Capital event keywords detected: acquisition. Primary topic set to transaction_market; confidence low.
- Third Lake Development Lands Kissimmee Site for 246-Unit Multifamily Project (Connect CRE Apartments, Florida): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Milhaus Spending $132M on High-End Bee Cave Rental Community (Connect CRE Texas, Austin / Texas): Supply/demand terms detected: effective_rent_growth. Primary topic set to supply_demand; confidence low.
- 334-Unit Luxury Apartment Community Opens at Phoenix Mall Redevelopment (Connect CRE Phoenix, Phoenix / Arizona): Development-stage terms detected: delivery, redevelopment. Primary topic set to development_pipeline; confidence low.
- Housing Planned At 2003 Broadway, Curtis Park, Sacramento (SF YIMBY, California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Additional low/unknown rows omitted: 32

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.