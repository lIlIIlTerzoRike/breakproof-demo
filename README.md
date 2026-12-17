# Breakproof (demo): landing page da strategy memo

Single-file static demo built from `Strategy_Memo___Startup_Shortlist.md` (in Downloads): the four services from the memo as selectable pilots, with prices and contributor payment rules taken from the memo, and all samples explicitly marked illustrative.

## Pitch

- Name: **Breakproof** (break plus proof).
- Hook: "We break your app before your users do."
- Coined word: **breakproofing**, a 48-hour test where real people attack a staging build on real phones, accounts, and languages, and every verified failure returns with a recording, a rerunnable test, and a draft fix PR.
- Line under the hook: "Swarm of Agents? No! Let's swarm Real People into Solving Problems." Current-generation AI tools handle scanning and drafting at machine speed, subject to human verification; real people swarm the staging build.

## Run it

- Open `index.html` directly in a browser, or serve the folder with any static server (for example `python -m http.server` inside this folder).
- No build step, no external requests, no fonts or images loaded from the network. One self-contained file.

## How the page maps to the memo

| Page section | Memo idea |
| --- | --- |
| Service 1: Pre-launch audit and fix pack, $499 to $1,499, 48 hours | Idea 1: Ship-Safe Pre-Launch Audit and Fix Fleet (video walkthrough + ready-to-merge PR) |
| Service 2: Agent stress-test sprint, $1,000 to $2,500 per sprint | Idea 2: Crowdsourced Red-Teaming and Eval Datasets (CI/CD evaluation dataset, 30 to 50 synthetic variations per real failure) |
| Service 3: Localized distribution pilot, $1,000 to $2,000 pilot | Idea 3: Localized Tech and SaaS Micro-Distribution (localized assets plus real screen recordings, verified views dashboard) |
| Service 4: Real-device GEO and funnel audit, $500 to $1,500 per month | Idea 4: Real-Device GEO and Funnel Monitoring (10 commercial prompts per city, monthly executive report) |
| Contributors section and payment table | Two-tier model: core team of 3 to 5 plus paid contributor network. Audit contributors share 50 to 60 percent of the fee; agent hunters get a bounty per unique verified failure mode; distribution contributors are paid per 1,000 verified views or per qualified signup; GEO contributors get a fixed micro-payout per verified audit |
| Hero dispatch board | The combined offer: real people on real devices try to break the product, software multiplies verified failures into rerunnable tests |

## Placeholders to replace before the official launch

- Brand name "Breakproof" and the target logo mark: working names proposed for the demo. Check name and domain availability before the official launch.
- Real contact email and form endpoint: both forms are demo-only. They validate input and show a summary with a copy button, but nothing is sent anywhere.
- Estimator scope factors (x1.4, x1.5, x1.6): demo multipliers applied to the memo base ranges. Base ranges themselves come from the memo and stay unchanged.
- All sample rows and tables: format examples showing what a deliverable looks like. They are not client results. Distribution metrics in the sample stay blank on purpose, because real numbers only exist after a pilot runs.

## Verification performed

- Contrast: 39 text pairs computed with a script (WCAG relative luminance, alpha-composited), 0 failures. Tightest pairs: white on accent fill 4.59:1 in both schemes, light secondary text on white 4.89:1, dark accent text on grouped background 4.84:1. Secondary muted color is used for icons only, never for text.
- Impeccable detector: heading findings fixed (single H1, no skipped levels). The 10 remaining cramped-padding findings were measured in Chromium and are false positives: first table cell text sits 17px inside its scroller border, first service summary text sits 21px inside its list border. The detector measures wrapper boxes and ignores padding on the children.
- Browser tests in real Chromium (agent-browser): console clean; tabs respond to click, ArrowRight, Home, End; estimator shows exact memo ranges ($499 to $1,499 for audit, $800 to $2,400 for GEO with the wider scope) and syncs the pilot form; service links preserve an already chosen wider scope; dispatch log pauses and resumes, stays capped at 4 rows, and starts paused with an honest "Play" label under reduced-motion unless the visitor explicitly presses Play; both forms tested with real submit clicks (invalid input focuses the first field and shows named errors, valid input shows a success panel focused on its heading, editing after success hides the stale panel, copy button reports "Copied"); anchors land clear of the sticky toolbar; mobile 390px has no horizontal overflow and the footer clears the floating tab bar.
- Screenshots: `shots/` folder (desktop and mobile, light and dark, sample tables, plus the simulated walkthrough player tested for step advance, pause, replay, and static reduced-motion state; currency fix moment checked (gray USD from the start, turns red while a straight red bar draws across it stroke by stroke, then exits upward as the green euro drops in and settles)).
- Motion: hero entrance in a light stagger, scroll reveals for section blocks (IntersectionObserver, once only), fade on tab panel switches and form success panels, a short pulse on the estimator amount when it changes value, an instantly toggled deeper toolbar shadow after scrolling (no transition, so the glass bar never repaints), and micro transitions on buttons, tabs, fields, and service rows. All animation is transform and opacity only, with expo/quint easing at 150 to 450ms. Focus safety: a reveal target containing focus becomes fully visible within 120ms, a 3 second safety timeout reveals anything the observer missed, a print rule forces all targets visible, and switching reduced motion on after load disarms the reveals in JS. Every entrance is gated on `prefers-reduced-motion: no-preference` in CSS and checked again in JS before reveals arm, so under reduced motion nothing starts hidden and durations collapse to near zero. Verified in Chromium: hero animation name and duration, reveal opacity returning to 1 after scroll, tab ArrowRight still working with the panel animation applied, estimator pulse class on value change, success panel animation on submit, and a reduced-motion emulation run with 0 reveal targets armed and all content visible. The dispatch log row entrance and Pause/Play behavior from the first pass are unchanged.

Accessibility note: automated and manual checks were run, but conformance is not claimed. Screen-reader testing with real assistive technology is still outstanding.

## Before public launch: legal gate

Copy-level fixes from the legal review are applied in the page: the unsubstantiated superlative is gone, the 48-hour clock is defined, draft fixes are framed as proposals for client review, the free check no longer promises findings, sweeping market claims are softened, trademark and USD ex-tax/non-binding-estimate lines are added, contributor pay carries a no-guarantee line, distribution copy requires paid-promotion disclosure, and both forms warn against entering secrets. Inline "Terms and Conditions apply" tags mark dispute-prone phrases (prices, timings, deliverables, payment rules, samples); full text lives in terms.html, linked from the footer, the hero note, and pricing. A legal re-review removed the misleading Fair Use tags: third-party names now carry descriptive-reference wording only. Terms sections 11 to 14 add the demo privacy notice, AI-use transparency mapping requirement, accessibility statement, and lawful-outreach rule. The simulated walkthrough on the page is labeled simulated and illustrative, shows no real client data or results, and its flow wording follows the qualified terms above.

Still required before the URL is used publicly or sent to prospects (sending it counts as solicitation):

- Clear the Breakproof name, domains, and company name in trademark and company registers; do not use a registration symbol unless registered. Preliminary web searches on 17 December 2026 found existing software projects using the Breakproof name in quality and testing contexts (for example Yotpo open-source tooling and Auditscan), so a formal clearance opinion is required and a rename may be needed. A search result is not a clearance opinion.
- Publish an operator imprint: legal entity name, registered address, company registration, VAT/GST ID, and contact email/phone. Intentionally omitted from this private demo by team decision; mandatory before any public use, and the rest of this gate is not waived.
- Privacy notice drafted in terms section 11 for the demo (forms send nothing, no cookies or analytics, hosting-log caveat stated). Before any live endpoint or hosting: complete controller details, lawful-basis assessment, recipients, transfers, and retention; sign the client data-processing pack required before staging, repo, or credential access (terms section 5 lists its contents).
- Rules of engagement are specified in terms sections 1, 5, and 9 (authorised systems only, scope limits, evidence handling, production-data exclusion, IP in reports and pull requests to be settled in the signed agreement, liability cap and insurance position recorded before work). Executed signed terms are still required before the first paid pilot; drafting the rules is not a substitute for signing them.
- Contributor agreement contents are specified in terms section 6 (concrete amounts, verifier, caps, currency, payment date, taxes and expenses, dispute route; status mapped per country before assignments; no assignments before signature). Country classification mapping and signed agreements are still required before any assignment.
- Estimator scope factors stay explicit demo placeholders that can exceed headline ranges (terms section 3); reconcile them with real scope rules or drop the scopes before public pricing. Subscription renewal and cancellation terms plus quote validity, inclusions, and acceptance criteria must be stated in each written agreement (terms sections 2 and 3).
- Distribution rules are specified in terms section 7 (genuine accounts only, publishing permission and asset licence, paid and material-connection disclosure per platform rules and advertising law, validity criteria, correction or takedown of flagged content). Campaign-specific rules still belong in each written campaign agreement.
- Accessibility statement drafted in terms section 13 with checks performed so far listed and no conformance claim. A full assistive-technology audit including screen readers, and a published feedback route if in scope, are still required before public launch.
- AI-use transparency is mapped in draft in terms section 12 (AI assists scanning and drafting, humans verify before delivery, no certification claimed) and the lawful-outreach rule is in section 14. Complete the per-use AI mapping and per-market outreach assessment with counsel before the 30 to 50 pitches; get written client permission and redact before replacing any illustrative sample with a real one.

This list is a risk summary from the review, not legal advice. Local counsel must confirm operator duties, contributor status, and AI/accessibility applicability on the real operating model.

## Next official steps (memo, days 3 to 7)

1. The team votes ONE idea. The official site then narrows to that single service instead of four.
2. Replace one sample with one real deliverable: a real audit of a public app, or a real 5-country GEO snapshot (memo day 3 to 4 plan).
3. Outreach to 30 to 50 targeted founders or brands with the free 10-minute check or the free snapshot attached.
4. If nobody pays after 50 targeted pitches, pivot to the runner-up idea instead of building more platform.

Optional follow-up: the impeccable skill reported NO_PRODUCT_MD for this folder (no product context file yet). Running `impeccable init` later would let future design passes use a shared context file. Not required for this demo.
