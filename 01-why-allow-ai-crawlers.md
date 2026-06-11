# Why allow AI crawlers

Allowing AI crawlers lets AI systems read your content so they can summarize it, quote it, and cite your site as a source in their answers. If you block them, your pages cannot appear in those answers at all, which removes a growing channel of discovery. For most public content meant to be found, allowing is the default that serves your interest.

## What citation buys you

When an assistant answers a question using your page, it can name your site and link to it. That link is a referral and a credibility signal: it tells the reader that your content was good enough to ground an answer. As more search and discovery shifts into conversational tools, being readable by those tools is the equivalent of being indexable by search engines a decade ago. Blocking the crawler does not make you more private; it makes you absent from the answer.

## Training access versus answer access

It helps to separate two things. Some crawlers fetch content to help build or improve models (training), and some fetch content to answer a live user question and cite a source (retrieval). A bot like GPTBot has been associated with training collection, while live-answer fetching cites sources back to readers. You may feel differently about the two, and robots.txt lets you allow one purpose while disallowing another by naming the specific user-agents involved. The choice is yours to make per bot.

## The cost of blocking

Blocking everything is simple but blunt. It protects nothing that was not already public, since the content is still served to human browsers, and it costs you presence in AI answers and the referrals that follow. The defensible reasons to block are specific: paid or members-only content, private user areas, staging paths, and material you do not want reused at scale. Blanket blocking of public marketing and reference content usually trades visibility for a sense of control that the file does not actually provide.

## A note on enforcement

robots.txt is a voluntary standard. Reputable crawlers from established companies honor it; poorly behaved scrapers ignore it. So treat robots.txt as a way to communicate intent to good actors, not as a security control. If content must truly be protected, put it behind authentication, because a disallow line will not stop a bot that has chosen not to listen.
