## compass credit loop

Open a leveraged loop

### Synopsis

Open a leveraged position in ONE atomic transaction.

Supply collateral, borrow against it, swap the borrowed token back to
collateral, repeat — until total collateral reaches multiplier x
initial_collateral_amount. If any step fails the whole transaction reverts,
so a position is never left half-built.

See the [Leveraged Looping guide](https://docs.compasslabs.ai/v2/Products/Looping)
for chain coverage, market discovery, vault-share collateral, HyperEVM
specifics and the full error list.

```
compass credit loop [flags]
```

### Examples

```
  compass credit loop --owner 0x5e5b00ed886A6879C2B934612D2312975427fcAf --chain ethereum --collateral-token WETH --borrow-token USDC --initial-collateral-amount 1
```

### Options

```
      --body string                        Request body as JSON (alternative to individual flags). Can also be provided via stdin; @path reads a file, @- reads stdin to EOF. Use --schema to print the exact JSON Schema.
      --borrow-token string                Token borrowed each iteration and swapped back to the collateral token. For MORPHO it must be the market's loan token. [required]
      --borrow-vault string                Euler only: the EVK vault address borrowed from (the sub-account's controller). Required when protocol=EULER.
      --chain string                       Blockchain network. Not every protocol is deployed on every chain — see the protocol field — and a chain with no credit venue at all returns a 422 naming the chains that do. (options: arbitrum, base, bsc, ethereum, hyperevm, monad, tempo) [required]
      --collateral-token string            Token supplied as collateral each iteration. Must already be in the Credit Account for the initial amount. For MORPHO it must be the market's collateral token. [required]
      --collateral-vault string            Euler only: the EVK vault address collateral is supplied to (from /v2/credit/euler_markets). Required when protocol=EULER.
  -e, --emode-category string              Aave only: e-mode category to enable before looping (higher LTV for correlated pairs, e.g. ETH-correlated). Both tokens must belong to the category or the build returns a 422. On Hyperlend (chain=hyperevm) category 1 is the HYPE-correlated set covering wstHYPE and WHYPE.
  -g, --gas-sponsorship                    If true, returns EIP-712 typed data for gas-sponsored execution instead of an unsigned transaction.
  -h, --help                               help for loop
  -i, --initial-collateral-amount string   Collateral (in token units) that the Credit Account must ALREADY hold when this is called — the loop never pulls from the owner's wallet mid-transaction. Fund the account first via /v2/credit/transfer (action=DEPOSIT). [required]
  -l, --loan-to-value string               Per-iteration borrow LTV in percent. Must not exceed the protocol's maximum for the market (Aave reserve/e-mode LTV; Morpho LLTV with a safety margin; Euler's borrow LTV for the collateral vault); borrows are sized slightly inside the requested value so no leg sits on the protocol's revert boundary. [required]
      --market-id string                   Morpho only: the bytes32 market id (from /v2/credit/morpho_markets). Required when protocol=MORPHO.
      --max-slippage-percent string        Per-swap slippage tolerance in percent. Loop dust is bounded by this per iteration, so tighter slippage means less dust.
      --multiplier string                  Target leverage: total collateral exposure = multiplier × initial_collateral_amount. Must be achievable at the requested loan_to_value (max ≈ 0.9 / (1 − LTV)). [required]
      --owner string                       The address that owns the Credit Account. [required]
      --preview pricing                    If true, build a display ESTIMATE: no firm RFQ quote is ever requested (quote_expires_at stays null). A preview is hypothetical: the owner needs no Credit Account and the account need not hold the collateral, and in either case the response carries the estimate with no transaction. NOTE that this guarantees only that no firm quote was spent — it does not guarantee an absent transaction: on a pair no firm provider covers, and under pricing=market, the call still falls through to the aggregator and, for a funded Credit Account, returns a signable transaction. How the estimate is priced follows pricing: on a firm-covered pair under 'auto' or 'firm' it is computed from the firm provider's live price levels (indicative); otherwise swap legs are priced by the default aggregator. Set it on every call made while a user is exploring parameters, and leave it false only for the build they actually intend to sign — firm quotes are single-use maker commitments, and requesting them for displays that are never executed degrades the pricing this API is offered.
      --pricing string                     Swap-leg routing policy. 'auto': firm quotes where a firm venue covers the pair, transparent fallback to the market aggregator otherwise. 'firm': never price on the market route — previews whose target the firm venue cannot serve return the coverage advisory alone (preview=null, zero aggregator calls), and executions fail with a typed error instead of silently substituting market pricing. 'market': never route through the firm venue; every leg is priced by the aggregator and bounded by max_slippage_percent (which firm legs ignore). 'firm' is incompatible with gas_sponsorship (sponsored loops force market routing). (options: auto, firm, market)
      --protocol                           Which lending protocol a credit action targets.
                                           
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
      --schema                             Print the exact JSON Schema of the request body and exit
  -s, --sub-account-id int                 Euler only: the EVC sub-account (0-255) holding this isolated looped position. 0 is the Credit Account itself.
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

* `compass credit loop --usage` — this command's flags, defaults and env vars as machine-readable KDL
* `compass credit loop --schema` — the exact JSON Schema of the request body (all `$ref`s bundled)
* `compass credit loop --dry-run` — preview the request without OS-keychain access or a network call (human preview on stderr)
* `--dry-run --output-format json` (or a caller-explicit `--jq`) writes one preview object per request as NDJSON on stdout; jq is not applied to previews
* `--output-format json` or `--jq <expr>` for machine-readable live output; in agent mode errors are a JSON envelope on stderr

Exit codes: 0 ok · 1 runtime · 2 usage · 3 authentication/authorization
