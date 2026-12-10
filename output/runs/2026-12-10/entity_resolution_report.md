# Entity Resolution Report

Generated: 2026-12-10 11:06:54

- Total raw entities reviewed: 234
- Total canonical entities created: 61
- Possible duplicate entity groups: 10
- Weak matches needing review: 175
- Unknown entities needing review: 4

## Top Canonical Firms

- Unknown: 118 occurrence(s)
- JLL: 30 occurrence(s)
- Fannie Mae: 14 occurrence(s)
- IPA: 12 occurrence(s)
- Greystar: 10 occurrence(s)
- Berkadia: 9 occurrence(s)
- CBRE: 9 occurrence(s)
- Freddie Mac: 9 occurrence(s)
- Trammell Crow Residential: 8 occurrence(s)
- Walker & Dunlop: 7 occurrence(s)

## Top Canonical Markets

- Los Angeles: 44 occurrence(s)
- Sun Belt: 43 occurrence(s)
- California: 40 occurrence(s)
- Other / Unknown: 35 occurrence(s)
- Unknown: 15 occurrence(s)
- National: 13 occurrence(s)
- Texas: 10 occurrence(s)
- New York: 9 occurrence(s)
- Connecticut: 4 occurrence(s)
- Florida: 4 occurrence(s)

## Possible Duplicate Entities

- Berkadia: Berkadia, Disposition / Exit - Florida - Berkadia Adds Two Investment Sales Advisors in Orlando, berkadia
- CBRE: CBRE, cbre
- California: Acquisition - California - PEF Advisors Acquires 59-Unit Affordable Senior Housing Community in Buena Park, California, Construction Financing - California - Mecah Ventures Receives $111.2M Construction Loan for Mixed-Use Project in Redwood City, C..., Construction Financing - California - Mecah Ventures Scores $111M in Construction Money for Bay Area Mixed-Use Project, General Project Signal - California - James Investment Partners Secures $16.6M Refi Loan on San Diego Multifamily Property, General Project Signal - California - Swenson Breaks Ground on $150M Affordable Housing Project in San Jose, General Project Signal - Santa Monica / California - Taller look revealed for high-rise at 1435 5th St. in Downtown Santa Monica, Refinancing - California - Northmarq Arranges $16.6M Loan for Refinancing of San Diego Apartment Complex, Refinancing - California - Northmarq Arranges $16.6M Refinancing of 85-Unit Multifamily Property in San Diego, Refinancing - California - San Diego Medical Office Condo Project Refinanced with $10M Bridge Loan, San Francisco / California, Santa Monica / California
- Fannie Mae: Fannie Mae, fannie mae
- Freddie Mac: Freddie Mac, freddie mac
- Greystar: Acquisition - Atlanta / Georgia - Greystar Adds 317 Units to Atlanta-Area Portfolio, Greystar, Refinancing - National - PGIM Provides $465M to Refinance Eight-Property Greystar Portfolio
- JLL: Acquisition - New York - Resonance Consultancy Adds JLL’s Global Tourism & Destination Advisory Practice, JLL, jll
- Los Angeles: Acquisition - Atlanta / Georgia - ORIX Acquires Buckhead Apartments for $83M, Acquisition - Other / Unknown - Trammell Crow Residential Acquires Land for Second Waltham Development, Atlanta / Georgia, BTR / Build-to-Rent - National - RREI, West Point Builders to Develop 215-Unit Active Adult Community in Plainfield, Illino..., BTR / Build-to-Rent - Texas - IPA Negotiates Sale of 122-Unit Build-to-Rent Complex in Plano, Construction Financing - Virginia - Northmarq Arranges $93.3M Construction Loan for 284-Unit Class A Multifamily Development i..., Dallas / Texas, Disposition / Exit - Atlanta / Georgia - Perimeter Center Rental Community Goes for $120M, Disposition / Exit - Dallas / Texas - Colliers Close the Sale of 265-Unit Villas at Cantamar Dallas Texas, Disposition / Exit - Other / Unknown - Essex Realty Group Markets Renovated 10-Unit Apartment Building in Lakeview, Entitlement / Permitting - Atlanta / Georgia - High Street Greenlit for 350 Atlanta Apartment Units, Entitlement / Permitting - Los Angeles / California - 35 homes take shape at 2434 Birkdale Ave in Frogtown, Entitlement / Permitting - Los Angeles / California - Fresh look for proposed mixed-use project at 4135 Wilshire Blvd. in Windsor Square, Entitlement / Permitting - Los Angeles / California - Studio complex takes shape near SoFi Stadium in Inglewood, Entitlement / Permitting - Los Angeles / California - The Affordability Crisis Nithya Raman Inherits, Entitlement / Permitting - Other / Unknown - Multifamily housing approved at 13444 Camilla St. in Whittier, Entitlement / Permitting - Other / Unknown - Plans Approved For 790 Mission Avenue, San Rafael, Entitlement / Permitting - San Francisco / California - Building Permits Filed For Laurel Landing, Approved Affordable Housing in Menlo Park, JV / Partnership - Dallas / Texas - Waterton, Trammell Crow to Build 302-Unit Fort Worth Rental Community, Los Angeles, Los Angeles / California, Modular / Construction Innovation - National - How 2026 policy decisions are shaping modular multifamily development in 2027, Refinancing - Los Angeles / California - Helio Obtains $85M Refi Loan on Res Development in Los Angeles’ Palms Neighborhood
- New York: Construction Financing - New York City / New York - Meet the Honorees: Justin Pelsinger of Charney Companies, New York, New York City / New York
- Sun Belt: Acquisition - Austin / Texas - Value Cos. Sells 100-Unit Apartment Complex in Paterson, New Jersey, Acquisition - Miami / Florida - Corient to Acquire $21B Multi-Family Office, Acquisition - Phoenix / Arizona - ColRich Acquires 576-Unit Mesa Apartment Community for $92.9M, Atlanta, Austin, Austin / Texas, Construction Financing - Miami / Florida - Miami Condo Developer Secures $60M Construction Loan, Construction Financing - Miami / Florida - NR Inks $130M Construction Loan for Miami Apartments, Dallas, JV / Partnership - Phoenix / Arizona - 400-Unit Mesa, AZ Apartment Community Trades for $120M, Miami, Miami / Florida, Orlando, Phoenix, Phoenix / Arizona, Sun Belt

## Weak Matches Needing Manual Review

- Acquisition - Other / Unknown - Greenstone Partners Brokers $10M Sale of Apartment, Retail Property in Chicago -> Acquisition - Other / Unknown - Greenstone Partners Brokers $10M Sale of Apartment, Retail Property in Chicago (40, relationship_graph.csv)
- America -> America (40, deal_pipeline.csv)
- America -> America (40, relationship_graph.csv)
- Arizona -> Arizona (40, regional_intelligence.csv)
- Avatar Financial Group -> Avatar Financial Group (40, gp_intelligence.csv)
- Avatar Financial Group -> Avatar Financial Group (40, institutional_relationships.csv)
- Bell Partners -> Bell Partners (40, gp_intelligence.csv)
- Bell Partners -> Bell Partners (40, institutional_relationships.csv)
- Disposition / Exit - Florida - Berkadia Adds Two Investment Sales Advisors in Orlando -> Berkadia (60, relationship_graph.csv)
- San Francisco / California -> California (60, articles.csv)
- San Francisco / California -> California (60, deal_pipeline.csv)
- San Francisco / California -> California (60, relationship_graph.csv)
- Santa Monica / California -> California (60, articles.csv)
- Santa Monica / California -> California (60, deal_pipeline.csv)
- Santa Monica / California -> California (60, relationship_graph.csv)

## Relationship Graph Improvement Notes

- Canonical source and target names are now written into relationship_graph.csv.
- Deal rows now include canonical GP/developer, lender, capital partner, and market fields.
- Weak and unknown entities should be reviewed before relying on multi-run network counts.

## Recommended Cleanup Actions

- Add confirmed aliases for repeated weak matches.
- Review unknown lender, capital partner, and project/deal entities.
- Expand the market alias dictionary when new submarkets appear repeatedly.
