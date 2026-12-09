<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

RoboColosseum: Evaluating Physical Intelligence at Scale In-The-Wild

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

General-purpose robot policies must work across robots, tasks, and environments, yet the variation that makes physical trials informative also makes them difficult to reproduce. We introduce RoboColosseum, a distributed evaluation framework that combines unified policy serving and standardized protocols across a network of locally operated robots in diverse environments. Our initial study evaluates five vision-language-action (VLA) policies and three frontier AI agents across four embodiments (SO-101, Franka, Bimanual-YAM, and G1 Humanoid). The Open Track compares models without task-specific adaptation in blinded, pairwise trials under matched local conditions. The Fine-tune Track measures how well VLA policies adapt to 20 tasks across all four embodiments when each policy receives the same 100 demonstrations per task. Across 5,699 pairwise Open Track comparisons at 124 sites, frontier agents rival specialized VLA policies, while all systems struggle to complete open-world tasks reliably. After fine-tuning, GR00T N1.7 leads on SO-101 and pi0.5 leads on Franka and Bimanual-YAM.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Policy rankings show weak agreement across embodiment-specific task suites (Kendall W = 0.24). Open Track rankings poorly predict relative performance after fine-tuning, with substantial rank reversals on all three embodiments shared between tracks. Measuring partial progress reveals differences that task success alone misses. On the G1 Humanoid, no policy completes any of the five tasks, yet average progress ranges from 13.3% to 23.2% across policies. Open Track rankings stabilize as trials accumulate, and active matchmaking achieves comparable ranking agreement with substantially fewer physical trials than uniform sampling. These results show how distributed physical evaluation can reveal where robot policies generalize, how well they adapt to new tasks, and how far they progress on tasks they fail to complete.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

> You don't know what you don't know.\Recent advances in robot learning are shifting the field from policies tailored to individual tasks and platforms toward general-purpose models trained across diverse tasks, environments, and embodiments. Although compelling demonstrations from leading robotics companies highlight the potential of these models, establishing their reliability under real-world deployment conditions remains a fundamental challenge. In language and vision, large-scale benchmarks incorporating human preferences on real-world tasks have helped drive progress by providing a shared basis for assessing model capabilities relevant to end users. Robot policies, by contrast, operate through closed-loop interactions with the physical world, where each action shapes the conditions for what follows. Evaluating them reliably is therefore difficult, especially at scale and in the varied, uncontrolled settings of the real world. Measuring progress requires understanding what robots can consistently accomplish across these conditions.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Such assessments are difficult to standardize because outcomes depend jointly on the policy, robot setup, initial conditions, and surrounding environment. Even nominally identical tasks can differ in object placement, camera configuration, lighting, and physical properties, making it difficult to attribute performance differences to policy capability. Physical evaluation must therefore reconcile two requirements: sufficient control to support meaningful comparisons and sufficient environmental diversity to assess robustness beyond a particular setup. Simulation supports scalable evaluation through repeatable resets and controlled variation in tasks and environments. However, differences in sensing, calibration, dynamics, and visual appearance can limit how well simulated performance predicts real-world outcomes, making physical validation essential. Achieving comparable scale with physical robots requires substantial labor for setup, resets, hardware maintenance, and trial execution. Consequently, real-world studies often rely on relatively few rollouts, leaving performance estimates sensitive to trial selection and experimental variability.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Distributing evaluation across sites broadens environmental coverage, but efforts that depend on students and volunteers are difficult to sustain and scale. Running physical trials requires continued staffing, equipment maintenance, and coordination across sites, often alongside competing research commitments. Sustained evaluation therefore requires dedicated operators and shared physical infrastructure, supported by protocols for repeating trials, matching local conditions, and verifying whether measured performance can be reproduced.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

We introduce RoboColosseum, a distributed, multi-embodiment benchmark for evaluating general-purpose robot policies in the wild. It connects geographically distributed sites through unified evaluation and policy-serving infrastructure, with standardized hardware configurations, task definitions, and evaluation protocols. The benchmark initially supports four embodiments Bimanual-YAM, SO-101, Franka, and Unitree G1 and evaluates eight foundation models: five vision-language-action (VLA) policies and three frontier LLMs.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

Two complementary tracks assess adaptation and generalization. The Fine-tune Track measures performance on predefined semantic tasks after adaptation using a fixed budget of task-specific demonstrations. The Open Track evaluates zero-shot generalization across diverse real-world tasks and environments without task-specific adaptation. Together, they enable systematic assessment of physical intelligence across heterogeneous embodiments. With a growing fleet of over 100 robots across the United States, United Kingdom, Singapore, Malaysia, and China, operated by full-time evaluators, RoboColosseum aims to make real-world evaluation scalable and sustainable. This shared infrastructure provides a lens into the capabilities and limitations of robot foundation models, enabling the research community to investigate fundamental scientific questions through systematic physical trials. To broaden access, we pledge 10,000 hours of free evaluation to academic labs and partners.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

Our initial study includes 5,699 Open Track pairwise comparisons across 124 sites and Fine-tune Track evaluations on 20 tasks across four embodiments. Frontier AI agents achieve manipulation performance competitive with specialized VLA policies, while reliable task completion remains challenging as task difficulty increases. With the same 100-demonstration adaptation budget, policies exhibit strongly task- and embodiment-dependent performance, with weak agreement in rankings across embodiments ($W=0.24$) and substantial rank reversals between the Open and Fine-tune Tracks. Finally, leaderboard stability improves with evaluation scale, while active matchmaking reaches approximately 90% agreement with the full-data ranking after 400--500 evaluations, compared with roughly 1,000 under uniform sampling. These findings demonstrate the importance of evaluating physical intelligence across diverse tasks, embodiments, and environments, while showing that large-scale real-world evaluation can be made statistically reliable and sample-efficient.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Simulated and Real-World Benchmarking", "weight": 1.0} -->

Real-world robot benchmarks aim to make physical policy evaluation more reproducible despite variation in hardware, calibration, object placement, and scene reset. These factors can substantially affect measured performance, motivating standardized hardware, task definitions, initial conditions, and success criteria. Early benchmarks such as FurnitureBench improve comparability by prescribing a common robot platform, workspace, objects, and task protocols, while SceneReplica further studies reproducibility by reconstructing physical scenes using reference images and calibrated setups. Remote testbeds such as TOTO and the Real Robot Challenge instead centralize physical hardware and allow researchers to submit policies for evaluation on a shared robot platform, reducing variation caused by independently constructed setups.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Simulated and Real-World Benchmarking", "weight": 1.0} -->

More recent benchmarks extend these ideas toward broader policy and embodiment coverage. RoboDojo evaluates 18 real-world tasks across three bimanual robot platforms using standardized workspaces, reset procedures, and sub-step scoring, while VLA-REPLICA provides a low-cost SO-101 setup designed to be reconstructed at different locations. RoboColosseum builds on this line of work while targeting broader physical coverage across multiple embodiments and sites under shared evaluation protocols.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Generalist Robot Policies", "weight": 1.0} -->

Generalist robot policies seek to transfer learned skills across tasks, environments, and embodiments. RT-X models demonstrate that pooling demonstrations from different robots can improve performance through transfer across platforms. Octo provides a pretrained policy that can be adapted to new observation and action spaces. Vision-language-action models such as OpenVLA combine pretrained vision-language representations with robot demonstrations to predict actions from visual observations and language instructions, while supporting fine-tuning on demonstrations from a target setting.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Generalist Robot Policies", "weight": 1.0} -->

Recent models extend these capabilities through diverse training data and different approaches to action generation. $\pi_{0.5}$ combines data from multiple robots with web data and semantic supervision to support manipulation in previously unseen homes. GR00T combines vision-language processing with a dedicated action-generation module, while MolmoAct2 connects a backbone trained for embodied reasoning to a continuous-action expert. These models provide different approaches to combining semantic knowledge with physical control.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Generalist Robot Policies", "weight": 1.0} -->

General-purpose language models can also guide robot behavior through skill selection or program generation. SayCan selects learned robot skills using both language-model predictions and estimates of execution success, while Code as Policies generates programs that process perception outputs and call robot control APIs. RoboColosseum compares VLA policies and frontier AI agents across physical environments and embodiments without task-specific adaptation, and separately measures how VLA policies adapt using a common budget of task demonstrations.

<!-- chunk {"id": "body-0015", "role": "body", "section": "Distributed Robotics Evaluation", "weight": 1.0} -->

Distributed evaluation provides an alternative to tightly centralized robot benchmarks by allowing policies to be tested across heterogeneous physical environments while aggregating results into a common comparison. RB2 is an early example, distributing manipulation evaluation across multiple laboratories while controlling task definitions and aggregating site-specific rankings rather than directly comparing raw scores across different physical setups. More recently, RoboArena extends this idea to generalist robot policies through a decentralized evaluation network spanning seven academic institutions. Evaluators freely select tasks and environments, while each local comparison evaluates two anonymously assigned policies back-to-back under matched scene conditions. Across 612 pairwise comparisons, RoboArena showed that rankings derived from distributed evaluations correlate more strongly with an exhaustive oracle ranking than conventional fixed single-site evaluation. However, RoboArena is instantiated on a single DROID/Franka embodiment, and its open-ended decentralized design makes controlled single-factor experiments difficult.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Distributed Robotics Evaluation", "weight": 1.0} -->

Pairwise comparison has also been widely used for arena-style evaluation. Chatbot Arena ranks anonymized models from human pairwise preferences using Bradley--Terry-based estimation, while active-ranking methods show that comparisons can be allocated toward more informative model pairs rather than sampled uniformly. These ideas provide methodological precedent for RoboColosseum's Open Track, where pairwise physical evaluations are aggregated into a global ranking and costly robot trials can be prioritized toward uncertain model pairs.

<!-- chunk {"id": "body-0017", "role": "body", "section": "RoboColosseum Benchmark", "weight": 1.0} -->

We present RoboColosseum, a distributed real-world benchmarking framework for systematically evaluating the generalization and adaptation capabilities of general-purpose robot policies across heterogeneous embodiments. A central contribution is the design of the physical infrastructure and operational protocols required to sustain large-scale, distributed robot evaluation. As illustrated in Figure 1, the framework integrates geographically distributed robot evaluation sites, shared policy-serving infrastructure, and standardized evaluation protocols into a unified benchmarking system. RoboColosseum currently supports four robot embodiments and eight AI systems, comprising five vision-language-action (VLA) policies and three API-accessible AI agents. The benchmark comprises two complementary tracks: an Open Track for evaluation without task-specific adaptation and a Fine-tune Track for evaluation following controlled task-specific adaptation. Together, these tracks assess out-of-the-box capabilities and the ability to acquire new manipulation skills from demonstrations.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Physical Infrastructure and Operational Protocols", "weight": 1.0} -->

RoboColosseum currently supports four robot embodiments spanning diverse costs, morphologies, and control complexities: a low-cost single arm, a bimanual system, a research-grade arm, and a walking humanoid (Table 1). Evaluating the same model families across these embodiments tests whether findings generalize across hardware platforms, a question single-embodiment benchmarks cannot address. To sustain reliable daily evaluation at scale, we establish standardized hardware configurations, setup procedures, and operational protocols across sites.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Embodiments and Compute", "weight": 1.0} -->

RoboColosseum supports SO-101, Bimanual YAM, Franka, and the G1 humanoid, with standardized hardware configurations adapted for deployment in unstructured environments. SO-101 uses a single external camera following common community configurations, while Bimanual YAM adopts the MolmoAct2 setup; both systems are mounted on mobile trolleys. The Franka platform follows the DROID configuration, and G1 is equipped with parallel grippers, all of which are shown in Figure 2 Policy inference runs either locally on a laptop equipped with an RTX 5090 GPU or remotely through a server-hosted endpoint in which both are operating by a remote routing server. We measure inference and communication latency to verify that both configurations support low-latency execution.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Sites and Operation", "weight": 1.0} -->

Academic robot evaluation typically relies on controlled laboratory tasks and environments. RoboColosseum conducts all evaluations at real-world sites, including offices, libraries, parks, dormitories, homes, food courts, and factories. Our evaluation network spans campuses and industry buildings in Singapore, homes in Malaysia, and factories in China, supporting the evaluation of diverse embodiments and deployment conditions. To sustain this effort, we hire up to 30 full-time robot operators execute evaluation protocols, reset task environments, and assess policy rollouts, with staffing expanding alongside evaluation demand. A dedicated data-processing pipeline applies face blurring and identity anonymization to evaluation recordings to protect participant privacy.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Benchmark Design", "weight": 1.0} -->

RoboColosseum is designed to support evaluation in different real-world settings while keeping model comparisons fair. We do not require every site to use the same environment, objects, or background. Instead, the benchmark uses two evaluation tracks with different controls. In the Fine-tune Track, models are evaluated on predefined tasks using a common adaptation and evaluation protocol. In the Open Track, models are tested on diverse tasks and environments, but the two models in each comparison are evaluated under the same local conditions.

<!-- chunk {"id": "body-0022", "role": "body", "section": "Benchmark Design", "weight": 1.0} -->

For each track, we clearly define what is fixed and what can vary. In the Fine-tune Track, models receive the same task-specific demonstration data and are evaluated using the same task definition, success criteria, progress criteria, and evaluation procedure. The training method can differ across models because different policy architectures require different fine-tuning procedures. This follows the controlled benchmark design used in DataComp, where selected factors are fixed so that different submissions can be compared under the same evaluation setting. In the Open Track, models cannot use task-specific adaptation, while the task and environment can vary across evaluations. Within each pairwise comparison, the robot, task instruction, objects, initial setup, and timeout are kept the same.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Fine-tune Track", "weight": 1.0} -->

The Fine-tune Track evaluates how efficiently pretrained policies adapt to new tasks through rapid fine-tuning on task-specific demonstrations. By holding the adaptation data and evaluation protocol fixed, this track compares models' ability to learn from the same demonstrations under consistent conditions, enabling reproducible evaluation and fair comparison.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Tasks", "weight": 1.0} -->

For each embodiment, RoboColosseum maintains an extensible registry of manipulation tasks, of which five per embodiment, 20 in total, are included in the current evaluation (Section 8). Each task is specified by a task card that defines the natural-language instruction, the objects, the initial setup, the success criteria, the timeout, the evaluation site, and a set of task-specific progress criteria. The tasks span pick-and-place, stacking (bowls, cubes, and cups), object reorientation (standing a fallen bottle upright), articulated objects (drawers, a laptop lid, and a microwave door), deformable objects (towels and clothing), liquid pouring, tool use (sweeping with a dustpan and brush), bimanual coordination tasks with the bimanual YAMs, and loco-manipulation with the G1 Humanoid.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Data Collection", "weight": 1.0} -->

For each task, we collect 100 high-quality teleoperated demonstrations using embodiment-specific interfaces: GELLO for Bimanual-YAM, a leader--follower arm setup for SO-101 joint-space control, the DROID Quest teleoperation system for Franka DROID, and a Pico VR headset with an off-the-shelf whole-body controller for the G1 humanoid. Demonstrations are collected at the evaluation site using the same robot and environment to match deployment conditions. All policies are fine-tuned on the same demonstrations, which we publicly release.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Fine-tuning protocol", "weight": 1.0} -->

Each evaluated model is fully fine-tuned from its base pretrained checkpoint using the same 100 demonstrations, which constitute the only embodiment- and task-specific data used during adaptation. Each policy follows its official fine-tuning recipe until convergence, allowing optimization schedules and training durations to vary across architectures. We thus control the adaptation data and evaluation protocol while allowing model-specific training procedures. The full protocol, base checkpoints, and per-model hyperparameters are provided in Section 7. This design complements DataComp: we hold the data fixed and vary the training procedure, rather than the reverse.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Evaluation and metrics", "weight": 1.0} -->

After fine-tuning, each policy is evaluated for $N=25$ trials per task using its original inference implementation. The task goal remains fixed, while object placements and environmental conditions may vary within the task specification. Each task is evaluated using $K$ task-specific progress criteria. For each rollout $n$, let $s_{n}\in\{0,1,\ldots,K\}$ be the number of criteria satisfied; the rollout's normalized progress is the fraction $s_{n}/K$, so each criterion is weighted equally. Criteria need not be satisfied in a fixed order. Success requires satisfying the task's full success requirements. Evaluators may terminate rollouts that risk damage to the robot or scene objects; these rollouts receive $s_{n}=0$ and are counted as failures. For each policy--task pair, the reported progress score (PS) is the mean of this fraction across evaluation trials, and the success rate (SR) separately measures the fraction of trials satisfying the full success requirements: SR measures task completion, while PS captures how much of the task specification a policy satisfies, even when the task is not completed.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Evaluation and metrics", "weight": 1.0} -->

Normalization by $K$ places PS on a common scale across tasks with different numbers of criteria. Per-task results are reported in Table 2 ‣ 4 Experiments ‣ RoboColosseumEvaluating Physical Intelligence at Scale In-The-Wild").

<!-- chunk {"id": "body-0029", "role": "body", "section": "Open Track", "weight": 1.0} -->

The Open Track evaluates models without task-specific adaptation on in-the-wild manipulation tasks proposed by participating evaluation sites.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Evaluation protocol and active matchmaking", "weight": 1.0} -->

In the Open Track, an evaluator defines a feasible task using locally available objects and environments and provides a natural-language instruction. RoboColosseum assigns two eligible models, denoted $A$ and $B$, whose identities remain hidden from the evaluator throughout evaluation. The models are executed consecutively on the same robot and task configuration. The evaluator records a pairwise preference ($A$ wins, $B$ wins, or a tie), task-progress scores, natural-language feedback, and a perceived task difficulty rating from 1 to 10.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Evaluation protocol and active matchmaking", "weight": 1.0} -->

We use active matchmaking to allocate evaluations across model pairs. After collecting initial pairwise comparisons to establish a preliminary ranking, we adopt the active sampling strategy of Chatbot Arena, prioritizing pairs with the largest estimated reduction in uncertainty: where $a$ denotes a candidate model pair, $n_{a}$ is its prior comparison count, and $\hat{\Sigma}_{t,a,a}$ is its estimated variance at iteration $t$. This strategy concentrates evaluations on uncertain or sparsely evaluated pairs while limiting redundant comparisons.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Evaluation Metrics", "weight": 1.0} -->

Open Track evaluations vary substantially in task difficulty, making a raw win rate or task-agnostic pairwise ranking potentially sensitive to which tasks a model happens to encounter. We therefore rank policies using a *Difficulty-Calibrated Rasch* (DCR) model that jointly estimates policy ability and task difficulty from physical success outcomes.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Evaluation Metrics", "weight": 1.0} -->

Let $p$ denote a policy and $t$ an Open Track task. Each policy has a latent ability $\theta_{p}$, and each task has a latent difficulty $\beta_{t}$. The probability that policy $p$ succeeds on task $t$ is modeled using a Rasch/1PL formulation: where $y_{p,t}\in\{0,1\}$ denotes task success and $\sigma(\cdot)$ is the logistic function. Higher $\theta_{p}$ therefore indicates greater policy capability, while higher $\beta_{t}$ indicates a more difficult task.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Evaluation Metrics", "weight": 1.0} -->

Each Open Track task is additionally assigned a human difficulty rating $d_{t}\in\{1,\ldots,10\}$. Because most in-the-wild tasks receive only a small number of physical evaluations, we do not treat this rating as a fixed numerical weight. Rather, we use it as prior information over latent task difficulty, following prior work on incorporating judgmental difficulty estimates into item-response models.

<!-- chunk {"id": "body-0035", "role": "body", "section": "Evaluation Metrics", "weight": 1.0} -->

Let $\mu_{k}$ denote the typical latent difficulty of tasks assigned rating $k$, constrained such that For a task with $d_{t}=k$, we use Physical outcomes can therefore move the inferred difficulty of an individual task away from its human-rated category mean.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Evaluation Metrics", "weight": 1.0} -->

For each matched A/B evaluation, both policies are executed on the same task and their individual success outcomes are retained. Consequently, the model distinguishes cases in which both policies succeed from cases in which both fail: the former provides evidence that the task is easier, while the latter provides evidence that it is harder. Policy abilities, task difficulties, and the human-difficulty calibration parameters are inferred jointly from all Open Track evaluations.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Evaluation Metrics", "weight": 1.0} -->

We rank policies by posterior mean ability, where $\mathcal{D}$ denotes the collected Open Track evaluations. For easier interpretation on the public leaderboard, we report the same learned ability on an Elo-style scale: This transformation is linear and therefore does not change the model ordering, uncertainty, or difficulty-aware estimation. We refer to $R_{p}$ as the *DCR Rating (Elo scale)*; it should not be interpreted as an Elo rating obtained through sequential Elo updates.

<!-- chunk {"id": "body-0038", "role": "body", "section": "Evaluation Metrics", "weight": 1.0} -->

For ranking robustness analysis, we additionally compare DCR against the Bradley--Terry--Davidson (BTD) model, which aggregates pairwise win/loss/tie outcomes without explicitly modeling task difficulty.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Experiments", "weight": 1.0} -->

We conducted in-the-wild evaluations with RoboColosseum over a duration of 41 days, from 17 September 2026 to 28 October 2026. We evaluated eight models across the Fine-Tune and Open Tracks: five vision-language-action (VLA) models and three frontier models. Using these results, we investigate the following research questions: RQ1: Open-world capabilities. What capabilities and failure modes do general-purpose robot models exhibit across diverse real-world tasks and environments?

<!-- chunk {"id": "body-0040", "role": "body", "section": "Experiments", "weight": 1.0} -->

RQ2: Task adaptation. How effectively do pretrained robot policies adapt to unseen manipulation tasks given a fixed budget of task-specific demonstrations?

<!-- chunk {"id": "body-0041", "role": "body", "section": "Experiments", "weight": 1.0} -->

RQ3: Performance consistency. How consistent are model rankings across evaluation tracks and robot embodiments?

<!-- chunk {"id": "body-0042", "role": "body", "section": "Experiments", "weight": 1.0} -->

RQ4: Evaluation reliability and efficiency. How reliably can distributed pairwise evaluations estimate model rankings, and how much can active matchmaking reduce the number of physical trials required?

<!-- chunk {"id": "body-0043", "role": "body", "section": "Experiments", "weight": 1.0} -->

RQ5: Effect of evaluation scale. How does the number of physical evaluations affect ranking uncertainty and the stability of the Open Track leaderboard?

<!-- chunk {"id": "body-0044", "role": "body", "section": "Models and protocols", "weight": 1.0} -->

We evaluate five VLA models---GR00T N1.7, $\pi_{0.5}$, MolmoAct2, G0.5, and LingBot-VLA v2 ---and three API-accessible frontier models: GPT-6 Astra, Claude Opus 5.5, and Grok 4.7. The Fine-tune Track evaluates VLA models initialized from base pretrained checkpoints on 20 tasks across four embodiments, with five tasks per embodiment, 100 demonstrations per task, and 25 evaluation trials per model--task pair. The Open Track comprises 5,699 pairwise comparisons across 5,699 tasks, 124 sites, and four embodiments, following Section 3. VLA models use embodiment-specific checkpoints in this track; frontier-model agents participate exclusively in this track through the interface in Section 3.1.

<!-- chunk {"id": "body-0045", "role": "body", "section": "Metrics and statistical analysis", "weight": 1.0} -->

For the Fine-tune Track, we report success rate (SR) and normalized progress score (PS), and assess fine-tuning differences through paired comparisons with multiple-comparison correction. For the Open Track, DCR serves as the primary leaderboard metric, with Bradley--Terry--Davidson (BTD), sequential Elo, and average pairwise score as ranking baselines. For category-level analysis, we fit a separate progress-based BTD model within each manipulation category: higher normalized task progress determines the winner, and equal progress yields a tie. We report each system's *expected comparison score*, defined as its probability of winning plus half its probability of tying against a hypothetical system of average ability; 50% thus indicates average relative performance within that category. We report uncertainty for success rates and model ratings, quantify ranking consistency using Spearman's correlation and pairwise ordering agreement, and assess ranking stability through repeated subsampling at increasing evaluation budgets.

<!-- chunk {"id": "body-0046", "role": "body", "section": "Frontier agents achieve competitive manipulation performance, but performance varies across agents and embodiments", "weight": 1.0} -->

Success-based DCR rankings show that frontier AI models can achieve competitive manipulation performance compared with specialized VLA policies, although their relative strengths differ across robot embodiments. In Figure 3 ‣ 4 Experiments ‣ RoboColosseumEvaluating Physical Intelligence at Scale In-The-Wild"), GPT-6 Astra achieves the highest DCR point estimate on DROID/Franka, whereas Claude Opus 5.5 leads on SO-101 and Bimanual-YAM. This competitiveness is also reflected in normalized task progress. Across 901 paired evaluations, agents achieve greater progress in 394 comparisons, VLAs in 265, and the remaining 242 are tied, yielding an average agent advantage of 5.3 percentage points (Figure 4 ‣ 4 Experiments ‣ RoboColosseumEvaluating Physical Intelligence at Scale In-The-Wild")). However, this advantage is not consistent across agents: Claude Opus 5.5 and GPT-6 Astra achieve mean advantages of 12.1 and 11.0 percentage points, respectively, whereas Grok 4.7 trails its VLA counterparts by 7.5 points.

<!-- chunk {"id": "body-0047", "role": "body", "section": "Frontier agents achieve competitive manipulation performance, but performance varies across agents and embodiments", "weight": 1.0} -->

Together, these findings show that frontier agents can match or outperform specialized VLA policies in physical manipulation, but their relative performance depends on the agent and robot embodiment.

<!-- chunk {"id": "body-0048", "role": "body", "section": "Strong relative performance does not necessarily translate into reliable task completion", "weight": 1.0} -->

To examine manipulation capabilities beyond aggregate model rankings, we group Open Track tasks into six categories: Pick/Place, Stack/Arrange, Open/Close, Reorient, Deformable, and Tool/Interaction, using a fixed language-model classifier following RoboArena (details in Appendix 10.2). Figure 5 ‣ 4 Experiments ‣ RoboColosseumEvaluating Physical Intelligence at Scale In-The-Wild")(a) shows the estimated BTD comparison scores for each manipulation category, while (b)--(c) report mean normalized task progress and full-task success rates. MolmoAct2 achieves the highest BTD point estimate among the five VLA policies in all six categories, with expected comparison scores ranging from 58% to 77%. Despite this relative advantage, its observed task success rates range from only 6% to 13%, and no evaluated system exceeds 13% success in any category. Although absolute success rates also depend on the tasks and embodiments evaluated for each system, the consistently low success rates across all six categories suggest that current policies' limitations extend beyond individual manipulation skills, with even the strongest evaluated systems struggling to reliably complete diverse open-world tasks.

<!-- chunk {"id": "body-0049", "role": "body", "section": "Policies struggle to make meaningful progress on the most difficult manipulation tasks", "weight": 1.0} -->

We examine how physical execution performance varies across human-rated task difficulty levels (Figure 6 ‣ 4 Experiments ‣ RoboColosseumEvaluating Physical Intelligence at Scale In-The-Wild")). Full-task success decreases sharply with difficulty, from 30.7% on tasks rated 1--4 to just 0.4% on tasks rated 9--10. This decline extends beyond task completion: mean normalized progress also falls from 56.6% to 3.5% across the same difficulty ranges, indicating that policies satisfy substantially fewer intermediate progress criteria on more challenging tasks. Although these trends are observational and may partly reflect differences in task and embodiment composition, they reveal that current policies struggle not only to complete difficult tasks, but also to make meaningful progress toward their goals. On the most challenging tasks, failures appear to arise well before the final success condition, suggesting that current policies lack the capabilities needed to execute even substantial portions of complex manipulation tasks.

<!-- chunk {"id": "body-0050", "role": "body", "section": "Post-fine-tuning performance differentiates policies which are broadly adaptable, from those that are task-adaptable", "weight": 1.0} -->

Table 2 ‣ 4 Experiments ‣ RoboColosseumEvaluating Physical Intelligence at Scale In-The-Wild") shows that performance after adaptation with the same 100 demonstrations varies substantially across tasks, even within a single embodiment. On DROID/Franka, LingBot-VLA v2 achieves 100% success on open_drawer but 0% on marker_in_holder, whereas MolmoAct2 exhibits the opposite pattern, achieving 0% and 88%, respectively. In contrast, some policies achieve consistently high success across multiple tasks. On Bimanual-YAM, $\pi_{0.5}$ achieves 96--100% success on four of the five tasks and 72% on stack_cups, demonstrating consistently strong performance across the tested suite. By comparison, G0.5 achieves 100% success on both drawer and microwave but only 20% on stack_cups. These results show that successful adaptation to individual tasks does not necessarily imply broad adaptability: under the same demonstration budget, some policies adapt effectively across diverse tasks, while others achieve strong performance only on selected tasks.

<!-- chunk {"id": "body-0051", "role": "body", "section": "Post-fine-tuning performance differentiates policies which are broadly adaptable, from those that are task-adaptable", "weight": 1.0} -->

plate_into_rack load_clothes_washing_machine Table 2: Per-task results on the Fine-tune track. Cells report normalized progress score (PS, %) and full-success rate (SR, %) as mean ± standard error (SE), using 25 trial slots per policy and task. Unexecuted trials following a safety stop are scored zero. Embodiment averages weight the five tasks equally. Best and second-best means for each metric are marked in bold and underline; ties share ranks at the displayed precision. †Evaluation stopped for safety reasons: LingBot-VLA v2 on YAM drawer after 1 trial, and GR00T N1.7 on YAM microwave after 9 trials.

<!-- chunk {"id": "body-0052", "role": "body", "section": "Task failures reveal both shared and policy-specific limitations", "weight": 1.0} -->

To better understand where policies struggle during task execution, Figure 8 ‣ 4 Experiments ‣ RoboColosseumEvaluating Physical Intelligence at Scale In-The-Wild") groups unsuccessful trials by the earliest unmet criterion in two representative manipulation tasks. On SO-101 cube_drawer, the initial grasp-and-lift criterion is unmet in 12--48% of trials across policies, revealing a common difficulty whose frequency varies across models. On DROID/Franka close_laptop, policies exhibit more distinct failure patterns. G0.5 satisfies the initial contact-and-lowering criterion in all 25 trials but fails to reach halfway closure in 24. In contrast, MolmoAct2 nearly closes the lid in 24 of 25 trials, yet completes the task in only seven. Similarly, $\pi_{0.5}$ reaches near closure in all 25 trials but successfully completes 17. These results show that policies can struggle with different requirements even on the same task, ranging from advancing beyond initial contact to satisfying the final completion condition. Even when fine-tuned on identical demonstrations, policies exhibit both shared difficulties and distinct execution limitations, suggesting that improving task completion may require addressing different weaknesses across models.

<!-- chunk {"id": "body-0053", "role": "body", "section": "Relative policy strengths vary across robot embodiments and task settings", "weight": 1.0} -->

Figures 3 ‣ 4 Experiments ‣ RoboColosseumEvaluating Physical Intelligence at Scale In-The-Wild") and 10 ‣ 4 Experiments ‣ RoboColosseumEvaluating Physical Intelligence at Scale In-The-Wild") show that policy rankings vary across robot embodiments in both evaluation tracks. In the Open Track, the relative ordering of VLA policies changes across SO-101, DROID/Franka, and Bimanual-YAM, with different policies achieving the highest DCR ratings on each embodiment. Similar differences emerge in the Fine-tune Track, where Kendall's coefficient of concordance ($W=0.24$) indicates limited agreement in policy rankings across the four embodiment-specific task suites. For example, $\pi_{0.5}$ ranks first on both DROID/Franka and Bimanual-YAM but fourth on Unitree G1, whereas GR00T N1.7 leads on SO-101 but ranks fourth on DROID/Franka and Bimanual-YAM. Because each embodiment involves different tasks and environments, these differences cannot be attributed to robot morphology alone.

<!-- chunk {"id": "body-0054", "role": "body", "section": "Relative policy strengths vary across robot embodiments and task settings", "weight": 1.0} -->

Together, these findings show that relative policy strengths do not consistently carry across robot-task settings, whether evaluated without task-specific adaptation or after fine-tuning.

<!-- chunk {"id": "body-0055", "role": "body", "section": "Relative policy strengths vary across robot embodiments and task settings", "weight": 1.0} -->

(a) Cross-embodiment ranking consistency (b) Consistency of DCR rankings across subsets Figure 10: Ranking consistency. a. Cross-embodiment ranking consistency based on Fine-tune Track progress score (PS) across SO-101, DROID, Bimanual-YAM, and Unitree G1. Rank 1 denotes the best-performing model on an embodiment. The substantial changes in model ordering across embodiments, together with Kendall’s coefficient of concordance W = 0.24, indicate weak agreement between embodiment-specific rankings. b. Consistency of DCR rankings across independent evaluation-site subsets. For each embodiment, evaluation sites are repeatedly divided into two disjoint subsets, and DCR is fit independently on each half. Points show the mean fraction of model pairs whose relative ordering agrees between the two rankings, and error bars show the 2.5th–97.5th percentile across valid random splits. The annotated ρ is the mean Spearman rank correlation between the two rankings. Higher values indicate that the leaderboard is less sensitive to which subset of evaluation sites contributes the data.

<!-- chunk {"id": "body-0056", "role": "body", "section": "Active matchmaking recovers stable rankings with substantially fewer physical evaluations", "weight": 1.0} -->

(a) Active matchmaking improves ranking efficiency (b) Evaluation scale on Open Track ranking stability Figure 11: Ranking efficiency and stability under limited evaluation budgets. a. Active matchmaking improves ranking efficiency. Ranking agreement with the full-data DCR leaderboard is shown as a function of the number of physical A/B evaluations. Active matchmaking prioritizes uncertain model pairs, while uniform sampling selects pairs without uncertainty-based allocation. Lines show the mean agreement over 200 independent runs, and shaded regions span the 2.5th–97.5th percentiles. b. Effect of evaluation scale on Open Track ranking stability. At each evaluation budget, 200 random subsets containing all eight systems are sampled, DCR is fit using only those evaluations, and the resulting ranking is compared with the DCR ranking obtained from the full 5,699-evaluation dataset. The line shows the mean agreement across subsets, the shaded region spans the 2.5th–97.5th percentiles, and dashed lines mark 90% and 95% mean ranking agreement.

<!-- chunk {"id": "body-0057", "role": "body", "section": "Conclusion", "weight": 1.5} -->

RoboColosseum provides a distributed framework for measuring physical intelligence across real robots, tasks, environments, and evaluation settings. Our results show that no single evaluation captures model capability completely: frontier AI agents can be competitive with specialized VLA policies without task-specific adaptation, fine-tuned policies exhibit strongly task- and embodiment-dependent strengths, and relative model rankings can change across both evaluation tracks and robot platforms. Progress-based evaluation further reveals meaningful behavioral differences that binary task success alone can hide.

<!-- chunk {"id": "body-0058", "role": "body", "section": "Conclusion", "weight": 1.5} -->

At the same time, large-scale pairwise evaluation makes these comparisons increasingly reproducible, while active matchmaking can concentrate costly physical trials on the comparisons that are most informative for resolving the leaderboard. Together, these results suggest that evaluating physical intelligence requires not only more capable models, but also sufficiently diverse, large-scale, and statistically grounded real-world evaluation. RoboColosseum provides the infrastructure and protocols for carrying out such evaluation as the model, task, embodiment, and site coverage continue to grow.

<!-- chunk {"id": "body-0059", "role": "body", "section": "Limitations", "weight": 1.5} -->

The current study represents an initial snapshot of RoboColosseum rather than an exhaustive evaluation of all robot foundation models and deployment settings. Coverage differs across model families and embodiments because participation depends on checkpoint and hardware compatibility, while the Fine-tune Track currently evaluates five tasks per embodiment. Future evaluations can naturally extend the benchmark with additional models, tasks, embodiments, and sites while retaining the same protocols.

<!-- chunk {"id": "body-0060", "role": "body", "section": "Limitations", "weight": 1.5} -->

In the Fine-tune Track, we fix the task-specific demonstrations and evaluation procedure but allow each policy to use its official adaptation recipe. The resulting comparison therefore measures practical end-to-end adaptation from the same data rather than isolating architectural differences under an identical optimizer and training schedule. In the Open Track, our ranking-stability analyses quantify reproducibility relative to the leaderboard estimated from the complete collected dataset; as the benchmark grows, the same analyses can be repeated to measure how rankings evolve with broader evaluation coverage.

<!-- chunk {"id": "body-0061", "role": "body", "section": "The Future", "weight": 1.0} -->

RoboColosseum is a long-term scientific megaproject designed to help the robotics community distinguish meaningful progress from noise through standardized evaluation protocols and large-scale, in-the-wild model deployment and testing. Its founding members; NUS MAGIC Lab, Hugging Face, the Singapore Embodied AI Centre, and BitRobot are committed to advancing this effort and enabling new scientific insights through real-world evaluation at scale. We pledge to expand the task datasets available for the fine-tuning track, provide access to more in-the-wild environments for open-track evaluation, and incorporate a broader range of robotic embodiments. To support broad academic participation, we are providing a total of 10,000 hours of free evaluation to be shared across all academic partners.
