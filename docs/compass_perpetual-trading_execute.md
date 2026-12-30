## compass perpetual-trading execute

Execute signed action

### Synopsis

Submit a signed Hyperliquid action for execution.

Accepts the signature from any prepare endpoint (market_order, limit_order,
cancel_order, position_tpsl, modify_order, withdraw, approve_builder_fee,
approve_agent, ...) and POSTs it to the Hyperliquid exchange API.

Trading actions (orders, cancels, amends, take-profit and stop-loss,
leverage) may be signed by the owner or by an agent wallet the owner
approved with /approve_agent. Everything else must be signed by the owner.

An action Hyperliquid refuses is answered with HTTP 400. For orders and
cancels the response says how much was accepted: `outcome` is `ok` or
`partial`, `order_statuses` has one entry per order, and `tpsl_attached`
says whether the take-profit and stop-loss sent with an order are in place.

When Hyperliquid gives no clear answer the response is a 502, and the action
may or may not have gone through. Sending the same signed action again is
safe, because each nonce is accepted once. A 400 with "duplicate nonce" then
means that the first one arrived, not that it was accepted, so check the open
orders and positions before you treat it as done. Signing a new action before
that is not safe: a withdrawal could be paid out twice.

The caller must have already hit a prepare endpoint, so no compass_account
registration is performed here.

```
compass perpetual-trading execute [flags]
```

### Examples

```
  compass perpetual-trading execute --action '{"key":"<value>","key1":"<value>"}' --nonce 449590 --signature <value>
```

### Options

```
  -a, --action string          Raw Hyperliquid action from the prepare step [required]
      --body string            Request body as JSON (alternative to individual flags). Can also be provided via stdin; @path reads a file, @- reads stdin to EOF. Use --schema to print the exact JSON Schema.
  -h, --help                   help for execute
  -n, --nonce int              Nonce from the prepare step [required]
      --schema                 Print the exact JSON Schema of the request body and exit
  -s, --signature string       User's EIP-712 signature (hex, 65 bytes) [required]
  -v, --vault-address string   Optional vault address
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

* `compass perpetual-trading execute --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `compass perpetual-trading execute --schema` — the exact JSON Schema of the request body (all `$ref`s bundled)
* `compass perpetual-trading execute --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
