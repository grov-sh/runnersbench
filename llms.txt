# runnersbench

> Independent, open-source benchmarks of 38 GitHub Actions runner providers (Archil, Avrea, Avrea (16 GB), Avrea (8 GB), Beam, Bitrise, Blacksmith, Buildkite, Celesto, Checklane, CircleCI, Coreload (16 GB), Coreload (8 GB), Coreload Lite, Depot, FlameWill, GitHub, Groundbox, Heaven, Homemade, Instabox, Jog, Jog (Max), Latchkey, Luxor, Monk CI, Namespace, Run Cloud, RunJob, Runloft, RunsOn, StarSling, Tuist, Ubicloud, WarpBuild, WarpBuild (xfast), boat and grov), run side by side on 4 vCPU Linux x64 and arm64 runners and each provider's smallest Apple Silicon Mac. Results are refreshed daily; these were updated on 1 January 2027.

The headline workload is the CI total: a CI job of a Redis build with make -j, PostHog's lint (ruff and oxlint) and type check (ty), and Zod's Vitest suite run back to back, plus a cold and a cached Plausible Docker build as two more jobs. Macs skip the type check, which needs more memory than the smallest Macs have, and Docker. Its cost uses each provider's list price and billing rounding. Synthetic sysbench, fio and download-speed hardware tests are in the data but not used for rankings, because a machine can be tuned for them.

## When to use this

Use runnersbench when someone asks:

- Which GitHub Actions runner provider is fastest or cheapest, overall or for a kind of workload (C builds, Python lint and type checks, Node tests, Docker builds).
- Whether moving off GitHub's hosted runners to a third-party provider would make CI faster or cheaper, and by how much.
- How two or three specific providers compare, or what a provider's runner actually runs on (CPU, memory, disk, virtualization, location).
- How a provider bills (per second or per minute, minimums, plan fees) and what a CI run costs there.
- Which providers state SOC 2 or ISO 27001 compliance, or start jobs quickly (queue time), or have fast caches.
- Whether a provider's speed has changed over time.

It covers 4 vCPU Linux x64 and arm64 runners on Ubuntu 24.04 and each provider's smallest Apple Silicon Mac, measured daily. It doesn't cover self-hosted runners, Windows, GPUs, larger machine sizes, or CI systems other than GitHub Actions, Buildkite and CircleCI. Prices are list prices; link the provider's pricing page for a quote.

## How to use the data

Everything is static JSON over HTTPS, needs no key, and is refreshed daily:

- `https://runnersbench.com/data.json`: `runners[]`, one per runner label, with `provider_name`, `label`, `platform` (`x64`, `arm64` or `macos`), `website` (the provider's site), `price_per_minute` (USD), `billing`, `pricing_caveat` (plan fees or other costs left out of the price, or null), hardware, `medians` and `ranges` keyed by metric. `metrics[]` gives each metric's `key`, `label` (with its unit), `higher_is_better` and `group`. `compliance` holds each provider's stated SOC 2 and ISO 27001 status.
- `https://runnersbench.com/history.json`: `runners`, keyed by label, each a list of `{at, samples, values, url}`, one per daily run, with `values` keyed like `medians` and `url` the GitHub Actions run that measured it.
- `https://runnersbench.com/results.json`: every raw sample, for detail such as CPU steal or disk latency.

Compare runners on the same `platform` only. Rank by `ci_job` for speed and `ci_cost` for cost, and say when a runner has a `pricing_caveat`, since its cost leaves out fees. Cite runnersbench.com and the date the results were updated.

## Linux x64

| Provider | Runner label | $ per minute | Billing | CI total (s) | $ for CI total | Zod tests (s) | PostHog type check (s) | PostHog lint (s) | Redis build (s) | Plausible Docker build (s) | Plausible Docker build, cached (s) | Queue (s) | Package install (s) | Cache restore 1 GB (s) | Cache save 1 GB (s) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [Coreload (16 GB)](https://coreload.com/) | coreload-fast-4core-4thread-16gb | $0.004 | per second | 200 | $0.0134 | 28.6 | 17.4 | 4.4 | 21.5 | 105 | 24.6 | 9.0 | 2.6 | 3.2 | 1.5 |
| [Luxor](https://luxor.ai/) | luxor-ubuntu-medium-4c-8g | $0.008 | per second | 208 | $0.0280 | 32.9 | 16.8 | 4.9 | 22.8 | 110 | 21.2 | 7.0 | 3.0 | 2.0 | 2.2 |
| [Avrea (16 GB)](https://avrea.com/) | avrea-ubuntu-24.04-4-vcpu | $0.008 | per second | 218 | $0.0292 | 32.4 | 16.5 | 5.1 | 23.6 | 115 | 23.7 | 5.0 | 2.9 | 1.7 | 2.0 |
| [Tuist](https://tuist.dev/) | tuist-linux-large | $0.0048 | per second | 218 | $0.0175 | 32.6 | 18.5 | 4.7 | 23.0 | 108 | 30.7 | 32.0 | 2.3 | 1.8 | 1.8 |
| [Jog (Max)](https://usejog.com/) | jog-max-4vcpu | $0.0048 | per second | 222 | $0.0178 | 32.9 | 17.5 | 5.1 | 24.1 | 115 | 30.7 | 6.0 | 3.4 | 2.2 | 2.2 |
| [RunsOn](https://runs-on.com/) | runs-on/fleet=ubuntu-x64/env=bench | $0.0027 | per second, 1 min minimum | 227 | $0.0120* | 32.4 | 18.9 | 4.8 | 26.3 | 123 | 21.8 | 17.0 | 5.5 | 1.4 | 2.1 |
| [Avrea (8 GB)](https://avrea.com/) | avrea-ubuntu-24.04-4-vcpu-8gb | $0.006 | per second | 229 | $0.0231 | 35.9 | 21.7 | 5.9 | 26.9 | 115 | 23.2 | 7.0 | 2.9 | 1.7 | 1.9 |
| [Coreload (8 GB)](https://coreload.com/) | coreload-fast-2core-4thread-8gb | $0.002 | per second | 236 | $0.0079 | 36.4 | 22.2 | 6.1 | 29.6 | 115 | 27.8 | 10.0 | 2.8 | 3.4 | 1.6 |
| [Blacksmith](https://www.blacksmith.sh/) | blacksmith-4vcpu-ubuntu-2404 | $0.008 | per minute, rounded up | 237 | $0.0480 | 35.0 | 21.4 | 5.3 | 26.6 | 128 | 21.4 | 8.0 | 17.9 | 2.0 | 2.0 |
| [Coreload Lite](https://coreload.com/) | coreload-lite-4vcpu-8gb | $0.001 | per second | 238 | $0.0040 | 34.3 | 26.5 | 6.2 | 30.2 | 111 | 29.1 | 10.0 | 3.0 | 3.5 | 1.8 |
| [Groundbox](https://groundbox.dev/) | groundbox-4vcpu | $0.007 | per second | 242 | $0.0284 | 33.1 | 17.9 | 5.3 | 24.4 | 125 | 35.5 | 7.0 | 4.7 | 1.5 | 1.8 |
| [Jog](https://usejog.com/) | jog-4vcpu | $0.0024 | per second | 246 | $0.0099 | 35.4 | 20.9 | 5.6 | 25.4 | 133 | 27.8 | 6.0 | 3.3 | 3.3 | 2.6 |
| [Depot](https://depot.dev/) | depot-ubuntu-24.04-4 | $0.012 | per second | 249 | $0.0500* | 37.4 | 25.1 | 5.9 | 28.8 | 126 | 28.2 | 3.0 | 3.5 | 2.2 | 4.0 |
| [Heaven](https://heaven.dev/) | heaven-medium | $0.00054 | per second | 253 | $0.0023 | 31.5 | 18.8 | 4.8 | 23.0 | 128 | 42.9 | 7.0 | 2.4 | 56.0 | 11.3 |
| [Checklane](https://checklane.sh/) | checklane-4vcpu-ubuntu-2404 | $0.004 | per second | 256 | $0.0171 | 32.7 | 17.3 | 5.1 | 23.4 | 151 | 25.5 | 9.0 | 5.2 | 5.0 | 3.4 |
| [Beam](https://www.beam.cloud/) | beam-4vcpu-ubuntu-2404 | $0.006 | per second | 259 | $0.0261 | 34.5 | 20.0 | 4.8 | 24.6 | 128 | 45.3 | 14.0 | 6.4 | 13.9 | 4.7 |
| [Namespace](https://namespace.so/) | nscloud-ubuntu-24.04-amd64-4x8 | $0.004 | per minute, rounded up after 15 s, 1 min minimum | 270 | $0.0240 | 30.8 | 16.7 | 4.8 | 22.7 | 154 | 41.3 | 5.0 | 92.2 | 4.3 | 4.1 |
| [WarpBuild](https://www.warpbuild.com/) | warp-ubuntu-2404-x64-4x | $0.008 | per minute, rounded up | 271 | $0.0480 | 41.3 | 24.2 | 7.8 | 32.4 | 133 | 27.3 | 6.0 | 4.9 | 1.8 | 2.4 |
| [StarSling](https://starsling.dev/) | starsling-ubuntu-24.04 | $0.008 | per second | 289 | $0.0387 | 32.6 | 21.3 | 5.1 | 23.5 | 157 | 47.2 | 8.0 | 7.9 | 12.6 | 6.2 |
| [Archil](https://archil.com/) | archil-ubuntu-24.04-4cpu | $0.009 | per minute, rounded up | 301 | $0.0540* | 41.0 | 23.7 | 5.9 | 39.7 | 139 | 53.3 | 7.0 | 8.0 | 19.7 | 5.8 |
| [boat](https://boat.dev/) | boat | $0.0035 | per second | 304 | $0.0178* | 41.0 | 22.9 | 6.3 | 28.9 | 164 | 37.9 | 8.0 | 6.7 | 2.3 | 6.5 |
| [Buildkite](https://buildkite.com/) | buildkite-linux-amd64-4x16 | $0.016 | per second | 310 | $0.0829* | 36.2 | 23.5 | 6.3 | 26.6 | 211 | 6.6 | 9.4 | 7.7 | 7.8 | 6.4 |
| [Monk CI](https://monkci.com/) | monkci-ubuntu-24.04-4 | $0.008 | per minute, rounded up | 321 | $0.0560* | 46.9 | 28.2 | 8.4 | 40.4 | 153 | 42.0 | 7.0 | 11.9 | 21.0 | 40.6 |
| [WarpBuild (xfast)](https://www.warpbuild.com/) | warp-ubuntu-2404-x64-2x-xfast | $0.006 | per minute, rounded up | 321 | $0.0420 | 50.2 | 27.7 | 7.0 | 38.1 | 172 | 44.3 | 7.0 | 5.4 | 2.5 | 3.5 |
| [Ubicloud](https://www.ubicloud.com/) | ubicloud-standard-4 | $0.004 | per minute, rounded up | 322 | $0.0280 | 50.1 | 29.2 | 8.2 | 40.7 | 152 | 33.2 | 12.0 | 10.9 | 12.3 | 10.3 |
| [Homemade](https://homemade.dev/) | homemade-small | $0.00054 | per second | 420 | $0.0038* | 59.0 | 33.8 | 8.4 | 38.7 | 237 | 44.5 | 7.0 | 15.3 | 5.1 | 5.4 |
| [Instabox](https://instabox.sh/) | instabox-medium | $0.000567 | per second | 432 | $0.0041* | 62.7 | 38.0 | 8.2 | 37.7 | 224 | 69.4 | 10.0 | 7.4 | 15.3 | 7.0 |
| [GitHub](https://github.com/features/actions) | ubuntu-24.04 | $0.012 | per minute, rounded up | 499 | $0.1320* | 73.0 | 43.9 | 14.4 | 63.3 | 186 | 65.3 | 4.0 | 12.5 | 7.1 | 5.5 |
| [RunJob](https://runjob.eu/) | puzl-ubuntu-24.04 | – | per second | 502 | – | 49.8 | 28.5 | 5.5 | 28.6 | 298 | 92.7 | 11.0 | 22.7 | 28.7 | 8.1 |
| [Celesto](https://celesto.ai/) | celesto-large | $0.00133333 | per second | 527 | $0.0117 | 85.1 | 53.7 | 12.0 | 49.5 | 238 | 71.4 | 12.0 | 4.9 | 5.3 | 5.8 |
| [Latchkey](https://latchkey.dev/) | latchkey-medium | $0.005 | per minute, rounded up | 528 | $0.0550* | 75.5 | 49.2 | 13.5 | 80.3 | 247 | 62.5 | 47.0 | 39.0 | 6.6 | 5.0 |
| [Run Cloud](https://run.cloud/) | runcloud-standard-4 | $0.00138888 | per second | 556 | $0.0129 | 50.5 | 29.6 | 7.0 | 31.3 | 182 | 248 | 15.0 | 6.1 | 49.3 | 20.1 |
| [Runloft](https://runloft.dev/) | runloft-ubuntu-24.04-4cpu | $0.006 | per second | 577 | $0.0578 | 66.9 | 40.8 | 9.8 | 42.6 | 262 | 59.3 | 1,662 | 11.2 | 7.6 | 5.9 |
| [Bitrise](https://bitrise.io/) | bitrise-runner-linux-x64 | $0.0125 | per minute, rounded up | – | – | 47.4 | 28.5 | 7.9 | 40.7 | 149 | – | 24.0 | 9.2 | 4.9 | 6.9 |
| [CircleCI](https://circleci.com/) | circleci-linux-x86-large | $0.012 | per second | – | – | 73.5 | 44.8 | 14.5 | 63.5 | – | – | 1.7 | 17.6 | 3.5 | 3.7 |
| [grov](https://grov.sh/) | grov-linux-x64-4vcpu | $0.0062 | per second | – | – | 250 | 162 | 38.5 | 70.8 | – | – | 1,254 | 11.9 | 45.0 | 42.2 |

\* Compute cost only. Archil: Needs the Developer plan, with a $10 monthly minimum that usage counts toward. Uploads such as cache saves cost $0.07 per GB. Bitrise: Needs a Build Hub plan: Basic is $15 a month and its compute budget is drawn down at this rate. boat: Needs a plan from $20 a month, which comes back as CI and VM time. Buildkite: 4 vCPU hosted agents need the Pro plan, $30 per active user a month. CircleCI: Billed at 20 credits a minute; the price assumes $0.0006 a credit, the Performance plan's rate. Depot: Needs a plan: Developer is $20 a month with 2,000 minutes included. GitHub: Free on public repos. This is GitHub's 4-core larger runner rate, which needs a GitHub Team ($4 per user a month) or Enterprise Cloud plan. Homemade: Pro is $20 a month and includes $20 of running time. Hobby is free with lower limits. Instabox: Pro is $20 a month and includes $20 of usage. The free plan runs one instabox-medium machine at a time. Latchkey: Needs a plan: Developer is $5 a month with 2,000 free small-equivalent minutes (1,000 on this size), and one seat; more seats need Launch, $19 a month. Monk CI: Needs a plan: Pro is $20 a month with 5,000 2-vCPU minutes included. RunsOn: Runs in your own AWS account: AWS bills the EC2 spot instance and its disk per second, at spot prices that vary. The RunsOn license is a flat yearly fee ($350 a year on Starter, free for non-commercial use), not per minute.

## Linux arm64

| Provider | Runner label | $ per minute | Billing | CI total (s) | $ for CI total | Zod tests (s) | PostHog type check (s) | PostHog lint (s) | Redis build (s) | Plausible Docker build (s) | Plausible Docker build, cached (s) | Queue (s) | Package install (s) | Cache restore 1 GB (s) | Cache save 1 GB (s) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [Avrea](https://avrea.com/) | avrea-ubuntu-24.04-arm-4-vcpu | $0.024 | per second | 209 | $0.0840 | 25.8 | 18.4 | 3.7 | 20.7 | 116 | 22.2 | 11.0 | 4.7 | 2.4 | 2.7 |
| [RunsOn](https://runs-on.com/) | runs-on/fleet=ubuntu-arm64/env=bench | $0.0019 | per second, 1 min minimum | 244 | $0.0088* | 37.8 | 20.1 | 5.5 | 32.2 | 121 | 26.0 | 19.0 | 6.0 | 1.6 | 2.1 |
| [WarpBuild](https://www.warpbuild.com/) | warp-ubuntu-2404-arm64-4x | $0.006 | per minute, rounded up | 253 | $0.0360 | 38.9 | 20.2 | 5.5 | 30.0 | 124 | 33.3 | 8.0 | 17.1 | 3.8 | 2.5 |
| [Depot](https://depot.dev/) | depot-ubuntu-24.04-arm-4 | $0.012 | per second | 288 | $0.0580* | 37.8 | 21.1 | 5.5 | 30.0 | 164 | 30.3 | 4.0 | 5.2 | 2.8 | 2.6 |
| [FlameWill](https://flamewill.com/) | flamewill-4vcpu-16gb-ubuntu-2404 | $0.0022 | per minute, rounded up | 326 | $0.0154 | 51.5 | 29.5 | 7.6 | 40.8 | 165 | 28.6 | 30.0 | 7.0 | 4.2 | 4.7 |
| [Groundbox](https://groundbox.dev/) | groundbox-4vcpu-arm | $0.006 | per second | 338 | $0.0340 | 52.5 | 29.9 | 7.4 | 39.3 | 162 | 47.1 | 50.0 | 20.4 | 7.8 | 4.7 |
| [GitHub](https://github.com/features/actions) | ubuntu-24.04-arm | $0.008 | per minute, rounded up | 402 | $0.0640* | 62.0 | 36.9 | 9.2 | 44.2 | 197 | 55.9 | 7.0 | 23.7 | 7.5 | 5.5 |
| [grov](https://grov.sh/) | grov-linux-arm64-4vcpu | $0.0045 | per second | 436 | $0.0328 | 66.6 | 37.0 | 9.1 | 42.7 | 224 | 55.9 | 2,209 | 16.7 | 33.3 | 35.6 |
| [Blacksmith](https://www.blacksmith.sh/) | blacksmith-4vcpu-ubuntu-2404-arm | $0.005 | per minute, rounded up | 563 | $0.0550 | 93.2 | 56.3 | 11.7 | 54.5 | 300 | 49.5 | 11.0 | 15.8 | 4.7 | 4.2 |
| [Ubicloud](https://www.ubicloud.com/) | ubicloud-standard-4-arm | $0.0025 | per minute, rounded up | 713 | $0.0325 | 102 | 62.9 | 14.7 | 67.1 | 349 | 74.8 | 23.0 | 27.3 | 11.5 | 10.7 |

\* Compute cost only. Depot: Needs a plan: Developer is $20 a month with 2,000 minutes included. GitHub: Free on public repos. This is GitHub's 4-core larger runner rate, which needs a GitHub Team ($4 per user a month) or Enterprise Cloud plan. RunsOn: Runs in your own AWS account: AWS bills the EC2 spot instance and its disk per second, at spot prices that vary. The RunsOn license is a flat yearly fee ($350 a year on Starter, free for non-commercial use), not per minute.

## macOS

| Provider | Runner label | $ per minute | Billing | CI total (s) | $ for CI total | Zod tests (s) | PostHog type check (s) | PostHog lint (s) | Redis build (s) | Plausible Docker build (s) | Plausible Docker build, cached (s) | Queue (s) | Package install (s) | Cache restore 1 GB (s) | Cache save 1 GB (s) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| [Groundbox](https://groundbox.dev/) | groundbox-macos | $0.05 | per second | 28.5 | $0.0242 | 13.8 | – | 2.3 | 12.4 | – | – | 68.0 | 6.5 | 3.2 | 4.6 |
| [Instabox](https://instabox.sh/) | instabox-macos | $0.04 | per minute, rounded up | 32.2 | $0.0400* | 16.5 | – | 3.7 | 12.2 | – | – | 8.0 | 3.5 | 17.8 | 11.5 |
| [Avrea](https://avrea.com/) | avrea-macos-26-8-vcpu | $0.08 | per second | 32.8 | $0.0440 | 16.6 | – | 2.9 | 13.3 | – | – | 23.0 | 5.1 | 3.3 | 2.9 |
| [Tuist](https://tuist.dev/) | tuist-macos | $0.05 | per second | 36.8 | $0.0308 | 19.2 | – | 3.0 | 14.8 | – | – | 47.0 | 3.3 | 17.1 | 10.5 |
| [WarpBuild](https://www.warpbuild.com/) | warp-macos-26-arm64-6x | $0.08 | per minute, rounded up | 36.8 | $0.0800 | 19.5 | – | 3.4 | 13.9 | – | – | 5.0 | 3.9 | 1.6 | 2.4 |
| [Luxor](https://luxor.ai/) | luxor-macos-26-small | $0.08 | per second | 37.6 | $0.0507 | 19.8 | – | 3.0 | 14.8 | – | – | 14.0 | 4.4 | 3.1 | 3.0 |
| [Blacksmith](https://www.blacksmith.sh/) | blacksmith-6vcpu-macos-26 | $0.08 | per minute, rounded up | 37.7 | $0.0800 | 18.9 | – | 3.6 | 15.3 | – | – | 40.0 | 5.0 | 3.6 | 3.0 |
| [Bitrise](https://bitrise.io/) | bitrise-runner-macos-26 | $0.03 | per minute, rounded up | 38.0 | $0.0300* | 18.0 | – | 3.2 | 16.7 | – | – | 31.0 | 22.5 | 4.9 | 6.6 |
| [Depot](https://depot.dev/) | depot-macos-26 | $0.08 | per second | 40.3 | $0.0547* | 20.5 | – | 3.6 | 15.7 | – | – | 7.0 | 13.0 | 4.0 | 4.5 |
| [grov](https://grov.sh/) | grov-macos | $0.01 | per second | 82.2 | $0.0138 | 44.5 | 25.0 | 6.4 | 31.6 | – | – | 2,209 | 15.9 | 33.1 | 34.0 |
| [GitHub](https://github.com/features/actions) | macos-26 | $0.062 | per minute, rounded up | 169 | $0.1860 | 102 | – | 22.0 | 44.5 | – | – | 310 | 10.2 | 21.8 | 13.2 |

\* Compute cost only. Bitrise: Needs a Build Hub plan: Basic is $15 a month and its compute budget is drawn down at this rate. Depot: Needs a plan: Developer is $20 a month with 2,000 minutes included. Instabox: macOS jobs need a paid plan; Pro is $20 a month and includes $20 of usage.

## Questions

### Which GitHub Actions runner is the fastest?

On Linux x64, Coreload (16 GB) had the fastest CI total, 200 s, ahead of Luxor (208 s) and Avrea (16 GB) (218 s). On Linux arm64, Avrea had the fastest CI total, 209 s, ahead of RunsOn (244 s) and WarpBuild (253 s). On macOS, Groundbox had the fastest CI total, 29 s, ahead of Instabox (32 s) and Avrea (33 s). The CI total is a CI job (a Redis build with make -j, PostHog's lint and ty type check, and Zod's test suite run back to back) plus a cold and a cached Plausible Docker build; Macs skip the type check, which needs more memory than the smallest Macs have, and Docker. Times are the median of three runs.

### Which GitHub Actions runner is the cheapest?

On Linux x64, Heaven was the cheapest pay-as-you-go runner at $0.0023 for the CI total, against $0.1320 for GitHub. On Linux arm64, FlameWill was the cheapest pay-as-you-go runner at $0.0154 for the CI total, against $0.0840 for Avrea. RunsOn's compute cost was lower, at $0.0088, but extra costs apply: Runs in your own AWS account: AWS bills the EC2 spot instance and its disk per second, at spot prices that vary. The RunsOn license is a flat yearly fee ($350 a year on Starter, free for non-commercial use), not per minute. On macOS, grov was the cheapest pay-as-you-go runner at $0.0138 for the CI total, against $0.1860 for GitHub. Costs use each provider's list price and how it rounds a job's duration; providers that need a plan or charge other fees are listed but not ranked cheapest.

### Which runner providers are compared?

Linux x64: Archil, Avrea (16 GB), Avrea (8 GB), Beam, Bitrise, Blacksmith, Buildkite, Celesto, Checklane, CircleCI, Coreload (16 GB), Coreload (8 GB), Coreload Lite, Depot, GitHub, Groundbox, Heaven, Homemade, Instabox, Jog, Jog (Max), Latchkey, Luxor, Monk CI, Namespace, Run Cloud, RunJob, Runloft, RunsOn, StarSling, Tuist, Ubicloud, WarpBuild, WarpBuild (xfast), boat and grov. Linux arm64: Avrea, Blacksmith, Depot, FlameWill, GitHub, Groundbox, RunsOn, Ubicloud, WarpBuild and grov. macOS: Avrea, Bitrise, Blacksmith, Depot, GitHub, Groundbox, Instabox, Luxor, Tuist, WarpBuild and grov. Linux runners are each provider's 4 vCPU size on Ubuntu 24.04; Macs are each provider's smallest Apple Silicon size on macOS 26.

### How are the runners benchmarked?

Every runner runs the same script at the same moment, three times: sysbench CPU and memory tests after a warm-up, fio sequential, 4k random and fsync disk tests, a 10-second sustained download test, package installs, a 1 GB actions/cache save and restore, a cold and a cached build of Plausible's Docker image, a Redis build, PostHog's lint and type check, and Zod's tests. Queue time comes from the GitHub API. The site shows each metric's median and the spread across runs.

### Why do some runners cost more for short jobs?

Archil, Bitrise, Blacksmith, FlameWill, GitHub, Instabox, Latchkey, Monk CI, Namespace, Ubicloud, WarpBuild and WarpBuild (xfast) bill by the minute, rounding every job up, so a 25-second job is charged as a full minute. Per-second providers charge only for the time used, which makes a large difference for short jobs.

### Which runners are faster than GitHub's own runners?

On Linux x64, GitHub's ubuntu-24.04 took 499 s. Faster: Coreload (16 GB) 2.5×, Luxor 2.4×, Avrea (16 GB) 2.3×, Tuist 2.3×, Jog (Max) 2.3×, RunsOn 2.2×, Avrea (8 GB) 2.2×, Coreload (8 GB) 2.1×, Blacksmith 2.1×, Coreload Lite 2.1×, Groundbox 2.1×, Jog 2.0×, Depot 2.0×, Heaven 2.0×, Checklane 2.0×, Beam 1.9×, Namespace 1.8×, WarpBuild 1.8×, StarSling 1.7×, Archil 1.7×, boat 1.6×, Buildkite 1.6×, Monk CI 1.6×, WarpBuild (xfast) 1.6×, Ubicloud 1.6×, Homemade 1.2× and Instabox 1.2×. About the same: RunJob. Slower: Celesto, Latchkey, Run Cloud and Runloft. On Linux arm64, GitHub's ubuntu-24.04-arm took 402 s. Faster: Avrea 1.9×, RunsOn 1.6×, WarpBuild 1.6×, Depot 1.4×, FlameWill 1.2× and Groundbox 1.2×. Slower: grov, Blacksmith and Ubicloud. On macOS, GitHub's macos-26 took 169 s. Faster: Groundbox 5.9×, Instabox 5.2×, Avrea 5.1×, Tuist 4.6×, WarpBuild 4.6×, Luxor 4.5×, Blacksmith 4.5×, Bitrise 4.4×, Depot 4.2× and grov 2.1×. Each figure is how many times faster the runner ran the CI total than GitHub's runner on the same platform.

### Is GitHub's arm64 runner faster than its x64 runner?

Yes: ubuntu-24.04-arm ran the CI total in 402 s against 499 s on ubuntu-24.04, 1.2× as fast. Zod's tests: 62.0 s on arm64, 73.0 s on x64. PostHog's lint: 9.2 s on arm64, 14.4 s on x64. The Redis build: 44.2 s on arm64, 63.3 s on x64. Both are GitHub's standard 4 vCPU Linux runners on Ubuntu 24.04.

### What is the fastest and cheapest macOS runner for GitHub Actions?

Groundbox had the fastest CI total on macOS, in 29 s, and grov was the cheapest pay-as-you-go Mac at $0.0138 for the CI total. GitHub's macos-26 took 169 s and $0.1860. Each Mac is the provider's smallest Apple Silicon size on macOS 26.

### Which GitHub Actions runner builds Docker images fastest?

The Docker test builds Plausible Analytics' production image, an Elixir release with npm-built assets, from scratch with buildx, then rebuilds it after a source change on a fresh runner, using each provider's own Docker layer cache where it has one. On Linux x64, Coreload (16 GB) built it fastest, in 105 s, ahead of Tuist (108 s) and Luxor (110 s), and Buildkite rebuilt it fastest from cache, in 7 s. On Linux arm64, Avrea built it fastest, in 116 s, ahead of RunsOn (121 s) and WarpBuild (124 s), and Avrea rebuilt it fastest from cache, in 22 s.

### Which GitHub Actions runner starts jobs fastest?

On Linux x64, CircleCI (2 s), Depot (3 s) and GitHub (4 s) started jobs soonest. On Linux arm64, Depot (4 s), GitHub (7 s) and WarpBuild (8 s) started jobs soonest. On macOS, WarpBuild (5 s), Depot (7 s) and Instabox (8 s) started jobs soonest. Queue time is from the job being created to a runner picking it up, from the GitHub API.

### How often are the results updated?

The benchmark runs daily on GitHub Actions and the code is open source. These results were updated on 1 January 2027, covering 38 providers.

## Links

- [Interactive results](https://runnersbench.com/): tables, price and speed chart, leaderboards and comparisons
- [Markdown report](https://runnersbench.com/report.md): every metric, including the hardware tests, with ranges
- [data.json](https://runnersbench.com/data.json): per-runner medians, ranges, specs and prices
- [history.json](https://runnersbench.com/history.json): each runner's median from every daily run
- [results.json](https://runnersbench.com/results.json): every raw sample
- [About](https://runnersbench.com/about), [Contact](https://runnersbench.com/contact) and [Privacy](https://runnersbench.com/privacy)
- [Source and methodology](https://github.com/lockyer-labs/runnersbench): the benchmark script, workflow and provider list
