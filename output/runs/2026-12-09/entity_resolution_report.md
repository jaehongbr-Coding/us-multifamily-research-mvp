# Entity Resolution Report

Generated: 2026-12-09 07:30:20

- Total raw entities reviewed: 184
- Total canonical entities created: 50
- Possible duplicate entity groups: 7
- Weak matches needing review: 145
- Unknown entities needing review: 4

## Top Canonical Firms

- Unknown: 125 occurrence(s)
- JLL: 25 occurrence(s)
- Marcus & Millichap: 25 occurrence(s)
- CBRE: 9 occurrence(s)
- Walker & Dunlop: 7 occurrence(s)
- Greystar: 6 occurrence(s)
- Toll Brothers Apartment Living: 6 occurrence(s)
- PEF Advisors: 5 occurrence(s)
- IPA: 4 occurrence(s)
- ares: 4 occurrence(s)

## Top Canonical Markets

- Los Angeles: 51 occurrence(s)
- California: 44 occurrence(s)
- Sun Belt: 41 occurrence(s)
- Other / Unknown: 37 occurrence(s)
- Unknown: 14 occurrence(s)
- Texas: 10 occurrence(s)
- National: 9 occurrence(s)
- New York: 9 occurrence(s)
- Seattle: 5 occurrence(s)
- Southeast: 5 occurrence(s)

## Possible Duplicate Entities

- CBRE: CBRE, cbre
- California: Acquisition - California - Advanced Real Estate Buys Santa Ana Apartment Community for $25.5M, Acquisition - California - Marcus & Millichap Brokers $10M Sale of Multifamily Property in San Diego, Acquisition - California - PEF Advisors Acquires 59-Unit Affordable Senior Housing Community in Buena Park, California, Construction Financing - California - $111.2M Construction Financing Arranged for Trophy Mixed-Use Development in Downtown Redwo..., Construction Financing - California - Mecah Ventures Scores $111M in Construction Money for Bay Area Mixed-Use Project, Disposition / Exit - California - Marcus & Millichap Arranges Sale of 26-Unit Luxury Multifamily Property in Sunnyvale Calif..., Entitlement / Permitting - Santa Monica / California - Student housing complex coming to Santa Monica College's Bundy campus, General Project Signal - Santa Monica / California - Taller look revealed for high-rise at 1435 5th St. in Downtown Santa Monica, Refinancing - California - San Diego Medical Office Condo Project Refinanced with $10M Bridge Loan, San Francisco / California, Santa Monica / California, Southern California
- Greystar: Acquisition - Atlanta / Georgia - Greystar Adds 317 Units to Atlanta-Area Portfolio, Greystar
- JLL: Acquisition - Other / Unknown - JLL Capital Markets Closes $9.3M Sale of Mixed-Use asset in Philadelphia Pennsylvania, JLL, JV / Partnership - California - JLL Arranges Sale, Financing of 168-Unit Seniors Housing Community in Southern California, JV / Partnership - Other / Unknown - JLL Arranges Sale of 163-Unit Harper Apartments in St. Paul, jll
- Los Angeles: Acquisition - Atlanta / Georgia - ORIX Acquires Buckhead Apartments for $83M, Acquisition - Miami / Florida - Developer Integra Buys Waterfront Properties on Miami Beach’s Venetian Islands, Atlanta / Georgia, Disposition / Exit - Atlanta / Georgia - Perimeter Center Rental Community Goes for $120M, Disposition / Exit - Los Angeles / California - Marcus & Millichap Brokers $19.65M Sale of Six-Property Multifamily Portfolio in Los Angel..., Disposition / Exit - Los Angeles / California - Marcus & Millichap Encino Office Brokers Sale of Luxury Multifamily Property in Los Angele..., Entitlement / Permitting - Los Angeles / California - 35 homes take shape at 2434 Birkdale Ave in Frogtown, Entitlement / Permitting - Los Angeles / California - Fresh look for proposed mixed-use project at 4135 Wilshire Blvd. in Windsor Square, Entitlement / Permitting - Los Angeles / California - The Affordability Crisis Nithya Raman Inherits, Entitlement / Permitting - Other / Unknown - Multifamily housing approved at 13444 Camilla St. in Whittier, Entitlement / Permitting - Other / Unknown - Plans Approved For 790 Mission Avenue, San Rafael, Entitlement / Permitting - San Francisco / California - Building Permits Filed For Laurel Landing, Approved Affordable Housing in Menlo Park, Entitlement / Permitting - Southeast - Monterey Park approves mixed-use project at 220 S. Atlantic Blvd., General Project Signal - Atlanta / Georgia - Ram Adds 310-Unit Apartment Complex to Charlotte Holdings, General Project Signal - Los Angeles / California - LAX people mover deal, Metro revised plans for Sepulveda rail line, and more, General Project Signal - National - Multifamily Distress Prompts Collapse of Indiana Regional Bank, JV / Partnership - Atlanta / Georgia - Morehouse, Spelman Debut $147M Student Housing Project, JV / Partnership - New York - Landmark, Peninsula Complete 700-Bed Student Housing Project Near Binghamton University, Los Angeles, Los Angeles / California, Modular / Construction Innovation - National - How 2026 policy decisions are shaping modular multifamily development in 2027, Refinancing - Los Angeles / California - Helio Obtains $85M Refi Loan on Res Development in Los Angeles’ Palms Neighborhood
- New York: New York, Office-to-Residential Conversion - New York - SL Green Secures $500M Financing for Midtown Residential Conversion
- Sun Belt: Acquisition - Miami / Florida - Marcus & Millichap Brokers $6.2M Sale of Childcare Facility in Vernon Hills, Illinois, Acquisition - Phoenix / Arizona - ColRich Acquires 576-Unit Mesa Apartment Community for $92.9M, Atlanta, Austin, Construction Financing - Miami / Florida - NR Inks $130M Construction Loan for Miami Apartments, Dallas, General Project Signal - Phoenix / Arizona - Marcus & Millichap Capital Corporation Arranges Financing for Phoenix Multifamily Townhome..., JV / Partnership - Phoenix / Arizona - 400-Unit Mesa, AZ Apartment Community Trades for $120M, Miami, Miami / Florida, Phoenix, Phoenix / Arizona, Sun Belt

## Weak Matches Needing Manual Review

- Acquisition - Other / Unknown - Clear Investment Group Acquires 398-Unit Multifamily Portfolio in Metro Cincinnati -> Acquisition - Other / Unknown - Clear Investment Group Acquires 398-Unit Multifamily Portfolio in Metro Cincinnati (40, relationship_graph.csv)
- Advanced Real Estate -> Advanced Real Estate (40, gp_intelligence.csv)
- Advanced Real Estate -> Advanced Real Estate (40, institutional_relationships.csv)
- Arizona -> Arizona (40, regional_intelligence.csv)
- Avatar Financial Group -> Avatar Financial Group (40, gp_intelligence.csv)
- Avatar Financial Group -> Avatar Financial Group (40, institutional_relationships.csv)
- Bell Partners -> Bell Partners (40, gp_intelligence.csv)
- Bell Partners -> Bell Partners (40, institutional_relationships.csv)
- San Francisco / California -> California (60, articles.csv)
- San Francisco / California -> California (60, deal_pipeline.csv)
- San Francisco / California -> California (60, relationship_graph.csv)
- Santa Monica / California -> California (60, articles.csv)
- Santa Monica / California -> California (60, deal_pipeline.csv)
- Santa Monica / California -> California (60, relationship_graph.csv)
- Acquisition - California - Advanced Real Estate Buys Santa Ana Apartment Community for $25.5M -> California (60, relationship_graph.csv)

## Relationship Graph Improvement Notes

- Canonical source and target names are now written into relationship_graph.csv.
- Deal rows now include canonical GP/developer, lender, capital partner, and market fields.
- Weak and unknown entities should be reviewed before relying on multi-run network counts.

## Recommended Cleanup Actions

- Add confirmed aliases for repeated weak matches.
- Review unknown lender, capital partner, and project/deal entities.
- Expand the market alias dictionary when new submarkets appear repeatedly.
