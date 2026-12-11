# Performance history for `copilot-create-issue.md`

## Run, job & step times (`main`, using inference)

**168 successful runs.** Regressions shown below are limited to the last six weeks.

![Run and job times for main, using inference](timing-main-inference.svg)

| Run or job | Samples | Median | P90 |
|---|---:|---:|---:|
| Workflow complete | 168 | 369.0s | 455.6s |
| Workflow start to proxy step | 168 | 120.0s | 156.0s |
| Proxy step to first reasoning/sample | 160 | 23.7s | 37.5s |
| Copilot phase — AWF startup | 160 | 16.0s | 22.2s |
| Copilot phase — harness startup | 160 | 3.0s | 9.0s |
| Copilot phase — Copilot process | 160 | 6.6s | 12.2s |
| Job `activation` | 168 | 51.0s | 76.3s |
| Job `agent` | 168 | 95.5s | 164.3s |
| Job `detection` | 168 | 81.0s | 107.0s |
| Job `safe_outputs` | 168 | 45.5s | 74.3s |
| Job `conclusion` | 168 | 50.0s | 68.6s |
| Major step `Execute GitHub Copilot CLI` | 168 | 30.5s | 110.3s |
| Major step `Set up job` | 168 | 19.0s | 24.0s |
| Major step `Install ripgrep` | 6 | 14.0s | 19.0s |
| Major step `Download container images` | 168 | 11.0s | 18.0s |
| Major step `Start MCP Gateway` | 168 | 7.0s | 14.0s |
| Major step `Install GitHub Copilot CLI` | 168 | 5.0s | 13.0s |
| Major step `Setup Scripts` | 167 | 3.0s | 8.0s |
| Major step `Download activation artifact` | 68 | 2.0s | 2.0s |
| Major step `Upload agent artifacts` | 53 | 2.0s | 2.0s |
| Major step `Checkout repository` | 27 | 2.0s | 3.0s |
| Major step `Install AWF binary` | 30 | 2.0s | 13.1s |
| Major step `Stop MCP Gateway` | 21 | 2.0s | 2.0s |
| Major step `Print firewall logs` | 2 | 2.0s | 2.0s |
| Major step `Audit pre-agent workspace` | 1 | 2.0s | 2.0s |
| Major step `Upload agent output fallback artifact` | 10 | 2.0s | 2.0s |
| Major step `Checkout repository (gh-aw default)` | 7 | 2.0s | 2.0s |
| Major step `Redact secrets in logs` | 2 | 2.0s | 2.0s |

### Major step times for job `activation` (`main`, using inference)

![Major step times for activation, main, using inference](steps-activation-main-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-08 | Set up job | 56.0s | 35.5s | 58% | [#746](https://github.com/githubnext/gh-aw-test/actions/runs/42441783222) | `2a5905e687` / `2a5905e6879a` |
| R2 | 2026-11-22 | Set up job | 55.0s | 34.0s | 62% | [#800](https://github.com/githubnext/gh-aw-test/actions/runs/44979646918) | `b2e5b37a25` / `b2e5b37a259e` |
| R3 | 2026-12-03 | Checkout base repository snapshot | 15.0s | 2.0s | 650% | [#833](https://github.com/githubnext/gh-aw-test/actions/runs/47026403429) | `300e95a222` / `300e95a222df` |
| R4 | 2026-12-03 | Set up job | 83.0s | 35.0s | 137% | [#833](https://github.com/githubnext/gh-aw-test/actions/runs/47026403429) | `300e95a222` / `300e95a222df` |
| R5 | 2026-12-07 | Set up job | 60.0s | 39.5s | 52% | [#849](https://github.com/githubnext/gh-aw-test/actions/runs/47741175797) | `6b5c6a5b4e` / `6b5c6a5b4e7a` |
| R6 | 2026-12-11 | Set up job | 107.0s | 45.0s | 138% | [#865](https://github.com/githubnext/gh-aw-test/actions/runs/48704814121) | `6230d5a22f` / `6230d5a22ffa` |
| R7 | 2026-12-11 | Setup Scripts | 36.0s | 6.0s | 500% | [#865](https://github.com/githubnext/gh-aw-test/actions/runs/48704814121) | `6230d5a22f` / `6230d5a22ffa` |

### Major step times for job `agent` (`main`, using inference)

![Major step times for agent, main, using inference](steps-agent-main-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-01 | Copilot phase — AWF startup | 29.4s | 18.9s | 56% | [#723](https://github.com/githubnext/gh-aw-test/actions/runs/41268861095) | `6cf066f682` / `6cf066f6821a` |
| R2 | 2026-11-01 | Execute GitHub Copilot CLI | 48.0s | 31.5s | 52% | [#723](https://github.com/githubnext/gh-aw-test/actions/runs/41268861095) | `6cf066f682` / `6cf066f6821a` |
| R3 | 2026-11-02 to 2026-11-07 | Install AWF binary | 13.0s | 1.0s | 1200% | [#727](https://github.com/githubnext/gh-aw-test/actions/runs/41381991056) | `110ad53df6` / `110ad53df63c` |
| R4 | 2026-11-05 | Install GitHub Copilot CLI | 29.0s | 3.0s | 867% | [#738](https://github.com/githubnext/gh-aw-test/actions/runs/42155182196) | `f7b1cc2c3a` / `f7b1cc2c3a7a` |
| R5 | 2026-11-09 | Install GitHub Copilot CLI | 20.0s | 3.0s | 567% | [#750](https://github.com/githubnext/gh-aw-test/actions/runs/42555382712) | `984d376779` / `984d37677904` |
| R6 | 2026-11-15 | Copilot phase — Copilot process | 18.4s | 6.8s | 170% | [#772](https://github.com/githubnext/gh-aw-test/actions/runs/43671351291) | `48d1b1b714` / `48d1b1b7142d` |
| R7 | 2026-11-16 | Install GitHub Copilot CLI | 32.0s | 8.5s | 276% | [#776](https://github.com/githubnext/gh-aw-test/actions/runs/43796809330) | `71063c8b95` / `71063c8b9540` |
| R8 | 2026-11-18 | Download container images | 59.0s | 12.5s | 372% | [#784](https://github.com/githubnext/gh-aw-test/actions/runs/44228972036) | `74f66c64ff` / `74f66c64fff4` |
| R9 | 2026-11-27 | Install GitHub Copilot CLI | 22.0s | 10.0s | 120% | [#812](https://github.com/githubnext/gh-aw-test/actions/runs/45932805668) | `ca7ccb770f` / `ca7ccb770ff7` |
| R10 | 2026-12-04 | Set up job | 34.0s | 21.5s | 58% | [#837](https://github.com/githubnext/gh-aw-test/actions/runs/47257573917) | `825c6e1abc` / `825c6e1abcd5` |

### Major step times for job `detection` (`main`, using inference)

![Major step times for detection, main, using inference](steps-detection-main-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-02 to 2026-11-07 | Install AWF binary | 14.0s | 1.0s | 1300% | [#742](https://github.com/githubnext/gh-aw-test/actions/runs/42333287253) | `0379ea63fb` / `0379ea63fbd7` |
| R2 | 2026-11-17 | Download container images | 21.0s | 9.0s | 133% | [#780](https://github.com/githubnext/gh-aw-test/actions/runs/44008657661) | `6a47c8553d` / `6a47c8553d4e` |
| R3 | 2026-12-02 | Download container images | 36.0s | 10.5s | 243% | [#829](https://github.com/githubnext/gh-aw-test/actions/runs/46801176327) | `dc7dc65945` / `dc7dc65945e9` |
| R4 | 2026-12-02 | Execute threat detection with AWF | 129.0s | 37.0s | 249% | [#829](https://github.com/githubnext/gh-aw-test/actions/runs/46801176327) | `dc7dc65945` / `dc7dc65945e9` |
| R5 | 2026-12-02 | Set up job | 74.0s | 23.0s | 222% | [#829](https://github.com/githubnext/gh-aw-test/actions/runs/46801176327) | `dc7dc65945` / `dc7dc65945e9` |

### Major step times for job `safe_outputs` (`main`, using inference)

![Major step times for safe_outputs, main, using inference](steps-safe-outputs-main-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-02 | Set up job | 72.0s | 36.0s | 100% | [#727](https://github.com/githubnext/gh-aw-test/actions/runs/41381991056) | `110ad53df6` / `110ad53df63c` |
| R2 | 2026-11-05 | Set up job | 62.0s | 35.0s | 77% | [#738](https://github.com/githubnext/gh-aw-test/actions/runs/42155182196) | `f7b1cc2c3a` / `f7b1cc2c3a7a` |
| R3 | 2026-11-10 to 2026-11-12 | Set up job | 58.0s | 37.5s | 55% | [#762](https://github.com/githubnext/gh-aw-test/actions/runs/43146776510) | `1da86bb379` / `1da86bb37966` |
| R4 | 2026-12-01 to 2026-12-02 | Set up job | 89.0s | 35.0s | 154% | [#825](https://github.com/githubnext/gh-aw-test/actions/runs/46567321274) | `cd1b6a718e` / `cd1b6a718ea3` |
| R5 | 2026-12-01 | Setup Scripts | 19.0s | 5.0s | 280% | [#825](https://github.com/githubnext/gh-aw-test/actions/runs/46567321274) | `cd1b6a718e` / `cd1b6a718ea3` |
| R6 | 2026-12-06 | Set up job | 88.0s | 44.0s | 100% | [#845](https://github.com/githubnext/gh-aw-test/actions/runs/47602170750) | `50cfc65191` / `50cfc651915d` |

### Major step times for job `conclusion` (`main`, using inference)

![Major step times for conclusion, main, using inference](steps-conclusion-main-inference.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-13 | Set up job | 70.0s | 37.5s | 87% | [#766](https://github.com/githubnext/gh-aw-test/actions/runs/43357457586) | `5b6d021250` / `5b6d021250c8` |
| R2 | 2026-11-17 | Generate usage activity summary and unified session | 16.0s | 1.0s | 1500% | [#780](https://github.com/githubnext/gh-aw-test/actions/runs/44008657661) | `6a47c8553d` / `6a47c8553d4e` |
| R3 | 2026-11-17 | Set up job | 113.0s | 38.0s | 197% | [#780](https://github.com/githubnext/gh-aw-test/actions/runs/44008657661) | `6a47c8553d` / `6a47c8553d4e` |
| R4 | 2026-11-17 | Setup Scripts | 46.0s | 5.5s | 736% | [#780](https://github.com/githubnext/gh-aw-test/actions/runs/44008657661) | `6a47c8553d` / `6a47c8553d4e` |
| R5 | 2026-11-27 | Set up job | 67.0s | 38.0s | 76% | [#812](https://github.com/githubnext/gh-aw-test/actions/runs/45932805668) | `ca7ccb770f` / `ca7ccb770ff7` |
| R6 | 2026-12-01 to 2026-12-03 | Set up job | 87.0s | 39.0s | 123% | [#825](https://github.com/githubnext/gh-aw-test/actions/runs/46567321274) | `cd1b6a718e` / `cd1b6a718ea3` |

## Run, job & step times (`released`, using inference)

**36 successful runs.** Regressions shown below are limited to the last six weeks.

![Run and job times for released, using inference](timing-released-inference.svg)

| Run or job | Samples | Median | P90 |
|---|---:|---:|---:|
| Workflow complete | 36 | 229.0s | 355.5s |
| Workflow start to proxy step | 36 | 64.0s | 98.0s |
| Proxy step to first reasoning/sample | 36 | 21.4s | 28.5s |
| Copilot phase — AWF startup | 36 | 13.5s | 18.4s |
| Copilot phase — harness startup | 36 | 2.2s | 5.5s |
| Copilot phase — Copilot process | 36 | 7.7s | 8.8s |
| Job `activation` | 36 | 17.0s | 51.5s |
| Job `agent` | 36 | 82.5s | 157.5s |
| Job `detection` | 36 | 54.5s | 88.0s |
| Job `safe_outputs` | 36 | 12.0s | 33.0s |
| Job `conclusion` | 36 | 16.0s | 25.5s |
| Major step `Execute GitHub Copilot CLI` | 36 | 29.5s | 115.5s |
| Major step `Download container images` | 36 | 12.0s | 18.0s |
| Major step `Install ripgrep` | 3 | 12.0s | 14.4s |
| Major step `Start MCP Gateway` | 36 | 6.0s | 9.5s |
| Major step `Install GitHub Copilot CLI` | 36 | 4.0s | 9.5s |
| Major step `Set up job` | 34 | 3.0s | 4.7s |
| Major step `Setup Scripts` | 35 | 3.0s | 4.0s |
| Major step `Stop MCP Gateway` | 6 | 2.0s | 2.0s |
| Major step `Install AWF binary` | 3 | 2.0s | 2.0s |
| Major step `Download activation artifact` | 11 | 2.0s | 2.0s |
| Major step `Upload agent artifacts` | 8 | 2.0s | 2.0s |
| Major step `Checkout repository` | 11 | 2.0s | 2.0s |
| Major step `Upload agent output fallback artifact` | 1 | 2.0s | 2.0s |

### Major step times for job `activation` (`released`, using inference)

![Major step times for activation, released, using inference](steps-activation-released-inference.svg)

#### Candidate regressions (last six weeks)

No candidate regressions in the last six weeks.

### Major step times for job `agent` (`released`, using inference)

![Major step times for agent, released, using inference](steps-agent-released-inference.svg)

#### Candidate regressions (last six weeks)

No candidate regressions in the last six weeks.

### Major step times for job `detection` (`released`, using inference)

![Major step times for detection, released, using inference](steps-detection-released-inference.svg)

#### Candidate regressions (last six weeks)

No candidate regressions in the last six weeks.

### Major step times for job `safe_outputs` (`released`, using inference)

![Major step times for safe_outputs, released, using inference](steps-safe-outputs-released-inference.svg)

#### Candidate regressions (last six weeks)

No candidate regressions in the last six weeks.

### Major step times for job `conclusion` (`released`, using inference)

![Major step times for conclusion, released, using inference](steps-conclusion-released-inference.svg)

#### Candidate regressions (last six weeks)

No candidate regressions in the last six weeks.

## Run, job & step times (`main`, using samples)

**160 successful runs.** Regressions shown below are limited to the last six weeks.

![Run and job times for main, using samples](timing-main-samples.svg)

| Run or job | Samples | Median | P90 |
|---|---:|---:|---:|
| Workflow complete | 160 | 219.5s | 278.3s |
| Workflow start to proxy step | 160 | 107.0s | 142.1s |
| Proxy step to first reasoning/sample | 160 | 0.0s | 1.0s |
| Job `activation` | 160 | 49.0s | 73.0s |
| Job `agent` | 160 | 54.0s | 78.0s |
| Job `detection` | 0 | n/a | n/a |
| Job `safe_outputs` | 160 | 38.0s | 65.1s |
| Job `conclusion` | 160 | 40.0s | 66.1s |
| Major step `Install AWF binary` | 22 | 12.0s | 13.9s |
| Major step `Download container images` | 160 | 11.0s | 15.0s |
| Major step `Set up job` | 160 | 9.0s | 16.0s |
| Major step `Start MCP Gateway` | 160 | 7.0s | 13.0s |
| Major step `Print firewall logs` | 1 | 5.0s | 5.0s |
| Major step `Install GitHub Copilot CLI` | 160 | 4.0s | 12.0s |
| Major step `Setup Scripts` | 159 | 3.0s | 8.0s |
| Major step `Checkout repository` | 26 | 2.0s | 3.0s |
| Major step `Download activation artifact` | 56 | 2.0s | 2.0s |
| Major step `Upload agent artifacts` | 35 | 2.0s | 2.0s |
| Major step `Stop MCP Gateway` | 25 | 2.0s | 2.0s |
| Major step `Upload agent output fallback artifact` | 14 | 2.0s | 2.0s |
| Major step `Checkout repository (gh-aw default)` | 11 | 2.0s | 2.0s |

### Major step times for job `activation` (`main`, using samples)

![Major step times for activation, main, using samples](steps-activation-main-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-02 | Setup Scripts | 22.0s | 6.0s | 267% | [#728](https://github.com/githubnext/gh-aw-test/actions/runs/41383278858) | `110ad53df6` / `110ad53df63c` |
| R2 | 2026-11-12 | Set up job | 48.0s | 32.0s | 50% | [#763](https://github.com/githubnext/gh-aw-test/actions/runs/43148421848) | `gh-aw/work-queue/1da86bb3796665d53d457cff14e06862fdf448f2` / `1da86bb37966` |
| R3 | 2026-11-27 | Set up job | 52.0s | 33.0s | 58% | [#813](https://github.com/githubnext/gh-aw-test/actions/runs/45934357313) | `ca7ccb770f` / `ca7ccb770ff7` |

### Major step times for job `agent` (`main`, using samples)

![Major step times for agent, main, using samples](steps-agent-main-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-10-31 | Set up job | 19.0s | 9.0s | 111% | [#720](https://github.com/githubnext/gh-aw-test/actions/runs/41164565470) | `f5d4768eda` / `f5d4768eda57` |
| R2 | 2026-11-02 to 2026-11-07 | Install AWF binary | 13.0s | 1.0s | 1200% | [#739](https://github.com/githubnext/gh-aw-test/actions/runs/42156621046) | `f7b1cc2c3a` / `f7b1cc2c3a7a` |
| R3 | 2026-11-15 | Install GitHub Copilot CLI | 19.0s | 8.5s | 124% | [#773](https://github.com/githubnext/gh-aw-test/actions/runs/43672452393) | `gh-aw/work-queue/48d1b1b7142d1748885227a8ac3fe57e8ee36a0b` / `48d1b1b7142d` |
| R4 | 2026-11-15 to 2026-11-17 | Set up job | 26.0s | 10.5s | 148% | [#781](https://github.com/githubnext/gh-aw-test/actions/runs/44010553291) | `gh-aw/work-queue/6a47c8553d4e12ffb27e84b191fc2e3143ecf674` / `6a47c8553d4e` |
| R5 | 2026-11-19 | Install GitHub Copilot CLI | 22.0s | 11.0s | 100% | [#793](https://github.com/githubnext/gh-aw-test/actions/runs/44667594587) | `32398b3f20` / `32398b3f20e9` |
| R6 | 2026-11-21 to 2026-11-22 | Set up job | 22.0s | 11.0s | 100% | [#797](https://github.com/githubnext/gh-aw-test/actions/runs/44861094599) | `ea7f2616b4` / `ea7f2616b491` |
| R7 | 2026-11-26 | Install GitHub Copilot CLI | 23.0s | 11.0s | 109% | [#809](https://github.com/githubnext/gh-aw-test/actions/runs/45749106561) | `a1afaae8b8` / `a1afaae8b839` |
| R8 | 2026-11-26 | Set up job | 24.0s | 12.5s | 92% | [#809](https://github.com/githubnext/gh-aw-test/actions/runs/45749106561) | `a1afaae8b8` / `a1afaae8b839` |
| R9 | 2026-12-01 | Set up job | 29.0s | 16.5s | 76% | [#826](https://github.com/githubnext/gh-aw-test/actions/runs/46569358216) | `c7347f3316` / `c7347f331683` |
| R10 | 2026-12-01 | Start MCP Gateway | 31.0s | 12.0s | 158% | [#826](https://github.com/githubnext/gh-aw-test/actions/runs/46569358216) | `c7347f3316` / `c7347f331683` |
| R11 | 2026-12-10 | Set up job | 27.0s | 10.0s | 170% | [#862](https://github.com/githubnext/gh-aw-test/actions/runs/48465080801) | `9873730aa1` / `9873730aa1fa` |

### Major step times for job `detection` (`main`, using samples)

![Major step times for detection, main, using samples](steps-detection-main-samples.svg)

#### Candidate regressions (last six weeks)

No candidate regressions in the last six weeks.

### Major step times for job `safe_outputs` (`main`, using samples)

![Major step times for safe_outputs, main, using samples](steps-safe-outputs-main-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-05 | Set up job | 59.0s | 31.5s | 87% | [#735](https://github.com/githubnext/gh-aw-test/actions/runs/41961481939) | `0aa2738ed8` / `0aa2738ed88d` |
| R2 | 2026-11-13 | Set up job | 109.0s | 31.0s | 252% | [#767](https://github.com/githubnext/gh-aw-test/actions/runs/43359061542) | `gh-aw/work-queue/849297657187eba1d1bd7a1c9441ae74050c475a` / `849297657187` |
| R3 | 2026-11-16 | Set up job | 49.0s | 31.0s | 58% | [#777](https://github.com/githubnext/gh-aw-test/actions/runs/43798388335) | `dca7c332c6` / `dca7c332c63e` |
| R4 | 2026-11-19 | Set up job | 52.0s | 31.0s | 68% | [#793](https://github.com/githubnext/gh-aw-test/actions/runs/44667594587) | `32398b3f20` / `32398b3f20e9` |
| R5 | 2026-12-05 to 2026-12-06 | Set up job | 59.0s | 32.0s | 84% | [#846](https://github.com/githubnext/gh-aw-test/actions/runs/47603490514) | `50cfc65191` / `50cfc651915d` |
| R6 | 2026-12-06 | Setup Scripts | 20.0s | 7.5s | 167% | [#846](https://github.com/githubnext/gh-aw-test/actions/runs/47603490514) | `50cfc65191` / `50cfc651915d` |
| R7 | 2026-12-09 | Set up job | 56.0s | 34.0s | 65% | [#858](https://github.com/githubnext/gh-aw-test/actions/runs/48221197384) | `3c606041e0` / `3c606041e037` |

### Major step times for job `conclusion` (`main`, using samples)

![Major step times for conclusion, main, using samples](steps-conclusion-main-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-02 to 2026-11-03 | Set up job | 54.0s | 25.5s | 112% | [#728](https://github.com/githubnext/gh-aw-test/actions/runs/41383278858) | `110ad53df6` / `110ad53df63c` |
| R2 | 2026-11-03 | Setup Scripts | 21.0s | 5.0s | 320% | [#731](https://github.com/githubnext/gh-aw-test/actions/runs/41571985205) | `b5b1bf7df7` / `b5b1bf7df754` |
| R3 | 2026-11-18 | Set up job | 43.0s | 23.0s | 87% | [#785](https://github.com/githubnext/gh-aw-test/actions/runs/44230541962) | `gh-aw/work-queue/74f66c64fff49802e66fbf25583d09e2d6b5f69b` / `74f66c64fff4` |
| R4 | 2026-11-30 | Setup Scripts | 18.0s | 5.5s | 227% | [#822](https://github.com/githubnext/gh-aw-test/actions/runs/46347068815) | `59ad615e7c` / `59ad615e7cbc` |
| R5 | 2026-12-03 | Set up job | 42.0s | 26.5s | 58% | [#834](https://github.com/githubnext/gh-aw-test/actions/runs/47028635741) | `300e95a222` / `300e95a222df` |
| R6 | 2026-12-10 | Set up job | 48.0s | 27.0s | 78% | [#862](https://github.com/githubnext/gh-aw-test/actions/runs/48465080801) | `9873730aa1` / `9873730aa1fa` |

## Run, job & step times (`released`, using samples)

**299 successful runs.** Regressions shown below are limited to the last six weeks.

![Run and job times for released, using samples](timing-released-samples.svg)

| Run or job | Samples | Median | P90 |
|---|---:|---:|---:|
| Workflow complete | 299 | 127.0s | 168.0s |
| Workflow start to proxy step | 299 | 72.0s | 97.2s |
| Proxy step to first reasoning/sample | 299 | 0.0s | 1.0s |
| Job `activation` | 299 | 19.0s | 34.2s |
| Job `agent` | 299 | 47.0s | 67.0s |
| Job `detection` | 0 | n/a | n/a |
| Job `safe_outputs` | 299 | 14.0s | 22.2s |
| Job `conclusion` | 299 | 17.0s | 26.2s |
| Major step `Install AWF binary` | 56 | 11.5s | 14.0s |
| Major step `Download container images` | 299 | 10.0s | 17.0s |
| Major step `Install ripgrep` | 8 | 9.0s | 18.0s |
| Major step `Start MCP Gateway` | 299 | 8.0s | 14.0s |
| Major step `Install GitHub Copilot CLI` | 297 | 5.0s | 13.4s |
| Major step `Set up job` | 254 | 3.0s | 4.0s |
| Major step `Setup Scripts` | 285 | 3.0s | 6.0s |
| Major step `Download activation artifact` | 102 | 2.0s | 2.0s |
| Major step `Upload agent artifacts` | 63 | 2.0s | 2.0s |
| Major step `Stop MCP Gateway` | 33 | 2.0s | 2.0s |
| Major step `Checkout repository` | 33 | 2.0s | 3.0s |
| Major step `Upload agent output fallback artifact` | 25 | 2.0s | 2.0s |
| Major step `Checkout repository (gh-aw default)` | 7 | 2.0s | 2.0s |
| Major step `Redact secrets in logs` | 2 | 2.0s | 2.0s |

### Major step times for job `activation` (`released`, using samples)

![Major step times for activation, released, using samples](steps-activation-released-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-06 | Set up job | 12.0s | 2.0s | 500% | [#764](https://github.com/githubnext/gh-aw-test/actions/runs/43155448184) | `v1.2.1` / `8f3224323bdf` |
| R2 | 2026-11-13 | Setup Scripts | 13.0s | 3.0s | 333% | [#771](https://github.com/githubnext/gh-aw-test/actions/runs/43553611003) | `v1.2.3` / `5b6d021250c8` |

### Major step times for job `agent` (`released`, using samples)

![Major step times for agent, released, using samples](steps-agent-released-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-04 to 2026-11-06 | Install AWF binary | 14.0s | 1.0s | 1300% | [#737](https://github.com/githubnext/gh-aw-test/actions/runs/41973253286) | `v1.2.0` / `18928ba35b7e` |
| R2 | 2026-11-06 | Install GitHub Copilot CLI | 21.0s | 9.5s | 121% | [#768](https://github.com/githubnext/gh-aw-test/actions/runs/43365622315) | `v1.2.1` / `8f3224323bdf` |
| R3 | 2026-11-10 | Download container images | 14.0s | 4.0s | 250% | [#802](https://github.com/githubnext/gh-aw-test/actions/runs/44985678172) | `v1.2.2` / `399a445fe2d8` |
| R4 | 2026-11-10 to 2026-11-13 | Install GitHub Copilot CLI | 25.0s | 7.0s | 257% | [#798](https://github.com/githubnext/gh-aw-test/actions/runs/44865750183) | `v1.2.2` / `399a445fe2d8` |
| R5 | 2026-12-01 | Install GitHub Copilot CLI | 19.0s | 7.0s | 171% | [#840](https://github.com/githubnext/gh-aw-test/actions/runs/47273683838) | `v1.4.5` / `a88d510d2bbd` |

### Major step times for job `detection` (`released`, using samples)

![Major step times for detection, released, using samples](steps-detection-released-samples.svg)

#### Candidate regressions (last six weeks)

No candidate regressions in the last six weeks.

### Major step times for job `safe_outputs` (`released`, using samples)

![Major step times for safe_outputs, released, using samples](steps-safe-outputs-released-samples.svg)

#### Candidate regressions (last six weeks)

| Label | Episode | Step | Peak | Prior median | Increase | Run | gh-aw version / commit |
|---|---|---|---:|---:|---:|---|---|
| R1 | 2026-11-10 | Setup Scripts | 23.0s | 4.0s | 475% | [#831](https://github.com/githubnext/gh-aw-test/actions/runs/46810070767) | `v1.2.2` / `399a445fe2d8` |

### Major step times for job `conclusion` (`released`, using samples)

![Major step times for conclusion, released, using samples](steps-conclusion-released-samples.svg)

#### Candidate regressions (last six weeks)

No candidate regressions in the last six weeks.

## Method

Each section fixes both independent dimensions: gh-aw source (`main` or combined stable/pre-release `released`) and execution mode (`inference` or `samples`). Only overall-successful `workflow_dispatch` runs with a successful `agent` job are included. Candidate regression baselines use up to ten preceding observations from the same section and step; displayed regression episodes are limited to the six weeks before report generation. A step is graphed when it has a sustained cost, recent slowdown, or recent regression. Runs with missing compiler metadata remain in CSV/JSON but are excluded from graphs.

**Workflow complete** is measured from workflow start to the last job with steps to finish. Synthetic check runs and later updates to run metadata do not count.

For inference runs, `Execute GitHub Copilot CLI` is additionally split using timestamped runtime markers: **AWF startup** is step start to the AWF agent-container entrypoint, **harness startup** is that entrypoint to the first Copilot process start, and **Copilot process** is the first process start through the final process close (including retries and retry delays). Cleanup after process close remains visible only in the full step duration, while unavailable markers produce no phase value.
