# Episode 5: The Watchdog: Detecting Silent Failure

Robustness and Resilience Aware SLAM: a six-episode series on Islam A. Ali's PhD thesis, Towards a Robustness/Resilience-Aware SLAM (University of Alberta, 2024). Hosts Za3bola and Alex are AI hosts.

## Transcript

**Alex:** Welcome back to Robustness and Resilience Aware SLAM. Characterization, objective evaluation, and prediction all happen before or around deployment. Today, episode five, we go online. The system is running, conditions have pushed it outside its nominal region, and something has to notice. This is fault detection, requirement four in Islam A. Ali's thesis.

**Za3bola:** And we start with a silent failure, because silent failure is the villain of this chapter. Run O R B slam three, monocular, on KITTI sequence zero two. The error grows to roughly seventy metres. Seventy. Not a crash, not a lost tracking message, not a recovery attempt. The system keeps producing poses, confidently, while drifting away from reality, and its built in fault handling never engages. If a robot trusted that trajectory, it would act on a fiction.

**Alex:** Define fault, then, because clearly fault does not mean the program stopped.

**Za3bola:** In this thesis, a fault is performance degradation beyond a defined boundary. Not merely no output. That definition matters enormously. Built in detectors in SLAM systems are usually heuristics aimed at catastrophic loss. Tracking lost, too few matched points, a sudden pose jump. Those catch the coroner cases from episode one. They miss the slow, silent degradation, which is arguably the dangerous case, because downstream systems keep consuming the output.

**Alex:** Why not just tighten the internal heuristics, then? Watch the estimator's own signals more carefully?

**Za3bola:** Two reasons. First, the heuristics are threshold sensitive and, as we will see, they accept degradation while the system tracks many points or moves little. The signals they watch are not the quantity you care about, which is pose accuracy. Second, tightly coupled systems have a structural problem. When inertial biases are estimated inside the same optimization that produces the trajectory, a degrading estimate can corrupt the bias estimate, which further corrupts the trajectory. A negative feedback loop. The system grades its own homework, and the grading rubric drifts with the answers.

**Alex:** So the proposal is a watchdog that does not share the estimator's fate. Decoupled.

**Za3bola:** Decoupled, and algorithm agnostic. The idea is almost cheeky in its simplicity. A calibrated I M U, integrated over a short window, gives you an independent estimate of motion. It drifts over long horizons, everyone knows that. But over a short buffered window, the last twenty or so keyframe poses, a well calibrated inertial stream can be remarkably accurate. So compare the two streams. The visual inertial SLAM trajectory, and the inertial only trajectory, over that short window. If they disagree beyond a defined bound, something is wrong, and since the inertial stream is the independent witness, the suspicion falls on SLAM.

**Alex:** The catch is in the words, well calibrated. Consumer I M U data is messy. Gyroscope and accelerometer errors, scale issues. Raw integration would be a witness nobody trusts.

**Za3bola:** Which is why the first component is Sequential DUET, a modification of a deep learning I M U calibration method called DUET. The original trains gyroscope and accelerometer networks jointly. Islam's version trains them sequentially. First the gyroscope network, with an orientation loss. Then the corrected gyroscope output, together with the raw accelerometer data, feeds the accelerometer network, trained with a position loss. The networks learn error corrections and a scale multiplier per axis. This sequential design follows advice from the original DUET authors themselves, in their own issue discussions, which is a nice example of building on a method the way its creators suggest when the joint version struggles.

**Alex:** Then the kinematic model and the comparison.

**Za3bola:** Integrate the calibrated gyroscope and accelerometer, gravity compensated, into poses over the short window. Resample those inertial poses to the SLAM timestamps. Align the two sub trajectories using Horn's method. Then compute four fault indicators, translational and rotational A P E, and translational and rotational A T E, between the inertial stream and the SLAM stream. If an indicator exceeds an application set bound, declare a fault. No ground truth. No model of the SLAM algorithm's internals. Retrofittable onto an existing system, which matters for anyone who cannot rewrite their estimator.

**Alex:** Results. First, does Sequential DUET actually calibrate?

**Za3bola:** On EuRoC, the machine hall sequences, the improvements in relative translation error are large. M H zero one, from zero point nine one five metres down to zero point one nine two, an eighty six percent reduction. M H zero three, from zero point seven one five to zero point two one eight, ninety six percent. M H zero five, from zero point eight zero nine to zero point one eight one, ninety six percent again. Other sequences improve too, though a couple, V two zero two and V two zero three, show near zero or negative change. The results include the exceptions.

**Alex:** And T U M V I, where gains were small or negative?

**Za3bola:** Small, sometimes negative, one room sequence at minus sixteen percent. And the explanation is instructive. T U M V I is pre calibrated by its authors. The calibration headroom was already taken before Islam's method arrived. A calibration method cannot remove error that is not there, and can only add noise. That is not a failure of the idea. It is a reminder that headroom depends on the data, which is, of course, the thesis of the whole series. Characterize before you conclude.

**Alex:** Second result. Is the short window inertial stream actually accurate enough to serve as the reference?

**Za3bola:** On translational error, yes. Over the last twenty poses, the inertial stream beats the visual inertial SLAM stream against ground truth on translational A P E and A T E. Rotational errors are closer between the two. The practical consequence is clear. Translation indicators are the reliable fault signals. Weight them higher. Rotation indicators carry information, but they are the weaker witnesses, and the thesis says so.

**Alex:** And detection accuracy itself?

**Za3bola:** High, across trajectory sizes and thresholds, with bootstrap confidence intervals over one thousand iterations. The relationship with threshold is U shaped, which is intuitive once stated. Set the threshold too low and everything is a fault, including healthy operation. In the middle, you are conservative and miss minor faults, false negatives. Set it high and you confidently catch large faults, the seventy metre drifts, while letting small degradation pass. Larger buffers help the translation indicators, because alignment has more context. They help rotation indicators much less.

**Alex:** Now the baselines, the built in heuristics, because that comparison is the sales pitch and the warning in one.

**Za3bola:** O R B slam three's matched points heuristic, declaring loss below fifteen matched points, and V I N S Mono's pose jump heuristic, both accept degradation in exactly the dangerous regime. A system can track many points and still be wrong. A system can move little and still be wrong. Both heuristics are highly threshold sensitive. The proposed indicators are the only ones with consistent accuracy across settings. Your built in detector, in other words, catches no output failures. Silent degradation walks past it.

**Alex:** Loop closure. A listener is thinking, loop closure will fix drift eventually.

**Za3bola:** Eventually is doing heavy lifting. Loop closure cannot be assumed. It depends on revisiting places, recognizing them, and correcting before the bad trajectory causes harm. A watchdog that notices now, independent of place recognition, covers the gap. Detection also triggers whatever response the application defines. Slow down. Stop. Re localize. Ask for help. The thesis builds the noticing, and leaves the response to the system designer, which brings us to the boundaries of this part of the work.

**Alex:** Walk us through them.

**Za3bola:** Threshold sensitivity, first. The bound is application set, and the trade off between false negatives on minor errors and false positives is real. There is no universal threshold, and pretending otherwise would betray the thesis. Second, detection only. No correction, no recovery mechanism is built or evaluated here. Resilience, by episode one's definition, requires converging back, and this chapter delivers the detect half. That scope is part of the design. Third, the calibration needs I M U training data. Fourth, and deepest, the core assumption. The method assumes the calibrated inertial stream is more accurate than visual inertial SLAM over the short term. As SLAM systems improve, that assumption may fail, and it needs automatic validation rather than faith. Horn versus Umeyama alignment is untested, and I M U saturation effects are unexamined.

**Alex:** That assumption point feels like the most important sentence in the episode. The watchdog itself needs watching.

**Za3bola:** It does, and Islam says so. Every watchdog rests on an assumption about its witness. The contribution is making the assumption explicit, measurable, and testable, instead of burying it inside a heuristic nobody examines. That is the pattern of the whole thesis. Define the boundary, measure against it, state where the argument breaks.

**Alex:** One more angle before the takeaway. Why does decoupling matter beyond this specific method? Plenty of systems add monitors.

**Za3bola:** Because a monitor that shares the estimator's state, assumptions, and failure modes will tend to fail at the same moment, for the same reason. Independence is the whole value of a witness. The inertial stream does not care whether the camera is staring at a blank wall or a crowd. It has its own error sources, which calibration reduces and the short window contains. When two independent routes to the same quantity disagree, you have learned something real, even before you know which one is wrong. That principle generalizes far beyond SLAM, to any perception stack that currently trusts a single pipeline's self assessment.

**Alex:** Takeaway. Silent drift is the failure mode that matters. A decoupled, calibrated inertial watchdog, comparing short window trajectories, catches degradation that matched point and pose jump heuristics accept. Translation indicators are the trustworthy signal. And detection is one half of resilience.

**Za3bola:** Next episode, the finale. We put all four pieces together, characterization, objective evaluation, prediction, and detection, and ask what a robustness and resilience aware system actually looks like, what it means in production, and what question remains open for everyone deploying perception today.
