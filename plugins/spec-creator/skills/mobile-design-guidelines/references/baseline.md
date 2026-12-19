# Mobile design baseline

This is the generic rule set the mobile-design-guidelines skill tailors to a project. It
covers web pages and web apps that people use on phones and tablets and is not tied to
any product. It is a starting point, not a canonical page: follow
[tailoring.md](tailoring.md) to keep, adapt, or omit each rule, and never paste it into
`.specs/` verbatim. Where a project's design guidelines already settle a topic, those
guidelines govern and the mobile page adds only mobile detail.

## Why mobile comes first

More than 60% of web traffic now comes from mobile devices, so most visitors see the small-screen version first, and many see nothing else. Search engines rank sites mainly on their mobile version. A broken or slow mobile page costs both visitors and search visibility.

Screen size is only part of the difference. Mobile users are often on the move, multitasking, on a weak connection or in bright light. They skim rather than read, often hold the phone in one hand, and give a page a few seconds before leaving. Confusing layouts, tiny buttons and slow loads drive them away. Design for that context, not just for a smaller rectangle.

## Principles

1. **Mobile first.** Decide how the most important content and actions work on the smallest screen first. Then expand the layout for larger screens, adding room for supporting detail and visuals. Never shrink a finished desktop design or add mobile as an afterthought.
2. **Same core, adapted form.** Mobile offers the same core content and actions as desktop, rearranged to feel natural on a small screen.
3. **Touch, not cursor.** People tap, swipe, scroll and pinch. Every interactive element must be comfortable to use with a finger, and nothing may depend on hover.
4. **Fewer steps.** Each tap moves the user toward their goal. Flows work one-handed and with divided attention.
5. **Familiar over novel.** Standard patterns, icons and labels let users act without guessing. Good mobile navigation feels almost invisible.
6. **Speed is part of the design.** Every image, animation and script has a cost, and that cost is highest on mobile.
7. **Accessible from the start.** Accessibility built in early helps everyone, supports search visibility and avoids costly retrofits.

## Layout

**Responsive by default.** Use one flexible layout, at one URL, that adapts to any screen width. There is no single "best" mobile size: design fluidly from the smallest phone upward and check the widths in between. Use an adaptive design, with separate layouts for particular device classes, only when devices genuinely need different experiences. One example is a search-first catalogue on phones and a full collection on laptops. Accept the extra maintenance that brings. Do not build a separate mobile site on its own subdomain.

**Breakpoints.** Use the Tailwind CSS default breakpoints. They are minimum widths, so styles with no breakpoint apply to every width, phones included, and each breakpoint adds to them as the screen grows:

| Breakpoint | Minimum width   | Typical devices                          |
| ---------- | --------------- | ---------------------------------------- |
| (none)     | 0               | Phones in portrait (design from 360 px)  |
| `sm`       | 640 px (40rem)  | Large phones in landscape, small tablets |
| `md`       | 768 px (48rem)  | Tablets in portrait                      |
| `lg`       | 1024 px (64rem) | Tablets in landscape, small laptops      |
| `xl`       | 1280 px (80rem) | Laptops and desktops                     |
| `2xl`      | 1536 px (96rem) | Large desktops                           |

Write the base layout for a 360 px screen first, then add changes at larger breakpoints. The base layout must still work down to 320 px: zoomed desktop browsers and the narrowest phones reach that width, and WCAG 2.2 Reflow (1.4.10, Level AA) is tested there. Do not invent extra breakpoints for particular devices. If content breaks between two breakpoints, fix the content's flexibility rather than adding a breakpoint.

**Single column, stacked in priority order.**

- Put content in one vertical column. Elements that sit side by side on desktop, such as a headline, image and call to action, stack vertically so users can scroll and tap without zooming or panning sideways.
- Stack in priority order: essential information and the main action come first. Check that each sequence of sections and each user journey still reads logically once stacked.
- Collapse dense or secondary content, such as specification sheets, FAQs and long details, into accordions or other expandable sections instead of deleting it.
- The page itself never scrolls sideways. Wide data with two dimensions, such as a comparison table, may scroll horizontally inside its own container.
- Full-bleed images are fine if they scale without cropping important detail.

**Whitespace and hierarchy.**

- Leave generous space around text and between elements. Space makes content easier to read, prevents mis-taps and makes buttons and key sections stand out.
- Use visual hierarchy to make text-heavy pages manageable: clear headings, short scannable paragraphs and alternating section backgrounds to separate long runs of content.
- Test the hierarchy early. Users should find what they need without endless scrolling or guessing where to tap.
- Mobile pages run longer than desktop ones. On long pages, offer a back-to-top control.
- A section that looks fine on desktop can feel long and overwhelming once stacked. Shorten it, split it or collapse part of it.

## Content

- Write concise, scannable copy. Lead with the key information. Keep paragraphs short.
- Keep every essential element on mobile: calls to action, key links, contact details, important media and page metadata. To save space, stack or collapse sections. Remove only optional content that does not change the page's message or value.
- Keep one visual language across all screen sizes: the same fonts, colours, imagery and tone.
- Make the information mobile users often come for easy to find, such as contact details, opening hours, location and services.
- Illustrations and decorative images can break up text, but they must not push essential content down or slow the page.

## Typography and readability

- Use clean, simple, web-optimised typefaces. Simple sans-serifs such as Inter, Roboto or Montserrat read well on small screens. Keep the number of families small. Every family used must be legible and consistent with the site's style.
- Body text is at least 16 px (1rem). Smaller text is hard to read on a phone, and form fields below 16 px make some mobile browsers zoom in when tapped. Leave generous spacing between lines and blocks.
- Keep lines of body text to about 45–75 characters. Set a maximum width on text blocks so lines do not run across a wide tablet or desktop screen.
- Text must scale: users can zoom and enlarge text without breaking the layout. Never disable zoom.
- Use strong colour contrast so text stays readable outdoors, in glare and in varied lighting. The minimum ratios are under Accessibility.
- Set critical details, such as phone numbers, addresses and hours, in the most readable style on the page. Users cannot act on what they cannot read.

## Navigation

- Keep the menu short and focused on the most important pages, with short, predictable labels.
- The main menu may collapse behind a familiar menu (hamburger) icon to save space. The page's key actions, such as Shop, Contact, Book or Get a quote, stay visible outside it.
- Keep key pages within two levels of navigation. Never bury them three or four levels deep.
- Avoid complex multi-level drop-down menus. An opened menu shows a simple list of large, tappable items.
- A compact sticky or fixed header keeps navigation within reach on long pages. Keep it slim so it does not crowd the content.
- Make search prominent in the header when it helps people explore faster. Large catalogues may lead with search on mobile.
- Link the logo to the home page. Users expect this, and it matters most when the menu is hidden.
- Use breadcrumbs in deep structures so users know where they are and can step back.
- Use familiar icons for standard actions.

## Calls to action

- Give each view one clear primary call to action with an explicit label, in a colour that stands out from the surrounding scheme.
- Put the main call to action near the top of the content so the next step is visible without scrolling or searching.
- If an action is needed throughout a long page, such as buy, preorder, contact or chat, anchor it in a persistent bar within thumb reach, usually at the bottom of the screen.
- Never remove a call to action to save space. Make sure buttons that look prominent in previews still stand out while the user scrolls.
- Make phone numbers tap-to-call.

## Touch interaction

- Tap targets are at least 44 × 44 CSS pixels. This applies to buttons, links, icons and form controls. Users must be able to tap them without zooming.
- Leave enough space between targets, especially in lists and forms, so users do not hit the wrong one.
- Put frequent and essential actions where a thumb reaches them in one-handed use, generally the lower half of the screen.
- Keep important controls away from the screen edges, where system swipe gestures interfere.
- Never rely on hover. Anything revealed on hover must also be reachable by tap.
- Give immediate tap feedback, such as a colour change or a subtle animation, so users know the action registered.
- Interactive elements respond instantly and as expected to taps and gestures.
- Images that act as buttons must look tappable and meet the target size.

## Forms

- Keep forms short: ask only for what the task needs, in as few steps as possible.
- Use large, clearly labelled fields with generous spacing between them.
- Test every form by tapping, scrolling and rotating the device.

## Interruptions and motion

- Avoid pop-ups and interstitials. They interrupt users, block content and slow pages. Use in-line messages or non-blocking banners instead.
- Limit animation. On mobile, replace parallax and heavy scroll effects with static images.
- Prevent layout shift. Content must not jump while the page loads or the user scrolls.

## Performance

- Aim to show useful content within one to three seconds on a mobile connection. The risk of a visitor leaving rises sharply beyond that.
- Compress images without visible quality loss, and size them for the space they fill. Prefer modern formats such as WebP or AVIF. Where those cannot be used, use JPEG for photos and PNG only for graphics that need transparency.
- Lazy-load images and video that start off-screen.
- Remove unnecessary JavaScript and CSS that delays rendering.
- Cache static assets and serve them from a content delivery network close to users.
- Load progressively so key content appears first on poor connections.
- Treat loading speed, responsiveness to input and visual stability as tracked metrics. Search engines use them in ranking, and users feel them directly.

## Accessibility

Target WCAG 2.2 Level AA.

- Contrast is at least 4.5:1 for normal text and 3:1 for large text (24 px, or about 18.7 px bold). Icons, control borders, focus indicators and other visual cues that users need to identify a control also need at least 3:1 against what is next to them.
- Do not rely on colour alone. Pair colour with icons, shapes or text.
- Give every meaningful image alt text.
- Label every control in a way screen readers can announce.
- Use scalable text, and keep the layout working when text is enlarged or zoomed.
- Support keyboard and voice navigation, because not everyone uses touch.
- Use large, well-spaced touch targets, as described under Touch interaction. The 44 × 44 CSS px rule is stronger than WCAG 2.2 Target Size (Minimum), which requires 24 × 24 CSS px at Level AA with exceptions such as spacing, and matches Target Size (Enhanced) at Level AAA; record it as project policy.

## Search visibility

- The mobile version is the one search engines index. It needs the same core text, images, links, media and metadata as desktop. Missing content hurts ranking.
- Serve one URL for every device, and let the layout adapt.
- Slow, unstable or hard-to-navigate mobile pages rank lower. The performance rules above are also search rules.

## Testing

**While designing.**

- Preview every page at every breakpoint. Check that text wraps cleanly with enough space around it, images scale without losing important detail, and sections stack in a logical order.
- Use browser device emulation and clickable prototypes at phone sizes for quick checks, including emulated touch.

**Before launch.**

- Test on real devices across several screen sizes, operating systems and browsers, not only your own phone. Emulators miss problems that real hands find.
- Walk through each key journey as a typical visitor would. Look for sections that feel too long, buttons that are easy to miss while scrolling, and anything that breaks when the device is rotated.
- Test on throttled or real slow mobile networks (4G, and also 3G).
- Check readability and interaction outdoors, in glare and in motion.
- Check that touch targets and gestures respond accurately and instantly.
- Measure load speed, input responsiveness and unexpected layout shifts.
- Watch real users on real devices. Note where they hesitate, zoom or scroll too much.

**After launch.** Track bounce rate, time on page and conversion drop-off by device, and act when mobile lags behind.

## Quick reference

| Topic             | Rule                                                                                      |
| ----------------- | ----------------------------------------------------------------------------------------- |
| Layout            | One responsive layout, one URL, single column, stacked in priority order                  |
| Breakpoints       | Tailwind defaults: base, `sm` 640, `md` 768, `lg` 1024, `xl` 1280, `2xl` 1536 px          |
| Body text         | At least 16 px; lines of about 45–75 characters                                           |
| Contrast          | WCAG 2.2 AA: 4.5:1 normal text, 3:1 large text and controls                               |
| Tap targets       | At least 44 × 44 CSS px, well spaced, usable without zoom                                 |
| Thumb reach       | Frequent actions in the lower half; nothing important at the screen edges                 |
| Navigation depth  | At most two levels to any key page                                                        |
| Primary action    | One per view, near the top of the content; persistent actions anchored within thumb reach |
| Load time         | Useful content within 1–3 s on a mobile connection                                        |
| Images            | Compressed, correctly sized, WebP/AVIF preferred, lazy-loaded below the fold              |
| Pop-ups           | Avoid; use in-line messages or banners                                                    |
| Content parity    | Same core content, links, media and metadata as desktop                                   |
| Test environments | Real devices, several OSes and browsers, slow networks, outdoor light                     |

## Baseline decisions and assumptions

**Decisions.** These settle points where the source guidance disagreed or pulled in different directions.

- _Responsive or adaptive._ Responsive design at one URL is the default. Adaptive layouts are an exception, used only when device classes need clearly different experiences and the maintenance cost is accepted.
- _Content parity or trimming._ Core content and actions stay identical across devices, for users and for search indexing. "Less text on mobile" means tighter copy and collapsed secondary sections, not missing essentials. Only optional content that does not change the page's message may be cut.
- _Hidden menu or visible actions._ The main navigation may sit behind a menu icon. The page's key actions never do.
- _Main action at the top or within thumb reach._ Both apply. The main call to action appears near the top of the content, so it is seen without scrolling. Actions needed throughout a long page sit in a persistent bar within thumb reach. The header stays at the top for familiar navigation.
- _Image formats._ Modern formats (WebP, AVIF) come first. JPEG for photos and PNG for transparency are the fallbacks.
- _Values the guidance left open._ Breakpoints follow the Tailwind CSS defaults. Body text is at least 16 px, and lines run about 45–75 characters. Accessibility targets WCAG 2.2 Level AA, unless the project's design guidelines adopt a different target.

**Assumptions.** The traffic share (over 60%) and the one-to-three-second abandonment threshold are widely cited industry figures, not measurements of any particular site. The 44 × 44 pixel target is treated as CSS pixels.
