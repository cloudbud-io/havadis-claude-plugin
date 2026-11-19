# Havadis for Claude

Havadis writes blog posts and social content in your brand's own voice. It
learns the brand from its website first: what it sells, who it sells to,
how it speaks and which claims it must not make. This plugin connects Claude
to your Havadis workspace and teaches it the workflows.

## What you can ask

- "Write a blog post for my brand about choosing a winter moisturizer."
- "What should we write about next? Use our Search Console data."
- "Schedule the LinkedIn version for Thursday 09:00 Istanbul time."
- "How is our content doing on Google, and do AI assistants mention us?"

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
