# sundai-hack-154

Project for the Sundai "AI, Security & Privacy" hack (Hack 154).

## Working with Murmur agents

This repo is set up so each teammate can spawn [Murmur](https://docs.murmur.dev/) agents that open pull requests here.

1. Accept the invite to this GitHub organization.
2. Connect your coding agent to Murmur (no CLI needed):

   ```
   claude mcp add -s user --transport http murmur https://api.murmur.dev/mcp
   claude mcp login murmur
   ```

   In the browser: sign in with GitHub, choose this organization, select Allow access.
3. Spawn agents into the team workspace `sundai-hack-154` (set in `.murmur/murmur.yaml`).

The Murmur CLI has no native Windows build. On Windows use the remote MCP server above, or install the CLI inside WSL.

## Conventions

- One branch and one pull request per agent task.
- Agents never push to `main`; a human merges.
