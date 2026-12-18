# Entity Resolution Report

Generated: 2026-12-18 01:58:05

- Total raw entities reviewed: 260
- Total canonical entities created: 72
- Possible duplicate entity groups: 11
- Weak matches needing review: 191
- Unknown entities needing review: 4

## Top Canonical Firms

- Unknown: 137 occurrence(s)
- Berkadia: 16 occurrence(s)
- JLL: 15 occurrence(s)
- Marcus & Millichap: 12 occurrence(s)
- Greystar: 10 occurrence(s)
- CBRE: 9 occurrence(s)
- Fannie Mae: 9 occurrence(s)
- Freddie Mac: 9 occurrence(s)
- Kennedy Wilson: 9 occurrence(s)
- High Street Residential: 6 occurrence(s)

## Top Canonical Markets

- Sun Belt: 66 occurrence(s)
- Los Angeles: 51 occurrence(s)
- Other / Unknown: 37 occurrence(s)
- California: 29 occurrence(s)
- New York: 19 occurrence(s)
- Unknown: 14 occurrence(s)
- National: 10 occurrence(s)
- South Florida: 10 occurrence(s)
- Seattle: 6 occurrence(s)
- Southeast: 5 occurrence(s)

## Possible Duplicate Entities

- Berkadia: Berkadia, Refinancing - Miami / Florida - Berkadia Arranges $15.5M Refinancing for Pompano Beach Apartments, berkadia
- CBRE: CBRE, cbre
- California: Acquisition - California - Faulkner and JSB Capital Buy East Bay Apartment Community for $31.1M, Acquisition - California - PEF Advisors Acquires 59-Unit Affordable Senior Housing Community in Buena Park, California, Disposition / Exit - California - Burnham-Ward, Intracorp Break Ground on 16-Acre Mixed-Use Project in Tustin, Disposition / Exit - California - Marcus & Millichap Brokers $10.7M Sale of 55-Unit Whittier West Apartments in Whittier Cal..., Entitlement / Permitting - California - Permits Filed For 2632 28th Street in Curtis Park, Sacramento, General Project Signal - Colorado - Affordable housing breaks ground at 1756 Colorado Blvd. in Pasadena, General Project Signal - Santa Monica / California - 54-unit affordable housing complex underway at 29125 Agoura Rd., San Francisco / California, Santa Monica / California, Southern California
- Fannie Mae: Fannie Mae, fannie mae
- Freddie Mac: Freddie Mac, freddie mac
- Greystar: Acquisition - Atlanta / Georgia - Greystar Adds 317 Units to Atlanta-Area Portfolio, Greystar
- JLL: General Project Signal - National - JLL's Equity REIT Putting $175M Into Its New Debt Fund, JLL, jll
- Kennedy Wilson: General Project Signal - Santa Monica / California - Kennedy Wilson plans 100 apartments at 1543 7th St. in Santa Monica, Kennedy Wilson, Operational / Property Management Tech - New York - Wealthspire Adds $6B GenTrust in Multi-Family Office Push, kennedy wilson
- Los Angeles: Acquisition - Atlanta / Georgia - ORIX Inks $83M Loan to Buy Buckhead Apartment Property, Acquisition - Atlanta / Georgia - Orix Buys Buckhead Apartment Tower: The Atlanta Deal Sheet, Acquisition - Los Angeles / California - 3D Investments Spends $23M on Res Community in L.A.’s NoHo Arts District, Acquisition - Los Angeles / California - Diamond Bar LA Fitness Property Sells for $16.47M in Sale-Leaseback Deal, Acquisition - Los Angeles / California - L.A. County Land Bank to acquire property at 900 Fair Oaks Ave. in South Pasadena, Atlanta / Georgia, Construction Financing - Atlanta / Georgia - Portman-Led Team Procures $97.1M Construction Loan for Alpharetta Rental Community, Dallas / Texas, Disposition / Exit - Atlanta / Georgia - CLK Properties Picks Up 192-Unit Savannah Rental Property, Disposition / Exit - Dallas / Texas - Marcus & Millichap Brokers Sale, Arranges Financing for Lake Highlands Apartment Sale, Entitlement / Permitting - Atlanta / Georgia - High Street Greenlit for 350 Atlanta Apartment Units, Entitlement / Permitting - Los Angeles / California - 232 apartments on the rise at 2859 W. Francis Ave. in Westlake, Entitlement / Permitting - Miami / Florida - Kolter Using Live Local Act for 302 Boca Raton Workforce Apartments, Entitlement / Permitting - New York City / New York - United American Land Plans 812 Apartments in Downtown Brooklyn, General Project Signal - Atlanta / Georgia - Woodfield Welcomes First Residents at 362-Unit Envoy Sandy Springs Apartments in Metro Atl..., General Project Signal - Austin / Texas - Milhaus Spending $132M on High-End Bee Cave Rental Community, General Project Signal - Los Angeles / California - Atto Properties Advances $118M Mixed-Use Development in L.A.’s Koreatown, General Project Signal - Phoenix / Arizona - Mill Creek Residential, Origin Investments Plan 380-Unit Development at Phoenix’s Paradise..., JV / Partnership - Other / Unknown - Why Cityview partnered with a tech-focused firm to buy in Boston, LA, Los Angeles, Los Angeles / California
- New York: Disposition / Exit - New York - New York People and Company News, Week of Dec. 18, 2026, New York, New York City, New York City / New York, Nyc, Refinancing - New York City / New York - PGIM Provides Loan for Refinancing of 121-Unit Seniors Housing Property in Westchester, Ne...

## Weak Matches Needing Manual Review

- Acquisition - Houston / Texas - Fairstead Acquires Houston Affordable Apartments, Upgrades on Way -> Acquisition - Houston / Texas - Fairstead Acquires Houston Affordable Apartments, Upgrades on Way (40, relationship_graph.csv)
- Acquisition - Other / Unknown - Wisconsin Investor Buys Broward County Rental for $107M -> Acquisition - Other / Unknown - Wisconsin Investor Buys Broward County Rental for $107M (40, relationship_graph.csv)
- Acquisition - Seattle - Seattle Social Housing Developer Closes $68M West Seattle Apartment Buy -> Acquisition - Seattle - Seattle Social Housing Developer Closes $68M West Seattle Apartment Buy (40, relationship_graph.csv)
- America -> America (40, deal_pipeline.csv)
- America -> America (40, relationship_graph.csv)
- Arizona -> Arizona (40, regional_intelligence.csv)
- BAM Capital -> BAM Capital (40, gp_intelligence.csv)
- BAM Capital -> BAM Capital (40, institutional_relationships.csv)
- BTR / Build-to-Rent - Other / Unknown - Tishman Speyer Enters UK BTR Market: The London Deal Sheet -> BTR / Build-to-Rent - Other / Unknown - Tishman Speyer Enters UK BTR Market: The London Deal Sheet (40, relationship_graph.csv)
- BWE -> BWE (40, gp_intelligence.csv)
- BWE -> BWE (40, institutional_relationships.csv)
- Bell Partners -> Bell Partners (40, gp_intelligence.csv)
- Bell Partners -> Bell Partners (40, institutional_relationships.csv)
- Refinancing - Miami / Florida - Berkadia Arranges $15.5M Refinancing for Pompano Beach Apartments -> Berkadia (60, relationship_graph.csv)
- San Francisco / California -> California (60, articles.csv)

## Relationship Graph Improvement Notes

- Canonical source and target names are now written into relationship_graph.csv.
- Deal rows now include canonical GP/developer, lender, capital partner, and market fields.
- Weak and unknown entities should be reviewed before relying on multi-run network counts.

## Recommended Cleanup Actions

- Add confirmed aliases for repeated weak matches.
- Review unknown lender, capital partner, and project/deal entities.
- Expand the market alias dictionary when new submarkets appear repeatedly.
