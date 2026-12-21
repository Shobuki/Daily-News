# hn-daily-digest

A daily archive of the [Hacker News](https://news.ycombinator.com) front page.

Every 3 hours a GitHub Actions job takes a snapshot of the front page and merges it into that day's archive. Stories that have dropped off are kept, and stories still on the page get fresh points and comment counts. By the end of the day the archive holds every story that reached the front page:

- `archive/YYYY/MM/YYYY-MM-DD.md`: a readable table of the day's stories, sorted by points
- `archive/YYYY/MM/YYYY-MM-DD.json`: the same data, ready for analysis

It uses the public [Algolia HN API](https://hn.algolia.com/api), falls back to the [official Firebase API](https://github.com/HackerNews/API), and has no dependencies beyond the Python standard library.

## Run it locally

```sh
python scripts/digest.py
```

<!-- digest:start -->
### Latest: [2026-12-21](archive/2026/12/2026-12-21.md)

Top 10 of 53 stories so far, last updated 2026-12-21 15:29 UTC. **53** days archived.

| # | Story | Points | Comments |
|--:|---|--:|--:|
| 1 | [Block Anthropic traffic from your websites](https://github.com/LEXUGE/robotic) <sub>github.com</sub> | 1488 | [613](https://news.ycombinator.com/item?id=50976255) |
| 2 | [To Anthropic: "Not a great way for paying back what you learned from others"](https://twitter.com/arthurmensch/status/2134902728568774739) <sub>twitter.com</sub> | 887 | [363](https://news.ycombinator.com/item?id=50988103) |
| 3 | [Goodbye, Anthropic](https://verne.sh/goodbye-anthropic/) <sub>verne.sh</sub> | 849 | [392](https://news.ycombinator.com/item?id=50983207) |
| 4 | [Ask HN: What are your predictions for 2027?](https://news.ycombinator.com/item?id=50977627) <sub>news.ycombinator.com</sub> | 698 | [1440](https://news.ycombinator.com/item?id=50977627) |
| 5 | [I got a live feed of everyone's Gemini chat titles](https://paul.koeck.dev/writeups/gemini-chat-titles) <sub>paul.koeck.dev</sub> | 600 | [173](https://news.ycombinator.com/item?id=50980867) |
| 6 | [Mistral 5 Architecture Notes](https://sebastianraschka.com/blog/2026/mistral-5-architecture-notes.html) <sub>sebastianraschka.com</sub> | 554 | [59](https://news.ycombinator.com/item?id=50952276) |
| 7 | [Unexpected goal drift during use of an internal model](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) <sub>openai.com</sub> | 473 | [495](https://news.ycombinator.com/item?id=50982847) |
| 8 | [Anthropic's Endgame: AI Guardrails Enforced by Law, Verified by Cryptography](https://danclark.org/blog/anthropic-verified-ai-guardrails) <sub>danclark.org</sub> | 407 | [127](https://news.ycombinator.com/item?id=50983657) |
| 9 | [Anthropic's developer backlash has officially broken a GitHub record](https://twitter.com/hanoverr56/status/2134663585133412667) <sub>twitter.com</sub> | 373 | [181](https://news.ycombinator.com/item?id=50983734) |
| 10 | [We Still Need to Memorise](https://www.dcaulfield.com/memorisation-chatgpt) <sub>dcaulfield.com</sub> | 324 | [117](https://news.ycombinator.com/item?id=50945257) |
<!-- digest:end -->
