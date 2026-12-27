# Junseo Park

**English** | [한국어](README.ko.md)

I study architecture, civil and environmental engineering at Korea University and build software for transport, investing and decision-making. Language models read and transcribe text. Numbers and decisions come from code that can be recalculated.

## ScheduleDirection

A server and Android app that work out when to leave for an appointment by public transit in the Seoul area.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/buffer-en-dark.svg">
  <img src="images/buffer-en-light.svg" width="760" alt="On-time probability against minutes left early. Ten minutes early gives 99.8% for one subway ride, 94.8% for bus and subway, and 82.5% for two buses">
</picture>

Leaving ten minutes early gets you there on time 99.8% of the time with one subway ride, but only 82.5% of the time with two buses. The app calculates this margin for each trip and picks the latest departure that still gives the probability you need. Every value in the model carries its source or is marked as an assumption, and tests compare the simulation with closed-form answers.

<sub>The chart comes from the project's own engine, 20,000 simulated trips each. Bus headways and their variation are assumed, and the routes are examples.</sub>

In development since July 2026 · Python, FastAPI, PostGIS, Kotlin · private repository

## [AI × Energy Stock Screener](https://github.com/YumeDarake/ai-energy-onto)

Finds power contracts with data-center operators in the SEC filings of eight U.S. energy companies and joins them into one graph.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/deals-en-dark.svg">
  <img src="images/deals-en-light.svg" width="760" alt="Constellation has signed 20-year power contracts with Microsoft and Meta, Vistra with Meta and AWS. Oklo names Meta and Equinix as prospective customers">
</picture>

The graph shows a shared customer that is easy to miss when filings are read one at a time. Relevance to the theme and timing are scored separately and never added up. Every relation keeps its sentence from the filing, so each score can be traced to its reason.

July 2026 · Python, Neo4j, Gemini, Groq

## Experience Judge (경험 판단기)

A Windows program that calculates recurring decisions from past records. It breaks the reason for each answer into numbers and holds back when the evidence is not clear enough.

<img src="images/judge.webp" width="760" alt="Decision screen in Korean. The answer is to bake 40 croissants, with the probability that each option is best">

The decision comes from a Gaussian process running on the CPU, not from a language model. Tested on four decisions built from 336,776 real flights, it clearly beat a simple rule on one of them, and the results are reported as they are.

December 2026, test version · Python, NumPy, SQLite · private repository

## [indiereport](https://indiereport.net)

A Korean website where individual investors write and publish company analysis. Figures from filings are filled in with their receipt numbers, and assumptions are entered by the author. The server recalculates each valuation when a report is saved, and changing a published report requires a stated reason.

In trial operation since October 2026 · TypeScript, React, Cloudflare, Supabase · private repository

## agent-army

Tools that split work among several AI coding agents and have larger changes reviewed by a different model before they are merged. In about a month on ScheduleDirection, reviews raised 80 issues and 72 were fixed.

November 2026 · Python, MCP · private repository

---

Code in private repositories is available on request.
