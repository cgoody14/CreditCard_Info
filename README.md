# Which card

A small app that says which card to use, for Amex Platinum, Chase Sapphire Preferred and United Explorer.

- `app/index.html` is the whole app: quick questions, chat, credit tracker and card benefits.
- `app/catalog.json` holds every card fact. Update this file when terms change, and set `checked` to the date.

It runs as a Claude artifact. Claude provides the chat (`sample`, with web search) and saves which credits are used (`db`, one document per credit under `marks/`, and saved offers under `offers/`). Without them the quick questions still work, but chat and saving don't.

To preview it: `cd app && python3 -m http.server`, then open http://localhost:8000.

## Editing the catalog

- `credits[].every` is `month`, `quarter`, `half`, `year`, `anniversary` or `once` (with `ends`). Used marks reset by themselves when the period changes.
- `places[].steps` runs in order. A step with `credit` is skipped once that credit is used. A step with `when` shows as an exception. The first step without `when` is the pick.
- `places[].x` is points per dollar for each card, with 0 for not accepted.
- `promos` holds public, limited-time offers. `place` ties one to a quick question and `words` to typed ones. Expired ones hide themselves.
