# robots.txt for AI bots

robots.txt controls crawler access by naming a user-agent and then allowing or disallowing paths for it. To manage AI crawlers, you add a block for each named bot, such as GPTBot, ClaudeBot, PerplexityBot, and Google-Extended, and set its rules. The file lives at the root of your domain, at /robots.txt, and applies to that host.

## The named AI user-agents

The common AI crawler user-agents to know are GPTBot (associated with OpenAI), ClaudeBot (associated with Anthropic), PerplexityBot (associated with Perplexity), and Google-Extended. Google-Extended is special: it is not a separate crawler that fetches pages but a token that tells Google whether your content may be used for certain generative AI purposes, applied on top of normal Googlebot crawling. Each vendor publishes its current user-agent strings, and they can change, so confirm the exact token from the vendor before relying on it.

## Allowing a bot

To allow a bot fully, you either list it with no disallowed paths or simply do not disallow it, since the default for an uncrawled path is allowed. An explicit allow block looks like a User-agent line naming the bot followed by an empty Disallow line, which means nothing is blocked. Being explicit is useful as documentation of intent, even though silence already permits crawling for well-behaved bots that find no matching rule.

## Disallowing a bot

To block a bot, you write a User-agent line for it and then a Disallow line with a single slash, which blocks the whole site for that agent. To block only part of the site, you list specific paths after Disallow, one per line, so the bot is kept out of those directories while the rest stays open. Rules are matched per user-agent, so blocking GPTBot does not affect ClaudeBot unless you write a rule for ClaudeBot too.

## Practical structure

A clean file groups one block per user-agent, keeps a general block for everyone else, and avoids contradictory rules. Put the most specific user-agent blocks first, keep a catch-all block using an asterisk for the rest, and point to your sitemap with a Sitemap line at the end. Test the file by fetching /robots.txt in a browser to confirm it is served as plain text, and remember that a typo in a user-agent name silently means the rule matches nothing.
