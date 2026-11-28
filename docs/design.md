# Design

How the pages look, and why. Decided 2026-11-28 (`decisions.md`): each of the owner's products gets its own look, following Impeccable's playbooks (github.com/pbakaus/impeccable, Apache-2.0, commit `2fc5e14`) by hand. Everything is in one stylesheet, `src/help_assistant/web/static/style.css`, tokens first.

## The idea

Customers of a money-services company ask questions; staff answer the ones handed to a person. The pages are working tools (Impeccable's "Operate" mode), so the look lends only four things: a typeface, a palette, a density and one signature move. Navigation, forms and buttons stay the ordinary ones.

The world is the **passbook and the service counter**: entries stamped with a reference, and a numbered ticket when you are sent to a person. It shows up in exactly two places (below); nowhere else is dressed as a passbook.

## Type

- **Lexend** (variable, weights 100–900), made for reading ease; one family for everything. Self-hosted from `@fontsource-variable/lexend` 5.3.0: the latin and latin-ext files (latin-ext carries the peso sign) in `static/fonts/`, with its SIL Open Font Licence (`OFL.txt`). No font is loaded from another site; the page's Content Security Policy allows only its own files.
- A fixed scale at a 1.2 ratio: 0.833, 1, 1.2, 1.44 and 1.728 rem. Headings are weight 600; labels 500; body 400 at 1.55 line height; help page text at most 65 characters wide.
- Lexend has no tabular figures, so `tabular-nums` changes nothing; counts are right-aligned instead so their digits line up by place.

## Colour

OKLCH tokens in `:root`, each with a dark-theme value (the theme follows the device's setting).

| Role | Light | Used for |
| --- | --- | --- |
| Shell | indigo `oklch(0.32 0.11 280)` | the header |
| Ground | white | the page |
| Primary | indigo `oklch(0.42 0.15 280)` | buttons, links, focus |
| Person | pale indigo | a person's words: an agent's bubble, the ticket |
| Citron | `oklch(0.90 0.14 110)` | highlights: the customer's own bubbles, reference chips, the ticket stub, the cited passage, text selection, the current page |
| Red | `oklch(0.52 0.19 25)` | money warnings and errors, nothing else |

Every text pair is at least 4.5:1 in both themes (body ink 16:1, secondary text 6:1); control borders are at least 3:1.

## Density and shape

- The customer's pages are a narrow column (42rem) with room between messages; the staff pages are wide (68rem) and denser: the agents' list puts each chat's details beside its transcript, one conversation puts the reply form beside the transcript.
- Corners: controls 8px, chips 6px, cards 12px, chat bubbles 16px with the speaker's corner cut to 4px.
- Icons are Lucide (ISC), drawn inline from `templates/icons.html`.
- Motion is for state only, 150–250 ms, and is switched off for anyone who asks for reduced motion.

## The signature move

1. **Reference chips.** Each source under an answer is a numbered citron chip ("1 Fees for sending money: Fees for sending to a wallet") that opens the help page at the exact passage, which is marked there in citron.
2. **The hand-off ticket.** When a chat is handed to a person, its status reads beside a citron ticket stub carrying the chat's short number, the same number the agents' list shows, so a customer and an agent can name the same chat.

## Not used

No eyebrow labels over headings, gradient text, glass, side stripes on boxes, hard offset shadows, emoji as icons or monospace for show (Impeccable's craft floor).
