# Havadis for Claude

Havadis measures where your brand appears on Google and in AI answers, then
writes the blog posts and social content that close the gaps in your brand's
own voice. It learns the brand from its website first: what it sells, who it sells to,
how it speaks and which claims it must not make. This plugin connects Claude
to your Havadis workspace and teaches it the workflows.

## Who writes the content

Claude does not write the posts. When you ask for a blog post, a social
post, a brand analysis or topic suggestions, Claude passes your request to
Havadis, and another AI model writes the answer. Havadis, a product of
cloudbud (https://cloudbud.co), runs that model on its own service. By
default it is a Google Gemini model. On paid plans you can pick a model from
OpenAI, Anthropic, xAI, Mistral or another provider instead; ask Claude
"Which AI models can I use in Havadis?" to see the list for your plan.

Claude writes only the edits you ask for in the conversation, such as "make
the introduction shorter", and saves them to Havadis.

## Example prompts

Type `/havadis:start` to see your brands and credits, with examples written
for your own brand. Or try one of these, in any language.

**Set up a brand**

- "Add my brand to Havadis. Our website is https://example.com."

**Write**

- "Write a blog post for my brand about choosing a winter moisturizer."
- "Write a LinkedIn post and an X thread about our new spring collection."
- "Make the introduction of that post shorter and end it with a call to
  action."

**Find topics**

- "What should we write about next? Use our Search Console data."
- "Suggest blog topics for the product page https://example.com/product."

**Publish**

- "Schedule the LinkedIn version for Thursday 09:00 Istanbul time."
- "Publish the latest blog post to our website tomorrow at 10:00."

**Reports**

- "How is our content doing on Google, and do AI assistants mention us?"
- "Which of our posts are losing clicks on Google?"

## Install

- **Claude (claude.ai, Desktop, mobile):** find Havadis in the connector
  directory, or add a custom connector (Plugins > Add > Add custom connector)
  with the address `https://api.gethavadis.co/api/mcp`.
- **Claude Code:**

  ```
  /plugin install havadis --marketplace cloudbud-io/havadis-claude-plugin
  ```

## What is included

- The Havadis connector (`https://api.gethavadis.co/api/mcp`). Claude signs
  in with your Havadis account; no API key is needed.
- Skills: create-content, find-topics, set-up-brand, publish-content,
  review-performance.
- Commands: `/havadis:start`, `/havadis:write`, `/havadis:topics`,
  `/havadis:schedule`, `/havadis:report`, `/havadis:brand`.

## Good to know

- Generating content and topic discovery spend Havadis credits. Claude tells
  you the cost and asks before every paid call. Each connection can spend at
  most 350 credits a day.
- Covers and other visuals are made in the Havadis dashboard, not through
  Claude. Instagram, Pinterest and TikTok posts are published from there too.
- You can disconnect Claude from Settings > Developer > Connected apps in
  Havadis, or from Claude's connector settings.

Documentation: https://gethavadis.co/developers/claude
Support: hello@cloudbud.co
Privacy: https://gethavadis.co/privacy
