# PlaceSignal

**What customers miss, where, and how sure we can be.**

A map shows you one place at a time. PlaceSignal compares thousands: what an area lacks, what customers complain about and praise,
which places to fix first, and whether a difference is real or chance.
I built it on my own, end to end, to show how I take a business question from raw customer feedback to an answer
a manager can act on.

*Petr Shovoldaev · 12+ years in consumer and market insights · Paris · [LinkedIn](https://www.linkedin.com/in/pshovoldaev/)*

[![Watch the 3-minute walkthrough](videos/posters/placesignal-overview.jpg)](https://pandasandchill.github.io/placesignal-showcase/)

▶ **[Try the app live](https://pandasandchill.github.io/placesignal-showcase/app/)** (best on a laptop) ·
**[Watch the videos](https://pandasandchill.github.io/placesignal-showcase/)** (no download, no ads).
The 3-minute walkthrough goes from where to act first to a single restaurant and its reviews, then the assistant and its rules, more
industries and real places in Paris.

---

## On real data: which chain is missing where?

[![Gaps in the UK](screenshots/10-gaps-uk.png)](https://pandasandchill.github.io/placesignal-showcase/app/)

The app opens on real, official data: 335,000 places that serve food in the UK, 48 chains, 360 council areas. Each area is compared with the
15 most like it (size, share of takeaways and pubs, mix of other chains).

**Would the list have been right?** I made the same lists with the data as it was in early 2025 and looked at where the chains turned up
afterwards: 607 first branches in a new area.

| List | New areas found in its top fifth |
|---|---|
| Similar areas already have one | **48%** |
| Biggest areas first | 33% |
| Luck | 20% |

**Where it fails:** for kinds of food (pizza, sushi, kebab) the same idea does not work. Areas that were short of one got fewer new places
than areas that already had plenty. An empty spot is a question to ask customers, not a plan, and the app says so on the page.

[Read how it was tested](https://pandasandchill.github.io/placesignal-showcase/where-next.html).

Also real: when it is hard to eat out in Paris, from the opening hours of 6,700 places.

---

## The review analysis in one minute

A chain with 500 locations gets thousands of reviews a month. Reading them doesn't scale, and an average star rating
doesn't say what to fix. PlaceSignal answers the questions an insights or operations team would actually ask:

| Page | Question | What it shows |
|---|---|---|
| **Priorities** | Where should I act first? | Brands and countries ranked by how far they sit below others in the same country, those with a known reason on top |
| **Reasons** | What is going wrong there? | Complaints and praise against others in the same country, who gets each one most, and the reviews with the sentences marked |
| **Gaps** | What is missing? | What customers often raise and rarely praise, and who does it best. On real places: chains and open moments an area lacks |
| **Places** | Which places exactly? | Every place against others of the same brand in the same country, in a list and on a map |
| **My report** | What do I tell others? | Charts and answers you kept; they work themselves out again on new data and say what moved |

A gap is called clear only when it is larger than chance would explain. The rest is shown in grey, and the app says so.

## What's in the app

- **An assistant on every page.** It sums up what you see and answers questions in plain words with one of 19 ready-made charts.
  A local AI may only choose the chart and reword the result. Every figure is computed, its text is checked against the facts, and
  a text that breaks a rule is not shown. The rules are there to read in the app.
- **It says what it can't answer**: profit, staffing or forecasts are not in reviews, and an unknown name is called unknown.
- **Everything is clickable**: a bar opens the places or reviews behind it, filters stay with you from page to page, and every
  view has its own link.
- **What changed, and when**: complaints that jumped after a specific month, found in the data with no date given to it.
- **How well each topic is read** is shown next to the topic, measured per topic.
- **Search anything** (⌘K), full-text search inside reviews in five languages, CSV export, printable report, and a phone layout.

## Screenshots

| | |
|---|---|
| ![Priorities](screenshots/01-priorities.png) **Priorities**: where to act first, with the reasons | ![The assistant](screenshots/02-assistant.png) **The assistant**: a question, answered with a computed chart |
| ![Reasons](screenshots/03-reasons.png) **Reasons**: what goes wrong there, compared with elsewhere | ![Every topic](screenshots/04-every-topic.png) **Everyone, every topic**: what stands out, in colour |
| ![Places](screenshots/05-places.png) **Places**: a fair ranking, as a list and on a map | ![One place](screenshots/06-one-place.png) **One place**: against similar ones, and what to look at first |
| ![Needs](screenshots/11-gaps-reviews.png) **Gaps in reviews**: often raised, too rarely praised | ![Paris](screenshots/12-gaps-paris.png) **Gaps in Paris**: when little is open |
| ![My report](screenshots/07-my-report.png) **My report**: saved answers that say what moved | ![Real Paris data](screenshots/08-real-paris-open-data.png) **Real data**: 14,500 Paris restaurants from open data |

<p align="center"><img src="screenshots/09-phone.png" alt="PlaceSignal on a phone" width="760"></p>

## On real data: is it the brand, or the dealer?

I compared about 1,900 car dealerships in France, Germany, Spain and the UK. **Brand and country explain only about 18% of the
differences in customer rating.** The rest is the dealer itself, its area and chance, so a brand average hides most of what a network
could act on. [Read the case study](https://pandasandchill.github.io/placesignal-showcase/case-study.html): how it was worked out, and what
it can't tell you. No brand names, ratings or reviews are published.

## One video per industry

Recorded before the Gaps page was added.

Same app, same method, a different story in each. A minute and a quarter each.

| Industry | What the analysis finds | Video |
|---|---|---|
| Casual dining | Staff attitude holds one chain back in France; another's price complaints jump from March 2025. | [▶ restaurants](videos/industry-restaurants.mp4) |
| Fast food | Better queues, more wrong orders: a trade-off at one chain. At another, delivery complaints jump. | [▶ fast food](videos/industry-fast_food.mp4) |
| Fine dining | One group's meals drag on in Germany; cuisine complaints jump at another from June 2025. | [▶ fine dining](videos/industry-fine_dining.mp4) |
| Hotels | Noise and sleep at one group, from the month the complaints started; better check-in at another, but more complaints about its staff. | [▶ hotels](videos/industry-hotels.mp4) |
| Car dealerships | Waiting time at the workshop puts one brand's German dealers first in line; a delivery problem that came and went. | [▶ automotive](videos/industry-automotive.mp4) |
| Supermarkets | Self-checkout: shorter queues, more complaints about the machines. And a loyalty scheme that landed badly. | [▶ supermarkets](videos/industry-supermarkets.mp4) |
| Fashion boutiques | Returns and exchanges at one label since September 2025; click & collect trouble that was fixed. | [▶ fashion](videos/industry-fashion.mp4) |
| Gyms | Crowding at peak times; an app problem that was fixed, and cancellation complaints that weren't. | [▶ gyms](videos/industry-gyms.mp4) |
| Beauty salons | Salons running late in Spain; complaints about pressure to buy jump at one chain from June 2025. | [▶ beauty](videos/industry-beauty.mp4) |
| Barbers | Waiting time in Italy; price complaints jump at one chain from September 2025. | [▶ barbers](videos/industry-barbers.mp4) |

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
- **It writes the summary under rules.** Eight rules, six of them tested in code: no number or name that isn't in the facts, no
  cause and effect, no promises, no certainty where chance is possible. The demo shows texts written ahead by Qwen 4 (35B) on my Mac mini.
- **It finds the right chart.** On 45 test questions, with slang, typos, French and German, the assistant picked the right chart, topic and
  scope 43 times with the local AI and 31 times without (the live demo). I tuned it on part of those questions, so expect less on new ones.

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
  tier), with live progress and filtered erase. That data stays private: apart from the one general finding above, nothing from it is published, and it isn't in this
  repository or in these videos. In a company, the same pipeline would read the business's own feedback as it arrives.
- Every source declares what it may be used for, and the app enforces it: data that can't be published can't be exported
  or deployed.

## How it works

- **Statistics first, words second.** Every number is computed (rates with Wilson intervals, review-weighted averages with 95%
  intervals, fair comparisons that count each place once, tests that allow for many comparisons at a time, step-change
  detection for "what changed when"). The sentences are written from those numbers and checked against them.
- **Review analysis in five languages**, by a transparent rule set or by the local AI model. Both are scored against
  labelled text, per topic, because a reader with a good overall score can still badly miscount a topic.
- **No servers, no paid services.** A static web app (React, TypeScript, MapLibre, ECharts), a Python data pipeline and
  an open-source model through Ollama. Running cost: €0.
- **Tested.** Unit tests for every metric, an end-to-end test suite of the main journeys, and accessibility checks on every page.

## Judgement calls

The choices that shaped it, because the method matters more than the screens:

- **Made-up data with planted stories.** Real reviews have no answer key. Planting known stories (a policy change, a
  launch, a regional problem) is the only way to prove the analysis finds things without being told.
- **The model reads, code counts.** The local model is better at spotting complaints but miscounts some topics, so it
  never produces a number. Every figure is computed and every sentence is checked against it.
- **Uncertainty is shown, not hidden.** Small samples are flagged and ranked conservatively, so a shop with three
  five-star reviews is not ranked at all.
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
