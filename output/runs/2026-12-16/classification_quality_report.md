# Classification Quality Report

Generated: 2026-12-16 10:06:10

## Classification Summary

- Total articles classified: 79
- Topic distribution: development_pipeline: 17; transaction_market: 17; capital_markets: 11; macro_financing: 8; supply_demand: 8; gp_activity: 7; institutional_capital: 6; other: 5
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- development_pipeline: 17 article(s), high 0, medium 8, low 9, unknown 0. Top markets: Other / Unknown (8); Atlanta / Georgia (2); Los Angeles / California (1); California (1); Colorado (1).
- transaction_market: 17 article(s), high 2, medium 9, low 6, unknown 0. Top markets: Other / Unknown (5); Miami / Florida (2); California (2); Phoenix / Arizona (2); Santa Monica / California (1).
- capital_markets: 11 article(s), high 5, medium 6, low 0, unknown 0. Top markets: Other / Unknown (3); Miami / Florida (3); Sun Belt (1); New York (1); Atlanta / Georgia (1).
- macro_financing: 8 article(s), high 0, medium 0, low 1, unknown 7. Top markets: Other / Unknown (4); Los Angeles / California (3); National (1).
- supply_demand: 8 article(s), high 0, medium 0, low 8, unknown 0. Top markets: Other / Unknown (4); National (3); Austin / Texas (1).
- gp_activity: 7 article(s), high 0, medium 0, low 0, unknown 7. Top markets: Other / Unknown (5); Los Angeles / California (1); Phoenix / Arizona (1).
- institutional_capital: 6 article(s), high 2, medium 0, low 4, unknown 0. Top markets: Other / Unknown (3); Phoenix / Arizona (1); Los Angeles / California (1); National (1).
- other: 5 article(s), high 0, medium 0, low 0, unknown 5. Top markets: Santa Monica / California (1); San Francisco / California (1); Other / Unknown (1); Colorado (1); California (1).

## Low Confidence / Unknown Articles

- Torchlight Investors Acquires Note Secured By Santa Monica Apartments For $245M (Bisnow, Santa Monica / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Capital event keywords detected: acquisition. Institutional activity terms detected: gp_acquisition. Primary topic set to transaction_market; confidence low.
- SoCal's priciest zip codes, Downtown Inglewood struggles, and more (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- City Planning Commission greenlights 250 apartments at 1350 N. Western Ave. in Hollywood (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: planning_commission. Primary topic set to development_pipeline; confidence low.
- Greystar, Merrimack College Complete Two Student Housing Projects in Metro Boston (REBusiness Online, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- 400-Unit Mesa, AZ Apartment Community Trades for $120M (Connect CRE Phoenix, Phoenix / Arizona): Capital event keywords detected: joint_venture, disposition. Primary topic set to institutional_capital; confidence low.
- Kennedy Wilson plans 100 apartments at 1543 7th St. in Santa Monica (Urbanize LA, Santa Monica / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Affordable housing breaks ground at 1756 Colorado Blvd. in Pasadena (Urbanize LA, Colorado): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: construction_start. Primary topic set to development_pipeline; confidence low.
- Meeting Today For Financing Oak Hill Apartments, San Quentin (SF YIMBY, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- Jones Street Completes Financing for Class A Multifamily in South Boston (Connect CRE Apartments, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- U.S. Poised for CRE Recovery in 2027, Led by Alternative Sectors: Brookfield (Commercial Observer, National): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Institutional activity terms detected: private_equity_activity. Primary topic set to institutional_capital; confidence low.
- Atto Properties Advances $118M Mixed-Use Development in L.A.’s Koreatown (Connect CRE, Los Angeles / California): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Formal Application For 55 Lapu-Lapu Street, SoMa, San Francisco (SF YIMBY, San Francisco / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Kidder Mathews Arranges $1.35M Sale of Highland Flats a 13-Unit Apartment Complex in Pasco Washington (Yield PRO, Other / Unknown): Capital event keywords detected: acquisition, disposition. Primary topic set to transaction_market; confidence low.
- High Street Greenlit for 350 Atlanta Apartment Units (Connect CRE Atlanta, Atlanta / Georgia): Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- Milhaus Spending $132M on High-End Bee Cave Rental Community (Connect CRE Texas, Austin / Texas): Supply/demand terms detected: effective_rent_growth. Primary topic set to supply_demand; confidence low.
- 334-Unit Luxury Apartment Community Opens at Phoenix Mall Redevelopment (Connect CRE Phoenix, Phoenix / Arizona): Development-stage terms detected: delivery, redevelopment. Primary topic set to development_pipeline; confidence low.
- McShane Construction to Bring 40 Affordable Apartments for Adults 55 and Over to Channahon Illinois (Yield PRO, Other / Unknown): Capital event keywords detected: joint_venture. Primary topic set to institutional_capital; confidence low.
- Share of Apartments Built in Buildings with 50+ Units Moves Higher in 2025 (NAHB Eye on Housing - Multifamily, Other / Unknown): Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- Permits Filed For 1217 52nd Avenue in Melrose, Oakland (SF YIMBY, National): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: permit. Primary topic set to development_pipeline; confidence low.
- Mill Creek Residential, Origin Investments Plan 380-Unit Development at Phoenix’s Paradise Valley Mall (Connect CRE Apartments, Phoenix / Arizona): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Additional low/unknown rows omitted: 27

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.