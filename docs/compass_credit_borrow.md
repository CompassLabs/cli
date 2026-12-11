## compass credit borrow

Borrow against collateral

### Synopsis

Borrow an asset from Aave, Morpho or Euler using a Credit Account.

Bundles an optional swap, collateral supply, and borrow into a single atomic transaction.

- If `token_in` equals `collateral_token`, the tokens are supplied directly as collateral.
- If `token_in` differs from `collateral_token`, a market swap is performed first.

The Credit Account must already be created via `/v2/credit/create_account` and funded with `token_in`.

```
compass credit borrow [flags]
```

### Examples

```
  compass credit borrow --owner 0xfeEb60eBf707DAA8248277058eb8D28EaeCF5425 --chain base --borrow-token WETH --borrow-amount 0.01
```

### Options

```
  -a, --amount-in string            Amount of token_in to use (in token units, not wei). Omit together with token_in and collateral_token for borrow-only mode.
      --body string                 Request body as JSON (alternative to individual flags). Can also be provided via stdin; @path reads a file, @- reads stdin to EOF. Use --schema to print the exact JSON Schema.
      --borrow-amount string        Amount to borrow (in token units, not wei). [required]
      --borrow-token string         Asset to borrow. [required]
      --borrow-vault string         Euler only: the EVK vault to borrow from. Required when protocol=EULER.
      --chain string                Blockchain network. (options: arbitrum, base, bsc, ethereum, hyperevm, monad, tempo) [required]
      --collateral-token string     Token to supply as collateral. Omit together with token_in and amount_in for borrow-only mode.
      --collateral-vault string     Euler only: the EVK collateral vault to supply into. Required when protocol=EULER and supplying collateral.
  -f, --fee string                  Optional fee configuration. If provided, a fee will be deducted from the borrowed amount and sent to the specified recipient address.
  -g, --gas-sponsorship             If true, returns EIP-712 signature data instead of an unsigned transaction.
  -h, --help                        help for borrow
  -i, --interest-rate-mode string   On AAVE there are 2 different interest modes.
                                    
                                    A stable (but typically higher rate), or a variable rate. (options: stable, variable)
  -m, --market-id string            Morpho only: the bytes32 market id (from /v2/credit/morpho_markets). Required when protocol=MORPHO.
      --owner string                The address that owns the Credit Account. [required]
      --permit2-deadline string     The deadline timestamp used in the Permit2 signature (from the signed typed data).
      --permit2-nonce string        The nonce used in the Permit2 signature (from the signed typed data).
      --permit2-signature string    The EOA owner's signature of the Permit2 PermitTransferFrom typed data. When provided, the borrow bundle will first pull token_in from the owner's EOA into the Credit Account via Permit2. Obtain by calling /v2/credit/transfer and signing the returned EIP-712 data.
      --protocol                    Which lending protocol a credit action targets.
                                    
                                    AAVE`` is the default so existing callers (which never send a ``protocol``
                                    field) keep hitting the unchanged Aave code path; markets are named by token
                                    symbol. ``MORPHO`` identifies Morpho Blue lending markets by their bytes32
                                    ``market_id``. ``EULER`` identifies Euler V2 markets by their EVK
                                    ``collateral_vault`` + ``borrow_vault`` addresses and supports isolated
                                    per-sub-account positions (``sub_account_id``).
                                    
                                    Deployment is per chain, so a valid protocol can still 422 on a given chain:
                                    AAVE on Ethereum, Base, Arbitrum, BSC, HyperEVM (where it is Hyperlend, the
                                    chain's Aave V3 deployment) and Monad; MORPHO on Ethereum, Base, Arbitrum,
                                    HyperEVM (where it is Felix) and Monad; EULER on Ethereum, Base, Arbitrum and
                                    BSC.
                                    
                                    All three support ``/v2/credit/loop``, ``/v2/credit/unloop``,
                                    ``/v2/credit/looped_positions`` and ``/v2/credit/rebalance``. (options: AAVE, EULER, MORPHO)
      --schema                      Print the exact JSON Schema of the request body and exit
      --slippage string             Maximum slippage tolerance as a percentage (e.g., 0.5 = 0.5%). Only used when a swap is needed.
      --sub-account-id int          Euler only: EVC sub-account (0–255) to isolate this position. Each sub-account is an independent Euler position with its own collateral, borrow controller, and health, letting one Credit Account hold multiple isolated Euler positions. Defaults to 0. Ignored for Aave/Morpho.
  -t, --token-in string             Token currently held in the Credit Account to use as input. If the same as collateral_token, no swap is performed. Omit together with amount_in and collateral_token to borrow against existing collateral.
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

* `compass credit borrow --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `compass credit borrow --schema` — the exact JSON Schema of the request body (all `$ref`s bundled)
* `compass credit borrow --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
