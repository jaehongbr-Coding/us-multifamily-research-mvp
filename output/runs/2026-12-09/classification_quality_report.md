# Classification Quality Report

Generated: 2026-12-09 07:30:13

## Classification Summary

- Total articles classified: 68
- Topic distribution: development_pipeline: 13; transaction_market: 12; gp_activity: 10; supply_demand: 8; institutional_capital: 7; capital_markets: 6; other: 5; research_data: 4
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- development_pipeline: 13 article(s), high 0, medium 7, low 6, unknown 0. Top markets: Other / Unknown (8); Miami / Florida (2); California (1); Texas (1); San Francisco / California (1).
- transaction_market: 12 article(s), high 4, medium 3, low 5, unknown 0. Top markets: Atlanta / Georgia (3); California (3); Other / Unknown (3); Los Angeles / California (2); Phoenix / Arizona (1).
- gp_activity: 10 article(s), high 0, medium 0, low 0, unknown 10. Top markets: Other / Unknown (5); Seattle (1); Atlanta / Georgia (1); Texas (1); Houston / Texas (1).
- supply_demand: 8 article(s), high 0, medium 1, low 7, unknown 0. Top markets: Other / Unknown (5); National (3).
- institutional_capital: 7 article(s), high 1, medium 3, low 3, unknown 0. Top markets: New York (2); Other / Unknown (1); Phoenix / Arizona (1); Texas (1); California (1).
- capital_markets: 6 article(s), high 2, medium 2, low 2, unknown 0. Top markets: California (3); Miami / Florida (1); Los Angeles / California (1); Other / Unknown (1).
- other: 5 article(s), high 0, medium 0, low 0, unknown 5. Top markets: Los Angeles / California (3); Santa Monica / California (1); San Francisco / California (1).
- research_data: 4 article(s), high 0, medium 0, low 0, unknown 4. Top markets: Los Angeles / California (2); Santa Monica / California (1); Southeast (1).
- macro_financing: 3 article(s), high 0, medium 0, low 0, unknown 3. Top markets: National (1); Phoenix / Arizona (1); Other / Unknown (1).

## Low Confidence / Unknown Articles

- Fresh look for proposed mixed-use project at 4135 Wilshire Blvd. in Windsor Square (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- The Affordability Crisis Nithya Raman Inherits (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 124-unit affordable housing complex planned at 1463 S. Wellesley Ave. in Sawtelle (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Student housing complex coming to Santa Monica College's Bundy campus (Urbanize LA, Santa Monica / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- 400-Unit Mesa, AZ Apartment Community Trades for $120M (Connect CRE Phoenix, Phoenix / Arizona): Capital event keywords detected: joint_venture, disposition. Primary topic set to institutional_capital; confidence low.
- Marcus & Millichap Encino Office Brokers Sale of Luxury Multifamily Property in Los Angeles (Yield PRO, Los Angeles / California): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Taller look revealed for high-rise at 1435 5th St. in Downtown Santa Monica (Urbanize LA, Santa Monica / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Monterey Park approves mixed-use project at 220 S. Atlantic Blvd. (Urbanize LA, Southeast): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- DevCo Underway on 272-Unit Affordable Housing Development in Olympia (Connect CRE Apartments, Seattle): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- 35 homes take shape at 2434 Birkdale Ave in Frogtown (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Multifamily Distress Prompts Collapse of Indiana Regional Bank (Commercial Observer, National): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Landmark, Peninsula Complete 700-Bed Student Housing Project Near Binghamton University (REBusiness Online, New York): Capital event keywords detected: joint_venture. Primary topic set to institutional_capital; confidence low.
- Increased Plans For 1528 Newcomb Avenue in Bayview, San Francisco (SF YIMBY, San Francisco / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- LAX people mover deal, Metro revised plans for Sepulveda rail line, and more (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Share of Apartments Built in Buildings with 50+ Units Moves Higher in 2025 (NAHB Eye on Housing - Multifamily, Other / Unknown): Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- Marcus & Millichap Brokers $19.65M Sale of Six-Property Multifamily Portfolio in Los Angeles (Yield PRO, Los Angeles / California): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Marcus & Millichap Capital Corporation Arranges Financing for Phoenix Multifamily Townhome Community (Yield PRO, Phoenix / Arizona): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Declining Conditions for Multifamily Missing Middle (NAHB Eye on Housing - Multifamily, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Multifamily Missing Middle Falls Back (NAHB Eye on Housing - Multifamily, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- McShane Construction Company Completes 248-Unit Luxury Apartment Residence in West Allis Wisconsin (Yield PRO, Other / Unknown): Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- Additional low/unknown rows omitted: 25

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.