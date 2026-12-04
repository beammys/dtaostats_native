# dtaostats native

dtaostats.io's per-subnet numbers, computed by **subtensor's own runtime code** (Rust, linked as a
library at the live release's tag) running natively on your node's state. One `dtaostats.json`
and one `dtaostats.csv` per finalized block, in the live site's format, plus next-block flows
and 1/7/28-day forecasts that come from executing the chain's block hooks, not from a
re-implementation of its economics.

```
docker compose up -d        # builds against subtensor v498 and follows ws://host.docker.internal:9944
```

- **Exact.** `verify` re-executes real blocks natively from their parent state (hooks, every
  transaction, `on_idle`/`on_finalize`) and compares *every storage key written, every event and the
  resulting state root* with the chain. Result on main-network blocks: identical state roots
  (see [Verification](#verification)).
- **Fast.** Native code, state read on demand and cached; the next block's keys are fetched in a
  few batched calls. See [Speed and resources](#speed-and-resources).
- **Compatible.** The 15 JSON keys and 29 CSV columns of dtaostats.io first, same order, same
  number formatting (Python `repr`); everything new comes after them.

## How it works

```
 opentensor/subtensor @ v498 ──(cargo workspace member, its own Cargo.lock/patches)──┐
                                                                                      │
 your node ◄── JSON-RPC (ws/http) ── RemoteBackend: sp_state_machine::Backend         │
                                      reads on demand, key ranges cached,             │
                                      next block prefetched in batches                │
                                              │                                       ▼
                                   sp_state_machine::Ext + OverlayedChanges ── node_subtensor_runtime
                                   (the node's own overlay, transactions,         Executive, pallets,
                                    storage appends)                               storage types
                                              │
            ┌─────────────────────────────────┼──────────────────────────────┐
     state of block N                  block N+1's hooks              empty blocks N+1..N+201600
     (getters: pools, stakes, ...)     (coinbase, epochs, ...)        (forecast threads)
            └──────────────► dtaostats.json / .csv / blocks/dtaostats-N.json ◄┘
```

- `src/backend.rs` — an `sp_state_machine::Backend` whose storage is the node's state at one
  block hash. Values are fetched on first use and cached; the first miss in a storage map lists
  the map (`state_getKeysPaged`), so iteration and absent keys are answered locally; every key
  and key range the runtime used is recorded and fetched again for the next block in a few
  batched calls (`state_queryStorageAt`). When asked for a storage root it computes the real
  trie root from read proofs (used by `verify`).
- `src/sim.rs` — runs runtime code inside `sp_state_machine::Ext` (exactly how a node executes a
  native runtime). Nothing of subtensor is re-implemented: we call `Executive::initialize_block`,
  `apply_extrinsic`, `finalize_block`, pallet getters and storage types.
- `src/forecast.rs` — next-block flows (block N+1's `on_initialize` on N's state) and forecasts
  (empty blocks stepped through `Executive`, with a selling scenario applied through the
  runtime's own `swap_alpha_for_tao`).
- `src/stats.rs` — dtaostats.io's presentation formulas (low price, locked τ, liquidation price,
  ...) and the JSON/CSV writers with Python-identical number formatting (`src/pyfmt.rs`).
- `src/verify.rs` — block re-execution and comparison.

The subtensor source is fetched at build time (`scripts/fetch-subtensor.sh`, tag and commit
pinned in `SUBTENSOR_TAG`) and this crate is added as a member of its Cargo workspace, so the
build uses subtensor's own dependency graph, `[patch]` table and polkadot-sdk revision; our
`Cargo.lock` is subtensor's plus our few extra crates. The wasm runtime is not built
(`SKIP_WASM_BUILD=1`); the runtime is compiled natively into our binary. `scripts/build.sh` builds
twice so that the runtime's RFC-78 metadata hash is compiled in, as in subtensor's release build
(signed transactions commit to it; `verify` needs it to accept them).

## Run

### Docker (what the owners asked for)

```
mkdir -p data                 # output folder, owned by you (the container runs as your uid)
docker compose up -d          # first build: about 5-10 minutes on 16 cores
docker compose logs -f
```

Files appear in `./data`: `dtaostats.json`, `dtaostats.csv` (latest block) and
`blocks/dtaostats-<block>.json` (one per finalized block, newest `KEEP_BLOCKS` kept).

The container reaches the node on the Docker host as `host.docker.internal:9944`; the node must
listen on an address the container can reach (`--rpc-external`, firewalled), or uncomment
`network_mode: host` in `docker-compose.yml` and set `NODE_URL=ws://127.0.0.1:9944`. A node on
another machine: `NODE_URL=ws://10.0.0.5:9944 docker compose up -d`. At runtime nothing but the
node is contacted.

### Without Docker

```
sudo apt install clang libclang-dev protobuf-compiler cmake pkg-config libssl-dev git
curl https://sh.rustup.rs -sSf | sh            # Rust 1.89 (rust-toolchain.toml)
./scripts/build.sh                              # fetches subtensor v498, builds
.subtensor/target/release/dtaostats-native      # follow ws://127.0.0.1:9944, write ./data
```

### Commands

```
dtaostats-native                      follow finalized blocks (default)
dtaostats-native once [BLOCK]         one block's files (forecasts included unless FORECAST=off)
dtaostats-native verify BLOCK|A..B|head   re-execute real blocks and compare with the chain
dtaostats-native forecast [BLOCKS]    time a forecast from the head
dtaostats-native dump [BLOCK]         raw per-subnet chain values (JSON)
dtaostats-native health [SECONDS]     exit 0 if dtaostats.json is fresh (Docker healthcheck)
dtaostats-native version              runtime spec, subtensor tag, metadata hash
```

In Docker: `docker compose run --rm dtaostats-native verify head`.

### Settings (environment variables)

| Variable | Default | Meaning |
|---|---|---|
| `NODE_URL` | `ws://127.0.0.1:9944` (`ws://host.docker.internal:9944` in Docker) | node RPC; `ws://`, `wss://`, `http://`, `https://` |
| `OUT_DIR` | `./data` (`/data` in Docker) | output folder |
| `HORIZON_DAYS` | `1,7,28` | forecast horizons in days (any list, 1..365) |
| `FORECAST` | `on` | `off`: no forecasts (price-drop columns empty) |
| `ALPHA_OUT` | `site` | `site`: SubnetAlphaOut + dtaostats.io's fixed patch (see below); `chain`: as stored |
| `KEEP_BLOCKS` | `7200` | per-block JSON files kept (0 = all) |
| `CATCHUP_MAX` | `50` | blocks processed one by one after a pause; further behind jumps to the head |
| `POLL_MS` | `1000` | finalized-head poll interval |
| `RPC_MAX_BATCH` | `32` | requests per JSON-RPC batch (lower for public endpoints) |
| `VERIFY_ROOT` | `on` | `verify` also computes the post-state root |
| `LOG_LEVEL` | `info` | `error`, `warn`, `info`, `debug` |
| `SUBTENSOR_TAG` | from `SUBTENSOR_TAG` file | build argument: another release (see Upgrading) |

A bad value stops the program with a message naming the variable.

## Output

### dtaostats.json

`{"time": …, "block": …, "sn<netuid>": {…}, …}` with subnets in ascending price, like the live
file. Per subnet, first the 15 original keys in the original order:

| Key | Definition (rao converted to τ/α) |
|---|---|
| `price` | `tao_in / alpha_in` |
| `trading_price` | the swap pallet's spot price (`current_price`, balancer weights) |
| `low_price` | `tao_in·alpha_in / (alpha_in + alpha_held − alpha_protocol)²` |
| `tao_in`, `alpha_in` | `SubnetTAO`, `SubnetAlphaIn` |
| `alpha_out` | `SubnetAlphaOut` (+ site patch, `ALPHA_OUT`) |
| `alpha_held` | `TotalAlphaStaked + SubnetProtocolAlpha` |
| `alpha_burned` | `alpha_out − alpha_held` |
| `alpha_ratio` | `alpha_in / alpha_held` |
| `tao_locked` | `tao_in·alpha_in / (alpha_in + alpha_held − alpha_protocol)` |
| `tao_dereg_excess` | `tao_in·(alpha_in − alpha_held)² / (alpha_in + alpha_held)²` if `alpha_in > alpha_held`, else 0 |
| `liq_price` | `tao_in / alpha_held` if registered at or before `TaoInRefundDeploymentBlock`, else `tao_in / (alpha_in + alpha_held)` |
| `root_prop` | `R·w / (R·w + alpha_in + alpha_out)`, R = root `SubnetTAO`, w = `TaoWeight`/2⁶⁴ |
| `yield_4wpct` | 4-week yield net of the forecast price drop with root **and miners** selling (= CSV `est_yield_per_4week%`); `null` until the 28-day forecast has run |
| `burnpct` | `0.41 × MinerBurned` |

Then the keys the Part 1 frontend reads: `moving_price` (`SubnetMovingPrice`), `dereg` (`"now"` for
the subnet `get_network_to_prune` names; for immune subnets priced below it, hours until their
immunity ends, e.g. `"16H"`; else `""`), `registered_at` (as the site prints it: never before the
dTAO launch block 4,920,350). Then ours:

- `eq_price`, `alpha_protocol`, `yield_per_day` (site formula, %), `miner_burned`, `net_yield_4wpct`;
- `price_drop`: `{"1d": {"root": %, "root_miners": %}, "7d": …, "28d": …}` from the forecasts;
- `next`: what block N+1's hooks do to the subnet, from running them: `tao_in_emission`,
  `alpha_in_emission`, `alpha_out_emission`, `excess_tao` (chain buy), `to_validators`,
  `to_miners`, `to_root`, `to_owner` (pending-bucket accruals), `epoch` (the subnet's epoch pays out
  in N+1), `price`, `root_prop`, `moving_price` after the block, `native_yield_per_day` (validator
  alpha actually accrued × 7200 / staked alpha, %).

Top level after the subnets: `emission` (τ/block, `calculate_block_emission`), `locked_increase`
(change of Σ`tao_locked` over block N+1's hooks, τ), `root_selling` (Σ 0.41·root_prop·α
emission·price, τ/block), `burned` (Σ burnpct·α emission·price, τ/block), `tao_in_total`,
`tao_locked_total`, `spec_version`, `block_hash`, `forecast_block` (the block the shown forecast
started from), `horizon_days`, `meta`.

### dtaostats.csv

The site's 29 columns in its order (`sn, registered_at, price, low_price, low_price/price%,
eq_price, … , net_yield_per_4week%, miner_burn, est_yield_per_4week%`), Python formatting
(`repr` floats, `%.4f` percentages), then `trading_price, moving_price, dereg`, a
`price_drop_<d>d%` / `price_drop_<d>d_miners_sell%` pair per horizon, and the `next_*` flows.
The legacy `price_drop_one_day%` / `one_week%` / `four_weeks%` columns are filled when 1, 7 and 28
are among `HORIZON_DAYS`.

### Forecasts

From block N, empty blocks are made up (Aura slot + 1, timestamp inherent) and run through
`Executive` with every hook — coinbase, epochs with the stored weights, moving prices, root
proportion, `on_idle` work — so emission shares, injections, chain buys, the root-sell switch and
the price EMA evolve as the chain's code makes them evolve. Scenarios (selling through the
runtime's own pool swap, with its fee, in the block the alpha accrues):

- `root`: root stakers sell the alpha dividends root accrues (`PendingRootAlphaDivs`) — the site's
  "price drop due to root selling";
- `root_miners`: and miners sell their incentive (`PendingServerEmission`) except the part the
  chain withholds (`MinerBurned`) — the site's "including miner sell pressure".

Both run in parallel threads, each on its own node connection. While the first runs are in
progress, each horizon is published as soon as it is reached; afterwards the last complete run
is shown and a new one starts from the newest block.

## Verification

`verify` executes block N natively on the state of N−1 exactly as an importing node does
(`initialize_block` with N's digest → every extrinsic of N → `finalize_block`) and compares:

1. every storage key the run wrote, byte for byte, with the chain's value at N;
2. `System::Events` at N: every record of every phase (hooks, each extrinsic, finalization);
   the hook-phase records separately (`hook_records_equal`);
3. the state root: the backend computes the trie root of N−1's state plus our changes from
   read proofs, the runtime puts it in the header (and Frontier's Ethereum block) as on the node;
   it must equal N's header `state_root`. Equal roots mean the whole post-state is the chain's
   — no write was missed or added.

RESULTS_PLACEHOLDER

## Comparison with dtaostats.io

`tests/fixtures/dtaostats-9651270.{json,csv}` are the live site's files of 2026-12-04, block
9,651,270. `cargo test` recomputes that block offline (recorded node answers) and checks:

COMPARE_PLACEHOLDER

## Speed and resources

SPEED_PLACEHOLDER

## Tests

```
./scripts/build.sh && SKIP_WASM_BUILD=1 cargo test --release -p dtaostats-native
```

All tests run offline: the node's answers for the fixture blocks are recorded in
`tests/fixtures/*.json.gz` (`RPC_RECORD=file dtaostats-native …` records, `RPC_REPLAY=file`
replays). They cover the Python number formatting, the site comparison above and a full native
re-execution of a main-network block with state-root equality.

## Upgrading to a new runtime

1. Put the new tag and commit in `SUBTENSOR_TAG` (or `SUBTENSOR_TAG=v499 docker compose build`).
2. Build. If the release renamed something this crate calls, the build fails at that line.
3. `verify head` on a few recent blocks must PASS before deploying.

When the chain runs a spec the binary does not link, the loop logs an error and leaves the last
good files in place.

## Known limits

LIMITS_PLACEHOLDER
