## compass perpetual-trading approve-agent

Approve an agent wallet

### Synopsis

Prepare the approval of an agent wallet: a key that can sign trading
actions for the owner so the owner's wallet is not asked for each one.

You generate the agent key and keep it; this API never sees it. Once
approved it can sign what the order, cancel, amend, take-profit, stop-loss
and leverage endpoints return. It cannot withdraw, move funds, approve a
builder fee or approve another agent: those stay with the owner.

Returns EIP-712 typed data that the owner (not the agent) signs. After
signing, submit the signature via the /execute endpoint. In every later
request `owner` is still the owner's address.

Use a fresh key for every approval and never one that was an agent before.
For some seconds after a /revoke_agent, Hyperliquid refuses another approval
or revoke for the same owner ("User has pending agent removal"); try again.

```
compass perpetual-trading approve-agent [flags]
```

### Examples

```
  compass perpetual-trading approve-agent --owner 0x06A9aF046187895AcFc7258450B15397CAc67400 --agent-address 0x8cA98d50e01807FCa17AcF82e288e3e614A3AC57 --agent-name trading
```

### Options

```
      --agent-address string   Address of the agent wallet. Use a freshly generated key, and never one that was an agent before [required]
      --agent-name string      Name of the agent, 1 to 16 letters, digits, '-' or '_'. An account holds up to three named agents; approving a name again replaces the agent that had it [required]
      --body string            Request body as JSON (alternative to individual flags). Can also be provided via stdin; @path reads a file, @- reads stdin to EOF. Use --schema to print the exact JSON Schema.
  -h, --help                   help for approve-agent
      --owner string           Owner of the perpetual trading product account [required]
      --schema                 Print the exact JSON Schema of the request body and exit
  -v, --valid-until string     When the approval ends, as unix milliseconds, at most 180 days from now. Omit for Hyperliquid's default of 90 days
```

### Options inherited from parent commands

```
      --agent-mode             Enable structured errors and default TOON output for AI coding agents. Automatically enabled when a known agent environment is detected (CLAUDECODE, CURSOR_AGENT, etc.). Use --agent-mode=false to disable.
      --api-key-auth string    Your Compass API Key. Get your key [here](https://www.compasslabs.ai/dashboard).
      --color string           Control colored output: auto (color when output is a TTY), always, or never. Respects NO_COLOR and FORCE_COLOR env vars. (default "auto")
  -d, --debug                  Log request and response diagnostics to stderr
      --dry-run                Preview API requests without sending them (no network, no OS keychain). Human preview on stderr; with -o json or --jq, one JSON object per request on stdout. Local mutation commands (auth login, auth logout and configure) make no request: they skip prompts and writes and report a no-op (stderr, or one JSON object on stdout in the machine form)
  -H, --header stringArray     Set a custom HTTP request header (format: "Key: Value"). Can be specified multiple times.
      --include-headers        Include HTTP response headers in the output
      --interactive            Prompt for missing inputs and open guided configure/auth forms (forms fall back to line prompts on stdin off-TTY) (default true)
  -q, --jq string              Filter and transform output using a jq expression (e.g., '.name', '.items[] | .id')
      --no-interactive         Disable all interactive features (auto-prompting, explorer auto-launch, TUI forms)
  -o, --output-format string   Specify the output format. Options: pretty, json, yaml, table, toon. (default "pretty")
      --raw-output             Write --jq string results as raw text instead of JSON strings (like jq -r); non-string results stay JSON
      --server string          Select a server by index (for indexed servers) or name (for named servers)
      --server-url string      Override the default server URL
      --timeout string         HTTP request timeout (e.g., 30s, 5m, 100ms)
      --usage                  Print the CLI Usage schema in KDL format
```

### SEE ALSO

* [compass perpetual-trading](compass_perpetual-trading.md)	 - Operations for perpetual-trading

### Machine interface

* `compass perpetual-trading approve-agent --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `compass perpetual-trading approve-agent --schema` — the exact JSON Schema of the request body (all `$ref`s bundled)
* `compass perpetual-trading approve-agent --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
