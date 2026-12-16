# Meridian Estates: a cinematic listings site that stays fast, accessible and honest

A luxury real estate site that feels editorial and cinematic without giving up performance, accessibility or honesty about what is real.

## Role & tools
**Role:** Design and front-end development, solo, at Xstudio.
**Timeline:** About two weeks, from the first baseline commit on 14 October 2026 to the shortlist, sorting and sharing update on 26 October 2026.
**Live site:** [real-estate-lac-eight.vercel.app](https://real-estate-lac-eight.vercel.app/)
**Stack:** Plain HTML, CSS and JavaScript, with no framework, build step or backend. Node's built-in test runner covers the logic. Photos come from Unsplash and film from Mixkit.

## The problem
Luxury property sites tend to fail in one of two ways. Some are static grids of photos. Others are heavy video pages that stutter on phones, autoplay without consent and hide the facts a buyer needs. I wanted to see whether a site could feel like a film and still respect the people using it, including people on small screens, on data-saver connections, with motion sensitivity or using only a keyboard. [Add: any research or competitor review behind this framing]

## Process
Each decision below started from a constraint.

- **Phones get a still, not the video.** The hero film plays only on large screens. At 720px and below, or when the browser reports data-saver, visitors get a photo and the video is never downloaded. The reason: cinematic should not cost a mobile user their data plan.
- **Every clip is trimmed and given a poster frame.** The six clips run 12 seconds or less and total about 11 MB. Stills mean nothing renders as a black box before playback.
- **Motion is always optional.** Every autoplaying element (hero, slideshow, scroll film) has a pause button. With *reduce motion* on, nothing autoplays and the scroll animations are skipped.
- **Honesty over polish.** The brand is fictional, and the site says so. The viewing form sends real requests, with a spam honeypot and a clear error message if sending fails. The mortgage calculator carries a "not a loan offer" disclaimer. Film captions name the listing they show, so footage is never passed off as another home.
- **Sold homes are hidden by default.** A tick-box brings them back, so stale inventory doesn't clutter search results.
- **A review pass before the second release.** A dedicated code-review commit covered four areas. For honesty, the footer discloses the data is illustrative, and the page carries a data disclaimer and media credits. For compliance, the calculator carries a "not a loan offer" disclaimer and the footer has an Equal Housing Opportunity statement. For accessibility, hero, slideshow and film got pause controls (WCAG 2.2.2), and cards use a real button instead of `role="button"` wrapped around the save button. For performance, photos got 800px variants and the rAF loop stops when the section is off screen.

## Visual design
- **A dark, quiet ground.** Near-black ink (`#0f0f0e`) with warm cream text (`#f4efe6`), so photography and film are the brightest things on the page.
- **One accent.** Gold (`#c3a46b`, lighter `#dcc293` for emphasis) is used sparingly for prices, italics and highlights, so it reads as a signal rather than decoration.
- **Editorial type pairing.** Cormorant Garamond for headlines and prices, set tight with italic gold emphasis, over Inter at a light weight for body copy. The serif gives the gallery feel, and the sans keeps listing facts legible.
- **Layout.** Full-bleed film and photography with generous space, so each listing is presented alone rather than packed into a marketplace grid.

[Add: any sketches, wireframes or early directions that changed]

## The solution
- **Hero:** a looping coastal film on desktop. [Image: hero on desktop vs. phone]
- **Listings:** eight sample residences, filterable by type, location, budget and bedrooms. Cards can be marked "Under offer" or "Sold", and hovering a card with film plays a preview. Each opens a detail view with a viewing request form. [Image: filtered grid and listing detail]
- **Gallery:** a slideshow with wipe transitions, plus a photo and film grid that opens a fullscreen viewer. [Image: slideshow]
- **Scroll film:** a framed video that opens to full bleed as you scroll, followed by three captions. [Image: scroll film in two states]
- **Mortgage calculator:** a principal-and-interest estimate that updates live.

## Front-end details
- **Testable logic.** Price formatting, listing filters and the payment formula live in `js/lib.js` as pure functions. They are shared by the page and by `node:test` tests, so there are no dependencies to install. The formula handles edge cases such as a 0% rate and a loan of zero.
- **Focus management.** The listing view and fullscreen viewer trap keyboard focus while open and return it to the opener on close. Every control has a visible focus style.
- **Considerate autoplay.** The slideshow's clock runs only while the stage is on screen. It pauses on mouse hover, while keyboard focus is inside the gallery, and while any overlay is open. Hover-pause is limited to mouse pointers, because touch never fires a matching leave event.
- **Screen-reader care.** Slides are labelled "3 of 6: title". Captions announce politely only after a user-triggered change, not on autoplay. The calculator sliders expose readable `aria-valuetext`.
- **Resilience.** Photos ship in two sizes with `srcset` and load lazily. Any image that fails is swapped for a neutral placeholder.
- **Scroll film.** Scroll updates are batched with `requestAnimationFrame`, and the video plays only while its section is visible.

## Outcome & reflection
It works as a proof that a visually ambitious site can be lean: no dependencies, about 11 MB of film in total, and a documented accessibility baseline. The commit history shows a review pass that tightened honesty, compliance, accessibility and performance, and I'd keep that review habit on future projects.

What I'd do next: add real data and a backend to the form, test with assistive technology and real users, and measure performance rather than assert it. [Add: assistive-tech and usability test results]

## Measured results
Lighthouse 13.8.0, run against the live site in headless Chrome in December 2026. These are lab scores from a single run on one machine, not field data from real visitors.

| | Mobile | Desktop |
|---|---|---|
| Performance | 96 | 97 |
| Accessibility | 100 | 100 |
| Best Practices | 100 | 100 |
| SEO | 100 | 100 |
| Largest contentful paint | 2.1 s | 0.8 s |
| Total blocking time | 10 ms | 0 ms |
| Cumulative layout shift | 0 | 0.018 |
| Page weight | 1.0 MB | 3.5 MB |

Phones transfer about a third of the desktop weight because they get a still photo instead of the hero film. The first run scored Accessibility 95 on both: a footer heading skipped a level, and the credit link was set apart from its text only by color. I fixed both and re-ran to get the numbers above.

---

## Gaps to fill
Filled from the repo and live site: timeline, live link, visual-design story, the scope of the compliance review, and Lighthouse results.

Still needs you (these are facts only you or a test run can supply):
- `[Add: any research or competitor review behind this framing]`
- `[Add: any sketches, wireframes or early directions that changed]`
- `[Add: assistive-tech and usability test results]`: only add this if the testing was done.
- Screenshots: hero desktop vs. phone, filtered grid and detail, slideshow, scroll film in two states.

## Done: case study draft, 4 gaps to fill
