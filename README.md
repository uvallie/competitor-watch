<p align="center"><img src="assets/banner.png" width="100%" alt="Competitor Watch by Alina Runs Agents"></p>

<p align="center"><b>English</b> · <a href="README.uk.md">Українською</a></p>
<p align="center"><a href="https://t.me/alinarunsagents">Telegram</a> · <a href="https://www.instagram.com/alinarunsagents">Instagram</a> · <a href="https://www.threads.net/@alina.runs.agents">Threads</a> · <a href="https://alinauvarova.com">alinauvarova.com</a></p>

# Competitor Watch

Who changed their prices? Which competitors are running ads? What are they promising customers?

**Competitor Watch** is a free, platform-independent AI skill from [Alina Runs Agents](https://alinauvarova.com). Give your assistant a market and a few competitors, or ask it to build the shortlist. Get a report with dated sources, an interactive HTML dashboard and one idea to test.

**[Download the skill (.zip)](https://github.com/uvallie/competitor-watch/releases/latest/download/competitor-watch.zip)** · [Read the instructions](SKILL.md) · [Download the sample dashboard](https://github.com/uvallie/competitor-watch/releases/latest/download/dashboard.html)

![A dashboard for four fictional schools. Filter by active ads, expand a competitor and review a new entrant.](assets/demo-en.gif)

*Fictional data. The skill and template are in English. The assistant asks questions in your language and can generate the report and dashboard in the language you choose.*

## Quick start

1. Download and unzip the skill. Keep `SKILL.md` and `assets/dashboard.html` together.
2. **Using an agent with skills?** Import the `competitor-watch` folder into its skills directory. **Using a chat assistant?** Attach both files to a conversation. If file uploads are unavailable, paste the instructions from `SKILL.md` and ask for a text report.
3. Try this prompt.

> Use Competitor Watch. I run an online English school for adults in Ukraine. Suggest five direct competitors and the search phrases my customers might use. Check trial offers, prices and public ads on Meta and Google. Show me the sources and build a dashboard in English.

The assistant asks for missing details such as priority competitors, keywords to exclude, locations, languages and reporting frequency. You can answer “suggest some” if you’re unsure.

## What to look for

| Question | What the skill checks |
| --- | --- |
| Who changed their offer? | Official pricing pages, plan terms, product launches and availability. |
| Who is advertising? | Public listings in [Meta](https://www.facebook.com/ads/library/), [LinkedIn](https://www.linkedin.com/ad-library/) and [Google](https://adstransparency.google.com/). Compare messages, formats, dates and landing pages where available. |
| Who just entered the market? | Evidence of a launch, so a newly discovered business isn’t mistaken for a new entrant. |
| What should I test? | One recommendation linked to the findings and a metric to evaluate it. |

## Run it again

Keep the first report as your baseline. If your assistant has no persistent storage, attach it to the next conversation.

> Compare this week with the attached report. Keep the same country and ad filters. Show what changed, link each finding to its source and flag anything you couldn't verify.

Live research needs web access. Without it, supply pages or exports. A library may hide results or show only historical ads. The skill flags missing evidence and avoids guessing spend or performance. It never needs ad account credentials.

The dashboard opens offline after generation. Creating it requires an assistant that can read and write HTML. Recurring checks require a scheduler in your chosen system and explicit setup. Downloading the files starts no background jobs.
