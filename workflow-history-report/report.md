# Performance history for `copilot-create-issue.md`

## Run, job & step times (`main`, using inference)

**184 successful runs.** Regressions shown below are limited to the last six weeks.

![Run and job times for main, using inference](timing-main-inference.svg)

| Run or job | Samples | Median | P90 |
|---|---:|---:|---:|
| Workflow complete | 184 | 374.5s | 473.9s |
| Workflow start to proxy step | 184 | 123.0s | 159.7s |
| Proxy step to first reasoning/sample | 176 | 24.4s | 37.3s |
| Copilot phase — AWF startup | 176 | 16.7s | 21.8s |
| Copilot phase — harness startup | 176 | 3.6s | 8.9s |
| Copilot phase — Copilot process | 176 | 7.1s | 12.4s |
| Job `activation` | 184 | 52.0s | 79.0s |
| Job `agent` | 184 | 102.5s | 158.7s |
| Job `detection` | 184 | 82.5s | 112.0s |
| Job `safe_outputs` | 184 | 47.0s | 75.0s |
| Job `conclusion` | 184 | 51.0s | 70.7s |
| Major step `Execute GitHub Copilot CLI` | 184 | 32.0s | 53.1s |
| Major step `Set up job` | 184 | 19.0s | 25.0s |
| Major step `Install ripgrep` | 6 | 14.0s | 19.0s |
| Major step `Download container images` | 184 | 12.0s | 18.0s |
| Major step `Start MCP Gateway` | 184 | 8.0s | 14.0s |
| Major step `Install GitHub Copilot CLI` | 184 | 5.0s | 13.7s |
| Major step `Setup Scripts` | 183 | 4.0s | 8.0s |
| Major step `Download activation artifact` | 73 | 2.0s | 2.0s |
| Major step `Upload agent artifacts` | 56 | 2.0s | 2.0s |
| Major step `Checkout repository` | 27 | 2.0s | 3.0s |
| Major step `Install AWF binary` | 34 | 2.0s | 13.0s |
| Major step `Stop MCP Gateway` | 22 | 2.0s | 2.0s |
| Major step `Print firewall logs` | 2 | 2.0s | 2.0s |
| Major step `Audit pre-agent workspace` | 1 | 2.0s | 2.0s |
| Major step `Upload agent output fallback artifact` | 10 | 2.0s | 2.0s |
| Major step `Checkout repository (gh-aw default)` | 9 | 2.0s | 2.0s |
| Major step `Redact secrets in logs` | 2 | 2.0s | 2.0s |

### Major step times for job `activation` (`main`, using inference)

![Major step times for activation, main, using inference](steps-activation-main-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-22 | Set up job | 55.0s | 34.0s | 62% | [#800](https://github.com/githubnext/gh-aw-test/actions/runs/44979646918) | `b2e5b37a25` / `b2e5b37a259e` |
| R2 | 2026-12-03 | Checkout base repository snapshot | 15.0s | 2.0s | 650% | [#833](https://github.com/githubnext/gh-aw-test/actions/runs/47026403429) | `300e95a222` / `300e95a222df` |
| R3 | 2026-12-03 | Set up job | 83.0s | 35.0s | 137% | [#833](https://github.com/githubnext/gh-aw-test/actions/runs/47026403429) | `300e95a222` / `300e95a222df` |
| R4 | 2026-12-07 | Set up job | 60.0s | 39.5s | 52% | [#849](https://github.com/githubnext/gh-aw-test/actions/runs/47741175797) | `6b5c6a5b4e` / `6b5c6a5b4e7a` |
| R5 | 2026-12-11 | Set up job | 107.0s | 45.0s | 138% | [#865](https://github.com/githubnext/gh-aw-test/actions/runs/48704814121) | `6230d5a22f` / `6230d5a22ffa` |
| R6 | 2026-12-11 | Setup Scripts | 36.0s | 6.0s | 500% | [#865](https://github.com/githubnext/gh-aw-test/actions/runs/48704814121) | `6230d5a22f` / `6230d5a22ffa` |
| R7 | 2026-12-15 | Save agent config folders for base branch restoration | 13.0s | 2.0s | 550% | [#881](https://github.com/githubnext/gh-aw-test/actions/runs/49453554061) | `f3a1f68341` / `f3a1f6834169` |
| R8 | 2026-12-15 | Set up job | 108.0s | 45.0s | 140% | [#881](https://github.com/githubnext/gh-aw-test/actions/runs/49453554061) | `f3a1f68341` / `f3a1f6834169` |
| R9 | 2026-12-15 | Setup Scripts | 18.0s | 7.0s | 157% | [#881](https://github.com/githubnext/gh-aw-test/actions/runs/49453554061) | `f3a1f68341` / `f3a1f6834169` |
| R10 | 2026-12-21 to 2026-12-24 | Set up job | 97.0s | 41.0s | 137% | [#909](https://github.com/githubnext/gh-aw-test/actions/runs/50961182685) | `6727e23999` / `6727e2399984` |
| R11 | 2026-12-22 to 2026-12-24 | Setup Scripts | 19.0s | 7.0s | 171% | [#909](https://github.com/githubnext/gh-aw-test/actions/runs/50961182685) | `6727e23999` / `6727e2399984` |
| R12 | 2026-12-30 | Set up job | 92.0s | 42.5s | 116% | [#932](https://github.com/githubnext/gh-aw-test/actions/runs/52892068761) | `143f3d3818` / `143f3d3818fd` |

### Major step times for job `agent` (`main`, using inference)

![Major step times for agent, main, using inference](steps-agent-main-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-27 | Install GitHub Copilot CLI | 22.0s | 10.0s | 120% | [#812](https://github.com/githubnext/gh-aw-test/actions/runs/45932805668) | `ca7ccb770f` / `ca7ccb770ff7` |
| R2 | 2026-12-04 | Set up job | 34.0s | 21.5s | 58% | [#837](https://github.com/githubnext/gh-aw-test/actions/runs/47257573917) | `825c6e1abc` / `825c6e1abcd5` |
| R3 | 2026-12-19 to 2026-12-24 | Install GitHub Copilot CLI | 16.0s | 3.0s | 433% | [#897](https://github.com/githubnext/gh-aw-test/actions/runs/50436315741) | `d4465261d4` / `d4465261d4a7` |

### Major step times for job `detection` (`main`, using inference)

![Major step times for detection, main, using inference](steps-detection-main-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-12-02 | Download container images | 36.0s | 10.5s | 243% | [#829](https://github.com/githubnext/gh-aw-test/actions/runs/46801176327) | `dc7dc65945` / `dc7dc65945e9` |
| R2 | 2026-12-02 | Execute threat detection with AWF | 129.0s | 37.0s | 249% | [#829](https://github.com/githubnext/gh-aw-test/actions/runs/46801176327) | `dc7dc65945` / `dc7dc65945e9` |
| R3 | 2026-12-02 | Set up job | 74.0s | 23.0s | 222% | [#829](https://github.com/githubnext/gh-aw-test/actions/runs/46801176327) | `dc7dc65945` / `dc7dc65945e9` |
| R4 | 2026-12-13 | Download container images | 34.0s | 10.5s | 224% | [#873](https://github.com/githubnext/gh-aw-test/actions/runs/49060474755) | `2c0ccf76d5` / `2c0ccf76d558` |
| R5 | 2026-12-21 | Install GitHub Copilot CLI | 23.0s | 3.5s | 557% | [#905](https://github.com/githubnext/gh-aw-test/actions/runs/50719892028) | `8f0fbc0470` / `8f0fbc047053` |
| R6 | 2026-12-24 | Install GitHub Copilot CLI | 23.0s | 6.0s | 283% | [#920](https://github.com/githubnext/gh-aw-test/actions/runs/51715391377) | `2cf67782e4` / `2cf67782e4a2` |

### Major step times for job `safe_outputs` (`main`, using inference)

![Major step times for safe_outputs, main, using inference](steps-safe-outputs-main-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-12-01 to 2026-12-02 | Set up job | 89.0s | 35.0s | 154% | [#825](https://github.com/githubnext/gh-aw-test/actions/runs/46567321274) | `cd1b6a718e` / `cd1b6a718ea3` |
| R2 | 2026-12-01 | Setup Scripts | 19.0s | 5.0s | 280% | [#825](https://github.com/githubnext/gh-aw-test/actions/runs/46567321274) | `cd1b6a718e` / `cd1b6a718ea3` |
| R3 | 2026-12-06 | Set up job | 88.0s | 44.0s | 100% | [#845](https://github.com/githubnext/gh-aw-test/actions/runs/47602170750) | `50cfc65191` / `50cfc651915d` |
| R4 | 2026-12-22 to 2026-12-24 | Set up job | 69.0s | 40.5s | 70% | [#916](https://github.com/githubnext/gh-aw-test/actions/runs/51498504273) | `f946ef11c1` / `f946ef11c160` |
| R5 | 2026-12-24 | Setup Scripts | 25.0s | 8.0s | 212% | [#916](https://github.com/githubnext/gh-aw-test/actions/runs/51498504273) | `f946ef11c1` / `f946ef11c160` |

### Major step times for job `conclusion` (`main`, using inference)

![Major step times for conclusion, main, using inference](steps-conclusion-main-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-27 | Set up job | 67.0s | 38.0s | 76% | [#812](https://github.com/githubnext/gh-aw-test/actions/runs/45932805668) | `ca7ccb770f` / `ca7ccb770ff7` |
| R2 | 2026-12-01 to 2026-12-03 | Set up job | 87.0s | 39.0s | 123% | [#825](https://github.com/githubnext/gh-aw-test/actions/runs/46567321274) | `cd1b6a718e` / `cd1b6a718ea3` |
| R3 | 2026-12-19 | Set up job | 63.0s | 38.0s | 66% | [#897](https://github.com/githubnext/gh-aw-test/actions/runs/50436315741) | `d4465261d4` / `d4465261d4a7` |
| R4 | 2026-12-19 | Setup Scripts | 22.0s | 7.0s | 214% | [#897](https://github.com/githubnext/gh-aw-test/actions/runs/50436315741) | `d4465261d4` / `d4465261d4a7` |

## Run, job & step times (`released`, using inference)

**37 successful runs.** Regressions shown below are limited to the last six weeks.

![Run and job times for released, using inference](timing-released-inference.svg)

| Run or job | Samples | Median | P90 |
|---|---:|---:|---:|
| Workflow complete | 37 | 231.0s | 360.4s |
| Workflow start to proxy step | 37 | 65.0s | 112.8s |
| Proxy step to first reasoning/sample | 37 | 21.7s | 29.3s |
| Copilot phase — AWF startup | 37 | 13.7s | 18.4s |
| Copilot phase — harness startup | 37 | 2.4s | 6.3s |
| Copilot phase — Copilot process | 37 | 7.7s | 8.9s |
| Job `activation` | 37 | 17.0s | 52.4s |
| Job `agent` | 37 | 86.0s | 157.4s |
| Job `detection` | 37 | 55.0s | 106.4s |
| Job `safe_outputs` | 37 | 12.0s | 41.0s |
| Job `conclusion` | 37 | 16.0s | 29.6s |
| Major step `Execute GitHub Copilot CLI` | 37 | 30.0s | 115.4s |
| Major step `Download container images` | 37 | 12.0s | 18.0s |
| Major step `Install ripgrep` | 3 | 12.0s | 14.4s |
| Major step `Start MCP Gateway` | 37 | 6.0s | 10.0s |
| Major step `Install GitHub Copilot CLI` | 37 | 4.0s | 10.4s |
| Major step `Set up job` | 35 | 3.0s | 12.8s |
| Major step `Setup Scripts` | 36 | 3.0s | 4.0s |
| Major step `Stop MCP Gateway` | 6 | 2.0s | 2.0s |
| Major step `Install AWF binary` | 4 | 2.0s | 2.0s |
| Major step `Download activation artifact` | 11 | 2.0s | 2.0s |
| Major step `Upload agent artifacts` | 8 | 2.0s | 2.0s |
| Major step `Checkout repository` | 11 | 2.0s | 2.0s |
| Major step `Upload agent output fallback artifact` | 1 | 2.0s | 2.0s |

### Major step times for job `activation` (`released`, using inference)

![Major step times for activation, released, using inference](steps-activation-released-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-12-31 | Set up job | 38.0s | 3.0s | 1167% | [#936](https://github.com/githubnext/gh-aw-test/actions/runs/53080684723) | `v1.5.7` / `e68eb75e5d19` |

### Major step times for job `agent` (`released`, using inference)

![Major step times for agent, released, using inference](steps-agent-released-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-12-31 | Set up job | 26.0s | 3.5s | 643% | [#936](https://github.com/githubnext/gh-aw-test/actions/runs/53080684723) | `v1.5.7` / `e68eb75e5d19` |

### Major step times for job `detection` (`released`, using inference)

![Major step times for detection, released, using inference](steps-detection-released-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-12-31 | Install GitHub Copilot CLI | 39.0s | 10.0s | 290% | [#936](https://github.com/githubnext/gh-aw-test/actions/runs/53080684723) | `v1.5.7` / `e68eb75e5d19` |
| R2 | 2026-12-31 | Set up job | 27.0s | 3.0s | 800% | [#936](https://github.com/githubnext/gh-aw-test/actions/runs/53080684723) | `v1.5.7` / `e68eb75e5d19` |

### Major step times for job `safe_outputs` (`released`, using inference)

![Major step times for safe_outputs, released, using inference](steps-safe-outputs-released-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-12-31 | Set up job | 37.0s | 3.0s | 1133% | [#936](https://github.com/githubnext/gh-aw-test/actions/runs/53080684723) | `v1.5.7` / `e68eb75e5d19` |

### Major step times for job `conclusion` (`released`, using inference)

![Major step times for conclusion, released, using inference](steps-conclusion-released-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-12-31 | Set up job | 32.0s | 3.5s | 814% | [#936](https://github.com/githubnext/gh-aw-test/actions/runs/53080684723) | `v1.5.7` / `e68eb75e5d19` |

## Run, job & step times (`main`, using samples)

**175 successful runs.** Regressions shown below are limited to the last six weeks.

![Run and job times for main, using samples](timing-main-samples.svg)

| Run or job | Samples | Median | P90 |
|---|---:|---:|---:|
| Workflow complete | 175 | 226.0s | 289.6s |
| Workflow start to proxy step | 175 | 111.0s | 152.0s |
| Proxy step to first reasoning/sample | 175 | 0.0s | 1.0s |
| Job `activation` | 175 | 50.0s | 75.0s |
| Job `agent` | 175 | 55.0s | 79.0s |
| Job `detection` | 0 | n/a | n/a |
| Job `safe_outputs` | 175 | 38.0s | 63.6s |
| Job `conclusion` | 175 | 41.0s | 68.0s |
| Major step `Download container images` | 175 | 11.0s | 15.0s |
| Major step `Install AWF binary` | 26 | 11.0s | 13.5s |
| Major step `Set up job` | 175 | 10.0s | 16.0s |
| Major step `Start MCP Gateway` | 175 | 8.0s | 14.0s |
| Major step `Print firewall logs` | 1 | 5.0s | 5.0s |
| Major step `Install GitHub Copilot CLI` | 175 | 4.0s | 12.0s |
| Major step `Setup Scripts` | 174 | 3.0s | 8.0s |
| Major step `Checkout repository` | 26 | 2.0s | 3.0s |
| Major step `Download activation artifact` | 57 | 2.0s | 2.0s |
| Major step `Upload agent artifacts` | 37 | 2.0s | 2.0s |
| Major step `Stop MCP Gateway` | 25 | 2.0s | 2.0s |
| Major step `Upload agent output fallback artifact` | 15 | 2.0s | 2.0s |
| Major step `Checkout repository (gh-aw default)` | 15 | 2.0s | 2.0s |

### Major step times for job `activation` (`main`, using samples)

![Major step times for activation, main, using samples](steps-activation-main-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-27 | Set up job | 52.0s | 33.0s | 58% | [#813](https://github.com/githubnext/gh-aw-test/actions/runs/45934357313) | `ca7ccb770f` / `ca7ccb770ff7` |
| R2 | 2026-12-14 | Setup Scripts | 19.0s | 7.0s | 171% | [#878](https://github.com/githubnext/gh-aw-test/actions/runs/49205646134) | `6146083a43` / `6146083a4357` |
| R3 | 2026-12-24 | Checkout base repository snapshot | 12.0s | 2.0s | 500% | [#917](https://github.com/githubnext/gh-aw-test/actions/runs/51501234607) | `aa35f8185b` / `aa35f8185b62` |
| R4 | 2026-12-24 | Set up job | 73.0s | 38.5s | 90% | [#917](https://github.com/githubnext/gh-aw-test/actions/runs/51501234607) | `aa35f8185b` / `aa35f8185b62` |
| R5 | 2026-12-24 | Setup Scripts | 39.0s | 6.5s | 500% | [#917](https://github.com/githubnext/gh-aw-test/actions/runs/51501234607) | `aa35f8185b` / `aa35f8185b62` |
| R6 | 2026-12-30 | Setup Scripts | 18.0s | 7.5s | 140% | [#933](https://github.com/githubnext/gh-aw-test/actions/runs/52894233268) | `143f3d3818` / `143f3d3818fd` |

### Major step times for job `agent` (`main`, using samples)

![Major step times for agent, main, using samples](steps-agent-main-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-21 to 2026-11-22 | Set up job | 22.0s | 11.0s | 100% | [#797](https://github.com/githubnext/gh-aw-test/actions/runs/44861094599) | `ea7f2616b4` / `ea7f2616b491` |
| R2 | 2026-11-26 | Install GitHub Copilot CLI | 23.0s | 11.0s | 109% | [#809](https://github.com/githubnext/gh-aw-test/actions/runs/45749106561) | `a1afaae8b8` / `a1afaae8b839` |
| R3 | 2026-11-26 | Set up job | 24.0s | 12.5s | 92% | [#809](https://github.com/githubnext/gh-aw-test/actions/runs/45749106561) | `a1afaae8b8` / `a1afaae8b839` |
| R4 | 2026-12-01 | Set up job | 29.0s | 16.5s | 76% | [#826](https://github.com/githubnext/gh-aw-test/actions/runs/46569358216) | `c7347f3316` / `c7347f331683` |
| R5 | 2026-12-01 | Start MCP Gateway | 31.0s | 12.0s | 158% | [#826](https://github.com/githubnext/gh-aw-test/actions/runs/46569358216) | `c7347f3316` / `c7347f331683` |
| R6 | 2026-12-10 | Set up job | 27.0s | 10.0s | 170% | [#862](https://github.com/githubnext/gh-aw-test/actions/runs/48465080801) | `9873730aa1` / `9873730aa1fa` |
| R7 | 2026-12-17 to 2026-12-20 | Set up job | 25.0s | 9.5s | 163% | [#890](https://github.com/githubnext/gh-aw-test/actions/runs/49967714275) | `30c65c21a4` / `30c65c21a4e6` |
| R8 | 2026-12-23 to 2026-12-24 | Install GitHub Copilot CLI | 14.0s | 4.0s | 250% | [#913](https://github.com/githubnext/gh-aw-test/actions/runs/51237946034) | `5abafb986e` / `5abafb986e10` |

### Major step times for job `detection` (`main`, using samples)

![Major step times for detection, main, using samples](steps-detection-main-samples.svg)

#### Candidate regressions (last six weeks)

No candidate regressions in the last six weeks.

### Major step times for job `safe_outputs` (`main`, using samples)

![Major step times for safe_outputs, main, using samples](steps-safe-outputs-main-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-12-05 to 2026-12-06 | Set up job | 59.0s | 32.0s | 84% | [#846](https://github.com/githubnext/gh-aw-test/actions/runs/47603490514) | `50cfc65191` / `50cfc651915d` |
| R2 | 2026-12-06 | Setup Scripts | 20.0s | 7.5s | 167% | [#846](https://github.com/githubnext/gh-aw-test/actions/runs/47603490514) | `50cfc65191` / `50cfc651915d` |
| R3 | 2026-12-09 | Set up job | 56.0s | 34.0s | 65% | [#858](https://github.com/githubnext/gh-aw-test/actions/runs/48221197384) | `3c606041e0` / `3c606041e037` |

### Major step times for job `conclusion` (`main`, using samples)

![Major step times for conclusion, main, using samples](steps-conclusion-main-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-30 | Setup Scripts | 18.0s | 5.5s | 227% | [#822](https://github.com/githubnext/gh-aw-test/actions/runs/46347068815) | `59ad615e7c` / `59ad615e7cbc` |
| R2 | 2026-12-03 | Set up job | 42.0s | 26.5s | 58% | [#834](https://github.com/githubnext/gh-aw-test/actions/runs/47028635741) | `300e95a222` / `300e95a222df` |
| R3 | 2026-12-10 | Set up job | 48.0s | 27.0s | 78% | [#862](https://github.com/githubnext/gh-aw-test/actions/runs/48465080801) | `9873730aa1` / `9873730aa1fa` |
| R4 | 2026-12-19 | Set up job | 51.0s | 30.5s | 67% | [#898](https://github.com/githubnext/gh-aw-test/actions/runs/50438006548) | `d4465261d4` / `d4465261d4a7` |
| R5 | 2026-12-26 | Set up job | 66.0s | 28.0s | 136% | [#925](https://github.com/githubnext/gh-aw-test/actions/runs/51890596370) | `dfaac79935` / `dfaac79935b5` |
| R6 | 2027-01-01 | Set up job | 89.0s | 31.0s | 187% | [#941](https://github.com/githubnext/gh-aw-test/actions/runs/53242076701) | `5310ffc088` / `5310ffc08889` |
| R7 | 2027-01-01 | Setup Scripts | 20.0s | 5.5s | 264% | [#941](https://github.com/githubnext/gh-aw-test/actions/runs/53242076701) | `5310ffc088` / `5310ffc08889` |

## Run, job & step times (`released`, using samples)

**335 successful runs.** Regressions shown below are limited to the last six weeks.

![Run and job times for released, using samples](timing-released-samples.svg)

| Run or job | Samples | Median | P90 |
|---|---:|---:|---:|
| Workflow complete | 335 | 129.0s | 166.6s |
| Workflow start to proxy step | 335 | 73.0s | 97.6s |
| Proxy step to first reasoning/sample | 335 | 0.0s | 1.0s |
| Job `activation` | 335 | 19.0s | 34.0s |
| Job `agent` | 335 | 48.0s | 67.0s |
| Job `detection` | 0 | n/a | n/a |
| Job `safe_outputs` | 335 | 14.0s | 23.0s |
| Job `conclusion` | 335 | 17.0s | 27.0s |
| Major step `Install AWF binary` | 69 | 10.0s | 14.0s |
| Major step `Download container images` | 335 | 10.0s | 17.0s |
| Major step `Install ripgrep` | 8 | 9.0s | 18.0s |
| Major step `Start MCP Gateway` | 335 | 8.0s | 14.0s |
| Major step `Print AWF reflect summary` | 1 | 6.0s | 6.0s |
| Major step `Install GitHub Copilot CLI` | 333 | 5.0s | 13.0s |
| Major step `Set up job` | 285 | 3.0s | 4.0s |
| Major step `Setup Scripts` | 322 | 3.0s | 6.0s |
| Major step `Download activation artifact` | 110 | 2.0s | 2.0s |
| Major step `Upload agent artifacts` | 70 | 2.0s | 2.0s |
| Major step `Stop MCP Gateway` | 39 | 2.0s | 2.0s |
| Major step `Checkout repository` | 33 | 2.0s | 3.0s |
| Major step `Upload agent output fallback artifact` | 31 | 2.0s | 2.0s |
| Major step `Checkout repository (gh-aw default)` | 12 | 2.0s | 2.0s |
| Major step `Redact secrets in logs` | 2 | 2.0s | 2.0s |

### Major step times for job `activation` (`released`, using samples)

![Major step times for activation, released, using samples](steps-activation-released-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-12-31 | Set up job | 25.0s | 3.0s | 733% | [#937](https://github.com/githubnext/gh-aw-test/actions/runs/53082188202) | `v1.5.7` / `e68eb75e5d19` |

### Major step times for job `agent` (`released`, using samples)

![Major step times for agent, released, using samples](steps-agent-released-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-12-01 | Install GitHub Copilot CLI | 19.0s | 7.0s | 171% | [#840](https://github.com/githubnext/gh-aw-test/actions/runs/47273683838) | `v1.4.5` / `a88d510d2bbd` |
| R2 | 2026-12-05 | Install GitHub Copilot CLI | 33.0s | 3.0s | 1000% | [#903](https://github.com/githubnext/gh-aw-test/actions/runs/50580713937) | `v1.4.8` / `8320375318b2` |
| R3 | 2026-12-18 | Install GitHub Copilot CLI | 22.0s | 9.0s | 144% | [#900](https://github.com/githubnext/gh-aw-test/actions/runs/50447070027) | `v1.5.0` / `489a0756b81b` |
| R4 | 2026-12-31 | Set up job | 12.0s | 2.0s | 500% | [#937](https://github.com/githubnext/gh-aw-test/actions/runs/53082188202) | `v1.5.7` / `e68eb75e5d19` |

### Major step times for job `detection` (`released`, using samples)

![Major step times for detection, released, using samples](steps-detection-released-samples.svg)

#### Candidate regressions (last six weeks)

No candidate regressions in the last six weeks.

### Major step times for job `safe_outputs` (`released`, using samples)

![Major step times for safe_outputs, released, using samples](steps-safe-outputs-released-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-12-05 | Setup Scripts | 24.0s | 4.5s | 433% | [#914](https://github.com/githubnext/gh-aw-test/actions/runs/51248175141) | `v1.4.8` / `8320375318b2` |
| R2 | 2026-12-31 | Set up job | 26.0s | 4.0s | 550% | [#937](https://github.com/githubnext/gh-aw-test/actions/runs/53082188202) | `v1.5.7` / `e68eb75e5d19` |

### Major step times for job `conclusion` (`released`, using samples)

![Major step times for conclusion, released, using samples](steps-conclusion-released-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-12-31 | Set up job | 28.0s | 3.0s | 833% | [#937](https://github.com/githubnext/gh-aw-test/actions/runs/53082188202) | `v1.5.7` / `e68eb75e5d19` |

## Method

Each section fixes both independent dimensions: gh-aw source (`main` or combined stable/pre-release `released`) and execution mode (`inference` or `samples`). Only overall-successful `workflow_dispatch` runs with a successful `agent` job are included. Candidate regression baselines use up to ten preceding observations from the same section and step; displayed regression episodes are limited to the six weeks before report generation. A step is graphed when it has a sustained cost, recent slowdown, or recent regression. Runs with missing compiler metadata remain in CSV/JSON but are excluded from graphs.

**Workflow complete** is measured from workflow start to the last job with steps to finish. Synthetic check runs and later updates to run metadata do not count.

For inference runs, `Execute GitHub Copilot CLI` is additionally split using timestamped runtime markers: **AWF startup** is step start to the AWF agent-container entrypoint, **harness startup** is that entrypoint to the first Copilot process start, and **Copilot process** is the first process start through the final process close (including retries and retry delays). Cleanup after process close remains visible only in the full step duration, while unavailable markers produce no phase value.
