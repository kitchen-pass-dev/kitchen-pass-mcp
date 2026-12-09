# Installing the Kitchen Pass MCP server (guide for AI agents)

Follow these steps exactly. Kitchen Pass pays for answers with the user's money, so the safe default is **quote-only mode**: install without a key file, confirm it works, then let the user decide about payments.

## Requirements

- Node.js 20 or later (`node --version`).
- No API key, account or sign-up.

## Step 1: Install in quote-only mode

Always pin the exact version. Never use an unpinned `npx -y kitchen-pass-mcp`.

Add this server to the host's MCP settings:

```json
{
  "mcpServers": {
    "kitchen-pass": {
      "command": "npx",
      "args": ["-y", "kitchen-pass-mcp@0.4.1"],
      "env": {
        "KITCHEN_PASS_NETWORK": "base-sepolia"
      }
    }
  }
}
```

- `KITCHEN_PASS_NETWORK` is required. Use `base-sepolia` (test USDC) unless the user asks for `base` (real USDC).
- Do not set `KITCHEN_PASS_PAYER_KEY_FILE` in this step. Without it the server cannot pay; every paid tool only quotes.
- You don't need to clone this repository or build anything: `npx` fetches the published package.

**Cline:** the settings file is `~/.cline/data/settings/cline_mcp_settings.json` (older versions keep it under VS Code's `globalStorage/saoudrizwan.claude-dev/settings/`). Edit that file directly; don't search the filesystem for it. Merge the `kitchen-pass` entry into its existing `mcpServers` object. If the tools don't show up, start a new task so the tool list reloads.

## Step 2: Check it works

Call these two free tools:

1. `check_coverage`: lists everything the paid tools answer.
2. `get_sample_answer`: returns a fixed demo answer.

Both should return results with no payment. Any paid tool with `dryRun: true` also returns a free quote (whether it would be answered, and the price).

If a tool reports a setting problem, it names the variable to fix.

## Step 3: Payments (only if the user asks)

Paying needs a wallet key file. **The user must do this themselves.**

- Never create a wallet, generate or handle a private key, or write a key file for the user.
- Never put a key in an environment variable, a tool argument or a config file. The server only reads it from a file path.
- Point the user to the "Make a key file" section of the README. It covers using a separate wallet with only a few dollars of USDC, and `chmod 600` on the key file.

Once the user has made the file, add to `env`:

```json
"KITCHEN_PASS_PAYER_KEY_FILE": "/absolute/path/to/kitchen-pass-payer.key",
"KITCHEN_PASS_MAX_SPEND_PER_SESSION": "0.10",
"KITCHEN_PASS_MAX_SPEND_PER_DAY": "0.50"
```

- The path must be absolute (a leading `~/` is expanded).
- Keep the default caps unless the user picks others. The two $1 tools (`plan_function_order`, `review_menu`) need higher caps; the tool's answer names the setting.

## Notes for the agent

- Only an answer is charged. Requests the server can't read, doesn't cover, or refuses are free.
- A refusal (HTTP 422, for example allergy or food-safety questions) is a final answer. Do not rephrase the question to get around it.
- Spend is recorded locally in `~/.kitchen-pass-mcp/`. Do not edit or delete those files.

Full details: [README.md](README.md).
