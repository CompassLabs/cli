## compass credit bundle

Execute multiple credit actions

### Synopsis

Compose individual credit operations (supply, withdraw, borrow, repay, swap, transfer)
into a single atomic transaction.

The Credit Account must already be created via `/v2/credit/create_account`.

```
compass credit bundle [flags]
```

### Examples

```
  compass credit bundle --owner <value> --chain arbitrum --actions '[{"body":{"action_type":"V2_TRANSFER_FROM_EOA","token":"<value>","amount":"709.93","permit2_signature":"<value>","permit2_nonce":210517,"permit2_deadline":120606}}]'
```

### Options

```
  -a, --actions string    List of actions to bundle. Actions are executed in order. [required]
      --body string       Request body as JSON (alternative to individual flags). Can also be provided via stdin; @path reads a file, @- reads stdin to EOF. Use --schema to print the exact JSON Schema.
  -c, --chain string      Target blockchain network where the bundled actions will execute. (options: arbitrum, base, bsc, ethereum, hyperevm, monad, tempo) [required]
  -g, --gas-sponsorship   If true, returns EIP-712 typed data for gas-sponsored execution.
  -h, --help              help for bundle
      --owner string      The owner's wallet address that controls the Credit Account. [required]
      --schema            Print the exact JSON Schema of the request body and exit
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

* `compass credit bundle --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `compass credit bundle --schema` — the exact JSON Schema of the request body (all `$ref`s bundled)
* `compass credit bundle --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
