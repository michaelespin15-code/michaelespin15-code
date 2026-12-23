I build data and AI systems on New York City public records. Computer science, SUNY Fredonia, 2026. Based in NYC. English and Spanish.

### Live

- **[PulseCities](https://pulsecities.com)** tracks displacement pressure across the city: deeds, permits, evictions, violations and 311 complaints, refreshed nightly. It has a [public API and an MCP server](https://pulsecities.com/developers), so an AI assistant can look up a building from the record.
- **[ViolationScout](https://violationscout.com)** shows any NYC building's HPD, DOB and OATH violations by address, and what is still open.

The code for both is private. I'm happy to walk through it.

### Code to read

- **[booking-agent](https://github.com/michaelespin15-code/booking-agent)**: an LLM agent that takes actions, with experiments on which rules a prompt can hold and which need code. Checking a slot before booking it double-booked 50 of 50 forced races; a database constraint brought that to 0. 36 scripted callers test it, and the build fails if the agent changes and they are not run again.
- **[eval-run-viewer](https://github.com/michaelespin15-code/eval-run-viewer)**: a TypeScript and React page that opens two of those test runs side by side and shows which cases got better or worse, and what the agent said.
- **[housing-rules-search](https://github.com/michaelespin15-code/housing-rules-search)**: answers New York City housing questions from 8 official documents, with the page and a link, or says the documents do not say. Compares keyword, vector and combined search on 47 questions.
- **[bid-desk](https://github.com/michaelespin15-code/bid-desk)**: a TypeScript, React and PostgreSQL app that turns a New York City bidding notice into a checklist a person approves, with the sentence each item came from. On 40 notices nobody tuned on, one plain prompt got 153 of 162 stated facts right and an agent with a quote check got 146.
- **[city-records-watch](https://github.com/michaelespin15-code/city-records-watch)**: a Go service that logs what the city changes in its public records after publishing them. In a test with 2,400 planted changes it found all of them, with no false alarms.
- **[filing-comps](https://github.com/michaelespin15-code/filing-comps)**: builds an Excel workbook comparing ten US restaurant chains from their SEC filings. Each filed number links to its filing and every calculation is a live formula.
- **[dental-intel](https://github.com/michaelespin15-code/dental-intel)**: compares a clinic with its nearest competitors from Google Places data.

### Tools

Python, TypeScript, React, SQL, PostgreSQL and PostGIS, FastAPI, Docker, LLM APIs, tool calling, MCP.

[LinkedIn](https://www.linkedin.com/in/michaelespin/)
