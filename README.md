# Claude Code skills for landing pages

26 free skills that build landing pages and their sections: pricing, FAQ, testimonials, feature tabs, comparison tables, contact forms and more. Each writes plain HTML with your own words and colours. They work with Claude Code, Codex, Cursor and other agents that read `SKILL.md`.

![A pricing section with a monthly and yearly switch](assets/pricing-kit.gif)

## Install

```bash
npx skills add lookbkdev/landing-page-skills-for-claude-code
```

It lists the skills and asks which ones to install, and for which agents: Claude Code, Codex, Cursor and others that read `SKILL.md`. To take one without questions:

```bash
npx skills add lookbkdev/landing-page-skills-for-claude-code --skill pricing-kit -a claude-code -g -y
```

The `skills` CLI needs Node.js 22.20 or later. In Claude Code you can use the plugin commands instead:

```
/plugin marketplace add lookbkdev/landing-page-skills-for-claude-code
/plugin install landing-page-skills@landing-page-skills
```

No account and no API key. The skills run on your machine and none of them calls an AI model.

Then ask for it in plain words:

> Build a pricing section for my app: Free, Pro at $12 a month and Team at $30. Yearly is two months free.

## Which skill builds what?

| Skill | What it produces | Preview |
| --- | --- | --- |
| [Mono Editorial Landing](skills/mono-editorial-landing/SKILL.md) | Black-and-white editorial landing page as one responsive HTML file with a working waitlist form | [see it](https://lookbk.dev/skills/mono-editorial-landing?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Waitlist Glow](skills/waitlist-glow/SKILL.md) | One-screen waitlist or coming-soon page as a single HTML file, with the sign-up tested end to end | [see it](https://lookbk.dev/skills/waitlist-glow?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Phone Screen Showcase](skills/phone-screen-showcase/SKILL.md) | Mobile-app landing hero: a phone that walks through 3 to 5 app screens (HTML page, paste-in embed, 1080p preview video) | [see it](https://lookbk.dev/skills/phone-screen-showcase?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Proof Band](skills/proof-band-kit/SKILL.md) | "Trusted by" band with logos and sourced figures (HTML page, paste-in embed, preview video) | [see it](https://lookbk.dev/skills/proof-band-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Feature Tabs](skills/feature-tabs-kit/SKILL.md) | Product features section with tabs and a stage drawn as real interface (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/feature-tabs-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [How It Works](skills/process-steps-kit/SKILL.md) | Process section drawn as a project schedule (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/process-steps-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Integrations](skills/integrations-kit/SKILL.md) | Integrations section and searchable directory showing what syncs (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/integrations-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Spec Sheet](skills/spec-sheet-kit/SKILL.md) | Hardware spec section drawn as an engineering drawing with a linked spec table (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/spec-sheet-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Testimonial Wall](skills/testimonial-wall/SKILL.md) | Social-proof section: rating, lead quote, review wall, case cards, press strip (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/testimonial-wall?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Honest Comparison](skills/compare-table-kit/SKILL.md) | "Us vs alternatives" comparison section with a sourced fact in every cell (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/compare-table-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Pricing Kit](skills/pricing-kit/SKILL.md) | Pricing section with monthly/yearly switch and optional usage calculator (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/pricing-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Fee Calculator](skills/fee-calculator-kit/SKILL.md) | Fee calculator section for transfer, payroll or card-processing pages (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/fee-calculator-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Services Menu Kit](skills/services-menu-kit/SKILL.md) | Agency services section set like a menu, with set-menu totals and a help-me-choose form (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/services-menu-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Booking Slots](skills/booking-slots-kit/SKILL.md) | Appointment booking section with free times worked out from opening hours and shifts (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/booking-slots-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Story Rail](skills/story-rail-kit/SKILL.md) | Horizontal scroll-snap rail of cards for case studies, articles or products (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/story-rail-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [FAQ Kit](skills/faq-kit/SKILL.md) | FAQ section with a short answer beside every question, search and FAQPage structured data (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/faq-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Newsletter Signup](skills/newsletter-kit/SKILL.md) | Newsletter signup page or section that shows the latest issue and posts to your list's form (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/newsletter-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Contact Desk](skills/contact-kit/SKILL.md) | Contact section whose form reshapes by reason, with reply times from working hours (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/contact-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Closing CTA Kit](skills/closing-cta-kit/SKILL.md) | Closing call-to-action band in three layouts: ticket, poster or sentence (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/closing-cta-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Footer Kit](skills/footer-kit/SKILL.md) | Landing-page finale and footer in four layouts (HTML page, embed, preview video) | [see it](https://lookbk.dev/skills/footer-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [About Page](skills/about-story-kit/SKILL.md) | About page with a dated milestone record, people and footnoted numbers (HTML page, preview video) | [see it](https://lookbk.dev/skills/about-story-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Work Index](skills/portfolio-index-kit/SKILL.md) | Portfolio index for a designer, studio or photographer, with a case page per project (HTML site, preview video) | [see it](https://lookbk.dev/skills/portfolio-index-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Shop Collection](skills/shop-collection-kit/SKILL.md) | Collection page for a small brand with filters, quick view and a bag slip (HTML page, preview video) | [see it](https://lookbk.dev/skills/shop-collection-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Journal Index](skills/journal-index-kit/SKILL.md) | Journal or blog front page and article pages from Markdown, plus RSS feed and sitemap (HTML site, preview video) | [see it](https://lookbk.dev/skills/journal-index-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Event Page](skills/event-page-kit/SKILL.md) | Event page with a multi-room timetable, speakers, tickets and calendar files (HTML page, .ics files, preview video) | [see it](https://lookbk.dev/skills/event-page-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |
| [Trip Itinerary](skills/itinerary-kit/SKILL.md) | Guided-trip itinerary page with a route map drawn from coordinates (HTML page, preview video) | [see it](https://lookbk.dev/skills/itinerary-kit?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme) |

## What they look like

Each picture is a page the skill built. The brands are made up.

**FAQ Kit**

![FAQ Kit example](assets/faq-kit.webp)

**Testimonial Wall**

![Testimonial Wall example](assets/testimonial-wall.webp)

**Feature Tabs**

![Feature Tabs example](assets/feature-tabs-kit.webp)

**Honest Comparison**

![Honest Comparison example](assets/compare-table-kit.webp)

**Mono Editorial Landing**

![Mono Editorial Landing example](assets/mono-editorial-landing.webp)

**Contact Desk**

![Contact Desk example](assets/contact-kit.webp)

## Questions

**Can one skill build the whole page?** Mono Editorial Landing and Waitlist Glow each build a complete page. The others build one section, or one kind of page such as an event page, a shop collection or a journal, so pick the ones you need.

**What does it need?** Node.js 18 or newer, plus Chrome, Chromium or Edge for the checks and preview videos. Work Index also uses Chrome to resize your pictures when it builds. FFmpeg is needed only to record a preview video. There are no npm packages to install.

**Does it work with React or Webflow?** Every skill except Mono Editorial Landing and Waitlist Glow also writes an HTML embed to paste into a page you already have. They aren't React components, and an embed can be too long for some site builders' embed blocks. There, host the built page and show it in an iframe.

**Can I use it for client work?** Yes. The skills are MIT licensed. The few bundled third-party files, such as fonts, keep their own open licences, listed in each skill's `NOTICE.md`.

## More from Lookbk

These come from [Lookbk](https://lookbk.dev/?utm_source=github&utm_medium=repo&utm_campaign=landing-skills-readme), which makes free and paid agent skills for website heroes, launch videos and slide decks. More of our free skills are in [lookbk-skills](https://github.com/lookbkdev/lookbk-skills); for the top of the page, see [hero-section-skills-for-claude-code](https://github.com/lookbkdev/hero-section-skills-for-claude-code); for a launch video, see [launch-video-skill-for-claude-code](https://github.com/lookbkdev/launch-video-skill-for-claude-code).

## License

[MIT](LICENSE)
