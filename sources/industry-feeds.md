# Industry feeds

The News-to-Social agent uses these as **search hints**, not a crawl list. Mix is **60% Georgian** / **40% global that affects Georgian markets** — see `.cursor/automations/news-to-social.md`.

Prefer stories from the last 24 hours (48 if the beat is thin). **Do not fetch this whole table.** Two searches + five article URLs is the budget. Firecrawl only if the tool is already connected.

## 60% — Georgian (`Beat`: Georgian)

Business and company news first. “Most important” national news only if it moves markets, policy, or country risk.

### Business / economy (always try)

| Source | URL | What to take |
| --- | --- | --- |
| Business Media Georgia (BM.ge) | https://bm.ge | Economy, companies, lari |
| BM.ge English | https://bm.ge/en | Same, English pages |
| GBC | https://www.gbc.ge | Business TV / site |
| Forbes Georgia | https://forbes.ge | Company and wealth |
| Commersant Georgia | https://commersant.ge | Business daily |
| NBG | https://nbg.gov.ge | Rates, reserves, regulation |
| NBG English media | https://nbg.gov.ge/en/media/news | Same |
| Geostat | https://www.geostat.ge | Official stats |
| Ministry of Finance | https://www.mof.ge | Budget, debt |
| Galt & Taggart | https://galtandtaggart.com | Research notes |
| TBC Capital | https://tbccapital.ge | Research / deals |
| Agenda.ge | https://agenda.ge | English wire, economy tag |

### Companies (listed and large private)

Look for: TBC Bank, Bank of Georgia, Georgia Capital, Silk Bank / Silknet, Magticom, Georgian Railway, Poti / Batumi ports, Anaklia, EPSO-G / GSE, Wissol, Socar Georgia, Tegeta, Nikora, Adjara Group, listed bond issuers.

Primary pages: company IR (TBC, BOG, CGEO), NBG bank news, BM.ge company section.

### Most important (only if business desk is thin)

| Source | URL | Notes |
| --- | --- | --- |
| Civil.ge | https://civil.ge | Politics with market impact |
| Radio Tavisupleba | https://www.radiotavisupleba.ge | Major national |
| Netgazeti | https://netgazeti.ge | Same |
| Interpressnews | https://www.interpressnews.ge | Wire |
| 1TV | https://1tv.ge | Public broadcaster |
| OC Media | https://oc-media.org | Caucasus context |
| JAMnews | https://jam-news.net | Same |

Skip crime blotter, celebrity, and sports unless a club/company is the story.

### Georgian discovery queries

- `საქართველო ბიზნესი ლარი ეროვნული ბანკი`
- `Georgia business news lari NBG Tbilisi`
- `TBC Bank of Georgia Silknet Poti Batumi`

## 40% — Global → Georgia (`Beat`: Global → Georgia)

The article may be foreign. The **take** must be how it hits Georgia.

### Transmission checklist (need at least one)

- **FX / rates:** Fed, ECB, USD, EUR, TRY → GEL, dollarization, NBG
- **Energy:** Brent, gas, Azerbaijan TAP/TANAP/BTC, electricity imports
- **Trade / logistics:** Middle Corridor, Poti, Batumi, Baku–Tbilisi–Kars, Anaklia, Red Sea / Hormuz reroutes
- **Neighbors:** Turkey, Azerbaijan, Armenia, Russia, Ukraine, Black Sea security
- **EU / IFIs:** candidate status, funds, CBAM, IMF, EBRD, ADB, World Bank Georgia
- **Exports:** wine, ferroalloys, copper, used-car re-export, tourism source markets
- **Regional capital:** London-listed Georgian names (TBCG, CGEO, BGEO) reacting to global risk

### Global sources (filter through the checklist)

| Source | URL | Keep only if… |
| --- | --- | --- |
| Reuters | https://www.reuters.com | Macro, oil, FX, Caucasus |
| Bloomberg (open pages) | https://www.bloomberg.com | Same |
| FT | https://www.ft.com | EU, EM, banks |
| Eurasianet | https://eurasianet.org | Caucasus / Central Asia |
| Carnegie Russia/Eurasia | https://carnegieendowment.org | Regional strategy |
| Ports Europe | https://www.portseurope.com | Corridor / ports |
| ECB / Fed newsrooms | https://www.ecb.europa.eu / https://www.federalreserve.gov | Rate decisions |
| IEA / oil wires | https://www.iea.org | Energy prices |

Do **not** scrape Cursor / OpenAI / Anthropic / US tech launch blogs unless the story changes Georgian regulation, hiring, or a named Georgian company’s product. That is not this beat.

### Global → Georgia discovery queries

- `Georgia lari oil price OR Fed OR ECB`
- `Middle Corridor Poti Batumi freight`
- `Turkey Azerbaijan Georgia trade energy`
- `EU Georgia candidate funds CBAM`

## Hard skips (both beats)

- Sites that only rewrite other outlets with no extra reporting
- Affiliate roundups
- Crypto / gambling / medical-miracle posts
- Global AI hype with no Georgia-market sentence
