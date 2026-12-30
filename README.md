# Towards Robustness/Resilience-Aware SLAM

A six-episode podcast and interactive demo series by **Islam A. Ali**, built from his PhD thesis of the same name (University of Alberta, 2024).

**Accuracy is not robustness.** A SLAM result only means something relative to the operating conditions it was measured under. The series walks the thesis that builds the missing ecosystem: characterize the conditions, evaluate objectively against them, predict the error, and detect faults online.

Hosted by Za3bola and Alex, two disclosed AI voices. Za3bola is Egyptian slang, roughly "the playful troublemaker". The research, numbers, and opinions are Islam's.

## Episodes

1. **Accuracy Is Not Robustness**: the definitions, the 2x2 quadrant, and four requirements. Demo (simulation): push operating conditions past the nominal boundary; trajectory divergence, detection, and recovery.
2. **Measure the Conditions: 73 Metrics**: characterizing KITTI, EuRoC, and TUM-VI. Demo (simulation): sequences in rotation-vs-texture metric space; toggle datasets, move a deployment point in or out of the coverage hull.
3. **Same Coverage, Far Fewer Sequences**: dynamic-programming subset selection. Demo (simulation): greedy vs sequential subset selection over 61 simulated sequences; coverage saturates in a handful of greedy picks.
4. **Predict the Error Before Ground Truth**: ATE prediction at R-squared 0.974 in distribution, honest collapse out of distribution. Demo (simulation): predicted-vs-actual ATE scatter for 80 synthetic sequences; drag distribution shift and watch R-squared collapse live.
5. **The Watchdog: Catching Silent Drift**: a decoupled calibrated-IMU fault detector. Demo (simulation): drifting SLAM trajectory vs calibrated-IMU reference, residual threshold trade-off anchored at the 70 m silent drift.
6. **Four Pieces, One Ecosystem**: how the pieces compose. Demo (simulation): configure a deployment scenario, read coverage gap and predicted error, remove pipeline pieces and watch failures return.

Deep links: `#ep1` to `#ep6`.

## Subscribe

RSS feed (copy into any podcast app):

https://muse.ai/podcasts/feed/1308274695708315/4eb8d363-e086-446f-b98f-2466239c6413

- Apple Podcasts: podcast://muse.ai/podcasts/feed/1308274695708315/4eb8d363-e086-446f-b98f-2466239c6413
- Overcast: overcast://x-callback-url/add?url=https%3A%2F%2Fmuse.ai%2Fpodcasts%2Ffeed%2F1308274695708315%2F4eb8d363-e086-446f-b98f-2466239c6413
- Pocket Casts: pktc://subscribe/muse.ai/podcasts/feed/1308274695708315/4eb8d363-e086-446f-b98f-2466239c6413

Apple Podcasts: copy the RSS link, then Library > ... > Add a Show by URL and paste.

## Links

- Thesis: https://doi.org/10.7939/r3-gpga-qx45
- Episode 2 paper (IROS 2022): https://arxiv.org/abs/2202.11312
- Episode 2 code: https://github.com/IslamAAli/SLAM-DSChar
- Episode 3 paper (thesis Chapter 4, IEEE IRC 2023): https://arxiv.org/abs/2209.06316
- Episode 4 paper (CRV 2024, Best Paper in Robotics): https://arxiv.org/abs/2303.00616
- Episode 5: thesis Chapter 6, via the DOI above.

## Number labels

Measured thesis numbers are labelled measured and appear as anchors. Every demo is a labelled simulation of the mechanism (trajectory divergence, metric-space hulls, subset selection, prediction under shift, watchdog residual, deployment scenario) with its formula in the episode notes; simulated readouts are computed live and are not thesis measurements. Each episode presents the scope and boundaries of that part of the work.

## Repo layout

- `index.html`: the whole site, self-contained (fonts from Google Fonts, no build step).
- `assets/cover.svg`: cover art. Episode audio goes in `assets/ep1.mp3` to `assets/ep6.mp3` (added separately; durations on the page are "9-10 min" placeholders to update once audio lands).
- `transcripts/`: episode transcripts (added separately).
- `.nojekyll`: serve files as-is on GitHub Pages.

## How to publish

1. Add `assets/ep1.mp3` to `assets/ep6.mp3` and the transcript files, then update the placeholder durations in `index.html` (search for `9-10 min`).
2. Push this folder to a GitHub repo.
3. In the repo, enable GitHub Pages from the branch root (Settings, Pages, Deploy from a branch).
4. Verify the live page the way a visitor uses it: each `#epN` link loads the right episode, audio plays, and every demo slider moves its readouts.
