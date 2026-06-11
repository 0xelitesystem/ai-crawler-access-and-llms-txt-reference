# What to allow and what to block

The practical rule is to allow AI crawlers on public content you want discovered and cited, and to block only specific paths that are private, paid, or not meant for reuse. Blocking should be a short, intentional list, not a default posture. Decide per path, and lean toward allowing anything already public.

## Default to allow for public content

Marketing pages, blog posts, documentation, reference material, and product overviews are content you published to be found. Letting AI crawlers read them is consistent with that goal and makes you eligible for citation in AI answers. There is little to protect by blocking content that any human visitor can already load, and much to lose in visibility. For this category, allow is the sensible default.

## Block the genuinely private and paid

The paths worth disallowing are the ones where reuse or exposure would actually cost you. These include members-only and paywalled content, user account and dashboard areas, checkout and cart pages, internal search result pages, admin and login paths, and staging or development subdomains. Disallowing these keeps crawlers focused on your real public content and avoids wasting their attention on pages that should never appear in an answer. Remember that for truly sensitive areas, authentication, not robots.txt, is the real protection.

## Separate the decision per bot if you want

Because robots.txt matches rules per user-agent, you can make different choices for different crawlers. You might allow a live-answer bot that cites sources while disallowing a bot you associate with bulk training collection, or allow them all uniformly. There is no single correct split; it depends on how you value training use versus answer citation. The mechanism simply lets you encode whatever distinction you have decided on.

## Keep it maintainable

A robots.txt that grows contradictory or stale stops doing its job. Keep one clear block per crawler, comment why a path is blocked when the reason is not obvious, and revisit the file when you add sections to the site or when a vendor changes its user-agent string. Pair the file with a sitemap so allowed content is easy to find, and test changes by fetching the file directly. A short, current, well-reasoned file beats a long one nobody understands.
