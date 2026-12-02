# Entity Resolution Report

Generated: 2026-12-02 18:01:13

- Total raw entities reviewed: 225
- Total canonical entities created: 65
- Possible duplicate entity groups: 10
- Weak matches needing review: 167
- Unknown entities needing review: 4

## Top Canonical Firms

- Unknown: 129 occurrence(s)
- Fannie Mae: 14 occurrence(s)
- JLL: 14 occurrence(s)
- Berkadia: 9 occurrence(s)
- CBRE: 9 occurrence(s)
- Blackstone: 8 occurrence(s)
- Merchants Capital: 7 occurrence(s)
- Walker & Dunlop: 7 occurrence(s)
- Alliance Residential: 6 occurrence(s)
- PNC Bank: 6 occurrence(s)

## Top Canonical Markets

- Los Angeles: 52 occurrence(s)
- Other / Unknown: 40 occurrence(s)
- Sun Belt: 33 occurrence(s)
- California: 25 occurrence(s)
- New York: 23 occurrence(s)
- Unknown: 17 occurrence(s)
- National: 7 occurrence(s)
- Southeast: 7 occurrence(s)
- Washington DC: 7 occurrence(s)
- South Florida: 6 occurrence(s)

## Possible Duplicate Entities

- Berkadia: Berkadia, Disposition / Exit - Washington DC - Berkadia Brokers Sale of 294-Unit Multifamily Community in Richmond, berkadia
- Blackstone: Blackstone, blackstone
- CBRE: CBRE, cbre
- California: Acquisition - California - Citra Investors Acquires Multifamily Property in Burbank, California for $8.7M, California, Entitlement / Permitting - California - Preliminary Permits For 3258 Stockton Boulevard in Oak Park, Sacramento, General Project Signal - California - $191m student housing complex starts work at UC Irvine, JV / Partnership - California - American Campus Communities Expands Partnership with UC Irvine, Office-to-Residential Conversion - California - The Oak Companies Provides $14.40M for Buena Park Hotel-to-Multifamily Conversion, San Diego
- Fannie Mae: Fannie Mae, fannie mae
- Freddie Mac: Freddie Mac, freddie mac
- JLL: Construction Financing - Other / Unknown - JLL Arranges $172M Construction Loan for Northern New Jersey Multifamily Project, JLL, Refinancing - New York City / New York - JLL Arranges $19.25M Refinancing for Long Island City Multifamily Property, jll
- Los Angeles: Acquisition - Atlanta / Georgia - ORIX Acquires Buckhead Apartments for $83M, Acquisition - Dallas / Texas - Frisco Apartments Sell Before Foreclosure Auction, Acquisition - Los Angeles / California - San Fernando Valley Multifamily Property Trades for $450K per Unit, Acquisition - Virginia - Blackfin, IEC and Inland make late-November apartment acquisitions, Atlanta / Georgia, Construction Financing - Miami / Florida - Joint Venture Lands $96M Construction Loan for 404-Unit Coconut Creek Project, Construction Financing - Miami / Florida - Lefferts Lands $60M Construction Loan for Miami Beach Condo, Construction Financing - New York City / New York - Slate Furnishes $166M Loan for Astoria Rentals, Construction Financing - Other / Unknown - LCOR Lands $243M Construction Loan for Jersey City Multifamily Tower, Dallas / Texas, Disposition / Exit - Atlanta / Georgia - Perimeter Center Rental Community Goes for $120M, Disposition / Exit - Los Angeles / California - L.A. City Council considers Measure ULA tax cut pilot for new housing developments, Disposition / Exit - Los Angeles / California - L.A. Multifamily Investment Activity Climbs 30% as Rents and Vacancy Hold Steady, Disposition / Exit - Los Angeles / California - Sherman Oaks Luxury Apartment Property Trades for $20.5M, Entitlement / Permitting - Los Angeles / California - Affordable housing on the rise at 1723 S. Corinth Ave. in Sawtelle, Entitlement / Permitting - Southeast - 34 apartments take shape at 4424 Slauson Ave. in Del Rey, General Project Signal - Arizona - Martens Development Begins Construction on Mixed-Use Apartment Community in Mesa, Arizona, General Project Signal - Atlanta / Georgia - 304-Unit Charlotte Rental Community Trades for $114.7M, General Project Signal - Atlanta / Georgia - Merchants Capital Secures $23.8M for Affordable Housing in Atlanta, JV / Partnership - Atlanta / Georgia - Morehouse, Spelman Debut $147M Student Housing Project, JV / Partnership - New York City / New York - Atlas Capital Buys Rockefeller’s 16 Dupont Street in Brooklyn’s Greenpoint for $350M, Los Angeles, Los Angeles / California, Office-to-Residential Conversion - Dallas / Texas - Crow Holdings Buys Another Development Site In Waltham: The Boston Deal Sheet, Office-to-Residential Conversion - Los Angeles / California - Office-to-housing conversion underway at 4727 Wilshire Blvd. in Hancock Park, Office-to-Residential Conversion - Other / Unknown - Boston-Area Office Site Slated for Apartments Changes Hands, Office-to-Residential Conversion - Washington DC - TF Cornerstone Closes $340M Loan to Convert Philadelphia’s Historic Wanamaker Building, Refinancing - California - Helaba Provides $155M Construction Takeout Loan for San Diego Apartments
- New York: Brooklyn, Disposition / Exit - New York City / New York - Signed Contracts for Manhattan Apartments Worth Over $5M Jump in November: Report, New York, New York City, New York City / New York, Queens
- Sun Belt: Atlanta, Austin, Austin / Texas, Construction Financing - Miami / Florida - RXR Lends $140M for Aventura Highrise Apartment Project, Dallas, JV / Partnership - Miami / Florida - S. Florida Apartment Developers Form Joint Venture, Miami, Miami / Florida, Phoenix, Sun Belt

## Weak Matches Needing Manual Review

- Acquisition - Florida - Equus Capital Partners Sells 304-Unit Ispira Apartments in Naples, Florida -> Acquisition - Florida - Equus Capital Partners Sells 304-Unit Ispira Apartments in Naples, Florida (40, relationship_graph.csv)
- Acquisition - Other / Unknown - Colliers Brokers $23.1M Sale of Boston Multifamily Portfolio -> Acquisition - Other / Unknown - Colliers Brokers $23.1M Sale of Boston Multifamily Portfolio (40, relationship_graph.csv)
- Acquisition - Texas - MMG Real Estate Arranges Sale of 120-Unit Apartment Complex in San Antonio -> Acquisition - Texas - MMG Real Estate Arranges Sale of 120-Unit Apartment Complex in San Antonio (40, relationship_graph.csv)
- Alliance Residential -> Alliance Residential (40, deal_pipeline.csv)
- Alliance Residential -> Alliance Residential (40, gp_intelligence.csv)
- Alliance Residential -> Alliance Residential (40, institutional_relationships.csv)
- Alliance Residential -> Alliance Residential (40, relationship_graph.csv)
- Alterra Property Group -> Alterra Property Group (40, gp_intelligence.csv)
- Alterra Property Group -> Alterra Property Group (40, institutional_relationships.csv)
- America -> America (40, deal_pipeline.csv)
- America -> America (40, relationship_graph.csv)
- Arizona -> Arizona (40, articles.csv)
- Arizona -> Arizona (40, deal_pipeline.csv)
- Arizona -> Arizona (40, regional_intelligence.csv)
- Arizona -> Arizona (40, relationship_graph.csv)

## Relationship Graph Improvement Notes

- Canonical source and target names are now written into relationship_graph.csv.
- Deal rows now include canonical GP/developer, lender, capital partner, and market fields.
- Weak and unknown entities should be reviewed before relying on multi-run network counts.

## Recommended Cleanup Actions

- Add confirmed aliases for repeated weak matches.
- Review unknown lender, capital partner, and project/deal entities.
- Expand the market alias dictionary when new submarkets appear repeatedly.
