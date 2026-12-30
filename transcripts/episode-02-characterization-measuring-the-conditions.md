# Episode 2: Characterization: Measuring the Conditions

Robustness and Resilience Aware SLAM: a six-episode series on Islam A. Ali's PhD thesis, Towards a Robustness/Resilience-Aware SLAM (University of Alberta, 2024). Hosts Za3bola and Alex are AI hosts.

## Transcript

**Alex:** Welcome back. Last episode, we argued that accuracy only means something relative to measured operating conditions. Today we measure the conditions. This is episode two, characterization, the first of the four requirements in Islam A. Ali's thesis on robustness and resilience aware SLAM.

**Za3bola:** And characterization starts with an embarrassment. For years, dataset comparison in SLAM was largely qualitative. This dataset is indoor. That one is driving. This one is hard. Hard how? Dark, blurry, fast, textureless, badly synchronized? Those are different failure pressures, and a system can be strong against one and fragile against another. If we do not separate them, we cannot explain performance, and we certainly cannot predict it.

**Alex:** So the question Islam posed was, can current datasets even test robustness and resilience, and give us confidence outside the tested range?

**Za3bola:** Exactly. And to answer it, he built a generic, extensible characterization framework for visual inertial datasets, with seventy three metrics. Not seventy three ways of saying the same thing. Three families. General metrics, inertial metrics, and visual metrics, computed at the level of the sample, the sequence, and the whole dataset.

**Alex:** Walk me through the families, slowly, because the list itself is the argument.

**Za3bola:** General metrics cover size, duration, sampling time, and cross sensor timestamp mismatch. That last one sounds boring until it corrupts your fusion. Inertial metrics cover jerk, snap, angular acceleration and angular jerk, sensor saturation, meaning how much of the sensor's dynamic range is actually exercised or crossed, and the fraction of motion that is rotation only. Visual metrics are the largest family. Brightness and its derivative, exposure, including exposure zones, several kinds of contrast, blur measured through Laplacian variance, detectable features from detectors such as SIFT, ORB, and FAST, both their count and their spatial distribution, stereo disparity, and image similarity.

**Alex:** That is a portrait of the data, not a score for an algorithm.

**Za3bola:** Precisely. Characterization describes the test, before any algorithm runs on it. Then an analysis layer asks about diversity, using statistics, Shannon entropy, and the Simpson Diversity Index, and about correlation, asking which characterization metrics move together with algorithm trajectory error, the A T E.

**Alex:** Which datasets went under the microscope?

**Za3bola:** Three de facto standards. KITTI Odometry, the driving dataset. EuRoC M A V, the indoor drone dataset. And T U M V I, the handheld visual inertial dataset. Sixty one sequences combined. If these three cannot test robustness and resilience, that is a finding about the field's habits, not just about three folders of data.

**Alex:** Start with coverage, because that number from the preview stuck with me.

**Za3bola:** Coverage asks, of the dynamic range present in the combined pool of all three datasets, how much does each dataset exercise on its own? T U M V I leads on general metrics, covering eighty four point two percent of the pool's general dynamic range, and eighty three percent of the visual range. EuRoC leads on inertial coverage, at eighty one point nine percent. And KITTI, the dataset generations of papers have reported on, covers only seventeen point two percent of the general dynamic range, zero percent of the inertial range, because it is fundamentally a driving, largely visual benchmark, and sixty point nine percent of the visual range.

**Alex:** Seventeen point two percent. So a brilliant KITTI result certifies performance inside a fairly narrow slice of conditions.

**Za3bola:** That is what the numbers show. It does not make KITTI a bad dataset. It makes KITTI-only claims incomplete. If your deployment involves handheld rotation, dim rooms, or aggressive inertial motion, KITTI coverage simply does not reach there, and no amount of accuracy inside the slice changes that. Diversity measures tell the same story. On general metrics, the Simpson Diversity Index puts T U M V I at zero point nine six against KITTI at zero point five nine. One dataset samples conditions broadly. The other samples a corridor, literally and statistically.

**Alex:** Now the motion finding, which I think is the most quotable result in this chapter.

**Za3bola:** Rotation only motion. In T U M V I, sixty five point seven one percent of the motion is rotation only. In EuRoC, seven point four two percent. In KITTI, zero percent. Sit with that. A car does not rotate in place. A person holding a device, looking around a room, does it constantly. Pure rotation is brutal for visual inertial estimation, because translation, which gives you parallax and scale cues, disappears. So a system tuned and validated where rotation only motion never occurs is being sent, untested, into the regime where a handheld user lives two thirds of the time.

**Alex:** That reframes a lot of, quote, unexpected, deployment failures as unmeasured condition changes.

**Za3bola:** It does. And characterization also found anomalies hiding inside these standard datasets, which is my favourite part, because it shows the framework earning its keep before any algorithm enters the room. First, timestamp mismatch in T U M V I, a data integrity issue between sensors that are supposed to be synchronized. Fusion assumes timing. If the timestamps are off, you are fusing the present with the recent past and calling the result estimation error.

**Alex:** Second anomaly, exposure.

**Za3bola:** Over exposed and under exposed images, localized in EuRoC and T U M V I. In T U M V I, roughly thirty four percent of images are under exposed. A third of the dataset is darker than it should be. And here is the detail that makes it real. The authors of O R B slam three, one of the most successful SLAM systems ever built, had to bolt on histogram equalization to cope with T U M V I darkness. That is an anomaly that was not considered in their design process, discovered the hard way, and patched. Characterization would have flagged it up front, in numbers, before design decisions hardened around an invisible condition.

**Alex:** I love that example because it is not about a weak algorithm. It is about strong engineers being ambushed by unmeasured data.

**Za3bola:** Exactly. Nobody was careless. The measurement layer was missing. And once you have it, other things become visible. Blur, for instance. Two T U M V I sequences, sequences seven and sixteen, match the blur score coverage of all sixty one sequences combined. That is a redundancy preview, and it sets up episode three. If two sequences cover what sixty one cover, on that metric, then our evaluation habit of running everything, always, is buying far less information than we think.

**Alex:** Before redundancy, the correlation question. Do these seventy three metrics actually relate to performance, or are they just an elaborate description?

**Za3bola:** They relate. Across roughly twenty algorithm and mode combinations, mono, stereo, mono inertial, stereo inertial variants, there exist characterization metrics highly correlated with A T E. The thesis is careful here, and we should be too. It establishes existence, not a universal ranked list of the five metrics that matter for everyone. Sensitivity is algorithm and mode dependent. The claim is that the descriptor is suitable, that conditions and error move together strongly enough to build on. Episode four is the proof by construction, where these metrics are used to predict error outright.

**Alex:** Let me ask the sceptical listener's question. Seventy three hand crafted metrics. Did Islam just choose seventy three things he could compute, and call it characterization?

**Za3bola:** That is the right challenge, and the thesis names it as a boundary of the approach. Hand crafted metrics may not sufficiently describe the data. The defence is not, trust the list. The defence is a test. If the descriptor were empty, it could not predict error in episode four. But completeness is unproven. A condition nobody thought to measure can still ambush you, exactly as darkness ambushed a state of the art system. Learned descriptors are an obvious future direction, and Islam names them as such.

**Alex:** And the other boundaries of this part of the work.

**Za3bola:** The framework, as built and validated in the thesis, is visual inertial only. No LiDAR characterization. That matters, because plenty of production systems lean on LiDAR, and this work does not claim to describe their conditions. And only three datasets were characterized. Sixty one sequences is enough to expose the problem, but coverage percentages are relative to that pool. Add more datasets and the pool itself grows, which is precisely the point. Coverage is always coverage of something defined, never coverage of the world in the abstract.

**Alex:** So if I am a practitioner listening, what do I do Monday morning?

**Za3bola:** Characterize your own deployment data before you trust a benchmark number. Measure exposure, blur, rotation only fraction, timestamp alignment, saturation, feature distribution. Compare your conditions against the conditions your validation actually covered. Where your data sits outside the tested range, you do not have a robustness claim. You have a research question. That single habit, measuring the test as carefully as the system, is the contribution of this chapter, published at I R O S in twenty twenty two.

**Alex:** One sentence for the practitioner who only hears this episode. Measure the test before you believe the score, because the conditions are half the result, and they are the half most papers leave blank.

**Alex:** Takeaway, then. Benchmarks are bundles of conditions. KITTI covers seventeen point two percent of the general dynamic range in this three dataset pool. T U M V I is sixty five point seven one percent rotation only motion and about a third under exposed. Those are not footnotes. Those are the meaning of every accuracy number reported on them.

**Za3bola:** And if evaluation data is that uneven, and that redundant, maybe we do not need to run all of it to learn what it teaches. Next episode, dynamic range coverage optimization, where subsets of two or three sequences do the work of dozens, and we check, carefully, whether the conclusions survive the cut.
