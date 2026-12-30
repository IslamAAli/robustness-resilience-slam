# Episode 4: Predicting SLAM Error from Input Characterization

Robustness and Resilience Aware SLAM: a six-episode series on Islam A. Ali's PhD thesis, Towards a Robustness/Resilience-Aware SLAM (University of Alberta, 2024). Hosts Za3bola and Alex are AI hosts.

## Transcript

**Alex:** Welcome back. We have characterized operating conditions, and we have learned to evaluate against them objectively. Today, episode four, the boldest claim in the thesis. Can we predict SLAM error from the input alone, before ground truth exists? This is performance prediction, requirement three in Islam A. Ali's work on robustness and resilience aware SLAM.

**Za3bola:** And let us be clear about why anyone would want this. Ground truth is a laboratory luxury. In deployment, a robot in a warehouse, a device in a building, a vehicle on a new route, there is no motion capture system whispering the true trajectory. The suitability question is, given these conditions, what error should I expect, and is that good enough? If characterization from episode two really captures the conditions that drive error, then a model should be able to read the characterization and forecast the error. That is predictability as integrity. The system, or its operators, can assess themselves.

**Alex:** How was it set up? Because the details decide whether the headline number means anything.

**Za3bola:** The system under test is O R B slam three. Trajectories are sliced into sub trajectories, multiplying the number of examples. Each sub trajectory is characterized with the seventy three metric framework from episode two, producing a matrix, metrics by time. Then comes a step that sounds technical and matters a lot. One dimensional global pooling. Each metric row is summarized into features, twelve pooling functions were studied, and global average pooling won. Highly correlated features are dropped. Then a random forest regressor learns to predict two targets. A T E, absolute trajectory error, the overall trajectory level error. And A P E, absolute pose error, the finer, pose by pose error.

**Alex:** Why random forest, and not a deep network, which is what listeners will expect?

**Za3bola:** Because it won the comparison that was run. Dummy, linear, decision tree, AdaBoost, gradient boosting, and random forest were compared, with randomized hyperparameter search, and a seventy thirty train test split. The forest was best. That is also, we will note later, a limitation. Deep networks against this descriptor remain unexplored. But there is something satisfying about an ensemble of trees reading hand crafted condition metrics and forecasting error. The signal is in the characterization, not in architectural fireworks.

**Alex:** Scope of the experiments?

**Za3bola:** Ten test cases. Three datasets, KITTI, EuRoC, and T U M V I, crossed with sensor modes, mono, stereo, mono inertial, and stereo inertial, where each dataset supports them. Sub trajectory counts range from about one thousand one hundred to over twenty three thousand per test case. So this is not a toy fit on fifty examples.

**Alex:** Headline numbers, please.

**Za3bola:** Mean accuracy for A T E prediction is ninety three point one percent. In plain terms, the average prediction error is about seven percent of the actual error, and in seven of the ten test cases it is under five percent. For A P E, mean accuracy is eighty point four five percent, average error about nineteen percent of actual, under fourteen percent in seven of ten test cases.

**Alex:** Why is trajectory error easier to predict than pose error?

**Za3bola:** Because A T E is a smoothed signal. It summarizes the whole trajectory, so local fluctuations average out. A P E varies pose by pose, and that variation is inherently harder to forecast from pooled condition features. The gap between ninety three and eighty percent is not a flaw in the method. It is information about the targets.

**Alex:** Now the comparison I find most persuasive. The naive baseline. If I watch the first part of a trajectory and see the error so far, surely that tells me the final error?

**Za3bola:** Intuitively, yes. Empirically, no, and the demolition is thorough. Use the observed error at twenty percent of the trajectory to predict final A T E, and you get a mean R squared of zero point six eight, with a mean absolute percentage error, M A P E, of zero point two five. The random forest, on the same data budget, reading characterization instead, reaches R squared of zero point nine seven four, M A P E of zero point zero five five. For A P E it is starker. At forty percent of the trajectory, the early error baseline gives R squared of negative one point nine zero. Negative. Worse than predicting the mean. Its M A P E is zero point eight four. The forest reaches R squared of zero point seven nine four, M A P E of zero point two zero five.

**Alex:** Early error does not predict final error. Characterization does. That sentence deserves to be on a wall somewhere.

**Za3bola:** It is the empirical heart of the thesis, I think. Error is not a personality trait of a run that reveals itself early and persists. Error is a response to conditions, and conditions change along the trajectory. Measure the conditions and you can forecast the response. Watch only the error and you are reading yesterday's weather.

**Alex:** Next result, limited data, because ground truth, where it exists at all, is expensive.

**Za3bola:** Train on only twenty percent of the data, and A T E prediction R squared drops by just six point five one percent on average, with M A P E worsening by four point seven percent. A P E needs about forty percent of the training data for comparable stability. Think about what that enables. A small ground truth sample, carefully characterized, can calibrate an error predictor for a much larger deployment. You do not need to instrument the whole world. You need a representative slice, and episode three tells you how to choose slices that cover conditions rather than repeat them.

**Alex:** This chapter won an award, I believe.

**Za3bola:** It did. The work was published at C R V in twenty twenty four and received the Best Paper in Robotics award. I mention that not as decoration, but because peer recognition matters when a claim sounds too good. Ninety three percent prediction accuracy invites scepticism. It survived review, and it was singled out.

**Alex:** Now the other half of the result. Out of distribution.

**Za3bola:** Here it is, unsoftened. Train the predictor on one test case and apply it to another, a different dataset or mode, and performance degrades hugely. Dataset shift is real, and the thesis quantifies it using Sinkhorn distances between test cases, a measure of how far apart their characterization distributions sit. Some pairs are near, KITTI mono and KITTI stereo at a distance of zero point eight two. Others are far, distances up to about thirty, with T U M V I far from EuRoC and KITTI. Where the distance is large, prediction collapses. The supervised model is in distribution only.

**Alex:** Some researchers would bury that. Why is it actually the thesis proving itself?

**Za3bola:** Because it is the whole argument in one result. Prediction works where training conditions cover deployment conditions. It fails where they do not. That is exactly what robustness, defined in episode one, predicts. Guaranteed performance inside defined conditions, no guarantee outside them. The Sinkhorn distance even gives you a gauge. Measure how far your deployment characterization sits from your training characterization, and you have an explicit confidence signal. Far away means, do not trust the forecast, go and collect covering data. A predictor that knows when not to speak is worth more than one that always answers.

**Alex:** Let me make sure listeners see the deployment shape of this. Walk me through a suitability judgement, step by step.

**Za3bola:** You characterize the new environment's data, the lighting, the motion, the texture, the timing, all seventy three metrics. You check its distance from the conditions your predictor was trained on. If it sits inside coverage, you run the predictor and get an expected trajectory error, with a known typical accuracy. Then a human, or a system policy, decides whether that expected error is acceptable for the task. A mapping job and a safety critical navigation job will draw that line in different places, and they should. The predictor does not make the decision. It makes the decision informed, which is the service the thesis designed it to provide.

**Alex:** And the boundaries of this part of the work.

**Za3bola:** Supervised, and in distribution only, as we just said. A T E is a coarse target. One dimensional pooling loses information, compressing a time varying condition profile into summary features, and the temporal structure of conditions, a dark stretch followed by fast rotation, may matter in ways pooling erases. The hand crafted descriptor may be insufficient, and deep learned descriptors are proposed future work. And random forest versus deep networks is unexplored, so we do not know the ceiling of this approach, only that the floor is already high.

**Alex:** Semi supervised or self supervised learning for the out of distribution problem?

**Za3bola:** Named as future work, along with data augmentation, embedding the predictor inside the SLAM pipeline, and measuring the impact on end performance. Notice the discipline. The thesis does not claim the fix. It maps the boundary of the claim, which is the entire ethos of the series.

**Alex:** Practical takeaway?

**Za3bola:** If you deploy perception, build the predictor and the distance gauge together. Characterize deployment data. Predict expected error where coverage exists. Where the Sinkhorn distance says you are outside coverage, treat that as a finding, not an inconvenience. That is a suitability judgement with evidence behind it, instead of a benchmark number and a prayer.

**Alex:** So we can characterize, evaluate objectively, and predict, inside defined conditions. But the world will still, eventually, push a running system outside those conditions. Something has to notice, online, while it happens.

**Za3bola:** Episode five, the watchdog. A system drifting about seventy metres in silence, and a decoupled watchdog that catches what built in detectors miss. Detection is not recovery, and we will say so plainly. Join us next time.
