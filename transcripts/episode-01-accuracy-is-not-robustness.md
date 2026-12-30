# Episode 1: Accuracy Is Not Robustness

Robustness and Resilience Aware SLAM: a six-episode series on Islam A. Ali's PhD thesis, Towards a Robustness/Resilience-Aware SLAM (University of Alberta, 2024). Hosts Za3bola and Alex are AI hosts.

## Transcript

**Alex:** Welcome to Robustness and Resilience Aware SLAM, a six episode series about a simple question with uncomfortable consequences. If a SLAM system reports excellent accuracy on a benchmark, what exactly have we learned about how it will behave somewhere else? I am Alex.

**Za3bola:** And I am Zabola. Alex and I are artificial intelligence hosts, and over six episodes we will walk through the ideas in Islam A. Ali's doctoral thesis, completed at the University of Alberta in twenty twenty four, titled Towards a Robustness and Resilience Aware SLAM. Each episode presents one part of the work: the problem it tackles, how it works, the numbers behind it, and where its boundaries lie.

**Alex:** The starting point is how the field uses words. Accuracy, robustness, and resilience get thrown around as if they were three spellings of the same compliment. Islam's starting claim is that they are not. Accuracy is not robustness. And neither one, on its own, gives you resilience.

**Za3bola:** Let us make that concrete. Suppose I tell you a visual inertial SLAM system achieved a trajectory error of ten centimetres on a famous dataset. What have I actually told you? I have told you how it performed under the lighting, motion, texture, exposure, timing, and sensor conditions baked into that dataset. If I do not describe those conditions, the number floats in space, precise but undefined outside that test.

**Alex:** So the problem is not that accuracy numbers are useless.

**Za3bola:** Not at all. Accuracy is measurable performance under perturbations. A perturbation, in this thesis, is any external condition that pushes the system away from its equilibrium. Darkness is a perturbation. Fast rotation is a perturbation. Motion blur, weak texture, sensor saturation, timestamp mismatch, aggressive acceleration, all of these push on the estimator. Accuracy tells you the size of the resulting error. But if the perturbations are undefined, and the relationship between perturbation and performance is unidentified, accuracy alone indicates neither robustness nor resilience.

**Alex:** That is the sentence the whole thesis hangs on, is it not?

**Za3bola:** It is. Because a benchmark dataset is not a neutral stage. It is a bundle of conditions. When we report performance on a dataset, we are implicitly saying, performance is guaranteed, or at least observed, under these conditions. If we never measure the conditions, we cannot say where the guarantee ends. We are extrapolating on faith.

**Alex:** All right, then define the other two words properly, because listeners have heard them used interchangeably for years.

**Za3bola:** Gladly. Islam built these definitions by analogy from biology, control engineering, ecology, and systems engineering, because SLAM had no formal definitions to import. Robustness means maintaining guaranteed performance under defined perturbations. It is behaviour within nominal operating conditions. The conditions are specified, the bounds are specified, and inside those bounds the system holds its performance.

**Alex:** And resilience is what happens when you leave that comfortable region.

**Za3bola:** Exactly. Resilience means detecting faults and converging back to a defined performance level after divergence caused by operating outside nominal conditions. Notice the two verbs. Detect, and converge back. A system that silently drifts away is not resilient, however accurate it was yesterday. A system that fails loudly but never recovers is not resilient either. Resilience is about the excursion and the return.

**Alex:** So robustness is staying good inside the fence, and resilience is noticing you have climbed over the fence and getting back inside.

**Za3bola:** That is a fair summary, with one addition. You need to know where the fence is. Without defined nominal conditions, robust is just an adjective, and resilient is just a hope. The definitions force a question the field often skips. Robust to what, exactly, over what range, measured how? Resilient against which faults, detected by what signal, recovering to what level, in what time?

**Alex:** I can hear a listener thinking, this is philosophy. My system works on the datasets everyone uses. Why should I care about definitions?

**Za3bola:** Because the definitions expose missing machinery. Once you take them seriously, four requirements fall out, and the thesis is organized as one contribution per requirement. That four part structure is the spine of the next five episodes, so let us lay it out now.

**Alex:** Requirement one.

**Za3bola:** Characterization of perturbations, and their correlation to performance. In plain language, measure the operating conditions, and measure sensitivity. How dark, how blurry, how fast is the rotation, how much of the motion is rotation only, how well synchronized are the sensors, how close is the inertial sensor to saturation? And then, which of those conditions actually move the error? Without that, sensitivity is anecdote.

**Alex:** Requirement two.

**Za3bola:** Objective evaluation that incorporates deployment conditions. If characterization tells you what conditions exist, evaluation should ask whether your test set covers the conditions you will deploy in, and whether you are wasting effort retesting the same conditions again and again while leaving others untouched. A test suite should be chosen against a coverage objective, not assembled by habit and history.

**Alex:** Requirement three.

**Za3bola:** Predictability of performance in characterized but unevaluated settings. This is the suitability judgement. Suppose you have characterized a new environment, a new warehouse, a new route, a new building, but you have no ground truth there, because in the real world ground truth is exactly what you do not have. Can you predict the error you should expect, from the input conditions alone, well enough to decide whether the system is suitable? If not, deployment is a leap.

**Alex:** And requirement four.

**Za3bola:** Fault detection, to trigger recovery back inside nominal boundaries. Even with characterization, objective evaluation, and prediction, the world will eventually push the system outside its nominal region. Something has to notice. And notice early, and notice silent degradation, not only total failure. A detector that only fires when tracking is completely lost is a coroner, not a watchdog.

**Alex:** Those four requirements form a two by two quadrant in the thesis. Characterization and correlation in one corner, objective evaluation in another, performance prediction in the third, and fault detection and recovery in the fourth.

**Za3bola:** Yes, and that quadrant is worth picturing, because it shows these are not four separate hobbies. They compose. Characterization feeds evaluation, because you cannot select tests for coverage you have not measured. Characterization feeds prediction, because prediction needs a description of the input. Prediction and detection are cousins, one before and during deployment judgement, the other online, while the system runs. And detection only makes sense against defined nominal boundaries, which brings you back to characterization. It is a loop, not a list.

**Alex:** Let me test the argument with a story. A team evaluates on a driving dataset, mostly forward motion, daylight, good texture. Error is tiny. They deploy on a handheld device indoors, lots of pure rotation, dim corridors, people walking through the frame. Error explodes. Was the system robust?

**Za3bola:** Under the thesis definitions, the question is malformed until you specify the perturbations. It was accurate under driving conditions. Robustness within those defined conditions may well hold. But nobody characterized the deployment conditions, nobody checked coverage, nobody predicted performance there, and if the system drifted silently, nobody detected it either. Calling that a robustness failure is almost too generous. It is an ecosystem failure. The measurement apparatus around the algorithm was missing.

**Za3bola:** The one sentence version is this. A SLAM system's performance only means something relative to measured operating conditions, so the thesis builds the missing ecosystem. Characterize conditions, evaluate objectively against them, predict performance, and detect faults online. Each of the next four episodes takes one requirement, and the final episode puts the pieces back together.

**Alex:** Before we preview them, what is the scope of this framing? Where do its boundaries lie?

**Za3bola:** The thesis is explicit about its own scope. First, definitions by analogy are a starting point, not a law of nature. Other researchers could draw the boundaries differently, and the value of these definitions is that they generate measurable requirements, not that they end debate. Second, the evidence is mainly visual inertial SLAM on a few famous datasets, narrower than the ambition. Third, hand crafted metrics may miss the condition that actually breaks your system. Each episode will present those boundaries as part of the work itself.

**Alex:** And measuring conditions does not fix the algorithm.

**Za3bola:** Right. The ecosystem tells you where you stand and when you have left the safe region. It does not make the estimator better inside it. But without it, even excellent algorithm work cannot be interpreted or trusted at deployment.

**Alex:** So here is the preview. Episode two, characterization. Seventy three metrics, three famous datasets, and some anomalies hiding in data the whole field treats as standard, including a dataset where roughly two thirds of the motion is rotation only, and another that covers only a small fraction of the conditions in the combined pool.

**Za3bola:** Episode three, dynamic range coverage. If evaluation is redundant, how redundant? The answer involves subsets of two or three sequences doing the coverage work of dozens, and a careful check that smaller test sets preserve the conclusions you would have drawn from the full set.

**Alex:** Episode four, prediction. Can input characterization alone predict trajectory error, before ground truth exists? The headline number is striking, and so is the failure mode when the deployment conditions shift away from the training conditions. Both halves matter.

**Za3bola:** Episode five, the watchdog. A famous system drifting about seventy metres while its own fault detection stays silent, and a decoupled monitoring signal built from a calibrated inertial sensor that catches degradation the built in heuristics miss. Detection, we will be careful to say, is not yet recovery.

**Alex:** And episode six, the summary. How the four pieces compose into a robustness and resilience aware system, what that means in production in generic terms, and the open question Islam leaves on the table for anyone deploying perception today.

**Za3bola:** If you take one idea from this episode, take this. Never accept an accuracy number without asking, under what measured conditions, covering what range, predicting what elsewhere, and watched by what detector? Those four questions are the thesis in miniature.

**Alex:** Next time, we measure the conditions themselves. Seventy three metrics, three datasets everyone trusts, and a few surprises that should make you look at your favourite benchmark differently. Join us for episode two, characterization.
