# Havadis plugins for Claude

The official Claude plugin marketplace for [Havadis](https://gethavadis.co),
the AI search visibility platform that measures where a brand appears on
Google and in AI answers and writes the content that closes the gaps. It
holds one plugin,
[`havadis`](plugins/havadis), which connects Claude to your Havadis
workspace and adds skills for writing content, finding topics, scheduling
posts and reading search and AI visibility reports.

Claude does not write the posts: it passes your request to Havadis, and
another AI model writes the answer. Havadis, a product of cloudbud
(https://cloudbud.co), runs that model on its own service: a Google Gemini
model by default, or a model from OpenAI, Anthropic, xAI, Mistral or another
provider that you pick on a paid plan. See
[Who writes the content](plugins/havadis/README.md#who-writes-the-content).

## Install

**Claude (claude.ai, Desktop, mobile):** find Havadis in the connector
directory, or add a custom connector (Plugins > Add > Add custom connector)
with the address
`https://api.gethavadis.co/api/mcp` and sign in with your Havadis account.

**Claude Code:**

```
/plugin install havadis --marketplace cloudbud-io/havadis-claude-plugin
```

On Claude Code older than 2.1.275, add the marketplace first:

```
/plugin marketplace add cloudbud-io/havadis-claude-plugin
/plugin install havadis@havadis
```

## Get started

Type `/havadis:start` to see your brands, credits and example requests for
your own brand. More examples are in the
[plugin README](plugins/havadis/README.md#example-prompts).

## Troubleshooting

The full guide, in English and Turkish, is at
https://gethavadis.co/developers/claude.


- **Sign-in loops or fails:** sign in to https://gethavadis.co in the same
  browser first, then connect again.
- **"analysis_required":** the brand's website has not been analysed yet.
  Ask Claude to set up the brand; the first analysis is free.
- **"daily_spend_cap_exceeded":** the connection reached its daily credit
  limit; it resets at 00:00 UTC.
- **"plan_required":** the account has no active plan. Start the trial or
  choose a plan in the Havadis dashboard; existing content can still be read.
- **A tool is missing after an update:** disconnect and connect again so
  the new permissions are granted.

## Contributing

Pull requests that improve the skills are welcome. Run
`claude plugin validate plugins/havadis` before opening one.

## License

MIT. See [LICENSE](LICENSE).
