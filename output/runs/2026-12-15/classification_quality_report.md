# Classification Quality Report

Generated: 2026-12-15 16:26:24

## Classification Summary

- Total articles classified: 75
- Topic distribution: development_pipeline: 18; transaction_market: 17; capital_markets: 10; supply_demand: 8; gp_activity: 7; macro_financing: 7; institutional_capital: 4; other: 4
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- development_pipeline: 18 article(s), high 0, medium 9, low 9, unknown 0. Top markets: Other / Unknown (7); California (2); Phoenix / Arizona (2); Los Angeles / California (1); Miami / Florida (1).
- transaction_market: 17 article(s), high 2, medium 11, low 4, unknown 0. Top markets: Phoenix / Arizona (3); Other / Unknown (2); California (2); New York City / New York (2); Dallas / Texas (2).
- capital_markets: 10 article(s), high 4, medium 6, low 0, unknown 0. Top markets: Miami / Florida (4); Other / Unknown (2); New York (1); Georgia (1); Atlanta / Georgia (1).
- supply_demand: 8 article(s), high 0, medium 0, low 8, unknown 0. Top markets: Other / Unknown (4); National (3); Atlanta / Georgia (1).
- gp_activity: 7 article(s), high 0, medium 0, low 0, unknown 7. Top markets: Other / Unknown (5); Atlanta / Georgia (1); Florida (1).
- macro_financing: 7 article(s), high 0, medium 0, low 1, unknown 6. Top markets: Los Angeles / California (3); Other / Unknown (3); Miami / Florida (1).
- institutional_capital: 4 article(s), high 1, medium 0, low 3, unknown 0. Top markets: Other / Unknown (2); Phoenix / Arizona (1); Los Angeles / California (1).
- other: 4 article(s), high 0, medium 0, low 0, unknown 4. Top markets: Santa Monica / California (1); San Francisco / California (1); Colorado (1); California (1).

## Low Confidence / Unknown Articles

- Terra, 1789 Land $94M Loan For WPB Apartments: The South Florida Deal Sheet (Bisnow, Miami / Florida): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- SoCal's priciest zip codes, Downtown Inglewood struggles, and more (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- City Planning Commission greenlights 250 apartments at 1350 N. Western Ave. in Hollywood (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: planning_commission. Primary topic set to development_pipeline; confidence low.
- 400-Unit Mesa, AZ Apartment Community Trades for $120M (Connect CRE Phoenix, Phoenix / Arizona): Capital event keywords detected: joint_venture, disposition. Primary topic set to institutional_capital; confidence low.
- Cityview, Groma Launch JV to Acquire Multifamily Assets in Boston, Los Angeles (Connect CRE California, Los Angeles / California): Capital event keywords detected: joint_venture. Primary topic set to institutional_capital; confidence low.
- Kennedy Wilson plans 100 apartments at 1543 7th St. in Santa Monica (Urbanize LA, Santa Monica / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Affordable housing breaks ground at 1756 Colorado Blvd. in Pasadena (Urbanize LA, Colorado): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: construction_start. Primary topic set to development_pipeline; confidence low.
- Meeting Today For Financing Oak Hill Apartments, San Quentin (SF YIMBY, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Formal Application For 55 Lapu-Lapu Street, SoMa, San Francisco (SF YIMBY, San Francisco / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Boston’s Office-to-Residential Program Extended Until 2028 (Connect CRE Apartments, Other / Unknown): Development-stage terms detected: entitlement, adaptive_reuse. Primary topic set to development_pipeline; confidence low.
- High Street Greenlit for 350 Atlanta Apartment Units (Connect CRE Atlanta, Atlanta / Georgia): Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- Elmington Group Picks Up Nashville Apartments for $70.25M (Connect CRE Apartments, Atlanta / Georgia): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Institutional Property Advisors Closes Multifamily Asset Sale in Tacoma (Yield PRO, Seattle): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- 334-Unit Luxury Apartment Community Opens at Phoenix Mall Redevelopment (Connect CRE Phoenix, Phoenix / Arizona): Development-stage terms detected: delivery, redevelopment. Primary topic set to development_pipeline; confidence low.
- McShane Construction to Bring 40 Affordable Apartments for Adults 55 and Over to Channahon Illinois (Yield PRO, Other / Unknown): Capital event keywords detected: joint_venture. Primary topic set to institutional_capital; confidence low.
- Marcus & Millichap Brokers $6.75M Sale of Multifamily Property on Florida’s Space Coast (Yield PRO, Florida): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Share of Apartments Built in Buildings with 50+ Units Moves Higher in 2025 (NAHB Eye on Housing - Multifamily, Other / Unknown): Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- Permits Filed For 1217 52nd Avenue in Melrose, Oakland (SF YIMBY, National): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: permit. Primary topic set to development_pipeline; confidence low.
- Declining Conditions for Multifamily Missing Middle (NAHB Eye on Housing - Multifamily, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Multifamily Missing Middle Falls Back (NAHB Eye on Housing - Multifamily, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Additional low/unknown rows omitted: 22

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.