# Classification Quality Report

Generated: 2026-12-01 11:31:08

## Classification Summary

- Total articles classified: 76
- Topic distribution: transaction_market: 21; development_pipeline: 12; capital_markets: 10; gp_activity: 8; institutional_capital: 7; macro_financing: 7; supply_demand: 6; research_data: 3
- Classification is rule-based and conservative. Low or unknown labels should be treated as review queues, not failures.

## Topic Distribution

- transaction_market: 21 article(s), high 2, medium 5, low 14, unknown 0. Top markets: Los Angeles / California (4); Atlanta / Georgia (3); Seattle (2); Other / Unknown (2); Florida (2).
- development_pipeline: 12 article(s), high 0, medium 5, low 7, unknown 0. Top markets: Other / Unknown (6); Los Angeles / California (1); Houston / Texas (1); New York (1); Austin / Texas (1).
- capital_markets: 10 article(s), high 3, medium 6, low 1, unknown 0. Top markets: Miami / Florida (4); New York City / New York (2); Other / Unknown (2); Louisville / Kentucky (1); New York (1).
- gp_activity: 8 article(s), high 0, medium 0, low 0, unknown 8. Top markets: Other / Unknown (6); Los Angeles / California (1); New York (1).
- institutional_capital: 7 article(s), high 2, medium 1, low 4, unknown 0. Top markets: New York City / New York (1); National (1); Texas (1); Miami / Florida (1); California (1).
- macro_financing: 7 article(s), high 0, medium 0, low 1, unknown 6. Top markets: Other / Unknown (3); National (2); Los Angeles / California (1); Colorado (1).
- supply_demand: 6 article(s), high 0, medium 0, low 6, unknown 0. Top markets: Other / Unknown (4); National (2).
- research_data: 3 article(s), high 0, medium 0, low 0, unknown 3. Top markets: California (1); Los Angeles / California (1); Other / Unknown (1).
- other: 2 article(s), high 0, medium 0, low 0, unknown 2. Top markets: Los Angeles / California (1); San Francisco / California (1).

## Low Confidence / Unknown Articles

- Marcus & Millichap Arranges $7.15M Sale of Golden View Apartments in San Diego (Yield PRO, California): Capital event keywords detected: disposition. Primary topic set to transaction_market; confidence low.
- UDR Buys Framingham Apartment Complex For $95M (Bisnow, Colorado): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. Capital event keywords detected: acquisition. Primary topic set to transaction_market; confidence low.
- Developer retools plan for mixed-use project at 10003 Washington Blvd. in Palms (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- L.A. City Council considers Measure ULA tax cut pilot for new housing developments (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- $191m student housing complex starts work at UC Irvine (Urbanize LA, California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- New look for Metro joint development at 675 S. Crenshaw Blvd. (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- OC Investor Group Buys Two Apartment Properties in Venice (Connect CRE California, Los Angeles / California): Capital event keywords detected: acquisition, disposition. Primary topic set to transaction_market; confidence low.
- Marcus & Millichap Brokers Vintage Multifamily Sale in Wheat Ridge Colorado (Yield PRO, Colorado): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to macro_financing; confidence unknown.
- HTG Opens Doors to 101-Unit Houston Mixed-Income Housing Project (Connect CRE Texas, Houston / Texas): Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- Yellowstone Plans 195 Apartments at Former Maxwell Hotel in Midtown East (Commercial Observer, New York City / New York): Institutional activity terms detected: private_equity_activity. Primary topic set to institutional_capital; confidence low.
- KeyCorp Invests in MMG Real Estate Advisors to Build Investment Sales, Financing Platform (Connect CRE, National): Capital event keywords detected: joint_venture. Primary topic set to institutional_capital; confidence low.
- JV Building $128M San Antonio Affordable Housing Venture (Connect CRE, Texas): Capital event keywords detected: joint_venture. Primary topic set to institutional_capital; confidence low.
- Report: L.A. ranks fifth nationally for new apartment construction (Urbanize LA, Los Angeles / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to research_data; confidence unknown.
- David Brecher Buys Queens Apartment Building for $32M (Commercial Observer, New York City / New York): Capital event keywords detected: acquisition. Primary topic set to transaction_market; confidence low.
- Developer Pitches 420 Apartment Units To Replace Raleigh Single-Family Home (Bisnow, New York): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to gp_activity; confidence unknown.
- JV Closes on $38.4M Refi for Fort Lauderdale Mixed-Use Venture (Connect CRE South Florida, Miami / Florida): Capital event keywords detected: refinancing, joint_venture. Primary topic set to capital_markets; confidence low.
- 2026 Apartment Reappraisals Cut Values by a Third (Commercial Observer, National): Financing type keywords detected: cmbs. Primary topic set to macro_financing; confidence low.
- Office-to-Housing Conversion Proposed For 372-398 Hayes Street, San Francisco (SF YIMBY, San Francisco / California): Limited/paywalled article; classification is based on title, URL, source, and available lead text only. No clear rule-based event keyword was detected. Primary topic set to other; confidence unknown.
- Share of Apartments Built in Buildings with 50+ Units Moves Higher in 2025 (NAHB Eye on Housing - Multifamily, Other / Unknown): Development-stage terms detected: delivery. Primary topic set to development_pipeline; confidence low.
- Frisco Apartments Sell Before Foreclosure Auction (Connect CRE Apartments, Dallas / Texas): Capital event keywords detected: acquisition. Primary topic set to transaction_market; confidence low.
- Additional low/unknown rows omitted: 32

## Data Quality Notes

- Source summaries and RSS snippets can be thin, so some articles remain low confidence until full context is available.
- Similar financing and transaction language can overlap; detailed fields should be read together rather than as one definitive label.
- Market labels remain conservative when geography is not explicit.

## Recommended Rule Improvements

- Review low-confidence rows after several runs and add source-specific terms only when repeated misclassification is visible.
- Add sponsor/lender dictionaries gradually as relationship intelligence matures.
- Keep broad words such as multifamily, housing, and property from driving development classification by themselves.