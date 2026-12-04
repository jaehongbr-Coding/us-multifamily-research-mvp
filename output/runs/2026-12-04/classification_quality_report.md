# Classification Quality Report

Generated: 2026-12-04 11:27:41

## Classification Summary

- Total articles classified: 70
- Topic distribution: transaction_market: 18; development_pipeline: 11; institutional_capital: 10; gp_activity: 8; capital_markets: 7; supply_demand: 7; other: 5; macro_financing: 3
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- transaction_market: 18 article(s), high 2, medium 12, low 4, unknown 0. Top markets: Atlanta / Georgia (4); Phoenix / Arizona (3); Texas (2); Other / Unknown (2); Tampa / Florida (1).
- development_pipeline: 11 article(s), high 1, medium 4, low 6, unknown 0. Top markets: Other / Unknown (6); Austin / Texas (2); San Francisco / California (1); Seattle (1); National (1).
- institutional_capital: 10 article(s), high 3, medium 5, low 2, unknown 0. Top markets: California (3); Other / Unknown (2); Phoenix / Arizona (1); New York (1); New York City / New York (1).
- gp_activity: 8 article(s), high 0, medium 0, low 0, unknown 8. Top markets: Other / Unknown (6); Los Angeles / California (1); Colorado (1).
- capital_markets: 7 article(s), high 3, medium 3, low 1, unknown 0. Top markets: Miami / Florida (3); National (1); New York City / New York (1); Other / Unknown (1); California (1).
- supply_demand: 7 article(s), high 1, medium 0, low 6, unknown 0. Top markets: Other / Unknown (3); National (2); Los Angeles / California (1); Atlanta / Georgia (1).
- other: 5 article(s), high 0, medium 0, low 0, unknown 5. Top markets: Los Angeles / California (2); Southeast (1); Other / Unknown (1); Texas (1).
- macro_financing: 3 article(s), high 0, medium 0, low 0, unknown 3. Top markets: Los Angeles / California (1); Phoenix / Arizona (1); Other / Unknown (1).
- research_data: 1 article(s), high 0, medium 0, low 0, unknown 1. Top markets: Los Angeles / California (1).

## Low Confidence / Unknown Articles

- Greystar Buys Atlantic Station Apartment Complex: The Atlanta Deal Sheet (Bisnow, Atlanta / Georgia): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Capital event keywords detected: acquisition. Primary topic set to transaction_market; confidence low.
- Empirically, what’s going on with Measure ULA? (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Office-to-housing conversion underway at 4727 Wilshire Blvd. in Hancock Park (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 34 apartments take shape at 4424 Slauson Ave. in Del Rey (Urbanize LA, Southeast): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Affordable housing on the rise at 1723 S. Corinth Ave. in Sawtelle (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Developer retools plan for mixed-use project at 10003 Washington Blvd. in Palms (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- New Building Permits Filed For Backyard Apartments at 241 Dolores Street, San Francisco (SF YIMBY, San Francisco / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: permit. Primary topic set to development_pipeline; confidence low.
- Trammell Crow Residential Breaks Ground on First Phase of Braintree Project (Connect CRE Apartments, Other / Unknown): Development-stage terms detected: construction_start. Primary topic set to development_pipeline; confidence low.
- 400-Unit Mesa, AZ Apartment Community Trades for $120M (Connect CRE Apartments, Phoenix / Arizona): Capital event keywords detected: joint_venture, disposition. Primary topic set to institutional_capital; confidence low.
- LV Collective to Break Ground on 537-Bed Student Housing Development Near University of Colorado (REBusiness Online, Colorado): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- ICON Real Estate Closes Sale of Bergen County Garden Apartments (Connect CRE, New York): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Helio Lands $85M Refinance For Palms Mixed-Use (Bisnow, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Capital event keywords detected: refinancing. Primary topic set to capital_markets; confidence low.
- ICON Real Estate Advisors Brokers $21M Sale of Hammel Gardens in Bergen County New Jersey (Yield PRO, Other / Unknown): Capital event keywords detected: acquisition, disposition. Primary topic set to transaction_market; confidence low.
- C.E. John Breaks Ground on Portland Mixed-Use Development (Connect CRE Apartments, Seattle): Development-stage terms detected: construction_start. Primary topic set to development_pipeline; confidence low.
- Share of Apartments Built in Buildings with 50+ Units Moves Higher in 2025 (NAHB Eye on Housing - Multifamily, Other / Unknown): Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- NexMetro to Open 129-Unit Build-to-Rent Community in Northeast Georgia (REBusiness Online, Atlanta / Georgia): Supply/demand terms detected: effective_rent_growth. Primary topic set to supply_demand; confidence low.
- Marcus & Millichap Capital Corporation Arranges $11.8M Financing for Phoenix Multifamily Property (Yield PRO, Phoenix / Arizona): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Declining Conditions for Multifamily Missing Middle (NAHB Eye on Housing - Multifamily, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Multifamily Missing Middle Falls Back (NAHB Eye on Housing - Multifamily, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Shorter Apartment Construction Time in 2025 (NAHB Eye on Housing - Multifamily, Other / Unknown): Development-stage terms detected: delivery, permit. Primary topic set to development_pipeline; confidence low.
- Additional low/unknown rows omitted: 16

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.