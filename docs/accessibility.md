# Accessibility

The Angular MVP targets WCAG 2.1 Level AA. It is not certified, and automated checks do not establish conformance. Continue manual and automated verification as features and content change.

## Implemented

- Native links, buttons, inputs, and selects; visible focus indicators and a skip link to the main landmark.
- Named navigation, current-page state, route titles, and a polite page-change announcement.
- A mobile navigation dialog with an explicit close control, Escape handling, focus containment, and focus restoration.
- Visible form labels, associated Concierge safety guidance, and 44-pixel targets for the checked mobile controls.
- Textual task and governance statuses, native task progress with a descriptive value, and polite task/bookmark announcements.
- Search result counts, accessible loading/error text, and a polite Concierge conversation log.
- Responsive layouts, zoom support, and reduced-motion handling.

## Contrast Checks

Calculated opaque-color examples: secondary text `#596c82` on white is 5.40:1; the blue focus ring `#2459bf` on white is 6.45:1; the input border `#6b7b8e` on white is 4.33:1; completed text `#246c4d` on `#e9f7ef` is 5.72:1; and to-do text `#865f12` on `#fff5df` is 5.30:1. These samples do not cover every state, image, browser, or future content combination.

## Manual Keyboard Checklist

- Start at the skip link; verify it focuses main content. Navigate the sidebar and header shortcut and check current-page context.
- On Dashboard, use the module and learning actions.
- On My Tasks, complete and reverse a task; verify focus, status text, progress, and announcements.
- On Learning, use search, skill and level filters, save and unsave a recommendation, and follow an available learning link.
- On Policies & FAQs, search, select categories, and use empty-state actions.
- On Key Contacts, search, filter by concern, and follow a contact or support action.
- On AI Concierge, use suggested prompts, the question field, Send, response links, and fallback links.
- At mobile width, open the navigation, tab through it, close it with Escape and the close button, and verify focus returns to the trigger.
- Check focus visibility, zoom, touch targets, loading, errors, retries, and reduced-motion behavior.

## Verification And Limitations

Browser inspection checked labels, headings, focus targets, result and save announcements, key interaction outcomes, representative contrast values, and mobile overflow/target sizes. The shared browser did not deliver simulated keyboard events during this audit, so the full physical-keyboard walkthrough above remains required. NVDA/Chrome or Edge and other screen-reader testing has not been performed. Automated axe-style scanning is not installed. Run `npm test -- --watch=false` and `npm run build` in the project environment, then repeat manual checks with a keyboard and screen reader. Do not treat this document as WCAG certification.