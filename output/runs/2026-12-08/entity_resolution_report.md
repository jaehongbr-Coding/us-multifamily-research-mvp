# Entity Resolution Report

Generated: 2026-12-08 08:02:07

- Total raw entities reviewed: 225
- Total canonical entities created: 64
- Possible duplicate entity groups: 9
- Weak matches needing review: 171
- Unknown entities needing review: 4

## Top Canonical Firms

- Unknown: 115 occurrence(s)
- CBRE: 16 occurrence(s)
- Marcus & Millichap: 14 occurrence(s)
- Walker & Dunlop: 13 occurrence(s)
- Freddie Mac: 9 occurrence(s)
- IPA: 9 occurrence(s)
- JLL: 8 occurrence(s)
- Fannie Mae: 7 occurrence(s)
- Greystar: 6 occurrence(s)
- RXR: 6 occurrence(s)

## Top Canonical Markets

- Other / Unknown: 46 occurrence(s)
- Sun Belt: 40 occurrence(s)
- Los Angeles: 39 occurrence(s)
- California: 28 occurrence(s)
- Unknown: 19 occurrence(s)
- New York: 16 occurrence(s)
- Southeast: 11 occurrence(s)
- National: 5 occurrence(s)
- Connecticut: 4 occurrence(s)
- Georgia: 4 occurrence(s)

## Possible Duplicate Entities

- CBRE: Acquisition - New York City / New York - CBRE Brokers $30M Sale of Brooklyn Apartment Building, CBRE, cbre
- California: Acquisition - California - Advanced Real Estate Buys Santa Ana Apartment Community for $25.5M, Acquisition - California - PEF Advisors Acquires 59-Unit Affordable Senior Housing Community in Buena Park, California, Construction Financing - California - Mecah Ventures Scores $111M in Construction Money for Bay Area Mixed-Use Project, Entitlement / Permitting - Santa Monica / California - Student housing complex coming to Santa Monica College's Bundy campus, General Project Signal - Santa Monica / California - Taller look revealed for high-rise at 1435 5th St. in Downtown Santa Monica, San Francisco / California, Santa Monica / California
- Fannie Mae: Fannie Mae, fannie mae
- Freddie Mac: Freddie Mac, freddie mac
- Greystar: Acquisition - Atlanta / Georgia - Greystar Adds 317 Units to Atlanta-Area Portfolio, Greystar
- JLL: JLL, jll
- Los Angeles: Acquisition - Atlanta / Georgia - ORIX Acquires Buckhead Apartments for $83M, Acquisition - Los Angeles / California - Marcus & Millichap Brokers $5.2M Sale of Multifamily Development Site in Los Angeles, Atlanta / Georgia, Construction Financing - Miami / Florida - NR Investments Lands $130M to Build Miami Residential Tower, Disposition / Exit - Atlanta / Georgia - Perimeter Center Rental Community Goes for $120M, Disposition / Exit - Georgia - A View From the Southeast: Why Retail Became Everyone’s Favorite Asset Class Again, Disposition / Exit - Los Angeles / California - Empirically, what’s going on with Measure ULA?, Disposition / Exit - Los Angeles / California - Marcus & Millichap Closes Luxury Multifamily Asset Sale in Sherman Oaks California, Disposition / Exit - Other / Unknown - Northmarq Brokers Sale of Newly Built Class A Multifamily Property in Lawrence Kansas, Entitlement / Permitting - Los Angeles / California - 35 homes take shape at 2434 Birkdale Ave in Frogtown, Entitlement / Permitting - Other / Unknown - Multifamily housing approved at 13444 Camilla St. in Whittier, Entitlement / Permitting - San Francisco / California - Building Permits Filed For Laurel Landing, Approved Affordable Housing in Menlo Park, Entitlement / Permitting - Southeast - Monterey Park approves mixed-use project at 220 S. Atlantic Blvd., General Project Signal - Los Angeles / California - LAX people mover deal, Metro revised plans for Sepulveda rail line, and more, General Project Signal - Other / Unknown - Northmarq’s Debt + Equity Team Arranges $26.1M in Financing for Class A multifamily Commun..., General Project Signal - West Palm Beach / Florida - Woodfield, Flagler Realty Deliver Apartment Community in West Palm Beach Anchored by Trade..., JV / Partnership - Atlanta / Georgia - Morehouse, Spelman Debut $147M Student Housing Project, JV / Partnership - California - Valiance Capital and ArrowMark Partners Acquire Berkeley Student Housing Portfolio, Los Angeles, Los Angeles / California, Modular / Construction Innovation - National - How 2026 policy decisions are shaping modular multifamily development in 2027
- New York: New York, New York City, New York City / New York, Office-to-Residential Conversion - New York - Vanbarton Closes On $132M Acquisition, Loan For Back Bay Conversion, Refinancing - New York City / New York - Dwight Investment Management Provides $42M Loan for Refinancing of College Station Apartme...
- Sun Belt: Acquisition - Miami / Florida - Miami Heat's Giannis Antetokounmpo Acquires Third Chicago Apartment Building In 2026, Acquisition - Phoenix / Arizona - ColRich Acquires 576-Unit Mesa Apartment Community for $92.9M, Atlanta, Austin, Construction Financing - Miami / Florida - RXR Lends $140M for Aventura Highrise Apartment Project, Dallas, General Project Signal - Sun Belt - Banks’ Apartment Loan Distress Hits a 13-Year High, JV / Partnership - Phoenix / Arizona - 400-Unit Mesa, AZ Apartment Community Trades for $120M, Miami, Miami / Florida, Orlando, Phoenix, Phoenix / Arizona, Sun Belt

## Weak Matches Needing Manual Review

- Acquisition - Other / Unknown - Clear Investment Group Acquires 398-Unit Multifamily Portfolio in Cincinnati -> Acquisition - Other / Unknown - Clear Investment Group Acquires 398-Unit Multifamily Portfolio in Cincinnati (40, relationship_graph.csv)
- Advanced Real Estate -> Advanced Real Estate (40, gp_intelligence.csv)
- Advanced Real Estate -> Advanced Real Estate (40, institutional_relationships.csv)
- Affinius Capital -> Affinius Capital (40, deal_pipeline.csv)
- Affinius Capital -> Affinius Capital (40, gp_intelligence.csv)
- Affinius Capital -> Affinius Capital (40, institutional_relationships.csv)
- Affinius Capital -> Affinius Capital (40, relationship_graph.csv)
- Arizona -> Arizona (40, regional_intelligence.csv)
- Bell Partners -> Bell Partners (40, gp_intelligence.csv)
- Bell Partners -> Bell Partners (40, institutional_relationships.csv)
- Bridge Investment Group -> Bridge Investment Group (40, deal_pipeline.csv)
- Bridge Investment Group -> Bridge Investment Group (40, gp_intelligence.csv)
- Bridge Investment Group -> Bridge Investment Group (40, institutional_relationships.csv)
- Bridge Investment Group -> Bridge Investment Group (40, relationship_graph.csv)
- Acquisition - New York City / New York - CBRE Brokers $30M Sale of Brooklyn Apartment Building -> CBRE (60, relationship_graph.csv)

## Relationship Graph Improvement Notes

- Canonical source and target names are now written into relationship_graph.csv.
- Deal rows now include canonical GP/developer, lender, capital partner, and market fields.
- Weak and unknown entities should be reviewed before relying on multi-run network counts.

## Recommended Cleanup Actions

- Add confirmed aliases for repeated weak matches.
- Review unknown lender, capital partner, and project/deal entities.
- Expand the market alias dictionary when new submarkets appear repeatedly.
