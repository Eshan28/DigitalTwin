# Security Policy

## Reporting a vulnerability

Please do not open a public issue for security problems. Report them privately through GitHub's
"Report a vulnerability" button under the repository's **Security** tab, or contact the owner directly.

## Handling secrets and personal data

- Pushover keys belong in `.env`, which is git-ignored. Only `.env.example` (placeholders) is committed.
- The LinkedIn PDF and any `twin/extra_about_me.txt` contain personal data and are git-ignored by default.
- Phone numbers and email addresses are removed from the text before it reaches the language model.
  This redaction is pattern-based, so check the output of Step 13 in the notebook after changing any source file.
- Never set `share=True` or bind the Gradio server to `0.0.0.0` without adding authentication.
  Anyone with the URL could otherwise use your local model and trigger your notifications.
- If a key is ever committed by accident, revoke it in Pushover first and then remove it from history.
