# PlaceSignal

**Where customers are happy, where they aren't, and why.**

PlaceSignal puts ratings and reviews on a map, finds what drives them, and shows the reviews behind every number.
I built it on my own, end to end, to show how I take a business question from raw customer feedback to an answer
a manager can act on.

*Petr Shovoldaev · 12+ years in consumer and market insights · Paris · [LinkedIn](https://www.linkedin.com/in/pshovoldaev/)*

[![Watch the 3-minute walkthrough](videos/posters/placesignal-overview.jpg)](https://pandasandchill.github.io/placesignal-showcase/)

▶ **[Try the app live](https://pandasandchill.github.io/placesignal-showcase/app/)** (best on a laptop) ·
**[Watch the videos](https://pandasandchill.github.io/placesignal-showcase/)** (no download, no ads).
The 3-minute walkthrough follows casual dining from the headline numbers to a single restaurant, then real places in Paris.

---

## The idea in one minute

A chain with 500 locations gets thousands of reviews a month. Reading them doesn't scale, and an average star rating
doesn't say what to fix. PlaceSignal answers the questions an insights or operations team would actually ask:

| Question | What PlaceSignal shows |
|---|---|
| What costs us the most stars? | Each issue ranked by how often it comes up × how many stars it costs, and what fixing it is worth |
| What changed, and when? | Complaints that jumped after a specific month, found in the data with no date given to it |
| Who already does it better? | Every brand side by side, and where each one is criticised more or less than its competitors |
| Is it everywhere or just here? | Countries, areas and single places compared with the rest, with a significance test |
| Is it real or just noise? | Every change against the period before is tested; colour means real, grey means noise |
| Show me. | One click from any number to the reviews behind it, in five languages, with the key phrases highlighted |

## What's in the app

- **An executive summary** ("In short"), the key numbers with their change, and the findings, each with a hover note on
  exactly how it was found.
- **Ask in plain words**: "Which brand has the lowest rating?", "and in Germany?", "over time". The answer is a sentence,
  a chart and the table, and the controls under it let you rebuild the chart by hand. Every number is computed from the
  reviews; a model, when one is running locally, only translates the question and can never write a number.
- **Studies you come back to**: pin any answer to a named study. Each time you open it the answers are worked out again
  and it tells you what moved since you saved them. Open the example study to see it on the demo data.
- **A full report in six tabs**: what stands out, every star level and the trend, likes and dislikes in customers' own
  words, a competitor benchmark, and the best, weakest and fastest-falling places.
- **Search anything** (⌘K): a place, a brand, a city. A place's page shows how it compares with its peers, what to fix
  first, and its latest reviews.
- **Evidence everywhere**: full-text search across reviews, saved findings that become a printable report, CSV export.
- **Works on a phone**, and every view has its own link.

## Screenshots

| | |
|---|---|
| ![What stands out](screenshots/01-what-stands-out.png) **What stands out**: the summary, key numbers with their change, findings | ![How it is found](screenshots/02-how-it-is-found.png) **Method on hover**: how each finding was found, in plain words |
| ![Dislikes](screenshots/03-dislikes.png) **Dislikes**: what each issue costs, what fixing it is worth, customers' words | ![Benchmark](screenshots/04-benchmark.png) **Benchmark**: brands side by side, strengths and weaknesses |
| ![One place](screenshots/06-place-profile.png) **One place**: vs peers and the period before, what to fix first | ![The reviews behind it](screenshots/07-reviews.png) **Evidence**: the reviews behind a finding, its timeline, text search |
| ![Map](screenshots/08-map.png) **Map**: every location by rating; here, the biggest drops first | ![Real Paris data](screenshots/09-real-paris-open-data.png) **Real data**: 14,500 Paris restaurants from open data |

<p align="center"><img src="screenshots/10-phone.png" alt="PlaceSignal on a phone" width="760"></p>

## One video per industry

Same app, same method, a different story in each. Each runs under two minutes.

| Industry | What the analysis finds | Video |
|---|---|---|
| Car dealerships | Poor updates and follow-up cost the most stars; delivery complaints spiked at one brand from March 2024 | [▶ automotive](videos/industry-automotive.mp4) |
| Casual dining | Price and portions cost the most stars; one burger chain's complaints jumped after its price rise, and who to learn from | [▶ restaurants](videos/industry-restaurants.mp4) |
| Fast food | Self-order kiosks: faster queues, but more wrong orders. A trade-off, found on its own | [▶ fast food](videos/industry-fast_food.mp4) |
| Fine dining | Cuisine complaints jumped at one group after its head chef left; a price rise at another | [▶ fine dining](videos/industry-fine_dining.mp4) |
| Supermarkets | Self-checkout: shorter queues, angrier machines; a supply problem that came and went | [▶ supermarkets](videos/industry-supermarkets.mp4) |
| Fashion | A stricter returns policy and what it cost; click & collect, before and after the fix | [▶ fashion](videos/industry-fashion.mp4) |
| Hotels | A renovation that cost guests their sleep, then paid off | [▶ hotels](videos/industry-hotels.mp4) |
| Gyms | Cancelling a membership is the worst experience; new contract terms at one chain made it worse | [▶ gyms](videos/industry-gyms.mp4) |
| Beauty salons | Running late costs the most stars; complaints about pressure to buy jumped at one chain after its new sales targets | [▶ beauty](videos/industry-beauty.mp4) |
| Barbers | Haircut quality costs the most stars; online booking ended the walk-in queues at one chain, a price rise hurt another | [▶ barbers](videos/industry-barbers.mp4) |

## AI that costs nothing to run

- **Open-source models on my own computers do the reading.** Qwen 3.8 (27B) on a Mac mini, through Ollama, read 8,960
  Paris restaurant reviews and 14,688 European car-dealership reviews. No per-review fees, and the reading runs entirely
  on my home network. (Two exceptions used Claude, a cloud model: it read the fast-food and fine-dining reviews, to save
  time, and labelled two small samples to check the local model: the 200 reviews below and 50 dealership reviews.)
- **Measured, not assumed.** On a benchmark of 200 real reviews it finds **87% of complaints, against 46%** for a
  hand-written rule set, and 84% of what it flags is right (66% for rules). The small 7B model I started with found 77% at
  71%, with the same instructions. Hand checks showed the small model filed general disappointment as price complaints, so
  code now checks every model: a price complaint must mention money (its price over-count went from 2× to about right).
  The model *reads*; every number is computed by code. (The benchmark labels were drafted by a larger AI model and partly
  corrected by hand; I report it as an estimate, not a final score.)
- **It finds what nobody was tracking.** Asked what customers mention outside the standard topics, the small model surfaced heat and
  missing air conditioning: only 19 reviews, but when it comes up the rating drops from 4.6★ to 3.1★. A small sample,
  so a lead to check rather than a conclusion, and one that is invisible in a fixed topic list.
- **It writes the summary, and can't make numbers up.** A one-click summary for a manager, written by the local model.
  Every number in it is checked against the data; an answer with an invented number is rejected.

## Built to run inside a company

- **Same setup, company infrastructure.** The app and the open-source model can run where the company's data already
  lives: a data platform such as Snowflake (which can host containerised apps and run open-source models on its own
  compute) or any internal server. Employees open a link and run their own analysis.
- **No per-query AI bill.** There is no AI vendor charging per review or per question; the cost is the compute the
  company already runs. Customer feedback stays inside the company's environment.
- **Live, not quarterly.** A review takes the model a few seconds, so feedback the company owns (its own review profiles,
  app-store reviews, survey and NPS verbatims, complaints) can be read and analysed as it arrives, not in a quarterly batch.

## Honest about the data

- **Demo mode** uses made-up brands and generated reviews: 53 brands, 6,435 locations and 455,000 reviews in English,
  French, German, Spanish and Italian. Paris is the showcase city, with busy flagships of several hundred reviews each. Real stories were planted in it (a policy change, a launch, a regional problem), so the
  app can show whether the analysis finds them without being told. It does, and the app shows the answers next to the
  findings. Everything that's made up is labelled as made up, on every screen.
- **Real data** shows actual places in Paris from open data: 14,500 restaurants from OpenStreetMap, matched to the
  official hygiene inspections (Alim'confiance), plus barbers, hair salons and car dealerships. Open data has no
  ratings, and the app says so instead of inventing them.
- On my own computer, a collector built into the app adds real Google ratings and reviews (official API, my own key, free
  tier), with live progress and filtered erase. That data stays private: it is never published, and it isn't in this
  repository or in these videos. In a company, the same pipeline would read the business's own feedback as it arrives.
- Every source declares what it may be used for, and the app enforces it: data that can't be published can't be exported
  or deployed.

## How it works

- **Statistics first, words second.** Every number is computed (rates with Wilson intervals, review-weighted averages with 95%
  intervals, a ranking that doesn't reward a handful of lucky reviews, Welch tests for regional gaps, step-change
  detection for "what changed when"). The sentences are written from those numbers and checked against them.
- **Review analysis in five languages**, by a transparent rule set or by the local AI model. Both are scored against
  labelled text, per topic, because a reader with a good overall score can still badly miscount a topic.
- **No servers, no paid services.** A static web app (React, TypeScript, MapLibre, ECharts), a Python data pipeline and
  an open-source model through Ollama. Running cost: €0.
- **Tested.** Unit tests for every metric, an end-to-end test suite of the main journeys, and the videos themselves are
  recorded by scripts, so they can be re-made after any change.

## Judgement calls

The choices that shaped it, because the method matters more than the screens:

- **Made-up data with planted stories.** Real reviews have no answer key. Planting known stories (a policy change, a
  launch, a regional problem) is the only way to prove the analysis finds things without being told.
- **The model reads, code counts.** The local model is better at spotting complaints but miscounts some topics, so it
  never produces a number. Every figure is computed and every sentence is checked against it.
- **Uncertainty is shown, not hidden.** Small samples are flagged and ranked conservatively, so a shop with three
  five-star reviews doesn't top the league table.
- **Data used within its rights.** No scraping; datasets with the wrong licence (e.g. academic-only) were rejected,
  and the app refuses to export or publish anything a source doesn't allow.
- **€0 by design.** A static site, open data and an open-source model, so the whole thing runs without a budget line,
  and could run inside a company without a new vendor.

## About me

I've spent 12+ years in consumer and market insights. I like questions that start messy ("why are our ratings
falling?") and end with something a team can act on. PlaceSignal is how I'd approach that today: clear questions,
honest statistics, data used within its rights, and a tool people can use without a manual.

**Let's talk:** [linkedin.com/in/pshovoldaev](https://www.linkedin.com/in/pshovoldaev/)

*PlaceSignal is a personal project. It is not affiliated with any employer, and no employer data was used.*
