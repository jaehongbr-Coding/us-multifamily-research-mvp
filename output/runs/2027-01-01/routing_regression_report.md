# Routing Regression Report

## Project-First Routing Summary

- Market Intelligence count: 15
- Development Activity count: 62
- GP / Capital Activity count: 1
- Project anchor article count: 58

## Regression Samples

- MISSING | expected Development Activity | PCCP, Alliance Residential Snap Up Garden-Style Riverside Complex
- MISSING | expected Development Activity | Alta Developers Lands $91.8M Construction Loan for Miami Apartments
- PASS | expected Development Activity | actual Development Activity | SAA Canopy Group Joint Venture Announces Groundbreaking of Affordable Housing Redevelopment and Renovation Project | anchor=True | reason=development_project_anchor: project financing/capital event tied to project (execution milestone: groundbreaking; project/asset term: project; project financing tied to anchor: construction loan)
- MISSING | expected Development Activity | Basis Investment Group Secures $43M Financing for Newly Built Philadelphia MF
- MISSING | expected Development Activity | JLL Arranges $252M Financing for Huntington Beach Seniors Project
- MISSING | expected Development Activity | Portman Targeting Duluth for Mixed-Use Project
- MISSING | expected Development Activity | Aventon to Build 270-Unit Port Richey Rental Community
- MISSING | expected Development Activity | First Projects Advance Under San Francisco's New Zoning Plan
- MISSING | expected Development Activity | Jefferson Apartment Group Delivers Luxury Multifamily Community
- MISSING | expected GP / Capital Activity | Berkshire Hathaway acquires BTR player Taylor Morrison
- MISSING | expected GP / Capital Activity | Blackstone Real Estate Debt Strategies Launches Homebuilder Lending Platform
- MISSING | expected Market Intelligence | Rent growth is positive for the month of May
- MISSING | expected Market Intelligence | Multifamily construction spending lower in April
- PASS | expected Market Intelligence | actual Market Intelligence | Rent Prices Continue to Rise, While Absorption Remains Low | anchor=False | reason=market_macro_guard: rent, demand, vacancy, absorption, or leasing article without project anchor

## Result

- Checked samples present in current run: 2
- Passed expected section: 2
- Missing sample titles: 12