# Submission

## 1. Fight card

The card below is the scored config (`PRESET=medium`, `ROWS=50`, seed 275659). Every team request was served locally, there were no failed requests, the stock sha256 is the official `13571dac3037`, and the answer-key check is clean. The `fight-card.md` in the repo root is a later run of the same `team.yml` on 2026-11-29, which scored +44.5 points (89.1% vs 44.6%). The gap between the two runs is the run to run spread of the local models.

A second seed holds. An earlier run of the same two stages scored 98.9% against stock at 68.9% (+30.0 points). That run was on a seed I did not choose. The only change since then is a shorter reply format for the dedupe stage, described below.

# Fight card: Otari Fight Night

**ledger** beat the stock team by **+46.7 points**: net repair 90.2% vs 43.5% on 50 rows (58 messy, 92 problems), preset `medium`. Generated 2026-11-27T14:54:15+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Linux 7.0.0-44-generic (x86_64)
- CPU: AMD RYZEN AI MAX+ 395 w/ Radeon 8060S
- RAM: 123 GB
- GPU: none detected
- Ollama 0.40.17, Otari 0.54.0 at http://localhost:8091

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:7b` |
| Net repair | 43.5% | **90.2%** (+46.7) |
| Problems fixed | 46 / 92 | 86 / 92 |
| Clean cells broken | 6 | 3 |
| Cells exactly right (reference) | 79.2% | 96.4% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 11 | 4 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 46 | 2 |
| Request seconds (including failures) | 84.0 | 98.8 |
| Requests | 12 | 13 |
| Model weights loaded | 1.93 GB | 4.68 GB |
| Net repair per GB | 22.5 | 19.3 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 88.2%, vendor 20.0%, amount 100.0%, category 28.6%, note 40.0%

Repair rate per column, yours: date 82.4%, vendor 100.0%, amount 100.0%, category 100.0%, note 80.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 13 |
| Errors | 0 | 0 |
| Prompt tokens | 17566 | 23625 |
| Completion tokens | 6793 | 4120 |
| Avg gateway latency (ms) | 6994 | 7590 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| dedupe | qwen2.5:7b | 1 | 58 | 20.8 | 4 | 0 |
| clean | qwen2.5:7b | 12 | 58 | 78.1 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| dedupe | 3478 | 791 | 15.4% | 21.0% | ollama: 1 |
| clean | 20147 | 3329 | 84.6% | 79.0% | ollama: 12 |

Most request time: **clean** (79.0%). Most tokens: **clean** (84.6%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c, `qwen2.5:7b` 845dbda0ea48
- Otari reached Ollama at `http://host.docker.internal:11435`
- Prompt bytes: stock 1746, yours 3418
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=275659 PRESET=medium ROWS=50 make fight`. Messy file sha256 `868884674a6e`. Team file sha256 `47021cfff5fb`, stock `13571dac3037`.

## 2. Team

`team.yml` has two stages and one model, `qwen2.5:7b`.

**dedupe** (`vote`, column `drop`, batch 60) sees every row in one request and writes nothing but `drop`. It flags every row with an empty id, and every copy of an id that appears more than once. The referee then keeps exactly one copy of each id. A `vote` stage writes only its one column, so this stage cannot break a scored cell.

I split it out because of how the referee merges a reply. When two copies of an id land in the same batch, both take the first answer that carries that id. So a cleaner told to "drop the second copy" loses that flag. Copies in different batches never see each other at all. A duplicate that survives costs its id every repair. One wide pass that sees all the ids fixes both problems.

The first version of this stage echoed every field of every row and took 91 s, close to the 120 s timeout. Asking for only `id` and `drop` brought it to 21 s with the same result.

**clean** (`map`, batch 5, `prompts/ledger.md`) repairs the fields from lookup tables taken from the public generator:
- the vendor list, grouped by category, so one table fixes vendor case, spacing and swapped letters and fills a blank or wrong category
- the date formats, described as patterns
- the amount formats

My early prompts had concrete examples such as 03/14/2026 -> 2026-03-14, and the 3B model wrote 2026-03-14 onto unrelated rows. Describing the formats as patterns, with no sample values, was the fix. The prompt also says never to invent a note, after a list of allowed notes made the model fill empty ones.

**Which stage made the difference.** I removed or swapped one thing at a time and reran on the same seed (275659):

| Team | Net repair | Duplicates kept |
|---|---|---|
| dedupe + clean on qwen2.5:7b (submitted) | 90.2% | 0 |
| clean only on qwen2.5:7b | 83.7% | 3 |
| dedupe + clean on qwen2.5:3b | 28.3% | 1 |

The model size carries most of the gain and the dedupe stage adds about 6.5 points on top. Before choosing, I raced five small models on the clean stage over three seeds in my own harness. Only qwen2.5:7b beat stock clearly. qwen2.5:3b, phi4-mini, gemma3:4b and llama3.2:3b all did not.

What lost: splitting the job into one locked stage per column (a single-voter `vote` for date, amount and note) scored 42% in that harness, worse than stock. Each narrow prompt invited its own mistakes and copied its own examples.

**Pound for pound.** The team loads 4.68 GB against stock's 1.93 GB, so net repair per GB is 19.3 against 22.5. It fits well inside 16 GB and made 13 requests in about 99 s of request time against stock's 84 s. I chose repair over weight, because every 3B variant I tried lost to stock.

## 3. Feedback (the friction log)

**Where did setup or the fight slow you down or break?**

Two things cost me the most time. The first was the CPU. My system Ollama ran on the CPU, and every stock request died at exactly 120.1 seconds, which is the referee's 120 second timeout. The card counted them as failed requests, but nothing said Ollama was on the CPU. I fixed it by running a second Ollama on the iGPU (`OLLAMA_VULKAN=1`), bound to the docker bridge so the gateway container could reach it through `host.docker.internal`.

The second was noise. Stock is not deterministic on a fixed seed, because the referee samples at temperature 0.1. Seed 275659 gave stock 43.5%, 52.2% and 51.1% on three runs, so one run carries about 9 points of noise. I had to rerun before I trusted any change.

Smaller ones: port 8000 was already taken on my machine. The fix is documented, but `make fight` does not check the port first. And the way the referee merges a batch reply took me a while to find. Every copy of an id in a batch gets the first answer for that id, so a prompt that says "drop the second copy" can never work inside one batch. That is why my team has a separate dedupe stage. It would help to say this in the team docs.

**What did you look for in Otari (dashboard, logs, config) and not find?**

Which device served each request. The card says "GPU: none detected" even though the iGPU served every request, and I only knew because I had started that Ollama myself with Vulkan turned on.

Per-request latency next to the failed requests. With it, a timeout would look different from a slow model at a glance.

**Would you put Otari in front of your own local models after this? Why or why not?**

Yes, for local models I want to measure. The local-only rule was enforced and visible per request, the gateway's usage numbers matched the referee's counts, and cost showed $0.00, so I could trust what it reported. What would make it an easy yes is showing which device served each request, because on a machine with a CPU, an iGPU and an NPU that is the first thing I check.

## 4. Video

[Demo video, 2 minutes 22 seconds](https://github.com/manderson240/otari-fight-night/releases/download/demo-video/otari-demo.mp4) (also on the [release page](https://github.com/manderson240/otari-fight-night/releases/tag/demo-video), and in this repo as `docs/otari-demo.mp4`).

The screen is a real terminal recording of `make fight`, `team.yml` and the fight card, made with vhs. The fight segment is sped up and says so on screen. The narration is a local text to speech voice (kokoro, served by Lemonade on this machine), not a recording of my own voice.
