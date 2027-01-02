# Define Bot

Someone mentioned renormalization and you want a quick refresher? Comment `u/define-bot !define [renormalization]`. The bot replies with a short excerpt from the English Wikipedia article and a link to keep reading.

Gemini picks the article. The excerpt comes straight from Wikipedia. Mods can set a subject for the subreddit so an ambiguous term like `spin` is more likely to bring up the physics article.

## Fetch Domains

- `generativelanguage.googleapis.com` - Resolves the requested term to a Wikipedia article title using Google Gemini, with an optional subreddit subject hint and Google Search grounding. Gemini selects the article; it does not write the excerpt.
- `en.wikipedia.org` - Retrieves the article introduction as plain text through the MediaWiki API; the returned title is used to construct the article link.

See the [Devvit HTTP fetch requirements](https://developers.reddit.com/docs/capabilities/server/http-fetch-policy#documentation-requirements).

Built by AllHailSeizure.

[Terms of Service](https://allhailseizure.github.io/define-bot/terms/) · [Privacy Policy](https://allhailseizure.github.io/define-bot/privacy/)
