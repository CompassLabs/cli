## compass perpetual-trading open-orders

List open orders

### Synopsis

List a user's open orders: resting limit orders and every take-profit
and stop-loss, with its trigger price.

Each order carries its `order_id` and, when it has one, its `cloid`. Use
either to cancel it (/cancel_order) or, for a take-profit or stop-loss, to
move its trigger (/modify_order). The `order_id` changes when an order is
amended; the `cloid` does not.

A take-profit or stop-loss attached to a limit order that has not filled
yet is listed with `parent_order_id`. A leg set on a position without a
size has `is_position_tpsl` true and no `size`: it closes the whole
position. A leg with a size is listed with that size.

```
compass perpetual-trading open-orders [flags]
```

### Examples

```
  compass perpetual-trading open-orders --owner 0x06A9aF046187895AcFc7258450B15397CAc67400
```

### Options

```
  -a, --asset string   Filter to a specific asset ticker (e.g. AAPL)
  -h, --help           help for open-orders
      --owner string   User's EOA address (looks up their perpetual trading product account) [required]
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

* `compass perpetual-trading open-orders --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `compass perpetual-trading open-orders --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
