# Classification Quality Report

Generated: 2026-12-22 03:42:52

## Classification Summary

- Total articles classified: 81
- Topic distribution: transaction_market: 22; development_pipeline: 17; supply_demand: 11; gp_activity: 8; capital_markets: 7; other: 6; institutional_capital: 4; macro_financing: 3
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- transaction_market: 22 article(s), high 7, medium 8, low 7, unknown 0. Top markets: Atlanta / Georgia (3); California (3); Phoenix / Arizona (2); Seattle (2); Washington DC (2).
- development_pipeline: 17 article(s), high 1, medium 7, low 9, unknown 0. Top markets: Other / Unknown (9); Miami / Florida (3); Los Angeles / California (1); Sun Belt (1); California (1).
- supply_demand: 11 article(s), high 0, medium 0, low 11, unknown 0. Top markets: National (5); Other / Unknown (5); Dallas / Texas (1).
- gp_activity: 8 article(s), high 0, medium 0, low 0, unknown 8. Top markets: Other / Unknown (4); National (2); Tennessee (1); Phoenix / Arizona (1).
- capital_markets: 7 article(s), high 4, medium 3, low 0, unknown 0. Top markets: Tampa / Florida (1); Connecticut (1); New York (1); Miami / Florida (1); Atlanta / Georgia (1).
- other: 6 article(s), high 0, medium 0, low 0, unknown 6. Top markets: San Francisco / California (3); Los Angeles / California (2); Beverly Hills / California (1).
- institutional_capital: 4 article(s), high 0, medium 2, low 2, unknown 0. Top markets: New York (1); Los Angeles / California (1); Miami / Florida (1); Phoenix / Arizona (1).
- macro_financing: 3 article(s), high 0, medium 0, low 0, unknown 3. Top markets: Other / Unknown (3).
- research_data: 3 article(s), high 0, medium 0, low 0, unknown 3. Top markets: Los Angeles / California (2); Other / Unknown (1).

## Low Confidence / Unknown Articles

- Cortland Sells Kendall Apartments For $134M: The South Florida Deal Sheet (Bisnow, Atlanta / Georgia): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Capital event keywords detected: disposition. Institutional activity terms detected: gp_disposition. Primary topic set to transaction_market; confidence low.
- Domain, LXMD Close on Financing for Next Phase of Greenpoint Landing (Connect CRE, New York): Capital event keywords detected: joint_venture. Primary topic set to institutional_capital; confidence low.
- Affordable housing slated for 431 S. Crocker St. in DTLA (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Affordable housing under construction at 11943 Culver Blvd. in Del Rey (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: under_construction. Primary topic set to development_pipeline; confidence low.
- OC Streetcar completion nears, Destination Crenshaw lawsuit, and more (Urbanize LA, Miami / Florida): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- 12-story housing complex proposed at 845 N. Alfred St. in Beverly Grove (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- State awards more than $300M for L.A. area affordable housing projects (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- L.A. Should Build Ambitious Housing for Vets on its VA Campus (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Northwind Closes $77.5M Financing for Biscayne Bay Condos/Hotel (Connect CRE Apartments, Miami / Florida): Development-stage terms detected: redevelopment. Primary topic set to development_pipeline; confidence low.
- 400-Unit Mesa, AZ Apartment Community Trades for $120M (Connect CRE Phoenix, Phoenix / Arizona): Capital event keywords detected: joint_venture, disposition. Primary topic set to institutional_capital; confidence low.
- Mixed-use building underway at 7111 W. Manchester Ave. in Westchester (Urbanize LA, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Building Permit Filed For 1223 33rd Avenue, Oakland (SF YIMBY, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: permit. Primary topic set to development_pipeline; confidence low.
- TruAmerica Plans Multifamily Building In South San Francisco: The Bay Area Deal Sheet (Bisnow, San Francisco / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Softer Markets, Slower Starts: Rates, Supply and the Road Ahead (NMHC News, National): Supply/demand terms detected: supply_pressure. Primary topic set to supply_demand; confidence low.
- 3 multifamily projects start in Seattle, Chicago, Tennessee (Multifamily Dive, Tennessee): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- Marcus & Millichap Brokers Sale, Arranges Financing for Lake Highlands Apartment Sale (Connect CRE Texas, Dallas / Texas): Supply/demand terms detected: occupancy. Primary topic set to supply_demand; confidence low.
- High Street Greenlit for 350 Atlanta Apartment Units (Connect CRE Atlanta, Atlanta / Georgia): Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- Multifamily transactions nose-dived 47% YOY in November (Multifamily Dive, Other / Unknown): No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- 334-Unit Luxury Apartment Community Opens at Phoenix Mall Redevelopment (Connect CRE Phoenix, Phoenix / Arizona): Development-stage terms detected: delivery, redevelopment. Primary topic set to development_pipeline; confidence low.
- Harborline Apartments Now Pre-Leasing in Chicago’s East Lakeview Neighborhood (Connect CRE, Other / Unknown): Development-stage terms detected: adaptive_reuse. Primary topic set to development_pipeline; confidence low.
- Additional low/unknown rows omitted: 29

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.