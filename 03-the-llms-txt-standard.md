# The llms.txt standard

llms.txt is a proposed standard file that you place at the root of your domain to give AI systems a clean, curated guide to your most useful content. Unlike robots.txt, which says where bots may go, llms.txt says where the good content is and presents it in a format easy for a model to read. It is guidance, not access control.

## What problem it solves

A normal web page is wrapped in navigation, ads, scripts, and markup that make it harder for a model to extract the substance, and a large site offers no obvious map of what matters most. llms.txt addresses both by offering a single Markdown file that lists your key pages with short descriptions and links, so an AI system can find your important content quickly and read it cleanly. It is the difference between handing someone a tidy index and asking them to wander the whole building.

## Where it lives and how it looks

The file sits at /llms.txt at the root of your domain, served as plain text in Markdown. The convention starts with an H1 of your site or project name, an optional short summary in a blockquote, and then sections of links grouped under H2 headings, each link followed by a brief note on what the page covers. Some sites also publish llms-full.txt, a longer file that inlines the actual content of those pages rather than only linking to them, for systems that want the full text in one place.

## What to put in it

Include the pages you most want understood and cited: core documentation, key reference articles, product or service overviews, and important policies. Keep descriptions short and factual so the model knows what each link contains. Leave out clutter, duplicate pages, and anything low value. Because you are curating, llms.txt is also a chance to present your content in the order and framing you prefer, rather than leaving a crawler to guess at structure.

## Its current status

llms.txt is a community proposal, not an official requirement, and adoption by AI vendors is uneven and evolving. Publishing one costs little and can only help systems that do read it, but it does not replace robots.txt, a sitemap, or good on-page structure. Treat it as a helpful, optional layer: a clean front door for AI readers that complements, rather than substitutes for, the standard files search and AI crawlers already expect.
