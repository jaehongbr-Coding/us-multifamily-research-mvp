# Entity Resolution Report

Generated: 2026-12-05 04:06:06

- Total raw entities reviewed: 223
- Total canonical entities created: 57
- Possible duplicate entity groups: 11
- Weak matches needing review: 162
- Unknown entities needing review: 4

## Top Canonical Firms

- Unknown: 119 occurrence(s)
- JLL: 34 occurrence(s)
- CBRE: 19 occurrence(s)
- Marcus & Millichap: 10 occurrence(s)
- IPA: 9 occurrence(s)
- Blackstone: 8 occurrence(s)
- Kennedy Wilson: 8 occurrence(s)
- Berkadia: 7 occurrence(s)
- Merchants Capital: 7 occurrence(s)
- Greystar: 6 occurrence(s)

## Top Canonical Markets

- Other / Unknown: 39 occurrence(s)
- Sun Belt: 38 occurrence(s)
- Los Angeles: 36 occurrence(s)
- California: 31 occurrence(s)
- Unknown: 16 occurrence(s)
- New York: 15 occurrence(s)
- Seattle: 14 occurrence(s)
- Southeast: 9 occurrence(s)
- National: 6 occurrence(s)
- South Florida: 6 occurrence(s)

## Possible Duplicate Entities

- Berkadia: Berkadia, Refinancing - Other / Unknown - Berkadia Arranges $131M Refinancing for 1.1 MSF Office Campus in Indianapolis, berkadia
- Blackstone: Blackstone, blackstone
- CBRE: CBRE, JV / Partnership - Other / Unknown - CBRE Arranges Sale of 258-Unit Garden Style Apartment Community Bancroft Lofts Located in..., cbre
- California: Acquisition - San Francisco / California - IPA Arranges $37.6M in Acquisition Financing for Two Bay Area Multifamily Properties, Acquisition - San Francisco / California - Rubicon Partners Acquires 179 Units In Hayes Valley: The San Francisco Deal Sheet, California, Construction Financing - California - 300 Venture Group Secures $360M in Financing for Luxury Napa Development, Entitlement / Permitting - California - Apartments Proposed For 3888 7th Avenue, Sacramento, Entitlement / Permitting - San Francisco / California - New Building Permits Filed For Backyard Apartments at 241 Dolores Street, San Francisco, Entitlement / Permitting - Santa Monica / California - Student housing complex coming to Santa Monica College's Bundy campus, JV / Partnership - California - American Campus Communities Expands Partnership with UC Irvine, San Francisco / California, Santa Monica / California
- Freddie Mac: Freddie Mac, freddie mac
- Greystar: Acquisition - Atlanta / Georgia - Greystar Adds 317 Units to Atlanta-Area Portfolio, Greystar
- JLL: Boston Landing JLL Capital, JLL, JV / Partnership - Other / Unknown - JLL Capital Markets Closes the Sale of Harper Apartments in Saint Paul, JV / Partnership - Other / Unknown - JLL Secures $109.9M in Equity, Financing for Multifamily Development in Plainfield, Illino..., jll
- Kennedy Wilson: Acquisition - Seattle - Kennedy Wilson Acquires 295-Unit Owl Apartments in Seattle for $83.2M, Kennedy Wilson, kennedy wilson
- Los Angeles: Acquisition - Atlanta / Georgia - ORIX Acquires Buckhead Apartments for $83M, Acquisition - National - Senior Housing Players Eye New Construction As Acquisition Prices Rise, Acquisition - Virginia - Blackfin, IEC and Inland make late-November apartment acquisitions, Atlanta / Georgia, Construction Financing - Atlanta / Georgia - Merchants Capital Secures $23.8M Construction Financing for Affordable Housing Project in..., Construction Financing - Miami / Florida - Joint Venture Lands $96M Construction Loan for 404-Unit Coconut Creek Project, Construction Financing - Other / Unknown - Wells Fargo Lends on Curio by Hilton Hotel in Boston Landing, Disposition / Exit - Atlanta / Georgia - Perimeter Center Rental Community Goes for $120M, Disposition / Exit - Los Angeles / California - Empirically, what’s going on with Measure ULA?, Disposition / Exit - Los Angeles / California - Marcus & Millichap Brokers $5.2M Sale of Development Site in Los Angeles, Entitlement / Permitting - Los Angeles / California - State Parks Commission signs off on Dodger Stadium Gondola, Entitlement / Permitting - National - Trump signs BAAJA permitting bill into law, Entitlement / Permitting - Southeast - 34 apartments take shape at 4424 Slauson Ave. in Del Rey, Entitlement / Permitting - Southeast - Monterey Park approves mixed-use project at 220 S. Atlantic Blvd., JV / Partnership - Atlanta / Georgia - Morehouse, Spelman Debut $147M Student Housing Project, JV / Partnership - California - Valiance Capital and ArrowMark Partners Acquire Berkeley Student Housing Portfolio, JV / Partnership - Other / Unknown - $109.9M in Financing and Joint Venture Equity Secured for Class A Apartment Community in P..., JV / Partnership - Other / Unknown - $110M in Financing, JV Equity Secured for Plainfield Apartment Project, Los Angeles, Los Angeles / California, Office-to-Residential Conversion - Los Angeles / California - Office-to-housing conversion underway at 4727 Wilshire Blvd. in Hancock Park
- New York: Brooklyn, Construction Financing - New York City / New York - Integritas Capital Lends $54M for Brooklyn Multifamily Tower, Disposition / Exit - New York - ICON Real Estate Closes Sale of Bergen County Garden Apartments, Disposition / Exit - New York City / New York - Marcus & Millichap Closes $14.85M Sale of Six-Property Multifamily Portfolio in Brooklyn, New York, New York City / New York

## Weak Matches Needing Manual Review

- Allen Wolfsheimer 300 Venture Group -> Allen Wolfsheimer 300 Venture Group (40, gp_intelligence.csv)
- Allen Wolfsheimer 300 Venture Group -> Allen Wolfsheimer 300 Venture Group (40, institutional_relationships.csv)
- Arizona -> Arizona (40, regional_intelligence.csv)
- Austin Apartment Overhaul M&T Realty Capital -> Austin Apartment Overhaul M&T Realty Capital (40, gp_intelligence.csv)
- Austin Apartment Overhaul M&T Realty Capital -> Austin Apartment Overhaul M&T Realty Capital (40, institutional_relationships.csv)
- Refinancing - Other / Unknown - Berkadia Arranges $131M Refinancing for 1.1 MSF Office Campus in Indianapolis -> Berkadia (60, relationship_graph.csv)
- JV / Partnership - Other / Unknown - CBRE Arranges Sale of 258-Unit Garden Style Apartment Community Bancroft Lofts Located in... -> CBRE (60, relationship_graph.csv)
- San Francisco / California -> California (60, articles.csv)
- San Francisco / California -> California (60, deal_pipeline.csv)
- San Francisco / California -> California (60, relationship_graph.csv)
- Santa Monica / California -> California (60, articles.csv)
- Santa Monica / California -> California (60, deal_pipeline.csv)
- Santa Monica / California -> California (60, relationship_graph.csv)
- Acquisition - San Francisco / California - IPA Arranges $37.6M in Acquisition Financing for Two Bay Area Multifamily Properties -> California (60, relationship_graph.csv)
- Acquisition - San Francisco / California - Rubicon Partners Acquires 179 Units In Hayes Valley: The San Francisco Deal Sheet -> California (60, relationship_graph.csv)

## Relationship Graph Improvement Notes

- Canonical source and target names are now written into relationship_graph.csv.
- Deal rows now include canonical GP/developer, lender, capital partner, and market fields.
- Weak and unknown entities should be reviewed before relying on multi-run network counts.

## Recommended Cleanup Actions

- Add confirmed aliases for repeated weak matches.
- Review unknown lender, capital partner, and project/deal entities.
- Expand the market alias dictionary when new submarkets appear repeatedly.
