## compass perpetual-trading deposit-sponsor-prepare

Build the Bridge2 deposit tx from a signed permit

### Synopsis

Build the Arbitrum tx that completes a USDC deposit to HL.

Takes the EIP-2612 permit signature returned by /deposit and returns
a fully-encoded `Bridge2.batchedDepositWithPermit` call. The integrator's
sponsor wallet (`sender`) broadcasts the returned tx — Compass does not
broadcast and does not hold gas keys.

The bridge skips a deposit it cannot collect, and the transaction still
succeeds. So a permit that has expired or is about to, was already used or
was not signed by the owner is refused here with a 400, and so is a deposit
of more USDC than the owner holds.

```
compass perpetual-trading deposit-sponsor-prepare [flags]
```

### Examples

```
  compass perpetual-trading deposit-sponsor-prepare --owner 0x06A9aF046187895AcFc7258450B15397CAc67400 --amount-raw 100000000 --deadline 1747097383 --signature 0x0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000 --sender 0x4A83b4413CF41C3244027e1590E35a0F48403F0c
```

### Options

```
  -a, --amount-raw int     USDC amount in raw 6-decimal units, as returned by /deposit. At least 5000000 (5 USDC). [required]
      --body string        Request body as JSON (alternative to individual flags). Can also be provided via stdin; @path reads a file, @- reads stdin to EOF. Use --schema to print the exact JSON Schema.
      --deadline int       Permit deadline (unix seconds), as returned in the permit.message from /deposit. [required]
  -h, --help               help for deposit-sponsor-prepare
      --owner string       The user's EOA address on Arbitrum (the permit signer). [required]
      --schema             Print the exact JSON Schema of the request body and exit
      --sender from        Sponsor wallet address that will broadcast the returned tx (used for from and nonce). [required]
      --signature string   The user's EIP-2612 permit signature (65-byte hex, 0x-prefixed or raw). [required]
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

* `compass perpetual-trading deposit-sponsor-prepare --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `compass perpetual-trading deposit-sponsor-prepare --schema` — the exact JSON Schema of the request body (all `$ref`s bundled)
* `compass perpetual-trading deposit-sponsor-prepare --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
