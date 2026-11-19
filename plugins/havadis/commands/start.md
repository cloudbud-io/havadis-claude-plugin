---
description: "Start with Havadis: see your brands and credits, and example requests to try"
argument-hint: "[what you want to do first]"
---

Help the user take their first steps with Havadis. Everything in this
command is free; nothing here spends credits.

1. Call `list_brands` and `get_credit_balance`. If the Havadis tools are not
   available, say that Havadis is not connected yet, point to
   https://gethavadis.co/developers/claude for setup, and stop.
2. When there is exactly one brand, call `get_brand` to see whether its
   analysis has finished (`knowledgeStatus` is `completed`).
3. Tell the user in two or three short lines which brands this connection
   reaches and their credit balance (or that their plan is unlimited).
4. When there is no brand, or the only brand has not been analysed, offer
   to set one up with the set-up-brand skill: Havadis needs the brand's
   website before it writes anything, and the first analysis is free.
5. Otherwise show example requests, written in the user's language, using
   the brand's real name and a topic that fits its industry:
   - Write: "Write a blog post for {brand} about {topic}."
   - Social: "Write a LinkedIn post and an X thread on the same topic."
   - Edit: "Make the introduction shorter and end with a call to action."
   - Ideas: "What should {brand} write about next? Start with our Google
     Search data."
   - Schedule: "Schedule the LinkedIn post for Thursday at 09:00." (needs a
     website, WordPress, IdeaSoft, LinkedIn or Threads account connected in
     Havadis)
   - Report: "How is {brand} doing on Google, and do AI assistants mention
     it?"
   Say that writing and topic discovery spend credits, and that Claude
   shows the cost and asks before each of those calls.
6. List the shortcuts: `/havadis:write`, `/havadis:topics`,
   `/havadis:schedule`, `/havadis:report` and `/havadis:brand`.

If the user wrote something after the command, use it to pick the example
or workflow to start with: $ARGUMENTS
