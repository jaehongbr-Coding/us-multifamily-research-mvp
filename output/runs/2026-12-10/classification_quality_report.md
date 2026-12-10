# Classification Quality Report

Generated: 2026-12-10 11:06:48

## Classification Summary

- Total articles classified: 67
- Topic distribution: development_pipeline: 16; transaction_market: 14; capital_markets: 11; gp_activity: 7; supply_demand: 7; macro_financing: 4; other: 4; institutional_capital: 2
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- development_pipeline: 16 article(s), high 0, medium 6, low 10, unknown 0. Top markets: Other / Unknown (9); California (2); Texas (1); Atlanta / Georgia (1); National (1).
- transaction_market: 14 article(s), high 5, medium 6, low 3, unknown 0. Top markets: Atlanta / Georgia (3); Austin / Texas (1); Other / Unknown (1); Florida (1); Phoenix / Arizona (1).
- capital_markets: 11 article(s), high 6, medium 4, low 1, unknown 0. Top markets: California (5); Miami / Florida (2); Virginia (1); Other / Unknown (1); National (1).
- gp_activity: 7 article(s), high 0, medium 0, low 0, unknown 7. Top markets: Other / Unknown (4); Dallas / Texas (1); Texas (1); National (1).
- supply_demand: 7 article(s), high 0, medium 1, low 6, unknown 0. Top markets: Other / Unknown (4); National (3).
- macro_financing: 4 article(s), high 0, medium 0, low 0, unknown 4. Top markets: Other / Unknown (2); California (1); Los Angeles / California (1).
- other: 4 article(s), high 0, medium 0, low 0, unknown 4. Top markets: Los Angeles / California (2); Santa Monica / California (1); Other / Unknown (1).
- institutional_capital: 2 article(s), high 0, medium 1, low 1, unknown 0. Top markets: Phoenix / Arizona (1); National (1).
- research_data: 2 article(s), high 0, medium 0, low 0, unknown 2. Top markets: Los Angeles / California (2).

## Low Confidence / Unknown Articles

- Fresh look for proposed mixed-use project at 4135 Wilshire Blvd. in Windsor Square (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- The Affordability Crisis Nithya Raman Inherits (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 124-unit affordable housing complex planned at 1463 S. Wellesley Ave. in Sawtelle (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Waterton, Trammell Crow to Build 302-Unit Fort Worth Rental Community (Connect CRE Apartments, Dallas / Texas): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- 400-Unit Mesa, AZ Apartment Community Trades for $120M (Connect CRE Phoenix, Phoenix / Arizona): Capital event keywords detected: joint_venture, disposition. Primary topic set to institutional_capital; confidence low.
- James Investment Partners Secures $16.6M Refi Loan on San Diego Multifamily Property (Connect CRE California, California): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Taller look revealed for high-rise at 1435 5th St. in Downtown Santa Monica (Urbanize LA, Santa Monica / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Swenson Breaks Ground on $150M Affordable Housing Project in San Jose (Connect CRE California, California): Development-stage terms detected: construction_start, redevelopment. Primary topic set to development_pipeline; confidence low.
- 35 homes take shape at 2434 Birkdale Ave in Frogtown (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- High Street Greenlit for 350 Atlanta Apartment Units (Connect CRE Atlanta, Atlanta / Georgia): Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- Mixed-use project nears completion at 3727 S. Robertson Blvd. in Culver City (Urbanize LA, National): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- Share of Apartments Built in Buildings with 50+ Units Moves Higher in 2025 (NAHB Eye on Housing - Multifamily, Other / Unknown): Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- Declining Conditions for Multifamily Missing Middle (NAHB Eye on Housing - Multifamily, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Multifamily Missing Middle Falls Back (NAHB Eye on Housing - Multifamily, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Shorter Apartment Construction Time in 2025 (NAHB Eye on Housing - Multifamily, Other / Unknown): Development-stage terms detected: delivery, permit. Primary topic set to development_pipeline; confidence low.
- Institutional Property Advisors Closes Multifamily Property Portfolio Sale in Connecticut (Yield PRO, Connecticut): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Castellan Real Estate Partners Breaks Ground on Affordable Housing Development in Pasadena (REBusiness Online, California): Development-stage terms detected: construction_start. Primary topic set to development_pipeline; confidence low.
- Essex Realty Group Markets Renovated 10-Unit Apartment Building in Lakeview (Connect CRE Apartments, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Greystar Adds 317 Units to Atlanta-Area Portfolio (Connect CRE Atlanta, Atlanta / Georgia): Capital event keywords detected: acquisition. Primary topic set to transaction_market; confidence low.
- AI, Automation & the Future of Multifamily Finance (Multifamily Executive, Other / Unknown): Supply/demand terms detected: effective_rent_growth, supply_pressure. Primary topic set to supply_demand; confidence low.
- Additional low/unknown rows omitted: 18

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.