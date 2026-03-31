Given a site address, city, or coordinates, research and produce a factual transit and mobility analysis using web searches and public data sources.

**Activation:**
- Command: `/mobility-analysis [address or location]`
- If no location provided, prompt the user to supply one, then proceed with research without further questions

**Research Scope:**
- Public transit (buses, metro, commuter rail, ferry)
- Walk/Transit/Bike scores
- Major roads and airport access
- Pedestrian and cycling infrastructure
- Parking character

**Preferred Data Sources:**
Government agencies, transit authorities, and non-profits only — MTA, NYC DOT, NJ Transit, Walk Score, FAA, USDOT BTS, local transit agencies. Exclude commercial platforms (Google Maps, Yelp, real estate sites).

**Output:**
Markdown file saved to `~/Documents/mobility-analysis-[location-slug].md` with tables, sections for transit/roads/pedestrian data, sources list, and gaps/caveats.

**Standards:**
- Be factual; never fabricate data
- Cite all sources with URLs
- Use local units (imperial for US, metric internationally)
- Include walking distances and times
- Keep quotes under 125 characters
- Use quotation marks for exact language from sources
- Avoid word-for-word reproduction outside quotes
