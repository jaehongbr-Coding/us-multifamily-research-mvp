# Classification Quality Report

Generated: 2026-12-18 01:58:00

## Classification Summary

- Total articles classified: 78
- Topic distribution: transaction_market: 19; development_pipeline: 16; gp_activity: 11; supply_demand: 10; capital_markets: 6; other: 6; macro_financing: 5; institutional_capital: 4
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- transaction_market: 19 article(s), high 5, medium 6, low 8, unknown 0. Top markets: Atlanta / Georgia (4); California (3); Phoenix / Arizona (2); Los Angeles / California (2); Other / Unknown (2).
- development_pipeline: 16 article(s), high 1, medium 6, low 9, unknown 0. Top markets: Other / Unknown (8); California (2); New York City / New York (1); Colorado (1); Miami / Florida (1).
- gp_activity: 11 article(s), high 0, medium 0, low 0, unknown 11. Top markets: Other / Unknown (5); Los Angeles / California (2); National (2); Tennessee (1); Phoenix / Arizona (1).
- supply_demand: 10 article(s), high 0, medium 0, low 10, unknown 0. Top markets: Other / Unknown (4); National (3); Atlanta / Georgia (1); Dallas / Texas (1); Austin / Texas (1).
- capital_markets: 6 article(s), high 3, medium 2, low 1, unknown 0. Top markets: Miami / Florida (3); Atlanta / Georgia (1); New York City / New York (1); Denver / Colorado (1).
- other: 6 article(s), high 0, medium 0, low 0, unknown 6. Top markets: Los Angeles / California (2); Santa Monica / California (1); California (1); Other / Unknown (1); San Francisco / California (1).
- macro_financing: 5 article(s), high 0, medium 0, low 0, unknown 5. Top markets: Other / Unknown (2); Los Angeles / California (1); National (1); New York (1).
- institutional_capital: 4 article(s), high 1, medium 1, low 2, unknown 0. Top markets: Miami / Florida (1); Phoenix / Arizona (1); Other / Unknown (1); National (1).
- research_data: 1 article(s), high 0, medium 0, low 0, unknown 1. Top markets: Santa Monica / California (1).

## Low Confidence / Unknown Articles

- Marcus & Millichap Brokers $10.7M Sale of 55-Unit Whittier West Apartments in Whittier California (Yield PRO, California): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- United American Land Plans 812 Apartments in Downtown Brooklyn (Commercial Observer, New York City / New York): Development-stage terms detected: planning_commission, zoning. Primary topic set to development_pipeline; confidence low.
- L.A. Should Build Ambitious Housing for Vets on its VA Campus (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 232 apartments on the rise at 2859 W. Francis Ave. in Westlake (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 54-unit affordable housing complex underway at 29125 Agoura Rd. (Urbanize LA, Santa Monica / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Permits Filed For 2632 28th Street in Curtis Park, Sacramento (SF YIMBY, California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: permit. Primary topic set to development_pipeline; confidence low.
- Woodfield Welcomes First Residents at 362-Unit Envoy Sandy Springs Apartments in Metro Atlanta (REBusiness Online, Atlanta / Georgia): Supply/demand terms detected: effective_rent_growth. Primary topic set to supply_demand; confidence low.
- 400-Unit Mesa, AZ Apartment Community Trades for $120M (Connect CRE Phoenix, Phoenix / Arizona): Capital event keywords detected: joint_venture, disposition. Primary topic set to institutional_capital; confidence low.
- Kennedy Wilson plans 100 apartments at 1543 7th St. in Santa Monica (Urbanize LA, Santa Monica / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Affordable housing breaks ground at 1756 Colorado Blvd. in Pasadena (Urbanize LA, Colorado): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: construction_start. Primary topic set to development_pipeline; confidence low.
- Tishman Speyer Enters UK BTR Market: The London Deal Sheet (Bisnow, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Atto Properties Advances $118M Mixed-Use Development in L.A.’s Koreatown (Connect CRE California, Los Angeles / California): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- 3 multifamily projects start in Seattle, Chicago, Tennessee (Multifamily Dive, Tennessee): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- State-Mandated Rezonings Have Unlocked Housing Development This Year In Boston's Suburbs (Bisnow, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- Marcus & Millichap Brokers Sale, Arranges Financing for Lake Highlands Apartment Sale (Connect CRE Texas, Dallas / Texas): Supply/demand terms detected: occupancy. Primary topic set to supply_demand; confidence low.
- High Street Greenlit for 350 Atlanta Apartment Units (Connect CRE Atlanta, Atlanta / Georgia): Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- Burnham-Ward, Intracorp Break Ground on 16-Acre Mixed-Use Project in Tustin (Connect CRE California, California): Development-stage terms detected: redevelopment. Primary topic set to development_pipeline; confidence low.
- Milhaus Spending $132M on High-End Bee Cave Rental Community (Connect CRE Texas, Austin / Texas): Supply/demand terms detected: effective_rent_growth. Primary topic set to supply_demand; confidence low.
- 334-Unit Luxury Apartment Community Opens at Phoenix Mall Redevelopment (Connect CRE Phoenix, Phoenix / Arizona): Development-stage terms detected: delivery, redevelopment. Primary topic set to development_pipeline; confidence low.
- Housing Planned At 2003 Broadway, Curtis Park, Sacramento (SF YIMBY, California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Additional low/unknown rows omitted: 33

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.