# Episode 3: Dynamic Range Coverage: Objective Evaluation

Robustness and Resilience Aware SLAM: a six-episode series on Islam A. Ali's PhD thesis, Towards a Robustness/Resilience-Aware SLAM (University of Alberta, 2024). Hosts Za3bola and Alex are AI hosts.

## Transcript

**Alex:** Welcome back to Robustness and Resilience Aware SLAM. Episode two measured the operating conditions hiding inside famous datasets, and found them uneven and redundant. Today, episode three, we ask what to do about the redundancy. This is dynamic range coverage, and objective evaluation, the second requirement in Islam A. Ali's thesis.

**Za3bola:** Let us restate the problem plainly. Sequence selection for evaluation is usually qualitative. We run the standard sequences because they are standard. We add a new dataset because it is new. Nobody asks, what conditions does this test set actually cover, what does it cover twice, and what does it never touch? Meanwhile evaluation is expensive. Running a full pool, tuning against it, reporting on it, takes time and compute, and if most sequences repeat the same conditions, we are paying full price for a fraction of the information.

**Alex:** And worse, we might be confident for the wrong reason. Sixty one sequences sounds thorough. But if they cluster in one corner of condition space, thoroughness is an illusion.

**Za3bola:** Exactly. So the goal in this chapter is precise. Find the smallest, or cheapest, subset of sequences with the same dynamic range coverage as the full pool. Or, flipped around, find a subset whose coverage matches a deployment objective, the conditions you actually expect to meet. Evaluation chosen against an objective. Hence, objective evaluation.

**Alex:** Define dynamic range coverage for a listener who joined at this episode.

**Za3bola:** Take a characterization metric from episode two, say blur, or brightness, or angular velocity. Across all sequences, that metric spans a range, from its minimum to its maximum, divided into intervals. A subset covers the metric if its sequences collectively exercise that same range. Full coverage means the subset touches every part of the range the full pool touches. The question is how few sequences you need to do that.

**Alex:** And the method is dynamic programming. Why not just pick sequences greedily, adding whichever helps most?

**Za3bola:** Greedy is one of the baselines, along with sequential selection, random selection, and brute force. The thesis uses tabulation based dynamic programming over the characterization intervals, with two objectives. Least sequences, minimize the count. And least cost, where cost is measurements per unit of coverage, because sequences have different lengths and running them is not free. Then a multi objective extension, handling many metrics at once, using adaptive state quantization, refining the granularity until the problem becomes solvable, and state aggregation, summarizing coverage as an average percentage, to keep the computation polynomial instead of explosive.

**Alex:** That sounds like a lot of machinery. Is the payoff worth it? Give me the headline numbers.

**Za3bola:** Here they are, averaged over the metrics in each family, for one hundred percent coverage of the sixty one sequence pool. For general metrics, the dynamic programming subset needs two point six sequences. For inertial metrics, one point five eight sequences. For visual metrics, two point seven eight sequences. Now compare the sequential baseline, adding sequences in order until covered. General, forty four point five sequences. Inertial, eighteen point five four. Visual, forty two point one four. Out of sixty one.

**Alex:** Wait. Two or three sequences cover the same dynamic range as forty odd sequences chosen naively?

**Za3bola:** That is what the numbers say, averaged per metric group. And in sample terms, the reductions run from ninety three point four percent to ninety eight point three percent. Concrete examples help. One sequence covers the range of R G B samples. Two sequences cover blur percentage, which matches the preview from episode two, where two T U M V I sequences matched all sixty one on blur. Four sequences cover the spatial distribution of O R B features. The pool is enormous, and its condition coverage is concentrated in a handful of sequences, if you choose them on purpose.

**Alex:** I can hear the objection forming. Coverage of a metric range is not the same as evaluation value. If I throw away ninety five percent of my test set, surely my conclusions about which algorithm is better will change.

**Za3bola:** That is exactly the right objection, and the thesis tests it directly, which is why I trust this chapter. Take T U M V I. Reduce it from twenty eight sequences to twenty four, using all metrics, a fifteen percent cut. Then compare the A T E statistics for O R B slam three and V I N S Mono on the reduced set against the full set. They are essentially identical. The mean for one system moves from five point five six to five point nine four. For the other, from twenty three point two nine to twenty three point four five. The conclusions survive.

**Alex:** And a deeper cut?

**Za3bola:** Using inertial metrics only, nineteen sequences, a thirty percent reduction, the statistics are almost the same again. And there is a distributional check I particularly like. Compare the A T E distribution from the dynamic programming subset against the full set distribution, using Wasserstein distance, a measure of how far apart two distributions are. Then compare random subsets of the same size. The chosen subset sits about forty six percent closer to the full distribution than random subsets do, forty five point five and forty six point seven percent for the two systems, with statistical significance over two thousand iterations. Selection on coverage is not a trick. It preserves what evaluation is for.

**Alex:** Let me also ask about the multi objective case, because nobody evaluates on one metric.

**Za3bola:** Right, and there the dynamic programming approach beats greedy selection on both subset size and cost, across all metric groups, all objective counts tested, and both goals, least sequences and least cost. Greedy is simpler, and its complexity is attractive, but it leaves coverage on the table. Brute force is optimal and completely impractical, exponential in the number of sequences. Dynamic programming is the middle path, polynomial time, linear memory in the state size, and sub optimal in a controlled way, which brings us to limitations in a moment.

**Alex:** There is also a case study with illumination that I want on the record.

**Za3bola:** Yes. Direct SLAM methods are sensitive to illumination, and the literature had manually selected five T U M R G B D sequences to test that. Manual, expert, qualitative selection. The dynamic programming method needs two sequences for illumination coverage, and one sequence for illumination change. Expert intuition was not wrong about which conditions matter. It was just wasteful, because nobody had measured the overlap.

**Alex:** Flip it around now. The deployment objective version. I think that is where this becomes more than a cost saving.

**Za3bola:** Agreed. Cost saving is nice. The deeper use is gap finding. Characterize your deployment conditions. Define the coverage objective from them. Then ask, does my evaluation set cover that objective? Where it does not, you have found, in advance, the conditions under which your accuracy claim is unsupported. That is objective evaluation incorporating deployment conditions, requirement two from episode one. It turns, we tested a lot, into, we tested these conditions, and here is the map of what remains untested.

**Alex:** Let me push on one more intuition. Some listeners will feel that running fewer sequences must mean knowing less. How do you answer that feeling?

**Za3bola:** By separating volume from information. A sequence that repeats conditions you have already covered adds runtime, storage, and reporting burden, but very little knowledge. A sequence that reaches a new corner of condition space adds knowledge out of proportion to its length. Once conditions are measured, that distinction stops being a feeling and becomes arithmetic. You can point at the interval nobody covers, and at the ten sequences covering the same interval, and decide with evidence instead of habit.

**Alex:** Now the boundaries of this part of the work.

**Za3bola:** Three, stated in the thesis. First, quantization. To make the multi objective problem solvable, the state space is quantized, and the granularity of that quantization affects the answer. Second, state aggregation. Summarizing coverage as an average percentage makes the problem tractable but sub optimal, and the distance from the true optimum is not quantified. There can be state replacement collisions and local minima. So the subsets are very good, demonstrably better than the baselines, but not certified optimal. Third, and most subtle, the method assumes only the objective metrics vary. Variability in non objective metrics, and how that variability correlates with performance, is ignored. Choose your objectives badly, and you will cover the wrong thing beautifully.

**Alex:** That last one deserves emphasis. Optimization amplifies your choices, including your mistakes.

**Za3bola:** It does. Coverage is always coverage of measured conditions. An unmeasured condition, the ambush from episode two, is invisible to the optimizer too. This chapter makes evaluation efficient and objective relative to a characterization. It does not make the characterization complete. Those are different claims, and the thesis keeps them separate.

**Alex:** Practical takeaway for a team lead listening?

**Za3bola:** Audit your regression suite the way you would audit a budget. Characterize every sequence you run. Find the redundancy. Find the gaps against deployment. You may discover you can cut most of the suite and keep the conclusions, or, more valuably, that the suite you trusted never covered the conditions your customers actually create. Either discovery pays for the analysis. This work was published at I E E E I R C in twenty twenty three.

**Alex:** So, characterization tells us the conditions, and coverage optimization tells us how to test them without waste or illusion. But both still assume we can run the system and measure error. What about a new environment, with no ground truth, where the question is simply, will it work here?

**Za3bola:** That is episode four, prediction. Can the characterization of the input alone predict the trajectory error, with no ground truth at all? The answer is yes, startlingly well, inside the conditions the predictor has seen. And a clear boundary when conditions shift. Join us next time.
