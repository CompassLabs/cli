## compass perpetual-trading market-order

Place market order

### Synopsis

Prepare a market order on a perpetual trading market.

Returns EIP-712 typed data for the user to sign. After signing, submit
the signature via the /execute endpoint. Executes as an IOC order at the
current mark price with slippage protection.

Pass `take_profit` and/or `stop_loss` to protect the position with the same
signature. Each is a reduce-only order that fires at its `trigger_price`
and closes this order's size, or the `size` given on it. Sent together the
two are a pair and must close the same amount; to close different amounts
send one here and the other with /position_tpsl. The response then
carries `tpsl`, the client order ids
to amend (/modify_order) or cancel (/cancel_order) them by. After /execute,
check `tpsl_attached`: if the order filled only in part, its take-profit
and stop-loss are dropped and must be set with /position_tpsl.

```
compass perpetual-trading market-order [flags]
```

### Examples

```
  compass perpetual-trading market-order --owner 0x06A9aF046187895AcFc7258450B15397CAc67400 --asset AAPL --side buy --size 10.0
```

### Options

```
  -a, --asset string             Asset ticker symbol (e.g. AAPL, GOLD, EUR) [required]
      --body string              Request body as JSON (alternative to individual flags). Can also be provided via stdin; @path reads a file, @- reads stdin to EOF. Use --schema to print the exact JSON Schema.
  -b, --builder string           Optional builder fee. When provided, the order action carries the builder address and fee — the end-user must have already approved this builder via /approve_builder_fee up to at least this rate. Omit (or pass null) to place the order with no builder fee.
  -h, --help                     help for market-order
      --owner string             Owner of the perpetual trading product account [required]
  -r, --reduce-only              If true, order can only reduce an existing position
      --schema                   Print the exact JSON Schema of the request body and exit
      --side string              Order side: 'buy' or 'sell' [required]
      --size string              Number of contracts (human-readable) [required]
      --slippage-percent float   Max slippage percentage for price protection
      --stop-loss string         Optional stop-loss attached to this order, signed with it. It closes the order's size when the mark price reaches the trigger. Not allowed with reduce_only.
  -t, --take-profit string       Optional take-profit attached to this order, signed with it. It closes the order's size when the mark price reaches the trigger. Not allowed with reduce_only.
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

* `compass perpetual-trading market-order --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `compass perpetual-trading market-order --schema` — the exact JSON Schema of the request body (all `$ref`s bundled)
* `compass perpetual-trading market-order --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
