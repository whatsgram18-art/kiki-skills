# Browser Permission Triage

## Stop after the first unexpected denial

- Treat one denial that contradicts what the user just approved in chat as a state problem to diagnose, not as a reason to retry the same action.

- Do not ask the user to approve the same prompt again until you know whether a prompt actually reached them.

- Separate three different gates in your report to the user. Chat consent, the approval prompt in the interface, and a stored session permission can each block the action on their own.

## Check the stored state before any retry

- Look for a stored allow or deny decision for the blocked action, including when it was set and when it expires, before you propose another attempt.

- Check whether the denial happened before any prompt appeared. An instant rejection with no visible prompt points to a stored decision rather than a fresh refusal.

- Verify which account and which browser session the attempt ran in, since a permission or sign-in held by one account or session does not carry to another.

- Retry once only after something material changed, such as the stored decision expiring, the user revoking it, or the correct account being signed in.

## Offer a path that does not need the blocked gate

- Give the user the real options in one message. Revoke the stored decision, wait for it to expire, do the step manually, or continue with the parts of the task that do not need the blocked action.

- Keep working on every part of the task that the denial does not block, and name exactly which checks remain unverified because of it.

- Schedule or note a single follow-up for when a stored denial expires instead of polling or retrying in the meantime.

- Report the outcome plainly. Say which gate blocked the action, what state you found, and what would have to change for the action to succeed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to supply the source file or paste the content themselves when an upload or clipboard path is blocked, since a file handoff avoids the gate entirely.

- Verify everything that can be checked without the blocked input, and label the result as partial until the blocked check can run.
