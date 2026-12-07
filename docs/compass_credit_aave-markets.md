## compass credit aave-markets

List Aave markets

### Synopsis

List Aave lending markets with supply and borrow rates, plus e-mode categories.

Returns rates organized by token symbol, with chain-specific data for each token. Each token includes rates for all chains where it's available, plus information about which chain offers the highest supply APY.

Also returns each chain's e-mode categories: sets of tokens that can be borrowed against each other at a higher LTV. On some chains a token has no borrowing power on its own and counts as collateral only inside a category. Collateral-only tokens are listed here even though they pay no lending interest.

APY values are returned in percentage format (e.g., 4.5 means 4.5%).

To borrow from an Aave market, use the [borrow endpoint](https://docs.compasslabs.ai/v2/api-reference/credit/borrow-against-collateral) (`protocol` defaults to `AAVE`). To open a leveraged position inside a category, pass its id as `emode_category` to the [loop endpoint](https://docs.compasslabs.ai/v2/api-reference/credit/open-a-leveraged-loop).

```
compass credit aave-markets [flags]
```

### Examples

```
  compass credit aave-markets
```

### Options

```
  -c, --chain string          Optional chain filter. If not provided, returns rates for all chains. (options: base, ethereum, arbitrum, hyperevm, tempo, bsc, robinhood, monad, ethereum_sepolia)
      --days supply_apy_avg   Window in days used to compute supply_apy_avg / `borrow_apy_avg`. Mirrors the `days` parameter of the v1 `/v1/aave/avg_rate` endpoint.
  -h, --help                  help for aave-markets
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

* [compass credit](compass_credit.md)	 - Operations for credit

### Machine interface

* `compass credit aave-markets --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `compass credit aave-markets --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
