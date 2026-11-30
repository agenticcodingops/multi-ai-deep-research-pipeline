# Setup from a clean machine

## Proven requirements

CI proves the Python test and validation commands on `ubuntu-latest` and `windows-latest`, with Python `3.12` and `3.13`. [The workflow defines that four-leg matrix](../../.github/workflows/ci.yml#L34-L44). CI installs the current, unpinned `@anthropic-ai/claude-code` package, then validates the plugin and marketplace manifests. [The plugin-validation job records those commands](../../.github/workflows/ci.yml#L110-L128).

The repository does not pin Git, npm, Claude Desktop, a browser, Firecrawl, or vendor-app versions. [The setup guide names the apps but gives no version numbers](../../SETUP.md#2-apps-to-install). **NOT VERIFIED:** install current releases from their official sources and check their own requirements. [The repository directs readers to each connector's own documentation for exact MCP commands](../../SETUP.md#5-install-mcp-connectors).

## Install and validate

1. Install Claude Code or Claude Desktop with Cowork. **NOT VERIFIED:** the repository does not contain an installer command or pinned version for either application. [The setup guide presents these as alternatives](../../SETUP.md#2-apps-to-install).
2. In a Claude Code or Cowork chat, run the repository's two plugin commands. [These are the documented install commands](../../README.md#install).

   ```text
   /plugin marketplace add https://github.com/agenticcodingops/multi-ai-deep-research-pipeline
   /plugin install multi-ai-research@agenticcodingops
   ```

3. Restart the application, open a fresh chat, and ask `What skills do you have available?`. [The setup guide says all three skills should appear](../../SETUP.md#3-install-the-plugin-the-skills).
4. Optional: clone a reading copy. [The plugin bundles the methodology, so a clone is not required to run it](../../SETUP.md#4-optional-clone-this-repo-for-reading-not-running).

   ```bash
   git clone https://github.com/agenticcodingops/multi-ai-deep-research-pipeline
   cd multi-ai-deep-research-pipeline
   ```

5. To reproduce CI locally, use Python `3.12` or `3.13` and run both stdlib `unittest` suites. [These are the workflow's test commands](../../.github/workflows/ci.yml#L52-L58).

   ```bash
   python -m unittest discover -s plugins/multi-ai-research/skills/research-orchestrator/scripts -v
   python -m unittest discover -s plugins/multi-ai-research/skills/research-kickoff-builder/scripts -v
   ```

6. With Claude Code installed through npm, run the same manifest checks as CI. [CI runs both validations](../../.github/workflows/ci.yml#L110-L128).

   ```bash
   npm install -g @anthropic-ai/claude-code
   claude plugin validate plugins/multi-ai-research
   claude plugin validate .
   ```

7. Create a research workspace and open Claude there. [The setup guide uses `~/research/` on macOS and Linux and `C:\research\` on Windows](../../SETUP.md#6-workspace-and-dossier-folders).

   ```bash
   mkdir -p ~/research
   cd ~/research
   ```

8. Do not pre-create the dossier directory; the orchestrator asks for its location and records it in `research-config.md`. [This first-run behavior is documented](../../SETUP.md#6-workspace-and-dossier-folders).
9. **NOT VERIFIED:** obtain at least three usable research lanes and configure Firecrawl if wanted, because accounts, subscriptions, credentials, and live service access are outside this repository's CI. [The setup guide states the three-lane minimum and lists Firecrawl as high priority](../../SETUP.md#1-accounts--subscriptions), [then describes Firecrawl's role](../../SETUP.md#5-install-mcp-connectors).
10. Start the ten-minute test by saying `Run the research-orchestrator skill. New research project. Topic: <your question>.` [The setup guide records this exact first-run form](../../SETUP.md#8-your-first-dossier-the-10-minute-test-run).
