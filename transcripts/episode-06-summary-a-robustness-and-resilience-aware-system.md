# Episode 6: Summary: A Robustness and Resilience Aware System

Robustness and Resilience Aware SLAM: a six-episode series on Islam A. Ali's PhD thesis, Towards a Robustness/Resilience-Aware SLAM (University of Alberta, 2024). Hosts Za3bola and Alex are AI hosts.

## Transcript

**Alex:** Welcome to the final episode of Robustness and Resilience Aware SLAM. Over five episodes we have walked through Islam A. Ali's doctoral thesis piece by piece. Today we put the pieces together, and ask the only question that ultimately matters. What does all of this mean for a system that has to work, in the world, on a Tuesday, when nobody is watching the benchmark?

**Za3bola:** Let us start where episode one started, because the definitions earned their keep. Accuracy is measurable performance under perturbations. Robustness is maintaining guaranteed performance under defined perturbations, inside nominal operating conditions. Resilience is detecting faults and converging back to a defined performance level after operating outside those conditions. Accuracy is not robustness. That was the claim. The four contributions are what happens when you refuse to let the claim stay philosophical.

**Alex:** Piece one, characterize.

**Za3bola:** Seventy three metrics across general, inertial, and visual families, applied to KITTI, EuRoC, and T U M V I. The findings still startle me. KITTI covers seventeen point two percent of the general dynamic range of the three dataset pool. T U M V I motion is sixty five point seven one percent rotation only, against zero percent in KITTI, and roughly a third of its images are under exposed. Timestamp mismatch hides in a standard dataset. A state of the art system needed histogram equalization bolted on for darkness nobody had measured. Characterization turns the test itself into an object of study. Without it, every accuracy number is a claim with its conditions redacted.

**Alex:** Piece two, evaluate objectively.

**Za3bola:** Dynamic range coverage optimization. Subsets of about two point six, one point five eight, and two point seven eight sequences per metric family preserve one hundred percent coverage, where sequential selection needs forty four point five, eighteen point five four, and forty two point one four of sixty one sequences. Sample reductions of ninety three to ninety eight percent. And the crucial validation, cutting T U M V I from twenty eight sequences to twenty four leaves the error statistics and conclusions essentially unchanged, while the chosen subsets sit about forty six percent closer to the full distribution than random ones. Evaluation stops being a ritual and becomes a coverage argument, including coverage of the deployment conditions you actually face.

**Alex:** Piece three, predict.

**Za3bola:** Ensemble regression from characterization alone. Ninety three point one percent mean accuracy predicting trajectory error, eighty point four five percent for pose error. Random forest R squared of zero point nine seven four against an early error baseline at zero point six eight, and that baseline collapses to negative one point nine zero for pose error. Twenty percent of the training data costs only about six point five one percent of R squared. And the boundary of the method, out of distribution prediction degrades hugely, with Sinkhorn distance measuring exactly how far outside coverage you have strayed. Best Paper in Robotics at C R V in twenty twenty four, and the failure mode reported as prominently as the success. That combination is the scientific character of the thesis in miniature.

**Alex:** Piece four, detect.

**Za3bola:** The watchdog. O R B slam three drifting roughly seventy metres on KITTI sequence zero two while its own detection stays silent. Sequential DUET calibration cutting relative translation error by eighty six to ninety six percent on the EuRoC machine hall sequences, with small or negative gains on pre calibrated T U M V I, reported plainly. A decoupled inertial watchdog, short window trajectory comparison, translation indicators as the reliable signal, catching degradation that matched point and pose jump heuristics accept. Detection only, no recovery, threshold sensitive, resting on an explicit assumption that itself needs validation. Half of resilience, delivered and labelled as half.

**Alex:** Now the composition question, which is the real subject of this episode. Why is this one thesis and not four papers stapled together?

**Za3bola:** Because each piece supplies what the next one needs. Characterization defines the nominal conditions, without which robustness is undefined. Coverage optimization uses characterization to choose tests that actually span those conditions, and to expose the gaps between testing and deployment. Prediction uses characterization as its input, and its out of distribution collapse is measured in characterization space, so the same descriptor that enables the forecast also gauges its trustworthiness. Detection guards the boundary that characterization defined, online, when the world pushes past it. Remove any piece and the others weaken. Prediction without characterization has no input. Detection without defined boundaries has no threshold with meaning. Evaluation without coverage is volume masquerading as rigour.

**Alex:** So a robustness and resilience aware system is not a single algorithm. It is a loop.

**Za3bola:** A loop with four stations. Characterize the conditions you will face and the conditions you have tested. Evaluate objectively against coverage, not habit. Predict performance where coverage exists, and refuse, explicitly, where it does not. Detect excursions online with an independent witness, and feed what you learn back into characterization, because every fault is new information about where your nominal region really ends. Robustness lives in the first three stations, performance guaranteed inside defined conditions. Resilience begins at the fourth, noticing the excursion, and completes only when recovery brings the system back. The thesis builds the loop and is candid that the recovery arc is future work.

**Alex:** Production meaning, in generic terms. No specific company, no specific product. What changes for a team shipping perception?

**Za3bola:** Several habits change. Benchmark claims get audited. When a vendor, a paper, or your own team reports accuracy, the first questions become, under what measured conditions, covering what range, compared with our deployment conditions? Test suites get pruned and, more importantly, get gap maps. Regression testing stops re proving the easy corner and starts probing the uncovered one. Deployment gets a suitability judgement, predicted error with a coverage gauge, instead of a leap of faith dressed as a launch. And runtime gets a watchdog that does not share the estimator's failure modes, so silent degradation becomes an alarm instead of an incident report written weeks later.

**Alex:** There is a cost argument too, is there not? Characterization and coverage sound like overhead until you price the alternative.

**Za3bola:** The alternative is field failure, which is the most expensive test environment ever devised. Against that, measuring your data, selecting tests by coverage, training a predictor on a small ground truth slice, and running an independent watchdog are cheap. Episode three alone suggests most evaluation compute is redundancy. Redirect a fraction of that compute into characterization, and you know more, not less, about your system.

**Alex:** And the boundaries of the whole framework, at thesis scale.

**Za3bola:** The evidence base is visual inertial, three main datasets, hand crafted metrics. LiDAR characterization does not exist in this work. Prediction is supervised and in distribution. Detection does not recover. Quantization and aggregation in the coverage optimization are sub optimal by an unquantified margin. The inertial superiority assumption under the watchdog needs automatic validation as SLAM improves. And the definitions themselves, built by analogy, are a productive starting point, not a settled standard. A listener who adopts this framework should adopt that discipline too. State your conditions, state your coverage, state your boundaries, state what you have not built.

**Alex:** Future work, briefly, because the thesis maps it and it reads like a research programme.

**Za3bola:** More datasets aggregated, dataset novelty measured directly, deep learned descriptors against hand crafted ones, LiDAR and R G B D characterization added. Non objective metric variability folded into evaluation. Semi supervised and self supervised prediction, augmentation for the out of distribution problem, the predictor embedded in the pipeline. The watchdog assumption validated automatically, detection wired to correction and tolerance inside the pipeline, saturation effects examined. Each item is a door the four requirements open. That is what a framework does. It generates better questions than the ones it answered.

**Alex:** Which brings us to the open question, the one Islam leaves for anyone deploying perception today. Zabola, pose it as it deserves.

**Za3bola:** What would you want characterized about your deployment data, before trusting your stack there? Not after the incident. Before. Which conditions, measured how, covering what range, with what predicted error, watched by what detector? If you cannot answer, your robustness claim is an adjective. If you can, it is an engineering argument. That question is the thesis, compressed into something you can ask in a design review on Monday.

**Alex:** For listeners who came for one practical habit, it is that question, asked early, while the answers can still change the design, the test plan, and the launch decision, rather than after the field has answered it for you.

**Alex:** And perhaps that is the right note to end on. This series began with a complaint about words, accuracy, robustness, resilience, used interchangeably. It ends with machinery. Seventy three metrics. Coverage subsets of two or three sequences doing the work of dozens. Error predicted at ninety three percent accuracy, with a clear boundary outside coverage. A watchdog for silent drift. Four requirements, four contributions, one loop.

**Za3bola:** To close where we began: Alex and I are artificial intelligence hosts, and this series has presented the ideas in Islam A. Ali's University of Alberta doctoral thesis, Towards a Robustness and Resilience Aware SLAM, and its publications. The thesis and papers are linked with this episode for anyone who wants to go deeper into the work itself.

**Alex:** If this series changed how you read a benchmark table, it did its job. Accuracy is not robustness. Measure the conditions. Cover them on purpose. Predict where you can, and say so where you cannot. Watch for the silent failure. Thank you for listening to Robustness and Resilience Aware SLAM.

**Za3bola:** Take care, and characterize your deployment data. Goodbye.
