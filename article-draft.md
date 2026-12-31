# SponsorDesk: A Sponsorship Pipeline Desk for Indie Open-Source Authors

> Draft for AWS Amplify Your Ideas (Commercial Potential), deadline 2027-01-16 15:59 Beijing.
> TODO before publishing: live Amplify URL, Agent Toolkit Amplify skill usage proof. Demo video: https://vimeo.com/1258927068 Do not claim Amplify usage until it actually happens.
> Interim live demo (GitHub Pages mirror, verified live 2026-12-30): https://waw666waw666.github.io/sponsordesk/ — public repo: https://github.com/waw666waw666/sponsordesk

## The problem nobody prices

An indie open-source project that starts getting stars also starts getting sponsor emails. That sounds like good news, and it is — right up until the author has to answer the questions hiding inside every inquiry. What is a README placement actually worth for a project with a thousand stars and twenty thousand monthly views? Which vendor is in which stage: first contact, quoted, negotiating, live, renewing? What was promised to each sponsor, and has every promised placement actually shipped — the README banner, the demo preset, the pinned post? Today most authors run this pipeline out of a notes file, a chat thread, and memory. The result is predictable: quotes invented on the spot, follow-ups forgotten, placements that were paid for but never verified live, and renewals that lapse because nobody noticed the date.

SponsorDesk is a small, focused desk for exactly this job. It is not a CRM and it does not try to be one. It does four things an indie author actually needs, and it does them in one page.

## What SponsorDesk does

First, a pipeline board. Each vendor is a card with a stage — Lead, Contacted, Negotiating, Live, or Renewal due — and the board persists locally, so the state of every conversation survives a closed tab. Moving a vendor forward is one click, and the whole pipeline is visible at a glance instead of scattered across inboxes.

Second, a transparent pricing calculator. The author enters the numbers they can defend — GitHub stars, monthly README views, and the placement rank being offered — and SponsorDesk returns a monthly price range with the rule shown, not hidden. Transparency matters here twice over: the author can explain the quote to a vendor without hand-waving, and the same rule applied to every vendor keeps pricing fair and consistent instead of depending on mood or memory. A floor tier keeps small projects from quoting themselves into embarrassment, and rank is priced explicitly because first placement is worth more than third.

Third, one-click outreach templates. The first email to a vendor is the one authors rewrite from scratch every time and usually send late. SponsorDesk generates short, peer-toned drafts from the pipeline card and the calculated range — first outreach, a follow-up when there is no reply, and a renewal note before a placement expires — ready to paste into any mail client. The templates state the offer plainly, keep the price fixed rather than revenue-share, and leave the author in control of sending. A revenue and renewal-risk panel sits above the board: contracted monthly revenue, weighted pipeline forecast, placements expiring within 30 and 90 days, category and rank conflicts among live sponsors, and the next three actions by urgency, so renewals are worked before they lapse instead of discovered after.

Fourth, a delivery checklist and report. When a sponsor goes live, SponsorDesk lists every promised placement and lets the author tick each one only after verifying it on the live page. The report view then shows, per sponsor, what was promised, what is verified, and what is still outstanding. This closes the most expensive gap in indie sponsorship: being paid for a placement that quietly never shipped, or shipping a placement nobody confirmed.

## Why this has commercial potential

The customer is easy to name: every indie maintainer whose project crossed the threshold where vendors start writing in, but who has no sales team and no time to become one. That population grows with every popular repository, and the pain is recurring — pipelines, quotes, and renewals repeat every month. SponsorDesk can start free and local, then charge for the things authors will pay for once money is flowing: shared pipelines for co-maintainers, renewal reminders, verified-placement monitoring that re-checks live pages on a schedule, and a public sponsor page generated from the same data. Each paid feature attaches directly to revenue the author is already earning, which is the easiest kind of software to sell.

## Built small, on purpose

The prototype is a single self-contained page with synthetic demo data — no real vendor information — so anyone can open it and understand the whole product in a minute. That smallness is deliberate: the value is in the workflow, not in infrastructure. Deploying it on AWS Amplify gives it a real public home with HTTPS and continuous deployment from the repository, which is exactly the step between a local prototype and something an author can share with a co-maintainer or a prospective sponsor. From there, the roadmap is incremental: accounts and shared boards when collaboration demands it, scheduled placement checks, and exportable monthly sponsor reports.

Indie sponsorship already works; it is just run on memory and goodwill. SponsorDesk gives it a desk: a board, a defensible price, a ready email, and proof of delivery. That is a tool an author opens every week — and tools that guard revenue earn their keep.

<!-- word count verified 2026-12-30: 908 words incl. headings/TODO; re-verify after inserting Amplify/video links -->
