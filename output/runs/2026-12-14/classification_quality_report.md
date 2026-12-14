# Classification Quality Report

Generated: 2026-12-14 10:30:40

## Classification Summary

- Total articles classified: 68
- Topic distribution: development_pipeline: 14; capital_markets: 13; transaction_market: 11; supply_demand: 8; gp_activity: 6; macro_financing: 6; institutional_capital: 5; other: 5
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- development_pipeline: 14 article(s), high 0, medium 4, low 10, unknown 0. Top markets: Other / Unknown (6); California (3); Los Angeles / California (1); Atlanta / Georgia (1); Phoenix / Arizona (1).
- capital_markets: 13 article(s), high 8, medium 5, low 0, unknown 0. Top markets: Miami / Florida (4); Virginia (2); Tampa / Florida (2); Washington DC (1); Atlanta / Georgia (1).
- transaction_market: 11 article(s), high 2, medium 4, low 5, unknown 0. Top markets: Phoenix / Arizona (2); Other / Unknown (2); Atlanta / Georgia (2); Los Angeles / California (1); Seattle (1).
- supply_demand: 8 article(s), high 0, medium 0, low 8, unknown 0. Top markets: Other / Unknown (3); National (3); New York City / New York (1); Austin / Texas (1).
- gp_activity: 6 article(s), high 0, medium 0, low 0, unknown 6. Top markets: Other / Unknown (5); Dallas / Texas (1).
- macro_financing: 6 article(s), high 0, medium 0, low 1, unknown 5. Top markets: Los Angeles / California (4); Other / Unknown (2).
- institutional_capital: 5 article(s), high 0, medium 3, low 2, unknown 0. Top markets: Phoenix / Arizona (2); Los Angeles / California (1); Dallas / Texas (1); Seattle (1).
- other: 5 article(s), high 0, medium 0, low 0, unknown 5. Top markets: Los Angeles / California (2); San Francisco / California (1); Atlanta / Georgia (1); Other / Unknown (1).

## Low Confidence / Unknown Articles

- SoCal's priciest zip codes, Downtown Inglewood struggles, and more (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- City Planning Commission greenlights 250 apartments at 1350 N. Western Ave. in Hollywood (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: planning_commission. Primary topic set to development_pipeline; confidence low.
- 100 apartments planned at 13488 W. Maxella Ave. in Del Rey (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- HVN Development plans 185 apartments at 5900 W. 85th Pl. in Westchester (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Waterton, Trammell Crow to Build 302-Unit Fort Worth Rental Community (Connect CRE Texas, Dallas / Texas): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- 400-Unit Mesa, AZ Apartment Community Trades for $120M (Connect CRE Phoenix, Phoenix / Arizona): Capital event keywords detected: joint_venture, disposition. Primary topic set to institutional_capital; confidence low.
- Cityview, Groma Launch JV to Acquire Multifamily Assets in Boston, Los Angeles (Connect CRE California, Los Angeles / California): Capital event keywords detected: joint_venture. Primary topic set to institutional_capital; confidence low.
- Six-Property Los Angeles Apartment Portfolio Sold in $19.65M Deal (Connect CRE California, Los Angeles / California): Capital event keywords detected: acquisition, disposition. Primary topic set to transaction_market; confidence low.
- Swenson Breaks Ground on $150M Affordable Housing Project in San Jose (Connect CRE California, California): Development-stage terms detected: construction_start, redevelopment. Primary topic set to development_pipeline; confidence low.
- Formal Application For 55 Lapu-Lapu Street, SoMa, San Francisco (SF YIMBY, San Francisco / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- High Street Greenlit for 350 Atlanta Apartment Units (Connect CRE Atlanta, Atlanta / Georgia): Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- JLB Partners Seeks To Start Work On Buckhead Apartments: The Atlanta Deal Sheet (Bisnow, Atlanta / Georgia): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Rendering vs. Reality: Apartments at 13126 Western Ave. in Gardena (Urbanize LA, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 334-Unit Luxury Apartment Community Opens at Phoenix Mall Redevelopment (Connect CRE Apartments, Phoenix / Arizona): Development-stage terms detected: delivery, redevelopment. Primary topic set to development_pipeline; confidence low.
- Burnham-Ward Properties, Intracorp to Develop Mixed-Use Project in Tustin, California (REBusiness Online, California): Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- 3650 Capital Provides Equity for Multifamily Adaptive Reuse Project in Mansfield, Massachusetts (REBusiness Online, Miami / Florida): Development-stage terms detected: adaptive_reuse. Primary topic set to development_pipeline; confidence low.
- Share of Apartments Built in Buildings with 50+ Units Moves Higher in 2025 (NAHB Eye on Housing - Multifamily, Other / Unknown): Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- Declining Conditions for Multifamily Missing Middle (NAHB Eye on Housing - Multifamily, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Multifamily Missing Middle Falls Back (NAHB Eye on Housing - Multifamily, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Rent Growth — Not Capital Markets — Will Carry NYC Multifamily in 2027 (Commercial Observer, New York City / New York): Supply/demand terms detected: effective_rent_growth. Primary topic set to supply_demand; confidence low.
- Additional low/unknown rows omitted: 22

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.