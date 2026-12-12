# Classification Quality Report

Generated: 2026-12-12 12:11:44

## Classification Summary

- Total articles classified: 72
- Topic distribution: development_pipeline: 17; capital_markets: 14; transaction_market: 10; institutional_capital: 8; supply_demand: 7; gp_activity: 6; other: 5; macro_financing: 4
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- development_pipeline: 17 article(s), high 0, medium 4, low 13, unknown 0. Top markets: Other / Unknown (6); California (3); National (2); Los Angeles / California (1); Georgia (1).
- capital_markets: 14 article(s), high 8, medium 5, low 1, unknown 0. Top markets: Miami / Florida (4); National (2); Arizona (1); Washington DC (1); Virginia (1).
- transaction_market: 10 article(s), high 2, medium 3, low 5, unknown 0. Top markets: Los Angeles / California (2); Atlanta / Georgia (2); Phoenix / Arizona (1); Other / Unknown (1); Seattle (1).
- institutional_capital: 8 article(s), high 2, medium 3, low 3, unknown 0. Top markets: Los Angeles / California (4); Phoenix / Arizona (2); Dallas / Texas (1); Seattle (1).
- supply_demand: 7 article(s), high 0, medium 0, low 7, unknown 0. Top markets: Other / Unknown (3); National (3); New York City / New York (1).
- gp_activity: 6 article(s), high 0, medium 0, low 0, unknown 6. Top markets: Other / Unknown (5); Dallas / Texas (1).
- other: 5 article(s), high 0, medium 0, low 0, unknown 5. Top markets: Los Angeles / California (2); Other / Unknown (2); Atlanta / Georgia (1).
- macro_financing: 4 article(s), high 0, medium 0, low 1, unknown 3. Top markets: Other / Unknown (2); Los Angeles / California (2).
- research_data: 1 article(s), high 0, medium 0, low 0, unknown 1. Top markets: Los Angeles / California (1).

## Low Confidence / Unknown Articles

- Los Angeles, Boston Investment Firms Enter $750M Multifamily Joint Venture (Bisnow, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Capital event keywords detected: joint_venture. Primary topic set to institutional_capital; confidence low.
- City Planning Commission greenlights 250 apartments at 1350 N. Western Ave. in Hollywood (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: planning_commission. Primary topic set to development_pipeline; confidence low.
- 100 apartments planned at 13488 W. Maxella Ave. in Del Rey (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- HVN Development plans 185 apartments at 5900 W. 85th Pl. in Westchester (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Fresh look for proposed mixed-use project at 4135 Wilshire Blvd. in Windsor Square (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- Waterton, Trammell Crow to Build 302-Unit Fort Worth Rental Community (Connect CRE Texas, Dallas / Texas): No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- 400-Unit Mesa, AZ Apartment Community Trades for $120M (Connect CRE Phoenix, Phoenix / Arizona): Capital event keywords detected: joint_venture, disposition. Primary topic set to institutional_capital; confidence low.
- Cityview, Groma Launch JV to Acquire Multifamily Assets in Boston, Los Angeles (Connect CRE California, Los Angeles / California): Capital event keywords detected: joint_venture. Primary topic set to institutional_capital; confidence low.
- Six-Property Los Angeles Apartment Portfolio Sold in $19.65M Deal (Connect CRE California, Los Angeles / California): Capital event keywords detected: acquisition, disposition. Primary topic set to transaction_market; confidence low.
- JLL Arranges $66M Refinancing for The Kavista in The Village of El Portal (Yield PRO, Miami / Florida): Capital event keywords detected: refinancing. Primary topic set to capital_markets; confidence low.
- Woodfield Development Closes Financing and Breaks Ground on North River in Sandy Springs (Yield PRO, Georgia): Development-stage terms detected: construction_start, redevelopment. Primary topic set to development_pipeline; confidence low.
- Marcus & Millichap Brokers $16.09M Sale of 75-Unit Multifamily Property in Los Angeles (Yield PRO, Los Angeles / California): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- Swenson Breaks Ground on $150M Affordable Housing Project in San Jose (Connect CRE California, California): Development-stage terms detected: construction_start, redevelopment. Primary topic set to development_pipeline; confidence low.
- High Street Greenlit for 350 Atlanta Apartment Units (Connect CRE Atlanta, Atlanta / Georgia): Development-stage terms detected: entitlement, zoning. Primary topic set to development_pipeline; confidence low.
- JLB Partners Seeks To Start Work On Buckhead Apartments: The Atlanta Deal Sheet (Bisnow, Atlanta / Georgia): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Rendering vs. Reality: Apartments at 13126 Western Ave. in Gardena (Urbanize LA, Other / Unknown): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- 334-Unit Luxury Apartment Community Opens at Phoenix Mall Redevelopment (Connect CRE Apartments, Phoenix / Arizona): Development-stage terms detected: delivery, redevelopment. Primary topic set to development_pipeline; confidence low.
- Mixed-use project nears completion at 3727 S. Robertson Blvd. in Culver City (Urbanize LA, National): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- Burnham-Ward Properties, Intracorp to Develop Mixed-Use Project in Tustin, California (REBusiness Online, California): Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- 3650 Capital Provides Equity for Multifamily Adaptive Reuse Project in Mansfield, Massachusetts (REBusiness Online, Miami / Florida): Development-stage terms detected: adaptive_reuse. Primary topic set to development_pipeline; confidence low.
- Additional low/unknown rows omitted: 25

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.