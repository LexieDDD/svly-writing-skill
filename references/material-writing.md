# Material-inspired UI writing guidance

Use this file as a secondary reference for general UX writing decisions when Solvely-specific rules do not already decide the outcome.

## Principles

- Be clear.
- Be concise.
- Be direct.
- Be helpful.
- Match the words to the interface behavior.

## Tone and grammar

- Prefer present tense.
- Prefer active voice.
- Use plain, everyday language.
- Avoid jargon, filler, and unnecessarily technical wording.
- Keep the user oriented around what they can do now.

## Buttons and CTAs

- Make actions specific.
- Prefer verbs that tell the user what will happen.
- Avoid vague labels like "OK", "Submit", or "Yes" when a more descriptive action fits.
- Keep button text short enough to scan instantly.

Examples:
- "Create Account"
- "Save Changes"
- "Try Again"
- "View Details"

## Headings

- Lead with the most important outcome or state.
- Keep headings short and easy to scan.
- Use supporting text only when it adds needed context.

## Labels

- Keep labels short, concrete, and easy to recognize.
- Use familiar words over internal terminology.
- Avoid turning labels into full instructions unless the UI element truly requires it.

Examples:
- "Email address"
- "Phone number"
- "Card number"

## Helper text

- Use helper text to prevent errors before they happen.
- Add constraints, examples, or format hints only when they help task completion.
- Do not repeat what the label already says.

Examples:
- "Use at least 8 characters"
- "Enter the code from your email"

## Error text

- Say what went wrong in plain language.
- Tell the user how to recover when recovery is possible.
- Keep blame out of the message.
- Keep the message near the relevant field or action.
- Avoid exposing raw system details unless the context is explicitly technical.

Examples:
- "Enter a valid email address"
- "Incorrect password. Try again"
- "Payment failed. Try again in a moment"

## Empty states

- State what is missing.
- Show the next useful action.
- Keep the tone encouraging, not chatty.

Examples:
- "No notes yet"
- "Create your first note"

## Toasts and snackbars

- Confirm the result briefly.
- Pair with a recovery action when one is useful, such as Undo.
- Avoid long explanations in transient messages.

Examples:
- "Saved"
- "Message sent"
- "Note deleted" + Undo

## Tooltips and inline guidance

- Explain the effect of the control or the consequence of the action.
- Keep the line short.
- Avoid repeating the visible label unless clarification is needed.

## Inclusivity and readability

- Choose language that is widely understandable.
- Avoid idioms, slang, or culturally narrow references in core product flows.
- Write strings that can survive localization and expansion.

## Consistency

- Use one term for one concept.
- Keep action names, plan names, and object names stable across surfaces.
- Align text with what the UI actually does. Do not promise future behavior in the label.

## Role in this combined skill

When this guidance differs from Solvely brand rules, Solvely wins. Use this file mainly to strengthen clarity, brevity, action-orientation, and usability.