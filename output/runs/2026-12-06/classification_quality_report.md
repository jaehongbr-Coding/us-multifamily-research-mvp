# Classification Quality Report

Generated: 2026-12-06 03:42:50

## Classification Summary

- Total articles classified: 66
- Topic distribution: transaction_market: 15; institutional_capital: 11; development_pipeline: 9; capital_markets: 8; gp_activity: 7; supply_demand: 7; other: 5; macro_financing: 2
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- transaction_market: 15 article(s), high 3, medium 6, low 6, unknown 0. Top markets: Atlanta / Georgia (3); San Francisco / California (2); National (2); Other / Unknown (1); Seattle (1).
- institutional_capital: 11 article(s), high 2, medium 5, low 4, unknown 0. Top markets: Other / Unknown (5); California (2); Washington DC (1); Phoenix / Arizona (1); Miami / Florida (1).
- development_pipeline: 9 article(s), high 3, medium 3, low 3, unknown 0. Top markets: Other / Unknown (7); San Francisco / California (1); National (1).
- capital_markets: 8 article(s), high 1, medium 7, low 0, unknown 0. Top markets: Miami / Florida (2); Other / Unknown (2); New York City / New York (1); Atlanta / Georgia (1); Florida (1).
- gp_activity: 7 article(s), high 0, medium 0, low 0, unknown 7. Top markets: Other / Unknown (5); Seattle (1); National (1).
- supply_demand: 7 article(s), high 0, medium 1, low 6, unknown 0. Top markets: Other / Unknown (4); National (2); California (1).
- other: 5 article(s), high 0, medium 0, low 0, unknown 5. Top markets: Los Angeles / California (3); Southeast (1); California (1).
- macro_financing: 2 article(s), high 0, medium 0, low 0, unknown 2. Top markets: Los Angeles / California (1); Other / Unknown (1).
- research_data: 2 article(s), high 0, medium 0, low 0, unknown 2. Top markets: Santa Monica / California (1); Southeast (1).

## Low Confidence / Unknown Articles

- Student housing complex coming to Santa Monica College's Bundy campus (Urbanize LA, Santa Monica / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Empirically, what’s going on with Measure ULA? (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Office-to-housing conversion underway at 4727 Wilshire Blvd. in Hancock Park (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 34 apartments take shape at 4424 Slauson Ave. in Del Rey (Urbanize LA, Southeast): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Apartments Proposed For 3888 7th Avenue, Sacramento (SF YIMBY, California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- New Building Permits Filed For Backyard Apartments at 241 Dolores Street, San Francisco (SF YIMBY, San Francisco / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: permit. Primary topic set to development_pipeline; confidence low.
- $110M in Financing, JV Equity Secured for Plainfield Apartment Project (Connect CRE Apartments, Other / Unknown): Capital event keywords detected: joint_venture. Primary topic set to institutional_capital; confidence low.
- 400-Unit Mesa, AZ Apartment Community Trades for $120M (Connect CRE Phoenix, Phoenix / Arizona): Capital event keywords detected: joint_venture, disposition. Primary topic set to institutional_capital; confidence low.
- Framingham Apartments Trade to Institutional Buyer for Reported $95 Million (Connect CRE, Other / Unknown): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Monterey Park approves mixed-use project at 220 S. Atlantic Blvd. (Urbanize LA, Southeast): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Rubicon Partners Acquires 179 Units In Hayes Valley: The San Francisco Deal Sheet (Bisnow, San Francisco / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Capital event keywords detected: acquisition. Institutional activity terms detected: gp_acquisition. Primary topic set to transaction_market; confidence low.
- LAX people mover deal, Metro revised plans for Sepulveda rail line, and more (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Legacy Partners, Silverpeak to Break Ground on 170-Unit Seattle Development (Connect CRE, Seattle): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Share of Apartments Built in Buildings with 50+ Units Moves Higher in 2025 (NAHB Eye on Housing - Multifamily, Other / Unknown): Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- ICON Real Estate Closes Sale of Bergen County Garden Apartments (Connect CRE Apartments, New York): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Declining Conditions for Multifamily Missing Middle (NAHB Eye on Housing - Multifamily, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Multifamily Missing Middle Falls Back (NAHB Eye on Housing - Multifamily, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Colliers Announces Sale of 188-Unit Multifamily Apartments in Plano Texas (Yield PRO, Texas): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Shorter Apartment Construction Time in 2025 (NAHB Eye on Housing - Multifamily, Other / Unknown): Development-stage terms detected: delivery, permit. Primary topic set to development_pipeline; confidence low.
- Madison Capital Group Launches $500M Opportunity Zone 2.0 Fund (Yield PRO, National): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Additional low/unknown rows omitted: 15

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.