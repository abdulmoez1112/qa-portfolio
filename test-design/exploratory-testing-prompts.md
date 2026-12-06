# Exploratory testing: ideas to keep a session moving

Reference notes with prompts to use during an exploratory session. This is a
reference document, not a record of a test run.

## Set up the session first

- Pick one charter: "Explore checkout with unusual inputs to find validation gaps."
- Time-box it, 45 to 90 minutes.
- Write notes as you go: what you tried, what you saw, what you wondered.

## Prompts when you run out of ideas

- **Order**: do the steps out of order. Go back, skip a step, repeat a step.
- **Interrupt**: press Back, reload, close the tab, lose the network mid-action.
- **Boundaries**: zero, one, max, max plus one, negative, empty, very long.
- **Data**: unicode, emoji, quotes, leading and trailing spaces, pasted text.
- **Roles**: try the same flow as a different user type.
- **State**: what if the cart is empty, already full, or the item just went out of stock?
- **Repeat**: do the same action twice quickly. Double-click Submit.
- **Compare**: does the list page agree with the detail page and the cart?
- **Time**: wait past a timeout, cross midnight, change the time zone.

## Noticing problems

- Anything that surprises you is worth a note, even if you cannot say why.
- Watch for mismatches between screens, not only error messages.
- A message that is technically right but unhelpful is a usability finding.

## Ending a session

- Summarize: what was covered, what was not, what you found.
- Separate confirmed defects from questions for the product owner.
- List follow-up charters while the ideas are fresh.
- Keep the notes. They show what has been looked at and what has not.
