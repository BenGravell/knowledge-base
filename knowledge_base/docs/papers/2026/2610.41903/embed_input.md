<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Reinforcement learning (RL) embodies a foundational paradigm for sequential decision-making in the face of uncertainty. The rapid growth of model complexity in emerging applications has significantly amplified the challenges of achieving data-efficient RL, particularly in sample-starved scenarios where data collection may be costly, time-consuming, or even high-stakes. Consequently, understanding and improving the data efficiency of RL algorithms has become a central problem of both fundamental theoretical interest and practical importance. Despite decades of research, the statistical underpinnings of RL remained remarkably underdeveloped until relatively recently, particularly in the finite-sample regimes most relevant to modern practice. Over the past few years, there has been a surge of activity advancing the frontiers of non-asymptotic statistical RL theory, drawing on ideas from high-dimensional statistics and probability, information theory, and statistical learning theory. In this monograph, we present a non-asymptotic treatment for RL based on tabular Markov decision processes, focusing on three canonical sampling mechanisms - RL with a generative model, online RL, and offline RL - together with two algorithmic paradigms: model-based and model-free approaches.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Centered around non-asymptotic sample complexity analysis, our treatment emphasizes minimax-optimal algorithm design, particularly methods that attain statistical optimality without significant burn-in costs, as well as sharp statistical characterizations of several widely used RL algorithms. Whenever possible, we provide largely self-contained analyses together with intuitive explanations. We also briefly discuss several extensions, such as robust RL, competitive multi-agent RL, federated RL, uncertainty quantification, and RL from human feedback.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Abstract", "weight": 1.5} -->

Reinforcement learning (RL) embodies a foundational paradigm for sequential decision-making in the face of uncertainty. The rapid growth of model complexity in emerging applications has significantly amplified the challenges of achieving data-efficient RL, particularly in sample-starved scenarios where data collection may be costly, time-consuming, or even high-stakes. Consequently, understanding and improving the data efficiency of RL algorithms has become a central problem of both fundamental theoretical interest and practical importance.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Abstract", "weight": 1.5} -->

Despite decades of research, the statistical underpinnings of RL remained remarkably underdeveloped until relatively recently, particularly in the finite-sample regimes most relevant to modern practice. Over the past few years, there has been a surge of activity advancing the frontiers of non-asymptotic statistical RL theory, drawing on ideas from high-dimensional statistics and probability, information theory, and statistical learning theory. In this monograph, we present a non-asymptotic treatment for RL based on tabular Markov decision processes, focusing on three canonical sampling mechanisms --- RL with a generative model, online RL, and offline RL --- together with two algorithmic paradigms: model-based and model-free approaches. Centered around non-asymptotic sample complexity analysis, our treatment emphasizes minimax-optimal algorithm design, particularly methods that attain statistical optimality without significant burn-in costs, as well as sharp statistical characterizations of several widely used RL algorithms. Whenever possible, we provide largely self-contained analyses together with intuitive explanations.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Abstract", "weight": 1.5} -->

We also briefly discuss several extensions, such as robust RL, competitive multi-agent RL, federated RL, uncertainty quantification, and RL from human feedback. We hope this monograph equips aspiring researchers with essential tools from modern statistical RL and inspires further advances in both theory and algorithm design.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Contents", "weight": 1.0} -->

1. 1.1 Statistical framework and scope 2. 1.2 Towards non-asymptotic statistical foundations 3. 1.3 Roadmap of this monograph 4. 1.4 Relation to existing RL texts 1. 2.1 Discounted infinite-horizon MDPs 2. 2.1.2 Policy, value function, Q-function, and occupancy distribution 3. 2.1.3 Bellman operators and Bellman equations 4. 2.1.4 Dynamic programming under full model specification 5. 2.1.5 Vector and matrix notation 6. 2.1.6 Additional basic properties 2. 2.2 Finite-horizon episodic MDPs 2. 2.2.2 Policy, value function, Q-function and occupancy distribution 3. 2.2.3 Bellman equations and dynamic programming 4. 2.2.4 Vector and matrix notation 3. 2.3 Model-based vs. model-free approaches 5. 2.5 Minimax lower bounds for multi-hypothesis testing 3. 3 RL with a generative model: the model-based approach 1. 3.1 Generative model or simulator 2. 3.2 Model-based policy evaluation 3.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Contents", "weight": 1.0} -->

3.2.3 Analysis: a first attempt 4. 3.2.4 Analysis: a second attempt 5. 3.2.5 Sharp analysis: proof of Theorem 3.1 3. 3.3 Model-based policy learning 3. 3.3.3 Analysis: a first attempt 4. 3.3.4 Sharp analysis for Theorem 3.2: leave-one-out analysis 4. 3.4 Minimax lower bounds 1. 3.4.1 Analysis: lower bound for a simpler small-scale case 5. 3.5 Extension: finite-horizon nonstationary MDPs 6. 3.6 Appendix: proof of auxiliary lemmas in Section 3.3.4 4. 4 RL with a generative model: the model-free approach 1. 4.1 Prelude: stochastic approximation 2. 4.2 Temporal difference learning 3. 4.2.3 Analysis: a first attempt 4. 4.2.4 Sharp analysis: proof of Theorem 4.1 3. 4.3.3 Tightness and suboptimality 4. 4.3.4 Analysis: a first attempt 5. 4.3.5 Sharp analysis: proof of Theorem 4.6 4.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Contents", "weight": 1.0} -->

4.4 Extension: asynchronous Q-learning 1. 4.4.1 Learning from Markovian samples 2. 4.4.2 Algorithm: asynchronous Q-learning 3. 4.4.3 Assumptions and key quantities 5. 4.5 Extension: finite-horizon nonstationary MDPs 6. 4.6 Appendix A: proof of auxiliary lemmas in Section 4.2 7. 4.7 Appendix B: proof of auxiliary lemmas in Section 4.3 8. 4.8 Appendix C: proof of the lower bound in Theorem 4.7 1. 4.8.1 Step 1: construction of a hard MDP 2. 4.8.2 Step 2: preliminary calculation of Q-learning iterates 3. 4.8.3 Step 3: the regime with small learning rates 4. 4.8.4 Step 4: the regime with large learning rates 5. 4.8.5 Step 5: the regime with moderate learning rates 6. 4.8.6 Proof of auxiliary properties 2. 5.2 A detour: the UCB algorithm for multi-armed bandits 1. 5.2.1 Setting: stochastic bandits 2.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Contents", "weight": 1.0} -->

5.2.2 Optimism in the face of uncertainty 3. 5.2.3 The upper confidence bound (UCB) algorithm 5. 5.2.5 Analysis: proof of Theorem 5.1 3. 5.3 A model-based online RL algorithm: UCB-VI 2. 5.3.2 Choices of exploration bonuses 4. 5.3.4 Notation and intuition 5. 5.3.5 Analysis: proof of Theorem 5.2 4. 5.4 An improved model-based online RL algorithm: MVP 1. 5.4.1 Revisiting UCB-VI in the sample-starved regime 2. 5.4.2 Algorithmic ideas: doubling-based updates 4. 5.4.4 Analysis: proof of Theorem 5.10 1. 5.5.1 Analysis: proof of Theorem 5.16 6. 5.6 Minimax lower bounds 1. 5.6.1 Analysis: lower bound for a simpler case with $S=2$ 2. 5.6.2 Analysis: lower bound for general $S$ (proof of Theorem 5.19) 7. 5.7 Appendix A: proof of auxiliary lemmas in Section 5.3.5 8.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Contents", "weight": 1.0} -->

5.8 Appendix B: proof of auxiliary lemmas in Section 5.4.4 5. 5.8.5 Solving the inequalities in (5.61) 9. 5.9 Appendix C: proof of auxiliary lemmas in Section 5.5 10. 5.10 Appendix D: proof of auxiliary lemmas in Section 5.6 1. 6.1 Problem formulation and challenges 2. 6.2 A detour: the LCB algorithm for multi-armed bandits 1. 6.2.1 Setting: offline stochastic bandits 2. 6.2.2 Pessimism in the face of uncertainty 4. 6.2.4 Analysis: proof of Theorem 6.1 2. 6.3.2 Choices of penalty functions 5. 6.3.5 Analysis: proof of Theorem 6.3 3. 6.4.3 Analysis: proof of Theorem 6.8 5. 6.5 Minimax lower bounds 1. 6.5.1 Analysis: construction of hard problem instances 2. 6.5.2 Analysis: establishing the minimax lower bound 6. 6.6 Extension: finite-horizon nonstationary MDPs 7.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Contents", "weight": 1.0} -->

6.7 Appendix A: proof of auxiliary lemmas in Section 6.3 8. 6.8 Appendix B: proof of auxiliary lemmas in Section 6.4.3 9. 6.9 Appendix C: proof of auxiliary lemmas in Section 6.5 3. 6.9.3 Proof of auxiliary properties 1. 7.1.1 Model and preliminaries 3. 7.1.3 Theoretical guarantees: the case of TV distance 4. 7.1.4 Theoretical guarantees: the case of $\chi^{2}$ divergence 5. 7.1.5 Why are the TV and $\chi^{2}$ cases markedly different? 1. 7.2.1 Markov games: preliminaries 4. 7.2.4 Breaking the curse of multi-agency 1. 7.3.1 Federated synchronous Q-learning 2. 7.3.2 Trade-offs between statistical and communication efficiency 1. 7.4.1 Setting and algorithm 2. 7.4.2 Distributional theory of TD learning 5. 7.5 RL with human feedback 2. 7.5.2 Value-incentivized preference optimization 3.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Contents", "weight": 1.0} -->

7.5.3 Theory and improvement for online RLHF

<!-- chunk {"id": "body-0014", "role": "body", "section": "Chapter 1 Introduction", "weight": 1.0} -->

Reinforcement learning (RL), commonly formulated as sequential decision-making and learning in a Markov decision process (MDP), has garnered immense attention in recent years due to its striking empirical success across a wide range of practical domains. By enabling agents to collect data and learn through repeated, trial-and-error interaction with their environments, RL has led to major breakthroughs in applications such as competitive gaming, robotics and control, autonomous driving, e-commerce, power systems, and healthcare, often achieving state-of-the-art performance in complex decision-making tasks. Beyond these traditional application areas, RL has recently emerged as a cornerstone for fine-tuning and aligning large language models (LLMs). In particular, post-training techniques such as Reinforcement Learning from Human Feedback (RLHF) and Reinforcement Learning with Verifiable Rewards (RLVR) have proven highly effective in enhancing instruction following, safety, and sophisticated reasoning capabilities, among other things, thereby positioning RL as a key enabler in the rapid advancement of modern generative artificial intelligence (AI).

<!-- chunk {"id": "body-0015", "role": "body", "section": "Chapter 1 Introduction", "weight": 1.0} -->

A central objective of RL is to learn, from a collection of noisy data samples, a decision-making strategy (commonly referred to as a policy in RL) that approximately maximizes long-term rewards in an environment (often quantified through a value function), without direct access to an accurate description of the environment itself. In many modern applications, the state space (i.e., the collection of possible situations an agent may encounter in the environment), the action space (i.e., the set of actions available to the agent at each decision point), and the planning horizon can all be extraordinarily large. As a result, data collection must often be carried out at a substantial scale, which may be prohibitively expensive, time-consuming, or even high-stakes, as encountered in domains such as clinical trials, online advertising, and autonomous systems.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Chapter 1 Introduction", "weight": 1.0} -->

These challenges are particularly pronounced in the "sample-starved" regime, where the intrinsic complexity of the environment vastly exceeds the amount of available data, making accurate model estimation infeasible.^11^ 1 Here and throughout, the "model" refers collectively to the transition kernels and reward functions of the Markov decision process describing the environment, as formalized in Chapter 2. Consequently, a fundamental goal of modern RL theory is to understand how reliable learning can be achieved in such data-limited scenarios. Accomplishing this goal requires developing a precise quantitative understanding of the trade-off between statistical accuracy and sample complexity, as well as designing computationally efficient algorithms that provably attain optimal or near-optimal performance.

<!-- chunk {"id": "body-0017", "role": "body", "section": "\\\\nowfnt@font@section1.1 Statistical framework and scope", "weight": 1.0} -->

To systematically address the data-efficiency challenges outlined above, this monograph develops a coherent and rigorous statistical framework that accommodates a diverse range of settings. To help orient the reader, we briefly describe three key pillars underlying the topics studied throughout this monograph: the sampling mechanisms, the core algorithmic paradigms, and the performance metrics used to evaluate learning performance.

<!-- chunk {"id": "body-0018", "role": "body", "section": "\\\\nowfnt@font@paragraphData collection mechanisms", "weight": 1.0} -->

The statistical challenges of RL depend fundamentally on how data are collected and made available to the agent. We emphasize three canonical settings that are widely studied in the literature.

<!-- chunk {"id": "body-0019", "role": "body", "section": "\\\\nowfnt@font@paragraphData collection mechanisms", "weight": 1.0} -->

RL with a generative model. When equipped with access to a generative model or simulator, the agent can query the environment in a fully controlled manner. More specifically, the agent may sample transitions from arbitrary state-action pairs at will, effectively eliminating the need for exploration and isolating the statistical challenges inherent to policy optimization and value estimation. See Chapters 3 and 4.

<!-- chunk {"id": "body-0020", "role": "body", "section": "\\\\nowfnt@font@paragraphData collection mechanisms", "weight": 1.0} -->

Online RL. In online RL, the agent interacts with the environment sequentially in real time and must adaptively determine its actions based on past observations. Since data can only be gathered through the agent's own interactions with the environment, one must balance *exploration* (i.e., acquiring new information about the unknown environment) and *exploitation* (i.e., leveraging current knowledge of the environment to improve rewards). This fundamental tension leads to the classical exploration-exploitation trade-off, which lies at the heart of online RL. See Chapter 5.

<!-- chunk {"id": "body-0021", "role": "body", "section": "\\\\nowfnt@font@paragraphData collection mechanisms", "weight": 1.0} -->

Offline RL. In offline RL, the agent is given access only to a static dataset of historical samples --- typically logged by one or more (possibly unknown) behavior policies --- and needs to learn without any further interaction with the environment. As a result, the agent faces fundamental challenges arising from issues such as limited data coverage and distributional mismatch between the available data and the target policy to be learned. See Chapter 6.

<!-- chunk {"id": "body-0022", "role": "body", "section": "\\\\nowfnt@font@paragraphAlgorithmic paradigms", "weight": 1.0} -->

Broadly speaking, there are at least two principal algorithmic paradigms in RL: *model-based* approaches and *model-free* approaches.

<!-- chunk {"id": "body-0023", "role": "body", "section": "\\\\nowfnt@font@paragraphAlgorithmic paradigms", "weight": 1.0} -->

Model-based algorithms typically decouple model estimation from policy learning. Namely, one first leverages the available data samples to estimate the unknown environment model and subsequently performs policy optimization by treating the learned model as if it were accurate and applying classical dynamic programming techniques dating back to Richard Bellman ). A notable advantage of model-based methods is their flexibility: once a model has been learned, it can often be reused to solve new downstream tasks without requiring additional interaction with the environment or revisiting the original data samples.

<!-- chunk {"id": "body-0024", "role": "body", "section": "\\\\nowfnt@font@paragraphAlgorithmic paradigms", "weight": 1.0} -->

In contrast, model-free algorithms seek to learn the optimal value function or policy directly from data, bypassing explicit estimation of the environment's dynamics and rewards. These algorithms are particularly appealing when constructing or storing an environment model is difficult. Model-free methods are also often more memory-efficient because they avoid storing an explicit, potentially large-dimensional representation of the full model.

<!-- chunk {"id": "body-0025", "role": "body", "section": "\\\\nowfnt@font@paragraphAlgorithmic paradigms", "weight": 1.0} -->

Characterizing the sample efficiency of model-based and model-free approaches is a primary theme of this monograph. As a preview, despite their higher memory and computational costs, model-based algorithms have been shown to attain statistically optimal performance across all three canonical sampling mechanisms outlined above, even in the most sample-starved regimes. By contrast, many classical model-free methods, including standard variants of Q-learning, fail to attain optimal sample complexity in some regimes. Whether model-free methods can achieve statistical optimality across the full spectrum of problem regimes without sacrificing their memory advantages remains an important open question.

<!-- chunk {"id": "body-0026", "role": "body", "section": "\\\\nowfnt@font@paragraphEvaluation metrics", "weight": 1.0} -->

In this monograph, we evaluate the performance of RL algorithms primarily through the lens of *sample complexity*, defined within the classical *Probably Approximately Correct (PAC)* learning framework as the minimum number of samples required to guarantee, with high probability, that the statistical error falls below a prescribed threshold. Depending on the problem goal, the notion of statistical error can be tailored to the specific object of interest. For value estimation, we assess the accuracy of the estimated value function, often measured under the $\ell_{\infty}$ norm to ensure uniform precision across all initial states. For policy learning, we instead measure the performance gap between the value function induced by the learned policy and that induced by the target policy. More broadly, such sample complexity guarantees provide a precise, quantitative characterization of how statistical accuracy improves as additional data become available.

<!-- chunk {"id": "body-0027", "role": "body", "section": "\\\\nowfnt@font@paragraphEvaluation metrics", "weight": 1.0} -->

Another performance metric widely used in online settings is (cumulative) *regret*, which measures the gap between the cumulative reward that could have been achieved by following an optimal policy and the cumulative reward actually obtained by the learning algorithm over time. Under suitable conditions, regret guarantees can be converted into PAC-style sample complexity guarantees, a connection that we will elaborate on in Chapter 5.1.

<!-- chunk {"id": "body-0028", "role": "body", "section": "\\\\nowfnt@font@paragraphEvaluation metrics", "weight": 1.0} -->

Finally, we also briefly discuss the task of uncertainty quantification (see Chapter 7.4), with the goal of assessing the uncertainty associated with estimated quantities. A common objective is to construct confidence intervals that are both statistically valid and as tight as possible.

<!-- chunk {"id": "body-0029", "role": "body", "section": "\\\\nowfnt@font@section1.2 Towards non-asymptotic statistical foundations", "weight": 1.0} -->

Despite decades of extensive research, the statistical foundations of RL in finite-sample and finite-time regimes --- which carry high operational value in modern practice --- remained significantly underdeveloped until the past one to two decades. Early theoretical analyses of core RL algorithms --- such as temporal difference learning and Q-learning --- were conducted primarily in the asymptotic regime, where the number of samples or iterations tends to infinity while all other problem parameters are held fixed. Although this line of work provided important insights into the convergence behavior of RL algorithms, it offers limited guidance on their data efficiency in modern large-scale applications. As discussed previously, many contemporary RL problems have to deal with enormous state-action spaces and long planning horizons. Treating these problem parameters as fixed constants can therefore fail to capture the statistical bottlenecks in high dimensions.

<!-- chunk {"id": "body-0030", "role": "body", "section": "\\\\nowfnt@font@section1.2 Towards non-asymptotic statistical foundations", "weight": 1.0} -->

To overcome these limitations, the past several years have witnessed a flurry of activity aimed at strengthening finite-sample, finite-time theory for RL. These advances draw heavily on ideas from modern development in high-dimensional statistics, high-dimensional probability, information theory, and statistical learning theory. Yet, despite this shift toward non-asymptotic analysis, a complete understanding of the fundamental sample complexity limits remained largely elusive, even for the three canonical data collection mechanisms introduced above. As we will discuss in subsequent chapters, much of the prior literature was, at best, only able to establish sharp or optimal statistical guarantees when the available sample size exceeded an enormous threshold, leaving the sample-starved regime poorly understood until fairly recently. Indeed, even today, sharp and complete statistical characterizations of the performance of RL algorithms are available only in relatively basic settings, while many important problems and settings remain far from fully resolved.

<!-- chunk {"id": "body-0031", "role": "body", "section": "\\\\nowfnt@font@section1.2 Towards non-asymptotic statistical foundations", "weight": 1.0} -->

Notably, RL in high-dimensional, sample-limited settings poses significant technical hurdles that call for both refined analysis techniques and new algorithmic ideas. In some sense, the paradigm shift from asymptotic to non-asymptotic RL theory is reminiscent of the rise of high-dimensional statistics in recent decades, where classical large-sample theory proved insufficient and ultimately motivated the development of fundamentally new mathematical techniques and algorithmic paradigms throughout modern statistics.

<!-- chunk {"id": "body-0032", "role": "body", "section": "\\\\nowfnt@font@section1.3 Roadmap of this monograph", "weight": 1.0} -->

In this monograph, we aim to present a coherent, non-asymptotic framework that covers core algorithmic principles as well as cutting-edge theoretical developments. In particular, we seek to provide sharp sample complexity characterizations for several RL algorithms, benchmarked against minimax lower bounds to assess their statistical optimality or suboptimality.

<!-- chunk {"id": "body-0033", "role": "body", "section": "\\\\nowfnt@font@section1.3 Roadmap of this monograph", "weight": 1.0} -->

The bulk of this monograph is organized around the three sampling mechanisms introduced in Section 1.1. We devote Chapters 3 and 4 to the generative-model setting, Chapter 5 to online RL, and Chapter 6 to offline RL. In each setting, we present optimal or widely used algorithms alongside sharp statistical guarantees and minimax lower bounds. For the major results, we provide largely self-contained proofs supplemented by intermediate arguments that build intuition. Chapter 7 moves beyond these canonical single-agent formulations and briefly introduces several extensions of growing importance, including distributionally robust RL, multi-agent RL, federated RL, statistical inference, and uncertainty quantification.

<!-- chunk {"id": "body-0034", "role": "body", "section": "\\\\nowfnt@font@section1.3 Roadmap of this monograph", "weight": 1.0} -->

To develop these statistical foundations in the cleanest possible settings, we focus predominantly on tabular MDPs, where the state and action spaces are finite, and no low-dimensional function approximation is assumed. Notably, despite decades of study, the fundamental minimax sample complexity limits for tabular MDPs under the three canonical sampling mechanisms remained significantly unresolved for a long time and have only been settled --- in several major, though not all, MDP models --- very recently. We believe that obtaining a comprehensive understanding of these tabular fundamental limits constitutes an indispensable first step toward elucidating and ultimately achieving optimal statistical efficiency in RL at large, particularly in settings involving function approximation.

<!-- chunk {"id": "body-0035", "role": "body", "section": "\\\\nowfnt@font@section1.4 Relation to existing RL texts", "weight": 1.0} -->

Several existing books and monographs are particularly relevant to, or complementary, the present monograph, and we briefly discuss a few of them here.

<!-- chunk {"id": "body-0036", "role": "body", "section": "\\\\nowfnt@font@section1.4 Relation to existing RL texts", "weight": 1.0} -->

For introductory material, the foundational textbooks Sutton and Barto; Bertsekas; Szepesvári provide excellent and comprehensive introductions to RL for readers with little or no prior background, albeit with much less emphasis on modern statistical foundations. The special cases of multi-armed bandits and contextual bandits have been covered in several books (e.g., Bubeck and Cesa-Bianchi; Slivkins; Lattimore and Szepesvári ), with Lattimore and Szepesvári offering perhaps the most comprehensive and up-to-date treatment of modern bandit theory. The monograph Agarwal et al. has become a widely used resource for researchers entering RL theory, owing to its broad coverage of contemporary topics. A substantial portion of the present monograph instead focuses on advances in the statistical theory of tabular RL that appeared after Agarwal et al. first became available. These include substantial progress in characterizing and attaining sharp statistical limits for RL with a generative model, online RL, and offline RL, as well as in deriving sharp sample complexity guarantees for Q-learning.

<!-- chunk {"id": "body-0037", "role": "body", "section": "\\\\nowfnt@font@section1.4 Relation to existing RL texts", "weight": 1.0} -->

We also note the monograph by Foster and Rakhlin, which develops a statistical perspective on interactive decision-making, with a primary focus on the general framework of function approximation. In addition, Zhang contains chapters on bandits and RL that briefly discuss several modern topics, including linear mixture MDPs and the Bellman--Eluder dimension. The recent book Guo et al. offers a comprehensive introduction to modern development of continuous RL from the perspective of stochastic control. The emphasis of these three texts, however, differs drastically from that of the present monograph, as none of them centers on the state-of-the-art statistical development in tabular RL.

<!-- chunk {"id": "body-0038", "role": "body", "section": "\\\\nowfnt@font@section1.4 Relation to existing RL texts", "weight": 1.0} -->

Moreover, the present monograph grew out of several tutorials and courses taught by some of the authors in recent years, which also led to lecture notes such as Chi et al.. In comparison, Chi et al. offers a bird's-eye view of the recent statistical and algorithmic advances in RL, including developments in policy optimization, whereas the present monograph focuses more squarely on the statistical foundations of RL, offering a thorough and in-depth treatment accompanied by largely self-contained mathematical proofs.

<!-- chunk {"id": "body-0039", "role": "body", "section": "\\\\nowfnt@font@section1.5 Notation", "weight": 1.0} -->

For clarity and consistency, we introduce below a set of notation and conventions to be used throughout this monograph. Additional notation specific to individual chapters will be introduced later as needed.

<!-- chunk {"id": "body-0040", "role": "body", "section": "\\\\nowfnt@font@paragraphAsymptotic notation", "weight": 1.0} -->

Let $\mathcal{X}\coloneqq\big(S,A,\frac{1}{1-\gamma},H,\frac{1}{\varepsilon},\frac{1}{\delta}\big)$, where the meanings of these parameters will become clear shortly. The notation $f(\mathcal{X})=O(g(\mathcal{X}))$ or $f(\mathcal{X})\lesssim g(\mathcal{X})$ means there exists a universal constant $C_{1}>0$ such that $f(\mathcal{X})\leq C_{1}g(\mathcal{X})$.

<!-- chunk {"id": "body-0041", "role": "body", "section": "\\\\nowfnt@font@paragraphAsymptotic notation", "weight": 1.0} -->

Similarly, $f(\mathcal{X})=\Omega(g(\mathcal{X}))$ or $f(\mathcal{X})\gtrsim g(\mathcal{X})$ means that $g(\mathcal{X})=O(f(\mathcal{X}))$, while $f(\mathcal{X})=\Theta(g(\mathcal{X}))$ or $f(\mathcal{X})\asymp g(\mathcal{X})$ indicates that both $f(\mathcal{X})=O(g(\mathcal{X}))$ and $g(\mathcal{X})=O(f(\mathcal{X}))$ hold simultaneously. Additionally, the notation $\widetilde{O}(\cdot)$ (resp.

<!-- chunk {"id": "body-0042", "role": "body", "section": "\\\\nowfnt@font@paragraphAsymptotic notation", "weight": 1.0} -->

$\widetilde{\Omega}(\cdot)$ and $\widetilde{\Theta}(\cdot)$) is defined analogously to $O(\cdot)$ (resp. $\Omega(\cdot)$ and $\Theta(\cdot)$) but with logarithmic factors suppressed.

<!-- chunk {"id": "body-0043", "role": "body", "section": "\\\\nowfnt@font@paragraphVectors and matrices", "weight": 1.0} -->

For any vector $a=[a_{i}]_{1\leq i\leq n}\in\mathbb{R}^{n}$, we overload several scalar operators in an entrywise manner. For instance, we write For vectors $a=[a_{i}]_{1\leq i\leq n}$ and $b=[b_{i}]_{1\leq i\leq n}$, the notation $a\geq b$ (resp. $a\leq b$) means that $a_{i}\geq b_{i}$ (resp. $a_{i}\leq b_{i}$) for all $1\leq i\leq n$. We use to represent the Hadamard product of $a$ and $b$. We also let $\|A\|$ and $\mathsf{Tr}(A)$ denote the spectral norm and the trace of a matrix $A$, respectively.

<!-- chunk {"id": "body-0044", "role": "body", "section": "\\\\nowfnt@font@paragraphVectors and matrices", "weight": 1.0} -->

For any finite set $\mathcal{S}=\{1,\ldots,S\}$, we let $\Delta(\mathcal{S})=\{p\in\mathbb{R}^{S}\mid p\geq 0,1^{\top}p=1\}$ represent the set of probability vectors (i.e., the probability simplex) over $\mathcal{S}$. For any matrix $P$, we define its $\ell_{1}$ norm (i.e., the maximum row-wise $\ell_{1}$ norm) as

<!-- chunk {"id": "body-0045", "role": "body", "section": "\\\\nowfnt@font@paragraphProbability divergences", "weight": 1.0} -->

For any two probability measures $P$ and $Q$ defined on the same measurable space $(\Omega,\mathcal{F})$, the total-variation (TV) distance between them is defined as | | $$\mathsf{TV}(P,Q)\coloneqq\sup_{A\in\mathcal{F}}\big|P(A)-Q(A)\big|.$$ | | (1.2a) | | When $P$ is absolutely continuous w.r.t. $Q$, the Kullback-Leibler (KL) divergence and $\chi^{2}$ divergence between them are defined respectively by | These divergences play a central role in mathematical statistics, information theory, and probability theory as measures of the "statistical distance" between probability distributions; see, e.g., Tsybakov; Polyanskiy and Wu, for in-depth discussions. These divergence metrics are also related through standard inequalities; for instance, it is well known that

<!-- chunk {"id": "body-0046", "role": "body", "section": "\\\\nowfnt@font@paragraphMiscellaneous", "weight": 1.0} -->

For any positive integer $n$, we denote $[n]\coloneqq\{1,\dots,n\}$. We use $e_{i}$ to represent the $i$-th standard basis vector. The notation $\operatorname{\mathds{1}}\{\cdot\}$ stands for the indicator function.

<!-- chunk {"id": "body-0047", "role": "body", "section": "Chapter 2 Preliminaries", "weight": 1.0} -->

We begin by reviewing the fundamentals of Markov decision processes (MDPs), the canonical framework for developing and analyzing reinforcement learning algorithms. This framework sets the stage for the discussions in the chapters that follow. We focus on two widely studied formulations: discounted infinite-horizon MDPs and finite-horizon episodic MDPs. Additionally, we present core concentration inequalities and techniques for deriving minimax lower bounds for multi-hypothesis testing, which serve as the primary analytical tools for this work.

<!-- chunk {"id": "body-0048", "role": "body", "section": "\\\\nowfnt@font@section2.1 Discounted infinite-horizon MDPs", "weight": 1.0} -->

We first introduce the basics and notation for discounted infinite-horizon MDPs. More comprehensive introductions can be found in classical references such as Puterman; Bertsekas ).

<!-- chunk {"id": "body-0049", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.1 Basic components", "weight": 1.0} -->

A discounted infinite-horizon MDP can be represented by a tuple $\mathcal{M}=\{{\mathcal{S}},{\mathcal{A}},P,r,\gamma\}$, which models an agent's sequential interaction with its environment over an unbounded time horizon (see Figure 2.1 for an illustration). Its key components are: ${\mathcal{S}}=\{1,\dots,S\}$: a finite state space consisting of $S$ distinct states. A state can be used to describe, for example, the agent's current situation (e.g., the position of a self-driving vehicle, the health condition of a patient in a treatment model). ${\mathcal{A}}=\{1,\dots,A\}$: an action space consisting of $A$ distinct actions available to the agent (e.g., the direction of movement in a navigation task, the choice of medication to prescribe to a patient).

<!-- chunk {"id": "body-0050", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.1 Basic components", "weight": 1.0} -->

$P:{\mathcal{S}}\times{\mathcal{A}}\rightarrow\Delta({\mathcal{S}})$: the transition kernel of the MDP, where $P(\cdot\,|\,s,a)$ specifies the probability distribution over the next state when action $a$ is executed in state $s$. $r:{\mathcal{S}}\times{\mathcal{A}}\rightarrow$: a deterministic reward function, where $r(s,a)$ indicates the immediate reward received by the agent for taking action $a$ in state $s$. Rewards are normalized to lie within $$ without loss of generality. To streamline presentation, we assume throughout this monograph that the reward function is fully known to the learner a priori. Note, however, that this assumption is not essential and can often be substantially relaxed. $\gamma\in[0,1)$: the discount factor, which guarantees that the infinite-horizon cumulative discounted reward is always finite (as we shall see shortly).

<!-- chunk {"id": "body-0051", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.1 Basic components", "weight": 1.0} -->

The quantity $\frac{1}{1-\gamma}$ is commonly referred to as the effective horizon of $\mathcal{M}$: it is proportional to the number of steps needed for a reward to be discounted to half its value, and hence reflects the time scale over which future rewards remain significant.

<!-- chunk {"id": "body-0052", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.1 Basic components", "weight": 1.0} -->

Here and throughout, we assume the discounted infinite-horizon MDP to be stationary (or time-homogeneous), meaning that both the transition kernel $P$ and the reward function $r$ are time-invariant. In addition, we introduce the following notation for convenience: Throughout this monograph, we focus on regimes in which the number of states $S$, the number of actions $A$, and the effective horizon $\frac{1}{1-\gamma}$ are all large. This emphasis reflects a common challenge arising in modern RL practice, where algorithms must contend with vast state--action spaces and long horizons.

<!-- chunk {"id": "body-0053", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.2 Policy, value function, Q-function, and occupancy distribution", "weight": 1.0} -->

At each time step, the agent selects an action based on the current state of the environment. Such an action-selection rule is called a policy. Formally, a stationary policy $\pi:{\mathcal{S}}\rightarrow\Delta({\mathcal{A}})$ is a mapping that assigns to each state $s\in{\mathcal{S}}$ a probability distribution over actions; namely, $\pi(a\,|\,s)$ indicates the probability of selecting action $a$ in state $s$. Clearly, this definition allows policies to be randomized. When $\pi$ is a deterministic policy, we often abuse the notation by letting $\pi(s)$ represent the action selected by policy $\pi$ in state $s$.

<!-- chunk {"id": "body-0054", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.2 Policy, value function, Q-function, and occupancy distribution", "weight": 1.0} -->

We further denote $P_{\pi}:\mathcal{S}\rightarrow\Delta(\mathcal{S})$ the equivalent transition probability when action $a$ is drawn from $\pi(\cdot\,|\,s)$, namely, As a remark, for the stationary infinite-horizon MDPs considered here, it is typically sufficient to restrict attention to time-invariant policies.

<!-- chunk {"id": "body-0055", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.2 Policy, value function, Q-function, and occupancy distribution", "weight": 1.0} -->

To evaluate a policy, we introduce two central performance measures (or "utility functions") in RL: the value function and the Q-function. Consider a sample trajectory $\{(s_{t},a_{t})\}_{t\geq 0}$ generated by the MDP under policy $\pi$, which selects action $a_{t}$ after observing the state $s_{t}$ at time step $t$ (see Figure 2.2 for an illustration). Note that the trajectory depends on the policy $\pi$ as the choice of action $a_{t}$ affects the next state $s_{t+1}$. We now define the value function and the Q-function associated with this policy.

<!-- chunk {"id": "body-0056", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.2 Policy, value function, Q-function, and occupancy distribution", "weight": 1.0} -->

Value function. The value function $V^{\pi}:{\mathcal{S}}\rightarrow\mathbb{R}$ of policy $\pi$ is defined as the expected discounted cumulative reward: where the expectation is over the sample trajectory $\{(s_{t},a_{t})\}_{t\geq 0}$ generated under policy $\pi$, with $a_{t}\sim\pi(\cdot\,|\,s_{t})$ and $s_{t+1}\sim P(\cdot\,|\,s_{t},a_{t})$ for all $t\geq 0$, starting from an initial state $s_{0}=s$. Intuitively, $V^{\pi}(s)$ represents the long-term reward an agent can expect when starting from state $s$ and following policy $\pi$, with future rewards geometrically discounted over time. Since immediate rewards are assumed to lie in $$, it follows that for every policy $\pi$.

<!-- chunk {"id": "body-0057", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.2 Policy, value function, Q-function, and occupancy distribution", "weight": 1.0} -->

Moreover, if the initial state is randomly drawn from some state distribution $\rho\in\Delta({\mathcal{S}})$, then we can also define the value function of policy $\pi$ under initial state distribution $\rho$ as: Q-function. Analogously, the Q-function (or action-value function) $Q^{\pi}:{\mathcal{S}}\times{\mathcal{A}}\rightarrow\mathbb{R}$ of policy $\pi$ can be defined such that: for every $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, In contrast to the value function, the Q-function conditions on not only the initial state $s_{0}=s$, but also on the initial action $a_{0}=a$, with subsequent actions drawn from $\pi$. It therefore quantifies the expected long-term return by first taking action $a$ in state $s$ and then following policy $\pi$ thereafter.

<!-- chunk {"id": "body-0058", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.2 Policy, value function, Q-function, and occupancy distribution", "weight": 1.0} -->

This function provides a natural way to compare the relative benefits of different actions in a given state. The intimate connection between the Q-function and the value function is reflected in the following identity: As is well known, there exists at least one deterministic policy, denoted by $\pi^{\star}$ throughout, that is optimal in the sense that it simultaneously maximizes $V^{\pi}(s)$ and $Q^{\pi}(s,a)$ for all state-action pairs $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$ (see, e.g., Bertsekas)). We adopt the following shorthand notation for the corresponding optimal value function and optimal Q-function: Next, we find it helpful to also introduce the discounted occupancy distributions associated with policy $\pi$, quantifying the frequencies with which each state (or state-action pair) is visited under policy $\pi$.

<!-- chunk {"id": "body-0059", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.2 Policy, value function, Q-function, and occupancy distribution", "weight": 1.0} -->

Given an initial state distribution $\rho\in\Delta(\mathcal{S})$, define the state occupancy distribution $d^{\pi}(s;\rho)$ and the state-action occupancy distribution $d^{\pi}(s,a;\rho)$ such that: for every $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, where the sample trajectory starts from $s_{0}\sim\rho$ and follows policy $\pi$ (i.e., $a_{t}\sim\pi(\cdot\,|\,s_{t})$ and $s_{t+1}\sim P(\cdot\,|\,s_{t},a_{t})$ for all $t\geq 0$). In words, these functions describe the visitation frequencies of states and state-action pairs --- with each visit discounted geometrically over time --- under a policy over an infinite horizon.

<!-- chunk {"id": "body-0060", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.2 Policy, value function, Q-function, and occupancy distribution", "weight": 1.0} -->

The prefactor $1-\gamma$ is the reciprocal of the total weight, ensuring that these distributions are normalized.

<!-- chunk {"id": "body-0061", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.2 Policy, value function, Q-function, and occupancy distribution", "weight": 1.0} -->

Correspondingly, we adopt the notation of the discounted occupancy distributions associated with the optimal deterministic policy $\pi^{\star}$, denoted by $d^{\star}$, as follows: for every $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, where the last equality in (2.9b) is valid since $\pi^{\star}$ is assumed to be deterministic. Here, we dropped the dependency on $\rho$ for notational simplicity.

<!-- chunk {"id": "body-0062", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.3 Bellman operators and Bellman equations", "weight": 1.0} -->

Central to the design and analysis of reinforcement learning algorithms are the Bellman operators and the Bellman equations, named after Richard Bellman, which we now introduce.

<!-- chunk {"id": "body-0063", "role": "body", "section": "\\\\nowfnt@font@paragraphBellman consistency operator", "weight": 1.0} -->

Given a policy $\pi$, the Bellman consistency operator $\mathcal{T}^{\pi}:\mathbb{R}^{S\times A}\rightarrow\mathbb{R}^{S\times A}$ is defined such that, for any input $Q\in\mathbb{R}^{S\times A}$, the $(s,a)$-th entry of the output $\mathcal{T}^{\pi}(Q)$ is given by Intuitively, the operator $\mathcal{T}^{\pi}$ performs a one-step lookahead: it evaluates a state--action pair $(s,a)$ by adding the immediate reward $r(s,a)$ to the discounted value of the next state--action pair, assuming that future actions are drawn from policy $\pi$.

<!-- chunk {"id": "body-0064", "role": "body", "section": "\\\\nowfnt@font@paragraphBellman consistency operator", "weight": 1.0} -->

It follows directly that the Q-function of policy $\pi$ (cf. (2.5)) is a fixed point of this Bellman consistency operator, satisfying The solution is also unique (see Bertsekas) and also (2.15)).

<!-- chunk {"id": "body-0065", "role": "body", "section": "\\\\nowfnt@font@paragraphBellman consistency operator", "weight": 1.0} -->

| Since the Bellman equations in (2.11) and (2.12a) form systems of linear equations in $Q^{\pi}$ and $V^{\pi}$, respectively, they can be solved to evaluate a given policy, provided that the transition kernel $P$ and reward function $r$ are known a priori.

<!-- chunk {"id": "body-0066", "role": "body", "section": "\\\\nowfnt@font@paragraphBellman optimality operator", "weight": 1.0} -->

We now introduce another fundamental operator, the Bellman optimality operator $\mathcal{T}$, which is also a mapping from $\mathbb{R}^{S\times A}$ to itself. Concretely, given any input $Q\in\mathbb{R}^{S\times A}$, the $(s,a)$-th entry of the output $\mathcal{T}(Q)$ is defined as In words, $\mathcal{T}(Q)(s,a)$ combines the immediate reward with the discounted expected return of the best possible action in the next state $s^{\prime}$. A fundamental property of the Bellman optimality operator is that the optimal Q-function $Q^{\star}$ (cf. (2.7)) is its unique fixed point), satisfying As we shall see momentarily, this celebrated result underpins the design of various algorithms like Q-learning.

<!-- chunk {"id": "body-0067", "role": "body", "section": "\\\\nowfnt@font@paragraphContraction of Bellman operators", "weight": 1.0} -->

A remarkable property of the above Bellman operators is $\gamma$-contraction: specifically, for any $Q_{1},Q_{2}\in\mathbb{R}^{S\times A}$, it holds that) In other words, applying either the Bellman consistency operator or the Bellman optimality operator brings two Q-functions strictly closer under the $\ell_{\infty}$ norm. This contraction property is fundamental: it ensures the uniqueness of their fixed points and enables rapid convergence of many iterative algorithms in dynamic programming and RL.

<!-- chunk {"id": "body-0068", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.4 Dynamic programming under full model specification", "weight": 1.0} -->

With the Bellman operators in place, we are now ready to introduce the classical dynamic programming algorithms for solving discounted infinite-horizon MDPs, assuming a fully known model (i.e., both the transition kernel $P$ and the rewards $r$ are available to the learner). The interested reader is referred to Bertsekas ) for in-depth discussions.

<!-- chunk {"id": "body-0069", "role": "body", "section": "\\\\nowfnt@font@paragraphPlanning", "weight": 1.0} -->

Assuming access to exact model specification (i.e., $P$ and $r$), we describe two classical algorithms for computing the optimal Q-function $Q^{\star}$ and the optimal policy $\pi^{\star}$, a task commonly referred to as planning (see Figure 2.3).

<!-- chunk {"id": "body-0070", "role": "body", "section": "\\\\nowfnt@font@paragraphPlanning", "weight": 1.0} -->

Value iteration (VI). Initialize the Q-function estimate $Q_{0}$. For each iteration $k=1,2,\ldots$, update the Q-function as with $\mathcal{T}$ the Bellman optimality operator (cf. (2.13)). In words, the Q-function estimate is refined iteratively by repeatedly applying the Bellman optimality operator to the latest Q-function estimate.

<!-- chunk {"id": "body-0071", "role": "body", "section": "\\\\nowfnt@font@paragraphPlanning", "weight": 1.0} -->

Policy iteration (PI). Initialize the policy estimate $\pi_{0}$. For each iteration $k=1,2,\ldots$, update the policy as Namely, the policy is updated by acting greedily w.r.t. the Q-function of the current policy estimate.

<!-- chunk {"id": "body-0072", "role": "body", "section": "\\\\nowfnt@font@paragraphPlanning", "weight": 1.0} -->

Encouragingly, both algorithms achieve fast linear convergence to the optimal Q-function, as asserted by the following lemma.

<!-- chunk {"id": "body-0073", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.5 Vector and matrix notation", "weight": 1.0} -->

It is also convenient to introduce several pieces of vector and matrix notation, which allow our results and analysis to be presented more compactly. Here and throughout, we allow a slight abuse of notation by letting the same symbols represent both vectors/matrices and functions, whenever it is clear from context (e.g., the notation $r$ may denote either the reward function or the corresponding reward vector). $r\in\mathbb{R}^{SA}$: a vector representing the reward function, so that its $(s,a)$-th entry is the corresponding immediate reward. $V^{\pi},V^{\star}\in\mathbb{R}^{S}$: vectors representing respectively the value function of policy $\pi$ (cf. (2.3)) and the optimal value function (cf. (2.7)).

<!-- chunk {"id": "body-0074", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.5 Vector and matrix notation", "weight": 1.0} -->

$Q^{\pi},Q^{\star}\in\mathbb{R}^{SA}$: vectors representing respectively the Q-function $Q^{\pi}$ of policy $\pi$ (cf. (2.5)) and the optimal Q-function (cf. (2.7)). $P\in\mathbb{R}^{SA\times S}$: a matrix representing the transition kernel, where its $(s,a)$-th row is a probability vector representing $P(\cdot\,|\,s,a)$. $\pi(\cdot\,|\,s)\in\mathbb{R}^{1\times A}$: a row vector $[\pi(a\,|\,s)]_{1\leq a\leq A}$ representing the action distribution induced by policy $\pi$ in state $s$.

<!-- chunk {"id": "body-0075", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.5 Vector and matrix notation", "weight": 1.0} -->

$\Pi^{\pi}\in\mathbb{R}^{S\times SA}$: a matrix associated with policy $\pi$ taking the following form $P^{\pi}\in\mathbb{R}^{SA\times SA}$ and $P_{\pi}\in\mathbb{R}^{S\times S}$: two square probability transition matrices induced by policy $\pi$ over the state-action pairs and the states, respectively, defined by $r_{\pi}\in\mathbb{R}^{S}$: a reward vector associated with policy $\pi$; namely, We further introduce several variance-related objects, which shall be used frequently in our statistical analysis.

<!-- chunk {"id": "body-0076", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.5 Vector and matrix notation", "weight": 1.0} -->

For any vector $V=[V_{i}]_{1\leq i\leq S}\in\real^{S}$, we define the vector $\mathsf{Var}_{P}(V)\in\real^{SA}$, whose $(s,a)$-th entry is given by that is, the variance of $V_{s^{\prime}}$ when $s^{\prime}$ is sampled from the probability vector $P(\cdot\,|\,s,a)$. This can be expressed compactly via matrix notation: where we recall that $a\circ b$ denotes the Hadamard product $[a_{i}b_{i}]_{1\leq i\leq S}$ (see Section 1.5). Similarly, we define, for any given policy $\pi$, The following lemma provides a perturbation bound for $\mathsf{Var}_{P}(V)$.

<!-- chunk {"id": "body-0077", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.6 Additional basic properties", "weight": 1.0} -->

Equipped with the above notation, we present a couple of basic properties that will be useful throughout.

<!-- chunk {"id": "body-0078", "role": "body", "section": "\\\\nowfnt@font@subsection2.1.6 Additional basic properties", "weight": 1.0} -->

To begin, the Bellman consistency equation (2.11) can be expressed in vector/matrix form as In addition, the Bellman optimality condition (2.14) admits a vector/matrix form as The careful reader would immediately remark that, for (2.24c) to hold, the matrix $I-\gamma P_{\pi}$ must be invertible. Fortunately, this requirement is automatically satisfied whenever $0\leq\gamma<1$. A few basic properties of this inversion are provided in the lemma below.

<!-- chunk {"id": "body-0079", "role": "body", "section": "\\\\nowfnt@font@section2.2 Finite-horizon episodic MDPs", "weight": 1.0} -->

The second class of MDPs studied extensively in this monograph is that of finite-horizon episodic MDPs, which we now introduce. In contrast to infinite-horizon MDPs, where the time step can continue indefinitely, finite-horizon episodic MDPs model problems with a predetermined number of steps in each episode.

<!-- chunk {"id": "body-0080", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.1 Basic components", "weight": 1.0} -->

A finite-horizon Markov decision process, denoted by $\mathcal{M}=\{{\mathcal{S}},{\mathcal{A}},H,P,r\}$, consists of the following key components. ${\mathcal{S}}=\{1,\dots,S\}$: a state space containing $S$ different states, akin to the infinite-horizon counterpart. ${\mathcal{A}}=\{1,\dots,A\}$: an action space comprised of $A$ distinct actions, similar to the infinite-horizon counterpart. $H$: the horizon length, which specifies the number of time steps in each episode of the MDP. This parameter dictates the planning horizon for decision-making.

<!-- chunk {"id": "body-0081", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.1 Basic components", "weight": 1.0} -->

$P=\{P_{h}\}_{1\leq h\leq H}$, with $P_{h}:{\mathcal{S}}\times{\mathcal{A}}\rightarrow\Delta({\mathcal{S}})$ denoting the transition kernel at step $h$ (namely, $P_{h}(\cdot\,|\,s,a)$ stands for the transition probability of the MDP at step $h$ when the current state-action pair is $(s,a)$). Conveniently, we introduce the following $S$-dimensional row vector for any $(s,a,h)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]$ to indicate the corresponding transition probability.

<!-- chunk {"id": "body-0082", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.1 Basic components", "weight": 1.0} -->

$r=\{r_{h}\}_{1\leq h\leq H}$, with $r_{h}:{\mathcal{S}}\times{\mathcal{A}}\rightarrow$ denoting the reward function at step $h$ (namely, $r_{h}(s,a)$ indicates the immediate reward gained at step $h$ when taking action $a$ in state $s$). Akin to the infinite-horizon setting, we assume throughout that all immediate rewards are deterministic, fully known to the learner, and lie within the interval $$.

<!-- chunk {"id": "body-0083", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.1 Basic components", "weight": 1.0} -->

Hereafter, we focus on nonstationary (i.e., time-inhomogeneous) MDPs within the finite-horizon framework, where both the transition probabilities and reward functions are allowed to vary across time steps. We are particularly interested in regimes in which the size $S$ of the state space, the size $A$ of the action space, and the horizon length $H$ are all large, reflecting the challenges inherent in high-dimensional, long-horizon RL problems.

<!-- chunk {"id": "body-0084", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.2 Policy, value function, Q-function and occupancy distribution", "weight": 1.0} -->

We next introduce the counterparts of the preceding concepts for finite-horizon episodic MDPs. Let us begin with the notion of a policy. A (possibly randomized) policy, denoted by $\pi=\{\pi_{h}\}_{1\leq h\leq H}$ with $\pi_{h}:{\mathcal{S}}\rightarrow\Delta({\mathcal{A}})$, is an action selection rule, such that $\pi_{h}(a\,|\,s)$ specifies the probability of choosing action $a$ at step $h$ when in state $s$. When $\pi$ is a deterministic policy, we again overload the notation and write $\pi_{h}(s)$ to denote the action selected by $\pi$ in state $s$ at step $h$.

<!-- chunk {"id": "body-0085", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.2 Policy, value function, Q-function and occupancy distribution", "weight": 1.0} -->

Next, we define the value function and Q-function for finite-horizon episodic MDPs. To this end, consider an episode $\{(s_{h},a_{h})\}_{1\leq h\leq H}$ with length $H$, with $s_{h}$ and $a_{h}$ denoting, respectively, the state and the action at step $h$, which serve as the basis for the definitions that follow.

<!-- chunk {"id": "body-0086", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.2 Policy, value function, Q-function and occupancy distribution", "weight": 1.0} -->

Value function. The value function of policy $\pi$ is denoted by $V^{\pi}=\{V_{h}^{\pi}\}_{1\leq h\leq H}$, where for each step $1\leq h\leq H$, $V_{h}^{\pi}:{\mathcal{S}}\rightarrow\mathbb{R}$ quantifies the expected cumulative reward from a given state when starting at step $h$ and following $\pi$ until the end of the episode.

<!-- chunk {"id": "body-0087", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.2 Policy, value function, Q-function and occupancy distribution", "weight": 1.0} -->

More precisely, we define where the expectation is over the randomness of the trajectory $\{(s_{t},a_{t})\}_{t=h}^{H}$ when policy $\pi$ is implemented (i.e., $a_{t}\sim\pi_{t}(\cdot\,|\,s_{t})$ and $s_{t+1}\sim P_{t}(\cdot\,|\,s_{t},a_{t})$ for all $t\geq h$). Moreover, if the initial state $s_{1}$ is drawn from some state distribution $\rho\in\Delta({\mathcal{S}})$, we find it convenient to define the value function of policy $\pi$ under $\rho$ as Q-function.

<!-- chunk {"id": "body-0088", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.2 Policy, value function, Q-function and occupancy distribution", "weight": 1.0} -->

In words, $Q_{h}^{\pi}(s,a)$ quantifies the remaining expected reward of taking action $a$ in state $s$ at step $h$ and then following policy $\pi$ thereafter.

<!-- chunk {"id": "body-0089", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.2 Policy, value function, Q-function and occupancy distribution", "weight": 1.0} -->

No discount factor is needed because the value function and Q-function are always finite over a finite horizon. As in the infinite-horizon setting, there always exists at least one deterministic policy that simultaneously maximizes the value function and the Q-function for all $(s,a,h)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]$). In light of this, we shall denote by $\pi^{\star}=\{\pi^{\star}_{h}\}_{1\leq h\leq H}$ an optimal deterministic policy throughout this monograph, which allows us to use $\pi^{\star}_{h}(s)$ to indicate the corresponding optimal action chosen in state $s$ at step $h$.

<!-- chunk {"id": "body-0090", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.2 Policy, value function, Q-function and occupancy distribution", "weight": 1.0} -->

The resulting optimal value function and optimal Q-function are denoted respectively by $V^{\star}=\{V^{\star}_{h}\}_{1\leq h\leq H}$ and $Q^{\star}=\{Q^{\star}_{h}\}_{1\leq h\leq H}$: Furthermore, we introduce the occupancy distributions associated with policy $\pi=\{\pi_{h}\}_{1\leq h\leq H}$, describing how often states or state-action pairs are visited at a given step. Specifically, for any step $1\leq h\leq H$, define which are conditioned on the initial state distribution $s_{1}\sim\rho$ and the event that all actions are sampled according to $\pi$.

<!-- chunk {"id": "body-0091", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.2 Policy, value function, Q-function and occupancy distribution", "weight": 1.0} -->

As a sanity check, note that at the beginning of the episode, the occupancy state distribution simply coincides with the initial state distribution, i.e., For convenience, we introduce shorthand notation for the occupancy distributions induced by the optimal deterministic policy $\pi^{\star}=\{\pi_{h}^{\star}\}_{1\leq h\leq H}$: for all $(s,a,h)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]$, where the last identity holds given that policy $\pi^{\star}$ is assumed to be deterministic.

<!-- chunk {"id": "body-0092", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.3 Bellman equations and dynamic programming", "weight": 1.0} -->

Next, we present the Bellman equations for finite-horizon MDPs, which underlie the design of classical dynamic programming algorithms.

<!-- chunk {"id": "body-0093", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.3 Bellman equations and dynamic programming", "weight": 1.0} -->

Denote the terminal value functions as $V_{H+1}^{\pi}=0$ and $Q_{H+1}^{\pi}=0$ for any policy $\pi=\{\pi_{h}\}_{1\leq h\leq H}$. For a given policy $\pi$, its associated value function and Q-function can be computed through backward recursion starting from the terminal states as follows: for each $h=H,\dots,1$, for every $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$. Intuitively, at each step $h$, the Q-value consists of two components: the immediate reward received at that step, and the expected remaining value of proceeding according to $\pi$ from the next state at step $h+1$.

<!-- chunk {"id": "body-0094", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.3 Bellman equations and dynamic programming", "weight": 1.0} -->

Analogously, given that $V_{H+1}^{\star}=0$ and $Q_{H+1}^{\star}=0$, the Bellman optimality equations assert that: for every $h=H,\ldots,1$, for every $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$.

<!-- chunk {"id": "body-0095", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.3 Bellman equations and dynamic programming", "weight": 1.0} -->

In summary, given full knowledge of the model, the above recursions --- often referred to as value iteration (VI) --- allow the finite-horizon value functions and Q-functions to be computed step by step via backward induction, starting from the terminal step and proceeding backward to $h=1$. This procedure embodies the dynamic programming principle: optimal decisions at each step can be determined by reasoning backward from the end of the episode.

<!-- chunk {"id": "body-0096", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.4 Vector and matrix notation", "weight": 1.0} -->

As in the discounted infinite-horizon setting, the following vector and matrix notation will streamline the presentation (with a slight abuse of notation). $r_{h}\in\mathbb{R}^{SA}$: a vector representing the reward function at step $h$, so that its $(s,a)$-th entry is the corresponding immediate reward at step $h$. $V_{h}^{\pi},V_{h}^{\star}\in\mathbb{R}^{S}$: vectors representing, respectively, the value function of policy $\pi$ at step $h$ (cf. (2.30)) and the optimal value function at step $h$ (cf. (2.33)).

<!-- chunk {"id": "body-0097", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.4 Vector and matrix notation", "weight": 1.0} -->

$Q_{h}^{\pi},Q_{h}^{\star}\in\mathbb{R}^{SA}$: vectors representing, respectively, the Q-function of policy $\pi$ at step $h$ (cf. (2.32)) and the optimal Q-function at step $h$ (cf. (2.33)). $P_{h}\in\mathbb{R}^{SA\times S}$: a matrix representing the probability transition kernel $P_{h}$ at step $h$, whose $(s,a)$-th row is the probability vector corresponding to $P_{h}(\cdot\,|\,s,a)$.

<!-- chunk {"id": "body-0098", "role": "body", "section": "\\\\nowfnt@font@subsection2.2.4 Vector and matrix notation", "weight": 1.0} -->

The Bellman equations (cf. (2.38) and (2.39)) can therefore be expressed compactly using the above vector and matrix notation as In addition, we introduce the notation for variances. For any vector $V=[V_{i}]_{1\leq i\leq S}\in\real^{S}$, we define the scalar quantity $\mathsf{Var}_{P_{s,a,h}}(V)\in\real$ and the vector $\mathsf{Var}_{P_{h}}(V)\in\real^{SA}$ as representing the variance of $V(s^{\prime})$ when $s^{\prime}$ is drawn according to either a single distribution $P_{s,a,h}$ or, collectively, all rows of the transition matrix $P_{h}$.

<!-- chunk {"id": "body-0099", "role": "body", "section": "\\\\nowfnt@font@section2.3 Model-based vs. model-free approaches", "weight": 1.0} -->

Thus far, our discussion has centered on the fundamentals of MDPs and on dynamic programming algorithms given complete model knowledge. While classical dynamic programming provides powerful and efficient methods for identifying optimal policies when the model is fully specified, reinforcement learning often has to contend with more challenging scenarios in which the model is unknown a priori and can only be learned from data --- either pre-collected or gathered in real time. The agent must therefore make decisions under uncertainty.

<!-- chunk {"id": "body-0100", "role": "body", "section": "\\\\nowfnt@font@section2.3 Model-based vs. model-free approaches", "weight": 1.0} -->

At a high level, there are at least two principal approaches in RL, which we describe below and illustrate in Figure 2.4.

<!-- chunk {"id": "body-0101", "role": "body", "section": "\\\\nowfnt@font@section2.3 Model-based vs. model-free approaches", "weight": 1.0} -->

Model-based RL, which decouples the learning process into two stages: a model estimation stage that estimates the transition kernel and rewards using available data, and a subsequent planning stage that applies planning algorithms on the learned model to compute near-optimal policies and values. Given the use of the meta-task of model estimation, it requires maintaining and updating the learned model from collected data.

<!-- chunk {"id": "body-0102", "role": "body", "section": "\\\\nowfnt@font@section2.3 Model-based vs. model-free approaches", "weight": 1.0} -->

Model-free RL, which circumvents the model estimation stage and seeks to learn the optimal values and policies directly. Prominent examples include Q-learning and its many variants. Compared to the model-based counterpart, it holds the promise of lower space complexity, as it avoids the need to store and update a full description of the model. Following the convention in RL theory (e.g., Strehl et al.; Jin et al. ), we classify an algorithm as model-free if its space complexity is substantially smaller than that required to represent the full model, irrespective of the number of samples collected.

<!-- chunk {"id": "body-0103", "role": "body", "section": "\\\\nowfnt@font@section2.3 Model-based vs. model-free approaches", "weight": 1.0} -->

In this work, we investigate both model-based and model-free approaches, with particular emphasis on their statistical efficiency. As the subsequent chapters will illustrate, the model-based approach is often able to achieve the best possible sample complexity, albeit at the expense of higher memory usage and computational overhead.

<!-- chunk {"id": "body-0104", "role": "body", "section": "\\\\nowfnt@font@section2.4 Concentration inequalities", "weight": 1.0} -->

Given that RL relies on learning from data, non-asymptotic concentration inequalities developed in the recent literature on high-dimensional probability and statistics play a central role in establishing tight sample complexity bounds. For this reason, we briefly review a few commonly used concentration results.

<!-- chunk {"id": "body-0105", "role": "body", "section": "\\\\nowfnt@font@section2.4 Concentration inequalities", "weight": 1.0} -->

Consider a probability transition kernel $P:{\mathcal{S}}\times{\mathcal{A}}\rightarrow\Delta({\mathcal{S}})$. Suppose that for each state-action pair $(s,a)$, we have access to $N$ independent samples drawn from $P(\cdot\,|\,s,a)$, namely, From these samples, we can naturally form an empirical estimate $\widehat{P}(\cdot\,|\,s,a)$ of the transition probability $P(\cdot\,|\,s,a)$ as follows: Taking these estimates together yields an estimate $\widehat{P}\in\mathbb{R}^{SA\times S}$ of the probability transition matrix $P$, namely, the $(s,a)$-th row of $\widehat{P}$ is given by The following concentration bound is a direct consequence of the classical Hoeffding inequality combined with the union bound.

<!-- chunk {"id": "body-0106", "role": "body", "section": "\\\\nowfnt@font@section2.5 Minimax lower bounds for multi-hypothesis testing", "weight": 1.0} -->

To assess the statistical optimality of an RL algorithm, one typically derives a statistical lower bound and then determines whether the algorithm attains it. Arguments for statistical or information-theoretic lower bounds often differ substantially from those used for upper bounds. While lower-bound techniques constitute a central topic in statistics and information theory (see, e.g., Tsybakov; Polyanskiy and Wu ), a comprehensive treatment lies beyond the scope of this monograph. Instead, we single out a simple yet remarkably powerful and versatile tool that appears frequently in lower-bound analyses: Fano's lemma. Rooted in classical information theory and originally introduced by Robert Fano, this lemma provides a principled way to quantify the intrinsic difficulty of statistical problems through information-theoretic measures.

<!-- chunk {"id": "body-0107", "role": "body", "section": "\\\\nowfnt@font@section2.5 Minimax lower bounds for multi-hypothesis testing", "weight": 1.0} -->

More specifically, suppose that there are $M+1$ probability distributions $P_{0},P_{1},\dots,P_{M}$ on a common measurable space $(\mathcal{X},\mathcal{A})$. Consider any test $\psi$ that maps from $\mathcal{X}$ to $\{0,1,\dots,M\}$, with the goal of identifying the index of the distribution generating the observed samples. The performance of such a test can be measured by its error probability under each hypothesis, namely, $P_{i}(\psi\neq i)$ for $i=0,\dots,M$. The minimax probability of error is then defined as with the infimum taken over all possible tests. In words, $p_{\mathrm{e}}$ captures the smallest achievable worst-case error probability across all hypotheses. It is also useful to define the average probability of error as follows: which measures the error probability averaged over all $M+1$ hypotheses.

<!-- chunk {"id": "body-0108", "role": "body", "section": "\\\\nowfnt@font@section2.5 Minimax lower bounds for multi-hypothesis testing", "weight": 1.0} -->

The Fano lemma provides a fundamental lower bound on the probability of error for testing among $M+1$ hypotheses; the version below follows from a straightforward adaptation of the results in Tsybakov.

<!-- chunk {"id": "body-0109", "role": "body", "section": "Remark 2.1", "weight": 1.0} -->

The Pinsker-based lower bound in Lemma 2.11 generally loses a factor of $\log M$ relative to Fano's lemma and may therefore be loose when $M$ is exponentially large. Nevertheless, it suffices for our purposes in this monograph.

<!-- chunk {"id": "body-0110", "role": "body", "section": "\\\\nowfnt@font@section2.6 Notes", "weight": 1.0} -->

While discounted infinite-horizon stationary MDPs and finite-horizon nonstationary MDPs are arguably the two most extensively studied models, several other MDP formulations have also received considerable attention in the RL literature. Examples include (i) infinite-horizon average-reward MDPs, where discounted cumulative rewards are replaced by long-run average rewards, and (ii) finite-horizon stationary MDPs, in which the transition kernels and reward functions are both time-homogeneous. Each of these models bears similarities with the ones under exposition here, yet also brings its own distinctive challenges. For further details, we refer the interested reader to the aforementioned papers and the references therein.

<!-- chunk {"id": "body-0111", "role": "body", "section": "\\\\nowfnt@font@section2.6 Notes", "weight": 1.0} -->

For broader background, we refer the interested reader to Wainwright; Fan et al.; Samworth and Shah for comprehensive treatments of high-dimensional statistics and to Vershynin; Boucheron et al. for concentration inequalities. The texts by Tsybakov; Polyanskiy and Wu; El Gamal and Raginsky provide excellent introductions to minimax lower bounds based on information-theoretic techniques.

<!-- chunk {"id": "body-0112", "role": "body", "section": "Chapter 3 RL with a generative model: the model-based approach", "weight": 1.0} -->

In this chapter, we begin our study of sample complexity in RL by first examining an idealized sampling mechanism, commonly referred to as the generative model or simulator. While this sampling mechanism is a substantial simplification of practical scenarios, it suggests a clean and tractable framework that serves as a natural first step towards understanding the fundamental statistical limits of RL. Our focus in this chapter is on model-based RL with the generative model, with the discussion of model-free algorithms deferred to Chapter 4.

<!-- chunk {"id": "body-0113", "role": "body", "section": "\\\\nowfnt@font@section3.1 Generative model or simulator", "weight": 1.0} -->

Consider first the discounted infinite-horizon stationary MDP introduced in Section 2.1. Initially studied by Kearns and Singh, a generative model---also referred to as a simulator---allows one to query any state-action pair and sample an independent state transition from the ground-truth transition kernel. More precisely, each query to the generative model with a pair $(s,a)\in\mathcal{S}\times\mathcal{A}$ returns an independent sample: Similarly, in the case of a finite-horizon nonstationary MDP, each call to the generative model with an arbitrary state-action-step tuple $(s,a,h)\in\mathcal{S}\times\mathcal{A}\times[H]$ returns an independent sample: Unless otherwise noted, we assume throughout that the reward function is fully known to the agent. This assumption can, in fact, be substantially relaxed without affecting the core insights underlying algorithm design and analysis.

<!-- chunk {"id": "body-0114", "role": "body", "section": "\\\\nowfnt@font@section3.1 Generative model or simulator", "weight": 1.0} -->

Studying RL with a generative model offers several key advantages. To begin, simulators have been developed in several applications to simulate complex, real-world environments, such as for autonomous driving, robotic systems, and game playing. Beyond their practical utility, generative models provide a clean abstraction: by allowing direct sampling from arbitrary state--action pairs, they effectively decouple learning from the need for exploration. This separation simplifies the problem and makes it easier to isolate the fundamental information bottlenecks inherent to the learning part. Overall, investigating RL under this idealistic sampling mechanism helps us distill core design principles, establish theoretical benchmarks, and understand the fundamental statistical limits of RL algorithms, which in turn guide us towards more practical and robust solutions.

<!-- chunk {"id": "body-0115", "role": "body", "section": "\\\\nowfnt@font@section3.2 Model-based policy evaluation", "weight": 1.0} -->

We begin with the fundamental task of policy evaluation, which seeks to estimate, based on the collected samples, the value function $V^{\pi}$ of a given policy $\pi$. Our focus throughout this section is on $\ell_{\infty}$-accurate estimation: given a target accuracy level $\varepsilon>0$, the aim is to find an estimate $\widehat{V}^{\pi}$ that is $\varepsilon$-accurate uniformly over every state $s$, namely, Recall our assumption that all immediate rewards reside within $$, and hence the value function falls within the range $\big(0,\frac{1}{1-\gamma}\big]$. This implies that the range of the target accuracy level $\varepsilon$ should be set to $\varepsilon\in\big[0,\frac{1}{1-\gamma}\big]$.

<!-- chunk {"id": "body-0116", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.1 A plug-in approach", "weight": 1.0} -->

In view of classical Bellman equations (cf. (2.12)), the value function of policy $\pi$ satisfies (see (2.24c)) which depends upon the transition kernel $P_{\pi}$ induced by $\pi$ over the state space ${\mathcal{S}}$ (see (2.19)), the reward function $r_{\pi}$ induced by $\pi$ (see (2.20)), and the discount factor $\gamma$. Since the only unknown component of the model in our setting is the transition kernel $P_{\pi}\in\mathbb{R}^{S\times S}$, a natural strategy for policy evaluation is the "plug-in" approach, which starts by estimating $P_{\pi}$, followed by computation of the value function associated with the learned transition kernel $\widehat{P}_{\pi}$. This two-stage paradigm, which separates model estimation from value estimation, is dubbed as the model-based approach.

<!-- chunk {"id": "body-0117", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.1 A plug-in approach", "weight": 1.0} -->

More formally, the model-based policy evaluation algorithm in the presence of a generative model can be described as: Model estimation. For each $s\in{\mathcal{S}}$, draw $N$ independent samples from the generative model: with $P_{\pi}(\cdot\,|\,s)$ defined in (2.2), and compute the empirical transition kernel from state $s$ as: In words, $\widehat{P}_{\pi}(s^{\prime}\,|\,s)$ counts the empirical frequency of transitions from state $s$ to state $s^{\prime}$.

<!-- chunk {"id": "body-0118", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.1 A plug-in approach", "weight": 1.0} -->

Value estimation. Compute the value function estimate as It is self-evident that the total number of samples drawn in the above model-based algorithm is $N^{\mathsf{total}}\coloneqq NS$.

<!-- chunk {"id": "body-0119", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.1 A plug-in approach", "weight": 1.0} -->

1 input: sample size per state N, discount factor γ, reward function rπ induced by policy π. /* model estimation based on samples. */3 draw N independent samples s(i)(s) ∼ Pπ(⋅ | s) (cf. (2.2)). /* value estimation using the empirical model. */Algorithm 1: Model-based policy evaluation with a simulator

<!-- chunk {"id": "body-0120", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.2 Theoretical guarantees", "weight": 1.0} -->

Despite its conceptual and algorithmic simplicity, the model-based policy evaluation algorithm described in Algorithm 1 turns out to achieve a form of statistical optimality in the generative model setting; namely, no other algorithms can outperform its sample complexity in a minimax sense, except possibly up to logarithmic factors. To formalize this, we first present an upper bound on the sample complexity of Algorithm 1 in the theorem below, and defer the discussion of a matching lower bound to Section 3.4.

<!-- chunk {"id": "body-0121", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.3 Analysis: a first attempt", "weight": 1.0} -->

We begin with an initial attempt at bounding the value estimation error for Algorithm 1. This analysis strategy is straightforward yet yields a suboptimal bound.

<!-- chunk {"id": "body-0122", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.3 Analysis: a first attempt", "weight": 1.0} -->

Concretely, let us begin by deriving a simple characterization of the value estimation error. The Bellman equation (2.24b) tells us that which taken together with (3.4 ‣ \nowfnt@font@subsection3.2.1 A plug-in approach ‣ \nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) implies that Invoke (3.6) to decompose the value estimation error as While controlling $(I-\gamma\widehat{P}_{\pi})^{-1}$ can be somewhat challenging, the other term $(\widehat{P}_{\pi}-P_{\pi})V^{\pi}$ can be readily handled by standard concentration inequalities. Specifically, applying the Bernstein-style inequality in Lemma 2.5.

<!-- chunk {"id": "body-0123", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.3 Analysis: a first attempt", "weight": 1.0} -->

‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") with $A=1$ and a single vector fixed $V^{\pi}$ shows that, with probability at least $1-\delta$, for some universal constant $C_{0}>0$, where $1_{S}\in\mathbb{R}^{S}$ is the all-one vector.

<!-- chunk {"id": "body-0124", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.3 Analysis: a first attempt", "weight": 1.0} -->

Regarding the term $(I-\gamma\widehat{P}_{\pi})^{-1}$, it follows from Lemma 2.3 that $(I-\gamma\widehat{P}_{\pi})^{-1}$ is a nonnegative matrix and obeys Combining these properties with (3.7) and (3.8) shows that occurs with probability exceeding $1-\delta$.

<!-- chunk {"id": "body-0125", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.3 Analysis: a first attempt", "weight": 1.0} -->

We then attempt to bound $(I-\gamma\widehat{P}_{\pi})^{-1}$ and $\sqrt{\mathsf{Var}_{P_{\pi}}(V^{\pi})}$ separately: where the penultimate relation arises from Lemma 2.3, and the last line is valid since $\mathsf{Var}_{q}(V^{\pi})\leq\mathbb{E}_{q}[V^{\pi}\circ V^{\pi}]\leq(1-\gamma)^{-2}$ for any probability distribution $q$. Substituting the above result into (3.7) and (3.10) and applying the basic inequality $\|V^{\pi}\|_{\infty}\leq(1-\gamma)^{-1}$ give with probability exceeding $1-\delta$.

<!-- chunk {"id": "body-0126", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.3 Analysis: a first attempt", "weight": 1.0} -->

The high-probability bound (3.12) reveals that: in order to attain $\varepsilon$-accurate value estimation (in an $\ell_{\infty}$ sense), it suffices to draw samples per state from the generative model. Nevertheless, this simple analysis incurs an extra multiplicative factor of $\frac{1}{1-\gamma}$ compared to the result stated in Theorem 3.1. ‣ \nowfnt@font@subsection3.2.2 Theoretical guarantees ‣ \nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"), thus falling short of tightness for problems with long effective horizons.

<!-- chunk {"id": "body-0127", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.3 Analysis: a first attempt", "weight": 1.0} -->

Upon closer inspection, the separate treatment of $(I-\gamma\widehat{P}_{\pi})^{-1}$ and $\sqrt{\mathsf{Var}_{P_{\pi}}(V^{\pi})}$ overlooks their intimate connection that could allow for tighter control. Furthermore, we have not fully exploited the variance structure in (3.8); only crude upper bounds are applied. These factors together account for the suboptimality of the above analysis.

<!-- chunk {"id": "body-0128", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.4 Analysis: a second attempt", "weight": 1.0} -->

We now refine our analysis for the value estimation error of interest, leveraging the interaction between $(I-\gamma\widehat{P}_{\pi})^{-1}$ and $\sqrt{\mathsf{Var}_{P_{\pi}}(V^{\pi})}$, as well as the underlying variance structure. To simplify the presentation and concentrate our discussion on the main term, we first note --- without a formal proof --- that, for $N$ large enough, This motivates us to control $(I-\gamma P_{\pi})^{-1}\sqrt{\mathsf{Var}_{P_{\pi}}(V^{\pi})}$.

<!-- chunk {"id": "body-0129", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.4 Analysis: a second attempt", "weight": 1.0} -->

Recall from Lemma 2.3 that $(I-\gamma P_{\pi})^{-1}$ is a nonnegative matrix with each row summing to $\frac{1}{1-\gamma}$, thus indicating that $(1-\gamma)(I-\gamma P_{\pi})^{-1}$ is a valid probability transition matrix. This inspires one to push $(I-\gamma P_{\pi})^{-1}$ into the square root operator, yielding Here, we apply Jensen's inequality: for any probability vector $q$ and any nonnegative random variable $v$, it holds that $\mathbb{E}_{q}[\sqrt{v}]\leq\sqrt{\mathbb{E}_{q}[v]}$.

<!-- chunk {"id": "body-0130", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.4 Analysis: a second attempt", "weight": 1.0} -->

To better exploit the underlying variance structure, rewrite and upper-bound $\mathsf{Var}_{P_{\pi}}(V^{\pi})$ (cf. (2.23)) as follows: where the second line applies the Bellman equation $V^{\pi}=r_{\pi}+\gamma P_{\pi}V^{\pi}$ (cf. (2.24b)). This yields a simple upper bound on $(I-\gamma P_{\pi})^{-1}\mathsf{Var}_{P_{\pi}}(V^{\pi})$: where the last line uses (2.24c). Taking this together with (3.13) yields Substituting this into (3.7) and (3.10), and using the basic fact that $\|V^{\pi}\|_{\infty}\leq\frac{1}{1-\gamma}$, we arrive at provided that $N$ is sufficiently large.

<!-- chunk {"id": "body-0131", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.4 Analysis: a second attempt", "weight": 1.0} -->

This reveals that $\varepsilon$-accurate value estimation is attainable --- at least in the asymptotic regime with $N$ (resp. $\varepsilon$) approaching infinity (resp. 0) --- when the sample size per state exceeds the following order thereby matching the advertised result in Theorem 3.1. ‣ \nowfnt@font@subsection3.2.2 Theoretical guarantees ‣ \nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective").

<!-- chunk {"id": "body-0132", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.4 Analysis: a second attempt", "weight": 1.0} -->

However, an obvious limitation of the above analysis stems from the stringent requirement in $N$: the sharpness of the above analysis is only guaranteed for very large $N$. Additional efforts are needed to extend the claimed results to the data-limited regime, i.e., the situation where $\varepsilon$ is not exceedingly small.

<!-- chunk {"id": "body-0133", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.5 Sharp analysis: proof of Theorem 3.1. ‣ \\nowfnt@font@subsection3.2.2 Theoretical guarantees ‣ \\nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

In order to further improve the analysis strategy outlined in Section 3.2.4, a key step lies in controlling the following term: as it determines the range of $N$ within which optimality can be achieved. Interestingly, the analyses presented in Sections 3.2.3 and 3.2.4 already shed light on how to handle this term. More specifically, if we express the value estimation error as according to the Bellman equation (2.24c), then the term (3.16) can be interpreted as a sort of value estimation error with the reward function taken to be $r^{}=\sqrt{\mathsf{Var}_{P_{\pi}}(V^{\pi})}$, which can be tackled using arguments in Section 3.2.4. However, applying this approach results in a similar issue: the need to bound an even "higher-order" term with $V^{}\coloneqq(I-\gamma P_{\pi})^{-1}r^{}$.

<!-- chunk {"id": "body-0134", "role": "body", "section": "\\\\nowfnt@font@subsection3.2.5 Sharp analysis: proof of Theorem 3.1. ‣ \\nowfnt@font@subsection3.2.2 Theoretical guarantees ‣ \\nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

Motivated by this line of thought, we propose a recursive analysis approach, with the aim of controlling the residual terms in an increasingly more refined fashion.

<!-- chunk {"id": "body-0135", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: recursive construction of auxiliary rewards and values", "weight": 1.0} -->

To apply the above recursive arguments, construct a sequence of auxiliary "reward" and "value" functions recursively: As an immediate consequence of inequality (3.15), we can readily establish an entrywise bound on $V^{(l)}$ for any $l>1$: where the last line holds since $\|V^{\pi}\|_{\infty}\leq\frac{1}{1-\gamma}$.

<!-- chunk {"id": "body-0136", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: establishing a recursion for $\\widehat{V}^{(l)}-V^{(l)}$", "weight": 1.0} -->

Equipped with the above notation, we observe that, for any $l\geq 0$, where the second line follows from the identity $\big(I-\gamma P_{\pi}\big)V^{(l)}=r^{(l)}$ (see the construction (3.17a)).

<!-- chunk {"id": "body-0137", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: establishing a recursion for $\\widehat{V}^{(l)}-V^{(l)}$", "weight": 1.0} -->

The Bernstein inequality in Lemma 2.5. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") together with the union bound asserts that, with probability exceeding $1-\delta$, one has uniformly for all $0\leq l\leq m$, where $m$ is some large enough integer to be specified shortly, and $\beta_{1}=C_{0}\log\frac{Sm}{\delta}$ for some large enough constant $C_{0}>0$. Combining this result with (3.20-𝑉^(𝑙). ‣ \nowfnt@font@subsection3.2.5 Sharp analysis: proof of Theorem 3.1 ‣ \nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) reveals that with probability exceeding $1-\delta$.

<!-- chunk {"id": "body-0138", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: establishing a recursion for $\\widehat{V}^{(l)}-V^{(l)}$", "weight": 1.0} -->

Here, (i) follows since $\big(I-\gamma\widehat{P}_{\pi}\big)^{-1}$ is a nonnegative matrix, (ii) comes from (3.21-𝑉^(𝑙). ‣ \nowfnt@font@subsection3.2.5 Sharp analysis: proof of Theorem 3.1 ‣ \nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and the triangle inequality, (iii) arises from the definitions of $r^{(l)}$, $V^{(l)}$ and $\widehat{V}^{(l)}$, while (iv) is a consequence of (3.18). Crucially, inequality (3.23-𝑉^(𝑙).

<!-- chunk {"id": "body-0139", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: establishing a recursion for $\\widehat{V}^{(l)}-V^{(l)}$", "weight": 1.0} -->

‣ \nowfnt@font@subsection3.2.5 Sharp analysis: proof of Theorem 3.1 ‣ \nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) establishes a recursive relation that enables a sharp upper bound analysis.

<!-- chunk {"id": "body-0140", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: upper bounding via the above recursion", "weight": 1.0} -->

for notational simplicity. Combining inequalities (3.19) and (3.23-𝑉^(𝑙). ‣ \nowfnt@font@subsection3.2.5 Sharp analysis: proof of Theorem 3.1 ‣ \nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) shows that with probability at least $1-\delta$, holds for all $0\leq l<m$. Apply this relation recursively and combine terms to arrive at leaving us with two terms to control.

<!-- chunk {"id": "body-0141", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: controlling quantity $\\alpha_{1}$", "weight": 1.0} -->

To bound quantity $\alpha_{1}$, we invoke identity (3.22-𝑉^(𝑙). ‣ \nowfnt@font@subsection3.2.5 Sharp analysis: proof of Theorem 3.1 ‣ \nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) to obtain where the last inequality uses the basic fact $\|\big(I-\gamma\widehat{P}_{\pi}\big)^{-1}\|_{1}=\frac{1}{1-\gamma}$ (cf. (2.26c)) as well as the elementary relation $\mathsf{Var}_{P_{\pi}}\big[V^{(m)}\big]\leq\big\|V^{(m)}\big\|^{2}_{\infty}$.

<!-- chunk {"id": "body-0142", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: controlling quantity $\\alpha_{1}$", "weight": 1.0} -->

This combined with inequality (3.19) yields where the last line holds as long as $N>\frac{2e^{2}}{1-\gamma}\beta_{1}$.

<!-- chunk {"id": "body-0143", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: controlling quantity $\\alpha_{2}$", "weight": 1.0} -->

Regarding quantity $\alpha_{2}$, we note that $b_{1}b_{3}\leq 1/2$ holds as long as $N\geq 64\beta_{1}/(1-\gamma)$. Summing the terms of the geometric sequence leads to which taken collectively with the bound $\|V^{}\|_{\infty}\leq\frac{1}{1-\gamma}$ gives provided that $N\geq\frac{64\beta_{1}}{1-\gamma}$.

<!-- chunk {"id": "body-0144", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 6: putting all this together", "weight": 1.0} -->

Taking inequalities (3.25), (3.26) and (3.27) together shows that, with probability at least $1-\delta$, holds as long as $N\geq\frac{64\beta_{1}}{1-\gamma}$. To finish up, set $m=\lceil\log(\frac{e}{1-\gamma})\rceil$ to derive with probability exceeding $1-\delta$, provided that $N\geq\frac{\beta_{1}}{1-\gamma}$. This concludes the proof by recalling that $\beta_{1}=C_{0}\log(\frac{Sm}{\delta})$ and $m=\lceil\log(\frac{e}{1-\gamma})\rceil$.

<!-- chunk {"id": "body-0145", "role": "body", "section": "\\\\nowfnt@font@section3.3 Model-based policy learning", "weight": 1.0} -->

Having established the effectiveness of the model-based approach for policy evaluation, we now turn attention to model-based policy learning, which seeks to identify a policy that approximately maximizes the value function based on the data samples at hand. To be precise, suppose that the action space ${\mathcal{A}}$ contains $A\geq 2$ actions, then for any target accuracy level $\varepsilon>0$, the aim of policy learning is to compute an $\varepsilon$-accurate policy ${\pi}_{\mathsf{est}}$ obeying Akin to the policy evaluation case, the meaningful range of target precision level $\varepsilon$ is $\varepsilon\in\big(0,\frac{1}{1-\gamma}\big]$. Naturally, one would hope to achieve policy learning using as few samples as possible.

<!-- chunk {"id": "body-0146", "role": "body", "section": "\\\\nowfnt@font@subsection3.3.1 Algorithms", "weight": 1.0} -->

A model-based policy learning algorithm typically starts by constructing an empirical MDP $\widehat{\mathcal{M}}$ based on all collected data samples, mirroring what is used in model-based policy evaluation. The empirical model is then fed into the Bellman recursion --- via methods such as policy iteration and value iteration introduced in Section 2.1.4 --- to derive the optimal policy for the empirical model.

<!-- chunk {"id": "body-0147", "role": "body", "section": "\\\\nowfnt@font@paragraphA model-based approach", "weight": 1.0} -->

For concreteness, let us describe below the most natural version of the model-based policy learning algorithm.

<!-- chunk {"id": "body-0148", "role": "body", "section": "\\\\nowfnt@font@paragraphA model-based approach", "weight": 1.0} -->

Model estimation. For each state-action pair $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, draw $N$ independent samples from the generative model: and construct an empirical transition kernel $\widehat{P}$ as follows In words, $\widehat{P}(s^{\prime}\,|\,s,a)$ records the empirical frequency of transitions from $(s,a)$ to state $s^{\prime}$. This leads to an empirical MDP $\widehat{\mathcal{M}}=({\mathcal{S}},{\mathcal{A}},\widehat{P},r,\gamma)$ constructed from the data samples.

<!-- chunk {"id": "body-0149", "role": "body", "section": "\\\\nowfnt@font@paragraphA model-based approach", "weight": 1.0} -->

Planning. Compute an optimal (deterministic) policy of the empirical MDP $\widehat{\mathcal{M}}$, using, e.g., policy iteration (see Section 2.1.4). Here and below, $\widehat{V}^{\pi}$ denotes the value function of policy $\pi$ in the empirical MDP $\widehat{\mathcal{M}}$.

<!-- chunk {"id": "body-0150", "role": "body", "section": "\\\\nowfnt@font@paragraphA model-based approach", "weight": 1.0} -->

See Algorithm 2 for the full procedure, and Figure 3.1 for an illustration. Clearly, the total number of samples collected in the above algorithm is given by $N^{\mathsf{total}}\coloneqq NSA$.

<!-- chunk {"id": "body-0151", "role": "body", "section": "\\\\nowfnt@font@paragraphA model-based approach", "weight": 1.0} -->

1 input: discount factor γ, reward function r, sample size per state-action pair N. /* model estimation based on samples. */3 draw N independent samples $s^{(i)}(s,a)\overset{\mathrm{i.i.d.}}{\sim}P(\cdot\,|\,s,a)$. /* planning w.r.t. the empirical model. */5 output π̂⋆ as an optimal (deterministic) policy of the MDP $\widehat{\mathcal{M}}=({\mathcal{S}},{\mathcal{A}},\widehat{P},r,\gamma)$. Algorithm 2: Model-based policy learning with a simulator

<!-- chunk {"id": "body-0152", "role": "body", "section": "\\\\nowfnt@font@subsection3.3.2 Theoretical guarantees", "weight": 1.0} -->

We now state the sample complexity guarantee for the model-based method in Algorithm 2. Sharp analyses for model-based policy learning under the generative model that cover the full range of $\varepsilon$ were first developed by Li et al.; their analyses apply to a perturbed version of Algorithm 2, in which the reward function is randomly perturbed. More recently, Zurek and Chen showed that reward perturbation is unnecessary. The guarantee below is established through a refinement of the analysis in Li et al..

<!-- chunk {"id": "body-0153", "role": "body", "section": "\\\\nowfnt@font@subsection3.3.3 Analysis: a first attempt", "weight": 1.0} -->

We now proceed to establish performance guarantees for policy learning. Note that it suffices to analyze the suboptimality (3.31a). ‣ \nowfnt@font@subsection3.3.2 Theoretical guarantees ‣ \nowfnt@font@section3.3 Model-based policy learning ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) of $\widehat{\pi}^{\star}$ w.r.t. value functions. Clearly, if (3.31a). ‣ \nowfnt@font@subsection3.3.2 Theoretical guarantees ‣ \nowfnt@font@section3.3 Model-based policy learning ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) can be established, then the Bellman equation gives as claimed in (3.31b).

<!-- chunk {"id": "body-0154", "role": "body", "section": "\\\\nowfnt@font@subsection3.3.3 Analysis: a first attempt", "weight": 1.0} -->

‣ \nowfnt@font@subsection3.3.2 Theoretical guarantees ‣ \nowfnt@font@section3.3 Model-based policy learning ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")).

<!-- chunk {"id": "body-0155", "role": "body", "section": "\\\\nowfnt@font@subsection3.3.3 Analysis: a first attempt", "weight": 1.0} -->

In this subsection, we begin by examining the performance of the model-based policy learning algorithm in Algorithm 2. We first present a simple approach to establishing asymptotically optimal statistical guarantees (for large enough $N$) for Algorithm 2, albeit at the cost of a significant burn-in requirement. For simplicity, in this subsection we assume (without providing a formal proof) that which holds in the asymptotic regime as $N\rightarrow\infty$, but still leaves substantial room for improvement from a non-asymptotic perspective. In Section 3.3.4, we will relax this assumption (and the large-$N$ requirement) and extend the analysis all the way to the most sample-limited regime.

<!-- chunk {"id": "body-0156", "role": "body", "section": "\\\\nowfnt@font@subsection3.3.3 Analysis: a first attempt", "weight": 1.0} -->

Before proceeding, let us introduce some useful notation: $\widehat{V}^{\pi}$ and $\widehat{Q}^{\pi}$: the value function and Q-function of policy $\pi$ in the empirical MDP $\widehat{\mathcal{M}}$, respectively; $\widehat{\pi}^{\star}$: an optimal deterministic policy of $\widehat{\mathcal{M}}$ (returned by Algorithm 2); $\widehat{V}^{\star}\coloneqq\widehat{V}^{\widehat{\pi}^{\star}}$ and $\widehat{Q}^{\star}\coloneqq\widehat{Q}^{\widehat{\pi}^{\star}}$: the optimal value function and optimal Q-function in $\widehat{\mathcal{M}}$.

<!-- chunk {"id": "body-0157", "role": "body", "section": "\\\\nowfnt@font@subsection3.3.3 Analysis: a first attempt", "weight": 1.0} -->

To bound the suboptimality of $\widehat{\pi}^{\star}$ in terms of the value function, we start with the following elementary decomposition: where the last line follows since $\widehat{\pi}^{\star}=\arg\max_{\pi}\widehat{V}^{\pi}$ and hence $\widehat{V}^{{\pi}^{\star}}\leq\widehat{V}^{\widehat{\pi}^{\star}}$. We are thus left with two terms to control (see (3.35)), both of which are concerned with certain policy evaluation errors (i.e., the policy evaluation errors w.r.t. ${\pi}^{\star}$ and $\widehat{\pi}^{\star}$).

<!-- chunk {"id": "body-0158", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: controlling $V^{{\\pi}^{\\star}}-\\widehat{V}^{{\\pi}^{\\star}}$", "weight": 1.0} -->

Given that $\pi^{\star}$ is the optimal policy of the true MDP and hence independent of the data, we can readily accomplish this step by invoking the policy evaluation result presented in Theorem 3.1. ‣ \nowfnt@font@subsection3.2.2 Theoretical guarantees ‣ \nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"). Specifically, taking $\pi=\pi^{\star}$ in the analysis of Theorem 3.1.

<!-- chunk {"id": "body-0159", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: controlling $V^{{\\pi}^{\\star}}-\\widehat{V}^{{\\pi}^{\\star}}$", "weight": 1.0} -->

‣ \nowfnt@font@subsection3.2.2 Theoretical guarantees ‣ \nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") (see (3.28)) shows that, with probability at least $1-\delta$, as long as $N\geq\frac{c_{2}\log(\frac{S}{\delta(1-\gamma)})}{1-\gamma}$, where $c_{1},c_{2}>0$ are universal constants.

<!-- chunk {"id": "body-0160", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: controlling $\\widehat{V}^{\\widehat{\\pi}^{\\star}}-V^{\\widehat{\\pi}^{\\star}}$", "weight": 1.0} -->

Bounding the policy evaluation error $\widehat{V}^{\widehat{\pi}^{\star}}-V^{\widehat{\pi}^{\star}}$ is, however, substantially more complex than bounding $V^{{\pi}^{\star}}-\widehat{V}^{{\pi}^{\star}}$. The complexity stems from the intricate statistical dependency between $\widehat{\pi}^{\star}$ and the data samples, rendering Theorem 3.1. ‣ \nowfnt@font@subsection3.2.2 Theoretical guarantees ‣ \nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") inapplicable. We present here an argument valid in the asymptotic regime as $N\rightarrow\infty$.

<!-- chunk {"id": "body-0161", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: controlling $\\widehat{V}^{\\widehat{\\pi}^{\\star}}-V^{\\widehat{\\pi}^{\\star}}$", "weight": 1.0} -->

Since this approach is relatively loose in the non-asymptotic regime --- and will be sharpened in Section 3.3.4 --- we omit the control of second-order (or higher-order) terms here in order to streamline the presentation and better highlight the main ideas.

<!-- chunk {"id": "body-0162", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: controlling $\\widehat{V}^{\\widehat{\\pi}^{\\star}}-V^{\\widehat{\\pi}^{\\star}}$", "weight": 1.0} -->

Note that the Bellman equation (2.24c) implies that where we remind the readers of the matrix notation $P_{\pi}$ and $r_{\pi}$ in (2.19) and (2.20), respectively. Informally, the first term in (3.38) is easier to cope than its counterpart in (3.37), since $V^{{\pi}^{\star}}$ is a fixed vector independent from $\widehat{P}$; meanwhile, the last term in (3.38) can be regarded as a second-order term (as it involves both $\widehat{P}-P$ and $V^{\widehat{\pi}^{\star}}-V^{{\pi}^{\star}}$), and is therefore expected to be asymptotically negligible as $N\rightarrow\infty$, a key observation that yields (3.39).

<!-- chunk {"id": "body-0163", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: controlling $\\widehat{V}^{\\widehat{\\pi}^{\\star}}-V^{\\widehat{\\pi}^{\\star}}$", "weight": 1.0} -->

To bound (3.39), it is first seen from (2.19) and the Bernstein inequality in Lemma 2.5. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") that, with probability greater than $1-\delta$, where the penultimate line holds since $\|V^{{\pi}^{\star}}\|_{\infty}\leq\frac{1}{1-\gamma}$, and in the last line we omit the higher-order term proportional to $1/N$ (as the other term scales with $1/\sqrt{N}$).

<!-- chunk {"id": "body-0164", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: controlling $\\widehat{V}^{\\widehat{\\pi}^{\\star}}-V^{\\widehat{\\pi}^{\\star}}$", "weight": 1.0} -->

In view of the non-negativity of $\big(I-\gamma\widehat{P}_{\widehat{\pi}^{\star}}\big)^{-1}$ (cf. Lemma 2.3), it follows from (3.40) that with probability exceeding $1-\delta$, where the approximation in the second and the fourth lines relies on the assumption (3.34) (and hence $V^{\widehat{\pi}^{\star}}\approx V^{{\pi}^{\star}}$), and the last line invokes (3.15) and the basic property $\|V^{\widehat{\pi}^{\star}}\|_{\infty}\leq\frac{1}{1-\gamma}$. We remark that the approximation in (3.41) serves to align the policy associated with the value function and the one associated with the transition kernel, thereby enabling the application of (3.15).

<!-- chunk {"id": "body-0165", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: controlling $\\widehat{V}^{\\widehat{\\pi}^{\\star}}-V^{\\widehat{\\pi}^{\\star}}$", "weight": 1.0} -->

It is worth emphasizing that the use of property (3.15) here is crucial for obtaining the asymptotically sharp bound, as it carefully leverages the underlying variance structure to sharpen the horizon dependency.

<!-- chunk {"id": "body-0166", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: putting all this together", "weight": 1.0} -->

To finish up, substituting (3.36), (3.39) and (3.42) into (3.35), we can conclude that holds with high probability when $N\rightarrow\infty$.

<!-- chunk {"id": "body-0167", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: putting all this together", "weight": 1.0} -->

Nevertheless, while the arguments above --- similar in spirit to those used in Azar et al. --- suffice to establish the desirable statistical bound for the model-based algorithm asymptotically, they rely on an excessively large sample size requirement on $N$; for instance, working out the full details may require $N$ to be at least polynomial in $S$. To overcome this limitation, a substantially more refined analysis strategy is needed, which we introduce next.

<!-- chunk {"id": "body-0168", "role": "body", "section": "\\\\nowfnt@font@subsection3.3.4 Sharp analysis for Theorem 3.2 ). ‣ \\nowfnt@font@subsection3.3.2 Theoretical guarantees ‣ \\nowfnt@font@section3.3 Model-based policy learning ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\"): leave-one-out analysis", "weight": 1.0} -->

We now present a refined analysis for establishing sharp statistical bounds for $\big\|V^{\star}-V^{\widehat{\pi}^{\star}}\big\|_{\infty}$. In light of the decomposition (3.35) and the bound (3.36), it suffices to derive a tight bound on $\|\widehat{V}^{\widehat{\pi}^{\star}}-V^{\widehat{\pi}^{\star}}\|_{\infty}$ that remains valid even when $N$ is small or moderately sized.

<!-- chunk {"id": "body-0169", "role": "body", "section": "\\\\nowfnt@font@paragraphLeave-one-out analysis: key ideas", "weight": 1.0} -->

As alluded to previously, the most challenging part for bounding $\|\widehat{V}^{\widehat{\pi}^{\star}}-V^{\widehat{\pi}^{\star}}\|_{\infty}$ lies in coping with the intricate statistical dependency between ${\widehat{\pi}^{\star}}$ and $\widehat{P}$. To better illustrate this issue, we use the following alternative form of the value-estimation identity in (3.37):

<!-- chunk {"id": "body-0170", "role": "body", "section": "Remark 3.1", "weight": 1.0} -->

The decomposition (3.43) differs from the one used in Li et al., namely, (3.37). The alternative form adopted here is particularly well suited to the leave-one-out argument developed below and, together with a self-bounding variance analysis, avoids the separation and reward-perturbation arguments used in Li et al..

<!-- chunk {"id": "body-0171", "role": "body", "section": "Remark 3.1", "weight": 1.0} -->

Notably, given that both $\widehat{\pi}^{\star}$ and $\widehat{V}^{\star}$ depend on the empirical transition kernel $\widehat{P}$, one cannot directly invoke the Bernstein inequality (or other standard concentration inequalities) to control the relevant quantity To remedy this issue, we resort to a powerful decoupling technique known as the "leave-one-out analysis". Originally developed in the high-dimensional probability and statistics literature (e.g., El Karoui; Ma et al.; Chen et al.), the leave-one-out analysis was first introduced to RL theory by Agarwal et al., and later on refined by Li et al. to sharpen the sample complexity analysis. At a high level, this approach consists of the following key ingredients: Construction of leave-one-out auxiliary MDPs. For each state $s$, construct a finite collection of auxiliary MDPs whose transition kernels coincide with the original empirical kernel $\widehat{P}$, except that all transition rows associated with state $s$ are replaced by absorbing transitions.

<!-- chunk {"id": "body-0172", "role": "body", "section": "Remark 3.1", "weight": 1.0} -->

The reward at state $s$ is adjusted through a scalar parameter $u$. We refer to these MDPs as "leave-one-out MDPs", as each of them effectively drops one block of data samples associated with state $s$ when estimating the transition kernel.

<!-- chunk {"id": "body-0173", "role": "body", "section": "Remark 3.1", "weight": 1.0} -->

Stability of optimal value functions. Since leave-one-out auxiliary MDPs represent a slight perturbation of the original empirical MDP, at least one of the resulting optimal value functions is often expected to be exceedingly close to the optimal value function of the original empirical MDP. This reflects a form of "stability" in leave-one-out perturbations, a property typically required in leave-one-out decoupling arguments.

<!-- chunk {"id": "body-0174", "role": "body", "section": "Remark 3.1", "weight": 1.0} -->

Harnessing local statistical independence in leave-one-out MDPs. Since a leave-one-out MDP is built without samples collected, say, state $s$, it is independent of the empirical transition vector $\widehat{P}_{s,a}$ for every $a\in{\mathcal{A}}$. As a result, the $(s,a)$-th component of the term $\big(\widehat{P}-P\big)\widehat{V}^{\star}$ can be bounded using the following observation Such independence enables the application of standard concentration inequalities to control (3.44), which is crucial in analyzing (3.43) despite complicated statistical dependency.

<!-- chunk {"id": "body-0175", "role": "body", "section": "Remark 3.1", "weight": 1.0} -->

In what follows, we present a proof that formalizes the above high-level ideas.

<!-- chunk {"id": "body-0176", "role": "body", "section": "\\\\nowfnt@font@paragraphPreliminaries: absorbing MDPs with identical optimal value functions", "weight": 1.0} -->

Before diving into the main analysis, we first explain how, given any MDP $\mathcal{M}=({\mathcal{S}},{\mathcal{A}},P,r,\gamma)$, one can construct an absorbing MDP while preserving the same optimal value function.

<!-- chunk {"id": "body-0177", "role": "body", "section": "\\\\nowfnt@font@paragraphPreliminaries: absorbing MDPs with identical optimal value functions", "weight": 1.0} -->

Concretely, consider any state $s$ and any scalar $u\in[0,1/(1-\gamma)]$. We construct an auxiliary MDP with the same state space ${\mathcal{S}}$, action space ${\mathcal{A}}$ and discount factor $\gamma$ --- denoted by $\mathcal{M}_{s,u}$ --- that resembles the original MDP $\mathcal{M}$ except that state $s$ becomes absorbing under every action. More precisely, its transition kernel is taken to be where the first two lines in (3.45) ensure that state $s$ is absorbing under every action $a$. Meanwhile, the reward function of $\mathcal{M}_{s,u}$ --- denoted by $r_{\mathcal{M}_{s,u}}$ --- is given by so that the immediate rewards coincide with those of $\mathcal{M}$ everywhere except at state $s$.

<!-- chunk {"id": "body-0178", "role": "body", "section": "\\\\nowfnt@font@paragraphPreliminaries: absorbing MDPs with identical optimal value functions", "weight": 1.0} -->

For notational convenience, let $V^{\star}_{s,u}$ represent the optimal value function in $\mathcal{M}_{s,u}$. Since the immediate rewards remain in $$, one has By properly choosing $u$, we can ensure that $\mathcal{M}_{s,u}$ and $\mathcal{M}$ share the same optimal value function, as formalized in the following lemma.

<!-- chunk {"id": "body-0179", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing leave-one-out auxiliary MDPs", "weight": 1.0} -->

As alluded to previously, the leave-one-out analysis employed here requires constructing a collection of leave-one-out auxiliary MDPs. Concretely, for each state $s$ and each scalar $u\in\big[0,\frac{1}{1-\gamma}\big]$, we can apply the method described above (see (3.45) and (3.46)) to construct an $s$-absorbing MDP --- denoted by $\widehat{\mathcal{M}}_{s,u}$ --- associated with the empirical MDP $\widehat{\mathcal{M}}$. In other words, the transition kernel of $\widehat{\mathcal{M}}_{s,u}$ coincides with $\widehat{P}$ except that all rows associated with state $s$ are made absorbing, while the rewards at state $s$ are replaced by $(1-\gamma)u$.

<!-- chunk {"id": "body-0180", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing leave-one-out auxiliary MDPs", "weight": 1.0} -->

Recall that each row $\widehat{P}_{s,a}$ is derived from samples associated with $(s,a)$, whereas in $\widehat{\mathcal{M}}_{s,u}$, this row is replaced by the $s$-th standard basis vector. Consequently, for any fixed $u$, the MDP $\widehat{\mathcal{M}}_{s,u}$ and its optimal value function $\widehat{V}^{\star}_{s,u}$ are independent of $\widehat{P}_{s,a}$ for every $a\in{\mathcal{A}}$. Moreover, it follows from Lemma 3.3 that $\widehat{V}^{\star}_{s,\widehat{V}^{\star}(s)}=\widehat{V}^{\star}$.

<!-- chunk {"id": "body-0181", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: linking $\\widehat{V}^{\\star}$ with a small set of value functions independent of $\\widehat{P}_{s,a}$", "weight": 1.0} -->

With the above construction in place, one might be tempted to use $\widehat{\mathcal{M}}_{s,\widehat{V}^{\star}(s)}$ as a surrogate for $\widehat{\mathcal{M}}$, since the two share identical optimal value functions. However, a subtle issue arises: $\widehat{\mathcal{M}}_{s,\widehat{V}^{\star}(s)}$ is no longer statistically independent of $\widehat{P}_{s,a}$, because the choice of $\widehat{u}^{\star}=\widehat{V}^{\star}(s)$ explicitly depends on $\widehat{P}_{s,a}$. Unfortunately, this dependence undermines the key advantage of the leave-one-out construction described earlier.

<!-- chunk {"id": "body-0182", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: linking $\\widehat{V}^{\\star}$ with a small set of value functions independent of $\\widehat{P}_{s,a}$", "weight": 1.0} -->

Fortunately, this statistical dependency is encapsulated in a single scalar parameter $\widehat{u}^{\star}$. Inspired by techniques from high-dimensional probability, a plausible strategy is to invoke a standard covering argument: construct a finite, yet sufficiently dense, cover of the feasible range of $\widehat{u}^{\star}$ (i.e., $\big[0,\frac{1}{1-\gamma}\big]$), and then approximate $\widehat{\mathcal{M}}_{s,\widehat{u}^{\star}}$ using a group of auxiliary MDPs $\{\widehat{\mathcal{M}}_{s,u}\}$ with $u$ selected from this cover.

<!-- chunk {"id": "body-0183", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: linking $\\widehat{V}^{\\star}$ with a small set of value functions independent of $\\widehat{P}_{s,a}$", "weight": 1.0} -->

To formalize this idea, form an epsilon-net of $\big[0,\frac{1}{1-\gamma}\big]$ with precision $\epsilon=\frac{1}{N(1-\gamma)}$: This epsilon-net has cardinality $N+1$ and is independent of the samples. For each $u\in\mathcal{N}_{\epsilon}$, we construct an $s$-absorbing MDP $\widehat{\mathcal{M}}_{s,u}$ as described previously. Since $\mathcal{N}_{\epsilon}$ is statistically independent of $\widehat{P}_{s,a}$ for any fixed $\epsilon$, each $\widehat{\mathcal{M}}_{s,u}$ with $u\in\mathcal{N}_{\epsilon}$ remains statistically independent of $\widehat{P}_{s,a}$.

<!-- chunk {"id": "body-0184", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: linking $\\widehat{V}^{\\star}$ with a small set of value functions independent of $\\widehat{P}_{s,a}$", "weight": 1.0} -->

Notably, one can find a point $u\in\mathcal{N}_{\epsilon}$ such that the optimal value function of its associated absorbing MDP is $\epsilon$-close to that of the original empirical MDP, as asserted by the lemma below.

<!-- chunk {"id": "body-0185", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: establishing optimal value estimation accuracy", "weight": 1.0} -->

Armed with these leave-one-out auxiliary MDPs, we are ready to derive the desired statistical bound. More concretely, we intend to establish the following lemma.

<!-- chunk {"id": "body-0186", "role": "body", "section": "Remark 3.2", "weight": 1.0} -->

Lemma 3.6 is another key ingredient in the present analysis that helps bypass the separation and reward-perturbation arguments used in Li et al.. It is closely related to the earlier bound (3.15), but the latter applies to the true value function rather than the data-dependent empirical value function.

<!-- chunk {"id": "body-0187", "role": "body", "section": "Remark 3.2", "weight": 1.0} -->

Combining Lemma 3.6 with inequality (3.55) readily establishes (3.51a), thus completing the proof of Lemma 3.5. ∎

<!-- chunk {"id": "body-0188", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: putting everything together", "weight": 1.0} -->

Lemma 3.5 implies the desired result as soon as for a sufficiently large universal constant $c_{0}>0$. Since $\varepsilon\leq\frac{1}{1-\gamma}$, this condition also guarantees $N\geq c_{0}\beta_{1}/(1-\gamma)$. This completes the proof.

<!-- chunk {"id": "body-0189", "role": "body", "section": "\\\\nowfnt@font@section3.4 Minimax lower bounds", "weight": 1.0} -->

To confirm the optimality of model-based algorithms, we present a matching minimax lower bound under the generative model, originally established in the seminal work of Azar et al., 2013. This result demonstrates that the performance guarantees achieved by the model-based approach are, in fact, statistically optimal (up to logarithmic factors).

<!-- chunk {"id": "body-0190", "role": "body", "section": "\\\\nowfnt@font@subsection3.4.1 Analysis: lower bound for a simpler small-scale case", "weight": 1.0} -->

(a) constructed MDP in Section 3.4.1 (b) constructed MDP ℳ0, 0 in Section 3.4.2 (A = 2) Figure 3.2: Illustration of MDP construction for the minimax lower bounds.

<!-- chunk {"id": "body-0191", "role": "body", "section": "\\\\nowfnt@font@subsection3.4.1 Analysis: lower bound for a simpler small-scale case", "weight": 1.0} -->

Before presenting the proof of Theorem 3.7, we first consider a related problem of Q-function estimation in a family of small-scale MDPs containing two states and one action. As it turns out, such a simplified setting suffices to illustrate the key ideas underlying the application of Fano's lemma for lower bound analyses, while also revealing the fundamental bottleneck associated with the effective horizon that arises in more general policy learning and value estimation tasks.

<!-- chunk {"id": "body-0192", "role": "body", "section": "\\\\nowfnt@font@subsection3.4.1 Analysis: lower bound for a simpler small-scale case", "weight": 1.0} -->

Consider any $0<\varepsilon<\frac{1}{32(1-\gamma)}$ and any $\gamma\in2/3,1)$. Our goal in this subsection is to show that one can construct two MDPs $\mathcal{M}_{0}$ and $\mathcal{M}_{1}$ --- each with two states and a single action --- such that if $N$ independent samples are drawn from the generative model for each state-action pair and then any estimator $\widehat{Q}$ must satisfy Here, we denote by $\mathbb{P}_{\mathcal{M}_{0}}(\cdot)$ (resp. $\mathbb{P}_{\mathcal{M}_{1}}(\cdot)$) the probability measure under $\mathcal{M}_{0}$ (resp. $\mathcal{M}_{1}$).

<!-- chunk {"id": "body-0193", "role": "body", "section": "\\\\nowfnt@font@subsection3.4.1 Analysis: lower bound for a simpler small-scale case", "weight": 1.0} -->

In other words, no algorithm can simultaneously estimate the optimal Q-function for both $\mathcal{M}_{0}$ and $\mathcal{M}_{1}$ to the desired level of precision $\varepsilon$, unless the sample size per state-action pair exceeds the order of $\frac{1}{(1-\gamma)^{3}\varepsilon^{2}}$. The main idea of the proof is as follows: we identify two simple MDPs that are difficult to distinguish, formulate a binary hypothesis testing problem to determine which of these two MDPs generates the observed samples, and then relate the resulting minimax testing error (obtained via Fano's lemma) to the estimation risk.

<!-- chunk {"id": "body-0194", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

The first step is to construct two MDP instances, deliberately designed to be nearly indistinguishable unless sufficiently many samples are available. We begin by specifying the common structure and properties shared by the two MDPs under consideration. Specifically, each MDP $\mathcal{M}$ of interest is described as follows; see Figure [3.2(a) for an illustration.

<!-- chunk {"id": "body-0195", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

State space. The state space $\mathcal{S}$ contains $2$ states, given by Action space. In each state $s\in\mathcal{S}$, the action space is a singleton set $\mathcal{A}=\{a\}$.

<!-- chunk {"id": "body-0196", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

Probability transition kernel. We now specify the transition kernel of the MDP $\mathcal{M}$, denoted by $P_{\mathcal{M}}$.

<!-- chunk {"id": "body-0197", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

For state $s_{1}$, set | | $$P_{\mathcal{M}}(s\,|\,s_{1},a)=\begin{cases}p_{\mathcal{M}},&\text{if }s=s_{1}\\ | | (3.60a) | | | 1-p_{\mathcal{M}},&\text{if }s=s_{2}\end{cases}$$ | | | | for some parameter $0<p_{\mathcal{M}}<1$. That is, when the current state is $s_{1}$, the process either remains in the same state or transitions to $s_{2}$. | State $s_{2}$ is set to be an absorbing state, i.e., Immediate rewards. The reward function is chosen to be Clearly, a key parameter governing the optimal Q-function in the above construction of $\mathcal{M}$ is $p_{\mathcal{M}}$.

<!-- chunk {"id": "body-0198", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: applying Fano's lemma", "weight": 1.0} -->

Suppose that for each state-pair, $N$ independent samples are drawn from the generative model. In this setting, all useful information is contained in whether the process transitions to $s_{2}$ after executing action $a$ in state $s_{1}$.

<!-- chunk {"id": "body-0199", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: applying Fano's lemma", "weight": 1.0} -->

Let $(s_{1},a,s^{(i)}_{\mathsf{next}})$ ($1\leq i\leq N$) denote the $N$ independent samples drawn w.r.t. the state--action pair $(s_{1},a)$. We introduce a set of random variables $\iota_{1},\ldots,\iota_{N}$, where $\iota_{i}=\mathds{1}\{s^{(i)}_{\mathsf{next}}=s_{1}\}$ is an indicator of staying in state $s_{1}$ in the $i$-th sample, and is hence an independent Bernoulli random variable.

<!-- chunk {"id": "body-0200", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: applying Fano's lemma", "weight": 1.0} -->

Let $P_{0}$ and $P_{1}$ denote the distributions of all observed samples under $\mathcal{M}_{0}$ and $\mathcal{M}_{1}$, respectively, and denote by $P_{0,\iota_{i}}$ and $P_{1,\iota_{i}}$ the distributions of $\iota_{i}$ under $\mathcal{M}_{0}$ and $\mathcal{M}_{1}$, respectively. In view of the tensorization property of KL divergence (cf. Lemma 2.12), we have where $\mathsf{KL}(p+\alpha\,\|\,p)$ denotes the KL divergence between $\mathsf{Bern}(p+\alpha)$ and $\mathsf{Bern}(p)$, and the last line arises from Lemma 2.13 and the property $p\geq 1/2$. As a consequence, Fano's lemma (see Lemma 2.10.

<!-- chunk {"id": "body-0201", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: applying Fano's lemma", "weight": 1.0} -->

‣ \nowfnt@font@section2.5 Minimax lower bounds for multi-hypothesis testing ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) implies that the minimax probability of error necessarily exceeds where the infimum is taken over all possible tests $\psi$. In particular,

<!-- chunk {"id": "body-0202", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: choosing parameters $p$ and $\\alpha$", "weight": 1.0} -->

In light of (3.66), to guarantee that $p_{\mathrm{e}}$ is lower bounded by 0.1, it suffices to choose the parameters $p$ and $\alpha$ to ensure that $\beta\leq 0.9$. Recall that $N$ needs to be no larger than the order of $\frac{1}{(1-\gamma)^{3}\varepsilon^{2}}$ (see (3.57)). Motivated by this, we select $p,\alpha$ as It is readily seen that as $\gamma\rightarrow 1$, we have $p\rightarrow 1$ and $\alpha\rightarrow 0$, so that $p_{\mathcal{M}_{0}}$ and $p_{\mathcal{M}_{1}}$ become increasingly similar and harder to differentiate.

<!-- chunk {"id": "body-0203", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: choosing parameters $p$ and $\\alpha$", "weight": 1.0} -->

Moreover, one can verify that $1-p\asymp 1-\gamma$, $\alpha\asymp(1-\gamma)^{2}\varepsilon$, and hence $\alpha^{2}/(1-p)\asymp(1-\gamma)^{3}\varepsilon^{2}$, which matches the inverse of the upper bound (3.57) on $N$.

<!-- chunk {"id": "body-0204", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: choosing parameters $p$ and $\\alpha$", "weight": 1.0} -->

A few simple yet useful properties are summarized below.

<!-- chunk {"id": "body-0205", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: connecting testing error with estimation risk", "weight": 1.0} -->

Finally, we show how the minimax probability of testing error can be leveraged to bound the minimax estimation risk. Recall from Lemma 3.8(ii) that $Q^{\star}_{{\mathcal{M}}_{1}}(s_{1},a)-Q^{\star}_{{\mathcal{M}}_{0}}(s_{1},a)>2\varepsilon$. Suppose instead that there exists an estimator $\widehat{Q}$ such that Based on this estimator, consider the test By construction, under $\mathcal{M}_{0}$ we have where the last inequality arises from the assumption (3.70). An analogous argument shows that $\mathbb{P}_{\mathcal{M}_{1}}(\psi=1)>0.9$. As a result, the testing error of $\psi$ satisfies This contradicts the lower bound (3.69) on the minimax error probability, thereby establishing the claimed result (3.58).

<!-- chunk {"id": "body-0206", "role": "body", "section": "\\\\nowfnt@font@subsection3.4.2 Proof of Theorem 3.7", "weight": 1.0} -->

We now turn to establishing the lower bound in Theorem 3.7, covering both policy learning and estimation of optimal Q-functions. Our construction and analysis largely build upon those developed in Section 3.4.1, with modifications to expand the state-action space to include $S$ states and $A$ actions. At a high level, we again construct a family of similar MDPs and formulate a multi-hypothesis testing problem aimed at identifying the underlying data-generating MDP; we then connect the minimax error probability of this testing problem with the performance of any RL algorithm.

<!-- chunk {"id": "body-0207", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

Let us construct a family of $\gamma$-discounted infinite-horizon MDPs with $S$ states and $A$ actions. We begin by presenting their common structure before describing their differences in the transition kernels.

<!-- chunk {"id": "body-0208", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

State space. The state space $\mathcal{S}$ contains $S$ states, given by The state space $\mathcal{S}$ is partitioned into the following subsets: where each subset is associated with distinct transition probabilities, to be specified shortly.

<!-- chunk {"id": "body-0209", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

Action space. For ease of exposition, we allow the action space to vary across states. For any state in $\mathcal{S}_{1}$, the action space contains $A$ actions, i.e., In contrast, the action space associated with $s_{S}$ is the singleton set $\{a_{0}\}$.

<!-- chunk {"id": "body-0210", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

Immediate rewards. The reward function is chosen to be Since only states in $\mathcal{S}_{1}$ yield positive rewards, this structure favors policies that induce a higher probability of remaining within $\mathcal{S}_{1}$.

<!-- chunk {"id": "body-0211", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

Having described the common structure shared by this family of MDPs, we now specify the optimal policy and transition kernel for each instance. In particular, we construct a collection of As in Section 3.4.1, the construction is parameterized by two scalars $p$ and $\alpha$ satisfying $1/2\leq p<p+\alpha<1$ and $1-p\geq 2\alpha$. See Figure 3.2(b) for an illustration of $\mathcal{M}_{0,0}$ with $A=2$.

<!-- chunk {"id": "body-0212", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

Optimal policy. The optimal policy of $\mathcal{M}_{j,k}$, denoted by $\pi^{\star}_{j,k}$, is chosen such that The transition probability kernels will be constructed to ensure consistency with these optimal policies.

<!-- chunk {"id": "body-0213", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

Probability transition kernel. The probability transition kernel of $\mathcal{M}_{j,k}$, denoted by $P_{\mathcal{M}_{j,k}}$, is defined below.

<!-- chunk {"id": "body-0214", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

In any state $s_{i}$ with $1\leq i<S$ (so that $s_{i}\in\mathcal{S}_{1}$), set In words, executing the action $\pi_{j,k}^{\star}(s_{i})$ in state $s_{i}\in\mathcal{S}_{1}$ has a higher probability of remaining in the same state. Given that states in $\mathcal{S}_{1}$ are associated with higher immediate rewards, this design ensures that taking action $\pi_{j,k}^{\star}(s_{i})$ in state $s_{i}$ yields a larger Q-value.

<!-- chunk {"id": "body-0215", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

The last state $s_{S}$ is set to be an absorbing state, i.e., Evidently, the transition probabilities of these MDP instances differ only in those corresponding to the optimal actions; all non-optimal actions share the same transition probabilities.

<!-- chunk {"id": "body-0216", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing hard MDP instances", "weight": 1.0} -->

Repeating the same arguments as for (3.62) immediately reveals that: for each $s\in\mathcal{S}_{1}$, This characterization is clearly consistent with the optimal policy defined in (3.73).

<!-- chunk {"id": "body-0217", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: applying Fano's lemma", "weight": 1.0} -->

To invoke Fano's lemma stated in Lemma 2.10. ‣ \nowfnt@font@section2.5 Minimax lower bounds for multi-hypothesis testing ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"), we need to examine the pairwise KL divergences among the constructed MDP instances. Recall that $N$ independent samples are drawn from the generative model for each state-action pair. Let $P_{\mathcal{M}}$ and $\pi_{\mathcal{M}}^{\star}$ denote the distribution of the observed samples and the optimal policy under $\mathcal{M}$, respectively.

<!-- chunk {"id": "body-0218", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: applying Fano's lemma", "weight": 1.0} -->

By construction, the optimal policies of $\mathcal{M}_{j,k}$ (for $j\neq 0$) and $\mathcal{M}_{0,0}$ differ in exactly one state, leading to two state-action pairs with different transition probabilities in $P_{\mathcal{M}_{j,k}}$ and $P_{\mathcal{M}_{0,0}}$. Consequently, the corresponding sample distributions differ only in the $2N$ samples associated with these two state-action pairs.

<!-- chunk {"id": "body-0219", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: applying Fano's lemma", "weight": 1.0} -->

Among these $2N$ samples, $N$ of them contribute a KL divergence of $\mathsf{KL}(p+\alpha\,\|\,p)$ each, while the remaining $N$ contribute $\mathsf{KL}(p\,\|\,p+\alpha)$ each. Therefore, the overall KL divergence between $P_{\mathcal{M}_{j,k}}$ and $P_{\mathcal{M}_{0,0}}$ can be expressed as for $j\neq 0$. Repeating the arguments for (3.64), we further arrive at with the proviso that $1/2\leq p<p+\alpha<1$ and $1-p-\alpha\geq(1-p)/2$ (a consequence of $1-p\geq 2\alpha$).

<!-- chunk {"id": "body-0220", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: applying Fano's lemma", "weight": 1.0} -->

Define the minimax probability of testing error as where the infimum is taken over all tests that map the observed data to an MDP in $\mathcal{C}_{\mathsf{mdp}}$ (cf. (3.72)). Fano's lemma (cf. Lemma 2.10. ‣ \nowfnt@font@section2.5 Minimax lower bounds for multi-hypothesis testing ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) gives provided that $M\geq 4$ and With (3.75) in place, this KL condition (3.78) --- and hence (3.77) --- can be guaranteed if

<!-- chunk {"id": "body-0221", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: choosing parameters $p$ and $\\alpha$", "weight": 1.0} -->

It then comes down to choosing the parameters $p$ and $\alpha$ so as to satisfy (3.79). Akin to Section 3.4.1, we set From Lemma 3.8(iii), it follows that $\frac{\alpha^{2}}{1-p}\leq 128(1-\gamma)^{3}\varepsilon^{2}$, and as a result, Condition (3.79) is satisfied provided that

<!-- chunk {"id": "body-0222", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: connecting testing error with performance of policy learning", "weight": 1.0} -->

We now relate the minimax probability of testing error $p_{\mathrm{e}}$ to the statistical risk of policy learning. As shown in (3.74) and Lemma 3.8(ii), for any $\mathcal{M}\in\mathcal{C}_{\mathsf{mdp}}$ and any state $s\in\mathcal{S}_{1}$, the optimal action is separated from all suboptimal actions by the following gap: Now suppose that there exists a (deterministic) policy estimate $\widehat{\pi}$ achieving In view of (3.80), the only policy that can satisfy $\|Q^{\widehat{\pi}}-Q^{\star}_{\mathcal{M}}\|_{\infty}\leq\varepsilon$ is $\pi^{\star}_{\mathcal{M}}$.

<!-- chunk {"id": "body-0223", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: connecting testing error with performance of policy learning", "weight": 1.0} -->

Hence, (3.81) is equivalent to By construction, the optimal policy $\pi_{\mathcal{M}}^{\star}$ uniquely identifies $\mathcal{M}$ within the collection $\mathcal{C}_{\mathsf{mdp}}$. Define the test with $\mathcal{M}_{\widehat{\pi}}$ indicating the MDP in $\mathcal{C}_{\mathsf{mdp}}$ whose optimal policy coincides with $\widehat{\pi}$. Then it follows that which contradicts the lower bound (3.77). We have thus established that for any policy estimator $\widehat{\pi}$, there exists some $\mathcal{M}\in\mathcal{C}_{\mathsf{mdp}}$ such that

<!-- chunk {"id": "body-0224", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: connecting testing error with Q-function estimation risk", "weight": 1.0} -->

It remains to link the minimax probability of testing error $p_{\mathrm{e}}$ with the estimation risk for learning optimal Q-functions. Suppose for the moment that there exists an estimator $\widehat{Q}$ such that Combined with (3.80), this reveals that: under every $\mathcal{M}\in\mathcal{C}_{\mathsf{mdp}}$, the following event occurs with probability at least $3/4$: simultaneously for all $s\in\mathcal{S}$ and all $a\neq\pi_{\mathcal{M}}^{\star}(s)$. As an immediate consequence, if we define $\pi_{\mathsf{est}}$ to be the greedy policy w.r.t.

<!-- chunk {"id": "body-0225", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: connecting testing error with Q-function estimation risk", "weight": 1.0} -->

In light of this observation, consider the following test: where $\mathcal{M}_{\pi_{\mathsf{est}}}$ denotes the MDP in $\mathcal{C}_{\mathsf{mdp}}$ whose optimal policy coincides with $\pi_{\mathsf{est}}$. It is then readily seen that resulting in a contradiction with the minimax lower bound (3.77). Therefore, we conclude that for any estimator $\widehat{Q}$, there exists some $\mathcal{M}\in\mathcal{C}_{\mathsf{mdp}}$ such that

<!-- chunk {"id": "body-0226", "role": "body", "section": "\\\\nowfnt@font@section3.5 Extension: finite-horizon nonstationary MDPs", "weight": 1.0} -->

Moving beyond discounted infinite-horizon stationary MDPs, we now briefly discuss model-based policy learning for finite-horizon nonstationary MDPs. The proof techniques are similar in spirit to --- and in fact simpler than --- those for the discounted infinite-horizon setting, owing in part to the availability of independent samples across different steps $h$ over the entire horizon. For brevity, we refer interested readers to Li et al. for the full proof details.

<!-- chunk {"id": "body-0227", "role": "body", "section": "\\\\nowfnt@font@paragraphA model-based approach", "weight": 1.0} -->

We begin by describing what is arguably the most natural version of the model-based policy learning algorithm under the generative model. In essence, the algorithm performs model-based planning using the empirical model, just as its discounted infinite-horizon counterpart in Algorithm 2.

<!-- chunk {"id": "body-0228", "role": "body", "section": "\\\\nowfnt@font@paragraphA model-based approach", "weight": 1.0} -->

Model estimation. For each state-action-step tuple $(s,a,h)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]$, draw $N$ independent samples from the generative model: and construct the empirical transition kernels $\{\widehat{P}_{h}\}_{h=1}^{H}$ via Namely, $\widehat{P}_{h}(s^{\prime}\,|\,s,a)$ stands for the empirical frequency of transitions from $(s,a)$ to state $s^{\prime}$ at step $h$.

<!-- chunk {"id": "body-0229", "role": "body", "section": "\\\\nowfnt@font@paragraphA model-based approach", "weight": 1.0} -->

Note that the optimal policy $\widehat{\pi}^{\star}_{h}$ of the empirical MDP $\widehat{\mathcal{M}}$ at step $h$ is computed via backward induction starting from $h=H$. This backward recursion ensures that $\widehat{\pi}^{\star}_{h}$ depends solely on the empirical transition kernels at or after step $h$, and as a result, $\widehat{\pi}^{\star}_{h}$ is statistically independent of the empirical transitions $\{\widehat{P}_{j}\}_{1\leq j<h}$. Consequently, the statistical dependencies across steps are naturally decoupled. In contrast to the discounted infinite-horizon setting, this obviates the need for the leave-one-out construction used there to decouple the statistical dependencies. As the following theorem shows, this simple model-based approach already achieves the desirable sample complexity.

<!-- chunk {"id": "body-0230", "role": "body", "section": "\\\\nowfnt@font@subsection3.6.1 Proof of Lemma 3.3", "weight": 1.0} -->

To prove this lemma, it suffices to verify that $V^{\star}$ satisfies the Bellman optimality equation w.r.t. $\mathcal{M}_{s,u^{\star}}$. For notational simplicity, let $P^{\mathsf{abs}}$ and $r^{\mathsf{abs}}$ denote its probability transition kernel and reward function, respectively.

<!-- chunk {"id": "body-0231", "role": "body", "section": "\\\\nowfnt@font@subsection3.6.1 Proof of Lemma 3.3", "weight": 1.0} -->

At the absorbing state $s$, every action $a\in{\mathcal{A}}$ satisfies where the last identity follows from $u^{\star}=V^{\star}(s)$. Next, for any state $s^{\prime}\neq s$, the transition kernel and reward function remain unchanged, so that Combining the above two cases shows that $V^{\star}$ satisfies the Bellman optimality equation for $\mathcal{M}_{s,u^{\star}}$. This taken together with the uniqueness of the value-function fixed point completes the proof.

<!-- chunk {"id": "body-0232", "role": "body", "section": "\\\\nowfnt@font@subsection3.6.2 Proof of Lemma 3.4", "weight": 1.0} -->

In view of Lemma 3.3, setting $\widehat{u}^{\star}=\widehat{V}^{\star}(s)$ gives $\widehat{V}^{\star}_{s,\widehat{u}^{\star}}=\widehat{V}^{\star}$. By construction of the net (3.48), there exists $u_{0}\in\mathcal{N}_{\epsilon}$ such that $|\widehat{u}^{\star}-u_{0}|\leq\epsilon$. The two auxiliary MDPs have identical transition kernels, and their rewards differ by at most $(1-\gamma)|\widehat{u}^{\star}-u_{0}|$. The basic property (2.28b) therefore gives

<!-- chunk {"id": "body-0233", "role": "body", "section": "\\\\nowfnt@font@subsection3.6.3 Proof of Lemma 3.6", "weight": 1.0} -->

The usefulness of this expansion becomes apparent after multiplying by $(I-\gamma P_{\widehat{\pi}^{\star}})^{-1}$, which together with $(I-\gamma P_{\widehat{\pi}^{\star}})^{-1}1_{S}=\frac{1}{1-\gamma}1_{S}$ gives We can now apply the same argument as in (3.13) to move the inverse matrix inside the square root. Applying Jensen's inequality, and taking the $\ell_{\infty}$ norm and squaring, we arrive at where the last line also uses $\gamma\leq 1$.

<!-- chunk {"id": "body-0234", "role": "body", "section": "\\\\nowfnt@font@subsection3.6.3 Proof of Lemma 3.6", "weight": 1.0} -->

Notice that the final term in (3.89) is proportional to the same nonnegative quantity that upper bounds the value estimation error in (3.55). Substituting (3.89) into (3.55) and using $\sqrt{x+y}\leq\sqrt{x}+\sqrt{y}$ for $x,y\geq 0$, we reach where the last step follows from the AM-GM inequality. Solving the above inequality yields

<!-- chunk {"id": "body-0235", "role": "body", "section": "\\\\nowfnt@font@paragraphSample complexity under a generative model", "weight": 1.0} -->

The generative model (or simulator) adopted in this chapter was first introduced by Kearns and Singh. Since then, it has become a standard framework in the theoretical studies of RL and has been extensively investigated in subsequent work aimed at understanding and comparing the data efficiency of RL algorithms (e.g., Kearns et al.; Kakade; Lattimore and Hutter; Azar et al.; Sidford et al.; Wang ); Wainwright; Pananjady and Wainwright; Agarwal et al.; Yang and Wang; Mou et al.; Wang et al.; Khamaru et al.; Sidford et al.; Li et al.; Vaswani et al.; Shi et al.; Zhang et al. ).

<!-- chunk {"id": "body-0236", "role": "body", "section": "\\\\nowfnt@font@paragraphSample complexity under a generative model", "weight": 1.0} -->

Several prior works have investigated the effectiveness of model-based RL for discounted infinite-horizon MDPs under a generative model. The seminal work Azar et al. was the first to establish the asymptotic minimax optimality of model-based RL, albeit under the requirement that the total sample size be at least on the order of $\frac{S^{2}A}{(1-\gamma)^{2}}$. Subsequently, Agarwal et al. significantly broadened the regime in which model-based methods are provably optimal. However, the results therein restrict the accuracy level to the range $\varepsilon\in\big(0,\frac{1}{\sqrt{1-\gamma}}\big]$, and therefore do not cover the full $\varepsilon$-regime of interest; in other words, the optimality guarantees in Agarwal et al. hold only when the total sample size surpasses the order of $\frac{SA}{(1-\gamma)^{2}}$.

<!-- chunk {"id": "body-0237", "role": "body", "section": "\\\\nowfnt@font@paragraphSample complexity under a generative model", "weight": 1.0} -->

Similar technical barriers had already appeared in the simpler setting of model-based policy evaluation, and had also arisen in the analysis of model-free algorithms and in the studies of finite-horizon nonstationary MDPs. In stark contrast, however, existing lower bounds (e.g., Azar et al. ) do not rule out the possibility of achieving nontrivial statistical accuracy below such sample size thresholds, giving rise to a gap between upper and lower bounds in the most sample-starved regime.

<!-- chunk {"id": "body-0238", "role": "body", "section": "\\\\nowfnt@font@paragraphSample complexity under a generative model", "weight": 1.0} -->

The works of Li et al. established the first full-range minimax-optimality guarantees for model-based policy-learning algorithms under a generative model, covering both discounted infinite-horizon and finite-horizon nonstationary MDPs. Their analyses consider a randomly perturbed variant of the model-based algorithm, in which the reward function is modified by an additional perturbation step. These results close the gap between achievable upper bounds and minimax lower bounds, thereby pinning down the fundamental sample complexity limit across the entire $\varepsilon$-range. More recently, Zurek and Chen showed, through a higher-order recursive analysis, that the reward-perturbation step is unnecessary; their result retains the original, unperturbed model-based algorithm. The analysis presented in this chapter builds upon the main proof ideas of Li et al., while employing a different error decomposition and a new self-bounding argument to eliminate the need for reward perturbation.

<!-- chunk {"id": "body-0239", "role": "body", "section": "\\\\nowfnt@font@paragraphLeave-one-out analyses", "weight": 1.0} -->

Finally, we remark that the construction of state-absorbing MDPs or state-action-absorbing MDPs falls under the category of "leave-one-out" type analysis, which is particularly effective in decoupling complicated statistical dependency in various high-dimensional statistical problems, such as high-dimensional M-estimation, phase retrieval, synchronization, ranking from pairwise comparisons, matrix completion and inference, tensor completion, network and clustering analysis. The first application of this powerful analysis framework to MDPs should be attributed to Agarwal et al., which has since been applied and refined by Pananjady and Wainwright; Li et al.; Yan et al.; Shi et al. to establish the optimality of model-based RL in various settings.

<!-- chunk {"id": "body-0240", "role": "body", "section": "Chapter 4 RL with a generative model: the model-free approach", "weight": 1.0} -->

Thus far, we have established the statistical optimality of model-based RL algorithms under a generative model. Another widely studied, yet fundamentally different, paradigm is the model-free approach (see Figure 2.4), which avoids explicit model estimation and instead seeks to learn the desired value function and/or policy directly from data. In this chapter, we discuss some of the canonical model-free algorithms, once again assuming access to a generative model.

<!-- chunk {"id": "body-0241", "role": "body", "section": "\\\\nowfnt@font@section4.1 Prelude: stochastic approximation", "weight": 1.0} -->

The algorithmic and theoretical foundations of many model-free algorithms --- such as temporal difference learning and Q-learning --- are deeply rooted in the stochastic approximation framework, originally developed by Robbins and Monro. In this section, we briefly review the key ideas underlying stochastic approximation.

<!-- chunk {"id": "body-0242", "role": "body", "section": "\\\\nowfnt@font@section4.1 Prelude: stochastic approximation", "weight": 1.0} -->

Consider the problem of finding a fixed point of a given mapping $F:\mathbb{R}^{n}\rightarrow\mathbb{R}^{n}$, that is, In many practical settings, however, the mapping $F(\cdot)$ is not directly accessible: one cannot evaluate $F(z)$ exactly at an arbitrary point $z\in\mathbb{R}^{n}$. Instead, for any given query point $z\in\mathbb{R}^{n}$, one is permitted to draw a random sample $f(z;\zeta)$ --- with $\zeta$ capturing the underlying randomness --- that provides an unbiased, noisy estimate of $F(z)$.

<!-- chunk {"id": "body-0243", "role": "body", "section": "\\\\nowfnt@font@section4.1 Prelude: stochastic approximation", "weight": 1.0} -->

To address the challenge arising from the lack of direct access to $F(\cdot)$, Robbins and Monro proposed the following iterative scheme for solving (4.1) based on successive draws of random samples: where $x_{0}\in\mathbb{R}^{n}$ indicates an initial guess, $0<\eta_{t}<1$ denotes the learning rate at iteration $t$, and $f(x_{t-1};\zeta_{t})$ is a fresh sample satisfying Under suitable conditions on the mapping $F(\cdot)$ (e.g., monotonicity and quasi-contractivity w.r.t. appropriate cones), the data generating process (e.g., bounded noise variance), and the learning rate sequence $\{\eta_{t}\}_{t\geq 0}$ (e.g., linearly or polynomial decaying stepsizes), this remarkably simple procedure (4.2) is guaranteed to converge to a solution of (4.1). See, for example, Wainwright for a non-asymptotic treatment.

<!-- chunk {"id": "body-0244", "role": "body", "section": "\\\\nowfnt@font@section4.1 Prelude: stochastic approximation", "weight": 1.0} -->

The stochastic approximation paradigm has had far-reaching impacts across statistics, optimization, machine learning, and many other fields. A particularly influential descendant is stochastic gradient descent, now a cornerstone of modern machine learning.

<!-- chunk {"id": "body-0245", "role": "body", "section": "\\\\nowfnt@font@section4.2 Temporal difference learning", "weight": 1.0} -->

Equipped with the stochastic approximation framework, we are now ready to introduce several canonical model-free RL algorithms.

<!-- chunk {"id": "body-0246", "role": "body", "section": "\\\\nowfnt@font@section4.2 Temporal difference learning", "weight": 1.0} -->

As in Chapter 3, we begin with the simpler task of policy evaluation, previously introduced in Section 3.2. Given a policy $\pi$ and a target precision level $\varepsilon>0$, the objective is to compute an estimate of the corresponding value function $V^{\pi}$, denoted by $\widehat{V}^{\pi}\in\mathbb{R}^{S}$, such that In sharp contrast to the model-based policy evaluation procedure (3.4 ‣ \nowfnt@font@subsection3.2.1 A plug-in approach ‣ \nowfnt@font@section3.2 Model-based policy evaluation ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), which solves the Bellman equation using an explicit estimate of the probability transition kernel $\widehat{P}_{\pi}$, we now consider an alternative approach that entirely avoids estimating $\widehat{P}_{\pi}$.

<!-- chunk {"id": "body-0247", "role": "body", "section": "\\\\nowfnt@font@subsection4.2.1 Algorithm", "weight": 1.0} -->

Arguably, the most well-known model-free policy evaluation algorithm is temporal-difference (TD) learning, originally formalized by Sutton and extensively analyzed in the literature (e.g., Tesauro and others; Tsitsiklis and Van Roy; Bhandari et al.; Srikant and Ying; Li et al. ). The core idea of TD learning is to apply stochastic approximation to solve the Bellman equation (or equivalently, to find a fixed point of the Bellman operator).

<!-- chunk {"id": "body-0248", "role": "body", "section": "\\\\nowfnt@font@subsection4.2.1 Algorithm", "weight": 1.0} -->

More concretely, recall that the value function of a policy $\pi$ is characterized by the Bellman consistency equation (2.12). Consequently, computing $V^{\pi}$ amounts to finding a fixed point of the mapping This reformulation situates policy evaluation within the stochastic approximation framework.

<!-- chunk {"id": "body-0249", "role": "body", "section": "\\\\nowfnt@font@subsection4.2.1 Algorithm", "weight": 1.0} -->

In particular, it naturally suggests an iterative scheme: maintain an estimate $V_{t}:\mathcal{S}\rightarrow\mathbb{R}$ of the value function in each iteration $t$, and update it according to When a generative model is available, this scheme (4.3) admits a particularly simple implementation: at each iteration $t$, for each $s\in\mathcal{S}$, draw an independent next-state sample $s_{t}(s)\sim P_{\pi}(\cdot\mid s)$ (cf. (2.2)) by querying the generative model; update the value estimate $V_{t}$ for each state $s\in\mathcal{S}$ according to A straightforward calculation shows that this update is unbiased, i.e., so that (4.4b) indeed implements a stochastic approximation procedure for solving the Bellman equation.

<!-- chunk {"id": "body-0250", "role": "body", "section": "\\\\nowfnt@font@subsection4.2.1 Algorithm", "weight": 1.0} -->

Notably, the term in (4.4a) is often referred to as the "temporal difference", as it reflects the discrepancy between the current value estimate and a one-step look-ahead estimate obtained by bootstrapping one step forward in the MDP. The complete procedure is summarized in Algorithm 3. This variant of TD learning is commonly termed synchronous TD learning, since each iteration updates all coordinates of the value function estimate simultaneously.

<!-- chunk {"id": "body-0251", "role": "body", "section": "\\\\nowfnt@font@subsection4.2.1 Algorithm", "weight": 1.0} -->

In contrast to the model-based approach in Algorithm 1, TD learning maintains only $S$-dimensional value iterates and does not require storing an explicit $S^{2}$-dimensional estimate of the transition kernel induced by $\pi$. This substantially reduces memory requirements, highlighting a central appeal of model-free algorithms.

<!-- chunk {"id": "body-0252", "role": "body", "section": "\\\\nowfnt@font@subsection4.2.1 Algorithm", "weight": 1.0} -->

1 input: reward function rπ induced by policy π, discount factor γ, learning rates {ηt}, number of iterations T, initialization V0. 3 draw a sample $s_{t}(s)\overset{\mathrm{ind.}}{\sim}P_{\pi}(\cdot\,|\,s)$ (cf. (2.2)) for every s ∈ 𝒮. 4 for every s ∈ 𝒮, update Vt(s) as Algorithm 3: TD learning with a generative model

<!-- chunk {"id": "body-0253", "role": "body", "section": "\\\\nowfnt@font@subsection4.2.2 Theoretical guarantees", "weight": 1.0} -->

We now analyze the efficacy of TD learning through the lens of sample complexity. To this end, we need to specify the learning rate schedule $\{\eta_{t}\}_{t\geq 1}$, as it plays a crucial role in determining the algorithm's performance. In this section, we choose the learning rates to satisfy where $c_{1}\geq c_{2}>0$ are some universal constants. Clearly, Condition (4.5) encompasses two commonly used learning-rate choices as special cases: constant learning rates, where $\eta_{t}\equiv\frac{1}{1+\frac{c_{1}(1-\gamma)T}{\log^{2}T}}$ for all $t\leq T$; rescaled linear learning rates, where $\eta_{t}=\frac{1}{1+\frac{c_{2}(1-\gamma)}{\log^{2}T}t}$ for all $t\leq T$.

<!-- chunk {"id": "body-0254", "role": "body", "section": "\\\\nowfnt@font@subsection4.2.2 Theoretical guarantees", "weight": 1.0} -->

The following theorem characterizes the $\ell_{\infty}$-based sample complexity of TD learning under a generative model, which sharpens the sample complexity rate first established by Li et al.. It is worth noting that the guarantees in Li et al. were established only for $\varepsilon\in(0,1]$. In this chapter, we develop a refined analysis that extends the range of $\varepsilon$ to the full range $\varepsilon\in\big(0,\frac{1}{1-\gamma}\big]$.

<!-- chunk {"id": "body-0255", "role": "body", "section": "Remark 4.1 (Mean estimation guarantee)", "weight": 1.0} -->

In view of the trivial upper bound $\big|{V}_{T}(s)-{V}^{\pi}(s)\big|\leq\frac{1}{1-\gamma}$, the high-probability result in Theorem 4.1). ‣ \nowfnt@font@subsection4.2.2 Theoretical guarantees ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") immediately implies an error bound in expectation. Specifically, choosing $\delta=\varepsilon(1-\gamma)/2\in$ in Theorem 4.1).

<!-- chunk {"id": "body-0256", "role": "body", "section": "Remark 4.1 (Mean estimation guarantee)", "weight": 1.0} -->

‣ \nowfnt@font@subsection4.2.2 Theoretical guarantees ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") and decomposing according to the high-probability event, we obtain as long as the total number of iterations exceeds Given that each iteration of TD learning draws $S$ fresh samples (one per state), the total number of samples used by Algorithm 3 is $ST$. Consequently, Theorem 4.1).

<!-- chunk {"id": "body-0257", "role": "body", "section": "Remark 4.1 (Mean estimation guarantee)", "weight": 1.0} -->

‣ \nowfnt@font@subsection4.2.2 Theoretical guarantees ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") immediately implies that, to yield an accuracy level $\varepsilon\in\big(0,\frac{1}{1-\gamma}\big]$, TD learning needs no more than samples, and moreover, the last iterate of this iterative procedure already attains the desired accuracy. This non-asymptotic result is valid provided the learning rates are properly chosen --- either as a suitable constant or according to a rescaled linear schedule (see (4.5)). In comparison with the minimax lower bound presented in Theorem 3.7 (by setting $A=1$ therein), Theorem 4.1).

<!-- chunk {"id": "body-0258", "role": "body", "section": "Remark 4.1 (Mean estimation guarantee)", "weight": 1.0} -->

‣ \nowfnt@font@subsection4.2.2 Theoretical guarantees ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") demonstrates that plain TD learning --- without any additional algorithmic trick like iterate averaging or variance reduction --- attains minimax-optimal sample complexity (up to logarithmic factors) when one draws samples from the generative model, for the full accuracy range $\varepsilon\in\big(0,\frac{1}{1-\gamma}\big]$.

<!-- chunk {"id": "body-0259", "role": "body", "section": "\\\\nowfnt@font@subsection4.2.3 Analysis: a first attempt", "weight": 1.0} -->

As a starting point, we present an initial --- albeit suboptimal --- proof strategy that captures some of the core ideas for analyzing the performance of TD learning; this approach will be refined shortly in Section 4.2.4.

<!-- chunk {"id": "body-0260", "role": "body", "section": "\\\\nowfnt@font@subsection4.2.3 Analysis: a first attempt", "weight": 1.0} -->

Let us adopt the vector and matrix notation introduced in Section 2.1.5, viewing $V_{t},V^{\pi}$ and $r_{\pi}$ as vectors in $\mathbb{R}^{S}$, among others. By defining an empirical transition matrix $P_{t}\in\{0,1\}^{S\times S}$ such that where we recall that $s_{t}(s)\overset{\mathrm{ind.}}{\sim}P_{\pi}(\cdot\mid s)$, we can express the TD learning update rule (4.4b)

<!-- chunk {"id": "body-0261", "role": "body", "section": "\\\\nowfnt@font@paragraphPreliminary facts", "weight": 1.0} -->

Before proceeding, we gather a few elementary facts that will be useful throughout the analysis. The following lemma asserts that the TD iterates always fall within the admissible range of value functions. The proof, based on induction, is deferred to Section 4.6.1.

<!-- chunk {"id": "body-0262", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: decomposing the error $V_{t}-V^{\\pi}$", "weight": 1.0} -->

At a high level, this step unrolls the TD recursion and decompose the estimation error into an initialization term and a martingale term. For notational convenience, define the error sequence In view of the TD learning update rule (4.8), we have the following decomposition: where $P_{\pi}$ is defined in (2.19), and the second line arises from the Bellman equation $V^{\pi}=r_{\pi}+\gamma P_{\pi}V^{\pi}$ (cf. (2.24b)).

<!-- chunk {"id": "body-0263", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: decomposing the error $V_{t}-V^{\\pi}$", "weight": 1.0} -->

Iterating the recursion (4.12) yields where the process $\{Z_{k}:1\leq k\leq t\}$ is defined as In words, the error at iteration $t$ decomposes into a suitably contracted version of the initial error and a martingale sum, since each $Z_{k}$ has zero conditional mean given the history up to iteration $k-1$ and hence $\{Z_{k}\}$ forms a martingale difference sequence (this is an immediate consequence of the definition (4.7) of $P_{k}$). In what follows, we shall look at the two terms on the right-hand side of (4.13) separately.

<!-- chunk {"id": "body-0264", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: bounding the first term in (4.13)", "weight": 1.0} -->

We first show that the first term on the right-hand side of (4.13) is negligible. To this end, it is observed that Here, (i) invokes the basic fact that, for any $0\leq k<t$, given that $P_{\pi}$ is a probability transition matrix; and (ii) results from Lemma 4.3 and the assumption that $\|\Delta_{0}\|_{\infty}\leq\frac{1}{1-\gamma}$, provided that $t\geq T/(c_{2}\log T)$. As will be shown shortly, this upper bound (4.15. ‣ \nowfnt@font@subsection4.2.3 Analysis: a first attempt ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) is negligible relative to the other term.

<!-- chunk {"id": "body-0265", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the martingale sum in (4.13)", "weight": 1.0} -->

We now turn to the second term on the right-hand side of (4.13). Recall that $\{Z_{k}\}$ forms a martingale difference sequence. In order to control the martingale sum $\sum_{k}Z_{k}$, a natural approach is to apply standard martingale concentration inequalities, such as the Azuma--Hoeffding inequality (cf. Lemma 2.8. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")). To this end, we first note that provided that $t\geq T/(c_{2}\log T)$. Here, (i) follows from (4.16.

<!-- chunk {"id": "body-0266", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the martingale sum in (4.13)", "weight": 1.0} -->

‣ \nowfnt@font@subsection4.2.3 Analysis: a first attempt ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), whereas (ii) arises from the facts $\|P_{k}\|_{1}=\|P_{\pi}\|_{1}=1$ (recall the definition (4.7) of $P_{k}$), as well as Lemmas 4.2 and 4.3.

<!-- chunk {"id": "body-0267", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the martingale sum in (4.13)", "weight": 1.0} -->

Take $t=T$. Armed with the bound (4.17. ‣ \nowfnt@font@subsection4.2.3 Analysis: a first attempt ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), invoking the Azuma--Hoeffding inequality in Lemma 2.8. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") and applying the union bound over all coordinates of $\sum_{k}Z_{k}$, we arrive at with probability greater than $1-\delta$.

<!-- chunk {"id": "body-0268", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: putting all pieces together", "weight": 1.0} -->

Substituting the above results (4.15. ‣ \nowfnt@font@subsection4.2.3 Analysis: a first attempt ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and (4.18. ‣ \nowfnt@font@subsection4.2.3 Analysis: a first attempt ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) into (4.13), we arrive at with high probability. In other words, this result tells us that, in order to yield $\varepsilon$ accuracy (i.e., $\|\Delta_{T}\|_{\infty}\leq\varepsilon$), it suffices to take $T$ on the order of

<!-- chunk {"id": "body-0269", "role": "body", "section": "\\\\nowfnt@font@paragraphDiscussion", "weight": 1.0} -->

While the above proof is simple and fully non-asymptotic, it yields an iteration complexity that exceeds the bound in Theorem 4.1 ). ‣ \nowfnt@font@subsection4.2.2 Theoretical guarantees ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") by a multiplicative factor of $\frac{1}{1-\gamma}$, and therefore falls short of establishing the minimax optimality of synchronous TD learning. A closer inspection reveals that this suboptimality stems primarily from the use of the Azuma--Hoeffding inequality (cf. Lemma 2.8. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), which fails to exploit the underlying variance structure --- an ingredient that is crucial for shaving the extra $\frac{1}{1-\gamma}$ factor.

<!-- chunk {"id": "body-0270", "role": "body", "section": "\\\\nowfnt@font@paragraphDiscussion", "weight": 1.0} -->

To sharpen the analysis, we would need to invoke the Freedman inequality (cf. Lemma 2.9. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and leverage the intimate connection between the cumulative conditional covariance and the intrinsic variance structure of the discounted infinite-horizon MDP, as developed in the next subsection.

<!-- chunk {"id": "body-0271", "role": "body", "section": "\\\\nowfnt@font@subsection4.2.4 Sharp analysis: proof of Theorem 4.1 ). ‣ \\nowfnt@font@subsection4.2.2 Theoretical guarantees ‣ \\nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

We now present a refined analysis of TD learning that, as noted above, leverages the Freedman inequality for martingales in conjunction with the intrinsic variance structure of the discounted infinite-horizon MDP.

<!-- chunk {"id": "body-0272", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: decomposing the error as in Section 4.2.3", "weight": 1.0} -->

As already shown in Section 4.2.3 (see (4.13) and (4.15. ‣ \nowfnt@font@subsection4.2.3 Analysis: a first attempt ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"))), we can decompose and bound the estimation error $\Delta_{t}=V_{t}-V^{\pi}$ at iteration $t$ as where $\{Z_{k}:1\leq k\leq t\}$ is defined in (4.14). It thus boils down to bounding the entrywise magnitude of the martingale sum $\sum_{k}Z_{k}$.

<!-- chunk {"id": "body-0273", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: bounding the martingale sum via Freedman's inequality", "weight": 1.0} -->

We intend to apply the Freedman inequality in Lemma 2.9. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") to control each coordinate of the sum $\sum_{k=1}^{t}Z_{k}$. This requires examining the following two quantities appearing in the Freedman inequality: where $\mathsf{Var}_{k-1}(Z_{k})$ represents an $S$-dimensional vector whose $j$-th entry is the variance of the $j$-th entry of $Z_{k}$ conditioned on what happens up to iteration $k-1$. Throughout this step, we assume $t\geq T/(c_{2}\log T)$. Note that a crude bound on the variance proxy is sufficient for now; a sharper bound exploiting the variance structure of the TD iterates is developed in the next two steps.

<!-- chunk {"id": "body-0274", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: bounding the martingale sum via Freedman's inequality", "weight": 1.0} -->

Bounding the maximum magnitude. Recalling inequality (4.17. ‣ \nowfnt@font@subsection4.2.3 Analysis: a first attempt ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), one immediately sees that Bounding the conditional entrywise variance of $Z_{k}$. Next, we turn to $W_{t}$ by first examining each conditional variance term $\mathsf{Var}_{k-1}(Z_{k})$. As can be seen from the definition (4.14) of $Z_{k}$, each coordinate of $Z_{k}$ is a bilinear form of $P_{k}-P_{\pi}$ (recall the definition of $P_{k}$ in (4.7)).

<!-- chunk {"id": "body-0275", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: bounding the martingale sum via Freedman's inequality", "weight": 1.0} -->

To analyze such a bilinear form, we first make note of a useful elementary fact: for any fixed vectors $u,v\in\mathbb{R}^{S}$ obeying $u\geq 0$, one has where we remind the reader of the notation $\mathsf{Var}_{P}(V)$ in (2.23). Applying this relation to each entry of $Z_{k}$ defined in (4.14) gives where the first inequality is a consequence of (4.22), and the second relation results from (4.16. ‣ \nowfnt@font@subsection4.2.3 Analysis: a first attempt ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and the definition of $\eta_{k}^{(t)}$ (cf. (4.9)).

<!-- chunk {"id": "body-0276", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: bounding the martingale sum via Freedman's inequality", "weight": 1.0} -->

Although the upper bound in (4.23) appears somewhat complicated, it admits a more tractable upper bound once summed as in the next step.

<!-- chunk {"id": "body-0277", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: bounding the martingale sum via Freedman's inequality", "weight": 1.0} -->

To control $W_{t}$, we bound two partial sums of $\mathsf{Var}_{k-1}(Z_{k})$ separately, where the first is negligible and the second constitutes the dominant contribution.

<!-- chunk {"id": "body-0278", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: bounding the martingale sum via Freedman's inequality", "weight": 1.0} -->

Consider first those $k$'s obeying $k\leq t/2$. It follows from (4.23) that where the penultimate step uses (4.16. ‣ \nowfnt@font@subsection4.2.3 Analysis: a first attempt ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and (4.9), and the last relation follows from Lemmas 4.2-4.3 and $t\leq T$. As will be made clear shortly, this partial sum (4.24) becomes negligible compared to the remaining part.

<!-- chunk {"id": "body-0279", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: bounding the martingale sum via Freedman's inequality", "weight": 1.0} -->

Next, let us turn to those $k$'s obeying $t/2<k\leq t$, which account for the dominant contribution to $W_{t}$. Invoke Lemma 4.3 and (4.23) to first demonstrate that To obtain a deterministic bound on $W_{t}$, Lemma 4.2 gives In addition, one observes the following telescoping property for the matrix sum of interest: where the inequality in the last line holds entrywise since $(I-\gamma P_{\pi})^{-1}$ and $I-\eta_{i}(I-\gamma P_{\pi})$ are both nonnegative matrices.

<!-- chunk {"id": "body-0280", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: bounding the martingale sum via Freedman's inequality", "weight": 1.0} -->

Applying the preceding two bounds to (4.25) and using $(I-\gamma P_{\pi})^{-1}1_{S}=\frac{1}{1-\gamma}1_{S}$, we reach Combining (4.24) and (4.27), and using $\gamma^{2}\leq 1$, we obtain the deterministic bound Equipped with the deterministic bounds (4.21) and (4.28), we can first apply Freedman's inequality while retaining the random cumulative variance $W_{t}$. To this end, take $K=2\lceil\log_{2}\frac{1}{1-\gamma}\rceil$. Since (4.6).

<!-- chunk {"id": "body-0281", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: bounding the martingale sum via Freedman's inequality", "weight": 1.0} -->

‣ \nowfnt@font@subsection4.2.2 Theoretical guarantees ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and $\varepsilon\leq 1/(1-\gamma)$ ensure $T\geq\max\{8,1/(1-\gamma)\}$ for sufficiently large $c_{3}$, we have For a fixed $t$, applying Lemma 2.9.

<!-- chunk {"id": "body-0282", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: bounding the martingale sum via Freedman's inequality", "weight": 1.0} -->

‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") to each entry of $\sum_{k=1}^{t}Z_{k}$ and taking a union bound over all $S$ entries give, with probability at least $1-\delta/(2T)$, with $B$ and $\sigma_{w}^{2}$ defined in (4.21) and (4.28), respectively. It then boils down to deriving a sharper bound on $\|W_{t}\|_{\infty}$.

<!-- chunk {"id": "body-0283", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: exploiting the variance structure of $W_{t}$", "weight": 1.0} -->

To further sharpen the bound on $W_{t}$, the key idea is to relate the conditional variance of each TD update to the decrease in the squared iterates, which, as we shall see shortly, allows the weighted sum of conditional variances to be decomposed into a telescoping term, a martingale term, and a lower-order residual term. To begin, since $k>t/2$, Lemma 4.3 gives Combining this bound with (4.23) yields It then comes down to controlling $\overline{W}_{t}$. Let $\mathbb{E}_{k-1}$ denote conditional expectation given the history through iteration $k-1$. We first establish below a one-step relation between the conditional variance and the evolution of the squared TD iterates. This relation is a key ingredient in our refined analysis, which differs from the proof in Li et al.. Its proof is deferred to Section 4.6.3.

<!-- chunk {"id": "body-0284", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: applying martingale concentration to bound $\\|W_{t}\\|_{\\infty}$", "weight": 1.0} -->

The centered term in (4.36) from the preceding step is itself a martingale sum. Applying Freedman's inequality to this second martingale yields a self-bounding inequality for the variance proxy $W_{t}$, which ultimately provides the sharp bound on $W_{t}$ needed in the original Freedman inequality. More precisely, applying Freedman's inequality to the martingale sequence $\{\widetilde{Z}_{k}\}$ defined in (4.35) gives the following result.

<!-- chunk {"id": "body-0285", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: putting all pieces together", "weight": 1.0} -->

Thus far, we have shown that, for each fixed $t\geq T/(c_{2}\log T)$, (4.30) and (4.37) hold simultaneously with probability at least $1-\delta/T$. On this event, substituting the variance bound (4.37) into (4.30), together with (4.21) and (4.29), we see that for some large enough universal constant $C>0$. Plugging (4.38) into the error decomposition (4.19) and taking a union bound over all $t$ obeying $T/(c_{2}\log T)\leq t\leq T$, we obtain with probability at least $1-\delta$. This concludes the proof.

<!-- chunk {"id": "body-0286", "role": "body", "section": "\\\\nowfnt@font@section4.3 Q-learning", "weight": 1.0} -->

Having established the appealing performance of synchronous TD learning for policy evaluation, we now turn our attention to the use of model-free algorithms for learning optimal Q-functions. In particular, we focus on the Q-learning algorithm introduced by Watkins; Watkins and Dayan, one of the most celebrated model-free reinforcement learning methods.

<!-- chunk {"id": "body-0287", "role": "body", "section": "\\\\nowfnt@font@subsection4.3.1 Algorithm", "weight": 1.0} -->

Akin to TD learning, the Q-learning algorithm is designed as a stochastic approximation method for computing a fixed point of the Bellman operator. A key distinction is that the operator of interest is now the Bellman optimality operator (2.13), rather than the Bellman consistency operator (2.10). Unlike the latter, the Bellman optimality operator is nonlinear and nonsmooth (owing to the presence of the max operation), which introduces additional algorithmic and analytical challenges.

<!-- chunk {"id": "body-0288", "role": "body", "section": "\\\\nowfnt@font@subsection4.3.1 Algorithm", "weight": 1.0} -->

We now describe the algorithmic procedure of Q-learning. Following the stochastic approximation framework (4.2), we maintain a running estimate of the optimal Q-function, $Q_{t}:{\mathcal{S}}\times{\mathcal{A}}\rightarrow\mathbb{R}$, for all $t\geq 0$, and at each iteration $t$, we update the Q-function estimate according to | where we initialize it such that $0\leq Q_{0}(s,a)\leq\frac{1}{1-\gamma}$ for every state-action pair $(s,a)$.

<!-- chunk {"id": "body-0289", "role": "body", "section": "\\\\nowfnt@font@subsection4.3.1 Algorithm", "weight": 1.0} -->

Here, $\eta_{t}\in(0,1]$ denotes the learning rate at iteration $t$, and $\mathcal{T}_{t}(Q_{t-1})$ is constructed as an unbiased estimator of $\mathcal{T}(Q_{t-1})$, where $\mathcal{T}(\cdot)$ denotes the Bellman optimality operator (2.13). With the generative model in place, $\mathcal{T}_{t}(Q_{t-1})$ can be constructed as follows: | for every pair $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, draw an independent sample by querying the generative model; compute $\mathcal{T}_{t}(Q_{t-1})$ for every $(s,a)$-th entry as This version of Q-learning is commonly referred to as synchronous Q-learning, since all entries of the Q-function are updated simultaneously at each iteration.

<!-- chunk {"id": "body-0290", "role": "body", "section": "\\\\nowfnt@font@subsection4.3.1 Algorithm", "weight": 1.0} -->

In addition, the corresponding estimate for the optimal value function, $V_{t}:{\mathcal{S}}\rightarrow\mathbb{R}$, can be computed as at iteration $t$. The complete description of the Q-learning procedure is summarized in Algorithm 4.

<!-- chunk {"id": "body-0291", "role": "body", "section": "\\\\nowfnt@font@subsection4.3.1 Algorithm", "weight": 1.0} -->

1 input: discount factor γ, reward function r, learning rates {ηt}, number of iterations T, initialization Q0. 3 draw a sample $s_{t}(s,a)\overset{\mathrm{ind.}}{\sim}P(\cdot\,|\,s,a)$ for each (s, a) ∈ 𝒮 × 𝒜. where for every (s, a) pair, the (s, a)-th entry of 𝒯t(Qt − 1) is Algorithm 4: Q-learning with a generative model

<!-- chunk {"id": "body-0292", "role": "body", "section": "\\\\nowfnt@font@subsection4.3.2 Theoretical guarantees", "weight": 1.0} -->

Having established the minimax optimality of TD learning over the accuracy range covered by the minimax lower bound, which can be viewed as a special case of Q-learning with number of actions $A=1$, it is natural to conjecture that Q-learning should likewise attain near-optimal performance. However, this intuition breaks down when $A\geq 2$, as the multi-action setting fundamentally alters the situation. We make this precise via the following $\ell_{\infty}$-based sample complexity bound for Q-learning.

<!-- chunk {"id": "body-0293", "role": "body", "section": "\\\\nowfnt@font@subsection4.3.2 Theoretical guarantees", "weight": 1.0} -->

To state the result, we need to specify the learning rate schedule. In particular, we choose deterministic learning rates satisfying for some universal constants $c_{1}\geq c_{2}>0$. Similar to the discussions in Section 4.2.2, such choices encompass both constant and rescaled linear learning rates (when appropriately chosen). The theorem below presents the state-of-the-art sample complexity analysis for Q-learning, originally established by Li et al.. In fact, it further extends the results of Li et al. by broadening the admissible range of $\varepsilon$ from $(0,1]$ to the full range through a refined --- and, indeed, simpler --- analysis.

<!-- chunk {"id": "body-0294", "role": "body", "section": "Remark 4.2 (Mean estimation guarantee)", "weight": 1.0} -->

The high-probability guarantee in Theorem 4.6. ‣ \nowfnt@font@subsection4.3.2 Theoretical guarantees ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") can be readily converted into a bound on the mean estimation error. In light of the crude upper bound $\big|{Q}_{T}(s,a)-{Q}^{\star}(s,a)\big|\leq\frac{1}{1-\gamma}$, one can take $\delta=\varepsilon(1-\gamma)/2$ to obtain provided that the total number of iterations obeys In essence, Theorem 4.6.

<!-- chunk {"id": "body-0295", "role": "body", "section": "Remark 4.2 (Mean estimation guarantee)", "weight": 1.0} -->

‣ \nowfnt@font@subsection4.3.2 Theoretical guarantees ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") develops a non-asymptotic upper bound on the iteration complexity of Q-learning in the presence of the generative model. Recognizing that $SA$ independent samples are drawn in each iteration --- yielding a total of $SAT$ samples overall --- we can readily translate this result into the following sample complexity bound which suffices for Q-learning to achieve $\varepsilon$-accuracy (for $0<\varepsilon\leq 1/(1-\gamma)$) in the entrywise sense.

<!-- chunk {"id": "body-0296", "role": "body", "section": "Remark 4.2 (Mean estimation guarantee)", "weight": 1.0} -->

We provide further discussion about the learning rate choices. When $T\asymp\frac{(\log^{4}T)\big(\log\frac{SAT}{\delta}\big)}{(1-\gamma)^{4}\varepsilon^{2}}$, Condition (4.44) permits adopting the constant learning rates depending almost solely on the discount factor $\gamma$ and the target accuracy $\varepsilon$. Interestingly, both constant and rescaled linear learning rates satisfying (4.44) lead to the same sample complexity bound (in an order-wise sense), offering flexibility and robustness for practical use.

<!-- chunk {"id": "body-0297", "role": "body", "section": "Remark 4.2 (Mean estimation guarantee)", "weight": 1.0} -->

Nevertheless, the sample complexity bound in (4.46), over the accuracy range covered by Theorem 3.7, fails to match the minimax lower bound stated there. More specifically, the sample complexity bound of Q-learning incurs an additional $\widetilde{O}\big(\frac{1}{1-\gamma}\big)$ multiplicative factor compared to what is achievable by its model-based counterpart (cf. Theorem 3.2 ). ‣ \nowfnt@font@subsection3.3.2 Theoretical guarantees ‣ \nowfnt@font@section3.3 Model-based policy learning ‣ Chapter 3 RL with a generative model: the model-based approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") ). In sharp contrast to the $A=1$ regime --- where TD learning attains near-optimal performance --- the presence of multiple actions ($A\geq 2$) appears to degrade the sample optimality of Q-learning.

<!-- chunk {"id": "body-0298", "role": "body", "section": "\\\\nowfnt@font@subsection4.3.3 Tightness and suboptimality", "weight": 1.0} -->

The gap between the upper bound in Theorem 4.6. ‣ \nowfnt@font@subsection4.3.2 Theoretical guarantees ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") and the minimax lower bound in Theorem 3.7 naturally raises the following questions: can the sample complexity upper bound for Q-learning be further improved, or is there an inherent bottleneck that prevents plain Q-learning from achieving optimal data efficiency? As it turns out, the horizon dependence in Theorem 4.6. ‣ \nowfnt@font@subsection4.3.2 Theoretical guarantees ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") is sharp in the regime of the lower bound below, which shows that Q-learning is provably suboptimal when there are at least two actions.

<!-- chunk {"id": "body-0299", "role": "body", "section": "\\\\nowfnt@font@subsection4.3.3 Tightness and suboptimality", "weight": 1.0} -->

This is confirmed by the lower bound below, originally established by Li et al..

<!-- chunk {"id": "body-0300", "role": "body", "section": "\\\\nowfnt@font@subsection4.3.4 Analysis: a first attempt", "weight": 1.0} -->

Before presenting the proof of Theorem 4.6. ‣ \nowfnt@font@subsection4.3.2 Theoretical guarantees ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"), we first illustrate how to establish a looser upper bound $\widetilde{O}\big(\frac{1}{(1-\gamma)^{5}\varepsilon^{2}}\big)$ on the iteration complexity, which exceeds the advertised bound in Theorem 4.6. ‣ \nowfnt@font@subsection4.3.2 Theoretical guarantees ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") by a multiplicative factor of $\frac{1}{1-\gamma}$.

<!-- chunk {"id": "body-0301", "role": "body", "section": "\\\\nowfnt@font@subsection4.3.4 Analysis: a first attempt", "weight": 1.0} -->

Although suboptimal, this result features a simpler proof and introduces the error decomposition and comparison argument that we shall refine in the next subsection.

<!-- chunk {"id": "body-0302", "role": "body", "section": "\\\\nowfnt@font@subsection4.3.4 Analysis: a first attempt", "weight": 1.0} -->

Akin to the analysis of TD learning, we adopt the vector and matrix notation introduced in Section 2.1.5, allowing us to express the Q-learning update rule (4.40) as Here, the empirical transition matrix $P_{t}\in\{0,1\}^{SA\times S}$ is defined as and the vector $V_{t}\in\mathbb{R}^{S}$ is defined as $V_{t}(s)=\max_{a}Q_{t}(s,a)$ for all $s\in{\mathcal{S}}$.

<!-- chunk {"id": "body-0303", "role": "body", "section": "\\\\nowfnt@font@paragraphPreliminary facts", "weight": 1.0} -->

We begin with a lemma showing that, when initialized properly, each coordinate of both the Q-function and the value function estimates remains within $\big[0,\frac{1}{1-\gamma}\big]$ throughout the execution of the Q-learning algorithm. Its proof is deferred to Section 4.7.1.

<!-- chunk {"id": "body-0304", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: decomposing the error $Q_{t}-Q^{\\star}$", "weight": 1.0} -->

Define the error sequence By the update rule (4.48) and the Bellman optimality equation $Q^{\star}=r+\gamma PV^{\star}$, we can decompose Unrolling the recursion (4.56) from iteration $\lfloor T/2\rfloor$ gives This identity decomposes the estimation error into three components: the error inherited from the previous $\lfloor T/2\rfloor$ iterations, the estimation error propagated thereafter, and the fluctuation term $\xi_{t}$, which we tackle separately below.

<!-- chunk {"id": "body-0305", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: controlling the estimation error without fluctuations", "weight": 1.0} -->

combining (4.57) with the basic properties $\|P_{i}\|_{1}=1$ and $\|\Delta_{\lfloor T/2\rfloor}\|_{\infty}\leq\frac{1}{1-\gamma}$ implies that To analyze this recursion, we introduce an auxiliary sequence that captures, in some sense, the deterministic part of the estimation error. Set $c_{\lfloor T/2\rfloor}\coloneqq\frac{1}{1-\gamma}$, and for all $t$ obeying $\lfloor T/2\rfloor<t\leq T$, define recursively that Clearly, $c_{t}$ satisfies similar recursion as the deterministic part of (4.58), with the fluctuation term $\|\xi_{t}\|_{\infty}$ omitted.

<!-- chunk {"id": "body-0306", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: controlling the estimation error without fluctuations", "weight": 1.0} -->

Recalling from (4.51) that $\eta_{i}^{(t)}=(1-\eta_{t})\eta_{i}^{(t-1)}$ for $i<t$ and $\eta_{t}^{(t)}=\eta_{t}$, one can rewrite the last summand in (4.59) to derive Iterating this scalar relation yields where an empty product equals one. Informally speaking, $c_{t}$ reflects the error obtained by propagating the initial bound $\|\Delta_{\lfloor T/2\rfloor}\|_{\infty}\leq(1-\gamma)^{-1}$ through the recursion (4.58) after setting $\|\xi_{t}\|_{\infty}=0$. In particular, the factor $1-\eta_{i}(1-\gamma)$ captures the contraction factor governing the propagation of initialization error, analogous to the factor appearing in the TD bound (4.15.

<!-- chunk {"id": "body-0307", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: controlling the estimation error without fluctuations", "weight": 1.0} -->

‣ \nowfnt@font@subsection4.2.3 Analysis: a first attempt ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")).

<!-- chunk {"id": "body-0308", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: accounting for the effect of fluctuations", "weight": 1.0} -->

We still need to take into account the fluctuation terms in (4.58). Towards this end, we now show that these fluctuations affect the estimation error only through their largest magnitude over time. More precisely, we claim that We prove this claim (4.61) by induction. The base case with $t=\lfloor T/2\rfloor$ follows from Lemma 4.8 and $c_{\lfloor T/2\rfloor}=(1-\gamma)^{-1}$. Suppose the claim holds at all iterations prior to $t$. Substituting this bound into (4.58), and using (4.59) and (4.54), we arrive at where in the second inequality we use the fact $\frac{\gamma}{1-\gamma}(1-C)+1=\frac{1-\gamma C}{1-\gamma}$ for any $C>0$. This completes the induction, thus establishing (4.61).

<!-- chunk {"id": "body-0309", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: bounding the size of fluctuations $\\xi_{t}$", "weight": 1.0} -->

In order to make use of (4.61), we need to control the sizes of the fluctuation terms $\{\xi_{t}\}$. For each fixed $t$, the summands in $\xi_{t}=\gamma\sum_{i=\lfloor T/2\rfloor+1}^{t}\eta_{i}^{(t)}(P_{i}-P)V^{\star}$ form a martingale difference sequence. Since $0\leq V^{\star}\leq(1-\gamma)^{-1}1_{S}$, it follows that Applying the Azuma-Hoeffding inequality (see Lemma 2.8.

<!-- chunk {"id": "body-0310", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: bounding the size of fluctuations $\\xi_{t}$", "weight": 1.0} -->

‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) to each coordinate of $\xi_{t}$, followed by a union bound over all $SA$ coordinates and all $\lfloor T/2\rfloor<t\leq T$, we can demonstrate that with probability at least $1-\delta$, where the last inequality follows from Lemma 4.9.

<!-- chunk {"id": "body-0311", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: bounding the term $c_{T}$", "weight": 1.0} -->

To finish the proof, it remains to bound $c_{T}$ in (4.61). By (4.60) and the elementary inequality $1-x\leq e^{-x}$, one has From the sample-size condition (4.45. ‣ \nowfnt@font@subsection4.3.2 Theoretical guarantees ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), it is easy to verify that $\log T\geq 4$ and $(1-\gamma)T\geq\log^{3}T$. Consequently, taking $c_{1}\leq 1$, the learning rate bound in (4.44) implies that which in turn yields Substitution into (4.63) leads to

<!-- chunk {"id": "body-0312", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 6: putting all this together", "weight": 1.0} -->

With the above bound on $c_{T}$ in place, we can combine it with (4.62) and (4.61) to conclude that, with probability at least $1-\delta$, This in turn establishes the iteration complexity bound $\widetilde{O}\big(\frac{1}{(1-\gamma)^{5}\varepsilon^{2}}\big)$.

<!-- chunk {"id": "body-0313", "role": "body", "section": "\\\\nowfnt@font@paragraphDiscussion", "weight": 1.0} -->

As alluded to previously, the bound (4.64), while admitting a concise proof, is loose by a factor of $\frac{1}{1-\gamma}$. The gap stems from the use of the Azuma--Hoeffding inequality in controlling $\xi_{t}$, which relies solely on coarse magnitude bounds on the summands and fails to capture the variance structure inherent in the discounted infinite-horizon MDP. To obtain sharper guarantees, it is therefore essential to exploit this variance structure through more refined martingale concentration techniques, such as the Freedman inequality (see Lemma 2.9. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")). However, even after incorporating this refinement, significant challenges remain: the resulting recursive relation becomes considerably more intricate and requires new analytical ideas to handle. These developments are the focus of the next subsection.

<!-- chunk {"id": "body-0314", "role": "body", "section": "\\\\nowfnt@font@subsection4.3.5 Sharp analysis: proof of Theorem 4.6. ‣ \\nowfnt@font@subsection4.3.2 Theoretical guarantees ‣ \\nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

We now present the full proof of Theorem 4.6. ‣ \nowfnt@font@subsection4.3.2 Theoretical guarantees ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"), building in part on the ideas developed in the suboptimal analysis in Section 4.3.4. A key new idea is to introduce auxiliary comparison functions inspired by distributionally robust Bellman operators --- a topic that we will revisit in detail in Section 7.1 --- with uncertainty sets carefully calibrated to capture the variance of the sampling noise.

<!-- chunk {"id": "body-0315", "role": "body", "section": "\\\\nowfnt@font@paragraphPreliminaries: distributional robustness", "weight": 1.0} -->

Before embarking on the analysis of Q-learning, we first single out some properties of distributionally robust RL, which may seem unrelated at first glance but will play a pivotal role in our sharp analysis. In contrast to the standard Bellman operator, which uses a single nominal transition kernel, a distributionally robust Bellman operator optimizes the expected value over a prescribed uncertainty set of plausible transition kernels. The following lemma characterizes how a $\chi^{2}$-based uncertainty set induces a variance-dependent deviation from the nominal Bellman update. The proof is deferred to Section 4.7.3.

<!-- chunk {"id": "body-0316", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing comparison functions based on robust Bellman operators", "weight": 1.0} -->

We now leverage the above types of uncertainty sets to construct auxiliary comparison functions, whose roles will become clear momentarily. As detailed below, we employ $\chi^{2}$-based perturbations of the transition kernels to capture the variance-dependent fluctuations, while using a constant reward shift to provide additional slack.

<!-- chunk {"id": "body-0317", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: decomposing the estimation error using the comparison functions", "weight": 1.0} -->

We now explain the role of the comparison function $Q^{+}$ in (4.71). We focus on the upper bound; the lower bound follows by an analogous argument using $Q^{-}$. Decompose the estimation error as This decomposition separates the analysis into two parts: controlling the Q-learning iterates relative to $Q^{+}$, and controlling the distance between $Q^{+}$ and the true optimal Q-function. To control the latter, combining Lemma 4.10 with property (4.74) gives where we recall the definition of $Q^{\star,P^{+}}$ in (4.73) and the choice of $b$ in (4.68).

<!-- chunk {"id": "body-0318", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: decomposing the estimation error using the comparison functions", "weight": 1.0} -->

Now we turn to the first term in (4.76). Subtracting $Q^{+}$ from the update (4.48), and rearranging as in (4.56), we can demonstrate that The final term can be understood as the Bellman residual of $Q^{+}$, which we denote as For $t$ obeying $\lfloor T/2\rfloor<t\leq T$, unrolling the preceding recursion using (4.51) and (4.54) results in Here, $\xi_{t}^{+}$ is the martingale fluctuation that reflects the randomness of the transition samples when the deterministic comparison value function $V^{+}$ is used. Importantly, the comparison function $Q^{+}$ is constructed so that its Bellman residual can absorb this fluctuation term $\xi_{t}^{+}$.

<!-- chunk {"id": "body-0319", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: decomposing the estimation error using the comparison functions", "weight": 1.0} -->

In particular, if holds componentwise for all $\lfloor T/2\rfloor<t\leq T$, then the last two terms in (4.79) satisfy Thus, these two terms combine into a contribution weighted by the initial contraction factor. The remaining propagated error can then be controlled by an induction analogous to the one in Section 4.3.4. We verify next that $Q^{+}_{\mathsf{res}}$ indeed dominates $\xi_{t}^{+}$.

<!-- chunk {"id": "body-0320", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: controlling the fluctuation term", "weight": 1.0} -->

We next verify the condition (4.80). The key observation is that: since $V^{+}$ is deterministic, the fluctuation term $\xi_{t}^{+}$ is a martingale sum with a variance that can be expressed directly in terms of $\mathsf{Var}_{P}(V^{+})$. We then show that the Bellman residual of $Q^{+}$ is large enough to dominate this fluctuation.

<!-- chunk {"id": "body-0321", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: controlling the fluctuation term", "weight": 1.0} -->

More precisely, for each fixed $t$, the quantity $\xi_{t}^{+}$ is a sum of martingale differences, which can be bounded via Freedman's inequality (cf. Lemma 2.9. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")). For a fixed coordinate $(s,a)$, write As before, let $\mathbb{E}_{i}$ denote conditional expectation given the history through iteration $i$. Since $V^{+}$ is deterministic and $\mathbb{E}_{i-1}[P_{i}]=P$, it follows that Here, the bound on $|Z_{i}^{+}|$ follows because each coordinate of $(P_{i}-P)V^{+}$ is bounded by the range of $V^{+}$, which is at most $\frac{1}{1-\gamma}$ by (4.75).

<!-- chunk {"id": "body-0322", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: controlling the fluctuation term", "weight": 1.0} -->

The last inequality arises from (4.53). Applying Freedman's inequality (Lemma 2.9. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) with $K_{0}=1$, followed by a union bound over all $SA$ coordinates and all $\lfloor T/2\rfloor<t\leq T$, we can show that, with probability at least $1-\delta/2$, where we recall the choice of $\rho$ in (4.68).

<!-- chunk {"id": "body-0323", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: controlling the fluctuation term", "weight": 1.0} -->

It remains to show that $Q^{+}_{\mathsf{res}}$ dominates the right-hand side of (4.81). Substituting (4.71) into the definition of $Q^{+}_{\mathsf{res}}$ gives, for every $(s,a)$, Applying part (i) of Lemma 4.10, and using $b=\frac{2\rho}{1-\gamma}$ together with the range bound (4.75), we reach where for the upper bound, we used $\mathsf{Var}_{P_{s,a}}(V^{+})\leq(1-\gamma)^{-2}$ and $\gamma\leq 1$. Since $2-\gamma\geq\gamma/6$, combining (4.81) and (4.82), we conclude that holds with probability at least $1-\delta/2$. This establishes the absorption condition (4.80) discussed in Step 2.

<!-- chunk {"id": "body-0324", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: propagating the comparison bound through Q-learning iterates", "weight": 1.0} -->

We now use the residual bound from Step 3 to control the Q-learning iterates relative to the comparison function $Q^{+}$. Substituting (4.83) into (4.79) yields, componentwise, The residual has therefore been absorbed into the initial term, leaving a recursion of the same form as the one analyzed in Section 4.3.4. Moreover, by Lemma 4.8, $Q_{\lfloor T/2\rfloor}$ is bounded above by $(1-\gamma)^{-1}1_{SA}$, while $Q^{+}\geq 0$. Combining these facts with the upper bound in (4.82) gives To propagate this bound through the remaining recursion, we find it convenient to define where an empty product equals one.

<!-- chunk {"id": "body-0325", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: propagating the comparison bound through Q-learning iterates", "weight": 1.0} -->

Applying the same induction used to establish (4.61) in Section 4.3.4 --- now with (4.84) as the recursive inequality and $\widetilde{c}_{t}$ as the corresponding radius --- and using (4.54) together with $\|P_{i}\|_{1}=1$, we arrive at Thus, the Q-learning iterates are controlled by the comparison function $Q^{+}$ up to a term that contracts at rate $1-\eta_{i}(1-\gamma)$. Combining (4.77) and (4.86) with (4.76) gives Additionally, applying the same argument to the lower comparison function $Q^{-}$ yields an upper bound on $-\Delta_{T}$ of the same form. Combining the resulting upper and lower bounds, we conclude that, with probability at least $1-\delta$,

<!-- chunk {"id": "body-0326", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: completing the proof", "weight": 1.0} -->

We now verify that the right-hand side of (4.88) is at most $\varepsilon$ under the sample-size condition (4.45. ‣ \nowfnt@font@subsection4.3.2 Theoretical guarantees ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")).

<!-- chunk {"id": "body-0327", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: completing the proof", "weight": 1.0} -->

First, we bound the two terms involving $\rho$. Since $SAT/\delta\geq 2$, Therefore, the choice (4.68) of $\rho$, together with (4.52) and the sample-size condition (4.45. ‣ \nowfnt@font@subsection4.3.2 Theoretical guarantees ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), gives provided that the universal constants are chosen sufficiently large.

<!-- chunk {"id": "body-0328", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: completing the proof", "weight": 1.0} -->

It remains to bound the first term on the right-hand side of (4.88). Comparing (4.85) with (4.60) gives The preceding estimates imply $\rho\leq 1/16$, and hence Using the bound on $c_{T}$ established at the end of Section 4.3.4, we obtain Here, the last inequality makes use of $T\geq 2$ and which follows from the sample-size condition (4.45. ‣ \nowfnt@font@subsection4.3.2 Theoretical guarantees ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), provided that the constant $c_{3}$ is sufficiently large. Combining the three bounds with (4.88) yields with probability at least $1-\delta$, thereby completing the proof.

<!-- chunk {"id": "body-0329", "role": "body", "section": "\\\\nowfnt@font@paragraphDiscussion: over-estimation vs. under-estimation", "weight": 1.0} -->

Before concluding this subsection, we highlight an important difference between over-estimation and under-estimation in Q-learning. Consider an auxiliary TD-type iteration $\widetilde{Q}_{t}$ that employs the same initialization and transition samples as Q-learning, but follows a deterministic optimal policy $\pi^{\star}$ instead of maximizing over actions. Since $Q^{\pi^{\star}}=Q^{\star}$, this auxiliary iteration evaluates the optimal policy. Moreover, because Q-learning maximizes over actions, one can anticipate that $\widetilde{Q}_{t}\leq Q_{t}$. Hence, the lower deviation of Q-learning can be bounded below by that of the auxiliary TD-type iteration. The TD-learning analysis gives which is smaller in magnitude than the leading square-root term in the corresponding over-estimation bound by a factor of $1/\sqrt{1-\gamma}$. In other words, over-estimation poses a more significant issue in Q-learning than under-estimation, an asymmetry reflected both in the proof and in practice.

<!-- chunk {"id": "body-0330", "role": "body", "section": "\\\\nowfnt@font@section4.4 Extension: asynchronous Q-learning", "weight": 1.0} -->

As noted previously, the Q-learning algorithm presented in Algorithm 4 is commonly referred to as synchronous Q-learning, reflecting the fact that the Q-values for all state--action pairs are updated simultaneously at each iteration. Another important practical variant is asynchronous Q-learning, in which only a single state--action pair is updated per iteration (typically following a Markovian trajectory, to be made precise shortly). Although the sampling mechanism in asynchronous Q-learning often deviates substantially from that of a generative model, its core algorithmic ideas and theoretical guarantees remain closely aligned with those of the synchronous counterpart. For this reason, we introduce this variant in this chapter as a natural extension of synchronous Q-learning.

<!-- chunk {"id": "body-0331", "role": "body", "section": "\\\\nowfnt@font@subsection4.4.1 Learning from Markovian samples", "weight": 1.0} -->

In contrast to the generative model setting, asynchronous Q-learning is most commonly applied in settings where samples are collected along a Markovian trajectory. To be precise, suppose that we have access to a sample trajectory $\{(s_{t},a_{t},r_{t})\}_{t=0}^{\infty}$, generated by the MDP of interest $\mathcal{M}=\{{\mathcal{S}},{\mathcal{A}},P,r,\gamma\}$ under a stationary behavior policy $\pi^{\mathsf{b}}$ --- so called because this policy dictates the actual "behavior" in generating this sample trajectory. Starting from an initial state $s_{0}$, this trajectory evolves sequentially as see Figure 4.1 for an illustration.

<!-- chunk {"id": "body-0332", "role": "body", "section": "\\\\nowfnt@font@subsection4.4.1 Learning from Markovian samples", "weight": 1.0} -->

When $\pi^{\mathsf{b}}$ is stationary, the process $\{(s_{t},a_{t})\}_{t=0}^{\infty}$ can be viewed as a sample path of a time-homogeneous Markov chain. Notably, the behavior policy $\pi^{\mathsf{b}}$ may differ substantially from the target optimal policy $\pi^{\star}$. Throughout this section, we assume that asynchronous Q-learning operates on this single Markovian trajectory, with sample complexity naturally measured by the length of the observed trajectory required to achieve a prescribed level of accuracy.

<!-- chunk {"id": "body-0333", "role": "body", "section": "\\\\nowfnt@font@subsection4.4.2 Algorithm: asynchronous Q-learning", "weight": 1.0} -->

We now introduce the asynchronous Q-learning algorithm, in which only the state--action pair visited along the Markovian trajectory is updated at each iteration. Specifically, given the Markovian trajectory $\{s_{t},a_{t},r_{t}\}_{t=0}^{\infty}$ generated by the behavior policy $\pi^{\mathsf{b}}$, the asynchronous Q-learning algorithm maintains a Q-function estimate $Q_{t}:{\mathcal{S}}\times{\mathcal{A}}\rightarrow\mathbb{R}$ at each time $t\geq 0$ and updates only one entry at each iterate as follows: whereas $\eta_{t}\in$ represents the learning rate, and $\mathcal{T}_{t}$ denotes the empirical Bellman optimality operator w.r.t.

<!-- chunk {"id": "body-0334", "role": "body", "section": "\\\\nowfnt@font@subsection4.4.2 Algorithm: asynchronous Q-learning", "weight": 1.0} -->

the $t$-th sample transition $(s_{t-1},a_{t-1},s_{t})$ of the Markovian trajectory, defined as It is self-evident that the term $\mathcal{T}_{t}(Q)(s_{t-1},a_{t-1})$ at iteration $t$ can be viewed as a stochastic, unbiased estimate of the deterministic quantity $\mathcal{T}(Q_{t-1})(s_{t-1},a_{t-1})$, where $\mathcal{T}(\cdot)$ is the Bellman optimality operator defined in (2.13). Consequently, the update of $Q_{t}(s_{t-1},a_{t-1})$ follows the paradigm of stochastic approximation, and asynchronous Q-learning can also be interpreted as a stochastic approximation scheme for computing the fixed point of the Bellman optimality operator.

<!-- chunk {"id": "body-0335", "role": "body", "section": "\\\\nowfnt@font@subsection4.4.2 Algorithm: asynchronous Q-learning", "weight": 1.0} -->

The corresponding value function estimate $V_{t}:{\mathcal{S}}\rightarrow\mathbb{R}$ at time $t$ is again given by It is worth emphasizing that, at each time $t$, only a single entry --- the one corresponding to the sampled state-action pair $(s_{t-1},a_{t-1})$ --- is updated, while all other entries remain unchanged; see Figure 4.1 for an illustration. At a high level, this procedure resembles coordinate descent in optimization, with coordinates selected according to a Markov chain. In addition, although the initial estimate $Q_{0}$ can be chosen arbitrarily, we often set $Q_{0}(s,a)=0$ for all $(s,a)$ unless otherwise noted. The complete asynchronous Q-learning algorithm is summarized in Algorithm 5.

<!-- chunk {"id": "body-0336", "role": "body", "section": "\\\\nowfnt@font@subsection4.4.2 Algorithm: asynchronous Q-learning", "weight": 1.0} -->

1 input: discount factor γ, reward function r, learning rates {ηt}, number of iterations T, initialization Q0. 3 draw action at − 1 ∼ πb(st − 1), observe reward r(st − 1, at − 1), and draw next state st ∼ P(⋅ | st − 1, at − 1). where the (st − 1, at − 1)-th entry of 𝒯t(Q) is given by Algorithm 5: Asynchronous Q-learning

<!-- chunk {"id": "body-0337", "role": "body", "section": "\\\\nowfnt@font@subsection4.4.3 Assumptions and key quantities", "weight": 1.0} -->

In contrast to the generative model setting --- where one can obtain the same number of samples across all state--action pairs --- it is generally unclear whether a Markovian sample trajectory will visit every state--action pair sufficiently often. Since insufficient visitation may result in a lack of critical information, we impose a standard assumption and introduce several key quantities, commonly used in the analysis of asynchronous Q-learning, to ensure adequate coverage of the state--action space by the sample trajectory.

<!-- chunk {"id": "body-0338", "role": "body", "section": "\\\\nowfnt@font@subsection4.4.3 Assumptions and key quantities", "weight": 1.0} -->

Recall that when the behavior policy $\pi^{\mathsf{b}}$ is stationary, the sequence $\{(s_{t},a_{t})\}_{t=0}^{\infty}$ forms a time-homogeneous Markov chain; in what follows, we denote by $\mu_{\pi^{\mathsf{b}}}$ its stationary distribution. The following assumption concerns the uniform ergodicity of this chain.

<!-- chunk {"id": "body-0339", "role": "body", "section": "Assumption 4.1", "weight": 1.0} -->

The Markov chain $\{(s_{t},a_{t})\}_{t=0}^{\infty}$ induced by the behavior policy $\pi^{\mathsf{b}}$ (see (4.90)) is assumed to be uniformly ergodic.

<!-- chunk {"id": "body-0340", "role": "body", "section": "Assumption 4.1", "weight": 1.0} -->

At a high level, uniform ergodicity ensures that, regardless of the initial state, the Markov chain eventually "forgets" its starting point and converges to the stationary distribution $\mu_{\pi^{\mathsf{b}}}$ at a geometric rate. Consequently, aside from an initial burn-in period, the state--action visitation frequencies can be well approximated by the stationary distribution $\mu_{\pi^{\mathsf{b}}}$. See Paulin for a formal definition of uniform ergodicity and its further implications.

<!-- chunk {"id": "body-0341", "role": "body", "section": "Assumption 4.1", "weight": 1.0} -->

With uniform ergodicity in place, two key quantities characterize, respectively, the information bottleneck in the stationary distribution and the rate of convergence toward it, both of which are critical in determining the performance of asynchronous Q-learning.

<!-- chunk {"id": "body-0342", "role": "body", "section": "Assumption 4.1", "weight": 1.0} -->

The first key quantity is the minimum state--action occupancy probability of the sample trajectory, defined formally as This metric captures the information bottleneck induced by the least-visited state-action pair along the trajectory. In particular, a smaller $\mu_{\mathsf{min}}$ indicates poorer coverage of the state-action space and, consequently, a higher chance that certain state-action pairs are insufficiently visited, which can adversely affect learning performance.

<!-- chunk {"id": "body-0343", "role": "body", "section": "Assumption 4.1", "weight": 1.0} -->

The second key quantity is the mixing time associated with the sample trajectory, defined and denoted by where we recall that $\mathsf{TV}(\cdot,\cdot)$ indicates the total-variation distance between two probability measures. Here, $P^{t}(\cdot\,|\,s,a)$ represents the distribution of $(s_{t},a_{t})$ when the sample trajectory is initialized at $(s_{0},a_{0})=(s,a)$. In words, the mixing time characterizes how quickly the Markov chain can "forget" its initial state, quantifying (the order of) the time required for the distribution of the trajectory to approach its stationary distribution.

<!-- chunk {"id": "body-0344", "role": "body", "section": "\\\\nowfnt@font@subsection4.4.4 Theoretical guarantees", "weight": 1.0} -->

With the above assumption and key quantities in place, we are now ready to present the state-of-the-art theoretical guarantees for asynchronous Q-learning, originally established by Li et al., 2024a. For simplicity, the theorem below adopts a time-invariant learning rate schedule given by | | $$\eta_{t}\equiv\eta=\frac{c_{1}\log^{3}T}{(1-\gamma)T\mu_{\mathsf{min}}},\qquad 0\leq t\leq T$$ | | (4.95a) | | for some universal constants $0<c_{1}\leq 1$. |

<!-- chunk {"id": "body-0345", "role": "body", "section": "Remark 4.3", "weight": 1.0} -->

As before, this high-probability result can be readily translated into a bound on the expected $\ell_{\infty}$-based estimation error with essentially the same sample complexity. We omit the details here and refer the reader to Li et al., 2024a for details.

<!-- chunk {"id": "body-0346", "role": "body", "section": "Remark 4.3", "weight": 1.0} -->

Given that each iteration of asynchronous Q-learning uses a single sample transition, Theorem 4.12. ‣ \nowfnt@font@subsection4.4.4 Theoretical guarantees ‣ \nowfnt@font@section4.4 Extension: asynchronous Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") demonstrates that, with high probability, the total sample size needed for asynchronous Q-learning to yield entrywise $\varepsilon$ accuracy is provided that the learning rates are suitably chosen (see (4.95a)). We next provide several remarks on the two terms appearing in this bound.

<!-- chunk {"id": "body-0347", "role": "body", "section": "Remark 4.3", "weight": 1.0} -->

Dependency on the minimum state-action occupancy. The first term in (4.96) mirrors the sample complexity of synchronous Q-learning. More specifically, recall that synchronous Q-learning achieves a sample complexity of $\widetilde{O}\big(\frac{SA}{(1-\gamma)^{4}\varepsilon^{2}}\big)$ under a generative model (cf. (4.46)). In comparison, the key distinction here is that the total number of state--action pairs (i.e., $SA$) is replaced by $1/\mu_{\mathsf{min}}$ for asynchronous Q-learning, in order to account for the non-uniform visitation frequencies induced by the Markovian sampling process. Moreover, when the target accuracy $\varepsilon$ is sufficiently small, this term becomes the dominant contribution to the sample complexity of asynchronous Q-learning. The sharpness of this term has been further confirmed by a matching algorithm-dependent lower bound established in Li et al..

<!-- chunk {"id": "body-0348", "role": "body", "section": "Remark 4.3", "weight": 1.0} -->

Dependency on the mixing time. The second term in (4.96) is nearly independent of the target accuracy (up to logarithmic factors) and can be interpreted as a burn-in time. Roughly speaking, it reflects the time required for asynchronous Q-learning to effectively emulate its synchronous counterpart despite the temporal dependence inherent in Markovian data. Notably, the mixing time of the Markov chain seems to only influence the length of this burn-in phase and becomes largely immaterial once the trajectory is sufficiently close to its stationary distribution.

<!-- chunk {"id": "body-0349", "role": "body", "section": "Remark 4.3", "weight": 1.0} -->

For the sake of brevity, we omit the full proof of Theorem 4.12. ‣ \nowfnt@font@subsection4.4.4 Theoretical guarantees ‣ \nowfnt@font@section4.4 Extension: asynchronous Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"), and refer to the synchronous and asynchronous analyses in Li et al.. Instead, we highlight a key observation that bridges the analysis of asynchronous and synchronous Q-learning. Specifically, over any time window of length $T_{0}=\widetilde{\Theta}\big(\frac{t_{\mathsf{mix}}}{\mu_{\mathsf{min}}}\big)$, classical concentration inequalities for Markov chains (e.g., Paulin) guarantee that each state-action pair $(s,a)$ is visited at least on the order of times with high probability.

<!-- chunk {"id": "body-0350", "role": "body", "section": "Remark 4.3", "weight": 1.0} -->

Consequently, it can be anticipated that within each such window of length $\widetilde{\Theta}\big(\frac{t_{\mathsf{mix}}}{\mu_{\mathsf{min}}}\big)$, the progress made by asynchronous Q-learning is at least comparable to --- if not exceeding --- that of $\widetilde{\Theta}(t_{\mathsf{mix}})$ iterations of synchronous Q-learning. This observation suggests a natural coupling between the two algorithms. When the total number of iterations $T$ is large enough, the trajectory of asynchronous Q-learning can be partitioned into windows of length $\widetilde{\Theta}\big(\frac{t_{\mathsf{mix}}}{\mu_{\mathsf{min}}}\big)$, each of which can be compared to $\widetilde{\Theta}(t_{\mathsf{mix}})$ iterations of synchronous Q-learning.

<!-- chunk {"id": "body-0351", "role": "body", "section": "Remark 4.3", "weight": 1.0} -->

Once this correspondence is established, the performance guarantees for asynchronous Q-learning follow by leveraging the analysis developed for the synchronous setting. In particular, since synchronous Q-learning requires $\widetilde{O}\big(\frac{1}{(1-\gamma)^{4}\varepsilon^{2}}\big)$ iterations to reach $\varepsilon$-accuracy, this argument suggests that asynchronous Q-learning requires $\widetilde{O}\big(\frac{1}{\mu_{\mathsf{min}}(1-\gamma)^{4}\varepsilon^{2}}\big)$ iterations to attain the same level of accuracy, provided that $T$ is large enough. We refer the interested reader to Li et al. for the complete proof.

<!-- chunk {"id": "body-0352", "role": "body", "section": "Remark 4.3", "weight": 1.0} -->

Before concluding this section, we briefly mention several minor extensions of the above results. First, careful readers may observe that the learning rate schedule in (4.95a) requires prior knowledge of the stopping time $T$ and, more importantly, the minimum state--action occupancy probability $\mu_{\mathsf{min}}$. Fortunately, this requirement can be eliminated by adopting a more data-driven, adaptive learning rate schedule without sacrificing performance; see Li et al. for details. Moreover, it is worth emphasizing that "mixing" is not strictly necessary for the success of asynchronous Q-learning.

<!-- chunk {"id": "body-0353", "role": "body", "section": "Remark 4.3", "weight": 1.0} -->

The analysis can be readily extended to settings where the Markov chain underlying the sample trajectory does not mix but instead admits a finite cover time --- namely, that within any time window of length exceeding $t_{\mathsf{cover}}$, the event that all state--action pairs are visited at least once occurs with probability at least 1/2. In this case, the analysis proceeds by partitioning the dynamics of asynchronous Q-learning into time windows of length $\widetilde{\Theta}(t_{\mathsf{cover}})$ (rather than those determined by the mixing time) and analyzing each window separately through comparisons with the synchronous counterpart. We refer the reader to Li et al. and the accompanying discussion therein for further details.

<!-- chunk {"id": "body-0354", "role": "body", "section": "\\\\nowfnt@font@section4.5 Extension: finite-horizon nonstationary MDPs", "weight": 1.0} -->

We now briefly discuss synchronous Q-learning for finite-horizon nonstationary MDPs. Both the algorithm and its analysis closely parallel those in the discounted infinite-horizon setting. We therefore omit the details here and refer interested readers to Li et al. for a complete treatment.

<!-- chunk {"id": "body-0355", "role": "body", "section": "\\\\nowfnt@font@section4.5 Extension: finite-horizon nonstationary MDPs", "weight": 1.0} -->

In a nutshell, the algorithm maintains a sequence of Q-function estimates $Q_{t,h}:{\mathcal{S}}\times{\mathcal{A}}\rightarrow\mathbb{R}$ for each iteration $t$ and time step $h$. At each iteration $t$, the algorithm updates these estimates backward from $h=H$ down to $1$ via where $0<\eta_{t}<1$ denotes the learning rate for the $t$-th iteration, and $\mathcal{T}_{t,h}$ is the empirical Bellman operator constructed from samples drawn from the generative model at step $h$ of this iteration.

<!-- chunk {"id": "body-0356", "role": "body", "section": "\\\\nowfnt@font@section4.5 Extension: finite-horizon nonstationary MDPs", "weight": 1.0} -->

More concretely, $\mathcal{T}_{t,h}$ is defined as follows: for each tuple $(s,a,h)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]$, draw an independent next-state sample compute $\mathcal{T}_{t,h}$ entrywise according to In addition, the value function estimate $V_{t,h}:{\mathcal{S}}\rightarrow\mathbb{R}$ associated with the $t$-th iterate and step $h$ is defined as To ensure the desired convergence guarantees, we also assume that the learning rates satisfy for sufficiently small universal constants $c_{1}\geq c_{2}>0$.

<!-- chunk {"id": "body-0357", "role": "body", "section": "\\\\nowfnt@font@section4.5 Extension: finite-horizon nonstationary MDPs", "weight": 1.0} -->

The next theorem establishes the $\ell_{\infty}$-based sample complexity of this synchronous Q-learning algorithm for finite-horizon MDPs.

<!-- chunk {"id": "body-0358", "role": "body", "section": "\\\\nowfnt@font@subsection4.6.1 Proof of Lemma 4.2", "weight": 1.0} -->

We would like to apply induction to establish that, for any $0\leq t\leq T$, Regarding the base case with $t=0$, this property is automatically guaranteed by our assumption. Next, suppose that (4.101) holds true for the $(t-1)$-th iteration. Recalling that $0\leq\eta_{t}\leq 1$, $0\leq r_{\pi}\leq 1_{S}$, $P_{t}\geq 0$ and $\|P_{t}\|_{1}=1$, one can invoke the update rule (4.8) to show that This establishes (4.101) for the $t$-th iteration, which completes the induction argument for proving (4.101). Moreover, taking together (4.101) and the fact that $0\leq V^{\pi}\leq\frac{1}{1-\gamma}1_{S}$ immediately reveals that

<!-- chunk {"id": "body-0359", "role": "body", "section": "\\\\nowfnt@font@subsection4.6.2 Proof of Lemma 4.3", "weight": 1.0} -->

Suppose that $t\geq T/(c_{2}\log T)$. We divide into two cases.

<!-- chunk {"id": "body-0360", "role": "body", "section": "\\\\nowfnt@font@subsection4.6.2 Proof of Lemma 4.3", "weight": 1.0} -->

For any $0\leq k\leq t/2$, it follows from the definition (4.9) of $\eta_{k}^{(t)}$ as well as the condition $0<\eta_{k}<1$ that When it comes to the case with $k>t/2$, we can apply the definition (4.9) and the condition (4.5) to reach where the last inequality holds since $k>t/2\geq T/(2c_{2}\log T)$.

<!-- chunk {"id": "body-0361", "role": "body", "section": "\\\\nowfnt@font@subsection4.6.3 Proof of Lemma 4.4", "weight": 1.0} -->

For each state $s$, the TD update gives Taking conditional expectations gives where we have used the elementary identity Since $r_{\pi}\leq 1_{S}$ and $V_{k-1}\leq(1-\gamma)^{-1}1_{S}$, we have Substituting these bounds into (4.103) and rearranging terms, we conclude the proof.

<!-- chunk {"id": "body-0362", "role": "body", "section": "\\\\nowfnt@font@subsection4.6.4 Proof of Lemma 4.5", "weight": 1.0} -->

We intend to apply Freedman's inequality to the martingale sequence $\{\widetilde{Z}_{k}\}$ defined in (4.35). Towards this end, we first bound the magnitude and cumulative conditional variance of $\widetilde{Z}_{k}$.

<!-- chunk {"id": "body-0363", "role": "body", "section": "\\\\nowfnt@font@subsection4.6.4 Proof of Lemma 4.5", "weight": 1.0} -->

We start with bounding the magnitude $\max_{k:t/2<k\leq t}\|\widetilde{Z}_{k}\|_{\infty}$. Since conditionally on the past, each coordinate of $V_{k}$ lies in an interval of length at most $\eta_{k}\gamma/(1-\gamma)$, and the squaring operator is $2/(1-\gamma)$-Lipschitz on $[0,1/(1-\gamma)]$, it follows that where we recall the definition of $\overline{\eta}$ in (4.31). This gives immediately We now move to the cumulative conditional variance $\sum_{k}\mathsf{Var}_{k-1}(\widetilde{Z}_{k})$.

<!-- chunk {"id": "body-0364", "role": "body", "section": "\\\\nowfnt@font@subsection4.6.4 Proof of Lemma 4.5", "weight": 1.0} -->

It then follows from (4.22) that Using $\eta_{k}^{2}\leq\overline{\eta}\eta_{k}$ and the definition (4.32) of $\overline{W}_{t}$, we conclude that In addition, similar to the derivation in (4.28), we record a crude bound of $\|\overline{W}_{t}\|_{\infty}\leq\frac{\overline{\eta}}{(1-\gamma)^{3}}$, and hence Applying Freedman's inequality in Lemma 2.9.

<!-- chunk {"id": "body-0365", "role": "body", "section": "\\\\nowfnt@font@subsection4.6.4 Proof of Lemma 4.5", "weight": 1.0} -->

‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") to each coordinate of $\sum_{k>t/2}\widetilde{Z}_{k}$ with $K=2\lceil\log_{2}\frac{1}{1-\gamma}\rceil$ chosen as in Step 2, we have $\frac{\widetilde{\sigma}_{w}^{2}}{2^{K}}\leq\frac{4\overline{\eta}}{(1-\gamma)^{4}}$. Taking a union bound over the $S$ coordinates yields with probability at least $1-\delta/(2T)$.

<!-- chunk {"id": "body-0366", "role": "body", "section": "\\\\nowfnt@font@subsection4.6.4 Proof of Lemma 4.5", "weight": 1.0} -->

Further, the sample-size condition (4.29) and $\varepsilon\leq\frac{1}{1-\gamma}$ give Substituting the bound into (4.36), and using $(1-\overline{\eta})^{-1}\leq 2$ and (4.104), we obtain where the last step invokes the AM-GM inequality. Solving the above relation yields Combining this with the bound (4.24) and (4.32), we arrive at with probability at least $1-\delta/(2T)$.

<!-- chunk {"id": "body-0367", "role": "body", "section": "\\\\nowfnt@font@subsection4.7.1 Proof of Lemma 4.8", "weight": 1.0} -->

The proof is similar to that of Lemma 4.2. Specifically, we would like to show by induction that, for every $t\geq 0$, We focus on proving the bounds for $Q_{t}$; once these are established, the bounds for $V_{t}$ follow immediately from the relation $V_{t}(s)=\max_{a}Q_{t}(s,a)$.

<!-- chunk {"id": "body-0368", "role": "body", "section": "\\\\nowfnt@font@subsection4.7.1 Proof of Lemma 4.8", "weight": 1.0} -->

The base case $t=0$ follows directly from the assumption of the lemma. Now suppose that (4.106) holds for the $(t-1)$-th iterate. Since $0\leq\eta_{t}\leq 1$, $0\leq r\leq 1_{SA}$, $P_{t}\geq 0$, and each row of $P_{t}$ sums to one, the update rule (4.48) yields This verifies (4.106) for the $t$-th iterate and establishes (4.50a).

<!-- chunk {"id": "body-0369", "role": "body", "section": "\\\\nowfnt@font@subsection4.7.1 Proof of Lemma 4.8", "weight": 1.0} -->

The other claim (4.50b) follows by combining (4.50a) with the fact that $0\leq Q^{\star}\leq\frac{1}{1-\gamma}1_{SA}$.

<!-- chunk {"id": "body-0370", "role": "body", "section": "\\\\nowfnt@font@subsection4.7.2 Proof of Lemma 4.9", "weight": 1.0} -->

From assumption (4.44), we have $0\leq\eta_{j}\leq 1$ for all $1\leq j\leq T$. For any $\lfloor T/2\rfloor<i\leq t\leq T$, we invoke the upper bound in that assumption to obtain where the first two inequalities follow from (4.51), and the last inequality uses $i>\lfloor T/2\rfloor$. Combining this with $\eta_{i}\leq 1$ and the definition (4.52) of $\overline{\eta}$ verifies that $0\leq\eta_{i}^{(t)}\leq\eta_{i}\leq\overline{\eta}$.

<!-- chunk {"id": "body-0371", "role": "body", "section": "\\\\nowfnt@font@subsection4.7.2 Proof of Lemma 4.9", "weight": 1.0} -->

Moreover, a telescoping argument reveals that In fact, the same argument starting at any $1\leq\tau\leq t$ yields where an empty product equals one and an empty sum equals zero. Rearranging this identity, and taking it together with the preceding calculation for $\tau=0$, we establish (4.54).

<!-- chunk {"id": "body-0372", "role": "body", "section": "\\\\nowfnt@font@subsection4.7.2 Proof of Lemma 4.9", "weight": 1.0} -->

Finally, it follows from $\eta_{i}^{(t)}\leq\overline{\eta}$ and (4.54) that

<!-- chunk {"id": "body-0373", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of part (i)", "weight": 1.0} -->

For any given $p$ and $V$, write $\sigma^{2}\coloneqq\mathsf{Var}_{p}(V)$. For every $q\in\mathcal{U}_{\rho}(p)$, observe that where the first equality uses $\sum_{s}q(s)=\sum_{s}p(s)$ as well as the support restriction in (4.65), and the second relation follows from the Cauchy-Schwarz inequality. This proves the upper bound in (4.66 ‣ Lemma 4.10. ‣ \nowfnt@font@paragraphPreliminaries: distributional robustness. ‣ \nowfnt@font@subsection4.3.5 Sharp analysis: proof of Theorem 4.6 ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")).

<!-- chunk {"id": "body-0374", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of part (i)", "weight": 1.0} -->

To establish the lower bound in (4.66 ‣ Lemma 4.10. ‣ \nowfnt@font@paragraphPreliminaries: distributional robustness. ‣ \nowfnt@font@subsection4.3.5 Sharp analysis: proof of Theorem 4.6 ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), suppose first that $\sigma\geq\sqrt{\rho}/(1-\gamma)$, and consider a specific vector $q_{1}$ as follows Since $|V(s)-p^{\top}V|\leq 1/(1-\gamma)$, every entry of $q_{1}$ is nonnegative. Moreover, direct calculation yields Consequently, $q_{1}$ lies within $\mathcal{U}_{\rho}(p)$ and attains the upper bound.

<!-- chunk {"id": "body-0375", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of part (i)", "weight": 1.0} -->

If instead $0\leq\sigma<\sqrt{\rho}/(1-\gamma)$, then $\sqrt{\rho}\,\sigma-\rho/(1-\gamma)\leq 0$, whereas the choice $q_{2}=p$ already gives $q_{2}^{\top}V-p^{\top}V=0$. This proves (4.66 ‣ Lemma 4.10. ‣ \nowfnt@font@paragraphPreliminaries: distributional robustness. ‣ \nowfnt@font@subsection4.3.5 Sharp analysis: proof of Theorem 4.6 ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) in all cases.

<!-- chunk {"id": "body-0376", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of part (i)", "weight": 1.0} -->

Finally, applying the above arguments to $-V$ immediately establishes

<!-- chunk {"id": "body-0377", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of part (ii)", "weight": 1.0} -->

Let $Q^{\pi,P^{\prime}}$ (resp. $Q^{\pi,P}$) denote the Q-function of policy $\pi$ under the transition kernel $P^{\prime}$ (resp. $P$). Let $\{(s_{k},a_{k})\}_{k\geq 0}$ represent a sample trajectory generated under policy $\pi$, and let $\tau$ be an independent random variable with The Q-function can then be expressed as the expected reward at the random stopping time $\tau$: with an analogous identity holding under $P^{\prime}$. Here and below, $\mathbb{E}_{P}[\cdot]$ denotes expectation w.r.t. the transition kernel $P$.

<!-- chunk {"id": "body-0378", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of part (ii)", "weight": 1.0} -->

To proceed, we examine the distributions of randomly stopped trajectories under different transition kernels. Conditional on $\tau=k$, let $\mathbb{P}^{\prime}_{k}$ and $\mathbb{P}_{k}$ denote the distributions of the trajectory $(s_{0},a_{0},\ldots,s_{k},a_{k})$ under $P^{\prime}$ and $P$, respectively, assuming that the initial state--action pair and the policy are the same in both cases. The chain rule for KL divergence reveals that where we use the fact that for any $q\in\mathcal{U}_{\rho}(p)$, one has $\mathsf{KL}(q\,\|\,p)\leq\chi^{2}(q\,\|\,p)\leq\rho$ (see (1.3)).

<!-- chunk {"id": "body-0379", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of part (ii)", "weight": 1.0} -->

Let $\mathbb{P}^{\prime}$ and $\mathbb{P}$ denote the joint distributions of the stopping time and the corresponding randomly stopped trajectory under the transition kernels $P^{\prime}$ and $P$, respectively. Another application of the chain rule combined with (4.108. ‣ \nowfnt@font@subsection4.7.3 Proof of Lemma 4.10 ‣ \nowfnt@font@section4.7 Appendix B: proof of auxiliary lemmas in Section 4.3 ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) yields Combining (4.107.

<!-- chunk {"id": "body-0380", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of part (ii)", "weight": 1.0} -->

‣ \nowfnt@font@subsection4.7.3 Proof of Lemma 4.10 ‣ \nowfnt@font@section4.7 Appendix B: proof of auxiliary lemmas in Section 4.3 ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) with $0\leq r\leq 1$ and Pinsker's inequality (see (1.3), or Tsybakov), we can demonstrate that which holds uniformly over all $(s,a)$ and all deterministic policy $\pi$. This in turn reveals that thereby establishing (4.67 ‣ Lemma 4.10. ‣ \nowfnt@font@paragraphPreliminaries: distributional robustness. ‣ \nowfnt@font@subsection4.3.5 Sharp analysis: proof of Theorem 4.6 ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")).

<!-- chunk {"id": "body-0381", "role": "body", "section": "\\\\nowfnt@font@section4.8 Appendix C: proof of the lower bound in Theorem 4.7. ‣ \\nowfnt@font@subsection4.3.3 Tightness and suboptimality ‣ \\nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

We now present the proof of the algorithm-dependent lower bound in Theorem 4.7. ‣ \nowfnt@font@subsection4.3.3 Tightness and suboptimality ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") for Q-learning. For brevity, we focus on the case of time-invariant learning rates, i.e., throughout the execution of the algorithm. The proof for the case of rescaled linear learning rates is similar and can be found in Li et al.. Without loss of generality, we assume throughout the proof; otherwise the lower bound in Theorem 4.7.

<!-- chunk {"id": "body-0382", "role": "body", "section": "\\\\nowfnt@font@section4.8 Appendix C: proof of the lower bound in Theorem 4.7. ‣ \\nowfnt@font@subsection4.3.3 Tightness and suboptimality ‣ \\nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

‣ \nowfnt@font@subsection4.3.3 Tightness and suboptimality ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") becomes looser than the minimax lower bound $\frac{1}{(1-\gamma)^{3}T}$ established in Azar et al. (see Theorem 3.7).

<!-- chunk {"id": "body-0383", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.1 Step 1: construction of a hard MDP", "weight": 1.0} -->

We begin by constructing a hard MDP instance $\mathcal{M}_{\mathsf{hard}}$ with 4 states and 2 actions as follows; see Figure 4.2 for an illustration. The subsequent analysis will focus on tracking the Q-learning dynamics for this specific construction.

<!-- chunk {"id": "body-0384", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.1 Step 1: construction of a hard MDP", "weight": 1.0} -->

State space. The state space of this MDP contains 4 states, namely, Action space. To streamline the presentation, we allow the action space to vary across states. Let ${\mathcal{A}}_{s}$ represent the action space associated with each state $s\in{\mathcal{S}}$, which we specify as follows: In other words, only state 1 admits more than one action, while all other states are associated with a single action.

<!-- chunk {"id": "body-0385", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.1 Step 1: construction of a hard MDP", "weight": 1.0} -->

Probability transition kernel and reward function.

<!-- chunk {"id": "body-0386", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.1 Step 1: construction of a hard MDP", "weight": 1.0} -->

States $0$ and $3$ are absorbing, while from states $1$ and $2$ the process either remains in the same state or transitions to state $0$. Moreover, state $0$ yields zero immediate reward; once it is entered, no further rewards can be obtained.

<!-- chunk {"id": "body-0387", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.1 Step 1: construction of a hard MDP", "weight": 1.0} -->

In fact, the MDP construction bears some similarity with that in Section 3.4.1 for the minimax lower bounds, with the key distinction being that the action space is now augmented to include at least two actions in order to capture the over-estimation issue of Q-learning. Motivated by the construction in Section 3.4.1 (see (3.67)), we choose the parameter $p$ as A careful reader may also notice the inclusion of state 3, which is isolated and absorbing. As we shall see later, this state is introduced to simplify a small part of the analysis.

<!-- chunk {"id": "body-0388", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.1 Step 1: construction of a hard MDP", "weight": 1.0} -->

To facilitate the subsequent convergence analysis of Q-learning on this MDP, we first characterize its optimal value function and Q-function. The proof is deferred to the end of this section.

<!-- chunk {"id": "body-0389", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.2 Step 2: preliminary calculation of Q-learning iterates", "weight": 1.0} -->

We now embark on the analysis of Q-learning for the MDP instance constructed in Step 1. As before, we let $P_{t}$ encode the empirical transitions such that for any triple $(s,a,s^{\prime})$, where $s_{t}(s,a)$ denotes the sample collected during the $t$-th iteration w.r.t. the $(s,a)$ pair. Given that state 2 has a singleton action space, we simplify the notation by writing In what follows, we first introduce some notation and basic properties concerning the learning rates, and then slightly expand the Q-learning updates for each state.

<!-- chunk {"id": "body-0390", "role": "body", "section": "\\\\nowfnt@font@paragraphPreliminary facts about learning rates", "weight": 1.0} -->

Let us introduce the following notation about learning rates which will be convenient for analyzing the Q-learning iterations: A direct geometric-sum calculation gives for any given integer $0\leq\tau<t$.

<!-- chunk {"id": "body-0391", "role": "body", "section": "\\\\nowfnt@font@paragraphState 0", "weight": 1.0} -->

To begin, since $Q_{0}=V_{0}=0$ and state 0 is absorbing, the Q-learning update rule implies that, for all $t\geq 1$,

<!-- chunk {"id": "body-0392", "role": "body", "section": "\\\\nowfnt@font@paragraphState 1", "weight": 1.0} -->

For state 1, the Q-learning iterates satisfy

<!-- chunk {"id": "body-0393", "role": "body", "section": "\\\\nowfnt@font@paragraphState 2", "weight": 1.0} -->

The Q-learning update combined with (4.116) gives Therefore, for any $t$ and $\tau<t$, applying (4.118) recursively leads to where $\eta_{k}^{(t)}$ has been defined in (4.114). Recalling from (4.115b) that we can rearrange terms in (4.119) to reach In particular, in the special case where $\tau=0$ (so that $V_{\tau}=V_{0}=0$), this identity simplifies to where we recall the definition of $\eta_{0}^{(t)}$ in (4.114).

<!-- chunk {"id": "body-0394", "role": "body", "section": "\\\\nowfnt@font@paragraphState 2", "weight": 1.0} -->

Moreover, we know that $\mathbb{E}[P_{k}(2\,|\,2)]=p$ by construction, which together with the identity (4.121) and Lemma 4.14 leads to Similarly, applying the above argument to (4.120) and rearranging terms, we obtain, for any integer $0\leq\tau<T$,

<!-- chunk {"id": "body-0395", "role": "body", "section": "\\\\nowfnt@font@paragraphState 3", "weight": 1.0} -->

When it comes to state 3, it holds that Recognizing that $V^{\star}=\frac{1}{1-\gamma}$ (see Lemma 4.14) obeys we can combine these two identities to arrive at

<!-- chunk {"id": "body-0396", "role": "body", "section": "\\\\nowfnt@font@paragraphRoadmap", "weight": 1.0} -->

In what follows, we divide the analysis into three parts based on the learning rate $\eta$: small ($0<\eta\leq\frac{4}{(1-\gamma)T}$), large ($\eta\geq\frac{1}{(1-\gamma)^{2}T}$), and moderate ($\frac{4}{(1-\gamma)T}<\eta\leq\frac{1}{(1-\gamma)^{2}T}$). Each regime is tackled in its own subsection below. In particular, the regimes with small and large learning rates will be analyzed by lower bounding the mean and variance of $V^{\star}-V_{T}$, respectively, for which it suffices to analyze this state that has a single available action. The moderate learning rate regime presents the main technical challenge. For this regime, we analyze the dynamics of state 1, which, by admitting two actions, captures the over-estimation issue; the dynamics of state 3 will also be invoked later to facilitate the analysis.

<!-- chunk {"id": "body-0397", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.3 Step 3: the regime with small learning rates", "weight": 1.0} -->

Suppose now the learning rate satisfies which, as we shall see, is fairly small. In this regime, it suffices to look at the dynamics associated with state 2 (which has a single action). Our strategy is to show that, under such a small learning rate, the bias $V^{\star}-\mathbb{E}\big[V_{t}\big]$ does not decay sufficiently quickly and therefore remains large after $T$ iterations.

<!-- chunk {"id": "body-0398", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.3 Step 3: the regime with small learning rates", "weight": 1.0} -->

Towards this end, we first recall from (4.122) that which reduces the problem to deriving a lower bound on $\eta_{0}^{(T)}$. Observe that provided that $\gamma\geq 3/4$ and $\eta\leq\frac{4}{(1-\gamma)T}$. As a consequence, where the first inequality holds due to the elementary fact $\log(1-x)\geq-1.5x$ for all $0\leq x\leq 0.5$. Taking the above results collectively yields thus indicating that provided that $T\geq c_{3}/(1-\gamma)^{2}$. This establishes the advertised lower bound (4.47. ‣ \nowfnt@font@subsection4.3.3 Tightness and suboptimality ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) for this regime.

<!-- chunk {"id": "body-0399", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.4 Step 4: the regime with large learning rates", "weight": 1.0} -->

Next, consider the regime with corresponding to large learning rates. In this regime, it is again sufficient to look at state 2. In contrast to the small learning rate regime where we analyze the bias, we now aim to show that the variance of $V_{T}$ is large. This is motivated by the intuition that larger learning rates can lead to greater variability in estimating optimal values.

<!-- chunk {"id": "body-0400", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.4 Step 4: the regime with large learning rates", "weight": 1.0} -->

Before proceeding, we first note that if $\eta>\frac{4}{(1-\gamma)T}$ (which covers the range $\eta\geq\frac{1}{(1-\gamma)^{2}T}$ for $\gamma\geq 3/4$), then one has where the last line makes use of the elementary inequality $(1-x)^{1/x}\leq e^{-1}$ for all $0<x<1$. This combined with (4.122b) yields an upper bound on the bias: We now turn to the variance of $V_{T}$. Recalling the decomposition (4.120) of $V_{T}$, we intend to exploit martingale properties to lower-bound its variance.

<!-- chunk {"id": "body-0401", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.4 Step 4: the regime with large learning rates", "weight": 1.0} -->

Then, by the law of total variance and standard martingale properties, we have where (i) arises from the above assumptions on $W_{0}$ and $\{Z_{k}\}$. In words, this decomposes the variance of a martingale sum by summing the expected conditional variances over time. Consequently, for any $0\leq\tau<T-1$, applying inequality (4.130) to the decomposition (4.120) (with $\tau$ replaced by $\tau+1$) yields where the identity arises from the fact that $P_{k}(2\,|\,2)$ is a Bernoulli random variable with mean $p$, and the last line uses the choice (4.110) of $p$ and the elementary fact $\mathbb{E}[X^{2}]\geq(\mathbb{E}[X])^{2}$.

<!-- chunk {"id": "body-0402", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.4 Step 4: the regime with large learning rates", "weight": 1.0} -->

As we will see shortly, the rationale for replacing $\mathbb{E}\big[\big(V_{k-1}\big)^{2}\big]$ with $\big(\mathbb{E}\big[V_{k-1}\big]\big)^{2}$ is that the mean $\mathbb{E}\big[V_{k-1}\big]$ becomes quite large beyond a certain time threshold and is easier to compute.

<!-- chunk {"id": "body-0403", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.4 Step 4: the regime with large learning rates", "weight": 1.0} -->

To further control (4.131), we develop a lower bound on $\mathbb{E}[V_{k-1}]$. Given (4.129) and the facts that $V_{0}=0$ and $V^{\star}=\frac{3}{4(1-\gamma)}$ (see Lemma 4.14), one is allowed to choose $0<\tau\leq T$ such that It is also seen from (4.122b) that $\mathbb{E}\big[V_{k}\big]$ is monotonically increasing in $k$, and hence namely, $\mathbb{E}[V_{k}]$ becomes large once $k$ exceeds the threshold $\tau$. Combine this inequality with (4.131) to yield where the last line arises from (4.114) and calculates the sum of the geometric sequence.

<!-- chunk {"id": "body-0404", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.4 Step 4: the regime with large learning rates", "weight": 1.0} -->

Recalling that $\eta(1-\gamma p)\leq 1/3$ (cf. (4.126a)), one can deduce that where the second line follows from (4.123), and the two inequalities in the last line arise from (4.132) and (4.129), respectively. Moreover, it is also readily seen that Substitute the above two inequalities into (4.133) to yield with the proviso that $\eta\geq\frac{1}{(1-\gamma)^{2}T}$ and $\gamma\geq 3/4$. This proves the claimed lower bound (4.47. ‣ \nowfnt@font@subsection4.3.3 Tightness and suboptimality ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) for this regime.

<!-- chunk {"id": "body-0405", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.5 Step 5: the regime with moderate learning rates", "weight": 1.0} -->

We now turn to the regime of moderate learning rates, namely, This is the regime in which Q-learning is most effective, and at the same time, the most challenging to analyze when developing lower bounds. Throughout this case, we make note of the property which has been justified previously in (4.128). We shall focus attention on the dynamics w.r.t. state $1$ and its associated value function $V_{t}$. Note that the presence of 2 available actions at this state is deliberately designed to capture the over-estimation issue inherent in Q-learning.

<!-- chunk {"id": "body-0406", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5.1: decoupling the impact of initialization", "weight": 1.0} -->

It is slightly more convenient to work with a Q-learning sequence initialized at the true optimal value. We therefore introduce an auxiliary sequence governed by the following update rule: where $Q^{\star}(1,a)$ has been computed in Lemma 4.14. Evidently, $\{\widehat{Q}_{t}(a)\}$ corresponds to a Q-learning sequence initialized at the ground truth. To decouple the effect of initialization from the original dynamics of $Q_{t}(1,a)$, we show that the discrepancy resulting from the different initializations of $\widehat{Q}_{t}(a)$ and $Q_{t}(1,a)$ vanishes geometrically, i.e., The proof is postponed to Section 4.8.6.

<!-- chunk {"id": "body-0407", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5.1: decoupling the impact of initialization", "weight": 1.0} -->

In light of this bound (4.137), we focus on bounding the auxiliary sequence $\widehat{Q}_{t}$ in the sequel, and defer translating the result back to $Q_{t}(1,a)$ until the final sub-step of the proof. Before proceeding, we record a crude lower bound on $\widehat{V}_{t}$: In other words, it shows that $\widehat{V}_{t}$ has the correct order with nontrivial probability. The proof is postponed to Section 4.8.6.

<!-- chunk {"id": "body-0408", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5.2: deriving recursive relations about estimation errors", "weight": 1.0} -->

We now study the over-estimation error of the auxiliary sequence $\widehat{Q}_{t}$ (cf. (4.136)). Define the error sequence Our objective is to show that $\Delta_{T,\mathsf{max}}$ is large in expectation (so that $\widehat{Q}_{t}(a)$ overestimates $Q^{\star}(1,a)$), thus putting the "over-estimation" issue that fundamentally slows convergence on a rigorous footing.

<!-- chunk {"id": "body-0409", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5.2: deriving recursive relations about estimation errors", "weight": 1.0} -->

To do so, a key step lies in establishing recursive relations about $\Delta_{t,\mathsf{max}}$. According to the update rule (4.136) and the Bellman optimality equation $Q^{\star}(1,a)=1+\gamma pV^{\star}$, we have where the last line holds since $\widehat{V}_{t-1}-V^{\star}=\max_{a}\big(\widehat{Q}_{t-1}(a)-V^{\star}\big)=\max_{a}\Delta_{t-1}(a)$. Applying this relation recursively yields where we use the initialization $\Delta_{0}(a)=0$ (by construction).

<!-- chunk {"id": "body-0410", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5.3: lower bounding $\\mathbb{E}[\\xi_{t,\\mathsf{max}}]$", "weight": 1.0} -->

As can be seen from the recursion (4.141), a crucial step is to control $\xi_{t,\mathsf{max}}$, which involves the maximum of multiple random quantities. Towards this end, we develop a lower bound on $\mathbb{E}[\xi_{t,\mathsf{max}}]$ as follows; the proof is deferred to Section 4.8.7.

<!-- chunk {"id": "body-0411", "role": "body", "section": "Remark 4.4", "weight": 1.0} -->

Property (4.135) guarantees that $\widehat{\tau}$ (cf. (4.142)) is well-defined.

<!-- chunk {"id": "body-0412", "role": "body", "section": "Remark 4.5", "weight": 1.0} -->

Note that $\mathbb{E}[\xi_{t,\mathsf{max}}]$ is strictly positive due to the presence of the max operator together with the availability of more than one action. In contrast, when there is only a single action $a$, one readily has $\mathbb{E}[\xi_{t,\mathsf{max}}]=\mathbb{E}[\xi_{t}(a)]=0$. This distinction gives rise to a fundamental difference in sample complexity between the cases $A=1$ and $A\geq 2$, leading respectively to the horizon dependency $\frac{1}{(1-\gamma)^{3}}$ and $\frac{1}{(1-\gamma)^{4}}$.

<!-- chunk {"id": "body-0413", "role": "body", "section": "Remark 4.5", "weight": 1.0} -->

Substituting (4.143) into (4.141) reveals that, for all $t\geq\widehat{\tau}$, leaving us with a deterministic recursive relation to solve.

<!-- chunk {"id": "body-0414", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5.4: solving the recursion (4.144)", "weight": 1.0} -->

To solve the above recursion, it is convenient to introduce the following auxiliary scalar sequence: initialized at $x_{\widehat{\tau}}=0$, where $\widehat{\tau}$ has been defined in (4.142). A direct comparison reveals that which follows readily from the iterative expansion of (4.145. ‣ \nowfnt@font@subsection4.8.5 Step 5: the regime with moderate learning rates ‣ \nowfnt@font@section4.8 Appendix C: proof of the lower bound in Theorem 4.7 ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")): A straightforward calculation shows that the sequence (4.145.

<!-- chunk {"id": "body-0415", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5.4: solving the recursion (4.144)", "weight": 1.0} -->

‣ \nowfnt@font@subsection4.8.5 Step 5: the regime with moderate learning rates ‣ \nowfnt@font@section4.8 Appendix C: proof of the lower bound in Theorem 4.7 ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) obeys where the second equality follows by calculating the sum of the geometric sequence, and the last inequality holds as long as $\big(1-\eta(1-\gamma p)\big)^{T-\widehat{\tau}+1}\leq 6/7$ (see (4.142)). Combining this with (4.146. ‣ \nowfnt@font@subsection4.8.5 Step 5: the regime with moderate learning rates ‣ \nowfnt@font@section4.8 Appendix C: proof of the lower bound in Theorem 4.7 ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) yields

<!-- chunk {"id": "body-0416", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5.5: putting all this together", "weight": 1.0} -->

Thus far, we have established the claimed lower bound for the auxiliary sequence $\widehat{Q}_{t}$. To complete the argument, it remains to connect it to the original sequence $Q_{t}$. To do so, combine the lower bound (4.147. ‣ \nowfnt@font@subsection4.8.5 Step 5: the regime with moderate learning rates ‣ \nowfnt@font@section4.8 Appendix C: proof of the lower bound in Theorem 4.7 ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) with (4.137) to yield As it turns out, the last term in the above display can be easily handled with the aid of $V_{T}$.

<!-- chunk {"id": "body-0417", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5.5: putting all this together", "weight": 1.0} -->

Specifically, taking this result and (4.125) collectively, we arrive at Apply the elementary inequality $\max\{a,b\}\geq\frac{1}{2}(a+b)$ to obtain We have thus established the desired lower bound for the moderate learning-rate regime, which, together with the bounds in (4.127) and (4.134) for the other two regimes, completes the proof of Theorem 4.7. ‣ \nowfnt@font@subsection4.3.3 Tightness and suboptimality ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective").

<!-- chunk {"id": "body-0418", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of property (4.137)", "weight": 1.0} -->

We prove this claim by induction. The base case $t=0$ follows trivially. Assume now the hypothesis holds for $t-1$. By combining the inductive hypothesis (4.137) for the $(t-1)$-th iteration with the definitions of $V_{t-1}$ and $\widehat{V}_{t-1}$, we obtain Given the update rules of $Q_{t}(1,a)$ and $\widehat{Q}_{t}(a)$, their difference evolves as where the first inequality invokes the induction hypothesis for the $(t-1)$-th iteration, and the second follows since $P_{t}(1\mid 1,a)\leq 1$. This completes the inductive step and, in turn, establishes the result for all $t\geq 0$.

<!-- chunk {"id": "body-0419", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of property (4.138)", "weight": 1.0} -->

We find it convenient to introduce a second auxiliary sequence defined by the recursion: In words, this sequence corresponds to the Q-learning iterates in a simplified setting with only a single available action, effectively removing the max operator. Given that $\widehat{V}_{t}=\max_{a}\widehat{Q}_{t}(a)\geq\widehat{Q}_{t}$, it is straightforward to verify that, for all $t\geq 0$, We use the sequence $\overline{Q}_{t}$ to lower-bound $\widehat{V}_{t}$, as its simpler structure allows us to more easily characterize the evolution of the lower envelope of the Q-iterates. First, observe that $\overline{Q}_{t}$ admits the decomposition: where the last line results from (4.115a). It then comes down to controlling $\sum_{k}z_{k}$.

<!-- chunk {"id": "body-0420", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of property (4.138)", "weight": 1.0} -->

By construction, the sequence $\{z_{k}\}$ forms a martingale satisfying where the last inequality follows from the basic property $0\leq\overline{Q}_{k-1}\leq\frac{1}{1-\gamma}$ (akin to Lemma 4.8) and the fact that $\big|P_{k}(1\,|\,1,1)-p\big|\leq\max\{p,1-p\}=p$ since $p=\frac{4\gamma-1}{3\gamma}$ and $\gamma\geq 3/4$. In order to invoke Freedman's inequality to control (4.150.

<!-- chunk {"id": "body-0421", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of property (4.138)", "weight": 1.0} -->

‣ \nowfnt@font@subsection4.8.6 Proof of auxiliary properties ‣ \nowfnt@font@section4.8 Appendix C: proof of the lower bound in Theorem 4.7 ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), we need to bound the conditional variance. Given these properties and the fact that $P_{k}(1\,|\,1,1)$ is a Bernoulli random variable with mean $p$, we obtain Here, the penultimate inequality relies on the fact $0\leq\overline{Q}_{k-1}\leq\frac{1}{1-\gamma}$ (akin to Lemma 4.8) and the choice of $p$, whereas the last inequality results from the following condition (derived through (4.115a)) Freedman's inequality (see Lemma 2.9.

<!-- chunk {"id": "body-0422", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of property (4.138)", "weight": 1.0} -->

‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") with $K_{0}=1$) then implies that with probability at least $1-\delta$.

<!-- chunk {"id": "body-0423", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of property (4.138)", "weight": 1.0} -->

To continue, observe that provided that $T\geq\frac{50}{(1-\gamma)^{2}}$. Setting $\delta=1/2$ in (4.151. ‣ \nowfnt@font@subsection4.8.6 Proof of auxiliary properties ‣ \nowfnt@font@section4.8 Appendix C: proof of the lower bound in Theorem 4.7 ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) then yields with probability at least $1/2$. Combine this with the decomposition (4.150. ‣ \nowfnt@font@subsection4.8.6 Proof of auxiliary properties ‣ \nowfnt@font@section4.8 Appendix C: proof of the lower bound in Theorem 4.7 ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and the property (4.149.

<!-- chunk {"id": "body-0424", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of property (4.138)", "weight": 1.0} -->

‣ \nowfnt@font@subsection4.8.6 Proof of auxiliary properties ‣ \nowfnt@font@section4.8 Appendix C: proof of the lower bound in Theorem 4.7 ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) to conclude with probability at least $1/2$, where the last identity relies on the choice (4.110) of $p$. This completes the proof of (4.138).

<!-- chunk {"id": "body-0425", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.7 Proof of Lemma 4.15", "weight": 1.0} -->

In light of the definition (4.140), it is convenient to express, for every $t$, where we have used the fact that $\mathbb{E}[\xi_{t}(a)]=0$. Importantly, the summation within the absolute value operator is a martingale sum. To be more precise, define where $\{z_{k}\}$ forms a martingale sequence since In order to control $\mathbb{E}[|\zeta_{t}|]$, we first seek to analyze the tail of $|\zeta_{t}|$.

<!-- chunk {"id": "body-0426", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.7 Proof of Lemma 4.15", "weight": 1.0} -->

To do so, we claim that, for any $0<\delta<1$, To validate this bound, we first notice that where we have used $|\widehat{V}_{k-1}|\leq\frac{1}{1-\gamma}$ according to Lemma 4.8. In addition, we can further bound the aggregate condition variance as where the last inequality comes from the fact that $|\widehat{V}_{k-1}|\leq\frac{1}{1-\gamma}$, the assumption that $\gamma\geq 3/4$ and the choice $p=\frac{4\gamma-1}{3\gamma}$. These bounds, taken together with Freedman's inequality (see Lemma 2.9. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") with $K_{0}=1$), justify the tail bound (4.153).

<!-- chunk {"id": "body-0427", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.7 Proof of Lemma 4.15", "weight": 1.0} -->

Next, we make note of a crude deterministic bound: which is a consequence of the facts that $|\widehat{V}_{k-1}|\leq\frac{1}{1-\gamma}$ (see Lemma 4.8) and $\sum_{k=1}^{t}\eta(1-\eta)^{t-k}\leq\eta\cdot\frac{1}{1-(1-\eta)}=1$. This immediately implies that Thus, setting $\delta=\delta_{0}\in$ in (4.153) reveals that, with probability at least $1-\delta_{0}$, When $T\geq\frac{1}{(1-\gamma)^{2}}$, one can guarantee that Here, (i) follows from (4.155), while (ii) holds due to the choice of $\delta_{0}$.

<!-- chunk {"id": "body-0428", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.7 Proof of Lemma 4.15", "weight": 1.0} -->

It thus suffices to lower bound $\mathbb{E}[|\zeta_{t}|^{2}]$ for $t\geq\widehat{\tau}$, where we recall the definition According to (4.135), it satisfies $1\leq\widehat{\tau}\leq T$. First, observe that for any $t\geq\widehat{\tau}$, the martingale properties about $\{z_{k}\}$ give where the first line relies on (4.130), and the last step makes use of the constraint $\widehat{V}_{k-1}\geq\frac{1}{4(1-\gamma)}$.

<!-- chunk {"id": "body-0429", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.7 Proof of Lemma 4.15", "weight": 1.0} -->

To further control the right-hand side, we take $\tau^{\prime}\coloneqq\max\big\{t-\frac{1}{\eta},1\big\}$ and show that where (i) arises from (4.138), and (ii) is valid as long as the following property holds for $t\geq\widehat{\tau}$ (which will be proven towards the end of this subsection) We are now well equipped to control $\mathbb{E}[\xi_{t,\mathsf{max}}]$ using the property (4.157).

<!-- chunk {"id": "body-0430", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.7 Proof of Lemma 4.15", "weight": 1.0} -->

Recalling the expression of $B$ in (4.156), we see that bounding $\mathbb{E}[|\zeta_{t}|^{2}]/B$ reduces to controlling the following two quantities: For the first term in (4.161), recalling that $\delta_{0}=\frac{(1-\gamma)^{2}}{2}\mathbb{E}\big[|\zeta_{t}|^{2}\big]$, we can demonstrate that where the first inequality is due to (4.159), and the second inequality arises since $\eta\geq\frac{4}{(1-\gamma)T}$ (given the range of the learning rates in this case).

<!-- chunk {"id": "body-0431", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.7 Proof of Lemma 4.15", "weight": 1.0} -->

Combine this with (4.159) to yield Turning to the second term in (4.161), we observe that Here, (i) follows from (4.159) and (4.162) since \(ii\) arises from (4.160); and (iii) relies on the fact $\eta\gtrsim\frac{1}{(1-\gamma)T}$ (given the range of the learning rates considered in this step).

<!-- chunk {"id": "body-0432", "role": "body", "section": "\\\\nowfnt@font@subsection4.8.7 Proof of Lemma 4.15", "weight": 1.0} -->

Substituting the above relations into (4.157) and using the expression of $B$ in (4.156), we reach for some numerical constant $c>0$. Thus, this proves property (4.143), as long as the claim (4.160) can be established.

<!-- chunk {"id": "body-0433", "role": "body", "section": "\\\\nowfnt@font@section4.9 Notes", "weight": 1.0} -->

The asymptotic convergence of TD learning and Q-learning --- namely, their convergence behavior as the number of iterations tends to infinity, with all other parameters held fixed --- has been extensively studied since its early development, e.g., Tsitsiklis and Van Roy; Tsitsiklis; Jaakkola et al.; Szepesvári; Borkar and Meyn; Devraj and Meyn; Li et al.. Recently, substantial research efforts have shifted toward understanding the non-asymptotic performance of model-free methods, which elucidates how key problem parameters --- in addition to the number of iterations --- affect algorithmic performance.

<!-- chunk {"id": "body-0434", "role": "body", "section": "\\\\nowfnt@font@section4.9 Notes", "weight": 1.0} -->

For TD learning, finite-time, finite-sample analyses have been developed in a growing body of recent work, including but not limited to Bhandari et al.; Lakshminarayanan and Szepesvari; Srikant and Ying; Xu et al.; Doan et al. ); Cai et al.; Chen et al.; Mou et al.; Kaledin et al.; Chen et al.; Khamaru et al.; Li et al.; Chen et al.; Patil et al.; Li et al.; Mou et al.; Samsonov et al.; Srikant; Chen et al.; Durmus et al.. In parallel, finite-time, finite-sample performance guarantees for Q-learning and its variants have been established, e.g., Kearns and Singh; Even-Dar and Mansour; Murphy; Beck and Srikant; Azar et al.; Wainwright; Chen et al.; Qu and Wierman; Xu and Gu; Li et al.; Chen et al.; Li et al.; Jin et al.; Jiao et al..

<!-- chunk {"id": "body-0435", "role": "body", "section": "\\\\nowfnt@font@section4.9 Notes", "weight": 1.0} -->

Since TD learning and Q-learning can be viewed as instances of stochastic approximation, a notable portion of the existing theoretical analyses builds upon classical techniques from stochastic approximation theory, along with various modern extensions of these techniques. Prominent examples include the ODE method (e.g., Borkar and Meyn; Borkar et al.; Meyn ), Stein's method (e.g., Srikant and Ying; Srikant ), Lyapunov-drift approach (e.g., Chen et al.; Cayci et al.; Chen et al.; Chen ), and extensions to two-time-scale settings (e.g., Konda and Tsitsiklis ), among others. See also the tutorial Meyn for the stability of Q-learning with linear function approximation. The continued development of these techniques has provided versatile tools for analyzing not only TD learning and Q-learning, but also a range of model-free variants, including TD learning with gradient correction (TDC), gradient TD learning, Zap Q-learning, SARSA, momentum Q-learning, double Q-learning, and so.

<!-- chunk {"id": "body-0436", "role": "body", "section": "\\\\nowfnt@font@section4.9 Notes", "weight": 1.0} -->

It is worth noting, however, that these stochastic approximation techniques alone may be insufficient to establish the sharp performance guarantees for TD learning and Q-learning in Theorems 4.1 ). ‣ \nowfnt@font@subsection4.2.2 Theoretical guarantees ‣ \nowfnt@font@section4.2 Temporal difference learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") and 4.6. ‣ \nowfnt@font@subsection4.3.2 Theoretical guarantees ‣ \nowfnt@font@section4.3 Q-learning ‣ Chapter 4 RL with a generative model: the model-free approach ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"). Achieving these tight guarantees requires additional proof ideas that carefully exploit the intrinsic variance structure of the MDP, a key ingredient underlying the state-of-the-art analysis in Li et al..

<!-- chunk {"id": "body-0437", "role": "body", "section": "\\\\nowfnt@font@section4.9 Notes", "weight": 1.0} -->

In addition, while the sample inefficiency and overestimation bias of Q-learning have long been observed in practice --- motivating algorithmic variants such as double Q-learning --- formal lower bounds on the iteration complexity of Q-learning were not established until Li et al.. Notably, Wainwright conjectured, based on numerical evidence, that the tight dependence of the sample complexity of Q-learning on the effective horizon scales as $\widetilde{O}\big(\frac{1}{(1-\gamma)^{4}}\big)$. However, prior to Li et al., neither matching upper nor lower bounds confirming this scaling were available.

<!-- chunk {"id": "body-0438", "role": "body", "section": "\\\\nowfnt@font@section4.9 Notes", "weight": 1.0} -->

With the aim of improving the sample complexity of Q-learning while preserving its model-free nature, more sophisticated algorithmic techniques have been proposed and analyzed in the literature. For example, a variance-reduced variant of Q-learning --- drawing inspiration from variance-reduction methods in stochastic optimization, particularly stochastic variance-reduced gradient (SVRG) --- has been shown to achieve the minimax-optimal sample complexity for all $\varepsilon\in(0,1]$. At a high level, this approach partitions the iterative process into epochs. At the beginning of each epoch, a batch of samples is used to construct increasingly more accurate reference estimates of the value function. Subsequent stochastic approximation updates incorporate these references by combining them with fresh stochastic samples to reduce variability, thereby accelerating convergence. We refer interested readers to Wainwright; Li et al.; Mou et al.; Xia et al. for further details on both synchronous and asynchronous Q-learning with variance reduction. Notably, however, no existing model-free algorithm is known to attain minimax optimality when $\varepsilon\gg 1$.

<!-- chunk {"id": "body-0439", "role": "body", "section": "\\\\nowfnt@font@section4.9 Notes", "weight": 1.0} -->

This suggests the inherent statistical suboptimality of model-free approaches in the most sample-hungry regime. Finally, we note that variance-reduction techniques have also been incorporated into TD learning for policy evaluation; see, for example, khamaru2021temporal; Xu et al.; Li et al..

<!-- chunk {"id": "body-0440", "role": "body", "section": "Chapter 5 Online RL", "weight": 1.0} -->

We now turn to online reinforcement learning, where an agent interacts with an unknown environment sequentially to collect data and learn a near-optimal policy. In contrast to the generative model setting --- where arbitrary state--action pairs can be queried on demand --- an agent in online RL must collect data by executing policies and observing trajectories in real time. This restriction couples data collection with decision-making, necessitating carefully designed exploration strategies that acquire informative samples without sacrificing long-term performance. Consequently, a central challenge of online RL lies in optimally balancing exploration and exploitation under a limited sampling budget.

<!-- chunk {"id": "body-0441", "role": "body", "section": "\\\\nowfnt@font@section5.1 Problem formulation", "weight": 1.0} -->

In this chapter, we focus primarily on online episodic RL formulated in finite-horizon nonstationary MDPs, a setting that has been studied most extensively and for which the statistical limits have been characterized even in the most sample-limited regime. Its counterpart in discounted infinite-horizon MDPs remains not fully solved to date (see, e.g., Lattimore and Hutter; Strehl et al.; Dong et al.; Zhang et al.; Szita and Szepesvári; Zhou et al.; Ji and Li ) and calls for further investigation.

<!-- chunk {"id": "body-0442", "role": "body", "section": "\\\\nowfnt@font@paragraphSampling protocol", "weight": 1.0} -->

To be precise, we model the unknown environment as a finite-horizon nonstationary MDP $\mathcal{M}=(\mathcal{S},\mathcal{A},H,P,r)$. For ease of exposition, we assume that the reward function $r=\{r_{h}\}_{h=1}^{H}$ is fully known to the agent, an assumption that can be relaxed substantially without fundamentally altering the underlying statistical limits and incurs only minor additional technical complications. By contrast, the transition kernel $P=\{P_{h}\}_{h=1}^{H}$ is assumed to be unknown a priori, constituting the primary source of uncertainty in the online RL setting studied in this chapter. The agent is permitted to interact with the MDP over $K$ episodes, each of length $H$.

<!-- chunk {"id": "body-0443", "role": "body", "section": "\\\\nowfnt@font@paragraphSampling protocol", "weight": 1.0} -->

In each episode $k=1,\ldots,K$, the sampling protocol of an online RL algorithm proceeds as follows: Initialization. The initial state $s_{1}^{k}$ of each episode $k$ is drawn independently according to where $\rho\in\Delta(\mathcal{S})$ denotes an (unknown) initial state distribution.

<!-- chunk {"id": "body-0444", "role": "body", "section": "\\\\nowfnt@font@paragraphSampling protocol", "weight": 1.0} -->

Policy selection. Based on the information collected in episodes $1$ through $k-1$, the agent selects a policy $\pi^{k}=\{\pi_{h}^{k}\}_{h=1}^{H}$.

<!-- chunk {"id": "body-0445", "role": "body", "section": "\\\\nowfnt@font@paragraphSampling protocol", "weight": 1.0} -->

Consequently, learning the terminal transition kernel $P_{H}$ is unnecessary, as all actions yield zero rewards at step $H+1$. Since each trajectory has length $H$, the total sample size can be understood as

<!-- chunk {"id": "body-0446", "role": "body", "section": "\\\\nowfnt@font@paragraphExploration-exploitation tradeoff", "weight": 1.0} -->

A fundamental challenge in online RL arises from the exploration--exploitation tradeoff: the agent must collect informative samples to learn the unknown transition kernel, while simultaneously seeking policies that maximize cumulative rewards. Compared to the generative model setting, at least two aspects significantly complicate matters.

<!-- chunk {"id": "body-0447", "role": "body", "section": "\\\\nowfnt@font@paragraphExploration-exploitation tradeoff", "weight": 1.0} -->

Coverage of the state-action space. Effective learning typically requires adequate coverage of the state--action space, which is difficult to guarantee under online sampling protocols. In particular, the agent does not know a priori which regions of the state--action space are reachable through sample rollouts, nor how to reach them. This contrasts sharply to the generative model setting, where one can query arbitrary state--action pairs at any step of the MDP.

<!-- chunk {"id": "body-0448", "role": "body", "section": "\\\\nowfnt@font@paragraphExploration-exploitation tradeoff", "weight": 1.0} -->

Complicated statistical dependency across time. Samples in online RL are collected sequentially and depend on the agent's past decisions. This creates complex statistical dependencies across both samples and time. In contrast, the samples studied in Chapters 3 and 4 under the generative model are statistically independent, a feature that greatly simplifies both algorithm design and theoretical analysis.

<!-- chunk {"id": "body-0449", "role": "body", "section": "\\\\nowfnt@font@paragraphPerformance metric: regret", "weight": 1.0} -->

To evaluate the performance of an online RL algorithm, arguably one of the most widely used metrics is the (cumulative) regret over all $K$ episodes: This metric quantifies the aggregate performance gap --- expressed in terms of the resulting value functions --- between the agent and an oracle that always acts optimally. Importantly, regret provides a natural way to formalize the exploration--exploitation tradeoff: it captures both the cost of exploration, since exploratory actions may yield lower rewards, and the cost of insufficient exploitation, as inaccurate model estimates arising from limited data can adversely affect decision-making. Achieving low regret implies that the algorithm can efficiently identify near-optimal policies while keeping the cumulative performance loss under control.

<!-- chunk {"id": "body-0450", "role": "body", "section": "\\\\nowfnt@font@paragraphPerformance metric: regret", "weight": 1.0} -->

The main focus of this chapter is the design of online RL algorithms with provably small cumulative regret $\mathsf{Regret}(K)$.

<!-- chunk {"id": "body-0451", "role": "body", "section": "\\\\nowfnt@font@paragraphConnection between regret and PAC statistical guarantees", "weight": 1.0} -->

Careful readers may observe that the policies $\{\pi^{k}\}_{1\leq k\leq K}$ deployed across episodes are generally different, which naturally raises the question of whether one can instead learn a single policy that attains near-optimal values. Indeed, this question was the primary focus of Chapters 3--4 and falls within the PAC (probably approximately correct) learning framework, which seeks a single policy estimate $\widehat{\pi}$ satisfying Here, we recall that $\rho$ denotes the state distribution generating the initial states $\{s_{1}^{k}\}_{1\leq k\leq K}$ (see (5.1a ‣ \nowfnt@font@paragraphSampling protocol. ‣ \nowfnt@font@section5.1 Problem formulation ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"))). Fortunately, regret guarantees can often be readily translated into corresponding PAC learning guarantees (see, e.g., Jin et al.).

<!-- chunk {"id": "body-0452", "role": "body", "section": "\\\\nowfnt@font@paragraphConnection between regret and PAC statistical guarantees", "weight": 1.0} -->

To illustrate this connection, consider an online RL algorithm that, for any MDP with $S$ states, $A$ actions and horizon $H$, satisfies the expected regret bound | | $$\mathbb{E}\big[\mathsf{Regret}(K)\big]\leq C_{S,A,H}K^{1-\alpha}$$ | | (5.3a) | | for some $\alpha\in$ and some quantity $C_{S,A,H}$ that may depend on $(S,A,H)$. Here, the expectation is taken over all randomness arising from the initial states, sample transitions, and the learning algorithm's internal randomization. Now construct the policy estimate $\widehat{\pi}$ by selecting one of the deployed policies uniformly at random: |

<!-- chunk {"id": "body-0453", "role": "body", "section": "\\\\nowfnt@font@section5.2 A detour: the UCB algorithm for multi-armed bandits", "weight": 1.0} -->

Before embarking on the design and analysis of online RL algorithms, we take a brief detour to study multi-armed bandits, a special case of online RL where state transitions are absent or $S=1$. In this setting, there is no transition kernel to estimate; instead, we consider the scenario where the observed rewards are noisy, so that model uncertainty arises solely from the stochasticity of the rewards. As it turns out, several key ideas developed in the multi-armed bandit literature pave the way for the design of efficient online RL algorithms.

<!-- chunk {"id": "body-0454", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.1 Setting: stochastic bandits", "weight": 1.0} -->

Consider a standard stochastic bandit model, where an agent interacts sequentially with the unknown environment over $T$ rounds. The key components of this bandit model are described as follows.

<!-- chunk {"id": "body-0455", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.1 Setting: stochastic bandits", "weight": 1.0} -->

Actions. The agent has access to a set of $A$ arms (i.e., actions), denoted by $\mathcal{A}=\{1,\dots,A\}$. One can picture a gambler standing in front of a row of $A$ slot machines, each with its own arm; at each round, the gambler needs to decide which machine to play.

<!-- chunk {"id": "body-0456", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.1 Setting: stochastic bandits", "weight": 1.0} -->

Mean rewards. Each arm $a\in\mathcal{A}$ is associated with a time-invariant mean reward $r(a)\in$. In the gambling analogy, each slot machine has its own payout rate. The optimal mean reward is denoted by | | $$r^{\star}\coloneqq\max_{a\in\mathcal{A}}r(a),$$ | | (5.6a) | | with the optimal arm defined correspondingly as | | | $$a^{\star}\coloneqq\arg\max_{a\in\mathcal{A}}\,r(a).$$ | | (5.6b) | Crucially, these mean rewards are unknown to the agent and can only be learned through sequential interaction with the environment over time.

<!-- chunk {"id": "body-0457", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.1 Setting: stochastic bandits", "weight": 1.0} -->

Realized rewards. At each round $t$, nature generates a noisy reward $R_{a,t}$ independently for each arm $a\in\mathcal{A}$, given by While we assume i.i.d. standard Gaussian noise for simplicity of exposition, this assumption can be significantly relaxed without affecting the key algorithmic principles and insights (see, e.g., Lattimore and Szepesvári).

<!-- chunk {"id": "body-0458", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.1 Setting: stochastic bandits", "weight": 1.0} -->

Observations (bandit feedback). The agent operates under bandit feedback, meaning that it does not observe the full collection $\{R_{a,t}\}_{a\in\mathcal{A}}$ of noisy rewards at each round. Instead, at round $t$, the agent selects a single arm $a_{t}\in\mathcal{A}$ --- potentially based on previous actions and observations --- and observes only the corresponding realized reward $R_{a_{t},t}$.

<!-- chunk {"id": "body-0459", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.1 Setting: stochastic bandits", "weight": 1.0} -->

Naturally, the agent would aim to maximize its cumulative payoff over $T$ rounds. To evaluate the performance of a bandit algorithm (which determines how actions are selected over time), we introduce the (cumulative) regret as | | $$\mathsf{Regret}(T)\coloneqq Tr^{\star}-\sum_{t=1}^{T}r(a_{t}),$$ | | (5.8a) | | which measures the total expected loss in reward relative to always playing the optimal arm. Here, we employ the mean reward $r(a_{t})$ rather than the realized reward $R_{a_{t},t}$ to marginalize out observation noise, which ensures non-negativity of regret. Notably, $\mathsf{Regret}(T)$ is itself a random variable, as the sequence of actions $\{a_{t}\}$ is a function of the history of noisy rewards. | Moreover, the regret admits a simple yet useful decomposition.

<!-- chunk {"id": "body-0460", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.1 Setting: stochastic bandits", "weight": 1.0} -->

Let $N_{T}(a)$ denote the number of times arm $a$ is pulled over $T$ rounds. Then the regret can be expressed in terms of $\{N_{T}(a)\}$ and the suboptimality gaps: Given that the mean rewards are unknown a priori, the agent must balance exploring undersampled arms with exploiting those currently deemed favorable. Despite its apparent simplicity, this classical bandit formulation already encapsulates a central challenge of sequential decision-making under uncertainty: the interplay between learning, decision-making, and data collection in real time.

<!-- chunk {"id": "body-0461", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.2 Optimism in the face of uncertainty", "weight": 1.0} -->

We now introduce a core design principle underlying a broad family of bandit algorithms. On the one hand, if an arm $a$ has been pulled only a small number of times, the corresponding estimate of its mean reward $r_{a}$ can be highly volatile and therefore unreliable; this motivates playing the arm more often in order to improve the accuracy of the reward estimate. On the other hand, if the estimated reward of arm $a$ is lower than that of other arms, this arm is likely suboptimal, suggesting that it should be pulled less frequently. In summary, high uncertainty (i.e., low confidence) in an arm's reward estimate can incentivize further exploration of that arm; a large reward estimate encourages more frequent pulls of that arm.

<!-- chunk {"id": "body-0462", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.2 Optimism in the face of uncertainty", "weight": 1.0} -->

One strategy to unify these two competing principles is to introduce an optimistic estimate of the form: and then select the arm with the highest value of $\widehat{r}(a)$, provided that this quantity is constructed appropriately. Since $\widehat{r}(a)$ acts as an optimistic estimate of the reward $r(a)$ (in the sense that it intentionally biases the estimate upward to account for uncertainty), this idea is commonly referred to as the optimism principle in the face of uncertainty, originally introduced by Lai and Robbins.

<!-- chunk {"id": "body-0463", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.2 Optimism in the face of uncertainty", "weight": 1.0} -->

While conceptually natural, this paradigm raises a fundamental question: how should the uncertainty bonus be calibrated relative to the empirical reward estimate? Evidently, the choice of this trade-off is crucial for achieving optimal regret and is, in general, far from obvious.

<!-- chunk {"id": "body-0464", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.3 The upper confidence bound (UCB) algorithm", "weight": 1.0} -->

Somewhat surprisingly, a simple yet elegant approach --- known as the upper confidence bound (UCB) algorithm, originally developed by Lai and Robbins; Lai --- is sufficient to achieve the optimal exploration-exploitation trade-off.

<!-- chunk {"id": "body-0465", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.3 The upper confidence bound (UCB) algorithm", "weight": 1.0} -->

More precisely, the UCB algorithm operates by selecting, at each round $t$, the arm with the largest upper confidence bound on its mean reward, where these confidence bounds are constructed using the samples observed up to and including time $t$.

<!-- chunk {"id": "body-0466", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.3 The upper confidence bound (UCB) algorithm", "weight": 1.0} -->

Specifically, for each round $t$, the agent pulls the arm where $r_{t}^{\textsf{ucb}}(a)$ represents the UCB estimate for arm $a$, defined as | | $$r_{t}^{\textsf{ucb}}(a)=\overline{r}_{t}(a)+\sqrt{\frac{2\log\frac{T^{2}}{\delta}}{N_{t}(a)}}.$$ | | (5.10a) | | Here, $0<\delta<1$ is some confidence parameter (whose role will become clear shortly), $N_{t}(a)$ denotes the number of times arm $a$ has been pulled up to round $t$, and $\overline{r}_{t}(a)$ represents the empirical mean reward of arm $a$ computed from all observations collected so far: | The complete procedure of this algorithm is summarized in Algorithm 6 algorithm ‣ \nowfnt@font@section5.2 A detour: the UCB algorithm

<!-- chunk {"id": "body-0467", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.3 The upper confidence bound (UCB) algorithm", "weight": 1.0} -->

for multi-armed bandits ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective").

<!-- chunk {"id": "body-0468", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.3 The upper confidence bound (UCB) algorithm", "weight": 1.0} -->

The specific form of the uncertainty term $\sqrt{\frac{2\log(T^{2}/\delta)}{N_{t}(a)}}$ in (5.10a algorithm ‣ \nowfnt@font@section5.2 A detour: the UCB algorithm for multi-armed bandits ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) --- often dubbed the exploration bonus --- is motivated by the use of concentration inequalities to quantify statistical uncertainty. To make this precise, recall from standard Gaussian tail bounds that a Gaussian random variable $Z\sim\mathcal{N}(\mu,\sigma^{2})$ satisfies (see, e.g., Vershynin) for any $\tau\geq 0$, and as a result, for any $0<\delta<1$.

<!-- chunk {"id": "body-0469", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.3 The upper confidence bound (UCB) algorithm", "weight": 1.0} -->

Now observe that, under the Gaussian reward model (5.7), one has $\overline{r}_{t}(a)-r(a)=\mathcal{N}\big(0,\frac{1}{N_{t}(a)}\big).$ Applying the above Gaussian tail bound thus yields Consequently, the exploration bonus serves as a high-probability upper bound on the reward estimation error, while $r_{t}^{\mathsf{ucb}}(a)$ acts as a statistically valid upper confidence bound on the unknown mean reward $r(a)$ --- hence the name of the algorithm. This interpretation makes clear that the UCB algorithm makes decision according to an optimistic, yet statistically plausible, view of their mean rewards.

<!-- chunk {"id": "body-0470", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.3 The upper confidence bound (UCB) algorithm", "weight": 1.0} -->

1 input: number of rounds T, confidence parameter δ. 2 initialize N(a) ← 0, rsum(a) ← 0, and $\overline{r}(a)\leftarrow 0$ for all a ∈ 𝒜. // pull arms based on UCBs. 4 compute at ∈ arg maxa ∈ 𝒜rucb(a), where $$r^{\textsf{ucb}}(a)\leftarrow\overline{r}(a)+\sqrt{\frac{2\log\frac{T^{2}}{\delta}}{N(a)}}.$$ 5 pull arm at at round t, and receive reward Rat, t. 6 set N(at) ← N(at) + 1, rsum(at) ← rsum(at) + Rat, t, and $\overline{r}(a_{t})\leftarrow r^{\mathsf{sum}}(a_{t})/N(a_{t})$. Algorithm 6: The upper confidence bound (UCB) algorithm for online stochastic bandits

<!-- chunk {"id": "body-0471", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.4 Theoretical guarantees", "weight": 1.0} -->

To rigorously demonstrate the efficacy of the UCB algorithm, we present its regret guarantees in the following theorem; the proof is provided in Section 5.2.5.

<!-- chunk {"id": "body-0472", "role": "body", "section": "Remark 5.1", "weight": 1.0} -->

These results can also be stated as high-probability regret bounds. However, since bandits are not the primary focus of this monograph and are introduced mainly to motivate certain algorithmic ideas, we restrict our attention to the expected regret bounds for brevity.

<!-- chunk {"id": "body-0473", "role": "body", "section": "Remark 5.1", "weight": 1.0} -->

This theorem provides two complementary results: a worst-case regret bound (5.12a) that holds uniformly over all problem instances, and a more refined instance-dependent bound (5.12b) that explicitly captures the role of the suboptimality gaps $\{\Delta(a)\}_{a\in{\mathcal{A}}}$. A few remarks about these regret guarantees are in order.

<!-- chunk {"id": "body-0474", "role": "body", "section": "Remark 5.1", "weight": 1.0} -->

Assuming that the number of arms is $A=O$, then the worst-case regret bound (5.12a) simplifies to In the language of online learning, this implies that UCB is a *no-regret* learning algorithm, meaning that the average regret per round, $\frac{1}{T}\mathbb{E}[\mathsf{Regret}(T)]$, vanishes asymptotically as $T\to\infty$. In other words, although the agent may initially incur losses while exploring uncertain arms, its long-term performance eventually approaches that of the optimal arm. Encouragingly, the regret bound $\widetilde{O}(\sqrt{AT})$ in (5.12a) is minimax-optimal up to logarithmic factors, revealing that the optimism principle achieves essentially optimal worst-case performance. In fact, the logarithmic factor in (5.12a) can be shaved through more refined algorithmic and analysis techniques (see Audibert and Bubeck). See, e.g., Lattimore and Szepesvári for a matching lower bound.

<!-- chunk {"id": "body-0475", "role": "body", "section": "Remark 5.1", "weight": 1.0} -->

The instance-dependent regret bound (5.12b), which is often tighter than the worst-case bound (5.12a), reveals the intrinsic difficulty of a bandit instance through the suboptimality gaps. In particular, this regret bound scales inversely with the harmonic mean of the gaps: where we define, for any sequence of positive numbers $\{x_{i}\}_{1\leq i\leq n}$, For instance, when $\Delta(a)\asymp 1$ holds for all suboptimal arms and when $A=O$, the expected regret bound reduces to illustrating that, for favorable problem instances, the regret can be considerably smaller than the worst-case $\widetilde{O}(\sqrt{T})$ scaling.

<!-- chunk {"id": "body-0476", "role": "body", "section": "\\\\nowfnt@font@paragraphIntuitive explanation", "weight": 1.0} -->

Before presenting the proof of Theorem 5.1, we take a moment to provide some intuition for the regret bounds. Recall the regret decomposition in (5.8b): where, by a slight abuse of notation, $N_{T}(a)$ denotes the total number of pulls of arm $a$ over the $T$ rounds. This suggests controlling $\mathbb{E}[N_{T}(a)]$ for each arm $a$. As it turns out, a key step of the proof is to show that, for any suboptimal arm $a$, This scaling is intuitive. If $N_{T}(a)$ becomes significantly larger than $\big(\Delta(a)\big)^{-2}$, then the empirical estimate $\overline{r}(a)$ concentrates sharply around the true mean $r(a)$, making it distinguishable from that of the optimal arm $a^{\star}$.

<!-- chunk {"id": "body-0477", "role": "body", "section": "\\\\nowfnt@font@paragraphIntuitive explanation", "weight": 1.0} -->

More precisely, recall that the reward estimation error $\overline{r}_{a}-r(a)\sim\mathcal{N}(0,1/N_{T}(a))$ and is therefore on the order of $1/\sqrt{N_{T}(a)}$; once this uncertainty is much smaller than the suboptimality gap $\Delta(a)=r^{\star}-r(a)$, the learner can reliably identify arm $a$ as suboptimal and will no longer select it. Consequently, the summand $\Delta(a)\mathbb{E}[N_{T}(a)]$ in (5.13) obeys Summing over all arms suggests the claimed instance-dependent regret bound (5.12b).

<!-- chunk {"id": "body-0478", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.5 Analysis: proof of Theorem 5.1", "weight": 1.0} -->

To begin, we observe that the first $A$ rounds constitute an initialization phase, during which each arm is pulled once and the corresponding noisy reward is observed. Indeed, if an arm $a$ has never been selected, then $N(a)=0$ and hence $r^{\textsf{ucb}}(a)=\infty$. Consequently, the algorithm always selects an unsampled arm whenever one exists, so that each arm must be pulled exactly once during the first $A$ rounds, yielding an initial empirical mean estimate for every arm.

<!-- chunk {"id": "body-0479", "role": "body", "section": "\\\\nowfnt@font@subsection5.2.5 Analysis: proof of Theorem 5.1", "weight": 1.0} -->

In what follows, we prove Theorem 5.1 with the aid of the regret decomposition (5.13), focusing on $t\geq A$. For notational clarity, we use $N_{t}(a)$, $r^{\textsf{ucb}}_{t}(a)$, and $\overline{r}_{t}(a)$ to denote the values of the running variables $N(a)$, $r^{\textsf{ucb}}(a)$, and $\overline{r}(a)$, respectively, at the end of round $t$.

<!-- chunk {"id": "body-0480", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: connecting $N_{t}(a)$ with the arm-pulling probability", "weight": 1.0} -->

Consider any given $a\in{\mathcal{A}}$. We first identify a condition under which the UCB estimate $r^{\textsf{ucb}}_{t}(a)$ of a suboptimal arm $a$ is smaller than that of the optimal arm $a^{\star}$ (cf. (5.6b)), and hence arm $a$ will not be pulled at the beginning of round $t+1$. More specifically, if holds for $t\geq A$, then with probability at least $1-2\delta/T^{2}$, where (i) results from (5.11b algorithm ‣ \nowfnt@font@section5.2 A detour: the UCB algorithm for multi-armed bandits ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), (ii) is a consequence of Condition (5.14 with the arm-pulling probability.

<!-- chunk {"id": "body-0481", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: connecting $N_{t}(a)$ with the arm-pulling probability", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.2.5 Analysis: proof of Theorem 5.1 ‣ \nowfnt@font@section5.2 A detour: the UCB algorithm for multi-armed bandits ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), and (iii) follows from (5.11a algorithm ‣ \nowfnt@font@section5.2 A detour: the UCB algorithm for multi-armed bandits ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")). As a result, for any $t\geq A$ and any given $a\in{\mathcal{A}}$,

<!-- chunk {"id": "body-0482", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: deriving an instance-dependent bound on $\\mathbb{E}[N_{T}(a)]$", "weight": 1.0} -->

Equipped with the properties derived in Step 1, we can demonstrate that, for any arm $a$ with $\Delta(a)>0$, Here, the first inequality follows because arm $a$ is pulled exactly once during the first $A$ rounds, and thereafter the event can occur at most $\frac{8\log(T^{2}/\delta)}{(\Delta(a))^{2}}$ times, as each occurrence increments $N_{t}(a)$ by one. The penultimate line in (5.16]. ‣ \nowfnt@font@subsection5.2.5 Analysis: proof of Theorem 5.1 ‣ \nowfnt@font@section5.2 A detour: the UCB algorithm for multi-armed bandits ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) results from (5.15 with the arm-pulling probability.

<!-- chunk {"id": "body-0483", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: deriving an instance-dependent bound on $\\mathbb{E}[N_{T}(a)]$", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.2.5 Analysis: proof of Theorem 5.1 ‣ \nowfnt@font@section5.2 A detour: the UCB algorithm for multi-armed bandits ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), whereas the last inequality in (5.16]. ‣ \nowfnt@font@subsection5.2.5 Analysis: proof of Theorem 5.1 ‣ \nowfnt@font@section5.2 A detour: the UCB algorithm for multi-armed bandits ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) holds since $\delta\leq 1$ and $T\geq A\geq 2$.

<!-- chunk {"id": "body-0484", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: establishing the instance-dependent regret bound", "weight": 1.0} -->

Substituting (5.16]. ‣ \nowfnt@font@subsection5.2.5 Analysis: proof of Theorem 5.1 ‣ \nowfnt@font@section5.2 A detour: the UCB algorithm for multi-armed bandits ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) into the regret decomposition (5.13) establishes the advertised instance-dependent regret bound (i.e., (5.12b)): provided that $\Delta(a)\leq 1$ holds for all $a\in{\mathcal{A}}$.

<!-- chunk {"id": "body-0485", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: establishing the worst-case regret bound", "weight": 1.0} -->

With the instance-dependent bound (5.16]. ‣ \nowfnt@font@subsection5.2.5 Analysis: proof of Theorem 5.1 ‣ \nowfnt@font@section5.2 A detour: the UCB algorithm for multi-armed bandits ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) on $\mathbb{E}\left[N_{T}(a)\right]$ in place, we can proceed to establish the claimed worst-case regret bound (5.12a). Considering any threshold $\Delta>0$ (to be specified shortly), we make the following observations.

<!-- chunk {"id": "body-0486", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: establishing the worst-case regret bound", "weight": 1.0} -->

For any arm $a$ with $\Delta(a)\geq\Delta$ (i.e., large suboptimality gap), it follows from (5.16]. ‣ \nowfnt@font@subsection5.2.5 Analysis: proof of Theorem 5.1 ‣ \nowfnt@font@section5.2 A detour: the UCB algorithm for multi-armed bandits ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) that For the set of arms with $\Delta(a)<\Delta$ (i.e., small suboptimality gap), it holds trivially that Combine these bounds with the regret decomposition (5.13) to reach where the last line also uses the assumption that $\Delta(a)\leq 1$ for each $a\in\mathcal{A}$. Choosing $\Delta=\sqrt{\frac{4A\log(T^{2}/\delta)}{T}}$, we arrive at provided that $T\geq A$. This completes the proof.

<!-- chunk {"id": "body-0487", "role": "body", "section": "\\\\nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI", "weight": 1.0} -->

Recall that in the generative model setting, model-based algorithms have been shown to achieve minimax-optimal sample complexity, even in the most data-hungry regime. Such results provide strong incentives for studying the model-based paradigm in the online RL setting as well. Given the proven efficiency of the optimism principle in multi-armed bandits (see Section 5.2), it is natural to investigate how this principle can be effectively integrated into model-based online RL algorithms.

<!-- chunk {"id": "body-0488", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

To begin, the model-based policy learning algorithm introduced previously consists of a model estimation stage, where an empirical estimate of the probability transition kernel is constructed from collected data, followed by a planning stage that computes a policy by treating the empirical model as if it were the true environment. This naturally suggests a paradigm that integrates model-based policy learning with online decision-making and sampling, which operates as follows in each episode.

<!-- chunk {"id": "body-0489", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

*Model estimation.* Use all previously collected data to construct an empirical estimate $\widehat{P}$ of the transition kernel.

<!-- chunk {"id": "body-0490", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

*Policy update.* Compute an optimal policy $\widehat{\pi}$ w.r.t. the updated empirical model $\widehat{P}$, for instance via dynamic programming.

<!-- chunk {"id": "body-0491", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

*Sampling.* Execute the updated policy $\widehat{\pi}$ to obtain a new sample trajectory at the beginning of the next episode.

<!-- chunk {"id": "body-0492", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

While conceptually intuitive, this approach lacks one crucial component: exploration. By focusing exclusively on exploitation --- optimizing solely w.r.t. the current empirical model --- the agent may fail to sufficiently explore regions of the state-action space that are poorly understood yet potentially highly rewarding.

<!-- chunk {"id": "body-0493", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

To address this issue, a natural strategy is to incorporate the optimism principle in the face of uncertainty into the above framework, namely, to guide exploration by acting according to an optimistic view of the world. Compared with stochastic bandits (Section 5.2), where uncertainty arises primarily from noisy rewards, the online RL formulation considered herein faces uncertainty stemming from unknown transition kernels. Consequently, there are multiple objects around which one may construct confidence regions, including the transition kernel itself and the corresponding optimal value and Q-functions. The former (i.e., confidence regions for the transition kernel) led to some of the earliest UCB-style algorithms for online RL, most notably UCRL and UCRL2, whereas the latter (i.e., optimism over the optimal value and Q-function) led to the development of UCB-VI, the first online RL algorithm achieving asymptotically near-optimal regret. Since the primary focus of this work is sample efficiency, we concentrate on the UCB-VI algorithm and its variants.

<!-- chunk {"id": "body-0494", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

In a nutshell, the UCB-VI algorithm --- short for upper confidence bound value iteration and originally proposed by Azar et al. --- implements the optimism principle by constructing upper confidence bounds on the optimal Q-function in each episode, and subsequently performing policy updates and data collection in accordance with these optimistic Q-value estimates rather than the unadjusted empirical estimates. To be more precise, in each episode $k$, the algorithm proceeds as follows, assuming the Q-value estimates are initialized optimistically as $Q_{h}^{\textsf{ucb}}(s,a)=H$ for all $(s,a,h)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]$.

<!-- chunk {"id": "body-0495", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

Sampling. Compute the current policy $\pi^{\textsf{ucb}}=\{\pi^{\textsf{ucb}}_{h}\}_{1\leq h\leq H}$ w.r.t. the optimistic Q-estimates $\{Q^{\textsf{ucb}}_{h}\}_{1\leq h\leq H}$ via a greedy rule, i.e., Armed with the updated policy estimate $\pi^{\textsf{ucb}}$, the agent executes $\pi^{\textsf{ucb}}$ in the MDP at the beginning of the episode, collecting a sample trajectory denoted by Model estimation. Compute an empirical estimate $\widehat{P}=\{\widehat{P}_{h}\in\mathbb{R}^{SA\times S}\}_{1\leq h\leq H}$ of the transition probability kernel using all previously collected samples.

<!-- chunk {"id": "body-0496", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

More specifically, the empirical model $\widehat{P}$ is constructed such that, for all $(s,a,h,s^{\prime})\in{\mathcal{S}}\times{\mathcal{A}}\times[H]\times{\mathcal{S}}$, where $N_{h}(s,a)$ denotes the number of visits to the state-action-step tuple $(s,a,h)$ up to the current episode, and $N_{h}(s,a,s^{\prime})$ denotes the number of such visits that result in a transition to state $s^{\prime}$ at step $h+1$.

<!-- chunk {"id": "body-0497", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

Throughout this section, we often use the notation $\widehat{P}_{s,a,h}\coloneqq[\widehat{P}_{h}(s^{\prime}\,|\,s,a)]_{s^{\prime}\in{\mathcal{S}}}$ to denote the empirical transition vector associated with the state-action pair $(s,a)$ at step $h$. If the tuple $(s,a,h)$ has not been visited, one may simply set $\widehat{P}_{s,a,h}(s^{\prime})=1/S$ for all $s^{\prime}\in{\mathcal{S}}$, so that $\widehat{P}_{s,a,h}$ remains a valid probability distribution.

<!-- chunk {"id": "body-0498", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

Optimistic Q-function estimation. Maintain upper confidence estimates of the optimal Q-function and value function. More concretely, working backward for $h=H,\ldots,1$, one computes, for every state-action-step tuple, from the initial value $V_{H+1}^{\textsf{ucb}}=0$, where $Q^{\textsf{ucb}}_{h}$ (resp. $V^{\textsf{ucb}}_{h}$) indicates the running estimate for the Q-function (resp. value function), and $b_{h}(s,a)\geq 0$ is some suitably chosen exploration bonus that accounts for statistical uncertainty. Here, the iterate $Q_{h}^{\textsf{ucb}}(s,a)$ is explicitly capped at $H$ to reflect the known feasible range $[0,H]$.

<!-- chunk {"id": "body-0499", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

The full procedure is described in Algorithm 7.

<!-- chunk {"id": "body-0500", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

At a high level, the UCB-VI algorithm makes decisions adaptively by favoring actions with either large estimated Q-values or high uncertainty in the Q-value estimates, thereby balancing exploitation with exploration in a principled manner. From a computational standpoint, each episode requires running a value-iteration-type procedure, whose complexity is roughly comparable to that of solving a fully specified finite-horizon MDP. Consequently, the overall computational complexity of UCB-VI is polynomial in the problem parameters.

<!-- chunk {"id": "body-0501", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

1 input: number of episodes K, reward function r, confidence parameter δ, constants c1, c2 > 0. 2 initialize Nh(s, a, s′) ← 0, Nh(s, a) ← 0, Qhucb(s, a) ← H, Vhucb(s) ← H, VH + 1ucb(s) ← 0, P̂s, a, h(s′) ← 1/S for all (s, a, s′, h) ∈ 𝒮 × 𝒜 × 𝒮 × [H]. 4 compute policy πucb such that πhucb(s) ← arg maxaQhucb(s, a) for all (s, h) ∈ 𝒮 × [H]. 5 observe the initial state $s_{1}\overset{\mathrm{ind.}}{\sim}\rho$ of a new episode. 7 take ah = πhucb(sh), observe sh + 1; set (s, a, s′) ← (sh, ah, sh + 1). /* empirical model update.

<!-- chunk {"id": "body-0502", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.1 Algorithmic ideas", "weight": 1.0} -->

*/9 $\widehat{P}_{s,a,h}(\widetilde{s})\leftarrow\frac{N_{h}(s,a,\widetilde{s})}{N_{h}(s,a)}$ for all s̃ ∈ 𝒮. /* optimistic updates of Q-functions & values. */12 compute the bonus bh(s, a) according to (5.20); update Algorithm 7: The upper confidence bound value iteration (UCB-VI) algorithm for episodic online RL

<!-- chunk {"id": "body-0503", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.2 Choices of exploration bonuses", "weight": 1.0} -->

A crucial design element of UCB-VI is the exploration bonus $b_{h}(s,a)$, which needs to be carefully constructed to ensure a valid, yet tight, upper confidence bound on the optimal Q-function (i.e., $Q_{h}^{\textsf{ucb}}(s,a)\geq Q^{\star}_{h}(s,a)$). As is evident from the algorithm description, the primary source of uncertainty in Q-function estimation in each iteration of dynamic programming arises from the term $\big\langle\widehat{P}_{h}(\cdot\,|\,s,a),V^{\textsf{ucb}}_{h+1}\big\rangle$ appearing in (5.18a), whereas the ideal quantity would be the population-level counterpart $\big\langle P_{h}(\cdot\,|\,s,a),V^{\textsf{ucb}}_{h+1}\big\rangle$.

<!-- chunk {"id": "body-0504", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.2 Choices of exploration bonuses", "weight": 1.0} -->

Two common choices for designing $b_{h}(s,a)$ are obtained by applying the Hoeffding inequality or the Bernstein inequality to control the deviation which we introduce below. Throughout, we let $\delta>0$ denote a confidence parameter (so that $1-\delta$ is the target success probability), and recall that $N_{h}(s,a)$ is the visitation count of the state-action-step tuple $(s,a,h)$.

<!-- chunk {"id": "body-0505", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.2 Choices of exploration bonuses", "weight": 1.0} -->

Hoeffding-style bonus. This type of bonuses is comparatively simple, as it depends mainly on the range of the value function. More specifically, it typically takes the following form: This choice of upper confidence width is obtained by bounding the deviation term in (5.19) via the Hoeffding inequality (see Lemma 2.4. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) together with the fact that, by construction, the optimistic value estimate $V^{\textsf{ucb}}_{h+1}(s)$ falls within $[0,H]$.

<!-- chunk {"id": "body-0506", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.2 Choices of exploration bonuses", "weight": 1.0} -->

Bernstein-style bonus. In contrast, the Bernstein-type bonus incorporates variance information to form tighter confidence bounds, often leading to improved statistical guarantees compared to their Hoeffding-based counterparts. By applying the Bernstein inequality (see Lemma 2.5. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and using the fact that $\|V^{\textsf{ucb}}_{h+1}\|_{\infty}\leq H$, we see that the deviation term (5.19) can be bounded, with high probability, by where we recall the definition of the variance term in (2.41a). Nevertheless, since the true transition kernel $P_{s,a,h}$ is unknown, this variance term $\mathsf{Var}_{P_{s,a,h}}(\cdot)$ cannot be evaluated directly in practice.

<!-- chunk {"id": "body-0507", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.2 Choices of exploration bonuses", "weight": 1.0} -->

A natural remedy is to replace it with the empirical variance $\mathsf{Var}_{\widehat{P}_{s,a,h}}(\cdot)$ computed under the empirical model. This yields the following Bernstein-style exploration bonus: arising from the empirical Bernstein inequality stated in Lemma 2.6. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective").

<!-- chunk {"id": "body-0508", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.2 Choices of exploration bonuses", "weight": 1.0} -->

We shall shortly see --- to be formalized in Lemma 5.5. ‣ \nowfnt@font@paragraphStep 1: justifying optimism. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") --- that the above exploration bonuses suffice to guarantee, with high probability, that $Q_{h}^{\textsf{ucb}}(s,a)\geq Q^{\star}_{h}(s,a)$ holds for every state-action-step tuple $(s,a,h)$, thereby offering valid upper confidence bounds.

<!-- chunk {"id": "body-0509", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.2 Choices of exploration bonuses", "weight": 1.0} -->

Motivated by insights from the generative model setting, which highlight the importance of exploiting variance structure for data-efficient design, this monograph focuses on adopting and analyzing Bernstein-style bonuses within UCB-VI and its variants. To facilitate precise discussion and analysis, we shall work with the following concrete choice throughout this chapter: this particular choice of $\delta^{\prime}$ made solely for technical convenience and should not be interpreted as a practical recommendation.

<!-- chunk {"id": "body-0510", "role": "body", "section": "Remark 5.2", "weight": 1.0} -->

We note that the form of (5.20) differs from the Bernstein-style bonus proposed in the original work of Azar et al.; instead, we adopt a simplified choice suggested by Zhang et al. in their design of MVP, an algorithm we will shortly introduce in Section 5.4.

<!-- chunk {"id": "body-0511", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.3 Theoretical guarantees", "weight": 1.0} -->

As alluded to previously, the development of the UCB-VI algorithm marked a milestone in online RL theory, leading to the first algorithm provably achieving asymptotically minimax-optimal regret. Its statistical guarantees are formally stated in the following theorem.

<!-- chunk {"id": "body-0512", "role": "body", "section": "Remark 5.3", "weight": 1.0} -->

It is noteworthy that the regret bound presented in Azar et al. differs from that in Theorem 5.2 ). ‣ \nowfnt@font@subsection5.3.3 Theoretical guarantees ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") in its dependence on the horizon $H$, since the former considers finite-horizon *stationary* MDPs, whereas Theorem 5.2 ). ‣ \nowfnt@font@subsection5.3.3 Theoretical guarantees ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") is stated for finite-horizon *nonstationary* MDPs. Intriguingly, this also unveils that the UCB-VI algorithm is asymptotically optimal for finite-horizon stationary MDPs.

<!-- chunk {"id": "body-0513", "role": "body", "section": "Remark 5.3", "weight": 1.0} -->

Notably, once the number of episodes is sufficiently large, i.e., the lower-order term $S^{2}AH^{3}$ becomes negligible, and the regret bound in Theorem 5.2). ‣ \nowfnt@font@subsection5.3.3 Theoretical guarantees ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") simplifies to As we will rigorize in Section 5.6, this matches the minimax lower bound up to logarithmic factors. Consequently, UCB-VI is asymptotically optimal in terms of regret.

<!-- chunk {"id": "body-0514", "role": "body", "section": "Remark 5.3", "weight": 1.0} -->

Additionally, when $K\gtrsim S^{3}AH^{3}$, the above asymptotic regret bound (5.23) can be readily converted into a PAC-style sample complexity guarantee via the regret-to-PAC conversion in (5.3) from Section 5.1. Specifically, if one outputs a policy $\widehat{\pi}$ drawn uniformly at random from those sampling policies deployed over the $K$ episodes, then holds with probability approaching one, provided that the total number of collected samples satisfies and $\varepsilon$ is sufficiently small. Somewhat surprisingly, this PAC-style sample complexity coincides, up to logarithmic factors, with the minimax-optimal sample complexity limit under the generative model setting (see Section 3.5). In some sense, this result suggests that, at least in the asymptotic regime and from a minimax perspective, online exploration via optimism incurs little additional statistical cost compared to sampling from an idealized generative model.

<!-- chunk {"id": "body-0515", "role": "body", "section": "Remark 5.3", "weight": 1.0} -->

Nevertheless, the statistical optimality of UCB-VI is guaranteed only after a substantial burn-in period of order $K\gtrsim S^{3}AH^{3},$ which can be prohibitively large in practical scenarios where the available number of episodes is limited. This limitation of the existing theoretical guarantees for UCB-VI has motivated a line of subsequent work aimed at reducing or eliminating the burn-in cost while retaining optimal regret guarantees.

<!-- chunk {"id": "body-0516", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.4 Notation and intuition", "weight": 1.0} -->

Before embarking on the proof, we provide some intuition for why the asymptotic regret scales as $\widetilde{O}(\sqrt{SAH^{3}K})$.

<!-- chunk {"id": "body-0517", "role": "body", "section": "\\\\nowfnt@font@paragraphNotation", "weight": 1.0} -->

To facilitate the discussion and subsequent analysis, we introduce augmented notation to explicitly index the iterates of Algorithm 7 by the episode number $k$ as follows. $(s_{1}^{k},a_{1}^{k},\cdots,s_{H}^{k},a_{H}^{k},s_{H+1}^{k})$: the sample trajectory observed during episode $k$, with $s_{h}^{k}$ (resp. $a_{h}^{k}$) representing the state (resp. action) at step $h$. $\pi^{k}$: the policy $\pi^{\textsf{ucb}}$ computed and deployed in episode $k$; note that $\pi^{k}$ is computed at the beginning of episode $k$ and depends only on data collected prior to episode $k$.

<!-- chunk {"id": "body-0518", "role": "body", "section": "\\\\nowfnt@font@paragraphHeuristic arguments", "weight": 1.0} -->

Below, we provide a heuristic discussion of the regret analysis. To simplify the exposition, we consider the asymptotic regime with $K\rightarrow\infty$, where we may informally regard $V_{h}^{k}\approx V_{h}^{\star}\approx V_{h}^{\pi^{k}}$ and $\widehat{P}^{k}\approx P$. These approximations allow us to focus on the main bottlenecks while ignoring lower-order error terms.

<!-- chunk {"id": "body-0519", "role": "body", "section": "\\\\nowfnt@font@paragraphHeuristic arguments", "weight": 1.0} -->

As in the multi-armed bandit setting in Section 5.2, an appropriate choice of exploration bonuses guarantees that the value estimates remain optimistic, namely, $V_{1}^{k}\geq V_{1}^{\star}$ (which will be rigorized shortly). This optimism property immediately yields which is oftentimes more convenient to work with because $\pi^{k}$ is chosen greedily w.r.t. the optimistic Q-values; as a result, both $V_{1}^{k}$ and $V_{1}^{\pi^{k}}$ can be obtained through compatible Bellman recursions, allowing their difference to be propagated recursively and conveniently across the horizon.

<!-- chunk {"id": "body-0520", "role": "body", "section": "\\\\nowfnt@font@paragraphHeuristic arguments", "weight": 1.0} -->

To better understand this over-estimation on the right-hand side of (5.24), recall that in each episode $k$, the value estimate $V_{1}^{k}$ is computed via backward induction from step $H$ back to step $1$ (see (5.18)). At each step $h$, the Q-estimate is inflated by a Bernstein-style bonus term: where we omit the $O\big(1/N_{h}^{k}(s,a)\big)$ lower-order term for simplicity, as the variance-dependent term typically dominates in the asymptotic regime with $K\rightarrow\infty$. While this bonus is designed to compensate for model uncertainty, it also systematically inflates the value estimates.

<!-- chunk {"id": "body-0521", "role": "body", "section": "\\\\nowfnt@font@paragraphHeuristic arguments", "weight": 1.0} -->

Since the regret is bounded above by the optimistic over-estimation in (5.24), it is natural to quantify the cumulative amount of optimism introduced by these bonus terms: To bound this cumulative over-estimation error, a standard application of the Cauchy-Schwarz inequality separates this quantity into two components: As it turns out, these two sums can be readily controlled via the following basic results.

<!-- chunk {"id": "body-0522", "role": "body", "section": "Remark 5.4", "weight": 1.0} -->

The variance bound in Lemma 5.4 parallels the variance-based upper bounds --- such as (3.14) in Section 3.2.4 --- that were previously established, and play a pivotal role in the analysis of, $\gamma$-discounted infinite-horizon MDPs.

<!-- chunk {"id": "body-0523", "role": "body", "section": "Remark 5.4", "weight": 1.0} -->

Assuming that the cumulative variance term (i.e., the second sum appearing in the upper bound (5.25)) concentrates around its expectation, the preceding two lemmas imply that, with high probability, Furthermore, since the right-hand side of (5.24) is often orderwise dominated by this over-estimation error (as we shall shortly rigorize), the above heuristic discussion suggests that, asymptotically, Finally, we note that the cumulative variance bound in Lemma 5.4 --- whose statement and proof are both remarkably simple --- is the key ingredient behind the asymptotically optimal regret guarantee. Indeed, if one were to bound each summand in (5.27) naively by $H^{2}$ without exploiting the dependence structure across the horizon, the resulting cumulative variance could scale as $H^{3}$, thereby precluding asymptotically optimal regret guarantees. This observation further highlights the importance of incorporating variance information into the design of exploration bonuses.

<!-- chunk {"id": "body-0524", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ). ‣ \\nowfnt@font@subsection5.3.3 Theoretical guarantees ‣ \\nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

In this subsection, we provide the proof of Theorem 5.2). ‣ \nowfnt@font@subsection5.3.3 Theoretical guarantees ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"). While the proof below differs somewhat from the original arguments of Azar et al. --- though remaining similar in spirit --- it provides a treatment that is more coherent with the proof of the MVP algorithm to be presented in the next section. For notational simplicity, we introduce a logarithmic term $\iota_{\mathrm{b}}$ as follows: where $\delta^{\prime}$ is defined in (5.20b).We will also adopt the notation introduced in Section 5.3.4.

<!-- chunk {"id": "body-0525", "role": "body", "section": "\\\\nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ). ‣ \\nowfnt@font@subsection5.3.3 Theoretical guarantees ‣ \\nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

Before embarking on the main proof, we first observe that when $K\leq\iota_{\mathrm{b}}SAH^{2}$, the regret bound in Theorem 5.2). ‣ \nowfnt@font@subsection5.3.3 Theoretical guarantees ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") follows trivially. Indeed, since the value function always lies within $[0,H]$, one has which already satisfies the claimed regret bound in this regime. Consequently, throughout the remainder of the proof, it suffices to assume that

<!-- chunk {"id": "body-0526", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: justifying optimism", "weight": 1.0} -->

We first establish that the running Q-function and value function estimates in Algorithm 7 serve as valid upper bounds for the true optimal Q-function and value function, respectively. This property provides a formal justification for the optimism principle underlying UCB-VI. Note that the same optimism property continues to hold if the exploration bonuses are replaced by confidence widths derived from alternative concentration inequalities, such as Hoeffding's inequality.

<!-- chunk {"id": "body-0527", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: decomposing regret", "weight": 1.0} -->

In view of the optimism property established in Lemma 5.5. ‣ \nowfnt@font@paragraphStep 1: justifying optimism. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"), the regret admits the following upper bound with probability at least $1-2SAHK\delta^{\prime}$. The remainder of the analysis therefore focuses on upper bounding the right-hand side of (5.33).

<!-- chunk {"id": "body-0528", "role": "body", "section": "Remark 5.5", "weight": 1.0} -->

To control the right-hand side of (5.33), we begin by deriving the following upper bound on the optimistic value function estimate.

<!-- chunk {"id": "body-0529", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the term $T_{1}$ in (5.34)", "weight": 1.0} -->

We begin with the term $T_{1}$, which is particularly challenging to cope with due to the complicated statistical dependency between $\widehat{P}^{k}_{s_{h}^{k},a_{h}^{k},h}$ and $V_{h+1}^{k}$. To see this, note that $\widehat{P}^{k}_{s,a,h}$ is constructed from all previous samples associated with $(s,a,h)$, while $V_{h+1}^{k}$ is itself computed based on past samples. Consequently, these two objects exhibit complicated statistical dependence.

<!-- chunk {"id": "body-0530", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the term $T_{1}$ in (5.34)", "weight": 1.0} -->

One common strategy for circumventing this technical difficulty is to replace $V_{h+1}^{k}$ with the optimal value function $V_{h+1}^{\star}$, the latter of which is fixed and therefore statistically independent of the sampling process. This strategy has been adopted in a large body of existing analyses of model-based online RL algorithms (e.g., Azar et al.; Dann et al.; Zanette and Brunskill; Zhang et al.). To be precise, let us decompose The rationale behind the decomposition (5.36.

<!-- chunk {"id": "body-0531", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the term $T_{1}$ in (5.34)", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) is two-fold: the first term $W_{1}$ can be conveniently controlled via concentration inequalities given that $V_{h+1}^{\star}$ is fixed, whereas the second term $W_{2}$ acts as a higher-order residual that would vanish asymptotically as the value estimate $V_{h+1}^{k}$ converges to $V_{h+1}^{\star}$ for large enough $k$.

<!-- chunk {"id": "body-0532", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the term $T_{1}$ in (5.34)", "weight": 1.0} -->

The lemma below develops upper bounds that connect $W_{1}$ and $W_{2}$ with cumulative variances. The proof is deferred to Section 5.7.2.

<!-- chunk {"id": "body-0533", "role": "body", "section": "Remark 5.6", "weight": 1.0} -->

While the primary goal of this step is to bound $W_{1}$ and $W_{2}$, the same proof techniques can be readily adapted to upper bound $W_{3}$ as well, which will appear in the subsequent analysis.

<!-- chunk {"id": "body-0534", "role": "body", "section": "Remark 5.7", "weight": 1.0} -->

A careful reader may notice that, in addition to the difference in the variance terms, the bound on $W_{2}$ contains an extra factor in $S$ compared to the bound on $W_{1}$. This discrepancy arises because, in the analysis of $W_{1}$, the value function $V_{h+1}^{\star}$ is fixed and statistically independent of the data, which substantially simplifies the argument. In contrast, the term $W_{2}$ involves the difference $V_{h+1}^{k}-V_{h+1}^{\star}$, which exhibits intricate statistical dependence on the data and consequently incurs an additional factor of $S$.

<!-- chunk {"id": "body-0535", "role": "body", "section": "Remark 5.7", "weight": 1.0} -->

Combining Lemma 5.7. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") with (5.36. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), we reach with probability greater than $1-12S^{2}AHK\delta^{\prime}$. It is also worth noting that the variance terms $T_{6}^{\mathsf{low}}$ and $T_{6}^{\mathsf{diff}}$ remain random quantities and, therefore, require additional arguments to control, which we shall accomplish in the ensuing steps.

<!-- chunk {"id": "body-0536", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: bounding the terms $T_{2},T_{3}$ and $T_{4}$ in (5.34)", "weight": 1.0} -->

This step is dedicated to bounding the terms $T_{2},T_{3}$ and $T_{4}$ arising in the regret decomposition (5.34), as formalized in the lemma below.

<!-- chunk {"id": "body-0537", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: combining the bounds on $\\{T_{i}\\}_{i=1}^{4}$", "weight": 1.0} -->

Taking the preceding bounds (5.38. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and (5.39.

<!-- chunk {"id": "body-0538", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: combining the bounds on $\\{T_{i}\\}_{i=1}^{4}$", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) together with (5.34), we obtain Before proceeding, we note that the same arguments used to bound $\sum_{k=1}^{K}\big(V_{1}^{k}(s_{1}^{k})-V_{1}^{\pi^{k}}(s_{1}^{k})\big)$ extend directly to $\sum_{k=1}^{K}\big(V_{h}^{k}(s_{h}^{k})-V_{h}^{\pi^{k}}(s_{h}^{k})\big)$ for any $1<h\leq H$.

<!-- chunk {"id": "body-0539", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: combining the bounds on $\\{T_{i}\\}_{i=1}^{4}$", "weight": 1.0} -->

Combining this observation with a union bound yields that, with probability at least $1-16S^{2}AH^{2}K\delta^{\prime}$, holds simultaneously for all $1\leq h\leq H$, with $T_{0}^{\mathsf{ub}}$ defined in (5.40b).

<!-- chunk {"id": "body-0540", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 6: bounding the second moments in (5.35)", "weight": 1.0} -->

Thus far, the bounds on $T_{1}$, $T_{2}$ and $T_{3}$ (see Lemmas 5.7. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") and 5.8.

<!-- chunk {"id": "body-0541", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 6: bounding the second moments in (5.35)", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) --- and hence the bound on $T_{0}^{\mathsf{ub}}$ --- depend explicitly on the cumulative variances $T_{5}$, $T_{6}^{\mathsf{low}}$ and $T_{6}^{\mathsf{diff}}$ (cf. (5.35)). To obtain the desirable regret bound, it remains to derive asymptotically tight upper bounds for these aggregate second moments. This is accomplished via the following lemma, whose proof is provided in Section 5.7.4.

<!-- chunk {"id": "body-0542", "role": "body", "section": "Remark 5.8", "weight": 1.0} -->

Asymptotically (as $K\rightarrow\infty$), it is natural to expect these variance quantities to satisfy $T_{5}\approx T_{6}^{\textsf{ucb}}\approx T_{6}^{\mathsf{opt}}\approx T_{6}^{\textsf{low}}\lesssim KH^{2}$, where the last inequality follows from (5.43a. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) (thanks to the Markov structure of the cumulative variance). Importantly, both establishing and exploiting the bound $T_{6}^{\mathsf{low}}\lesssim KH^{2}$ are crucial for obtaining the asymptotically optimal regret guarantees.

<!-- chunk {"id": "body-0543", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 7: putting all pieces together", "weight": 1.0} -->

We now combine the preceding (interdependent) bounds to derive a clean upper bound on the regret.

<!-- chunk {"id": "body-0544", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 7: putting all pieces together", "weight": 1.0} -->

First, substituting (5.43b. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) into (5.39a. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) in Lemma 5.8.

<!-- chunk {"id": "body-0545", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 7: putting all pieces together", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") yields where the second inequality follows from the elementary fact $\sqrt{a+b}\leq\sqrt{a}+\sqrt{b}$, and the penultimate inequality is due to the AM-GM inequality. Substituting this into the definition of $T_{0}^{\mathsf{ub}}$ (cf. (5.40)) and combining terms, we reach where the last inequality results from (5.43a. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")).

<!-- chunk {"id": "body-0546", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 7: putting all pieces together", "weight": 1.0} -->

To conclude the proof, observe that the AM-GM inequality implies where the last inequality follows from (5.42c. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) in Lemma 5.9. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"). Combining this bound with (5.44) and rearranging terms, we can readily conclude that with probability at least $1-50S^{2}AH^{2}K\delta^{\prime}$.

<!-- chunk {"id": "body-0547", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 7: putting all pieces together", "weight": 1.0} -->

Together with the choice of $\delta^{\prime}$ in (5.30), this completes the proof of Theorem 5.2). ‣ \nowfnt@font@subsection5.3.3 Theoretical guarantees ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective").

<!-- chunk {"id": "body-0548", "role": "body", "section": "\\\\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP", "weight": 1.0} -->

As noted in Section 5.3.3, the UCB-VI algorithm achieves asymptotically optimal regret only after an excessively large burn-in phase characterized by (5.22). How to overcome this limitation and obtain regret guarantees that are optimal for all sample sizes has therefore become a fundamentally important research direction, drawing considerable attention in the years following the introduction of UCB-VI. This objective was recently accomplished by Zhang et al., which established that a variant of the optimistic model-based algorithms --- called Monotonic Value Propagation (MVP), originally proposed by Zhang et al. --- attains minimax-optimal regret (up to logarithmic factors) for any number $K$ of sample trajectories.

<!-- chunk {"id": "body-0549", "role": "body", "section": "\\\\nowfnt@font@subsection5.4.1 Revisiting UCB-VI in the sample-starved regime", "weight": 1.0} -->

At a high level, the MVP algorithm can be viewed as a refinement of UCB-VI in Algorithm 7, with only a handful of algorithmic modifications. As we shall see, these seemingly modest algorithmic changes lead to substantially stronger regret guarantees in the sample-starved regime. To motivate these algorithmic ideas, we first revisit the main bottleneck in the analysis of UCB-VI that limits its theoretical performance in the most sample-constrained settings.

<!-- chunk {"id": "body-0550", "role": "body", "section": "\\\\nowfnt@font@subsection5.4.1 Revisiting UCB-VI in the sample-starved regime", "weight": 1.0} -->

As discussed in Step 2 of Section 5.3.5, the regret of UCB-VI admits a decomposition of the form (5.34), consisting of four terms $\{T_{i}\}_{1\leq i\leq 4}$. As already noted there, the terms $T_{3}$ and $T_{4}$ can be readily handled using standard martingale concentration inequalities, while $T_{2}$ can likewise be controlled through the variance-based inequalities developed there. The main obstacle is the term whose analysis is complicated due to the intricate statistical dependence between the empirical model $\widehat{P}^{k}$ and the value estimate $V_{h+1}^{k}$; indeed, both $\widehat{P}^{k}$ and $V^{k}$ depend on the entire collection of samples gathered prior to episode $k$, precluding a direct application of standard concentration arguments. Below, we discuss two fundamentally different strategies for overcoming this obstacle.

<!-- chunk {"id": "body-0551", "role": "body", "section": "\\\\nowfnt@font@paragraphStrategy 1: replacing $V^{k}$ with $V^{\\star}$", "weight": 1.0} -->

Thus far, the analysis of UCB-VI copes with $T_{1}$ by first replacing $V_{h+1}^{k}$ in (5.45) with the optimal value function $V_{h+1}^{\star}$ --- thereby enabling the use of standard concentration techniques given that $V_{h+1}^{\star}$ is fixed and statistically independent from samples --- and then controlling the resulting approximation error induced by the discrepancy between $V_{h+1}^{k}$ and $V_{h+1}^{\star}$.

<!-- chunk {"id": "body-0552", "role": "body", "section": "\\\\nowfnt@font@paragraphStrategy 1: replacing $V^{k}$ with $V^{\\star}$", "weight": 1.0} -->

Although this approach is asymptotically well justified --- indeed, one anticipates $V_{h+1}^{k}$ to converge to $V_{h+1}^{\star}$ as the number of episodes $K\to\infty$ --- the gap between $V_{h+1}^{k}$ and $V_{h+1}^{\star}$ can remain substantial and non-negligible in the regime where $K$ is only moderate or small. As a result, the induced approximation error can be difficult to control sharply in this regime, ultimately giving rise to the large burn-in cost appearing in Theorem 5.2 ). ‣ \nowfnt@font@subsection5.3.3 Theoretical guarantees ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective").

<!-- chunk {"id": "body-0553", "role": "body", "section": "\\\\nowfnt@font@paragraphStrategy 2: a covering-type argument", "weight": 1.0} -->

We now describe an alternative approach for analyzing this term $T_{1}$, based on a covering-type argument. A brief sketch of this argument is provided below, which serves to motivate both the algorithmic design and analysis of MVP.

<!-- chunk {"id": "body-0554", "role": "body", "section": "\\\\nowfnt@font@paragraphStrategy 2: a covering-type argument", "weight": 1.0} -->

To keep the exposition simple and highlight the main ideas, we keep the argument below informal. Recall that $N_{h}^{k}(s,a)$ denotes the visitation count of $(s,a,h)$ prior to episode $k$.

<!-- chunk {"id": "body-0555", "role": "body", "section": "\\\\nowfnt@font@paragraphStrategy 2: a covering-type argument", "weight": 1.0} -->

Intuitively, once the collection of visitation counts at step $h$ (i.e., $\big\{N_{h}^{k}(s,a)\big\}_{(s,a,k)\in\mathcal{S}\times\mathcal{A}\times[K]}$) are given, the empirical transition kernel $\widehat{P}_{s,a,h}^{k}$ and the value estimate $V_{h+1}^{k}$ become conditionally independent; to see this, it suffices to note that $\widehat{P}_{s,a,h}^{k}$ depends only on the samples collected at step $h$, whereas $V_{h+1}^{k}$ is computed solely from samples collected at later steps via the backward Bellman recursion (5.18).

<!-- chunk {"id": "body-0556", "role": "body", "section": "\\\\nowfnt@font@paragraphStrategy 2: a covering-type argument", "weight": 1.0} -->

Now suppose, for the sake of intuition, that these visitation counts were fixed in advance and statistically independent of the empirical transition kernels $\{\widehat{P}_{s,a,h}^{k}\}$ (a heuristic assumption that is not technically accurate, but useful for an informal discussion). Under this heuristic viewpoint, standard concentration techniques could be applied directly to control The remaining step would be to remove the artificial independence assumption by taking a union bound over all possible realizations of ${N_{h}^{k}(s,a)}$. The main obstacle, however, is combinatorial: the number of such visitation-count configurations grows exponentially with $K$, making a naive union bound prohibitively costly and hence significantly weakening the resulting regret guarantee.

<!-- chunk {"id": "body-0557", "role": "body", "section": "\\\\nowfnt@font@paragraphStrategy 2: a covering-type argument", "weight": 1.0} -->

Nevertheless, this heuristic argument points to a potentially useful idea: if the effective number of admissible visitation-count configurations could be reduced --- say, to a quantity polynomial in $K$ --- then the covering-based argument outlined above could become viable. This important observation motivates the design of MVP, which we introduce next.

<!-- chunk {"id": "body-0558", "role": "body", "section": "\\\\nowfnt@font@subsection5.4.2 Algorithmic ideas: doubling-based updates", "weight": 1.0} -->

We now introduce the MVP algorithm by singling out its key difference from the UCB-VI algorithm presented in Algorithm 7. A key distinguishing feature of MVP is its epoch-based update scheme for the empirical transition kernels, inspired by the doubling-trick framework adopted in Jaksch et al.. More specifically, the learning process is partitioned into consecutive epochs according to a simple doubling rule: whenever there exists a tuple $(s,a,h)$ whose visitation count reaches a power of two, the current epoch terminates. At that point, MVP reconstructs the empirical model, recomputes the UCB-based optimistic Q-functions and value functions based on the updated transition kernels, and then initiates a new epoch with the corresponding updated policy. Within each epoch, the sampling policy is determined by the optimistic Q-function estimates computed prior to the beginning of that epoch; consequently, the same policy is used to collect data throughout all episodes within the epoch.

<!-- chunk {"id": "body-0559", "role": "body", "section": "\\\\nowfnt@font@subsection5.4.2 Algorithmic ideas: doubling-based updates", "weight": 1.0} -->

Clearly, this epoch-based paradigm differs from the original UCB-VI algorithm in its update frequency: whereas UCB-VI updates the empirical transition model and recomputes the Q-estimates and value estimates after every episode, the epoch-based paradigm in MVP performs these updates only at the end of each epoch. An important property ensured by the careful design of the doubling update rule is that: for each each $(s,a,h)$, the associated empirical transition probability is updated only when its visitation count equals a power of two, and therefore no more than $O(\log_{2}K)$ times over the entire learning process.

<!-- chunk {"id": "body-0560", "role": "body", "section": "\\\\nowfnt@font@subsection5.4.2 Algorithmic ideas: doubling-based updates", "weight": 1.0} -->

As we shall see, this structural property plays a central role in substantially reducing the effective covering number required in the covering-based argument mentioned in Section 5.4.1. More specifically, it induces a modified version of the visitation-count sequence $\big\{N^{k}_{h}(s,a)\big\}_{(s,a,k)\in\mathcal{S}\times\mathcal{A}\times[K]}$, which tracks the empirical model currently in use, rather than the most recently collected samples. Owing to the epoch-based update scheme for the empirical models, the number of admissible configurations of this modified visitation-count sequence is dramatically smaller than that arising in the original UCB-VI algorithm.

<!-- chunk {"id": "body-0561", "role": "body", "section": "\\\\nowfnt@font@subsection5.4.2 Algorithmic ideas: doubling-based updates", "weight": 1.0} -->

1 input: number of episodes K, reward function r, confidence parameter δ, constants c1, c2 > 0. 2 initialize Nhall(s, a) ← 0, Nh(s, a, s′) ← 0, Nh(s, a) ← 0, Qhucb(s, a) ← H, Vhucb(s) ← H, VH + 1ucb(s) ← 0, P̂s, a, h(s′) ← 1/S for all (s, a, s′, h) ∈ 𝒮 × 𝒜 × 𝒮 × [H]. 4 update policy πucb such that πhucb(s) ← arg maxaQhucb(s, a) for all (s, h) ∈ 𝒮 × [H]. 5 observe the initial state $s_{1}\overset{\mathrm{ind.}}{\sim}\rho$ of a new episode. 7 take ah = πhucb(sh), observe sh + 1; set (s, a, s′) ← (sh, ah, sh + 1). /* updates using data of this epoch.

<!-- chunk {"id": "body-0562", "role": "body", "section": "\\\\nowfnt@font@subsection5.4.2 Algorithmic ideas: doubling-based updates", "weight": 1.0} -->

*/9 if Nhall(s, a) ∈ {1, 2, ⋯, 2log2K} then 10 Nh(s, a) ← ∑s̃Nh(s, a, s̃). // # visits in this epoch. 11 $\widehat{P}_{s,a,h}(\widetilde{s})\leftarrow\frac{N_{h}(s,a,\widetilde{s})}{N_{h}(s,a)}$ for all s̃ ∈ 𝒮. // empirical model. 12 set triggered = true; Nh(s, a, s̃) ← 0 for all s̃ ∈ 𝒮. /* optimistic Q-estimation for this epoch. */13 if triggered = true then 14 set triggered = false.

<!-- chunk {"id": "body-0563", "role": "body", "section": "\\\\nowfnt@font@subsection5.4.2 Algorithmic ideas: doubling-based updates", "weight": 1.0} -->

17 set the bonus bh(s, a) according to (5.20); compute Algorithm 8: The monotonic value propagation (MVP) algorithm for episodic online RL The complete procedure of MVP is presented in Algorithm 8, which adopts the same variance-aware Bernstein-style exploration bonuses as those recommended in Algorithm 7. In terms of notation, we now let $N_{h}^{\mathsf{all}}(s,a)$ indicate the total visitation count of $(s,a,h)$ accumulated over all episodes up to the current one, while $N_{h}(s,a)$ (resp. $N_{h}(s,a,\widetilde{s})$) tracks the visitation count of $(s,a,h)$ (resp. $(s,a,h,\widetilde{s})$) within the current epoch. In addition, the flag triggered is used to indicate whether we have reached the end of the current epoch.

<!-- chunk {"id": "body-0564", "role": "body", "section": "Remark 5.9", "weight": 1.0} -->

The name Monotonic Value Propagation, coined by Zhang et al., stems from the fact that the exploration bonuses (5.20) guarantee a certain monotonicity property in value propagation. For instance, the function $f(p,v,n)$ defined in (5.116) in Section 5.7.1 --- which resembles a key operation arising in certain optimistic Bellman recursions --- is non-decreasing with respect to $v$, where $v$ typically represents a vector of value estimates. Notably, this monotonicity property has already been built into the version of UCB-VI presented in Algorithm 7; this version differs in this respect from the original UCB-VI algorithm of (see also Remark 5.2).

<!-- chunk {"id": "body-0565", "role": "body", "section": "\\\\nowfnt@font@subsection5.4.3 Theoretical guarantees", "weight": 1.0} -->

The epoch-based design of MVP, in conjunction with the optimistic model-based framework, turns out to be sufficient to overcome the suboptimal regret guarantees of UCB-VI in the sample-limited regime. As stated in the following theorem, MVP achieves minimax-optimal regret uniformly over the entire range $K\geq 1$.

<!-- chunk {"id": "body-0566", "role": "body", "section": "\\\\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10. ‣ \\nowfnt@font@subsection5.4.3 Theoretical guarantees ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

Following the analysis of UCB-VI, it is convenient to introduce the following logarithmic factor: As in Section 5.3.5, we first note that the desired regret bound in Theorem 5.10. ‣ \nowfnt@font@subsection5.4.3 Theoretical guarantees ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") holds trivially whenever $K\leq SAH\iota_{\mathrm{b}}$, since It therefore suffices, for the remainder of this subsection, to focus on the regime where

<!-- chunk {"id": "body-0567", "role": "body", "section": "\\\\nowfnt@font@paragraphPreparation: an expanded set of samples from a generative model", "weight": 1.0} -->

We now introduce a seemingly different, yet closely related, sampling mechanism in which independent samples are generated from a generative model. Specifically, before online learning begins, we use a generative model to draw a collection of independent samples, as defined below.

<!-- chunk {"id": "body-0568", "role": "body", "section": "\\\\nowfnt@font@paragraphNotation", "weight": 1.0} -->

As in the analysis of UCB-VI, it is convenient to introduce the following notation to index the iterates in Algorithm 8 explicitly by the episode number $k$. Some of the notation defined below is analogous to that previously used in the analysis of UCB-VI in Section 5.3.5. $\widehat{P}^{k}_{s,a,h}\in\mathbb{R}^{S}$: the latest update of the empirical transition probability vector $\widehat{P}_{s,a,h}$ before episode $k$. $b_{h}^{k}(s,a)\geq 0$: the latest update of the exploration bonus term $b_{h}(s,a)$ before episode $k$. $N^{k,\mathsf{all}}_{h}(s,a)$: the total visitation count $N^{\mathsf{all}}_{h}(s,a)$ of the $(s,a,h)$-tuple before episode $k$.

<!-- chunk {"id": "body-0569", "role": "body", "section": "\\\\nowfnt@font@paragraphNotation", "weight": 1.0} -->

We shall also make use of the following notation for the empirical transition probability vector indexed by the batch number.

<!-- chunk {"id": "body-0570", "role": "body", "section": "\\\\nowfnt@font@paragraphNotation", "weight": 1.0} -->

For any $j\geq 2$ (resp. $j=1$), let $\widehat{P}^{(j)}_{s,a,h}$ denote the empirical transition probability vector for $(s,a,h)$ computed from the $j$-th batch (resp. the first batch) of data, namely, the $\{2^{j-2}+i\}_{i=1}^{2^{j-2}}$-th samples (resp. the 1st sample) associated with $(s,a,h)$. For completeness, we set the empirical transition probability vector for the $0$-th batch to be $\widehat{P}^{}_{s,a,h}(s^{\prime})=1/S$ for every $s^{\prime}\in{\mathcal{S}}$.

<!-- chunk {"id": "body-0571", "role": "body", "section": "\\\\nowfnt@font@paragraphNotation", "weight": 1.0} -->

With the coupling between $\mathcal{D}^{\mathsf{expand}}$ and $\mathcal{D}^{\mathsf{orig}}$ in mind, we will use $\widehat{P}^{(j)}_{s,a,h}$ interchangeably to denote the empirical probability vector constructed from the $j$-th batch of data from either $\mathcal{D}^{\mathsf{orig}}$ or $\mathcal{D}^{\mathsf{expand}}$, as long as no confusion arises.

<!-- chunk {"id": "body-0572", "role": "body", "section": "\\\\nowfnt@font@paragraphRecap: a basic regret decomposition", "weight": 1.0} -->

Repeating the arguments in Steps 1-2 of Section 5.3.5 for UCB-VI yields the same optimism property (5.32. ‣ \nowfnt@font@paragraphStep 1: justifying optimism.

<!-- chunk {"id": "body-0573", "role": "body", "section": "\\\\nowfnt@font@paragraphRecap: a basic regret decomposition", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and regret decomposition (5.34) for MVP; specifically, with probability at least $1-2SAHK\delta^{\prime}$, we have for all $(s,a,h,k)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]\times[K]$, and The terms $T_{2},\ldots,T_{4}$ can be handled in a similar manner as in the analysis of UCB-VI in Section 5.3.5. As alluded to previously, obtaining a sharp bound on $T_{1}$ constitutes one of the main objectives of the analysis that follows.

<!-- chunk {"id": "body-0574", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: a compressed representation of visitation counts $\\{N_{h}^{k}(s,a)\\}$", "weight": 1.0} -->

As discussed in Section 5.4.1, a potential covering-based analysis strategy (see Strategy 2 therein) is to first condition on the visitation counts $\{N_{h}^{k}(s,a)\}$ when carrying out the concentration-of-measure analysis, and then take a union bound over all possible configurations of these visitation counts. A crucial step in implementing this strategy is therefore to control the total number of admissible configurations --- namely, an appropriate covering number --- for $\{N_{h}^{k}(s,a)\}$. To this end, we introduce the notion of a profile, a term coined by Zhang et al., which enables a compact representation of the visitation counts.

<!-- chunk {"id": "body-0575", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: decomposing $T_{1}$ based on the doubling updates", "weight": 1.0} -->

With the notion of profiles in place, we now turn to the term $T_{1}$ in (5.52). To facilitate the analysis, we first introduce some additional notation. $\mathcal{I}^{\mathsf{true}}=\{\mathcal{I}^{1,\mathsf{true}},\cdots,\mathcal{I}^{K,\mathsf{true}}\}$, with $\mathcal{I}^{k,\mathsf{true}}=\{I_{s,a,h}^{k,\mathsf{true}}\}$, denotes the total profile induced by the actual visitation counts $\{N_{h}^{k,\mathsf{all}}(s,a)\}$ generated during the online learning process; $k_{l,j,s,a,h}$: the episode index corresponding to the $(2^{l-1}+j)$-th visit to $(s,a,h)$ during the online learning process.

<!-- chunk {"id": "body-0576", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: decomposing $T_{1}$ based on the doubling updates", "weight": 1.0} -->

In view of (5.53}. ‣ \nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), we can reorganize $T_{1}$ according to the doubling updates as follows where, for notational convenience, we set $V_{h+1}^{k}=0$ for all $k>K$. Here, the second line results from (5.53}.

<!-- chunk {"id": "body-0577", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: decomposing $T_{1}$ based on the doubling updates", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), the penultimate line follows from the bound $0\leq V_{h+1}^{k}(s)\leq H$ for all $s\in\mathcal{S}$, while the last identity follows from the fact that, for each $(s,a,h)$ and $l\geq 1$, the episodes with $I_{s,a,h}^{k,\mathsf{true}}=l$ correspond to the $(2^{l-1}+j)$-th visits to $(s,a,h)$, for $1\leq j\leq 2^{l-1}$.

<!-- chunk {"id": "body-0578", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: decomposing $T_{1}$ based on the doubling updates", "weight": 1.0} -->

The key point of (5.56) is that it reorganizes the original sum by the doubling level $l$, grouping together all terms associated with the same empirical transition estimate $\widehat{P}_{s,a,h}^{(l)}$. It therefore suggests first controlling the term As before, the main challenge is the intricate statistical dependence between $\widehat{P}_{s,a,h}^{(l)}$ and $V_{h+1}^{k_{l,j,s,a,h}}$. We address this dependence issue next.

<!-- chunk {"id": "body-0579", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the term (5.57) via coupling and covering", "weight": 1.0} -->

To obtain a sharp bound on (5.57), we employ a covering argument based on the profiles introduced above. We first describe the main idea, before providing the details.

<!-- chunk {"id": "body-0580", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the term (5.57) via coupling and covering", "weight": 1.0} -->

For any fixed total profile $\mathcal{I}$ and fixed $l\leq\log_{2}K$, derive a high-probability bound for weighted sums of the form where each vector $X_{h+1,s,a}$ is a deterministic function of the (fixed) profile $\mathcal{I}$ and the samples collected at steps $h^{\prime}\geq h+1$. Here, under the view of the expanded sample set $\mathcal{D}^{\mathsf{expand}}$ (cf. Definition 5.1. ‣ \nowfnt@font@paragraphPreparation: an expanded set of samples from a generative model.

<!-- chunk {"id": "body-0581", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the term (5.57) via coupling and covering", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), $\widehat{P}_{s,a,h}^{(l)}$ is constructed from the $l$-th batch of samples associated with $(s,a,h)$. These samples are independent of those determining $X_{h+1,s,a}$ once $\mathcal{I}$ is fixed, allowing us to invoke standard martingale concentration inequalities.

<!-- chunk {"id": "body-0582", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the term (5.57) via coupling and covering", "weight": 1.0} -->

Take a union bound over all admissible total profiles $\mathcal{I}$. In view of the profile-counting bound in Lemma 5.11}. ‣ \nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"), this yields uniform control of (5.58 ‣ \nowfnt@font@paragraphStep 3: bounding the term (5.57) via coupling and covering. ‣ \nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) simultaneously over all profiles $\mathcal{I}$ and all associated sequences $\{X_{h+1,s,a}\}$.

<!-- chunk {"id": "body-0583", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the term (5.57) via coupling and covering", "weight": 1.0} -->

Show that the above uniform bound can be applied to the decomposition in (5.56) to obtain the desired bound.

<!-- chunk {"id": "body-0584", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3.1: establishing uniform bounds on (5.58 ‣ \\nowfnt@font@paragraphStep 3: bounding the term (5.57) via coupling and covering. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\"))", "weight": 1.0} -->

We first carry out steps i) and ii). To formalize the class of vectors $\{X_{h,s,a}\}$ appearing in (5.58 ‣ \nowfnt@font@paragraphStep 3: bounding the term (5.57) via coupling and covering. ‣ \nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), we introduce the following assumption.

<!-- chunk {"id": "body-0585", "role": "body", "section": "Assumption 5.1", "weight": 1.0} -->

For each total profile $\mathcal{I}\in\mathcal{C}$ (cf. (5.54}.

<!-- chunk {"id": "body-0586", "role": "body", "section": "Assumption 5.1", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"))), suppose the set $\big\{\mathcal{X}_{h,\mathcal{I}}\big\}_{1\leq h\leq H}$ satisfies the following properties for every $1\leq h\leq H$: $\mathcal{X}_{h,\mathcal{I}}$ is a set of no more than $K+1$ nonnegative vectors in $\mathbb{R}^{S}$, including the all-zero vector $0$, and each vector $X\in\mathcal{X}_{h,\mathcal{I}}$ obeys $\|X\|_{\infty}\leq H$;

<!-- chunk {"id": "body-0587", "role": "body", "section": "Assumption 5.1", "weight": 1.0} -->

$\mathcal{X}_{h+1,\mathcal{I}}$ is a collection determined by a deterministic mapping of $\mathcal{I}$, the reward function $r$, and the empirical distribution vectors (from the view of the expanded sample set $\mathcal{D}^{\mathsf{expand}}$) For each collection $\big\{\mathcal{X}_{h,\mathcal{I}}\big\}$ satisfying the above assumptions, we can readily establish a uniform concentration bound by combining Freedman's martingale concentration inequality with a union bound; the proof is postponed to Section 5.8.2.

<!-- chunk {"id": "body-0588", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3.2: coupling back to the online process", "weight": 1.0} -->

Next, we carry out iii) through the following lemma. This result is proven by combining the uniform bound in Lemma 5.13. ‣ \nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") with the decomposition (5.56), which allows one to rigorously couple $\mathcal{D}^{\mathsf{expand}}$ with the online learning process. The proof is deferred to Section 5.8.3.

<!-- chunk {"id": "body-0589", "role": "body", "section": "Remark 5.10", "weight": 1.0} -->

In addition to controlling $T_{1}$, Lemma 5.14 provides bounds on the two related quantities: These bounds follow from the same argument and will be useful in the subsequent analysis.

<!-- chunk {"id": "body-0590", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: combining and solving the coupled inequalities", "weight": 1.0} -->

We now assemble the estimates (e.g., bounds on the quantities $T_{1},\ldots,T_{4}$ in (5.52)) established in the previous steps and complete the regret analysis. As in the proof of UCB-VI (Section 5.3.5), it is convenient to introduce the following auxiliary quantities: These quantities naturally arise in the variance decomposition and allow the different error terms to be coupled through a small collection of inequalities.

<!-- chunk {"id": "body-0591", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: combining and solving the coupled inequalities", "weight": 1.0} -->

We begin by bounding $T_{1}$ (cf. (5.52)), $W_{3}$ and $W_{4}$ (cf. (5.60)) in terms of $T_{6}^{\textsf{ucb}}$ (cf. (5.60b)). In view of Lemma 5.14, with probability at least $1-\delta^{\prime}$, At this point, the only term that has not yet been controlled is $T_{6}^{\textsf{ucb}}$, which is still intertwined with the other quantities. In the analysis of UCB-VI (Section 5.3.5), this quantity was bounded indirectly by first controlling $T_{6}^{\mathsf{low}}$ and $T_{6}^{\mathsf{diff}}$ separately.

<!-- chunk {"id": "body-0592", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: combining and solving the coupled inequalities", "weight": 1.0} -->

Here, we instead bound $T_{6}^{\textsf{ucb}}$ directly in terms of $T_{2}$ and $W_{4}$, thereby closing the system of inequalities. This result is formalized in the following lemma; the proof is provided in Section 5.8.4.

<!-- chunk {"id": "body-0593", "role": "body", "section": "\\\\nowfnt@font@section5.5 Model-free online RL", "weight": 1.0} -->

Having established the statistical efficiency of model-based methods for online RL, we now shift our attention to model-free algorithms. In contrast to their model-based counterparts, the best currently known model-free approaches still fail to achieve minimax-optimal regret guarantees over the full range of sample sizes. For this reason, rather than providing a treatment as comprehensive as that for model-based methods, we restrict ourselves to a brief overview of the main ideas underlying optimistic Q-learning algorithms.

<!-- chunk {"id": "body-0594", "role": "body", "section": "\\\\nowfnt@font@section5.5 Model-free online RL", "weight": 1.0} -->

Broadly speaking, the key question is how to incorporate the principle of optimism into Q-learning in order to encourage efficient exploration, for instance by constructing suitable upper confidence estimates for the optimal Q-values. One of the most notable developments along this direction is the optimistic Q-learning algorithm --- commonly referred to as Q-UCB--- developed by Jin et al., whose complete procedure is summarized in Algorithm 9. Compared to the vanilla Q-learning algorithm introduced in Chapter 4, the update rule of Q-UCB incorporates two key modifications: First, the Q-learning update now incorporates an exploration bonus $b_{n}$, analogous to the bonus used in the UCB-VI algorithm, in order to ensure that the learned Q-function remains an optimistic estimate (i.e., an upper confidence bound) of the optimal Q-function. More specifically, the optimistic Q-learning update takes the form where $Q_{h}^{\textsf{ucb}}$ (resp. $V_{h}^{\textsf{ucb}}$) denotes the running estimate of the optimal Q-function (resp.

<!-- chunk {"id": "body-0595", "role": "body", "section": "\\\\nowfnt@font@section5.5 Model-free online RL", "weight": 1.0} -->

value function), and $b_{n}$ denotes the exploration bonus depending on the visitation count $n$ described above. A simple and natural choice of the bonus term can be derived from Hoeffding-type concentration inequalities: where $c_{\mathsf{b}}>0$ is a suitable universal constant, and $\delta\in$ is the usual confidence parameter.

<!-- chunk {"id": "body-0596", "role": "body", "section": "\\\\nowfnt@font@section5.5 Model-free online RL", "weight": 1.0} -->

Second, the learning rate for each visited entry $(s_{h},a_{h})$ is chosen adaptively according to the following linearly rescaled schedule: where $n$ denotes the number of visits accumulated thus far for $(s_{h},a_{h})$ at step $h$. This carefully designed learning-rate schedule plays an important role in controlling error propagation across the horizon and, consequently, in achieving a regret bound with polynomial dependence on $H$.

<!-- chunk {"id": "body-0597", "role": "body", "section": "\\\\nowfnt@font@section5.5 Model-free online RL", "weight": 1.0} -->

The resulting regret guarantee for this model-free online RL algorithm, originally established by Jin et al., is summarized below.

<!-- chunk {"id": "body-0598", "role": "body", "section": "\\\\nowfnt@font@subsection5.5.1 Analysis: proof of Theorem 5.16). ‣ \\nowfnt@font@section5.5 Model-free online RL ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

In this subsection, we provide the proof of Theorem 5.16). ‣ \nowfnt@font@section5.5 Model-free online RL ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"), following the proof strategy developed in Jin et al..

<!-- chunk {"id": "body-0599", "role": "body", "section": "\\\\nowfnt@font@paragraphPreliminary properties of the learning rates", "weight": 1.0} -->

We begin by recording several useful properties of the learning rates (5.64).

<!-- chunk {"id": "body-0600", "role": "body", "section": "Remark 5.11", "weight": 1.0} -->

The tail identity (5.69c) will be used below to control how an estimation error generated at one visit propagates to subsequent visits.

<!-- chunk {"id": "body-0601", "role": "body", "section": "\\\\nowfnt@font@paragraphNotation", "weight": 1.0} -->

In the sequel, we adopt the following convenient notation, indexed explicitly by the episode number $k$.

<!-- chunk {"id": "body-0602", "role": "body", "section": "\\\\nowfnt@font@paragraphNotation", "weight": 1.0} -->

Also, throughout this analysis, we denote

<!-- chunk {"id": "body-0603", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: a recursive expression for Q-estimation errors", "weight": 1.0} -->

We first unroll the Q-learning updates to derive a recursive expression for the Q iterates. For any $(s,a,h,k)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]\times[K]$, suppose that $(s,a)$ was previously visited $t$ times at step $h$, and denote by $k_{1}<\cdots<k_{t}<k$ these previous episodes. Armed with the notation (5.67), unrolling the corresponding updates then yields where we use the initialization $Q_{h}^{0}=H$.

<!-- chunk {"id": "body-0604", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: a recursive expression for Q-estimation errors", "weight": 1.0} -->

Combining this with the Bellman equation $Q_{h}^{\star}(s,a)=r_{h}(s,a)+P_{s,a,h}V_{h+1}^{\star}$ results in where we have used the identity $\eta_{0}^{t}+\sum_{i=1}^{t}\eta_{i}^{t}=1$ (cf. (5.68)). This expression decomposes the estimation error into a weighted combination of several components: the influence of the initial estimate, the propagated error from previously updated value functions, the statistical fluctuations of the observed transitions, and the exploration bonuses.

<!-- chunk {"id": "body-0605", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: optimism", "weight": 1.0} -->

We next establish that the Q-estimates are "optimistic," namely, they can upper bound the optimal Q-function. This property, as stated in the lemma below, parallels Lemma 5.5. ‣ \nowfnt@font@paragraphStep 1: justifying optimism. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") for the model-based approach. Here, $t$ and the indices $k_{1}<\cdots<k_{t}$ are defined as in Step 1.

<!-- chunk {"id": "body-0606", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: regret decomposition", "weight": 1.0} -->

We now proceed with the regret analysis. Similar to the analysis of UCB-VI, we first replace the unknown optimal value by the optimistic value estimate: in view of Lemma 5.18 (see (5.75)), with probability at least $1-\delta$, Now, with a slight abuse of notation, let $t=N_{h}^{k}(s_{h}^{k},a_{h}^{k})$ represent the number of times $(s_{h}^{k},a_{h}^{k})$ has previously been visited at step $h$, and let $k_{1}<\cdots<k_{t}<k$ denote the indices of the corresponding episodes. Since policy $\pi^{k}$ is chosen greedily w.r.t.

<!-- chunk {"id": "body-0607", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: regret decomposition", "weight": 1.0} -->

$Q_{h}^{k}$, we can use (5.66b) to show that where the last relation is valid since, according to the Bellman equations, Combine this with Lemma 5.18 to show that where the last term in (5.78) is a martingale difference term. Importantly, the upper bound in (5.78) converts the regret at step $h$ into a one-step propagation of value estimation error from step $h+1$, together with a martingale fluctuation caused by the sampled transition.

<!-- chunk {"id": "body-0608", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: summing one-step recursion", "weight": 1.0} -->

The next step is to aggregate the one-step recursion (5.78) over episodes. At a high level, we control the bonus terms by summing their learning-rate-weighted contributions and regroup the propagated value estimation errors according to when they were generated. As it turns out, the tail-sum property (5.69c) of the learning rates is crucial, as it ensures that each past error has only a bounded total influence on future updates.

<!-- chunk {"id": "body-0609", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: summing one-step recursion", "weight": 1.0} -->

To be precise, we introduce more notation. For each $(k,h)$, denote by $t(k,h)=N_{h}^{k}(s_{h}^{k},a_{h}^{k})$ the number of episodes prior to episode $k$ in which $(s_{h}^{k},a_{h}^{k})$ was visited at step $h$, and let $k_{1}(k,h)<\cdots<k_{t}(k,h)<k$ denote the indices of these episodes. We now handle the first three terms in (5.78) separately.

<!-- chunk {"id": "body-0610", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: summing one-step recursion", "weight": 1.0} -->

The aggregate contribution from the first term on the right-hand side of (5.78) is particularly simple to handle. Using the definition (5.67b), we arrive at Regarding the third term on the right-hand side of (5.78), observe that for each $(s,a)$, the visitation count takes the values $0,1,\ldots,N_{h}^{K+1}(s,a)-1$ over its successive visits. Thus, it follows from Lemma 5.18 (see (5.74b)) that where (i) uses the elementary inequality $\sum_{n=1}^{N}\frac{1}{\sqrt{n}}\leq 2\sqrt{N}$, (ii) follows from the Cauchy-Schwarz inequality, and (iii) relies on the fact that $\sum_{s,a}N_{h}^{K+1}(s,a)=K$.

<!-- chunk {"id": "body-0611", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: summing one-step recursion", "weight": 1.0} -->

We next control the second term on the right-hand side of (5.78). For each state-action pair $(s,a)$, let $\tau_{s,a,h}(i)$ denote the episode index of the $i$-th visit to $(s,a)$ at step $h$. Thus, whenever $N_{h}^{k}(s_{h}^{k},a_{h}^{k})\geq 1$, we have $k_{i}(k,h)=\tau_{s_{h}^{k},a_{h}^{k},h}(i)$. For brevity, define where the nonnegativity is due to optimism (see Lemma 5.18).

<!-- chunk {"id": "body-0612", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: summing one-step recursion", "weight": 1.0} -->

For any given $(s,a,h)$, the contribution made by the $i$-th visit to $(s,a,h)$ appears in every later episode $k$ for which $(s_{h}^{k},a_{h}^{k})=(s,a)$; in particular, if the $i$-th visit occurs in episode $\tau_{s,a,h}(i)$, then its coefficient in a later visit in episode $k$ is $\eta_{i}^{N_{h}^{k}(s,a)}$. Therefore, regrouping the summation according to the episode in which each term is generated, we obtain where the last inequality is valid since $\Delta_{h+1}^{\ell}\geq 0$, and according to (5.69c), Indeed, this is a key benefit of the learning rate schedule (5.64): although an estimation error may propagate through many future updates, its total effective weight remains well controlled.

<!-- chunk {"id": "body-0613", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: summing one-step recursion", "weight": 1.0} -->

Further, observe that $\big\{(s,a,i):1\leq i\leq N_{h}^{K+1}(s,a)\big\}$ are in one-to-one correspondence with the $K$ visits made at step $h$, and therefore, Combine it with (5.81) to reach

<!-- chunk {"id": "body-0614", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: recursion across horizon", "weight": 1.0} -->

We now turn the bounds from Step 4 into a recursion over the horizon. Substituting (5.79), (5.80) and (5.82) into (5.78), we reach where we have used the fact that $V^{\star}_{h+1}\geq V_{h+1}^{\pi}$. Iterating this inequality from $h=1$ to $h=H$ propagates the next-step error all the way to the terminal step: where the recursion terminates at step $H+1$ since $V_{H+1}^{k}=V_{H+1}^{\pi^{k}}=0$, and we have used the elementary inequality $(1+1/H)^{H}\leq e$ to bound the accumulated multiplicative factor.

<!-- chunk {"id": "body-0615", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: recursion across horizon", "weight": 1.0} -->

It remains to bound the last term (i.e., the martingale term) in (5.84). Given that $\|V_{h+1}^{\star}-V_{h+1}^{\pi^{k}}\|_{\infty}\leq H$, the Azuma-Hoeffding inequality (Lemma 2.8. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) gives, with probability at least $1-\delta$, Substitution into (5.84) gives

<!-- chunk {"id": "body-0616", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 6: removing the lower-order term", "weight": 1.0} -->

The preceding argument yields the intermediate bound (5.86), which contains the additional term $H^{2}SA$. We now show that this term can be absorbed into the leading term. Since the regret per episode is at most $H$, we always have $\mathsf{Regret}(K)\leq HK$. If $K\leq H^{3}SA\iota$, then so the desired bound follows directly from the trivial regret bound. If, on the other hand, $K>H^{3}SA\iota$, then it follows from (5.86) that Combining these two cases establishes Theorem 5.16). ‣ \nowfnt@font@section5.5 Model-free online RL ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective").

<!-- chunk {"id": "body-0617", "role": "body", "section": "\\\\nowfnt@font@section5.6 Minimax lower bounds", "weight": 1.0} -->

Having established intriguing regret upper bounds for online RL algorithms --- particularly for the model-based approach --- we now turn to the complementary question of whether these guarantees are statistically optimal. More precisely, we seek to understand the smallest regret that *any* online RL algorithm can achieve in the worst case over a suitable class of MDPs. Such minimax lower bounds provide fundamental performance benchmarks, allowing us to assess the statistical optimality of existing algorithms and determine whether the regret guarantees established in the previous sections can be further improved.

<!-- chunk {"id": "body-0618", "role": "body", "section": "\\\\nowfnt@font@section5.6 Minimax lower bounds", "weight": 1.0} -->

A line of research has been devoted to this question (e.g., Jaksch et al.; Bartlett and Tewari; Osband and Van Roy; Jin et al.; Domingues et al. ), building in part upon techniques originally developed for multi-armed bandits. In what follows, we present a minimax regret lower bound, originally established in Jin et al.; Domingues et al., which holds uniformly over all values of $K$.

<!-- chunk {"id": "body-0619", "role": "body", "section": "\\\\nowfnt@font@subsection5.6.1 Analysis: lower bound for a simpler case with $S=2$", "weight": 1.0} -->

We begin by considering the simpler setting with $S=2$. Besides being considerably easier to analyze, this construction captures the essential statistical bottleneck of online RL. In Section 5.6.2 ‣ \nowfnt@font@section5.6 Minimax lower bounds ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"), we will extend this construction to general state spaces by combining multiple independent copies of the two-state MDPs.

<!-- chunk {"id": "body-0620", "role": "body", "section": "\\\\nowfnt@font@subsection5.6.1 Analysis: lower bound for a simpler case with $S=2$", "weight": 1.0} -->

To be precise, our goal in this subsection is to construct a family $\mathcal{C}_{\mathsf{mdp}}^{\mathsf{sub}}$ of MDPs --- each with $S=2$ states, at most $A$ actions per state ($A\geq 3$), and horizon length $H\geq 2$ --- as well as an initial state distribution $\rho$, such that holds for some universal constant $c_{\mathsf{lb}}>0$.

<!-- chunk {"id": "body-0621", "role": "body", "section": "\\\\nowfnt@font@paragraphConstruction of the MDPs", "weight": 1.0} -->

As before, we begin by constructing a collection $\mathcal{C}_{\mathsf{mdp}}^{\mathsf{sub}}$ of finite-horizon nonstationary MDPs. Each MDP $\mathcal{M}$ in this collection is specified by the following components.

<!-- chunk {"id": "body-0622", "role": "body", "section": "\\\\nowfnt@font@paragraphConstruction of the MDPs", "weight": 1.0} -->

State space. The state space consists of 2 states: $\mathcal{S}=\{0,1\}.$ Action space. State 0 and state 1 are associated respectively with the following action space: Reward function. The reward function $r=\{r_{h}\}_{1\leq h\leq H}$ is chosen such that, for each $1\leq h\leq H$, Optimal actions and probability transition kernel. Since the action space $\mathcal{A}_{0}$ associated with state 0 is a singleton, it suffices to specify the optimal action at state $1$ for each step $1\leq h\leq H$. For an MDP $\mathcal{M}\in\mathcal{C}_{\mathsf{mdp}}^{\mathsf{sub}}$, we denote these optimal actions by with $a_{h}^{\star,\mathcal{M}}$ denoting the optimal action at state $1$ and step $h$.

<!-- chunk {"id": "body-0623", "role": "body", "section": "\\\\nowfnt@font@paragraphConstruction of the MDPs", "weight": 1.0} -->

The probability transition kernel of $\mathcal{M}$, denoted by $P^{\mathcal{M}}$, is then defined by for every $h\in[H]$ and $a\in\mathcal{A}_{1}$. By construction, state $0$ is absorbing and yields zero reward. Thus, the behavior of the MDP is largely determined by the dynamics at state 1. We will specify the function $q_{a_{h}^{\star,\mathcal{M}}}(\cdot)$ next and verify that the resulting transition kernel is indeed consistent with the designated optimal actions (5.91).

<!-- chunk {"id": "body-0624", "role": "body", "section": "\\\\nowfnt@font@paragraphConstruction of the MDPs", "weight": 1.0} -->

Initial state distribution. In what follows, we take the initial state distribution $\rho$ to be concentrated on state $1$, namely, It remains to specify the functions $q_{a_{h}^{\star,\mathcal{M}}}(\cdot)$ appearing in (5.92). For notational simplicity, consider an arbitrary sequence of optimal actions $a_{1}^{\star},\ldots,a_{H}^{\star}$. For each $h\in[H]$, we define The consistency of the resulting transition kernel with the designated optimal actions is immediate. Indeed, since state $0$ is absorbing and yields zero reward, maximizing the value function is equivalent to minimizing $q_{a_{h}^{\star}}(a)$ over $a\in\mathcal{A}_{1}$. By (5.94), this minimum is attained uniquely at $a=a_{h}^{\star}$ for every step $h$.

<!-- chunk {"id": "body-0625", "role": "body", "section": "\\\\nowfnt@font@paragraphConstruction of the MDPs", "weight": 1.0} -->

We now specify the collection $\mathcal{C}_{\mathsf{mdp}}^{\mathsf{sub}}$, where we allow the optimal actions to vary independently across steps. Specifically, for each let $\mathcal{M}_{\bm{i}}$ denote the MDP constructed above with

<!-- chunk {"id": "body-0626", "role": "body", "section": "\\\\nowfnt@font@paragraphProof strategy", "weight": 1.0} -->

The proof of the lower bound for this family proceeds in two main steps. First, we exploit a key feature of the above construction to relate the suboptimality gap of an arbitrary policy to its probability of selecting suboptimal actions, thereby reducing the regret analysis to controlling the probability of such action-selection errors. The following lemma formalizes this connection; its proof is deferred to Section 5.10.1.

<!-- chunk {"id": "body-0627", "role": "body", "section": "\\\\nowfnt@font@paragraphA detour: a lower bound on a bandit problem", "weight": 1.0} -->

To control the right-hand side of (5.97), we take a brief detour to establish a lower bound in a closely related bandit setting. The formulation is the following.

<!-- chunk {"id": "body-0628", "role": "body", "section": "\\\\nowfnt@font@paragraphA detour: a lower bound on a bandit problem", "weight": 1.0} -->

Consider a collection $\mathcal{C}_{\mathsf{bandit}}$ consisting of $A$ bandit instances, where each instance has $A$ arms.

<!-- chunk {"id": "body-0629", "role": "body", "section": "\\\\nowfnt@font@paragraphA detour: a lower bound on a bandit problem", "weight": 1.0} -->

For $i\in[A]$, let $\mathcal{B}_{i}$ denote the bandit instance whose unique optimal arm is $a^{\star}_{\mathcal{B}_{i}}=i$. The mean reward of arm $a$ in $\mathcal{B}_{i}$ is given by where $q_{i}(\cdot)$ is defined in (5.94). More concretely, pulling arm $a$ in round $t$ in the bandit instance $\mathcal{B}_{i}$ yields an independent Bernoulli reward as In what follows, let $\mathbb{P}_{\mathcal{B}_{i}}$ denote the probability distribution under the bandit instance $\mathcal{B}_{i}$. As before, the learner interacts with the bandit instance in a sequential manner; at each round $t$, the learner selects an arm based only on the observations collected prior to round $t$.

<!-- chunk {"id": "body-0630", "role": "body", "section": "\\\\nowfnt@font@paragraphA detour: a lower bound on a bandit problem", "weight": 1.0} -->

We now apply the lower bound in Lemma 2.11 to develop a round-wise lower bound for this collection of bandit instances. The proof is deferred to Section 5.10.2.

<!-- chunk {"id": "body-0631", "role": "body", "section": "Remark 5.12", "weight": 1.0} -->

The proof argument used to establish Lemma 5.21 can also be adapted to establish the minimax optimality of the UCB algorithm for the Gaussian stochastic bandit setting in Section 5.2, with the Bernoulli KL divergence replaced by its Gaussian counterpart.

<!-- chunk {"id": "body-0632", "role": "body", "section": "\\\\nowfnt@font@paragraphRegret analysis", "weight": 1.0} -->

We now return to the two-state MDP construction and leverage the preceding bandit lower bound in Lemma 5.21. The key observation is that the information available for identifying the optimal action in the MDP has precisely the bandit structure studied above: under $\mathcal{M}$, whenever the learner takes action $a$ at state $1$, the resulting transition corresponds to a Bernoulli observation with mean $1-q_{a_{h}^{\star,\mathcal{M}}}(a)$, matching the reward distribution obtained by pulling arm $a$ in $\mathcal{B}_{i}$ if $a_{h}^{\star,\mathcal{M}}=i$. Hence, when choosing an action at any given step and episode, the learner faces the same statistical problem of identifying the unknown optimal action from sequential bandit feedback. Lemma 5.21 can therefore be used to lower bound the probability of selecting a suboptimal action in the MDP.

<!-- chunk {"id": "body-0633", "role": "body", "section": "\\\\nowfnt@font@paragraphRegret analysis", "weight": 1.0} -->

Before proceeding, we first introduce, for convenience of analysis, an auxiliary action variable in order to distinguish the action selected by the policy in state $1$ from the action actually executed along the realized trajectory. For every episode $k\in[K]$ and step $h\in[H]$, let conditional on what happens before episode $k$, regardless of whether the realized state $s_{h}^{k}$ equals $1$. Thus, $\widetilde{a}_{h}^{k}$ is an auxiliary action used only in the analysis. By construction, Conditional on the optimal actions at steps other than $h$, reaching state $1$ at step $h$ is independent of $a_{h}^{\star,\mathcal{M}}$, and the trajectory following the step-$h$ transition provides no further information about it. Treating episodes that do not reach state $1$ as dummy bandit rounds, the learner can therefore be viewed as a bandit algorithm run for $k-1$ rounds before episode $k$.

<!-- chunk {"id": "body-0634", "role": "body", "section": "\\\\nowfnt@font@paragraphRegret analysis", "weight": 1.0} -->

Now consider any online learning algorithm $\widehat{\pi}$. In view of (5.97) and (5.99), one has for every $\mathcal{M}\in\mathcal{C}_{\mathsf{mdp}}^{\mathsf{sub}}$. It follows that Next, we seek to lower bound (5.101). For each $h\in[H]$, write Fix any $\bm{i}_{-h}\in[A]^{H-1}$. Conditional on $\bm{i}_{-h}$, the preceding construction induces a valid bandit algorithm for identifying $i_{h}$ from at most $k-1$ informative observations. Therefore, applying Lemma 5.21 with $t=k-1$ gives provided that $k-1\leq\frac{AH^{3}}{18\varepsilon_{0}^{2}}$.

<!-- chunk {"id": "body-0635", "role": "body", "section": "\\\\nowfnt@font@paragraphRegret analysis", "weight": 1.0} -->

Averaging (5.102) over $\bm{i}_{-h}\in[A]^{H-1}$ and then taking the infimum over $\widehat{\pi}$ yields Substituting (5.103) into (5.101) reveals that: if $K-1\leq\frac{AH^{3}}{18\varepsilon_{0}^{2}}$, then clearly satisfies $K-1\leq\frac{AH^{3}}{18\varepsilon_{0}^{2}}$ and $\varepsilon_{0}\leq H/2$. Substituting this choice into (5.104), we arrive at This taken together with the choice of $\rho$ (cf. (5.93)) establishes the advertised lower bound (5.89) for the case with $S=2$.

<!-- chunk {"id": "body-0636", "role": "body", "section": "\\\\nowfnt@font@subsection5.6.2 Analysis: lower bound for general $S$ (proof of Theorem 5.19)", "weight": 1.0} -->

We now demonstrate how the regret lower bound established in Section 5.6.1 for $S=2$ can be lifted to general $S\geq 2$. The key idea is to embed $S/2$ independent copies of the two-state hard instances into a single MDP. Since each episode starts in exactly one of these copies, the $K$ trajectories are effectively distributed across $S/2$ independent learning problems, allowing us to apply the two-state lower bound separately to each sub-MDP. Throughout the proof, we assume, for simplicity, that $S$ is even.

<!-- chunk {"id": "body-0637", "role": "body", "section": "\\\\nowfnt@font@paragraphConstruction of the MDPs and notation", "weight": 1.0} -->

We begin by constructing a family $\mathcal{C}_{\mathsf{mdp}}$ of MDPs.

<!-- chunk {"id": "body-0638", "role": "body", "section": "\\\\nowfnt@font@paragraphConstruction of the MDPs and notation", "weight": 1.0} -->

Each MDP $\mathcal{M}$ in this family is composed of $S/2$ disjoint sub-MDPs, each containing 2 states.

<!-- chunk {"id": "body-0639", "role": "body", "section": "\\\\nowfnt@font@paragraphConstruction of the MDPs and notation", "weight": 1.0} -->

For each $1\leq j\leq S/2$, the $j$-th sub-MDP of $\mathcal{M}$, denoted by $\mathcal{M}^{\mathsf{sub},j}$, has state space $\{j,j+S/2\}$ and is a relabeled copy of an MDP in $\mathcal{C}_{\mathsf{mdp}}^{\mathsf{sub}}$ introduced in Section 5.6.1, with states $1$ and $0$ therein corresponding to $j$ and $j+S/2$, respectively.

<!-- chunk {"id": "body-0640", "role": "body", "section": "\\\\nowfnt@font@paragraphConstruction of the MDPs and notation", "weight": 1.0} -->

More precisely, we define $\mathcal{C}_{\mathsf{mdp}}$ to consist of all MDPs obtained by choosing each of the $S/2$ sub-MDPs independently from $\mathcal{C}_{\mathsf{mdp}}^{\mathsf{sub}}$. Equivalently, up to the state relabeling described above, Thus, each $\mathcal{M}\in\mathcal{C}_{\mathsf{mdp}}$ can be identified with a tuple The initial state distribution $\rho\in\Delta({\mathcal{S}})$ is taken to be

<!-- chunk {"id": "body-0641", "role": "body", "section": "\\\\nowfnt@font@paragraphDecomposition across the sub-MDPs", "weight": 1.0} -->

Thus, $J_{k}$ identifies the sub-MDP visited in episode $k$, and $K_{j}$ is the number of episodes assigned to the $j$-th sub-MDP. Since the initial states are drawn independently from $\rho$, the random vector $\bm{J}$ is independent of the identities of all sub-MDPs.

<!-- chunk {"id": "body-0642", "role": "body", "section": "\\\\nowfnt@font@paragraphDecomposition across the sub-MDPs", "weight": 1.0} -->

We now place the uniform product prior on $\mathcal{C}_{\mathsf{mdp}}$; namely, the sub-MDPs $\{\mathcal{M}^{\mathsf{sub},j}\}_{1\leq j\leq S/2}$ are drawn independently and uniformly from $\mathcal{C}_{\mathsf{mdp}}^{\mathsf{sub}}$. Fix an initial-state sequence $\bm{J}$ and a component $j$. Under this product prior, the behavior of $\widehat{\pi}$ during the $K_{j}$ episodes assigned to component $j$ induces a valid randomized $K_{j}$-episode algorithm for the two-state problem. Indeed, the interactions with all other components can be incorporated into the internal randomization of this induced algorithm: their identities are drawn independently from the product prior, and their trajectories can be simulated between successive visits to component $j$.

<!-- chunk {"id": "body-0643", "role": "body", "section": "\\\\nowfnt@font@paragraphDecomposition across the sub-MDPs", "weight": 1.0} -->

Although these simulated interactions may depend on the observations previously collected from component $j$, they contain no additional information about the identity of $\mathcal{M}^{\mathsf{sub},j}$.

<!-- chunk {"id": "body-0644", "role": "body", "section": "\\\\nowfnt@font@paragraphDecomposition across the sub-MDPs", "weight": 1.0} -->

Consequently, the two-state lower bound (5.106) applies conditionally on $\bm{J}$. In particular, for every $j\in[S/2]$, Moreover, since $J_{k}\sim\rho$ independently of the policy $\pi^{k}$ selected before episode $k$, for every $\mathcal{M}\in\mathcal{C}_{\mathsf{mdp}}$ one has Summing (5.110 ‣ \nowfnt@font@section5.6 Minimax lower bounds ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) over the components and averaging over $\bm{J}$ yield In what follows, we look at two cases separately.

<!-- chunk {"id": "body-0645", "role": "body", "section": "\\\\nowfnt@font@paragraphCase 1: $K\\geq S/2$", "weight": 1.0} -->

We begin with the regime $K\geq S/2$. Continue the bound (5.112 ‣ \nowfnt@font@section5.6 Minimax lower bounds ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) to derive Since $K_{j}\sim\mathsf{Binomial}(K,2/S)$, Lemma 2.7 tells us that: if $\varepsilon_{0}^{2}\leq\frac{SAH^{3}}{1800K}$, then where the second line relies on the basic property Substitution into (5.113 ‣ \nowfnt@font@section5.6 Minimax lower bounds ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) shows that: if $\varepsilon_{0}^{2}\leq\frac{SAH^{3}}{1800K}$ and $\varepsilon_{0}\leq H/2$, then

<!-- chunk {"id": "body-0646", "role": "body", "section": "\\\\nowfnt@font@paragraphCase 2: $K<S/2$", "weight": 1.0} -->

We now turn to the regime $K<S/2$, where it suffices to focus on states that are visited exactly once.

<!-- chunk {"id": "body-0647", "role": "body", "section": "\\\\nowfnt@font@paragraphCase 2: $K<S/2$", "weight": 1.0} -->

To begin, observe that if $\varepsilon_{0}\leq H/2$, then provided that $A\geq 3$ and $H\geq 2$. Hence, every $j$ obeying $K_{j}=1$ satisfies $\frac{AH^{3}}{18\varepsilon_{0}^{2}}>K_{j}$. Taking this collectively with (5.112 ‣ \nowfnt@font@section5.6 Minimax lower bounds ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), we see that Recognizing that $K_{j}\sim\mathsf{Binomial}(K,2/S)$, one can deduce that where the last inequality follows from $K<S/2$. Consequently, we arrive at

<!-- chunk {"id": "body-0648", "role": "body", "section": "\\\\nowfnt@font@paragraphPutting all this together", "weight": 1.0} -->

in the above bounds (for both Case 1 and Case 2) to conclude that

<!-- chunk {"id": "body-0649", "role": "body", "section": "\\\\nowfnt@font@subsection5.7.1 Proof of Lemma 5.5. ‣ \\nowfnt@font@paragraphStep 1: justifying optimism. ‣ \\nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \\nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

We begin by introducing a scalar-valued function $f$, which facilitates the subsequent analysis: defined for any probability vector $p=[p_{s}]_{1\leq s\leq S}\in\Delta^{S}$, any nonnegative vector $v=[v_{s}]_{1\leq s\leq S}\in\mathbb{R}^{S}$ obeying $\|v\|_{\infty}\leq H$, and any positive integer $n$. A key property of this function, which we rely on in this proof, is its monotonicity with respect to $v$, namely, The proof of this property is postponed to the end of this subsection.

<!-- chunk {"id": "body-0650", "role": "body", "section": "\\\\nowfnt@font@subsection5.7.1 Proof of Lemma 5.5. ‣ \\nowfnt@font@paragraphStep 1: justifying optimism. ‣ \\nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \\nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

We now present the proof of Lemma 5.5. ‣ \nowfnt@font@paragraphStep 1: justifying optimism. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") using the property (5.117). Consider any tuple $(h,k,s,a)$, and we divide into two cases.

<!-- chunk {"id": "body-0651", "role": "body", "section": "\\\\nowfnt@font@paragraphCase 1: $N_{h}^{k}(s,a)\\leq 2$", "weight": 1.0} -->

In this situation, the update rule (5.18) in conjunction with the bonus (5.20) yields the following trivial bounds: provided that the constant $c_{2}$ in (5.20) exceeds $c_{2}\geq 2$.

<!-- chunk {"id": "body-0652", "role": "body", "section": "\\\\nowfnt@font@paragraphCase 2: $N_{h}^{k}(s,a)>2$", "weight": 1.0} -->

Suppose now, by way of induction, that $Q_{h+1}^{k}\geq Q_{h+1}^{\star}$, which necessarily implies that $V_{h+1}^{k}\geq V_{h+1}^{\star}$. If $Q_{h}^{k}(s,a)=H$, then $Q_{h}^{k}(s,a)\geq Q_{h}^{\star}(s,a)$ holds trivially. Therefore, it suffices to restrict attention to those state-action pairs obeying $Q_{h}^{k}(s,a)<H$ in the sequel.

<!-- chunk {"id": "body-0653", "role": "body", "section": "\\\\nowfnt@font@paragraphCase 2: $N_{h}^{k}(s,a)>2$", "weight": 1.0} -->

In view of the update rule (5.18) and the bonus (5.20), when $Q_{h}^{k}(s,a)<H$, we have as long as $c_{2}\geq c_{1}^{2}$, where the last inequality results from the claim (5.117) and the property $V_{h+1}^{k}\geq V_{h+1}^{\star}$. Moreover, applying the empirical Bernstein inequality in Lemma 2.6. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") yields This in turn implies that, with probability exceeding $1-2\delta^{\prime}$, where the last line holds as long as $c_{1}\geq 4$. Substitution into (5.118>2.

<!-- chunk {"id": "body-0654", "role": "body", "section": "\\\\nowfnt@font@paragraphCase 2: $N_{h}^{k}(s,a)>2$", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.7.1 Proof of Lemma 5.5 ‣ \nowfnt@font@section5.7 Appendix A: proof of auxiliary lemmas in Section 5.3.5 ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) then yields that, with probability at least $1-2\delta^{\prime}$, where the identity is due to the Bellman equation (2.40).

<!-- chunk {"id": "body-0655", "role": "body", "section": "\\\\nowfnt@font@paragraphCase 2: $N_{h}^{k}(s,a)>2$", "weight": 1.0} -->

To finish up, taking the union bound over all $(s,a,h,k)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]\times[K]$ concludes the proof.

<!-- chunk {"id": "body-0656", "role": "body", "section": "\\\\nowfnt@font@paragraphPutting all this together", "weight": 1.0} -->

With the above two cases in place, one can invoke standard induction arguments to deduce that: with probability at least $1-4SAHK\delta^{\prime}$, one has $Q_{h}^{k}(s,a)\geq Q_{h}^{\star}(s,a)$ and $V_{h}^{k}=\max_{a}Q_{h}^{k}(s,a)\geq\max_{a}Q_{h}^{\star}(s,a)=V_{h}^{\star}(s)$ for every $(s,a,h,k)$, thus completing the proof.

<!-- chunk {"id": "body-0657", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the quantity $W_{1}$", "weight": 1.0} -->

We begin by applying Bernstein's inequality (cf. Lemma 2.5. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) in conjunction with a union bound over all tuples $(s,a,h,k)\in\mathcal{S}\times\mathcal{A}\times[H]\times[K]$. More specifically, since $\|V_{h+1}^{\star}\|_{\infty}\leq H$, it holds with probability at least $1-4SAHK\delta^{\prime}$ that simultaneously for all $(s,a,h,k)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]\times[K]$.

<!-- chunk {"id": "body-0658", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the quantity $W_{1}$", "weight": 1.0} -->

Using this relation to bound each summand in $W_{1}$, we obtain with probability greater than $1-4SAHK\delta^{\prime}$, where the second line invokes the Cauchy-Schwarz inequality, and the last inequality makes use of Lemma 5.3 and the definition (5.35c) of $T_{6}^{\mathsf{opt}}$.

<!-- chunk {"id": "body-0659", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the quantity $W_{1}$", "weight": 1.0} -->

To finish up, note that for any two random variables $X$ and $Y$, This combined with the property $V_{h+1}^{k}\geq V_{h+1}^{\star}\geq V_{h+1}^{\pi^{k}}$ (see Lemma 5.5. ‣ \nowfnt@font@paragraphStep 1: justifying optimism. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) gives rise to which taken collectively with the definition (5.35) results in This together with (5.121) and the definition of $\iota_{\mathrm{b}}$ (cf. (5.30)) establishes the claimed bound

<!-- chunk {"id": "body-0660", "role": "body", "section": "Remark 5.13", "weight": 1.0} -->

Repeating the above arguments for (5.122) also yields which will prove useful in the subsequent analysis.

<!-- chunk {"id": "body-0661", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the quantity $W_{2}$", "weight": 1.0} -->

We now turn our attention to the term $W_{2}$ in (5.36. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")). Setting for notational convenience and denoting by $v(s)$ the $s$-th entry of a vector $v$, we derive where (i) follows since $\sum_{s^{\prime}}\widehat{P}_{s,a,h}^{k}(s^{\prime})=\sum_{s^{\prime}}P_{s,a,h}(s^{\prime})=1$. The Bernstein inequality (cf. Lemma 2.5.

<!-- chunk {"id": "body-0662", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the quantity $W_{2}$", "weight": 1.0} -->

‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) combined with the union bound tells us that, with probability greater than $1-4S^{2}AHK\delta^{\prime}$, holds simultaneously for all $(s,a,s^{\prime},h,k)\in{\mathcal{S}}\times{\mathcal{A}}\times{\mathcal{S}}\times[H]\times[K]$, where the last inequality uses the fact that $\mathsf{Var}_{P_{s,a,h}}(e_{s^{\prime}})=P_{s,a,h}(s^{\prime})(1-P_{s,a,h}(s^{\prime}))\leq P_{s,a,h}(s^{\prime})$.

<!-- chunk {"id": "body-0663", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the quantity $W_{2}$", "weight": 1.0} -->

Substitution into (5.124) then leads to where (ii) follows from the Cauchy-Schwarz inequality, and (iii) results from the definition of $\mathsf{Var}_{P_{s,a,h}}(V)$ and the fact that $\Delta_{h+1}^{k}(s)\in[0,H]$ for all $s\in{\mathcal{S}}$ (since both $V_{h+1}^{k}(s)$ and $V_{h+1}^{\star}(s)$ lie in $[0,H]$). Repeating similar arguments as in (5.121), we arrive at with probability at least $1-4S^{2}AHK\delta^{\prime}$, where we recall the definition of $T_{6}^{\mathsf{diff}}$ in (5.35e).

<!-- chunk {"id": "body-0664", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the quantity $W_{2}$", "weight": 1.0} -->

Here, the last line follows since, according to the property $V_{h+1}^{k}\geq V_{h+1}^{\star}\geq V_{h+1}^{\pi^{k}}$ (see Lemma 5.5. ‣ \nowfnt@font@paragraphStep 1: justifying optimism. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")),

<!-- chunk {"id": "body-0665", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the quantity $W_{3}$", "weight": 1.0} -->

Akin to the decomposition (5.36. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), we split $W_{3}$ into two components: The resulting quantities $W_{4}$ and $W_{5}$ can then be controlled using arguments analogous to those employed for $W_{1}$ and $W_{2}$, respectively. Additionally, it is helpful to record the following basic variance bound, quoted from Chen et al..

<!-- chunk {"id": "body-0666", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{2}$", "weight": 1.0} -->

We begin by analyzing $T_{2}$ (cf. (5.34)). Recalling the definition of the bonus term (5.20), we have Applying the Cauchy-Schwarz inequality to the first sum in (5.129) yields where the second relation uses the definition (5.35a) of $T_{5}$, the penultimate line invokes the visitation count property (5.26), and the last line holds as long as $\iota_{\mathrm{b}}\geq 8\max\{c_{1}^{2},c_{2}\}(\log_{2}K)\log\frac{1}{\delta^{\prime}}$.

<!-- chunk {"id": "body-0667", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{3}$", "weight": 1.0} -->

Next, we bound the term $T_{3}$ defined in (5.34). Recall that, by definition, the value function estimate $V_{h+1}^{k}$ is computed prior to the start of episode $k$. Consequently, conditional on the state-action pair $(s_{h}^{k},a_{h}^{k})$ and the history up to the beginning of episode $k$, the next-state indicator vector $e_{s_{h+1}^{k}}$ is statistically independent of $V_{h+1}^{k}$ and has conditional mean $P_{s_{h}^{k},a_{h}^{k},h}$.

<!-- chunk {"id": "body-0668", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{3}$", "weight": 1.0} -->

Furthermore, since all entries of $V_{h+1}^{k}$ lie within $[0,H]$, one has the deterministic bound: Additionally, it is easily seen that $T_{6}^{\textsf{ucb}}$ (cf. (5.35b)) obeys the trivial upper bound Therefore, using the definition of $T_{6}^{\textsf{ucb}}$ in (5.35b) and its trivial upper bound (5.130), one can invoke the Freedman inequality (see Lemma 2.9.

<!-- chunk {"id": "body-0669", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{3}$", "weight": 1.0} -->

‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") with $K_{0}=\log_{2}(KH)$) to show that, with probability at least $1-2\delta^{\prime}\log_{2}(KH)$, where the second line uses the elementary inequality $\sqrt{\max\{a,b\}}\leq\sqrt{a}+\sqrt{b}$, and the last inequality arises from (5.123).

<!-- chunk {"id": "body-0670", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{4}$", "weight": 1.0} -->

We now turn attention to the term $T_{4}$, i.e., Note that conditional on $\pi^{k}$, $E_{k}$ is a zero-mean random variable bounded in magnitude by $H$. An application of the Azuma-Hoeffding inequality (cf. Lemma 2.8. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) guarantees that, with probability exceeding $1-2\delta^{\prime}$,

<!-- chunk {"id": "body-0671", "role": "body", "section": "\\\\nowfnt@font@subsection5.7.4 Proof of Lemma 5.9. ‣ \\nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \\nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

To facilitate the analysis, we introduce the following auxiliary quantity: Since this quantity will appear in the upper bounds on several other terms, we begin by deriving an upper bound for $T_{8}$.

<!-- chunk {"id": "body-0672", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{8}$", "weight": 1.0} -->

According to Lemma 5.22, $\mathsf{Var}(X^{2})\leq 4H^{2}\mathsf{Var}(X)$ holds for any random variable $X$ with support on $[-H,H]$. This implies that Therefore, invoking Freedman's inequality (see Lemma 2.9.

<!-- chunk {"id": "body-0673", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{8}$", "weight": 1.0} -->

‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") with $K_{0}=\log_{2}(KH)$) together with the trivial bound $\mathsf{Var}_{P_{s_{h}^{k},a_{h}^{k},h}}\big(\big(V_{h+1}^{k}\big)^{2}\big)\leq H^{4}$ reveals that, with probability at least $1-2\delta^{\prime}\log_{2}(KH)$, where the second line is valid since $\sqrt{\max\{a,b\}}\leq\sqrt{a}+\sqrt{b}$, the penultimate line follows from (5.133), and the last identity uses the definition (5.35b) of $T_{6}^{\textsf{ucb}}$.

<!-- chunk {"id": "body-0674", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{5}$ (cf. (5.35a))", "weight": 1.0} -->

Regarding the term $T_{5}$, expanding the variance terms gives where $W_{3}$ and $T_{8}$ are defined in (5.37. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and (5.132), respectively. Here, in the last line we reindex the first sum (by replacing $h+1$ with $h$) and make use of the fact that $V_{H+1}^{k}=0$.

<!-- chunk {"id": "body-0675", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{5}$ (cf. (5.35a))", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.7.4 Proof of Lemma 5.9 ‣ \nowfnt@font@section5.7 Appendix A: proof of auxiliary lemmas in Section 5.3.5 ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) yields where the second line is a direct consequence of the update rule (5.18), and the last line uses the definition (5.39a. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) of $T_{2}$ combined with the assumption that $r_{h}(s,a)\leq 1$. Taking this collectively with (5.135) establishes the claimed bound (5.42a.

<!-- chunk {"id": "body-0676", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{5}$ (cf. (5.35a))", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")).

<!-- chunk {"id": "body-0677", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{6}^{\\mathsf{low}}$ (cf. (5.35d))", "weight": 1.0} -->

Let $\mathcal{F}_{k}$ denote the $\sigma$-field generated by all events prior to episode $k$, and define It then follows directly from Lemma 5.4 that Moreover, since $\|V_{h+1}^{\pi}\|_{\infty}\leq H$ for every policy $\pi$, we trivially have $U_{k}\leq H^{3}$. Applying the Azuma--Hoeffding inequality (Lemma 2.8. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) therefore yields that, with probability at least $1-2\delta^{\prime}$,

<!-- chunk {"id": "body-0678", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{6}^{\\mathsf{diff}}$ (cf. (5.35e))", "weight": 1.0} -->

Given that $H\geq V_{h+1}^{k}(s)\geq V_{h+1}^{\star}(s)\geq V_{h+1}^{\pi^{k}}(s)\geq 0$ for all $s\in{\mathcal{S}}$ (see Lemma 5.5. ‣ \nowfnt@font@paragraphStep 1: justifying optimism. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), we can derive leaving us with two terms to control.

<!-- chunk {"id": "body-0679", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{6}^{\\mathsf{diff}}$ (cf. (5.35e))", "weight": 1.0} -->

The first term $J_{1}$ in (5.137). ‣ \nowfnt@font@subsection5.7.4 Proof of Lemma 5.9 ‣ \nowfnt@font@section5.7 Appendix A: proof of auxiliary lemmas in Section 5.3.5 ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) can be controlled using the same argument as for $T_{8}$. Repeating the arguments in (5.134) tells us that, with probability at least $1-2\delta^{\prime}\log_{2}(KH)$, where the penultimate inequality applies the AM-GM inequality.

<!-- chunk {"id": "body-0680", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding the term $T_{6}^{\\mathsf{diff}}$ (cf. (5.35e))", "weight": 1.0} -->

When it comes to the second term $J_{2}$ in (5.137). ‣ \nowfnt@font@subsection5.7.4 Proof of Lemma 5.9 ‣ \nowfnt@font@section5.7 Appendix A: proof of auxiliary lemmas in Section 5.3.5 ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), it follows from (5.41) that, with probability at least $1-9S^{2}AH^{2}K\delta^{\prime}$, The above two bounds taken collectively demonstrate that thus implying that, with probability at least $1-10S^{2}AH^{2}K\delta^{\prime}$,

<!-- chunk {"id": "body-0681", "role": "body", "section": "\\\\nowfnt@font@paragraphEstablishing the bounds (5.43. ‣ \\nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \\nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\"))", "weight": 1.0} -->

Under the condition (5.31), it follows from (5.42b. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) that Moreover, combining (5.42a. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) with Lemma 5.7.

<!-- chunk {"id": "body-0682", "role": "body", "section": "\\\\nowfnt@font@paragraphEstablishing the bounds (5.43. ‣ \\nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \\nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\"))", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") and (5.123) (an inequality in the proof of Lemma 5.7. ‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") in Section 5.7.2) leads to Here, (i) follows from (5.43a.

<!-- chunk {"id": "body-0683", "role": "body", "section": "\\\\nowfnt@font@paragraphEstablishing the bounds (5.43. ‣ \\nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \\nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\"))", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), (ii) invokes Lemma 5.8.

<!-- chunk {"id": "body-0684", "role": "body", "section": "\\\\nowfnt@font@paragraphEstablishing the bounds (5.43. ‣ \\nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \\nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\"))", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.3.5 Analysis: proof of Theorem 5.2 ‣ \nowfnt@font@section5.3 A model-based online RL algorithm: UCB-VI ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") and the AM-GM inequality $\frac{1}{4}\sqrt{2SAH^{5}K\iota_{\mathrm{b}}}\leq KH^{2}+\frac{1}{4}SAH^{3}\iota_{\mathrm{b}}$, while (iii) applies the AM-GM inequality $\sqrt{SAH^{3}T_{5}\iota_{\mathrm{b}}}\leq\frac{1}{2}T_{5}+\frac{1}{2}SAH^{3}\iota_{\mathrm{b}}$.

<!-- chunk {"id": "body-0685", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.1 Proof of Lemma 5.11}. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

Recalling the set $\mathcal{C}$ defined in (5.54}. ‣ \nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), it suffices to establish (5.55}. ‣ \nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")).

<!-- chunk {"id": "body-0686", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.1 Proof of Lemma 5.11}. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

To this end, set We begin by introducing the following collections of "distinct" profiles: In words, $\mathcal{C}^{\mathsf{distinct}}(l)$ consists of all non-decreasing paths of length $l$ in $\{0,1,\ldots,M\}^{N}$ whose points are all distinct, while $\mathcal{C}^{\mathsf{distinct}}$ collects all such paths of arbitrary length.

<!-- chunk {"id": "body-0687", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.1 Proof of Lemma 5.11}. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

For each $\mathcal{I}^{\mathsf{distinct}}\in\mathcal{C}^{\mathsf{distinct}}$, consider its inverse image Since $\mathcal{I}^{\mathsf{distinct}}$ is a non-decreasing path with distinct points in $\{0,1,\ldots,M\}^{N}$, its length is at most $MN+1$; indeed, along such a path, the sum of the $N$ coordinates strictly increases at every step and ranges from $0$ to at most $MN$. Consequently, the cardinality of $\mathcal{B}(\mathcal{I}^{\mathsf{distinct}})$ is bounded by the number of nonnegative integer solutions to Elementary combinatorial arguments then reveal that for each $\mathcal{I}^{\mathsf{distinct}}$, provided that $K\geq MN=SAH\log_{2}K$.

<!-- chunk {"id": "body-0688", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.1 Proof of Lemma 5.11}. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

Summing over all $\mathcal{I}^{\mathsf{distinct}}\in\mathcal{C}^{\mathsf{distinct}}$ gives It remains to bound $|\mathcal{C}^{\mathsf{distinct}}|$. To do so, let us first look at the set $\mathcal{C}^{\mathsf{distinct}}(MN+1)$, as each path in $\mathcal{C}^{\mathsf{distinct}}$ cannot have length more than $MN+1$.

<!-- chunk {"id": "body-0689", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.1 Proof of Lemma 5.11}. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

In other words, each $\mathcal{I}^{\mathsf{distinct}}\in\mathcal{C}^{\mathsf{distinct}}(MN+1)$ can be viewed as an $MN$-step path from $[0,0,\ldots,0]^{\top}$ to $[M,M,\ldots,M]^{\top}$, with each step incrementing one of the $N$ coordinates. Since there are at most $N$ choices at each step, Finally, every path $\mathcal{I}^{\mathsf{distinct}}\in\mathcal{C}^{\mathsf{distinct}}$ can be extended to some maximal path $\widetilde{\mathcal{I}}^{\mathsf{distinct}}\in\mathcal{C}^{\mathsf{distinct}}(MN+1)$. For each such maximal path, there are at most $2^{MN+1}$ ways to select a subsequence of its points.

<!-- chunk {"id": "body-0690", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.1 Proof of Lemma 5.11}. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

It thus follows that which taken collectively with (5.140) establishes the advertised result

<!-- chunk {"id": "body-0691", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.2 Proof of Lemma 5.13. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

We begin by fixing a total profile $\mathcal{I}\in\mathcal{C}$, an integer $l$ satisfying $2\leq l\leq\log_{2}K+1$, and a feasible sequence $\{X_{h,s,a}\}$. Recall that $\widehat{P}_{s,a,h}^{(l)}$ is constructed from the $l$-th batch of data, which consists of $2^{l-2}$ independent samples from $\mathcal{D}^{\mathsf{expand}}$ (see Definition 5.1. ‣ \nowfnt@font@paragraphPreparation: an expanded set of samples from a generative model.

<!-- chunk {"id": "body-0692", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.2 Proof of Lemma 5.13. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

‣ \nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")); each $X_{h+1,s,a}$ is a deterministic mapping of $\mathcal{I}$ and the empirical transition models associated with steps $h^{\prime}\in[h+1,H]$.

<!-- chunk {"id": "body-0693", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.2 Proof of Lemma 5.13. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

Consequently, for each $(s,a,h)$, the inner product $\big\langle\widehat{P}_{s,a,h}^{(l)}-P_{s,a,h},X_{h+1,s,a}\big\rangle$ can be expressed as the sum of $2^{l-2}$ centered random variables, each bounded in magnitude by $H/2^{l-2}$.

<!-- chunk {"id": "body-0694", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.2 Proof of Lemma 5.13. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

Thus, in the sum of interest $\sum_{s,a,h}\big\langle\widehat{P}_{s,a,h}^{(l)}-P_{s,a,h},X_{h+1,s,a}\big\rangle$, by ordering these random variables backward in $h$ (from $H$ to $1$), and arbitrarily over $(s,a)$ and the samples within each batch, we obtain a martingale difference sequence with total conditional variance Additionally, since $\|X_{h+1,s,a}\|_{\infty}\leq H$, we have the crude upper bound We can therefore apply Lemma 2.9. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") with $K_{0}=\log_{2}(SAHK)$.

<!-- chunk {"id": "body-0695", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.2 Proof of Lemma 5.13. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

Using $2^{l-2}\leq K/2$ together with the elementary inequality $\sqrt{\max\{a,b\}}\leq\sqrt{a}+\sqrt{b}$, we obtain, with probability at least $1-\delta^{\prime}$, We next make this bound uniform over all admissible choices. For any profile $\mathcal{I}$, Assumption 5.1. ‣ \nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") ensures that each $X_{h,s,a}$ has at most $K+1$ possible choices.

<!-- chunk {"id": "body-0696", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.2 Proof of Lemma 5.13. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

Hence, the number of feasible sequences $\{X_{h,s,a}\}_{(s,a,h)\in\mathcal{S}\times\mathcal{A}\times[H]}$ is at most $(K+1)^{SAH}\leq(2K)^{SAH}$. Moreover, Lemma 5.11}. ‣ \nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") ensures that the number of admissible total profiles $\mathcal{I}$ is at most $(4SAHK)^{2SAH\log_{2}K}$.

<!-- chunk {"id": "body-0697", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.2 Proof of Lemma 5.13. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

Taking a union bound over all profiles, all feasible sequences, and all $2\leq l\leq\log_{2}K+1$, and replacing $\delta^{\prime}$ in (5.141) by we conclude that, with probability at least $1-\delta^{\prime}$, holds simultaneously for all $\mathcal{I}\in\mathcal{C}$, all $2\leq l\leq\log_{2}K+1$, and all feasible sequences $\{X_{h,s,a}\}_{(s,a,h)\in\mathcal{S}\times\mathcal{A}\times[H]}$. Here, we recall the definition of $\iota_{\mathrm{b}}$ in (5.49), and in the second line above we set It remains to establish the corresponding bound for the positive parts. To this end, recall that $0\in\mathcal{X}_{h+1,\mathcal{I}}$.

<!-- chunk {"id": "body-0698", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.2 Proof of Lemma 5.13. ‣ \\nowfnt@font@subsection5.4.4 Analysis: proof of Theorem 5.10 ‣ \\nowfnt@font@section5.4 An improved model-based online RL algorithm: MVP ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

Given any feasible sequence $\{X_{h,s,a}\}$, define another feasible sequence $\{\widetilde{X}_{h+1,s,a}\}$ by Since (5.142) holds uniformly over all feasible sequences, it applies in particular to $\{\widetilde{X}_{h+1,s,a}\}$. This yields the desired positive-part bound and completes the proof.

<!-- chunk {"id": "body-0699", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.3 Proof of Lemma 5.14", "weight": 1.0} -->

We begin with the following claim, whose proof is deferred to the end of this subsection.

<!-- chunk {"id": "body-0700", "role": "body", "section": "Claim 5.1", "weight": 1.0} -->

With probability exceeding $1-\delta^{\prime}$, holds simultaneously for all $l=1,\ldots,\log_{2}K$ and all $j=1,\ldots,2^{l-1}$. Here, we recall that $k_{l,j,s,a,h}$ denotes the episode index corresponding to the $(2^{l-1}+j)$-th visit to $(s,a,h)$ during the online learning process.

<!-- chunk {"id": "body-0701", "role": "body", "section": "Claim 5.1", "weight": 1.0} -->

Assuming the validity of Claim 5.1 for the moment, we combine it with the decomposition (5.56) to obtain Here, (i) follows from the Cauchy-Schwarz inequality; and (ii) is valid due to our notational convention that $V_{h+1}^{k}=0$ ($\forall k>K$) and the identity This proves the desired bound on $\sum_{k,h}\big\langle\widehat{P}_{s_{h}^{k},a_{h}^{k},h}^{k}-P_{s_{h}^{k},a_{h}^{k},h},V_{h+1}^{k}\big\rangle$, provided that Claim 5.1 is valid.

<!-- chunk {"id": "body-0702", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.4 Proof of Lemma 5.15", "weight": 1.0} -->

The remaining issue is that the update rule (5.46) is expressed in terms of the empirical transition kernel $\widehat{P}^{k}$, whereas the preceding display still involves the true transition kernel $P$. To address this, we incorporate $\widehat{P}^{k}_{s_{h}^{k},a_{h}^{k},h}$ into the max operator to yield where the second inequality follows from the update rule (5.46) together with the definition of $W_{4}$ in (5.60d). Combining this inequality with the bound (5.135) on $T_{8}$ gives where the last line applied the AM-GM inequality. Rearranging terms and using the definition (5.49) of $\iota_{\mathrm{b}}$ yield, with probability exceeding $1-4SAHK\delta^{\prime}$,

<!-- chunk {"id": "body-0703", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.5 Solving the inequalities in (5.61)", "weight": 1.0} -->

We now solve the intertwined inequalities in (5.61). The strategy is to successively eliminate the auxiliary quantities $T_{6}^{\textsf{ucb}}$ and $T_{5}$, after which the remaining bounds follow immediately.

<!-- chunk {"id": "body-0704", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.5 Solving the inequalities in (5.61)", "weight": 1.0} -->

We first tackle $T_{6}^{\textsf{ucb}}$. Substituting (5.61a) into (5.61g) and invoking the AM-GM inequality give which together with a little algebra yields Next, we turn to $T_{5}$. It follows from (5.61f) and (5.61b) that where the second inequality arises from the AM-GM inequality, and the third inequality results from (5.148 ‣ \nowfnt@font@section5.8 Appendix B: proof of auxiliary lemmas in Section 5.4.4 ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")).

<!-- chunk {"id": "body-0705", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.5 Solving the inequalities in (5.61)", "weight": 1.0} -->

Combine terms to arrive at In addition, it is also seen from (5.61c) and the AM-GM inequality that which combined with (5.149 ‣ \nowfnt@font@section5.8 Appendix B: proof of auxiliary lemmas in Section 5.4.4 ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) reveals that Armed with inequality (5.151 ‣ \nowfnt@font@section5.8 Appendix B: proof of auxiliary lemmas in Section 5.4.4 ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), we can immediately combine it with (5.61c) and (5.148 ‣ \nowfnt@font@section5.8 Appendix B: proof of auxiliary lemmas in Section 5.4.4 ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) to yield Substitution into (5.61a) and (5.61d) then leads to Putting these two bounds collectively with (5.152 ‣

<!-- chunk {"id": "body-0706", "role": "body", "section": "\\\\nowfnt@font@subsection5.8.5 Solving the inequalities in (5.61)", "weight": 1.0} -->

\nowfnt@font@section5.8 Appendix B: proof of auxiliary lemmas in Section 5.4.4 ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and (5.61e), we reach provided that $K\geq SAH$.

<!-- chunk {"id": "body-0707", "role": "body", "section": "\\\\nowfnt@font@subsection5.9.1 Proof of Lemma 5.17", "weight": 1.0} -->

Let us first prove (5.69b). In view of the definitions (5.64) and (5.67a), for any $1\leq n\leq N$, This combined with the fact $\sum_{n=1}^{N}\eta_{n}^{N}=1$ (see (5.68)) implies that We next verify (5.69c). For any given $N\geq n\geq 1$, recall that It is easily seen that and hence the partial sum of $a_{N}$ telescopes (for any $L\geq n$): Recognizing that the last term $\frac{H+L+1}{H}a_{L+1}$ vanishes as $L\to\infty$, we arrive at It remains to establish property (5.69a). When $N=1$, this property holds trivially. Now suppose that $N\geq 2$.

<!-- chunk {"id": "body-0708", "role": "body", "section": "\\\\nowfnt@font@subsection5.9.1 Proof of Lemma 5.17", "weight": 1.0} -->

Making use of the basic relation $\eta_{n}^{N}=(1-\eta_{N})\eta_{n}^{N-1}$ for all $1\leq n\leq N-1$, we observe We prove the property by induction. Suppose for the moment that the property holds for $N-1$, i.e., Then it is readily seen from (5.161) that where the first inequality comes from (5.162). Similarly, where the last inequality follows since $H\geq 1$. This completes the induction and finishes the proof.

<!-- chunk {"id": "body-0709", "role": "body", "section": "\\\\nowfnt@font@subsection5.9.2 Proof of Lemma 5.18", "weight": 1.0} -->

Consider any given $(s,a,h)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]$. When $t=0$, the claim follows directly from $Q_{h}^{k}(s,a)=H$ (as no update has yet occurred), $0\leq Q_{h}^{\star}(s,a)\leq H$ and $\eta_{0}^{0}=1$ (cf. (5.67b)). Therefore, it suffices to focus on the case $t\geq 1$ in the remainder of this proof.

<!-- chunk {"id": "body-0710", "role": "body", "section": "\\\\nowfnt@font@subsection5.9.2 Proof of Lemma 5.18", "weight": 1.0} -->

As before, let $k_{i}$ denote the index of the episode in which $(s,a)$ is visited at step $h$ for the $i$-th time. As can be readily seen, the sequence forms a martingale difference sequence satisfying $|Z_{i}|\leq H$. Therefore, by applying the Azuma-Hoeffding inequality (cf. Lemma 2.8. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and a union bound over all $(s,a,h)$ and all visit counts $1\leq t\leq K$, we can show that, with probability at least $1-\delta$, holds simultaneously for all $(s,a,h,t)$, where $C_{1},C_{2}>0$ are some universal constants, and the last inequality is due to (5.69b).

<!-- chunk {"id": "body-0711", "role": "body", "section": "\\\\nowfnt@font@subsection5.9.2 Proof of Lemma 5.18", "weight": 1.0} -->

On the same event, if the constant $c_{\mathsf{b}}$ in (5.63) is chosen sufficiently large, then it follows from (5.69a) that Similar arguments combined with (5.69a) also give Therefore, we can readily establish (5.74) by combining (5.73), (5.166) and (5.167).

<!-- chunk {"id": "body-0712", "role": "body", "section": "\\\\nowfnt@font@subsection5.9.2 Proof of Lemma 5.18", "weight": 1.0} -->

Next, we prove the optimism property (5.75) by induction. The property holds trivially for the base case with $k=0$ due to the choice of initialization. Now, assume that (5.75) holds for all episodes up to $k$. In view of the recursion (5.73) and (5.166), one has It then follows that and the operation $V_{h}^{k}(s)=\min\{H,\max_{a}Q_{h}^{k}(s,a)\}$ preserves the inequality since $V_{h}^{\star}(s)\leq H$. This completes the induction and hence the proof.

<!-- chunk {"id": "body-0713", "role": "body", "section": "\\\\nowfnt@font@subsection5.10.1 Proof of Lemma 5.20", "weight": 1.0} -->

We begin by establishing several basic properties of the constructed MDPs, which will then be used to prove the desired lower bound.

<!-- chunk {"id": "body-0714", "role": "body", "section": "\\\\nowfnt@font@paragraphBasic properties of these MDPs", "weight": 1.0} -->

We now isolate several basic properties that hold for an arbitrary MDP $\mathcal{M}\in\mathcal{C}_{\mathsf{mdp}}^{\mathsf{sub}}$. For notational convenience, we suppress the dependence of quantities (e.g., $Q_{h}^{\pi}$, $V_{h}^{\pi}$, $d_{h}^{\pi}$, $a_{h}^{\star,\mathcal{M}}$, $P_{h}^{\mathcal{M}}$) on the underlying MDP $\mathcal{M}$, as long as it is clear from the context.

<!-- chunk {"id": "body-0715", "role": "body", "section": "\\\\nowfnt@font@paragraphBasic properties of these MDPs", "weight": 1.0} -->

Value functions and Q-functions. Given that state 0 is absorbing with zero rewards, one has According to the construction (5.92) and (5.94), we have which combined with (5.168d) immediately leads to Iterating this recursion and using $V_{H}^{\pi}=1$ (cf. (5.168b)) yield where we have used the elementary inequalities $1-x\leq\exp(-x)$ and $1-\exp(-x)\geq x/2$ for $0\leq x\leq 1$. Additionally, it also follows directly from (5.168d) that

<!-- chunk {"id": "body-0716", "role": "body", "section": "\\\\nowfnt@font@paragraphLower bounding the suboptimality gap", "weight": 1.0} -->

Now, we analyze the suboptimality gap associated with policy $\pi$. Towards this, we first use (5.168d) and (5.171) to demonstrate that where the last relation follows from (5.170), and the penultimate inequality holds true since, according to (5.92) and (5.94), Applying the above property (5.172) recursively, we arrive at where the last inequality holds since $(1-1/H)^{h}\geq(1-1/H)^{H}\geq 1/4$ if $H\geq 2$. Consequently, this lower bound hinges upon how often policy $\pi$ selects suboptimal actions at each step.

<!-- chunk {"id": "body-0717", "role": "body", "section": "\\\\nowfnt@font@subsection5.10.2 Proof of Lemma 5.21", "weight": 1.0} -->

For notational convenience, let $a_{t}$ denote the arm selected at round $t$ and let $R_{t}=R_{a_{t},t}$ denote the corresponding observed reward. Define to be the trajectory observed up to the end of round $t$, and let $\mathbb{P}_{\mathcal{B}_{i}}^{(t)}$ denote the distribution of $x_{t}$ under the bandit instance $\mathcal{B}_{i}$. We also denote the conditional reward distribution under $\mathcal{B}_{i}$ by Consider any online algorithm $\widehat{\pi}$ that generates a sequence of policies $\{\pi^{t}\}_{t\geq 1}$, where the action at round $t$ depends only on the past trajectory $x_{t-1}$. With a slight abuse of notation, we write for the action-selection distribution at round $t$.

<!-- chunk {"id": "body-0718", "role": "body", "section": "\\\\nowfnt@font@subsection5.10.2 Proof of Lemma 5.21", "weight": 1.0} -->

Here, $\pi^{t}(\cdot\mid\cdot)$ denotes the underlying algorithmic rule, while the realized action-selection distribution at round $t$ relies on the observed history $x_{t-1}$. Under the bandit instance $\mathcal{B}_{i}$, the distribution of the trajectory $x_{t}$ admits the following factorization: where $P_{i}(\cdot\,|\,a_{t})$ is defined in (5.173). This implies that meaning that the likelihood ratio decomposes into a product of per-round reward likelihood ratios. Consequently, the chain rule for KL divergence gives where the expectation is taken with respect to the randomness of $a_{\tau}$ under $\mathcal{B}_{1}$.

<!-- chunk {"id": "body-0719", "role": "body", "section": "\\\\nowfnt@font@subsection5.10.2 Proof of Lemma 5.21", "weight": 1.0} -->

Next, we bound each KL divergence term appearing in the summation on the right-hand side of (5.174). Suppose that $\varepsilon_{0}\leq H/2$ and $H\geq 2$.

<!-- chunk {"id": "body-0720", "role": "body", "section": "\\\\nowfnt@font@subsection5.10.2 Proof of Lemma 5.21", "weight": 1.0} -->

Recalling that the conditional reward distributions (5.173) are Bernoulli and letting $\mathsf{KL}(p\,\|\,q)$ denote the KL divergence between Bernoulli distributions with means $p$ and $q$, respectively, we can invoke Lemma 2.13 to show the following: If $a=i$, then it holds that Here, the last line is a consequence of the properties (see (5.94)) If $a\neq i$, then $q_{i}(a)=q_{1}(a)$ (see (5.94)) and, as a consequence, These two properties about the KL divergence taken together yield which combined with (5.174) leads to With (5.175) in place, applying Lemma 2.11 then reveals that provided that $t\leq\frac{AH^{3}}{18\varepsilon_{0}^{2}}$ and $A\geq 3$. This concludes the proof.

<!-- chunk {"id": "body-0721", "role": "body", "section": "\\\\nowfnt@font@section5.11 Notes", "weight": 1.0} -->

Multi-armed bandit problems have deep roots in the statistics literature. First formulated by Thompson, the bandit framework, along with the notion of regret, was later popularized by Herbert Robbins (e.g., the seminal work of Robbins ). The use of upper confidence bounds in bandit problems was initially suggested by Lai and Robbins; Lai. Subsequent research established asymptotic guarantees for UCB-style algorithms (e.g., Lai; Katehakis and Robbins; Agrawal ); Burnetas and Katehakis ), while non-asymptotic regret analyses were later developed, among others, Auer et al.; Bubeck and Cesa-Bianchi; Russo and Van Roy; Cappé et al.. By adaptively tuning the exploration bonuses, one can further obtain anytime guarantees for UCB-style algorithms (i.e., without requiring prior knowledge of the time horizon) and remove the extra logarithmic factor in the regret bound. We refer the interested reader to Lattimore and Szepesvári for a comprehensive discussion of the historical development of bandit algorithms and related bibliographical remarks.

<!-- chunk {"id": "body-0722", "role": "body", "section": "\\\\nowfnt@font@section5.11 Notes", "weight": 1.0} -->

The optimism principle has subsequently become a central design paradigm in online RL. Building on ideas that originated in the bandit literature, a large body of work has developed optimistic algorithms for sequential learning and decision-making in unknown environments (e.g., Auer and Ortner; Jaksch et al.; Bartlett and Tewari; Filippi et al.; Dann and Brunskill; Dann et al.; Azar et al.; Jin et al.; Dann et al.; Zanette and Brunskill; Bourel et al. ). One of the earliest contributions in this direction is the work of Jaksch et al., which proposed the UCRL2 algorithm for weakly communicating MDPs. The key idea is to construct confidence regions for the transition kernel and use them to identify policies that are optimistic w.r.t. the set of plausible MDPs. This UCRL2 algorithm builds upon earlier optimistic methods, such as the UCRL algorithm proposed by Auer and Ortner.

<!-- chunk {"id": "body-0723", "role": "body", "section": "\\\\nowfnt@font@section5.11 Notes", "weight": 1.0} -->

When applied to episodic finite-horizon MDPs, however, the regret guarantees obtained via the UCRL2 analysis are not minimax optimal, exhibiting a gap of at least a factor of $\sqrt{H^{2}S}$ relative to the minimax limit.

<!-- chunk {"id": "body-0724", "role": "body", "section": "\\\\nowfnt@font@section5.11 Notes", "weight": 1.0} -->

In comparison to UCRL2 and its variants, a more sample-efficient paradigm is to construct upper confidence bounds for the optimal Q-functions and value functions and use these confidence estimates to guide exploration. This paradigm has led to a sequence of sample-efficient algorithms for online RL, including both model-based methods (e.g., Azar et al.; Zhang et al.; Ménard et al.; Zhang et al. ) and model-free methods (e.g., Jin et al.; Bai et al.; Yang et al.; Zhang et al. ). When combined with confidence bounds derived from empirical Bernstein inequalities, which exploit variance information, model-based algorithms based on this paradigm can attain asymptotically optimal regret guarantees. For model-free RL, however, variance-aware bonuses alone are insufficient to achieve asymptotically optimal regret, which motivates the development of more sophisticated variance-reduction techniques (originally referred to as reference-advantage decomposition by Zhang et al. ).

<!-- chunk {"id": "body-0725", "role": "body", "section": "\\\\nowfnt@font@section5.11 Notes", "weight": 1.0} -->

Determining how to optimally leverage optimism to achieve minimax-optimal regret without incurring high burn-in cost remained an open problem until the work Zhang et al., which established the minimax optimality of model-based online RL for any sample size. In contrast, the most sample-efficient model-free algorithm currently known, due to Li et al., still incurs a burn-in sample size on the order of $SA\mathsf{poly}(H)$.

<!-- chunk {"id": "body-0726", "role": "body", "section": "\\\\nowfnt@font@section5.11 Notes", "weight": 1.0} -->

Beyond the setting studied in this chapter, a variety of related problem formulations have been investigated, motivated by different practical considerations. One prominent example is reward-free (or reward-agnostic) exploration, where the goal is to collect data during an exploration phase without knowledge of the reward function, while still enabling near-optimal performance once the reward function is subsequently specified (e.g., Jin et al.; Zanette et al.; Zhang et al.; Wagenmaker et al.; Li et al.; Wang et al.; Zhang et al. ). Another direction is the study of "horizon-free RL," which studies finite-horizon stationary MDPs under the assumption that the total reward accumulated within each episode is bounded by 1; the objective is to design algorithms whose regret bounds almost do not scale with the horizon length $H$, thereby mitigating the adverse effect of long horizon.

<!-- chunk {"id": "body-0727", "role": "body", "section": "\\\\nowfnt@font@section5.11 Notes", "weight": 1.0} -->

There has also been a line of work that focuses on reducing the switching cost, namely the number of times the learner changes its sampling policy throughout the learning process, motivated by practical applications in which policy deployment is costly; Huang et al., 2022; Zhao et al., 2024; Zhang et al., 2026b). Additionally, low-regret algorithms for constrained MDPs have been developed, e.g., Efroni et al.; Brantley et al.; Ding et al.; Liu et al.; Bura et al.; Wei et al..

<!-- chunk {"id": "body-0728", "role": "body", "section": "\\\\nowfnt@font@section5.11 Notes", "weight": 1.0} -->

Furthermore, the efficient use of the optimism principle under low-complexity function approximation --- particularly linear function approximation --- has itself become a major research direction; we refer the reader to, e.g., Yang and Wang; Jin et al.; Zanette et al.; Du et al.; Yang et al.; Modi et al.; Ayoub et al.; Wang et al.; Zanette; Wang et al.; Weisz et al.; Wang et al.; Li et al.; Zhou et al.; Jin et al.; Du et al.; Yin et al.; He et al. and the references therein for details.

<!-- chunk {"id": "body-0729", "role": "body", "section": "\\\\nowfnt@font@section5.11 Notes", "weight": 1.0} -->

Beyond confidence-interval-based methods, several alternative approaches to incentivizing exploration have also been extensively studied in both theory and practice. One notable approach is posterior sampling, with representative examples including Thompson sampling, feel-Good Thompson sampling, and learning rate randomization. Another line of work promotes exploration by regularizing the maximum likelihood estimate of the model or value functions toward more optimistic versions, such as Hung et al.; Mete et al.; Yang et al.; Liu et al.. Randomized exploration, when suitably designed has also been shown to achieve efficient exploration. Collectively, these developments showcase a diverse array of algorithmic ideas available for balancing exploration and exploitation.

<!-- chunk {"id": "body-0730", "role": "body", "section": "Chapter 6 Offline RL", "weight": 1.0} -->

Despite the promise of online RL, the limited capability of online data collection in various real-world applications presents a fundamental bottleneck to carrying the success of RL over to broader scenarios. For example, in applications such as clinical trials, autonomous systems, and online advertising, real-time data acquisition is expensive, high-stakes, and/or time-consuming. To circumvent this bottleneck, a plausible idea is to make more effective use of previously collected data, since historical datasets may contain information that transfers to new tasks. For instance, the state-transition dynamics encountered in past tasks may sometimes partially resemble those arising in new tasks. The potential of this data-driven paradigm has been explored and recognized in a diverse array of contexts, including but not limited to robotic manipulation, autonomous driving, and healthcare; see Levine et al.; Prudencio et al. for recent surveys. The subfield of RL based solely on historical data, without further interaction with the environment, is now commonly referred to as offline RL or batch RL.

<!-- chunk {"id": "body-0731", "role": "body", "section": "\\\\nowfnt@font@section6.1 Problem formulation and challenges", "weight": 1.0} -->

To facilitate a precise technical exposition, we begin by introducing the settings and objectives that will serve as the primary focus of this chapter. We then discuss the key challenges that arise in these settings, together with some important problem parameters introduced in response to these challenges.

<!-- chunk {"id": "body-0732", "role": "body", "section": "\\\\nowfnt@font@paragraphData generation mechanism", "weight": 1.0} -->

The effectiveness and potential of offline RL hinge critically upon the quality of the historical dataset, denoted throughout by $\mathcal{D}$. For concreteness, this chapter focuses primarily on an independent sampling model tailored to discounted infinite-horizon MDPs to describe the sample-generating process underlying $\mathcal{D}$.

<!-- chunk {"id": "body-0733", "role": "body", "section": "\\\\nowfnt@font@paragraphData generation mechanism", "weight": 1.0} -->

To be precise, suppose the learner has access to a batch dataset $\mathcal{D}=\{(s_{i},a_{i},s_{i}^{\prime})\}_{1\leq i\leq N}$ comprising $N$ sample transitions. These samples are generated according to an unknown distribution $d^{\mathsf{b}}\in\Delta({\mathcal{S}}\times{\mathcal{A}})$ and the true transition kernel $P$ of the underlying MDP, namely, This coincides with the sampling model proposed in the seminal work Rashidinejad et al.. In practical applications, such samples may have been generated by executing one or more "behavior policies" in the MDP, which motivates the notation $\mathsf{b}$ in the distribution $d^{\mathsf{b}}$. As in previous chapters, we assume for simplicity that the exact reward functions are available to the learner; handling unknown rewards introduces only moderate additional technical challenges.

<!-- chunk {"id": "body-0734", "role": "body", "section": "Remark 6.1", "weight": 1.0} -->

The independent sampling model can often be extended to more realistic data collection mechanisms, such as the setting in which the learner observes a single Markovian trajectory; see, e.g., Yan et al.. We focus on independent sampling here to streamline the exposition.

<!-- chunk {"id": "body-0735", "role": "body", "section": "\\\\nowfnt@font@paragraphGoal", "weight": 1.0} -->

With the batch dataset $\mathcal{D}$ in hand, the goal of offline RL in this setting is to learn, in a data-efficient manner, a policy $\widehat{\pi}$ that attains near-optimal value with respect to a prescribed test state distribution $\rho\in\Delta({\mathcal{S}})$ (which is not known to the learner a priori). More precisely, for a prescribed precision level $\varepsilon$, we seek to identify an $\varepsilon$-optimal policy $\widehat{\pi}$ satisfying with high probability. A desirable offline RL algorithm would achieve this target accuracy using as few samples from $\mathcal{D}$ as possible. As in Chapters 3 and 5, particular emphasis is placed on attaining minimal sample complexity uniformly across the full range of accuracy levels, namely for all $\varepsilon\in\big(0,\frac{1}{1-\gamma}\big]$.

<!-- chunk {"id": "body-0736", "role": "body", "section": "\\\\nowfnt@font@paragraphChallenges", "weight": 1.0} -->

Unlike online RL, offline RL precludes active interaction with the environment to collect additional data. Consequently, the learner must rely entirely on the static dataset $\mathcal{D}$. The statistical efficiency of offline RL is therefore fundamentally dictated by how informative this historical dataset is for learning a near-optimal policy. Below, we highlight two fundamental challenges arising from this restricted data generation mechanism, both of which must be carefully addressed in order to achieve statistically efficient offline RL.

<!-- chunk {"id": "body-0737", "role": "body", "section": "\\\\nowfnt@font@paragraphChallenges", "weight": 1.0} -->

Distribution shift. For the most part, the historical dataset is generated by one or more behavior policies that differ from the target optimal policy. As a result, the state-action distribution induced by the target policy may deviate substantially from the sampling distribution $d^{\mathsf{b}}$ underlying the dataset $\mathcal{D}$. A central challenge in offline RL is therefore how to effectively leverage past data despite this mismatch between the data distribution and the one induced by the optimal policy.

<!-- chunk {"id": "body-0738", "role": "body", "section": "\\\\nowfnt@font@paragraphChallenges", "weight": 1.0} -->

Limited data coverage. Ideally, one would like the dataset $\mathcal{D}$ to contain sufficiently many samples for every state-action pair, so that the performance of all candidate policies can be accurately evaluated. In practice, however, such uniform coverage is often unrealistic, since the learner has no control over the past data collection process. Fortunately, uniform coverage may be unnecessary, given that the ultimate objective is only to identify a single near-optimal policy rather than accurately evaluate every policy.

<!-- chunk {"id": "body-0739", "role": "body", "section": "\\\\nowfnt@font@paragraphKey parameters: single-policy concentrability", "weight": 1.0} -->

To quantitatively capture the distribution shift between the target occupancy measure and the underlying data distribution, we introduce a key quantity previously introduced in Rashidinejad et al..

<!-- chunk {"id": "body-0740", "role": "body", "section": "Remark 6.2", "weight": 1.0} -->

It is immediate to see that $C^{\star}_{\rho}\geq 1$, since In words, $C^{\star}_{\rho}$ quantifies the distribution mismatch between the target occupancy distribution $d^{\star}$ (induced by the optimal policy starting from the initial distribution $\rho$) and the underlying data distribution $d^{\mathsf{b}}$ through the maximum density ratio. Since the value function in (2.3) is defined in a discounted manner, the occupancy distribution $d^{\star}$ is likewise chosen to be discounted. When $C^{\star}_{\rho}$ is close to $1$, the batch dataset $\mathcal{D}$ may be viewed as containing near-expert data, meaning that its induced distribution closely aligns with that induced by the optimal policy and therefore reflects, to some extent, how an expert makes decisions.

<!-- chunk {"id": "body-0741", "role": "body", "section": "Remark 6.2", "weight": 1.0} -->

In this favorable scenario, the offline RL problem becomes intimately connected to the problem of "imitation learning," where it may suffice to simply imitate the expert's behavior.

<!-- chunk {"id": "body-0742", "role": "body", "section": "Remark 6.2", "weight": 1.0} -->

Moreover, $C^{\star}_{\rho}$ is referred to as a "single-policy" concentrability coefficient because it concerns only the optimal policy $\pi^{\star}$. This assumption is substantially weaker than a uniform coverage requirement, or more precisely, the all-policy concentrability assumption adopted in earlier work, e.g., Munos; Farahmand et al.; Fan et al.; Chen and Jiang. Note that the latter requires a uniform density-ratio bound over all policies and therefore demands the dataset to be highly exploratory, or equivalently, to provide adequate coverage of all state-action pairs.

<!-- chunk {"id": "body-0743", "role": "body", "section": "Remark 6.2", "weight": 1.0} -->

Given that $C^{\star}_{\rho}$ is introduced to capture the challenges arising from both distribution mismatch and limited data coverage, we will treat it as a key problem parameter throughout the remainder of this chapter, and develop both sample complexity upper bounds and minimax lower bounds primarily in terms of $C^{\star}_{\rho}$.

<!-- chunk {"id": "body-0744", "role": "body", "section": "Remark 6.3", "weight": 1.0} -->

A refined version of $C^{\star}_{\rho}$, called the single-policy clipped concentrability coefficient, can be obtained via clipping: Clearly, one has $C^{\star}_{\rho,\mathsf{clipped}}\leq C^{\star}_{\rho}$. In addition, unlike $C^{\star}_{\rho}$, which always satisfies $C^{\star}_{\rho}\geq 1$, the clipped coefficient can be as low as $1/S$, a property that can sometimes lead to improved statistical guarantees, especially when $d^{\mathsf{b}}$ is close to a uniform distribution, such as the generative model setting. As it turns out, many of the upper and lower bounds developed in this chapter continue to hold with $C^{\star}_{\rho}$ replaced by $C^{\star}_{\rho,\mathsf{clipped}}$; see Li et al. for details.

<!-- chunk {"id": "body-0745", "role": "body", "section": "\\\\nowfnt@font@section6.2 A detour: the LCB algorithm for multi-armed bandits", "weight": 1.0} -->

Before turning to offline RL in full generality, it is instructive to first examine a much simpler setting that already captures two central challenges: distribution mismatch and limited data coverage. To build intuition, we begin with the classical multi-armed bandit problem to introduce the principle of pessimism in the face of uncertainty --- a principle that will play a central role more broadly in offline RL.

<!-- chunk {"id": "body-0746", "role": "body", "section": "\\\\nowfnt@font@subsection6.2.1 Setting: offline stochastic bandits", "weight": 1.0} -->

The basic setup of the multi-armed bandit problem has been introduced in Section 5.2. We briefly recap the setting and describe the corresponding offline data-generation mechanism.

<!-- chunk {"id": "body-0747", "role": "body", "section": "\\\\nowfnt@font@subsection6.2.1 Setting: offline stochastic bandits", "weight": 1.0} -->

Bandits. Consider an $A$-armed stochastic bandit setting, where each arm $a\in\mathcal{A}=\{1,\dots,A\}$ is associated with a mean reward $r_{a}\in$. The optimal mean reward and the corresponding optimal arm are denoted by $r^{\star}$ and $a^{\star}$, respectively (see (5.6)).

<!-- chunk {"id": "body-0748", "role": "body", "section": "\\\\nowfnt@font@subsection6.2.1 Setting: offline stochastic bandits", "weight": 1.0} -->

Offline data. The offline dataset $\mathcal{D}$ consists of $N$ samples $\{(a_{i},R_{i})\}_{i=1}^{N}$ generated independently according to some joint distribution. More concretely, each action $a_{i}$ is sampled as Single-policy concentrability. Let $d^{\star}$ denote the distribution induced by the optimal policy, i.e., always pulling the optimal arm $a^{\star}$, | | $$d^{\star}(a)\coloneqq\begin{cases}1,\quad&\text{if }a=a^{\star},\\ | | (6.6a) | | | 0,&\text{else}.\end{cases}$$ | | | | Then the single-policy concentrability coefficient defined in (6.3. ‣ \nowfnt@font@paragraphKey parameters: single-policy concentrability.

<!-- chunk {"id": "body-0749", "role": "body", "section": "\\\\nowfnt@font@subsection6.2.1 Setting: offline stochastic bandits", "weight": 1.0} -->

‣ \nowfnt@font@section6.1 Problem formulation and challenges ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) reduces to | Here, we drop the dependence on $\rho$ in the notation $C^{\star}_{\rho}$, since the bandit setting contains only a single state.

<!-- chunk {"id": "body-0750", "role": "body", "section": "\\\\nowfnt@font@paragraphGoal", "weight": 1.0} -->

Armed with the offline dataset $\mathcal{D}$, our goal is to learn an arm $\widehat{a}$ that achieves a suboptimality gap as small as possible. Note that this notion of suboptimality also plays a central role in online multi-armed bandits through the definition of regret; see (5.8a) in Section 5.2.

<!-- chunk {"id": "body-0751", "role": "body", "section": "\\\\nowfnt@font@subsection6.2.2 Pessimism in the face of uncertainty", "weight": 1.0} -->

We now introduce some core ideas that enable statistically efficient offline learning in bandit problems. In contrast to online bandits, which rely heavily on the optimism principle (see Section 5.2) to guide exploration, offline settings do not permit active exploration. As a result, optimism-based approaches are inherently inapplicable, necessitating a fundamentally different set of ideas.

<!-- chunk {"id": "body-0752", "role": "body", "section": "\\\\nowfnt@font@paragraphA first attempt: the empirical best arm", "weight": 1.0} -->

A natural strategy for identifying the optimal arm is to select the one with the highest empirical mean reward. Denoting by $N_{a}$ the number of times arm $a$ is pulled in $\mathcal{D}$, the empirical reward estimate for each arm $a\in{\mathcal{A}}$ is given by | | $$\overline{r}_{a}\coloneqq\begin{cases}\frac{1}{N_{a}}\sum_{t=1}^{N}R_{t}\operatorname{\mathds{1}}\{a_{t}=a\},&\text{if }N_{a}>0,\\ | | (6.7a) | | | 0,&\text{otherwise},\end{cases}$$ | | | | which coincides with the maximum likelihood estimator of the mean reward under the Gaussian noise assumption.

<!-- chunk {"id": "body-0753", "role": "body", "section": "\\\\nowfnt@font@paragraphA first attempt: the empirical best arm", "weight": 1.0} -->

The empirical best arm is then defined as | | | $$a^{\mathsf{emp}}\coloneqq\arg\max_{a\in{\mathcal{A}}}\overline{r}_{a}.$$ | | (6.7b) | Although intuitive, this empirical best-arm estimator can perform poorly when certain arms are only infrequently sampled in the dataset, making their mean rewards difficult to estimate reliably. In fact, one can construct examples showing that even in the favorable regime where $C^{\star}\approx 1$, selecting the empirical best arm may still incur a non-vanishing suboptimality gap regardless of how large the sample size becomes. This issue arises from the high statistical uncertainty associated with poorly explored suboptimal arms, which can lead to over-estimation of their rewards with non-vanishing probability. One concrete example is given below.

<!-- chunk {"id": "body-0754", "role": "body", "section": "Example 6.1", "weight": 1.0} -->

Suppose that $\mathcal{A}=\{1,2\}$, and that the corresponding mean rewards are given by $r_{1}=1$ and $r_{2}=0$. Assume that $a_{i}=1$ for all $i=1,\dots,N-1$, and $a_{N}=2$. Then for any $N\geq 2$, we have

<!-- chunk {"id": "body-0755", "role": "body", "section": "Remark 6.4", "weight": 1.0} -->

In this example, the optimal arm is arm $1$, which is sampled $N-1$ times out of a total of $N$ observations. Consequently, the corresponding $C^{\star}$ is exceedingly close to $1$.

<!-- chunk {"id": "body-0756", "role": "body", "section": "\\\\nowfnt@font@paragraphThe lower confidence bound (LCB) algorithm", "weight": 1.0} -->

As illustrated in Example 6.1, the main issue with the empirical best-arm estimator is the systematic over-estimation of the rewards of poorly sampled arms, caused by large variance. A natural strategy toward mitigating this issue is therefore to properly adjust the empirical reward estimates by accounting for variance information.

<!-- chunk {"id": "body-0757", "role": "body", "section": "\\\\nowfnt@font@paragraphThe lower confidence bound (LCB) algorithm", "weight": 1.0} -->

This idea leads to the principle of pessimism (or conservatism) in the face of uncertainty: arms with fewer samples should be treated more conservatively, since their empirical rewards are more volatile and less reliable. As a concrete method, one can penalize the empirical reward estimate by a penalty function $b_{a}$ that decreases as the sample count $N_{a}$ (i.e., the number of times arm $a$ is sampled) increases. Rather than selecting the arm with the largest empirical reward, the pessimism principle instead recommends choosing the arm according to the lower confidence bound: A concrete choice of the penalty function is with a prescribed confidence parameter $\delta\in$, which serves as a confidence width derived from standard Gaussian tail bounds and resembles the exploration bonus (cf. (5.10a algorithm ‣ \nowfnt@font@section5.2 A detour: the UCB algorithm for multi-armed bandits ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"))) adopted in the UCB algorithm.

<!-- chunk {"id": "body-0758", "role": "body", "section": "\\\\nowfnt@font@paragraphThe lower confidence bound (LCB) algorithm", "weight": 1.0} -->

Intuitively, the quantity $r^{{\sf lcb}}_{a}$ can be viewed as a lower confidence bound on the true reward $r_{a}$, motivating the name LCB algorithm. The full procedure is summarized in Algorithm 11 algorithm. ‣ \nowfnt@font@subsection6.2.2 Pessimism in the face of uncertainty ‣ \nowfnt@font@section6.2 A detour: the LCB algorithm for multi-armed bandits ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective").

<!-- chunk {"id": "body-0759", "role": "body", "section": "\\\\nowfnt@font@paragraphThe lower confidence bound (LCB) algorithm", "weight": 1.0} -->

Careful readers may notice that the LCB algorithm bears some resemblance to the UCB algorithm presented in Section 5.2. However, whereas UCB adds an exploration bonus to encourage exploration in online settings, the LCB approach subtracts a confidence penalty to guard against overestimation in the absence of exploration.

<!-- chunk {"id": "body-0760", "role": "body", "section": "Remark 6.5", "weight": 1.0} -->

As a sanity check, when applying Algorithm 11 algorithm. ‣ \nowfnt@font@subsection6.2.2 Pessimism in the face of uncertainty ‣ \nowfnt@font@section6.2 A detour: the LCB algorithm for multi-armed bandits ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") to Example 6.1, we can readily verify that $r_{1}^{{\sf lcb}}\approx r_{1}=1$ for large enough $N$, and $r_{2}^{{\sf lcb}}\leq r_{2}=0$. Consequently, the LCB algorithm selects arm 1 (the optimal arm) and rules out arm 2 with high probability. Part of the reason this approach works well in the present example is that the algorithm effectively "trusts" the preference of the offline dataset: since the optimal arm is sampled frequently in the data, the estimate of $r_{1}$ becomes highly reliable, allowing the algorithm to confidently distinguish it from the suboptimal arm.

<!-- chunk {"id": "body-0761", "role": "body", "section": "\\\\nowfnt@font@subsection6.2.3 Theoretical guarantees", "weight": 1.0} -->

We now turn to the statistical guarantees of the LCB algorithm. As it turns out, the pessimism principle described above proves highly effective in coping with the challenges inherent to offline settings. This is formalized in the following theorem, originally established by Rashidinejad et al..

<!-- chunk {"id": "body-0762", "role": "body", "section": "\\\\nowfnt@font@paragraphIntuitive explanation", "weight": 1.0} -->

Prior to delving into the proof of Theorem 6.1, it is instructive to first develop some intuition for the result. Suppose, for simplicity, that every suboptimal arm $a$ satisfies $r_{a}<r^{\star}-\varepsilon$, so that achieving $\varepsilon$-accuracy amounts to ensuring that any suboptimal arm is unlikely to be selected.

<!-- chunk {"id": "body-0763", "role": "body", "section": "\\\\nowfnt@font@paragraphIntuitive explanation", "weight": 1.0} -->

Recall from the definition (6.6b) that $C^{\star}=1/d^{\mathsf{b}}(a^{\star})$. Consequently, the number of observations collected for the optimal arm $a^{\star}$ scales as As a result, when the sample size $N$ is sufficiently large, both the empirical estimate $\overline{r}_{a^{\star}}$ and the corresponding lower confidence bound $r_{a^{\star}}^{{\sf lcb}}$ concentrate tightly around the true reward: where logarithmic factors are omitted for simplicity. Therefore, the lower confidence bound $r_{a^{\star}}^{{\sf lcb}}$ can be statistically separated from the mean reward $r_{a}$ of any suboptimal arm --- and hence also from its lower confidence bound $r_{a}^{{\sf lcb}}$ --- provided that This heuristic captures the key intuition underlying the analysis.

<!-- chunk {"id": "body-0764", "role": "body", "section": "\\\\nowfnt@font@subsection6.2.4 Analysis: proof of Theorem 6.1", "weight": 1.0} -->

We begin by establishing two high-probability events. First, akin to the application of the Gaussian tail bounds (5.11 algorithm ‣ \nowfnt@font@section5.2 A detour: the UCB algorithm for multi-armed bandits ‣ Chapter 5 Online RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) in the online setting, one can show that with probability at least $1-\delta/2$. This guarantees that $r^{{\sf lcb}}_{a}$ is indeed a pessimistic estimate of the true mean reward $r_{a}$. Second, the concentration bound in Lemma 2.7 tells us that with probability at least $1-\exp(-Nd^{\mathsf{b}}(a^{\star})/8)$. Consequently, if $N\geq 8C^{\star}\log(2/\delta)$, then (6.12) holds with probability exceeding $1-\delta/2$.

<!-- chunk {"id": "body-0765", "role": "body", "section": "\\\\nowfnt@font@subsection6.2.4 Analysis: proof of Theorem 6.1", "weight": 1.0} -->

Conditioning on the intersection of the two events above, we proceed to compare the optimal arm $a^{\star}$ with the pessimistic choice $a^{{\sf lcb}}$. It is readily seen from (6.11) that In view of the definition of $a^{{\sf lcb}}$, we have $\overline{r}_{a^{\star}}-b_{a^{\star}}\leq\overline{r}_{a^{{\sf lcb}}}-b_{a^{{\sf lcb}}}$, which combined with (6.11) again yields Therefore, to bound the suboptimality gap $r_{a^{\star}}-r_{a^{{\sf lcb}}}$, it suffices to control the penalty term $b_{a^{\star}}$, which reduces to lower bounding $N_{a^{\star}}$.

<!-- chunk {"id": "body-0766", "role": "body", "section": "\\\\nowfnt@font@subsection6.2.4 Analysis: proof of Theorem 6.1", "weight": 1.0} -->

By virtue of (6.12) and the definition $C^{\star}=1/d^{\mathsf{b}}(a^{\star})$ (cf. (6.6b)), we have which further implies that Substituting this into (6.13), we arrive at with probability at least $1-\delta$. This establishes Theorem 6.1.

<!-- chunk {"id": "body-0767", "role": "body", "section": "\\\\nowfnt@font@section6.3 Model-based offline RL", "weight": 1.0} -->

Thus far, we have demonstrated the effectiveness of the pessimism principle in the simpler setting of offline multi-armed bandits. This naturally motivates extending the pessimism principle to offline RL, with the goal of addressing the challenges of distribution mismatch and limited data coverage in much more general offline settings.

<!-- chunk {"id": "body-0768", "role": "body", "section": "\\\\nowfnt@font@section6.3 Model-based offline RL", "weight": 1.0} -->

As it turns out, despite the different sources of uncertainty in offline bandits and offline RL --- namely, noisy rewards in the former and unknown transition models in the latter --- the pessimism principle can be incorporated into both model-based and model-free approaches in a principled manner. Given the minimax optimality of model-based methods in both RL with a generative model and online RL, it is natural to first investigate model-based offline RL algorithms and their statistical optimality, which will be the focus of this section.

<!-- chunk {"id": "body-0769", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.1 Algorithmic ideas", "weight": 1.0} -->

A natural approach to incorporating pessimism into offline RL is to penalize the value estimates of state-action pairs that receive poor coverage in the offline dataset $\mathcal{D}$. Intuitively, when a state-action pair is rarely observed, the corresponding value estimate is subject to high uncertainty and should therefore be treated with caution. Pessimistic value estimation addresses this challenge by systematically lowering value estimates in poorly covered regions of the state-action space, with the amount of penalization calibrated according to the degree of uncertainty.

<!-- chunk {"id": "body-0770", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.1 Algorithmic ideas", "weight": 1.0} -->

In what follows, we introduce a model-based offline RL algorithm that integrates lower confidence bounds into the value estimation procedure, building on ideas originally developed in Jin et al.; Rashidinejad et al.. Commonly referred to as VI-LCB, this algorithm performs value iteration over the empirical MDP through a pessimistic Bellman operator. We now describe its core algorithmic components.

<!-- chunk {"id": "body-0771", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.1 Algorithmic ideas", "weight": 1.0} -->

Model estimation. As in the setting of model-based RL with a generative model discussed in Chapter 3, our first step is to build an empirical estimate $\widehat{P}$ of the true transition kernel $P$ underlying the MDP. Recall that the offline dataset contains $N$ independent sample transitions $\{(s_{i},a_{i},s_{i}^{\prime})\}_{i=1}^{N}$ (see (6.1)). For each state-action pair $(s,a)$, denote by for each $(s,a,s^{\prime})\in{\mathcal{S}}\times{\mathcal{A}}\times{\mathcal{S}}$. The uniform assignment in the case $N_{s,a}=0$ is introduced merely to ensure that $\widehat{P}(\cdot\mid s,a)$ remains a valid probability distribution even for unseen state-action pairs.

<!-- chunk {"id": "body-0772", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.1 Algorithmic ideas", "weight": 1.0} -->

The pessimistic Bellman operator. At the core of the VI-LCB algorithm lies a modified Bellman operator whose fixed point produces conservative value estimates. Recall that, given a transition kernel $P$, the classical Bellman operator $\mathcal{T}(\cdot):\mathbb{R}^{SA}\rightarrow\mathbb{R}^{SA}$ is defined as follows: for any input vector $Q\in\mathbb{R}^{SA}$ and its induced value vector $V\in\mathbb{R}^{S}$ (i.e., $V(s)\coloneqq\max_{a}Q(s,a)$ for all $s$), To incorporate pessimism into the value estimation procedure, we replace the true transition kernel $P$ with the empirical kernel $\widehat{P}$ (cf. (6.14b)) and introduce an additional penalty term that accounts for statistical uncertainty.

<!-- chunk {"id": "body-0773", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.1 Algorithmic ideas", "weight": 1.0} -->

Specifically, we define the pessimistic Bellman operator $\widehat{\mathcal{T}}_{\mathsf{pe}}$ such that, for every $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, Here, $b(s,a;V)$ stands for a penalty function designed to capture the uncertainty associated with estimating the Bellman update at $(s,a)$, whose precise form will be specified momentarily. The VI-LCB algorithm then seeks to compute the fixed point of this pessimistic Bellman operator.

<!-- chunk {"id": "body-0774", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.1 Algorithmic ideas", "weight": 1.0} -->

Modified value iterations. A natural scheme for computing the fixed point of the pessimistic Bellman operator $\widehat{\mathcal{T}}_{\mathsf{pe}}$ (cf. (6.16)) is to employ a value-iteration-style iterative procedure. Specifically, analogous to standard value iteration (2.16), we repeatedly apply the operator $\widehat{\mathcal{T}}_{\mathsf{pe}}$ starting from the initialization $\widehat{Q}_{0}=0$. For each iteration $\tau=1,2,\ldots,\tau_{\max}$, we update where for all $s\in{\mathcal{S}}$, After $\tau_{\max}$ iterations, the algorithm outputs $\widehat{Q}=\widehat{Q}_{\tau_{\max}}$ as the final Q-estimate.

<!-- chunk {"id": "body-0775", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.1 Algorithmic ideas", "weight": 1.0} -->

The resulting policy estimate $\widehat{\pi}$ is then obtained greedily with respect to $\widehat{Q}$, namely, The whole algorithm is summarized in Algorithm 12.

<!-- chunk {"id": "body-0776", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.1 Algorithmic ideas", "weight": 1.0} -->

Let us briefly provide some high-level intuition underlying this algorithmic design. When a state-action pair $(s,a)$ is insufficiently covered in the offline dataset $\mathcal{D}$ (that is, when the visitation count $N_{s,a}$ is small), the corresponding estimate $\widehat{Q}_{\tau}(s,a)$ suffers from high variance and therefore becomes unreliable; if not carefully handled, such uncertainty can propagate through the value iterations and adversely affect the overall value estimation process. To mitigate this issue, the VI-LCB algorithm introduces a penalty function $b(s,a;\widehat{V}_{\tau-1})$ derived from suitable lower confidence bounds, which effectively downweights poorly visited state-action pairs and limits their negative influence on the learned value function. Importantly, when the coverage coefficient $C^{\star}_{\rho}$ is small, suppressing these poorly covered regions does not necessarily introduce significant bias in estimating the optimal value function.

<!-- chunk {"id": "body-0777", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.1 Algorithmic ideas", "weight": 1.0} -->

For instance, when the behavior policy $\pi^{\mathsf{b}}$ generating $\mathcal{D}$ aligns closely with the optimal policy $\pi^{\star}$, the poorly covered regions typically correspond to suboptimal actions that are rarely visited under $\pi^{\mathsf{b}}$, making it acceptable to assign conservative estimates to such pairs.

<!-- chunk {"id": "body-0778", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.2 Choices of penalty functions", "weight": 1.0} -->

As one might expect, the properties of the fixed point of $\widehat{\mathcal{T}}_{\mathsf{pe}}$ --- and consequently the statistical performance of VI-LCB--- depend critically on the choice of the penalty function. The role of $b(s,a;V)$ is to help construct a lower confidence bound for the true Bellman update $r(s,a)+\gamma\langle P_{s,a},V\rangle$ based on its empirical counterpart (see (6.17)) Accordingly, the penalty term $b(s,a;V)$ should be chosen to characterize the confidence width of the estimation error of the form where $V\in\mathbb{R}^{S}$ is some vector obeying $V(s)\in\big[0,\frac{1}{1-\gamma}\big]$. Similar to the design of the exploration bonus in UCB-VI (see Section 5.3.2), there are at least two commonly used choices of penalty functions for this purpose.

<!-- chunk {"id": "body-0779", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.2 Choices of penalty functions", "weight": 1.0} -->

Hoeffding-style penalty. The first type of penalty functions, adopted for instance by Rashidinejad et al., is motivated by Hoeffding-type concentration inequalities together with the boundedness property $Q^{\star}(s,a)\in\big[0,\frac{1}{1-\gamma}\big]$. Specifically, one can choose which admits a relatively simple form and is often amenable to analysis. However, since it does not leverage variance information, the resulting statistical guarantees are generally suboptimal.

<!-- chunk {"id": "body-0780", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.2 Choices of penalty functions", "weight": 1.0} -->

Bernstein-style penalty. Similar to the online RL setting, employing a Bernstein-style penalty to characterize the confidence width often leads to improved statistical performance, owing to its ability to properly exploit the underlying variance structure of the MDP of interest. More specifically, the Bernstein-style penalty typically takes the form where the variance term appearing in the Bernstein inequality is replaced by its empirical counterpart in order to make the penalty computable. Compared with the Hoeffding-style counterpart, this choice yields a substantially sharper confidence width by adapting to the local variability of the value function. As we shall justify shortly, such variance-aware penalization enables VI-LCB to achieve the minimax-optimal sample complexity for offline RL.

<!-- chunk {"id": "body-0781", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.2 Choices of penalty functions", "weight": 1.0} -->

In this section, we focus on the following concrete choice of Bernstein-style penalty functions: for every $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, where $c_{\mathsf{b}}>0$ is some numerical constant, and $\delta\in$ is some confidence parameter. When $N_{s,a}=0$, we adopt the convention $b(s,a;V)=1/(1-\gamma)+5/N$. As usual, $\mathsf{Var}_{\widehat{P}_{s,a}}(V)$ denotes the variance of the vector $V\in\mathbb{R}^{S}$ under the empirical transition distribution $\widehat{P}_{s,a}$; see (2.21).

<!-- chunk {"id": "body-0782", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.2 Choices of penalty functions", "weight": 1.0} -->

1 input: dataset 𝒟, discount factor γ, reward function r, confidence parameter δ, max iteration number τmax. /* model estimation based on offline dataset. */3 construct the empirical transition kernel P̂ according to (6.14). /* pessimistic value iteration. */6 compute penalty term b(s, a; V̂τ − 1) according to (6.19). 10 output: π̂ s.t. π̂(s) ∈ arg maxaQ̂τmax (s, a) for every s ∈ 𝒮. Algorithm 12: Value iteration with lower confidence bounds (VI-LCB) for discounted infinite-horizon MDPs

<!-- chunk {"id": "body-0783", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.3 Computational efficiency", "weight": 1.0} -->

Given the iterative nature of the VI-LCB algorithm in Algorithm 12, a natural question concerns the number of iterations required for convergence, as this directly determines the computational complexity of the algorithm.

<!-- chunk {"id": "body-0784", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.3 Computational efficiency", "weight": 1.0} -->

As it turns out, the VI-LCB algorithm enjoys a rapid convergence guarantee. In particular, the pessimistic Bellman operator $\widehat{\mathcal{T}}_{\mathsf{pe}}$ inherits a $\gamma$-contraction property (to be established shortly), which implies that the iterates $\{\widehat{Q}_{\tau}\}_{\tau\geq 0}$ converge geometrically fast to the fixed point $\widehat{Q}_{\mathsf{pe}}^{\star}$. More precisely, we have the following result.

<!-- chunk {"id": "body-0785", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.4 Theoretical guarantees", "weight": 1.0} -->

We now turn to the statistical guarantees of the VI-LCB algorithm. As we shall see, when equipped with the Bernstein-style penalty function in (6.19), the VI-LCB algorithm described in Algorithm 12 is guaranteed to produce an $\varepsilon$-optimal policy using a minimal number of offline samples. This is formalized in the theorem below, originally established by Li et al..

<!-- chunk {"id": "body-0786", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.5 Analysis: proof of Theorem 6.3 ). ‣ \\nowfnt@font@subsection6.3.4 Theoretical guarantees ‣ \\nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

In this subsection, we outline the proof of Theorem 6.3 ). ‣ \nowfnt@font@subsection6.3.4 Theoretical guarantees ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"). We begin with several preliminary results and then organize the main proof argument into a few steps.

<!-- chunk {"id": "body-0787", "role": "body", "section": "\\\\nowfnt@font@subsection6.3.5 Analysis: proof of Theorem 6.3 ). ‣ \\nowfnt@font@subsection6.3.4 Theoretical guarantees ‣ \\nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

$\widehat{V}=\widehat{V}_{\tau_{\mathsf{\max}}}$) indicate the final Q-estimate (resp. value estimate) in Algorithm 12. In addition, we introduce the transition matrix $P^{\star}\in\mathbb{R}^{S\times S}$ and the penalty vector $b^{\star}\in\mathbb{R}^{S\times 1}$, whose $s$-th row and $s$-th entry are given respectively by for all $s\in{\mathcal{S}}$. Moreover, we define the occupancy distribution vector $d^{\star}_{\rho}\in\Delta({\mathcal{S}})$ whose $s$-th entry is given by

<!-- chunk {"id": "body-0788", "role": "body", "section": "\\\\nowfnt@font@paragraphPreliminary facts", "weight": 1.0} -->

In view of Lemma 6.2, the final Q-estimate $\widehat{Q}$ in Algorithm 12 satisfies Moreover, the definition (6.16) of the pessimistic Bellman operator and the initialization $\widehat{Q}_{0}=0$ ensure that (alternatively, see the proof of Lemma 6.2) The following lemma records a few direct consequences of (6.27); the proof is deferred to Section 6.7.2.

<!-- chunk {"id": "body-0789", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: Bernstein-style inequalities and leave-one-out analysis", "weight": 1.0} -->

The first step is to obtain sharp concentration bounds for the quantity $\big(\widehat{P}_{s,a}-P_{s,a}\big)\widehat{V}$. The main challenge is that $\widehat{P}$ and $\widehat{V}$ are statistically dependent, since the same samples are reused throughout the iterations of Algorithm 12. To address this dependence issue, we employ a leave-one-out argument, similar to that used in the generative-model analysis in Section 3.3.4. This yields the following Bernstein-style concentration bounds; the proof is postponed to Section 6.7.4.

<!-- chunk {"id": "body-0790", "role": "body", "section": "Remark 6.6", "weight": 1.0} -->

The variance-dependent form of the concentration bound in Lemma 6.6 plays a crucial role in the subsequent analysis. Although $\widetilde{V}$ may be statistically dependent on $\widehat{P}$, the leave-one-out technique decouples this dependence and yields a sharp Bernstein-style bound without requiring a large burn-in sample size. This argument is the offline analog of the leave-one-out analysis developed for the generative model in Section 3.3.4.

<!-- chunk {"id": "body-0791", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: showing that $\\widehat{Q}(s,a)$ is a lower bound on $Q^{\\widehat{\\pi}}(s,a)$", "weight": 1.0} -->

We next show that $\widehat{Q}(s,a)$ (resp. $\widehat{V}(s)$) is a "pessimistic" estimate of $Q^{\widehat{\pi}}(s,a)$ (resp. $V^{\widehat{\pi}}(s)$). The argument combines two ingredients: the incorporation of the penalty term makes the empirical Bellman updates conservative, while Lemma 6.6 ensures that the estimation error of the transition kernel is well-controlled and dominated by the penalty term.

<!-- chunk {"id": "body-0792", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: showing that $\\widehat{Q}(s,a)$ is a lower bound on $Q^{\\widehat{\\pi}}(s,a)$", "weight": 1.0} -->

More precisely, we first recall from Lemma 6.2 that $\widehat{Q}^{\star}_{\mathsf{pe}}$ is the unique fixed point of the pessimistic Bellman operator and satisfies for all $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$. We divide the state-action pairs into two cases.

<!-- chunk {"id": "body-0793", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: showing that $\\widehat{Q}(s,a)$ is a lower bound on $Q^{\\widehat{\\pi}}(s,a)$", "weight": 1.0} -->

Case 2: $\widehat{Q}^{\star}_{\mathsf{pe}}(s,a)>0$. We first make the observation that Here, (i) follows from Lemma 6.2; (ii) uses the fixed point characterization (6.33 is a lower bound on 𝑄^𝜋̂⁢(𝑠,𝑎). ‣ \nowfnt@font@subsection6.3.5 Analysis: proof of Theorem 6.3 ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and the assumption that $\widehat{Q}^{\star}_{\mathsf{pe}}(s,a)>0$; (iii) utilizes (6.28a) and $\|\widehat{P}_{s,a}\|_{1}=1$; and (iv) follows from (6.28b) as well as (6.32).

<!-- chunk {"id": "body-0794", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: showing that $\\widehat{Q}(s,a)$ is a lower bound on $Q^{\\widehat{\\pi}}(s,a)$", "weight": 1.0} -->

Combining (6.34 is a lower bound on 𝑄^𝜋̂⁢(𝑠,𝑎). ‣ \nowfnt@font@subsection6.3.5 Analysis: proof of Theorem 6.3 ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) with the Bellman equation $Q^{\widehat{\pi}}=r+\gamma PV^{\widehat{\pi}}$ gives and suppose for the moment that Note that $(s^{\prime},a^{\prime})$ must belong to Case 2, as we have already shown that $Q^{\widehat{\pi}}(s,a)-\widehat{Q}(s,a)\geq 0$ for any $(s,a)$ in Case 1. Hence, we can derive Here (i) follows from (6.35 is a lower bound on 𝑄^𝜋̂⁢(𝑠,𝑎).

<!-- chunk {"id": "body-0795", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: showing that $\\widehat{Q}(s,a)$ is a lower bound on $Q^{\\widehat{\\pi}}(s,a)$", "weight": 1.0} -->

‣ \nowfnt@font@subsection6.3.5 Analysis: proof of Theorem 6.3 ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), while (ii) holds since $P_{s,a}\in\Delta({\mathcal{S}})$. Given that $\gamma\in$, (6.37 is a lower bound on 𝑄^𝜋̂⁢(𝑠,𝑎).

<!-- chunk {"id": "body-0796", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: showing that $\\widehat{Q}(s,a)$ is a lower bound on $Q^{\\widehat{\\pi}}(s,a)$", "weight": 1.0} -->

‣ \nowfnt@font@subsection6.3.5 Analysis: proof of Theorem 6.3 ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) can only hold if $\min_{s,a}\{Q^{\widehat{\pi}}(s,a)-\widehat{Q}(s,a)\}\geq 0$, which contradicts the previous assumption (6.36 is a lower bound on 𝑄^𝜋̂⁢(𝑠,𝑎). ‣ \nowfnt@font@subsection6.3.5 Analysis: proof of Theorem 6.3 ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")). Hence, in Case 2 as well, we have $Q^{\widehat{\pi}}(s,a)\geq\widehat{Q}(s,a)$.

<!-- chunk {"id": "body-0797", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: showing that $\\widehat{Q}(s,a)$ is a lower bound on $Q^{\\widehat{\\pi}}(s,a)$", "weight": 1.0} -->

Combining the two cases, we conclude that As an immediate consequence, for all $s\in{\mathcal{S}}$ we have

<!-- chunk {"id": "body-0798", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the value estimation error", "weight": 1.0} -->

We now turn to the value estimation error $V^{\star}(s)-V^{\widehat{\pi}}(s)$. Towards this, let us first make note of the following lower bound on $\widehat{V}$: for every $s\in{\mathcal{S}}$, Here, (i) follows from (6.27); (ii) utilizes the fixed point property (6.33 is a lower bound on 𝑄^𝜋̂⁢(𝑠,𝑎). ‣ \nowfnt@font@subsection6.3.5 Analysis: proof of Theorem 6.3 ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")); (iii) holds because, according to Lemma 6.4, and (iv) follows from Lemma 6.4 and (6.32).

<!-- chunk {"id": "body-0799", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the value estimation error", "weight": 1.0} -->

Combining (6.40) with the Bellman optimality equation where we recall the definition of $P^{\star}$ and $b^{\star}$ in (6.25).

<!-- chunk {"id": "body-0800", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the value estimation error", "weight": 1.0} -->

Since this relation holds for any distribution $\rho\in\Delta({\mathcal{S}})$, applying it recursively yields Here, to see why (i) holds, it suffices to note that $\lim_{i\to\infty}\gamma^{i}\rho^{\top}\big(P^{\star}\big)^{i}\big(V^{\star}-\widehat{V}\big)=0$ since $\gamma^{i}\to 0$ and $\|\rho^{\top}\big(P^{\star}\big)^{i}\|_{1}=1$ for all $i\geq 0$; and (ii) follows from the definition of the discounted occupancy measure $d^{\star}_{\rho}$ in (6.26) and (2.9b), equivalently expressed in matrix-vector form as Combine (6.43) with (6.39 is a lower bound on 𝑄^𝜋̂⁢(𝑠,𝑎).

<!-- chunk {"id": "body-0801", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the value estimation error", "weight": 1.0} -->

‣ \nowfnt@font@subsection6.3.5 Analysis: proof of Theorem 6.3 ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) to reach In words, the bound in (6.45) reduces the remaining statistical challenge to controlling the single quantity $\langle d_{\rho}^{\star},b^{\star}\rangle$, which is the main focus of the remainder of the proof.

<!-- chunk {"id": "body-0802", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4.1: contributions from ${\\mathcal{S}}^{\\mathsf{small}}$", "weight": 1.0} -->

First, consider any state $s\in{\mathcal{S}}^{\mathsf{small}}$. In view of the definition of $C^{\star}_{\rho}$ in (6.3. ‣ \nowfnt@font@paragraphKey parameters: single-policy concentrability. ‣ \nowfnt@font@section6.1 Problem formulation and challenges ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and the definition of ${\mathcal{S}}^{\mathsf{small}}$, Combining this bound with the following property (a direct consequence of the definition (6.19)) where the last inequality is valid since $\sum_{s\in{\mathcal{S}}^{\mathsf{small}}}d_{\rho}^{\star}(s)\leq 1$.

<!-- chunk {"id": "body-0803", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4.2: contributions from ${\\mathcal{S}}^{\\mathsf{large}}$", "weight": 1.0} -->

Next, consider any state $s\in{\mathcal{S}}^{\mathsf{large}}$. By the definition (6.19) of $b(s,a;V)$, we have provided that $c_{\mathsf{b}}$ is sufficiently large. Here, the last inequality follows from the fact that $N\geq N_{s,a}$ and the following property: which is a direct consequence of Lemmas 6.4 and 6.6.

<!-- chunk {"id": "body-0804", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4.2: contributions from ${\\mathcal{S}}^{\\mathsf{large}}$", "weight": 1.0} -->

Moreover, it is seen that where (i) follows from (6.30) and the definition of ${\mathcal{S}}^{\mathsf{large}}$, and (ii) arises from (6.3. ‣ \nowfnt@font@paragraphKey parameters: single-policy concentrability. ‣ \nowfnt@font@section6.1 Problem formulation and challenges ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")). Given that states satisfying $d_{\rho}^{\star}(s)=0$ make no contribution to $\langle d_{\rho}^{\star},b^{\star}\rangle$, it suffices to restrict attention to Substituting the above bound (6.50) into (6.49) gives We now control the weighted sums of $\alpha_{1}$ and $\alpha_{2}$.

<!-- chunk {"id": "body-0805", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4.2: contributions from ${\\mathcal{S}}^{\\mathsf{large}}$", "weight": 1.0} -->

Regarding $\alpha_{1}$, the Cauchy-Schwarz inequality tells us that To further bound the right-hand side of (6.52), we resort to the following lemma, whose proof is provided in Section 6.7.5.

<!-- chunk {"id": "body-0806", "role": "body", "section": "Remark 6.7", "weight": 1.0} -->

At a high level, Lemma 6.7 controls the weighted sum of the variance terms through a Bellman recursion, yielding the optimal horizon dependence. Its proof follows a variance-propagation argument similar in some sense to that used in the generative-model analysis in Section 3.3.4, which is essential for obtaining sharp horizon dependence.

<!-- chunk {"id": "body-0807", "role": "body", "section": "Remark 6.7", "weight": 1.0} -->

Taken together, Lemma 6.7 and inequality (6.52) yield where we have used $\gamma\geq 1/2$.

<!-- chunk {"id": "body-0808", "role": "body", "section": "Remark 6.7", "weight": 1.0} -->

Combining (6.54) and (6.55) with (6.51), we obtain for some large enough constant $c_{1}$, where (6.57) is a consequence of (6.23). ‣ \nowfnt@font@subsection6.3.4 Theoretical guarantees ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and the condition $\varepsilon\leq 1/(1-\gamma)$.

<!-- chunk {"id": "body-0809", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4.3: putting all this together", "weight": 1.0} -->

Combining the preceding bounds for ${\mathcal{S}}^{\mathsf{small}}$ and ${\mathcal{S}}^{\mathsf{large}}$ in (6.48) and (6.56), respectively, we arrive at Here, (i) and (iii) follow from the sample size condition (6.57), provided that $c_{\mathsf{b}}$ and $c_{1}$ are sufficiently large; and (ii) follows from the AM-GM inequality. Rearranging terms, we are left with which combined with (6.45) gives This taken collectively with the sample size condition (6.23). ‣ \nowfnt@font@subsection6.3.4 Theoretical guarantees ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) establishes the advertised result in Theorem 6.3).

<!-- chunk {"id": "body-0810", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4.3: putting all this together", "weight": 1.0} -->

‣ \nowfnt@font@subsection6.3.4 Theoretical guarantees ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"), provided that $c_{1}$ is sufficiently large.

<!-- chunk {"id": "body-0811", "role": "body", "section": "\\\\nowfnt@font@section6.4 Model-free offline RL", "weight": 1.0} -->

Thus far, we have demonstrated the effectiveness of the pessimism principle amid uncertainty in model-based offline RL in Section 6.3. Similar ideas can also be incorporated into model-free methods to address the challenges arising in the offline setting. Since such model-free approaches are generally statistically suboptimal, we provide only a brief introduction here, focusing primarily on the key ideas and underlying intuition rather than pursuing a treatment as detailed as that of the model-based counterpart. As before, for ease of presentation, our discussion focuses on the independent data model in (6.1); the extension to the Markovian data setting can be found in Yan et al..

<!-- chunk {"id": "body-0812", "role": "body", "section": "\\\\nowfnt@font@subsection6.4.1 Algorithm", "weight": 1.0} -->

We now describe how the pessimism principle can be incorporated into Q-learning, leading to the algorithm known as *pessimistic Q-learning*, or simply *LCB-Q*, proposed by Shi et al.; Yan et al.. As its name suggests, LCB-Q can be viewed as the offline counterpart of the Q-UCB algorithm introduced for online RL in Section 5.3.

<!-- chunk {"id": "body-0813", "role": "body", "section": "\\\\nowfnt@font@subsection6.4.1 Algorithm", "weight": 1.0} -->

Similar to the model-based counterpart, a central idea of LCB-Q is to incorporate lower confidence bounds into the iterative Q-learning procedure to account for uncertainty arising from limited data coverage. Specifically, throughout its execution, the algorithm maintains "pessimistic" estimates $Q^{{\sf lcb}}$ and $V^{{\sf lcb}}$ for the optimal Q-function and value function, respectively. At iteration $t$, the learner accesses the $t$-th sample $(s_{t},a_{t},s_{t}^{\prime})$ from the offline dataset $\mathcal{D}$. For notational convenience, let $n\coloneqq n(s_{t},a_{t})$ represent the number of visits to the state-action pair $(s_{t},a_{t})$ up to and including time $t$.

<!-- chunk {"id": "body-0814", "role": "body", "section": "\\\\nowfnt@font@subsection6.4.1 Algorithm", "weight": 1.0} -->

The vanilla Q-learning update is modified by incorporating a penalty term as follows: where $\eta_{n}$ and $b_{n}$ stand for the corresponding learning rate and penalty term used at the current iteration, respectively. The resulting estimates are called "pessimistic" because the penalty term deliberately shifts the Q-value updates downward, producing conservative estimates in the face of uncertainty. The corresponding value estimate is then updated according to where the additional maximization operation is introduced to preserve the monotonicity of the value updates. This procedure is run for a total number of $T$ iterations.

<!-- chunk {"id": "body-0815", "role": "body", "section": "\\\\nowfnt@font@subsection6.4.1 Algorithm", "weight": 1.0} -->

Clearly, the choices of the learning rates and the penalty terms play a pivotal role in determining both the convergence behavior and the statistical efficiency of this pessimistic variant of Q-learning. For concreteness, we adopt choices that closely resemble those used by the online Q-UCB algorithm (see Section 5.5). Specifically, given a confidence level $\delta\in$, define the effective horizon | | $$H\coloneqq\bigg\lceil\frac{4}{1-\gamma}\log\frac{SAT}{\delta}\bigg\rceil,$$ | | (6.59a) | | which corresponds to the effective horizon $(1-\gamma)^{-1}$ inflated by a logarithmic factor.

<!-- chunk {"id": "body-0816", "role": "body", "section": "\\\\nowfnt@font@subsection6.4.1 Algorithm", "weight": 1.0} -->

We then choose the learning rate | | as well as the Hoeffding-style penalty term | | | $$b_{n}=c_{\mathsf{b}}\sqrt{\frac{H\log\left(SAT/\delta\right)}{n\left(1-\gamma\right)^{2}}},$$ | | (6.59c) | where $c_{\mathsf{b}}>0$ is some universal constant.

<!-- chunk {"id": "body-0817", "role": "body", "section": "\\\\nowfnt@font@subsection6.4.1 Algorithm", "weight": 1.0} -->

The complete procedure is summarized in Algorithm 13.

<!-- chunk {"id": "body-0818", "role": "body", "section": "Remark 6.8", "weight": 1.0} -->

In Algorithm 13, the policy iterate $\widehat{\pi}$ is updated to be greedy w.r.t. the current Q-estimate $Q^{{\sf lcb}}$ only at the visited state $s_{t}$, and only when the corresponding value estimate strictly increases. This particular policy-update rule is adopted primarily to facilitate the analysis; other choices may also be used.

<!-- chunk {"id": "body-0819", "role": "body", "section": "Remark 6.8", "weight": 1.0} -->

1 input: offline dataset 𝒟, discount factor γ, reward function r, learning rates {ηt}, max iteration number T. 2 initialize $Q^{{\sf lcb}}(s,a)\leftarrow 0$, $V^{{\sf lcb}}(s)\leftarrow 0$, n(s, a) ← 0 for all (s, a) ∈ 𝒮 × 𝒜, and set π̂: 𝒮 → 𝒜 as an arbitrary deterministic policy. /* draw the t-th sample from 𝒟. */4 draw a fresh sample (st, at) ∼ db and st′ ∼ P(⋅ | st, at). 6 compute ηn and bn according to (6.59). /* pessimistic Q-learning updates.

<!-- chunk {"id": "body-0820", "role": "body", "section": "\\\\nowfnt@font@subsection6.4.2 Theoretical guarantees", "weight": 1.0} -->

Under the aforementioned choices of learning rate and penalty, the LCB-Q algorithm described in Algorithm 13 achieves the following, albeit suboptimal, statistical guarantee. This result was originally established by Yan et al..

<!-- chunk {"id": "body-0821", "role": "body", "section": "\\\\nowfnt@font@subsection6.4.3 Analysis: proof of Theorem 6.8). ‣ \\nowfnt@font@subsection6.4.2 Theoretical guarantees ‣ \\nowfnt@font@section6.4 Model-free offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective\")", "weight": 1.0} -->

This subsection presents the proof of Theorem 6.8). ‣ \nowfnt@font@subsection6.4.2 Theoretical guarantees ‣ \nowfnt@font@section6.4 Model-free offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective").

<!-- chunk {"id": "body-0822", "role": "body", "section": "\\\\nowfnt@font@paragraphNotation and auxiliary iterates", "weight": 1.0} -->

We adopt the following convenient notation: $(s_{t},a_{t},s_{t}^{\prime})$: the state-action-state transition tuple sampled at the $t$-th iteration; $Q_{t}(s,a)$ and $V_{t}(s)$ denote, respectively, $Q^{{\sf lcb}}\left(s,a\right)$ and $V^{{\sf lcb}}\left(s\right)$ at the end of the $t$-th iteration. $n_{t}(s,a)$: the cumulative number of visits to $(s,a)$ among the first $t$ iterations; $k_{i}(s,a)$: the time index at which $(s,a)$ is visited for the $i$-th time.

<!-- chunk {"id": "body-0823", "role": "body", "section": "\\\\nowfnt@font@paragraphNotation and auxiliary iterates", "weight": 1.0} -->

To facilitate the presentation of the analysis, we let $\pi_{t}$ denote the (deterministic) policy iterate $\widehat{\pi}$ maintained by the end of iteration $t$; more precisely, let $\pi_{0}:{\mathcal{S}}\to{\mathcal{A}}$ be the initial policy iterate, and define the subsequent policy iterate recursively such that for every $s\in{\mathcal{S}}$. Clearly, the final policy returned by Algorithm 13 is $\widehat{\pi}=\pi_{T}$.

<!-- chunk {"id": "body-0824", "role": "body", "section": "\\\\nowfnt@font@paragraphNotation and auxiliary iterates", "weight": 1.0} -->

We also use the notation $\eta_{i}^{n}$ introduced in (5.67). The corresponding learning-rate properties established in Lemma 5.17 continue to hold in the present setting. Moreover, a straightforward induction shows that Finally, throughout the proof, we use the shorthand notation

<!-- chunk {"id": "body-0825", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: recursion on Q-estimation errors", "weight": 1.0} -->

To begin, the lemma below establishes useful recursive relations concerning the Q-estimation errors.

<!-- chunk {"id": "body-0826", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: pessimism", "weight": 1.0} -->

Next, we establish the pessimism properties of the Q- and value estimates, showing that they are bounded above by the corresponding optimal Q- and value functions. This result can be viewed as the model-free counterpart of the pessimism property established for the model-based approach (see Step 2 in the proof of Theorem 6.3 ). ‣ \nowfnt@font@subsection6.3.4 Theoretical guarantees ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") in Section 6.3.5). The formal statement is given in the following lemma, whose proof is provided in Section 6.8.2.

<!-- chunk {"id": "body-0827", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: decomposing the suboptimality gap and introducing auxiliary sequences", "weight": 1.0} -->

Building on the recursion and pessimism properties established in the preceding steps, we now decompose the suboptimality gap into several terms that will be controlled separately. We begin with the following upper bound: with $\Delta_{t}$ defined in (6.71a), where the first inequality invokes the pessimism property in Lemma 6.10, and the second inequality comes from the monotonicity of $V_{t}$ in $t$. In view of the recursion (6.67) established in Lemma 6.9, we can deduce that where $\beta_{n}$ has been defined in (6.69).

<!-- chunk {"id": "body-0828", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: decomposing the suboptimality gap and introducing auxiliary sequences", "weight": 1.0} -->

Here, the first relation follows by combining (6.65) and the facts $V^{\star}(s)=Q^{\star}\big(s,\pi^{\star}(s)\big)$ and $V_{t}(s)\geq\max_{a}Q_{t}(s,a)\geq Q_{t}(s,\pi^{\star}(s))$, while the last inequality arises from Lemma 6.9. This leaves us with two terms to control: the first reflects the propagation of value-estimation errors through the dynamics induced by the optimal policy, whereas the second captures the cumulative effect of the penalty terms used to compensate for finite-sample uncertainty.

<!-- chunk {"id": "body-0829", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: decomposing the suboptimality gap and introducing auxiliary sequences", "weight": 1.0} -->

To analyze these terms, we introduce several auxiliary quantities. For each $j\geq 0$, set where we recall the definition of $P_{\pi}$ in (2.19). In addition, for every $j\geq 0$, set Equipped with the above set of notation, the original error bound (6.73) can be expressed as In the subsequent analysis, we will recursively propagate $\zeta$ through the dynamics induced by the optimal policy, which gives rise to five types of contributions that we bound separately.

<!-- chunk {"id": "body-0830", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: decomposing the suboptimality gap and introducing auxiliary sequences", "weight": 1.0} -->

Before proceeding, we briefly interpret the quantities defined above. At a high level, the first three sequences describe the propagation of the main error terms through the dynamics induced by the optimal policy: Each $\alpha_{j}$ (cf. (6.75a)) measures the cumulative value estimation error after propagation through $j$ steps of the MDP dynamics induced by the optimal policy; Each $\theta_{j}$ (cf. (6.75b)) is the penalty-related counterpart of $\alpha_{j}$, reflecting the influence of the penalties along the same dynamics; Each $\xi_{j}$ (cf. (6.75c)) accounts for the initialization error after $j+1$ such steps, reflecting the time shift introduced in the recursive analysis.

<!-- chunk {"id": "body-0831", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: decomposing the suboptimality gap and introducing auxiliary sequences", "weight": 1.0} -->

The remaining two sequences arise from replacing population-level quantities under the offline data distribution $d^{\mathsf{b}}$ with their empirical counterparts. More specifically, Each $\psi_{j}$ (cf. (6.75d)) captures the discrepancy between the value estimation error accumulated over the visits to each state-action pair and its corresponding importance-weighted contribution evaluated at the sampled state-action pairs. Thus, $\psi_{j}$ arises from regrouping the recursive error according to state-action visits.

<!-- chunk {"id": "body-0832", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: decomposing the suboptimality gap and introducing auxiliary sequences", "weight": 1.0} -->

Each $\phi_{j}$ (cf. (6.75e)) captures the statistical fluctuation in the one-step propagation of the value estimation error.

<!-- chunk {"id": "body-0833", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: recursion along the dynamics", "weight": 1.0} -->

The decomposition (6.76) leaves us with two terms to control. We begin with $\zeta$, and recursively propagate its error along the dynamics induced by the optimal policy. Recalling the definition (6.75d) of $\psi_{0}$ and $d_{0}(s,a)=\rho(s)\operatorname{\mathds{1}}\{a=\pi^{\star}(s)\}$ (see (6.74)), one has Roughly speaking, $\zeta$ is an importance-weighted, sample-based accumulation of propagated value estimation errors. Our strategy is to repeatedly replace such sample-based quantities by their one-step population counterpart under the optimal dynamics.

<!-- chunk {"id": "body-0834", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: recursion along the dynamics", "weight": 1.0} -->

To do so, let us first regroup the above sum according to visits to each state-action pair. Consider any $(s,a)$, whose contribution to the sum in (6.77) --- up to some multiplicative factor --- is given by It is seen from Lemma 5.17 that which combined with the fact that $\Delta_{t}\geq 0$ (see (6.71b)) gives Combining (6.78) and (6.79) and summing over $(s,a)$, we reach Substitution into (6.77) leads to where the last relation arises from the definition of $\phi_{0}$ (cf. (6.75e)).

<!-- chunk {"id": "body-0835", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: recursion along the dynamics", "weight": 1.0} -->

We now connect (6.80) with $\alpha_{1}$ (defined in (6.75a)). Since $\Delta_{t}\geq 0$ (see Lemma 6.10), one has where the last line is valid since Consequently, we can use the definition of $\xi_{0}$ (cf. (6.75c)) to show that Substitution into (6.80) leads to which combined with (6.76) yields Repeating similar calculations --- with $\rho^{\top}(P_{\pi^{\star}})^{j}$ in place of $\rho^{\top}$ --- allows us to derive recursively that, for all $j\geq 0$,

<!-- chunk {"id": "body-0836", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: bounding the terms separately", "weight": 1.0} -->

It remains to bound the five terms in (6.86) separately. Before continuing, we find it helpful to introduce the notation where the inequality follows immediately from the choice (6.59a) of $H$. Moreover, we single out the following lemma that will be used multiple times throughout the remaining proof.

<!-- chunk {"id": "body-0837", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 6: putting all this together", "weight": 1.0} -->

Recall that $C^{\star}_{\rho}\geq 1$. Putting (6.175), (6.176), (6.182), and (6.205) together with (6.85), we arrive at where the last relation arises from the condition on $T$ in (6.62). ‣ \nowfnt@font@subsection6.4.2 Theoretical guarantees ‣ \nowfnt@font@section6.4 Model-free offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")). Therefore, by (6.72) and the definition of $\alpha_{0}$ in (6.75a), one arrives at provided that the universal constant $c_{2}$ in the condition (6.62).

<!-- chunk {"id": "body-0838", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 6: putting all this together", "weight": 1.0} -->

‣ \nowfnt@font@subsection6.4.2 Theoretical guarantees ‣ \nowfnt@font@section6.4 Model-free offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) is sufficiently large.

<!-- chunk {"id": "body-0839", "role": "body", "section": "\\\\nowfnt@font@section6.5 Minimax lower bounds", "weight": 1.0} -->

While we have previously highlighted the sample optimality of the VI-LCB algorithm, a matching lower bound is still needed in order to rigorously establish its minimax optimality. We present such a result below, which serves as a benchmark for assessing the optimality or suboptimality of the offline RL algorithms developed in this chapter and more broadly in the literature.

<!-- chunk {"id": "body-0840", "role": "body", "section": "Remark 6.9", "weight": 1.0} -->

A sharp minimax lower bound under the single-policy clipped concentrability coefficient $C^{\star}_{\rho,\mathsf{clipped}}$, defined in (6.4), was established in Li et al.. Theorem 6.13 instead concerns the single-policy concentrability coefficient $C^{\star}_{\rho}$. Although the proof presented here is inspired by that work, it differs from the proof therein in several important respects.

<!-- chunk {"id": "body-0841", "role": "body", "section": "Remark 6.9", "weight": 1.0} -->

In words, Theorem 6.13 asserts that no algorithm can reliably identify an $\varepsilon$-optimal policy unless the sample size is at least on the order of As before, the proof relies on standard information-theoretic techniques, in particular a reduction to a multiple-hypothesis testing problem and an application of Fano's lemma. Taken together with Theorem 6.3). ‣ \nowfnt@font@subsection6.3.4 Theoretical guarantees ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"), this lower bound confirms the minimax optimality of model-based offline RL algorithms in terms of sample complexity, up to logarithmic factors.

<!-- chunk {"id": "body-0842", "role": "body", "section": "\\\\nowfnt@font@subsection6.5.1 Analysis: construction of hard problem instances", "weight": 1.0} -->

In this subsection, we construct a collection of hard instances that will be used in Section 6.5.2 to establish the minimax lower bound in Theorem 6.13. We assume throughout that

<!-- chunk {"id": "body-0843", "role": "body", "section": "\\\\nowfnt@font@paragraphConstruction of the hard MDPs", "weight": 1.0} -->

We introduce a class of MDPs parameterized by $\theta\in\Theta$, where $\Theta$ is a subset in $\{0,1\}^{S-1}$ to be specified shortly. Each MDP $\mathcal{M}_{\theta}$ consists of $S$ states and 2 actions: To facilitate the construction and its subsequent analysis, we introduce the following state distribution: where $C>2$ is some quantity to be specified later (in fact, as we will show shortly in (6.105), $C$ is within a factor of two of the single-policy concentrability coefficient $C^{\star}_{\rho}$).

<!-- chunk {"id": "body-0844", "role": "body", "section": "\\\\nowfnt@font@paragraphConstruction of the hard MDPs", "weight": 1.0} -->

With this distribution in place, we define the transition kernel $P_{\theta}$ of the MDP $\mathcal{M}_{\theta}$ as follows: Here, $p$ and $q$ are two parameters chosen as which, under the assumption (6.92), satisfy The reward function for each MDP $\mathcal{M}_{\theta}$ is taken to be Finally, we describe our choice of the parameter set $\Theta\subseteq\{0,1\}^{S-1}$. By virtue of the Gilbert-Varshamov lemma, one can construct a set $\Theta\subseteq\{0,1\}^{S-1}$ such that for every $\theta,\widetilde{\theta}\in\Theta$ obeying $\theta\neq\widetilde{\theta}$. In other words, the set $\Theta$ can be constructed to contain an exponentially large number of pairwise well-separated vectors, a property that will be important in the ensuing analysis.

<!-- chunk {"id": "body-0845", "role": "body", "section": "\\\\nowfnt@font@paragraphValue functions and optimal policies", "weight": 1.0} -->

We next compute the value functions of the constructed MDPs and identify their optimal policies. For notational clarity, for the MDP $\mathcal{M}_{\theta}$, we denote by $\pi_{\theta}^{\star}$ its optimal policy, and let $V_{\theta}^{\pi}$ and $V_{\theta}^{\star}$ denote, respectively, the value function of policy $\pi$ and the optimal value function in $\mathcal{M}_{\theta}$. The following lemma collects several useful properties of these value functions and optimal policies. The proof of this lemma is deferred to Section 6.9.1.

<!-- chunk {"id": "body-0846", "role": "body", "section": "\\\\nowfnt@font@paragraphConstruction of the batch dataset", "weight": 1.0} -->

Given any constructed MDP $\mathcal{M}_{\theta}$, we now generate a dataset consisting of $N$ i.i.d. samples $\{(s_{i},a_{i},s_{i}^{\prime})\}_{1\leq i\leq N}$ according to (6.1), where the data distribution satisfies with $\mu$ defined in (6.94). This distribution can be realized in $\mathcal{M}_{\theta}$ by executing the behavior policy $\pi^{\mathsf{b}}$ from the initial state distribution $\rho^{\mathsf{b}}$ given by Indeed, as will be shown in Section 6.9.3, $\mu$ is stationary under this behavior policy, which yields the occupancy distribution in (6.102).

<!-- chunk {"id": "body-0847", "role": "body", "section": "\\\\nowfnt@font@paragraphConstruction of the batch dataset", "weight": 1.0} -->

Moreover, we choose the test distribution $\rho$ as Then, as we shall justify in Section 6.9.3, the single-policy concentrability coefficient $C^{\star}_{\rho}$ of the dataset w.r.t. the constructed MDP $\mathcal{M}_{\theta}$ satisfies

<!-- chunk {"id": "body-0848", "role": "body", "section": "\\\\nowfnt@font@subsection6.5.2 Analysis: establishing the minimax lower bound", "weight": 1.0} -->

Equipped with the construction of hard instances in Section 6.5.1, we now establish the claimed minimax lower bound. Under the test distribution $\rho$ defined in (6.104), the suboptimality gap reduces to where $\widehat{\pi}$ denotes a policy estimate computed from the batch dataset. Thus, it suffices to control the aggregate suboptimality over the states $s>0$. In what follows, we let $\mathbb{P}_{\theta}$ denote the probability distribution under the MDP $\mathcal{M}_{\theta}$.

<!-- chunk {"id": "body-0849", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: converting $\\widehat{\\pi}$ into a parameter estimate for $\\theta$", "weight": 1.0} -->

At a high level, this step seeks to reduce policy learning to estimating the parameter $\theta$. Towards this end, consider first an arbitrary policy $\pi$. We claim that whose proof is postponed to Section 6.9.3. Since the optimal action at state $s$ is $\theta_{s}$ (see (6.101) in Lemma 6.14), the claim (6.106) indicates that every state where $\pi$ chooses a suboptimal action contributes a nontrivial amount to the overall suboptimality gap.

<!-- chunk {"id": "body-0850", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: converting $\\widehat{\\pi}$ into a parameter estimate for $\\theta$", "weight": 1.0} -->

Now suppose that a policy estimator $\widehat{\pi}$ achieves Then (6.106) and $\pi_{\theta}^{\star}(\theta_{s}\,|\,s)=1$ (see Lemma 6.14) imply that, with probability at least $3/4$, Let us convert $\widehat{\pi}$ into an estimator of $\theta$ by defining with ties broken deterministically.

<!-- chunk {"id": "body-0851", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: converting $\\widehat{\\pi}$ into a parameter estimate for $\\theta$", "weight": 1.0} -->

As it turns out, $\widehat{\theta}$ is a good estimator of $\theta$ in the sense that To justify (6.110), note that for any $\widetilde{\theta}\in\Theta$ with $\widetilde{\theta}\neq\theta$, one necessarily has where the first inequality holds by the triangle inequality, the penultimate line arises since $\pi^{\star}_{\theta}(\theta_{s}\,|\,s)=1$ (see Lemma 6.14), and the last line comes from the properties (6.99) about $\Theta$. It then follows that Thus far, we have shown that a policy estimator satisfying (6.107) yields an estimator of $\theta$ satisfying (6.110). In the ensuing steps, we will show that (6.110) is information-theoretically impossible without more samples, thus leading to contradiction.

<!-- chunk {"id": "body-0852", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: probability of error in testing multiple hypotheses", "weight": 1.0} -->

We now turn attention to the task of recovering $\theta$, which is a $|\Theta|$-ary hypothesis testing problem. Consider the minimax probability of error where the infimum is taken over all tests $\psi$ (constructed based on the batch dataset). Let $\mu^{\mathsf{b},\theta}$ denote the distribution of one observed transition $(s_{i},a_{i},s_{i}^{\prime})$ under $\mathcal{M}_{\theta}$, meaning that As in the lower-bound analyses in previous chapters, we connect the difficulty of this testing problem with the KL divergences between the data distributions induced by different hypotheses.

<!-- chunk {"id": "body-0853", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: probability of error in testing multiple hypotheses", "weight": 1.0} -->

Consider any reference hypothesis $\theta_{0}\in\Theta$. Since the $N$ samples are independently generated, applying Fano's lemma (i.e., Lemma 2.10. ‣ \nowfnt@font@section2.5 Minimax lower bounds for multi-hypothesis testing ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")(ii)) with $M=|\Theta|-1$ yields where the first inequality uses the tensorization property of KL divergence for independent samples (see Lemma 2.12). It remains to bound the one-sample KL divergence between $\mu^{\mathsf{b},\theta}$ and $\mu^{\mathsf{b},\widetilde{\theta}}$.

<!-- chunk {"id": "body-0854", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: bounding the one-sample KL divergence", "weight": 1.0} -->

Recall from (6.102) that $d^{\mathsf{b}}(s,a)=\mu(s)/2$. By the factorization of the one-sample distribution, we have where the last equality follows since the transition kernels at state $0$ do not depend on $\theta$. The lemma below bounds the KL divergences appearing in (6.114); the proof is provided in Section 6.9.2.

<!-- chunk {"id": "body-0855", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: putting all pieces together", "weight": 1.0} -->

Consequently, if $N\leq\frac{c_{2}C_{\rho}^{\star}S}{(1-\gamma)^{3}\varepsilon^{2}}$ for some sufficiently small constant $c_{2}>0$, then substituting (6.116) into (6.113) and using (6.99) imply, for $S>12$, that On the other hand, if a policy estimator satisfying (6.107) existed for every $\theta\in\Theta$, then Step 1 would produce an estimator $\widehat{\theta}$ satisfying thus resulting in contradiction. This proves the claimed minimax lower bound.

<!-- chunk {"id": "body-0856", "role": "body", "section": "\\\\nowfnt@font@section6.6 Extension: finite-horizon nonstationary MDPs", "weight": 1.0} -->

We now provide a brief discussion of how the pessimism principle can be applied to finite-horizon nonstationary MDPs, covering both model-based and model-free approaches. Since the key ideas largely parallel those developed for the infinite-horizon setting, our treatment here is intentionally concise. We refer the interested reader to Li et al.; Shi et al. for more comprehensive treatments and detailed analyses of the model-based and model-free approaches, respectively.

<!-- chunk {"id": "body-0857", "role": "body", "section": "\\\\nowfnt@font@subsection6.6.1 Problem setting", "weight": 1.0} -->

We begin by describing the problem setup.

<!-- chunk {"id": "body-0858", "role": "body", "section": "\\\\nowfnt@font@paragraphOffline dataset", "weight": 1.0} -->

Suppose that we are given access to a batch dataset $\mathcal{D}$, containing a collection of $K$ independent sample trajectories generated by a behavior policy $\pi^{\mathsf{b}}=\{\pi^{\mathsf{b}}_{h}\}_{1\leq h\leq H}$ starting from an initial state distribution $\rho^{\mathsf{b}}$. More specifically, the $k$-th sample trajectory ($1\leq k\leq K$) is a sequence generated by executing the behavior policy $\pi^{\mathsf{b}}$ in the underlying MDP according to for every $1\leq h\leq H$. In addition to the dataset $\mathcal{D}$, the learner is assumed to have full access to the reward function.

<!-- chunk {"id": "body-0859", "role": "body", "section": "\\\\nowfnt@font@paragraphOffline dataset", "weight": 1.0} -->

For notational convenience, we introduce the shorthand notation for the occupancy measures induced by the behavior policy $\pi^{\mathsf{b}}$: $\forall(s,a,h)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]$, Note that the initial state distribution $\rho^{\mathsf{b}}$ underlying the offline data set does not necessarily coincide with the test distribution $\rho$ used for performance evaluation.

<!-- chunk {"id": "body-0860", "role": "body", "section": "\\\\nowfnt@font@paragraphKey parameter", "weight": 1.0} -->

Akin to Definition 6.1. ‣ \nowfnt@font@paragraphKey parameters: single-policy concentrability. ‣ \nowfnt@font@section6.1 Problem formulation and challenges ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"), we introduce below the notion of single-policy concentrability tailored to finite-horizon MDPs.

<!-- chunk {"id": "body-0861", "role": "body", "section": "\\\\nowfnt@font@paragraphGoal", "weight": 1.0} -->

Given the offline dataset $\mathcal{D}$, the objective is to efficiently learn a policy $\widehat{\pi}$ that attains near-optimal statistical performance. More specifically, for a prescribed test distribution $\rho\in\Delta({\mathcal{S}})$ and a target accuracy level $\varepsilon\in(0,H]$, we aim to design a learning algorithm that guarantees, with high probability, while requiring as few samples from the dataset as possible.

<!-- chunk {"id": "body-0862", "role": "body", "section": "\\\\nowfnt@font@subsection6.6.2 Model-based algorithm", "weight": 1.0} -->

As in the discounted infinite-horizon setting, minimax-optimal sample complexity in the offline data setting (6.118) is achieved by model-based methods. In the sequel, we briefly describe a simple pessimistic variant of the model-based algorithm.

<!-- chunk {"id": "body-0863", "role": "body", "section": "\\\\nowfnt@font@paragraphThe VI-LCB algorithm for finite-horizon MDPs", "weight": 1.0} -->

The algorithm first constructs an empirical transition kernel $\widehat{P}$ from the offline dataset $\mathcal{D}$. Based on this estimated model, the VI-LCB algorithm maintains estimates of the value functions $\{\widehat{V}_{h}^{{\sf lcb}}\}_{1\leq h\leq H}$ and Q-functions $\{\widehat{Q}_{h}^{{\sf lcb}}\}_{1\leq h\leq H}$, and proceeds backward from $h=H$ to $h=1$ in the spirit of classical dynamic programming, with the terminal value $\widehat{V}_{H+1}^{{\sf lcb}}=0$. Specifically, the updates take the form: and $b_{h}(s,a;V)\geq 0$ denotes some penalty function that is decreasing in $N_{h}(s,a)$, the number of times the tuple $(s,a,h)$ is sampled.

<!-- chunk {"id": "body-0864", "role": "body", "section": "\\\\nowfnt@font@paragraphThe VI-LCB algorithm for finite-horizon MDPs", "weight": 1.0} -->

The output policy $\widehat{\pi}$ is then chosen greedily with respect to the estimated Q-functions: In essence, the VI-LCB algorithm performs value iteration on the empirical model $\widehat{P}$, while incorporating lower-confidence penalty terms ${b_{h}(s,a;V)}$ into each Bellman update to enforce pessimism.

<!-- chunk {"id": "body-0865", "role": "body", "section": "\\\\nowfnt@font@paragraphThe VI-LCB algorithm for finite-horizon MDPs", "weight": 1.0} -->

To more effectively capture the variance structure of the underlying MDP, it is, as before, advantageous to adopt a Bernstein-style penalty. Concretely, for all $(s,a,h)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]$, Here, $\mathsf{Var}_{\widehat{P}_{s,a,h}}(V)$ denotes the variance of the vector $V\in\mathbb{R}^{S}$ under the distribution $\widehat{P}_{s,a,h}$.

<!-- chunk {"id": "body-0866", "role": "body", "section": "\\\\nowfnt@font@paragraphThe VI-LCB algorithm for finite-horizon MDPs", "weight": 1.0} -->

It is worth noting that, in order to establish provable sample optimality, Li et al. further developed a refined variant of the above model-based offline RL method, based on a two-fold sample splitting procedure that helps decouple complicated statistical dependency arising along each sample trajectory. We omit these technical details for brevity and refer interested readers to Li et al. for in-depth discussion.

<!-- chunk {"id": "body-0867", "role": "body", "section": "\\\\nowfnt@font@paragraphTheoretical guarantees", "weight": 1.0} -->

The following theorem establishes the sample complexity guarantee for a variant of the aforementioned VI-LCB algorithm for finite-horizon MDPs, paralleling the guarantee in Theorem 6.3 ). ‣ \nowfnt@font@subsection6.3.4 Theoretical guarantees ‣ \nowfnt@font@section6.3 Model-based offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") for discounted infinite-horizon MDPs.

<!-- chunk {"id": "body-0868", "role": "body", "section": "\\\\nowfnt@font@subsection6.6.3 Model-free algorithm", "weight": 1.0} -->

Next, we briefly describe how the LCB-Q algorithm introduced in Section 6.4 can be adapted to the finite-horizon setting.

<!-- chunk {"id": "body-0869", "role": "body", "section": "\\\\nowfnt@font@paragraphThe LCB-Q algorithm for finite-horizon MDPs", "weight": 1.0} -->

For each trajectory $k=1,\ldots,K$, the LCB-Q algorithm updates a single entry in the Q-estimate at each step $h$ using the observed transition tuple $(s_{h}^{k},a_{h}^{k},s_{h+1}^{k})$. In particular, it employs a modified Q-learning update equipped with a pessimistic penalty term as follows: Here, $\eta_{n}$ denotes the learning rate, depending on the number of times $n$ that the state-action pair $(s_{h}^{k},a_{h}^{k})$ has been visited at step $h$, with a common choice being $\eta_{n}=\frac{H+1}{H+n}$.

<!-- chunk {"id": "body-0870", "role": "body", "section": "\\\\nowfnt@font@paragraphThe LCB-Q algorithm for finite-horizon MDPs", "weight": 1.0} -->

The penalty term $b_{n}>0$ is chosen to measure the uncertainty of the corresponding Q-estimate and implement pessimism in the face of uncertainty; for instance, a Hoeffding-style penalty term takes the form The algorithm then outputs a policy estimate $\widehat{\pi}$ obtained by acting greedily with respect to the Q-function estimate $Q^{{\sf lcb}}$.

<!-- chunk {"id": "body-0871", "role": "body", "section": "\\\\nowfnt@font@paragraphThe LCB-Q algorithm for finite-horizon MDPs", "weight": 1.0} -->

The resulting algorithm is a single-pass procedure, requiring only one sweep through the offline dataset. It enjoys the following statistical guarantees.

<!-- chunk {"id": "body-0872", "role": "body", "section": "\\\\nowfnt@font@subsection6.7.1 Proof of Lemma 6.2", "weight": 1.0} -->

For notational convenience, for any $Q,Q_{1},Q_{2}\in\mathbb{R}^{SA}$, define their induced value functions by for all $s\in{\mathcal{S}}$. Unless otherwise noted, we assume throughout this subsection that In the sequel, we first establish two useful properties of the operator $\widehat{\mathcal{T}}_{\mathsf{pe}}$ (cf. (6.16)). To this end, we find it helpful to define its unclipped counterpart $\widetilde{\mathcal{T}}_{\mathsf{pe}}$ such that: for any $(s,a)$, then according to the definition (6.16),

<!-- chunk {"id": "body-0873", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of monotonicity", "weight": 1.0} -->

We begin by establishing the monotonicity of the unclipped operator $\widetilde{\mathcal{T}}_{\mathsf{pe}}$, namely, Since the mapping $x\mapsto\max\{x,0\}$ is nondecreasing, this immediately implies that $\widehat{\mathcal{T}}_{\mathsf{pe}}$ is also monotone.

<!-- chunk {"id": "body-0874", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of monotonicity", "weight": 1.0} -->

To prove (6.129), consider any given $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, and regard $\widetilde{\mathcal{T}}_{\mathsf{pe}}(Q)(s,a)$ as a function of $V$. It suffices to show that this function is coordinate-wise nondecreasing in $V$. Recall the definition of $b(s,a;V)$ in (6.19), namely, For any given $(s,a)$, we look at the following three cases separately.

<!-- chunk {"id": "body-0875", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of monotonicity", "weight": 1.0} -->

Case 1: $\max\{b_{1},b_{2}\}>\frac{1}{1-\gamma}$. In this case, the penalty term simplifies to which is independent of $V$. Hence, for any $s^{\prime}\in{\mathcal{S}}$, Case 2: $b_{1}<b_{2}<\frac{1}{1-\gamma}$. In this case, we have which is again independent of $V$. Thus the same calculation yields the same result as Case 1.

<!-- chunk {"id": "body-0876", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of monotonicity", "weight": 1.0} -->

Case 3: $b_{2}<b_{1}<\frac{1}{1-\gamma}$. As an immediate consequence of $b_{2}<b_{1}$, one has In this case, the penalty term depends on $V$ as follows: For any $s^{\prime}\in{\mathcal{S}}$, differentiating the penalty term gives where (i) follows from (6.130), (ii) holds since $V(s^{\prime})-\widehat{P}_{s,a}V\leq\frac{1}{1-\gamma}$, and (iii) results from $\gamma\geq 1/2$. Consequently, The only points not covered by the preceding three cases lie on the switching boundaries At these points, the penalty function may not be differentiable. Nevertheless, $\widetilde{\mathcal{T}}_{\mathsf{pe}}(Q)(s,a)$ is continuous and piecewise differentiable as a function of $V$.

<!-- chunk {"id": "body-0877", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of monotonicity", "weight": 1.0} -->

Along any coordinate-wise line segment, its derivative is nonnegative at every differentiability point, by the three cases above. It follows that the function is nondecreasing along the entire line segment, including across the switching boundaries. Therefore, $\widetilde{\mathcal{T}}_{\mathsf{pe}}(Q)(s,a)$ is coordinate-wise nondecreasing in $V$.

<!-- chunk {"id": "body-0878", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of monotonicity", "weight": 1.0} -->

Finally, $Q\leq\widetilde{Q}$ implies $V(s)\leq\widetilde{V}(s)$ for every $s\in{\mathcal{S}}$, which proves (6.129).

<!-- chunk {"id": "body-0879", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of $\\gamma$-contraction", "weight": 1.0} -->

Then we have Here, (i) follows from $Q_{1}\leq Q_{2}+c1_{SA}$ and the monotonicity of $\widetilde{\mathcal{T}}_{\mathsf{pe}}$; (ii) holds since the penalty $b(s,a;V)$ (cf. (6.19)) is invariant under constant shifts of the value function $V$, as $\mathsf{Var}_{\widehat{P}_{s,a}}(V)=\mathsf{Var}_{\widehat{P}_{s,a}}(V+c\cdot 1_{S})$. Clearly, this inequality continues to hold if we swap $Q_{1}$ and $Q_{2}$. As a result, we arrive at Since the mapping $x\mapsto\max\{x,0\}$ is $1$-Lipschitz, it follows immediately that

<!-- chunk {"id": "body-0880", "role": "body", "section": "\\\\nowfnt@font@paragraphFixed point of $\\widehat{\\mathcal{T}}_{\\mathsf{pe}}$", "weight": 1.0} -->

We now turn to the existence and uniqueness of the fixed point of $\widehat{\mathcal{T}}_{\mathsf{pe}}$. For any $0\leq Q\leq\frac{1}{1-\gamma}1_{SA}$, the definition (6.16) of $\widehat{\mathcal{T}}_{\mathsf{pe}}$ ensures that Define the following sequence recursively: By the contraction property (6.131), the standard proof for the Banach fixed-point theorem (e.g., Agarwal et al.) guarantees that $Q^{(t)}$ converges to some point $Q^{(\infty)}$ as $t\rightarrow\infty$.

<!-- chunk {"id": "body-0881", "role": "body", "section": "\\\\nowfnt@font@paragraphFixed point of $\\widehat{\\mathcal{T}}_{\\mathsf{pe}}$", "weight": 1.0} -->

Moreover, suppose that there exists another point $\widetilde{Q}$ obeying $\widetilde{Q}=\widehat{\mathcal{T}}_{\mathsf{pe}}\big(\widetilde{Q}\big)$, which clearly satisfies $\widetilde{Q}\geq 0$. If $\|\widetilde{Q}\|_{\infty}>\frac{1}{1-\gamma}$, then resulting in contradiction. Hence, every fixed point must satisfy $0\leq\widetilde{Q}\leq\frac{1}{1-\gamma}1_{SA}$. The $\gamma$-contraction property (6.131) implies that Given that $\gamma<1$, it follows immediately that $\widetilde{Q}=Q^{(\infty)}$, thereby confirming the uniqueness of the fixed point of $\widehat{\mathcal{T}}_{\mathsf{pe}}$.

<!-- chunk {"id": "body-0882", "role": "body", "section": "\\\\nowfnt@font@paragraphFixed point of $\\widehat{\\mathcal{T}}_{\\mathsf{pe}}$", "weight": 1.0} -->

From now, we shall denote this unique fixed point by $\widehat{Q}_{\mathsf{pe}}^{\star}$.

<!-- chunk {"id": "body-0883", "role": "body", "section": "\\\\nowfnt@font@paragraphConvergence properties", "weight": 1.0} -->

We now establish the advertised convergence properties of the iterates. Since $Q_{0}=0\leq\widehat{Q}_{\mathsf{pe}}^{\star}$, the monotonicity of $\widehat{\mathcal{T}}_{\mathsf{pe}}$ gives Repeat the same argument to yield Furthermore, applying the contraction property (6.131) recursively gives where the last inequality follows from $Q_{0}=0$ and $\|\widehat{Q}_{\mathsf{pe}}^{\star}\|_{\infty}\leq 1/(1-\gamma)$.

<!-- chunk {"id": "body-0884", "role": "body", "section": "\\\\nowfnt@font@paragraphConvergence properties", "weight": 1.0} -->

Finally, the remaining claim (6.21) follows immediately by taking the right-hand side of (6.132) to be no larger than $1/N$. This completes the proof of this lemma.

<!-- chunk {"id": "body-0885", "role": "body", "section": "\\\\nowfnt@font@subsection6.7.2 Proof of Lemma 6.4", "weight": 1.0} -->

With (6.27) in place, it is straightforward to obtain Next, we turn to the claim (6.28b). When $N_{s,a}=0$, the claim follows immediately from the convention $b(s,a;V)=1/(1-\gamma)+5/N$. We may therefore assume below that $N_{s,a}>0$. Given the proximity of $\widehat{V}$ and $\widehat{V}^{\star}_{\mathsf{pe}}$, we can apply Lemma 2.2 to bound the difference of the corresponding variance terms as follows: In view of the definition of $b(s,a;V)$ in (6.19), we know that if at least one of the following variance terms is not too small, i.e., where (i) results from (6.134), and (ii) holds due to (6.133).

<!-- chunk {"id": "body-0886", "role": "body", "section": "\\\\nowfnt@font@subsection6.7.2 Proof of Lemma 6.4", "weight": 1.0} -->

Additionally, if condition (6.134) is not satisfied, then one clearly has $b\big(s,a;\widehat{V}_{\mathsf{pe}}^{\star}\big)=b\big(s,a;\widehat{V}\big)$ according to the definition (6.19). In summary, in all cases the advertised bound (6.28b) holds true.

<!-- chunk {"id": "body-0887", "role": "body", "section": "\\\\nowfnt@font@subsection6.7.3 Proof of Lemma 6.5", "weight": 1.0} -->

For notational convenience, define We divide the proof into two cases.

<!-- chunk {"id": "body-0888", "role": "body", "section": "\\\\nowfnt@font@subsection6.7.3 Proof of Lemma 6.5", "weight": 1.0} -->

First, consider the case where $Nd^{\mathsf{b}}(s,a)<8L$. In this case, and hence (6.29) holds deterministically.

<!-- chunk {"id": "body-0889", "role": "body", "section": "\\\\nowfnt@font@subsection6.7.3 Proof of Lemma 6.5", "weight": 1.0} -->

It remains to consider the collection of state-action pairs: For any fixed $(s,a)\in\mathcal{N}_{\mathsf{large}}$, the count $N_{s,a}$ is a binomial random variable with mean $Nd^{\mathsf{b}}(s,a)$. Then invoking the Chernoff-type bound in Lemma 2.7 yields Moreover, since $\sum_{s,a}d^{\mathsf{b}}(s,a)=1$, the cardinality of $\mathcal{N}_{\mathsf{large}}$ satisfies Applying a union bound to (6.136), we conclude that, with probability at least $1-\delta$, simultaneously for all $(s,a)\in\mathcal{N}_{\mathsf{large}}$.

<!-- chunk {"id": "body-0890", "role": "body", "section": "\\\\nowfnt@font@subsection6.7.3 Proof of Lemma 6.5", "weight": 1.0} -->

Combining the two cases establishes (6.29).

<!-- chunk {"id": "body-0891", "role": "body", "section": "\\\\nowfnt@font@subsection6.7.4 Proof of Lemma 6.6", "weight": 1.0} -->

If $N_{s,a}=0$, then the desired inequalities hold trivially. It therefore suffices to focus on the case where $N_{s,a}>0$. We begin by recording a key Bernstein-style result, whose proof is deferred to Section 6.7.6.

<!-- chunk {"id": "body-0892", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing auxiliary state-absorbing MDPs", "weight": 1.0} -->

For each state $s\in{\mathcal{S}}$ and each scalar $u\geq 0$, we construct an auxiliary MDP $\widehat{\mathcal{M}}^{s,u}$ that coincides with the empirical MDP $\widehat{\mathcal{M}}=({\mathcal{S}},{\mathcal{A}},\widehat{P},r,\gamma)$ except in state $s$.

<!-- chunk {"id": "body-0893", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing auxiliary state-absorbing MDPs", "weight": 1.0} -->

More precisely, the transition kernel of $\widehat{\mathcal{M}}^{s,u}$, denoted by $P^{s,u}$, is defined as and the reward function of $\widehat{\mathcal{M}}^{s,u}$, denoted by $r^{s,u}$, is defined as Thus, $\widehat{\mathcal{M}}^{s,u}$ makes state $s$ absorbing and replaces its reward by $u$, thereby removing any dependence on the empirical transition vectors $\{\widehat{P}_{s,a}\}_{a\in{\mathcal{A}}}$.

<!-- chunk {"id": "body-0894", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 1: constructing auxiliary state-absorbing MDPs", "weight": 1.0} -->

Further, we define the pessimistic Bellman operator $\widehat{\mathcal{T}}_{\mathsf{pe}}^{s,u}$ associated with the auxiliary MDP $\widehat{\mathcal{M}}^{s,u}$ such that, for every $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, where the penalty term is chosen as

<!-- chunk {"id": "body-0895", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: connecting empirical and auxiliary MDPs", "weight": 1.0} -->

Consider any $a\in{\mathcal{A}}$. Since $P^{s,u}(\cdot\,|\,s,a)$ has only one nonzero entry, which equals $1$, we have $\mathsf{Var}_{P^{s,u}(\cdot\,|\,s,a)}(V)=0$ for every $V$ and every $u$. Therefore, Consequently, it follows that, in state $s$, where the third identity follows from the choice (6.140) of $u^{\star}$ together with (6.141).

<!-- chunk {"id": "body-0896", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: connecting empirical and auxiliary MDPs", "weight": 1.0} -->

Next, consider any $s^{\prime}\neq s$ and any $a\in{\mathcal{A}}$. By construction of the auxiliary MDP, we have where the last equality uses the fact that $\widehat{Q}_{\mathsf{pe}}^{\star}$ represents a fixed point of $\widehat{\mathcal{T}}_{\mathsf{pe}}$ (cf. (6.16)).

<!-- chunk {"id": "body-0897", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: connecting empirical and auxiliary MDPs", "weight": 1.0} -->

The preceding two identities suggest that $\widehat{V}_{\mathsf{pe}}^{\star}$ satisfies the pessimistic Bellman equations of the auxiliary MDP. We now formalize it by constructing the corresponding fixed point. Specifically, define the candidate Q-function $\widehat{Q}_{s,u^{\star}}^{\star}$ as follows: Denote by $\widehat{V}_{s,u^{\star}}^{\star}$ the value function induced by this candidate Q-function. For every $s^{\prime}\neq s$, its definition gives Consequently, we arrive at $\widehat{V}_{s,u^{\star}}^{\star}=\widehat{V}_{\mathsf{pe}}^{\star}$.

<!-- chunk {"id": "body-0898", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 2: connecting empirical and auxiliary MDPs", "weight": 1.0} -->

It remains to verify that the candidate Q-function is indeed a fixed point. In state $s$, the first case in (6.144), together with $P^{s,u^{\star}}(s^{\prime}\,|\,s,a)=\mathds{1}\{s^{\prime}=s\}$, gives For every state $s^{\prime}\neq s$, it follows from (6.143) that Therefore, we have justified that which proves that $\widehat{Q}_{s,u^{\star}}^{\star}$ is a fixed point of the auxiliary pessimistic Bellman operator and that its induced value function is precisely $\widehat{V}_{\mathsf{pe}}^{\star}$.

<!-- chunk {"id": "body-0899", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: building a covering set", "weight": 1.0} -->

Fix any $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$ with $N_{s,a}>0$. We discretize the possible range of $u^{\star}$ using a grid with resolution $1/N$, so that the concentration bound in Lemma 6.18 can be applied uniformly over a finite collection of auxiliary MDPs. and construct the covering set We first verify that this grid contains a point within $1/N$ of $u^{\star}$. By the definition (6.140) of $u^{\star}$, one has $u^{\star}\geq 5/N$.

<!-- chunk {"id": "body-0900", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: building a covering set", "weight": 1.0} -->

Moreover, since $(1-\gamma)\widehat{V}_{\mathsf{pe}}^{\star}(s)\leq 1$, it is readily seen that Therefore, there exists $u_{0}\in\mathcal{U}_{\textsf{cover}}$ such that The choice of $u_{\mathsf{max}}$ also ensures that the fixed points associated with the auxiliary MDPs remain well bounded. Indeed, in state $s$, property (6.141) implies that, for every $u\in\mathcal{U}_{\textsf{cover}}$ and every action $a^{\prime}$, Since the immediate rewards in states $s^{\prime}\neq s$ also lie in $$, the operator $\widehat{\mathcal{T}}_{\mathsf{pe}}^{s,u}$ maps into itself.

<!-- chunk {"id": "body-0901", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: building a covering set", "weight": 1.0} -->

For each $u\in\mathcal{U}_{\textsf{cover}}$, construct the auxiliary MDP $\widehat{\mathcal{M}}^{s,u}$ as in Step 1. Since $\widehat{V}_{s,u}^{\star}$ is independent of $\widehat{P}_{s,a}$ (conditional on the visitation counts $\{N_{s,a}\}$), applying Lemma 6.18 and taking a union bound over $u\in\mathcal{U}_{\textsf{cover}}$ (using the cardinality bound (6.146b)) yields that: for each fixed $(s,a)$ with $N_{s,a}>0$, with probability at least $1-\delta/N$ one has simultaneously for all $u\in\mathcal{U}_{\textsf{cover}}$.

<!-- chunk {"id": "body-0902", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 3: building a covering set", "weight": 1.0} -->

Since there are at most $N$ state-action pairs satisfying $N_{s,a}>0$, a further union bound over all these pairs reveals that, with probability at least $1-\delta$, the bounds in (6.149) hold uniformly for all $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$ satisfying $N_{s,a}>0$ and all $u$ from the associated covering set $\mathcal{U}_{\textsf{cover}}$.

<!-- chunk {"id": "body-0903", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: a covering argument", "weight": 1.0} -->

In this step, we work on the high-probability event (6.149). By the construction in Step 3, there exists some $u_{0}\in\mathcal{U}_{\textsf{cover}}$ such that $|u_{0}-u^{\star}|\leq 1/N$. By the construction of the MDP $\widehat{\mathcal{M}}^{s,u}$ and the operator in (6.139), we have for any $Q\in\mathbb{R}^{SA}$. Consequently, the $\gamma$-contraction property of the operator gives Rearranging terms immediately gives We next use this perturbation bound to compare the corresponding variance terms.

<!-- chunk {"id": "body-0904", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 4: a covering argument", "weight": 1.0} -->

As a result, we arrive at The same argument also applies with $P_{s,a}$ replaced by $\widehat{P}_{s,a}$, yielding With these perturbation bounds in place, we can use the triangle inequality to show that Here, (i) arises from (6.145); (ii) follows since, according to (6.150), and (iii) comes from (6.152) and (6.149a), which implies where the last step uses $N\geq N_{s,a}$. Similarly, one can also use (6.145) to obtain where (i) results from (6.149b) and (6.152), (ii) follows from (6.151), and (iii) uses $N\geq N_{s,a}$.

<!-- chunk {"id": "body-0905", "role": "body", "section": "\\\\nowfnt@font@paragraphStep 5: extending the bounds to $\\widetilde{V}$", "weight": 1.0} -->

Now consider any $\widetilde{V}$ satisfying For notational convenience, define Since $(1-\gamma)\delta\leq 1$, we have Invoking (6.153) and using (6.155), we obtain Moreover, the triangle inequality gives where the second inequality follows from The same variance-perturbation argument used to establish (6.152) yields Combining (6.156), (6.157) and (6.159), we arrive at The other desired inequality, (6.31b), follows analogously by combining (6.154) with the variance perturbation bound (6.158).

<!-- chunk {"id": "body-0906", "role": "body", "section": "\\\\nowfnt@font@subsection6.7.5 Proof of Lemma 6.7", "weight": 1.0} -->

Recall the definition of $P^{\star}$ and $b^{\star}$ in (6.25). We first make the observation that Here, (i) arises from $b^{\star}\geq 0$ and $\widehat{V}+\gamma P^{\star}\widehat{V}\geq 0$; (ii) follows from together with the fact that $\widehat{V}-\gamma P^{\star}\widehat{V}+2b^{\star}\geq 0$, which has been verified in (6.40).

<!-- chunk {"id": "body-0907", "role": "body", "section": "\\\\nowfnt@font@subsection6.7.5 Proof of Lemma 6.7", "weight": 1.0} -->

With this observation in mind, we can demonstrate that Here, (i) follows from the variance identity (2.22); (ii) arises from (6.161); (iii) uses $\gamma<1$; (iv) is a direct consequence of the matrix-vector representation (6.44); and (v) follows from $\|\rho\|_{1}=1$ and $\|\widehat{V}\|_{\infty}\leq 1/(1-\gamma)$.

<!-- chunk {"id": "body-0908", "role": "body", "section": "\\\\nowfnt@font@subsection6.7.6 Proof of Lemma 6.18", "weight": 1.0} -->

In this subsection, we prove Lemma 6.18 using the concentration inequalities developed in Section 2.4. We consider any given $(s,a)$ obeying $N_{s,a}>0$.

<!-- chunk {"id": "body-0909", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of inequality (6.138a)", "weight": 1.0} -->

If $0<N_{s,a}<5\log\frac{1}{\delta}$, then we can immediately see that and hence the claim (6.138a) is valid. As a result, it suffices to look at the case where Applying the empirical Bernstein inequality (cf. Lemma 2.6. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) yields, with probability exceeding $1-4\delta$, where the last inequality uses $\|V\|_{\infty}\leq\frac{1}{1-\gamma}$ as well as $N_{s,a}-1\geq N_{s,a}/2$ under the condition (6.162.

<!-- chunk {"id": "body-0910", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of inequality (6.138a)", "weight": 1.0} -->

‣ \nowfnt@font@subsection6.7.6 Proof of Lemma 6.18 ‣ \nowfnt@font@section6.7 Appendix A: proof of auxiliary lemmas in Section 6.3 ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")).

<!-- chunk {"id": "body-0911", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of inequality (6.138b)", "weight": 1.0} -->

Defining $\overline{V}=V-(P_{s,a}V)1_{S}$, one can invoke the Bernstein inequality (cf. Lemma 2.5. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) to show that, with probability at least $1-4\delta$, where the second inequality results from Lemma 5.22 and the fact that $\|V\|_{\infty}\leq\frac{1}{1-\gamma}$. In addition, we observe that Taking the above two equations collectively yields, with probability at least $1-4\delta$, Rearranging terms and applying the AM-GM inequality, we have

<!-- chunk {"id": "body-0912", "role": "body", "section": "\\\\nowfnt@font@subsection6.8.1 Proof of Lemma 6.9", "weight": 1.0} -->

Consider any fixed $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$ and any fixed $1\leq t\leq T$. For notational simplicity, let $n$ denote the number of visits to $(s,a)$ up to iteration $t$, and let $k_{i}$ denote the iteration at which $(s,a)$ is visited for the $i$-th time. For each $1\leq i\leq n$, define the indicator vector $P_{k_{i}}\in\{0,1\}^{1\times S}$ associated with the next state observed during the $i$-th visit by If $n=0$, then $Q_{t}(s,a)=0$, and the claims (6.67) and (6.68) follow immediately. It therefore suffices to focus on the case $n>0$ below.

<!-- chunk {"id": "body-0913", "role": "body", "section": "\\\\nowfnt@font@subsection6.8.1 Proof of Lemma 6.9", "weight": 1.0} -->

To unroll the pessimistic Q-iterates, one can apply the update rule (6.60) recursively and employ the initialization $Q_{0}=0$ to show that where we recall the definition of $\eta_{i}^{n}$ in (5.67) and have used property (5.68) in the last line. Combine this with the Bellman equation $Q^{\star}(s,a)=r(s,a)+\gamma P_{s,a}V^{\star}$ to yield where the second line again relies on property (5.68). Similarly, taking (6.164) together with the Bellman equation $Q^{\pi}(s,a)=r(s,a)+\gamma P_{s,a}V^{\pi}$ gives These leave us with several terms to control.

<!-- chunk {"id": "body-0914", "role": "body", "section": "\\\\nowfnt@font@subsection6.8.1 Proof of Lemma 6.9", "weight": 1.0} -->

We first control the second term on the right-hand side of (6.165) (or equivalently, the second term on the right-hand side of (6.166)). Since the visitation count $n$ is random, we would like to establish a bound that holds simultaneously for all possible values of $n$. To do so, invoke the Azuma-Hoeffding inequality (see Lemma 2.8. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) and take the union bound over all $1\leq\ell\leq T$ to show that, with probability at least $1-\delta/(SAT)$, holds simultaneously for all $1\leq\ell\leq T$, where the last inequality results from (5.69b). Recognizing the trivial fact that $n\in[T]$, we can take $\ell=n$ in the preceding bound to obtain with probability exceeding $1-\delta/(SAT)$.

<!-- chunk {"id": "body-0915", "role": "body", "section": "\\\\nowfnt@font@subsection6.8.1 Proof of Lemma 6.9", "weight": 1.0} -->

We now turn to the last term of (6.165) (or equivalently, the last term of (6.166)). By an argument analogous to that used in the online setting (see Lemma 5.18 and its proof), we have Substitution into (6.165) and (6.166) then gives, with probability at least $1-\delta/(SAT)$, provided that $c_{\mathsf{b}}$ is sufficiently large. Importantly, (6.169b) holds simultaneously for all deterministic policy $\pi$, regardless of whether it is dependent on the data samples.

<!-- chunk {"id": "body-0916", "role": "body", "section": "\\\\nowfnt@font@subsection6.8.1 Proof of Lemma 6.9", "weight": 1.0} -->

Taking the union bound over all $1\leq t\leq T$ and all $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, we see that with probability at least $1-\delta$, the inequalities in (6.169) hold simultaneously for all $1\leq t\leq T$, all $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, and all deterministic policy $\pi$. This concludes the proof.

<!-- chunk {"id": "body-0917", "role": "body", "section": "\\\\nowfnt@font@subsection6.8.2 Proof of Lemma 6.10", "weight": 1.0} -->

To begin, we single out an immediate, useful consequence of Lemma 6.9: taking $\pi=\pi^{\star}$ and using $Q^{\pi^{\star}}=Q^{\star}$ and $V^{\pi^{\star}}=V^{\star}$ in Lemma 6.9 lead to simultaneously for all $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$ and $1\leq t\leq T$, on an event of probability at least $1-\delta$.

<!-- chunk {"id": "body-0918", "role": "body", "section": "\\\\nowfnt@font@subsection6.8.2 Proof of Lemma 6.10", "weight": 1.0} -->

We first prove that $Q_{t}\leq Q^{\star}$ and $V_{t}\leq V^{\star}$ by induction. The claim is immediate for the base case with $t=0$, since $Q_{0}=0$ and $V_{0}=0$. Suppose for the moment that hold for every $\tau<t$, so that $V_{k_{i}(s,a)-1}\leq V^{\star}$ for every $i\leq n_{t}(s,a)$. Hence, the right-hand side of (6.170) is nonnegative, which readily implies that With the monotone update of value estimates in mind, we further obtain This completes the induction, and establishes $Q_{t}\leq Q^{\star}$ and $V_{t}\leq V^{\star}$ for all $0\leq t\leq T$.

<!-- chunk {"id": "body-0919", "role": "body", "section": "\\\\nowfnt@font@subsection6.8.2 Proof of Lemma 6.10", "weight": 1.0} -->

Consider first any state $s$ obeying $V_{t}(s)>0$, and define Since the value iterates are nondecreasing in $t$, we have Moreover, the policy update rule (6.64) indicates that With this relation in mind, applying the recursion (6.68) in Lemma 6.9 with $\pi=\pi_{t}$, $a=\pi_{t}(s)$, and $t=\tau_{s}$ yields Now, let us isolate the quantity In view of the fact $k_{i}(s,\pi_{t}(s))\leq\tau_{s}\leq t$ (for all $i\leq n_{\tau_{s}}(s,\pi_{t}(s))$) and the monotonicity of $V_{u}$ in $u$, Recognizing that $P_{s,\pi_{t}(s)}$ is a probability distribution vector and

<!-- chunk {"id": "body-0920", "role": "body", "section": "\\\\nowfnt@font@subsection6.8.2 Proof of Lemma 6.10", "weight": 1.0} -->

Thus, in all cases, we have If $m<0$, then the above condition simplifies to $m\geq\gamma m$, which is impossible because $\gamma<1$. Therefore, one necessarily has $m\geq 0$, thereby establishing that $V_{t}\leq V^{\pi_{t}}\leq V^{\star}$.

<!-- chunk {"id": "body-0921", "role": "body", "section": "\\\\nowfnt@font@subsection6.8.3 Proof of Lemma 6.11", "weight": 1.0} -->

Recall the definition of $\kappa<1$ in (6.87). Fix an integer $K\geq 1$.

<!-- chunk {"id": "body-0922", "role": "body", "section": "\\\\nowfnt@font@subsection6.8.3 Proof of Lemma 6.11", "weight": 1.0} -->

Since $W$ has nonnegative entries and $\rho^{\top}(P_{\pi^{\star}})^{j}$ is a probability distribution vector, we can split the series at $K$ and obtain Regarding the first term on the right-hand side of (6.172), it is seen from the definition of the discounted occupancy distribution (cf. (2.8) and (2.9)) that Substituting it into (6.172) and taking $K=H$ (so that $\big(1+\frac{1}{H}\big)^{3K}\leq e^{3}$), we reach With regards to the last term in (6.174), it follows from the elementary fact $\log(1-x)\leq-x$ for $x\in$ and the choice (6.59a) of $H$ that Moreover, a little algebra reveals that $1-\kappa\gtrsim 1-\gamma.$ As a consequence, Taking this bound together with (6.174), we conclude the proof.

<!-- chunk {"id": "body-0923", "role": "body", "section": "\\\\nowfnt@font@subsection6.8.4 Proof of Lemma 6.12", "weight": 1.0} -->

Throughout this proof, we adopt the notation $\kappa$ defined in (6.87).

<!-- chunk {"id": "body-0924", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\alpha$", "weight": 1.0} -->

To begin, recall from (6.87) that $\kappa<1$. Recognizing that $\|\Delta_{t}\|_{\infty}\leq(1-\gamma)^{-1}$ (see (6.71b)) and that $\rho^{\top}(P_{\pi^{\star}})^{j}$ forms a probability distribution vector, we can derive

<!-- chunk {"id": "body-0925", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\xi$", "weight": 1.0} -->

Regarding the term $\xi$, one has where the first inequality arises from Lemma 6.11, and the last inequality holds since $\|\Delta_{0}\|_{\infty}\leq\frac{1}{1-\gamma}$.

<!-- chunk {"id": "body-0926", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\theta$", "weight": 1.0} -->

By the definition (6.75b) of $\theta_{j}$ and Tonelli's theorem, one can interchange the sums over $j$ and $t$ to obtain where we define the nonnegative vector $W_{t}\in\mathbb{R}^{S}$ such that Applying Lemma 6.11 (with $W$ taken to be $W_{t}$) and using the property $\|W_{t}\|_{\infty}\leq\frac{1}{1-\gamma}$, we reach To further control $W_{t}(s)$ in (6.178), we need a lower bound on the visitation count $n_{t}\bigl(s,\pi^{\star}(s)\bigr)$ in order to bound $\beta_{n_{t}(s,\pi^{\star}(s))}$.

<!-- chunk {"id": "body-0927", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\theta$", "weight": 1.0} -->

Towards this end, applying Lemma 6.5 with sample size $t$ and confidence level $\delta/T$, followed by a union bound over $t\in[T]$, shows that, with probability at least $1-\delta$, holds simultaneously for all $t\in[T]$ and all $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$. We now claim that To verify this claim, it suffices to divide into two cases.

<!-- chunk {"id": "body-0928", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\theta$", "weight": 1.0} -->

If $td^{\mathsf{b}}\big(s,\pi^{\star}(s)\big)>16\iota$, then combining (6.180) with the definition (6.69) of $\beta_{n}$ reveals that from which (6.181) follows.

<!-- chunk {"id": "body-0929", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\theta$", "weight": 1.0} -->

Otherwise, the clipping operation in the definition (6.178) of $W_{t}$ gives thereby validating (6.181) in this case.

<!-- chunk {"id": "body-0930", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\theta$", "weight": 1.0} -->

Substituting (6.181) directly into (6.179) and using the elementary inequality $\sum_{t=1}^{T}\frac{1}{\sqrt{t}}\leq 2\sqrt{T}$ give Here, (i) uses the definition of the single-policy concentrability coefficient (see Definition 6.1. ‣ \nowfnt@font@paragraphKey parameters: single-policy concentrability. ‣ \nowfnt@font@section6.1 Problem formulation and challenges ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")); (ii) invokes the Cauchy-Schwarz inequality, as well as the fact that $\sum_{s}d_{\rho}^{\star}(s)=1$; and (iii) results from $H\asymp\iota/(1-\gamma)$ (see (6.59a)) and the condition on $T$ in (6.62).

<!-- chunk {"id": "body-0931", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\theta$", "weight": 1.0} -->

‣ \nowfnt@font@subsection6.4.2 Theoretical guarantees ‣ \nowfnt@font@section6.4 Model-free offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")).

<!-- chunk {"id": "body-0932", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\psi$ and $\\phi$", "weight": 1.0} -->

It remains to control the terms $\psi$ and $\phi$. Recall the definition of $d_{j}(s,a)$ (resp. $H$) in (6.74) (resp. (6.59a)).

<!-- chunk {"id": "body-0933", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\psi$ and $\\phi$", "weight": 1.0} -->

Define which, according to Lemma 6.11 (by taking $W$ to be the indicator function corresponding to state $s$), satisfies If one further defines then summing $\psi_{j}$ and $\phi_{j}$ over $j$ and rearranging terms yield the expression Before proceeding, we note that for the functions in (6.186), it suffices to focus on the state-action pairs $\big(s,\pi^{\star}(s)\big)$ ($1\leq s\leq S)$, since Moreover, in view of the learning-rate property (5.68) and $0\leq\Delta_{t}\leq\frac{1}{1-\gamma}1_{S}$ (cf. (6.71b)), one can see from (6.184) and the single-policy concentrability coefficient (see Definition 6.1. ‣ \nowfnt@font@paragraphKey parameters: single-policy concentrability.

<!-- chunk {"id": "body-0934", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\psi$ and $\\phi$", "weight": 1.0} -->

‣ \nowfnt@font@section6.1 Problem formulation and challenges ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) that We first bound $\psi$. Define $f_{0}(s,a)=0$ for every $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$. Adding and subtracting $f_{t-1}(X_{t})$ for $t\geq 2$ gives We are left with four terms to control, which we tackle separately in the sequel.

<!-- chunk {"id": "body-0935", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\psi$ and $\\phi$", "weight": 1.0} -->

To facilitate the analysis of $\kappa_{1}$, we separate well-covered and poorly covered pairs. Define and write, for each $t$, Accordingly, one can use the nonnegativity of $f_{t}$ to derive and decompose In the sequel, let $\mathcal{F}_{t-1}$ denote the information available before $X_{t}$ is sampled. Since $f_{t-1}$ is determined by the data observed up to iteration $t-1$, it is $\mathcal{F}_{t-1}$-measurable. It is also self-evident that the summands $\{Z_{t}^{\mathcal{I}}\}$ in (6.192) form a martingale-difference sequence. We now cope with each term in (6.192) separately.

<!-- chunk {"id": "body-0936", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\psi$ and $\\phi$", "weight": 1.0} -->

We first control the contribution from the well-covered state-action pairs. By (6.189) and the definition (6.191) of $\mathcal{I}$, we have the following magnitude bound: This taken together with the nonnegativity of $f_{t}$ further reveals that According to (6.193), this cumulative variance also admits a deterministic upper bound With the preceding properties and the condition (6.62). ‣ \nowfnt@font@subsection6.4.2 Theoretical guarantees ‣ \nowfnt@font@section6.4 Model-free offline RL ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) on $T$ in place, Freedman's inequality (Lemma 2.9. ‣ \nowfnt@font@section2.4 Concentration inequalities ‣ Chapter 2 Preliminaries ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) tells us that with probability at least $1-\delta$. This in turn implies that where we have applied the AM-GM inequality.

<!-- chunk {"id": "body-0937", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\psi$ and $\\phi$", "weight": 1.0} -->

It remains to control the contribution from $\mathcal{I}^{\mathrm{c}}$. Again restricting attention to the pairs $\big(s,\pi^{\star}(s)\big)$ (in view of (6.190)), we can derive where the last line makes use of the learning-rate property (5.68), $\|\Delta_{t}\|_{\infty}\leq\frac{1}{1-\gamma}$ (see (6.71b)), and the fact that $P_{s,\pi^{\star}(s)}$ is a probability vector. Using (6.184) and the concentrability condition (see Definition 6.1. ‣ \nowfnt@font@paragraphKey parameters: single-policy concentrability.

<!-- chunk {"id": "body-0938", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\psi$ and $\\phi$", "weight": 1.0} -->

‣ \nowfnt@font@section6.1 Problem formulation and challenges ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), we obtain Substitution into (6.197) gives Combining (6.196) and (6.199), we conclude that, with probability at least $1-\delta$, The sum in the second term $\kappa_{2}$ telescopes, and hence Here, the first inequality comes from the nonnegativity of $f_{t}(\cdot)$, while the last inequality follows by combining (6.189) with Definition 6.1. ‣ \nowfnt@font@paragraphKey parameters: single-policy concentrability. ‣ \nowfnt@font@section6.1 Problem formulation and challenges ‣ Chapter 6 Offline RL ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective").

<!-- chunk {"id": "body-0939", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\psi$ and $\\phi$", "weight": 1.0} -->

Next, we turn to the term $\kappa_{3}$. For each state $s\in{\mathcal{S}}$, let denote the iterations at which the state-action pair $\bigl(s,\pi^{\star}(s)\bigr)$ is visited, where $n_{s}$ is the total number of such visits. For a fixed pair $\bigl(s,\pi^{\star}(s)\bigr)$, the quantity $f_{t}\bigl(s,\pi^{\star}(s)\bigr)$ remains unchanged between consecutive visits, because both $n_{t}\bigl(s,\pi^{\star}(s)\bigr)$ and the visit indices $k_{i}\bigl(s,\pi^{\star}(s)\bigr)$ remain unchanged. Hence, the sum over visit times telescopes.

<!-- chunk {"id": "body-0940", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\psi$ and $\\phi$", "weight": 1.0} -->

Specifically, using $f_{0}(s,a)=0$, we have Since $f_{t}(s,a)=0$ whenever $a\neq\pi^{\star}(s)$ (cf. (6.188)), summing over all states gives It remains to bound $\mathop{\mathbb{E}}_{X\sim d^{\mathsf{b}}}[f_{1}(X)]$. At the first iteration, only the pair $X_{1}$ has been visited. This means $f_{1}(s,a)=0$ for every $(s,a)\neq X_{1}$, and according to the definition (6.186a), If $a_{1}\neq\pi^{\star}(s_{1})$, then $\widetilde{d}(X_{1})=0$ (see (6.188)), so the right-hand side vanishes.

<!-- chunk {"id": "body-0941", "role": "body", "section": "\\\\nowfnt@font@paragraphBounding $\\psi$ and $\\phi$", "weight": 1.0} -->

Otherwise, one has $X_{1}=\big(s_{1},\pi^{\star}(s_{1})\big)$, and it follows from (6.184) that Combine this with the basic fact $\|\Delta_{0}\|_{\infty}\leq 1/(1-\gamma)$ (see (6.71b)) to yield Combine (6.200)-(6.203) to demonstrate that The term $\phi$ can be handled analogously using Freedman's inequality, but more simply, because $g_{t}$ is already determined by the data available before $X_{t}$ is sampled. We omit the details for brevity. To conclude, we have

<!-- chunk {"id": "body-0942", "role": "body", "section": "\\\\nowfnt@font@subsection6.9.1 Proof of Lemma 6.14", "weight": 1.0} -->

We first establish a useful symmetry property: To do so, define $W(V)\coloneqq\sum_{u\in{\mathcal{S}}}\mu(u)V(u)$. For any $s>0$, the optimal Bellman equation gives This equation has the same form at every positive state: the dependence on $\theta_{s}$ only relabels the two actions and disappears under the maximization. Equivalently, the optimal Bellman operator is invariant under any permutation of the positive states. Since this Bellman operator is a contraction, it has a unique fixed point, which must therefore be invariant under such permutations. This proves (6.206).

<!-- chunk {"id": "body-0943", "role": "body", "section": "\\\\nowfnt@font@subsection6.9.1 Proof of Lemma 6.14", "weight": 1.0} -->

We now analyze the value function at state $s>0$ under an arbitrary policy $\pi$. The Bellman equation tells us that Here, (i) uses $V_{\theta}^{\pi}\leq V_{\theta}^{\star}$ and (6.206), while in (ii) we define Rearranging terms in (6.207) gives the desired relation (6.100a). Moreover, the equality is attained when we take $\pi=\pi^{\star}$.

<!-- chunk {"id": "body-0944", "role": "body", "section": "\\\\nowfnt@font@subsection6.9.1 Proof of Lemma 6.14", "weight": 1.0} -->

We next analyze the value function at state $0$. If $\pi(0\,|\,0)=1$, then For any policy $\pi$ with $\pi(0\,|\,0)<1$, we claim that To verify this, observe that if $V_{\theta}^{\pi}\geq\frac{4}{7(1-\gamma)}$, then we can see from the Bellman equation that where the first inequality follows from the elementary fact $V_{\theta}^{\pi}(s)\leq\frac{1}{1-\gamma}$, the second inequality is valid if $V_{\theta}^{\pi}\geq\frac{4}{7(1-\gamma)}$, and the last inequality holds under the condition that $C>3/2$.

<!-- chunk {"id": "body-0945", "role": "body", "section": "\\\\nowfnt@font@subsection6.9.1 Proof of Lemma 6.14", "weight": 1.0} -->

This relation (6.211), however, contradicts the assumption that $V_{\theta}^{\pi}\geq\frac{4}{7(1-\gamma)}$, which in turn validates (6.210). Taken collectively, these two facts (6.209) and (6.210) show that the optimal policy and the optimal value at state $0$ satisfy It remains to characterize the optimal action at each state $s>0$. Define For every policy $\pi$, it follows from (6.100a) that while equality is attained by $\pi=\pi_{\theta}^{\star}$. Moreover, it is seen from (6.212) and $C>1$ that $B_{s}<\frac{1}{1-\gamma}$, and therefore Finally, from the definition (6.208), we know that $x_{\pi,\theta}(s)$ is strictly increasing in $\pi(\theta_{s}\,|\,s)$ because $p>q$.

<!-- chunk {"id": "body-0946", "role": "body", "section": "\\\\nowfnt@font@subsection6.9.1 Proof of Lemma 6.14", "weight": 1.0} -->

Consequently, the upper bound (6.100a) on $V_{\theta}^{\pi}(s)$ is maximized when $\pi(\theta_{s}\,|\,s)=1$, which together with the fact $x_{\pi,\theta}(s)\leq p$ indicates that, for every policy $\pi$, Note that the policy that chooses action $\theta_{s}$ deterministically at state $s$ satisfies $x_{\pi,\theta}(s)=p$, and the optimal policy attains equality in the first inequality. Hence, we arrive at which is possible only if $\pi_{\theta}^{\star}(\theta_{s}\,|\,s)=1$.

<!-- chunk {"id": "body-0947", "role": "body", "section": "\\\\nowfnt@font@subsection6.9.2 Proof of Lemma 6.15", "weight": 1.0} -->

If $\theta_{s}=\widetilde{\theta}_{s}$, then the transition kernels coincide at $(s,a)$ for both actions, and the first claim follows immediately.

<!-- chunk {"id": "body-0948", "role": "body", "section": "\\\\nowfnt@font@subsection6.9.2 Proof of Lemma 6.15", "weight": 1.0} -->

Now suppose that $\theta_{s}\neq\widetilde{\theta}_{s}$. Without loss of generality, assume that $\theta_{s}=0$ and $\widetilde{\theta}_{s}=1$. Let $s^{\prime}$ denote the next state, sampled according to $P_{\theta}(\cdot\mid s,a)$ or $P_{\widetilde{\theta}}(\cdot\mid s,a)$, depending on the underlying hypothesis. Define We first consider action $a=0$. Under the two hypotheses, the probabilities of the event $\{s^{\prime}=s\}$ are respectively. Conditioned on $s^{\prime}\neq s$, the two transition kernels induce the same conditional distribution of $s^{\prime}$. Therefore, one has Applying Lemma 2.13 then yields where we have used $u\geq p$, $1-q\geq 1-p$, and $\alpha\leq 1$.

<!-- chunk {"id": "body-0949", "role": "body", "section": "\\\\nowfnt@font@subsection6.9.2 Proof of Lemma 6.15", "weight": 1.0} -->

For action $a=1$, the roles of $p$ and $q$ are interchanged. Repeating the same argument gives where the last inequality uses $q\geq 1/2$.

<!-- chunk {"id": "body-0950", "role": "body", "section": "\\\\nowfnt@font@subsection6.9.2 Proof of Lemma 6.15", "weight": 1.0} -->

From our parameter choice (6.96), we have Moreover, the assumption (6.92) implies Consequently, for each $a\in\{0,1\}$, one has for some universal constant $c_{3}>0$, provided that $\gamma\geq 2/3$.

<!-- chunk {"id": "body-0951", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of (6.102)", "weight": 1.0} -->

With a slight abuse of notation, consider an MDP trajectory $\{(s_{t},a_{t})\}_{t\geq 0}$ initialized from $s_{0}\sim\rho^{\mathsf{b}}=\mu$. Under the behavior policy $\pi^{\mathsf{b}}$ in (6.103), we have where the last identity follows from $\sum_{s=0}^{S-1}\mu(s)=1$. According to the symmetry, one obtains $\mathbb{P}\{s_{1}=s\}=\frac{1-\mu}{S-1}=\mu(s)$, and hence $s_{1}\sim\mu$. Repeating the same argument shows that $\mu$ is a stationary distribution of the state process under $\pi^{\mathsf{b}}$, so that $s_{t}\sim\mu$ for all $t\geq 0$.

<!-- chunk {"id": "body-0952", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of (6.105)", "weight": 1.0} -->

By symmetry, combining the above bound with (6.102) yields In addition, it is straightforward to verify that provided that $C>3/2$. Putting the preceding bounds together, we establish the advertised result.

<!-- chunk {"id": "body-0953", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of (6.106)", "weight": 1.0} -->

Recall the definition of $x_{\pi,\theta}(\cdot)$ in (6.100b), and the definition of $B_{s}$ and $g_{s}(\cdot)$ in (6.213). We have already proven in (6.214) and (6.215) that thus implying that Since $V_{\theta}^{\star}(s)\leq\frac{1}{1-\gamma}$ and $V_{\theta}^{\star}=\frac{4}{7(1-\gamma)}$ (see Lemma 6.14), one has with the proviso that $C\geq 2$. Moreover, recall from (6.100b) that $q\leq x_{\pi,\theta}(s)\leq p$, and hence where we use the definition (6.96) of $p$ and $q$.

<!-- chunk {"id": "body-0954", "role": "body", "section": "\\\\nowfnt@font@paragraphProof of (6.106)", "weight": 1.0} -->

Finally, it follows from (6.208) and (6.96) that Combining the preceding inequalities yields This concludes the proof of (6.106).

<!-- chunk {"id": "body-0955", "role": "body", "section": "\\\\nowfnt@font@section6.10 Notes", "weight": 1.0} -->

While the core ideas underlying batch RL can be traced back more than two decades, this subfield of RL has witnessed a remarkable resurgence since around 2020, largely under the banner of offline RL. This renewed interest has catalyzed a substantial body of work across computer science, statistics, operations research, and related disciplines on the statistical and algorithmic foundations of offline RL, motivated by the growing range of applications in which real-time data collection is expensive, safety-critical, or otherwise constrained.

<!-- chunk {"id": "body-0956", "role": "body", "section": "\\\\nowfnt@font@section6.10 Notes", "weight": 1.0} -->

We refer the interested reader to Jin et al.; Rashidinejad et al.; Xie et al.; Yin and Wang; Ma et al.; Uehara and Sun; Uehara et al.; Ren et al.; Ma et al.; Sonabend et al.; Yin and Wang; Xie et al.; Yin et al.; Shi et al.; Lyu et al.; Yan et al.; Zhan et al.; Zanette and Wainwright; Zhou et al.; Ye et al.; Bhardwaj et al.; Li et al.; Yin et al.; Xu et al.; Zhu et al.; Zhou et al.; Jin et al.; Jiang and Xie for some examples of recent developments, many of which pursue perspectives that are complementary to the ones presented in this chapter.

<!-- chunk {"id": "body-0957", "role": "body", "section": "\\\\nowfnt@font@section6.10 Notes", "weight": 1.0} -->

A recurring theme in offline RL is to identify the fundamental conditions under which a near-optimal policy can be learned from a historical dataset. Early analyses based on concepts of the concentrability coefficients typically require the offline data distribution to provide adequate coverage of all admissible policies, or equivalently, or equivalently, of all reachable state-action pairs. This condition, commonly referred to as the *all-policy concentrability* requirement, is often overly restrictive in practice, particularly in high-dimensional settings where adequate coverage of the entire policy space is difficult to guarantee.

<!-- chunk {"id": "body-0958", "role": "body", "section": "\\\\nowfnt@font@section6.10 Notes", "weight": 1.0} -->

Subsequent work sought to relax this stringent requirement by arguing that the offline dataset may only need to provide sufficient coverage of the state-action pairs visited by the target policy. Building on this insight, Jin et al.; Rashidinejad et al. developed offline RL algorithms and analyses based on the notion of *single-policy concentrability*, whereby the coverage requirement is imposed only along the state-action distribution induced by the target policy, as discussed in this chapter. For tabular MDPs, the full-range minimax sample complexity of offline RL under single-policy concentrability was first characterized by Li et al., who showed the optimality of model-based algorithms for both discounted infinite-horizon MDPs and finite-horizon nonstationary MDPs without imposing any burn-in cost. In addition, Yin and Wang; Yin et al. established instance-dependent statistical guarantees for pessimistic model-based algorithms, revealing how the statistical complexity of offline RL is governed by the variance structure of the problem instance (albeit at the cost of a large burn-in sample size requirement).

<!-- chunk {"id": "body-0959", "role": "body", "section": "\\\\nowfnt@font@section6.10 Notes", "weight": 1.0} -->

The more general offline RL setting with function approximation has received much attention as well; see, e.g., Jin et al.; Zanette et al.; Yin et al.; Xie et al.; Di et al.. More broadly, the pessimism idea has since found applications in other statistical tasks, such as learning optimal individualized decision rules and learning optimal dynamic treatment regimes.

<!-- chunk {"id": "body-0960", "role": "body", "section": "\\\\nowfnt@font@section6.10 Notes", "weight": 1.0} -->

From an algorithmic perspective, the methods discussed in this chapter primarily implement the pessimism principle by penalizing the estimated values of under-covered state-action pairs with the aid of uncertainty quantification. Alternative approaches have also been proposed that enforce pessimism through an adversarial learning perspective. For example, a line of work has suggested searching for the *least favorable model* ---that is, the model yielding the lowest value function --- among all models that are statistically consistent with the offline data, typically through regularized or constrained optimization formulations.

<!-- chunk {"id": "body-0961", "role": "body", "section": "\\\\nowfnt@font@section6.10 Notes", "weight": 1.0} -->

While the discussion thus far has focused on learning a near-optimal policy from offline data, another major and closely related line of research is *off-policy evaluation* (OPE), whose goal is to estimate the value of a target policy using data generated by a potentially different behavior policy. OPE has evolved into a rich research area in its own right, with deep connections to statistics, causal inference, semiparametric efficiency theory, and related fields. A comprehensive treatment of OPE falls beyond the scope of this chapter; we refer the interested reader to Uehara et al.; Li et al.; Jiang and Li; Thomas and Brunskill; Xie et al.; Uehara et al.; Yang et al.; Jiang and Huang; Duan et al.; Liao et al.; Ren et al.; Yin and Wang; Yin et al.; Kallus et al.; Zhan et al.; Xu et al.; Hu and Wager; Sonabend-W et al.; Mehrabi and Wager; Shi et al.; Bian et al.; Qi et al., as well as the references therein, for detailed discussions.

<!-- chunk {"id": "body-0962", "role": "body", "section": "Chapter 7 Extensions", "weight": 1.0} -->

Thus far, we have focused on three canonical --- and arguably the most widely studied --- formulations of single-agent RL. Many modern applications, however, depart from these classical settings in important ways, giving rise to a rich collection of emerging frameworks that await further investigation. In this chapter, we briefly survey a few representative extensions along these lines, including distributionally robust RL, multi-agent RL, federated RL, statistical inference in RL, and RL with human feedback. Our treatment is necessarily brief and offers only a bird's-eye view of these rapidly evolving topics. Rather than aiming for an exhaustive account, the purpose is to shed light on how the non-asymptotic perspective developed throughout the previous chapters continues to inform both the statistical principles and the algorithm designs in settings that extend beyond the basic MDP framework.

<!-- chunk {"id": "body-0963", "role": "body", "section": "\\\\nowfnt@font@section7.1 Distributionally robust RL", "weight": 1.0} -->

Despite the extensive study of standard RL, its practical deployment is often hindered by the sim-to-real gap and/or various forms of environmental uncertainty. For instance, a policy learned in an ideal, nominal environment may fail catastrophically when deployed in a setting subject to even small changes in task objectives or adversarial perturbations to the system dynamics. As a result, robustness has emerged as a critical objective alongside reward maximization, particularly in high-stakes applications such as robotics, autonomous driving, clinical trials, and financial investments.

<!-- chunk {"id": "body-0964", "role": "body", "section": "\\\\nowfnt@font@section7.1 Distributionally robust RL", "weight": 1.0} -->

To address these challenges, distributionally robust RL has emerged as a natural yet versatile framework, drawing inspiration and insight from the broader literature on distributionally robust optimization and supervised learning. The objective is to learn a policy that maintains strong performance even when the deployed environment deviates from the nominal one used for training, thereby enhancing robustness to environmental uncertainty and distributional shifts. In what follows, we briefly discuss, through the lens of sample complexity, whether and how the incorporation of distributional robustness affects the statistical bottlenecks in learning a desirable policy.

<!-- chunk {"id": "body-0965", "role": "body", "section": "\\\\nowfnt@font@subsection7.1.1 Model and preliminaries", "weight": 1.0} -->

In contrast to standard RL, which seeks to learn an optimal policy for a single MDP using samples generated from that MDP, distributionally robust RL aims to learn a policy that remains effective in the presence of model uncertainty. At a high level, using the same collection of samples, it seeks to optimize worst-case performance over a prescribed uncertainty set of transition kernels centered around the nominal kernel. We make this formulation more precise below. For expositional simplicity, we focus on the discounted infinite-horizon setting.

<!-- chunk {"id": "body-0966", "role": "body", "section": "\\\\nowfnt@font@paragraphDistributionally robust MDPs (RMDPs)", "weight": 1.0} -->

We now introduce the distributionally robust MDP (RMDP) tailored to the discounted infinite-horizon setting. Specifically, an RMDP is formally defined by a tuple where the state space ${\mathcal{S}}=\{1,\cdots,S\}$, the action space ${\mathcal{A}}=\{1,\cdots,A\}$, the discount factor $0<\gamma<1$, and the reward function $r:{\mathcal{S}}\times{\mathcal{A}}\rightarrow$ remain identical to those in a standard MDP. The key distinction lies in the transition kernel:^11^ 1 Although uncertainty in the reward function can also be incorporated into the framework, we omit it here for simplicity and focus exclusively on uncertainty in the transition kernel, which constitutes the primary technical challenge.

<!-- chunk {"id": "body-0967", "role": "body", "section": "\\\\nowfnt@font@paragraphDistributionally robust MDPs (RMDPs)", "weight": 1.0} -->

rather than assuming a fixed transition kernel $P$, the actual transition kernel can deviate arbitrarily within a prescribed uncertainty set ${\mathcal{U}}^{\sigma}(P^{\textsf{nom}})$ centered around a nominal kernel $P^{\textsf{nom}}:{\mathcal{S}}\times{\mathcal{A}}\rightarrow\Delta({\mathcal{S}})$.

<!-- chunk {"id": "body-0968", "role": "body", "section": "\\\\nowfnt@font@paragraphDistributionally robust MDPs (RMDPs)", "weight": 1.0} -->

Compared with standard MDPs, RMDPs provide a more flexible modeling framework by allowing one to specify both the shape and size of the uncertainty set around the nominal transition kernel. To ensure computational tractability for solving RMDPs, however, the uncertainty set is often chosen to possess additional structure. A common structure in the literature is that the uncertainty set decomposes into a product of independent local uncertainty subsets over states or state-action pairs, known respectively as *$s$-rectangularity* and *$(s,a)$-rectangularity*.

<!-- chunk {"id": "body-0969", "role": "body", "section": "\\\\nowfnt@font@paragraphDistributionally robust MDPs (RMDPs)", "weight": 1.0} -->

For ease of exposition, we focus on the $(s,a)$-rectangular setting. Specifically, let $\rho:\Delta({\mathcal{S}})\times\Delta({\mathcal{S}})\rightarrow\mathbb{R}_{\geq 0}$ be a distance-like metric, and let $\sigma>0$ represent a prescribed radius that controls the level of uncertainty. The uncertainty set is then defined as with $P_{s,a}$ and $P_{s,a}^{\textsf{nom}}$ representing the row vectors of $P$ and $P^{\textsf{nom}}$ associated with the state-action pair $(s,a)$, respectively. In other words, the uncertainty is imposed in a decoupled manner across state-action pairs.

<!-- chunk {"id": "body-0970", "role": "body", "section": "\\\\nowfnt@font@paragraphDistributionally robust MDPs (RMDPs)", "weight": 1.0} -->

In particular, two popular instances of (7.1. ‣ \nowfnt@font@subsection7.1.1 Model and preliminaries ‣ \nowfnt@font@section7.1 Distributionally robust RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) arise when the metric $\rho$ is chosen to be the total-variation (TV) distance, namely $\rho(\cdot,\cdot)=\mathsf{TV}(\cdot,\cdot)$ (see (1.2a)), or the $\chi^{2}$ divergence, namely $\rho(\cdot,\cdot)=\chi^{2}(\cdot\,\|\,\cdot)$ (see (1.2c)). These two choices will serve as the primary focus of this section. As we shall see shortly, these two choices of divergence metrics have markedly different statistical consequences when it comes to sample complexities.

<!-- chunk {"id": "body-0971", "role": "body", "section": "\\\\nowfnt@font@paragraphRobust value functions and Q-functions", "weight": 1.0} -->

In an RMDP, the performance of a policy $\pi$ is evaluated according to its worst-case performance over all transition kernels in the uncertainty set. This leads to the notions of the robust value function $V^{\pi,\sigma}$ and the robust Q-function $Q^{\pi,\sigma}$ in ${\mathcal{M}}_{\mathsf{rob}}$, defined respectively as for all $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$. Here, $V^{\pi,P}$ and $Q^{\pi,P}$ denote the value function and Q-function, respectively, of policy $\pi$ in the standard MDP with transition kernel $P$.

<!-- chunk {"id": "body-0972", "role": "body", "section": "\\\\nowfnt@font@paragraphRobust value functions and Q-functions", "weight": 1.0} -->

Thus, $V^{\pi,\sigma}$ and $Q^{\pi,\sigma}$ quantify the worst-case discounted cumulative rewards attainable under $\pi$ when the transition dynamics are allowed to vary within the uncertainty set ${\mathcal{U}}^{\sigma}(P^{\textsf{nom}})$.

<!-- chunk {"id": "body-0973", "role": "body", "section": "\\\\nowfnt@font@paragraphOptimal robust policy and robust Bellman operator", "weight": 1.0} -->

As a fundamental generalization of the dynamic programming framework of standard MDPs, there exists at least one deterministic policy that maximizes the robust value function (resp. robust Q-function) simultaneously across all states (resp. state-action pairs). Accordingly, we denote such a policy (often referred to as an optimal robust policy) by $\pi^{\star}$, and let $V^{\star,\sigma}$ and $Q^{\star,\sigma}$ denote the corresponding optimal robust value function and optimal robust Q-function, respectively, which satisfy A key machinery in RMDPs is the robust counterpart of Bellman's optimality principle, embodied in the following robust Bellman consistency equation and robust Bellman optimality equation: for every $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, where $\pi$ stands for any policy.

<!-- chunk {"id": "body-0974", "role": "body", "section": "\\\\nowfnt@font@paragraphOptimal robust policy and robust Bellman operator", "weight": 1.0} -->

Correspondingly, the robust Bellman operator, denoted by ${\mathcal{T}}^{\sigma}(\cdot):\mathbb{R}^{SA}\rightarrow\mathbb{R}^{SA}$, is defined by It is well known that $Q^{\star,\sigma}$ is the unique fixed point of ${\mathcal{T}}^{\sigma}$. Consequently, the optimal robust value function and Q-function can be computed via *distributionally robust value iteration* (DRVI), which is a direct generalization of the classical value iteration algorithm by recursively applying the robust Bellman operator starting from an arbitrary initialization. Analogous to standard value iteration, DRVI converges geometrically fast due to the $\gamma$-contraction property of ${\mathcal{T}}^{\sigma}$ w.r.t. the $\ell_{\infty}$ norm.

<!-- chunk {"id": "body-0975", "role": "body", "section": "\\\\nowfnt@font@paragraphSampling mechanism and goal", "weight": 1.0} -->

To keep the discussion concrete and avoid the complications arising from different data collection schemes, we restrict attention in this section to the generative model as described in Chapter 3, which already captures several key distinctions between the standard MDPs and their distributionally robust counterparts.

<!-- chunk {"id": "body-0976", "role": "body", "section": "\\\\nowfnt@font@paragraphSampling mechanism and goal", "weight": 1.0} -->

Specifically, we draw $N$ independent samples for each state-action pair from the generative model according to the nominal transition kernel $P^{\textsf{nom}}$. That is, for every $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, we collect resulting in a total sample size $N^{\mathsf{total}}:=NSA$.

<!-- chunk {"id": "body-0977", "role": "body", "section": "\\\\nowfnt@font@paragraphSampling mechanism and goal", "weight": 1.0} -->

Given these samples, the objective is to learn an $\varepsilon$-optimal robust policy $\widehat{\pi}$ satisfying Compared with the standard RL setting, the data are collected in exactly the same manner; the key difference lies in the performance criterion, which is now defined in terms of robust value functions.

<!-- chunk {"id": "body-0978", "role": "body", "section": "\\\\nowfnt@font@paragraphSampling mechanism and goal", "weight": 1.0} -->

Having formalized the problem, a natural question is to quantify the impact of robustness on sample complexity. The remainder of this section is devoted to discussing the statistical price of robustness and illustrating how it varies across different choices of uncertainty sets.

<!-- chunk {"id": "body-0979", "role": "body", "section": "\\\\nowfnt@font@subsection7.1.2 A model-based algorithm", "weight": 1.0} -->

In this section, we focus on a model-based approach for RMDPs that attains state-of-the-art statistical guarantees. At a high level, this algorithm first constructs an empirical estimate of the nominal transition kernel using the collected samples and subsequently applies DRVI to compute an optimal robust policy for the resulting empirical model.

<!-- chunk {"id": "body-0980", "role": "body", "section": "\\\\nowfnt@font@paragraphEmpirical nominal kernel", "weight": 1.0} -->

The empirical nominal transition kernel $\widehat{P}^{\textsf{nom}}\in\mathbb{R}^{SA\times S}$ can be constructed from the empirical transition frequencies. Specifically, for each state-action pair $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, compute which coincides with the empirical model estimation procedure used in standard RL (see Chapter 3). Replacing the nominal transition kernel $P^{\textsf{nom}}$ with its empirical counterpart $\widehat{P}^{\textsf{nom}}$ yields the empirical RMDP As in the population setting, let $\widehat{V}^{\pi,\sigma}$ and $\widehat{Q}^{\pi,\sigma}$ denote the robust value function and robust Q-function of policy $\pi$ in $\widehat{{\mathcal{M}}}_{\mathsf{rob}}$, respectively (analogous to (7.3)).

<!-- chunk {"id": "body-0981", "role": "body", "section": "\\\\nowfnt@font@paragraphEmpirical nominal kernel", "weight": 1.0} -->

In addition, we denote the corresponding optimal robust policy as $\widehat{\pi}^{\star}$ and the optimal robust value function (resp. optimal robust Q-function) as $\widehat{V}^{\star,\sigma}$ (resp. $\widehat{Q}^{\star,\sigma}$) (analogous to (7.4)). The corresponding robust Bellman optimality equation is given by for all $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$.

<!-- chunk {"id": "body-0982", "role": "body", "section": "\\\\nowfnt@font@paragraphDistributionally robust value iteration", "weight": 1.0} -->

To compute the fixed point of $\widehat{{\mathcal{T}}}^{\sigma}(\cdot)$, we introduce distributionally robust value iteration (DRVI). Starting from an initialization $\widehat{Q}_{0}=0$, the update rule at the $t$-th ($t\geq 1$) iteration is given by for all $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, where $\widehat{V}_{t-1}(s)=\max_{a}\widehat{Q}_{t-1}(s,a)$ for all $s\in{\mathcal{S}}$.

<!-- chunk {"id": "body-0983", "role": "body", "section": "\\\\nowfnt@font@paragraphDistributionally robust value iteration", "weight": 1.0} -->

After running the update for $T$ iterations, we output the greedy policy $\widehat{\pi}$ induced by $\widehat{Q}_{T}$, namely, The complete procedure is summarized in Algorithm 14. As in standard value iteration, the iterates $\big\{\widehat{Q}_{t}\big\}_{t\geq 0}$ of DRVI converge linearly to the unique fixed point $\widehat{Q}^{\star,\sigma}$, owing to the $\gamma$-contraction property of the empirical robust Bellman operator $\widehat{{\mathcal{T}}}^{\sigma}(\cdot)$.

<!-- chunk {"id": "body-0984", "role": "body", "section": "\\\\nowfnt@font@paragraphDistributionally robust value iteration", "weight": 1.0} -->

1 input: discount factor γ, reward function r, uncertainty level σ, number of iterations T. 2 initialize Q̂0(s, a) ← 0, V̂0(s) ← 0 for all (s, a) ∈ 𝒮 × 𝒜. 4 draw N independent samples $s^{(i)}(s,a)\overset{\text{i.i.d.}}{\sim}P^{\textsf{nom}}(\cdot\,|\,s,a)$. 5 compute P̂nom(⋅ | s, a) based on (7.7). 11 output: policy π̂ obeying π̂(s) ≔ arg maxaQ̂T(s, a). Algorithm 14: Distributionally robust value iteration (DRVI) for discounted infinite-horizon RMDPs Nevertheless, a direct implementation of (7.10) can be computationally expensive, as it requires solving an optimization problem over an $S$-dimensional probability simplex for every state-action pair at each iteration.

<!-- chunk {"id": "body-0985", "role": "body", "section": "\\\\nowfnt@font@paragraphDistributionally robust value iteration", "weight": 1.0} -->

Fortunately, by strong duality, the inner optimization problem in (7.10) admits an equivalent dual formulation involving only a *scalar* dual variable. Consequently, each update in DRVI can be carried out efficiently by solving a one-dimensional optimization problem. For concreteness, below we illustrate this idea for the two choices of $\rho$: TV distance and $\chi^{2}$ divergence. To this end, for any $V\in\mathbb{R}^{S}$ and any $\alpha\geq 0$, define the clipped vector $[V]_{\alpha}$ as The lemma below, which follows directly from Iyengar, provides an equivalent dual representation for the inner optimization problem in (7.10).

<!-- chunk {"id": "body-0986", "role": "body", "section": "\\\\nowfnt@font@subsection7.1.3 Theoretical guarantees: the case of TV distance", "weight": 1.0} -->

We begin with the setting in which the uncertainty set is defined using the total-variation distance. The following theorem develops an upper bound on the sample complexity of DRVI for identifying an $\varepsilon$-optimal robust policy.

<!-- chunk {"id": "body-0987", "role": "body", "section": "Remark 7.1", "weight": 1.0} -->

Note that Theorem 7.2). ‣ \nowfnt@font@subsection7.1.3 Theoretical guarantees: the case of TV distance ‣ \nowfnt@font@section7.1 Distributionally robust RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") is not only valid when invoking Algorithm 14. In fact, the theorem holds for any oracle planning algorithm (designed based on the empirical transitions $\widehat{P}^{\textsf{nom}}$) whose output policy $\widehat{\pi}$ obeys Thus, the statistical guarantee is largely independent of the specific planning algorithm employed, provided that the empirical planning error is sufficiently small.

<!-- chunk {"id": "body-0988", "role": "body", "section": "Remark 7.1", "weight": 1.0} -->

Next, we present a matching minimax lower bound. Taken collectively, these upper and lower bounds characterize the sample complexity of learning RMDPs under TV-based uncertainty and establish the statistical optimality of the model-based algorithm DRVI.

<!-- chunk {"id": "body-0989", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

We next interpret the preceding upper and lower bounds and discuss their implications for the sample complexity of learning RMDPs when the uncertainty set is specified via the TV distance.

<!-- chunk {"id": "body-0990", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

*Minimax-optimal sample complexity.* Theorem 7.2). ‣ \nowfnt@font@subsection7.1.3 Theoretical guarantees: the case of TV distance ‣ \nowfnt@font@section7.1 Distributionally robust RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") shows that DRVI (or any oracle planning algorithm satisfying the condition in Remark 7.1) achieves $\varepsilon$-accuracy using samples in total. Combined with the lower bound in Theorem 7.3. ‣ \nowfnt@font@subsection7.1.3 Theoretical guarantees: the case of TV distance ‣ \nowfnt@font@section7.1 Distributionally robust RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective"), this establishes the minimax optimality of DRVI (up to logarithmic factors) over a broad range of uncertainty levels $\sigma$.

<!-- chunk {"id": "body-0991", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

Importantly, the sample complexity scales linearly with the dimension of the state-action space and improves as the uncertainty level $\sigma$ increases in the regime $\sigma\gtrsim 1-\gamma$.

<!-- chunk {"id": "body-0992", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

*RMDPs can be easier to learn than standard MDPs under TV uncertainty.* Recall from Chapter 3 that learning a standard $\gamma$-discounted MDP with access to a generative model requires samples to achieve $\varepsilon$ accuracy. Comparing this with the RMDP sample complexity (7.16), we observe that learning RMDPs under TV uncertainty is at least as easy as --- if not easier than --- learning standard MDPs. In particular, when $\sigma\lesssim 1-\gamma$ is small, the sample complexity for learning RMDPs coincides with (7.17) for learning standard MDPs, which is as expected since the RMDP approaches the standard MDP when $\sigma=0$. In contrast, when $1-\gamma\lesssim\sigma<1$, the sample complexity for learning RMDPs simplifies to which improves upon the standard MDP counterpart by a factor of $\sigma/(1-\gamma)$.

<!-- chunk {"id": "body-0993", "role": "body", "section": "\\\\nowfnt@font@subsection7.1.4 Theoretical guarantees: the case of $\\chi^{2}$ divergence", "weight": 1.0} -->

We now turn to the setting in which the uncertainty set is specified by means of the $\chi^{2}$ divergence. As we shall see, the resulting sample complexity guarantees differ markedly from those obtained under TV-based uncertainty. The following theorem summarizes the corresponding upper bound.

<!-- chunk {"id": "body-0994", "role": "body", "section": "Remark 7.2", "weight": 1.0} -->

Analogous to Remark 7.1, the sample complexity guarantee in Theorem 7.4. ‣ \nowfnt@font@subsection7.1.4 Theoretical guarantees: the case of 𝜒² divergence ‣ \nowfnt@font@section7.1 Distributionally robust RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") extends beyond DRVI and remains valid for any oracle planning algorithm whose output policy $\widehat{\pi}$ satisfies $\big\|\widehat{V}^{\star,\sigma}-\widehat{V}^{\widehat{\pi},\sigma}\big\|_{\infty}\leq O\Big(\frac{\log(\frac{SAN}{(1-\gamma)\delta})}{N^{2}}\Big)$.

<!-- chunk {"id": "body-0995", "role": "body", "section": "Remark 7.2", "weight": 1.0} -->

In addition, to gauge the tightness of Theorem 7.4. ‣ \nowfnt@font@subsection7.1.4 Theoretical guarantees: the case of 𝜒² divergence ‣ \nowfnt@font@section7.1 Distributionally robust RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") and pin down the sample complexity limit under $\chi^{2}$-based uncertainty, we next present a minimax lower bound.

<!-- chunk {"id": "body-0996", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

We are now ready to discuss several important implications of the above theorems.

<!-- chunk {"id": "body-0997", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

*Nearly tight sample complexity.* In order to achieve $\varepsilon$-accuracy for RMDPs under the $\chi^{2}$ divergence, Theorem 7.4. ‣ \nowfnt@font@subsection7.1.4 Theoretical guarantees: the case of 𝜒² divergence ‣ \nowfnt@font@section7.1 Distributionally robust RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") asserts that a total number of samples on the order of is sufficient for DRVI (or any other oracle planning algorithm as discussed in Remark 7.2). Taking this together with the minimax lower bound in Theorem 7.5.

<!-- chunk {"id": "body-0998", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

‣ \nowfnt@font@subsection7.1.4 Theoretical guarantees: the case of 𝜒² divergence ‣ \nowfnt@font@section7.1 Distributionally robust RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") confirms that the sample complexity is optimal over a broad range of the uncertainty level $\sigma$ (when $\sigma\lesssim(1-\gamma)^{2}$ and $\sigma\gtrsim 1$).

<!-- chunk {"id": "body-0999", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

In particular, when $\sigma\lesssim(1-\gamma)^{2}$, the sample complexity upper bound $\widetilde{O}\left(\frac{SA}{(1-\gamma)^{3}\varepsilon^{2}}\right)$ is sharp and matches the minimax lower bound; when $(1-\gamma)^{2}\lesssim\sigma\lesssim 1$, the sample complexity upper bound is on the order of $\widetilde{O}\left(\frac{SA\sqrt{\sigma}}{(1-\gamma)^{4}\varepsilon^{2}}\right)$, leaving a gap of at most $\sqrt{\frac{1}{1-\gamma}}$ from the minimax lower bound; when $\sigma\gtrsim 1$, the sample complexity upper bound

<!-- chunk {"id": "body-1000", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

$\widetilde{O}\left(\frac{SA\sigma}{(1-\gamma)^{4}\varepsilon^{2}}\right)$ again matches the minimax lower bound.

<!-- chunk {"id": "body-1001", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

*RMDPs are harder to learn than standard MDPs under $\chi^{2}$ uncertainty.* The minimax lower bound developed in Theorem 7.5. ‣ \nowfnt@font@subsection7.1.4 Theoretical guarantees: the case of 𝜒² divergence ‣ \nowfnt@font@section7.1 Distributionally robust RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") reveals a striking contrast with the TV-distance case. Whereas TV uncertainty can make robust MDPs statistically easier to learn, $\chi^{2}$ uncertainty never reduces the sample complexity relative to standard MDPs. Indeed, several distinct regimes are worth highlighting: when $\sigma\lesssim 1-\gamma$, the lower bound reduces to which coincides with the sample complexity of standard MDPs; when $\sigma\gtrsim 1-\gamma$, the lower bound becomes which exceeds the standard MDP sample complexity by a factor of $\sigma/(1-\gamma)$.

<!-- chunk {"id": "body-1002", "role": "body", "section": "\\\\nowfnt@font@subsection7.1.5 Why are the TV and $\\chi^{2}$ cases markedly different?", "weight": 1.0} -->

The preceding results reveal a surprising phenomenon: the sample complexity of robust RL depends critically on both the size and the geometry of the uncertainty set. To gain intuition, consider how estimation errors propagate through a single value-iteration update (cf. (7.10)) from a fixed value function $V$, when the nominal transition kernel $P^{\textsf{nom}}$ is replaced by its empirical estimate $\widehat{P}^{\textsf{nom}}$. This leads to the following error terms in standard RL and robust RL, respectively: As a key distinction, the estimation error in standard RL is linear in the model estimation error $P^{\textsf{nom}}-\widehat{P}^{\textsf{nom}}$, whereas in robust RL, it is governed by an additional inner optimization over the uncertainty set, resulting in a generally nonlinear dependence that often lacks a closed-form characterization. We provide some brief remarks regarding $\delta_{\textsf{robust}}$ under both TV distance and $\chi^{2}$ divergence.

<!-- chunk {"id": "body-1003", "role": "body", "section": "\\\\nowfnt@font@subsection7.1.5 Why are the TV and $\\chi^{2}$ cases markedly different?", "weight": 1.0} -->

*TV uncertainty.* For uncertainty sets based on the TV distance, the dual representation in (7.13. ‣ \nowfnt@font@paragraphDistributionally robust value iteration. ‣ \nowfnt@font@subsection7.1.2 A model-based algorithm ‣ \nowfnt@font@section7.1 Distributionally robust RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) reveals that $\delta_{\textsf{robust}}$ behaves approximately linearly in $P^{\textsf{nom}}-\widehat{P}^{\textsf{nom}}$, much like $\delta_{\textsf{standard}}$. Intuitively, this is because TV-based uncertainty sets have a homogeneous shape across all states and exhibit an almost instance-independent structure (w.r.t. uncertainty set center). Moreover, when $\sigma\gtrsim 1-\gamma$, the robust value function of a fixed policy exhibits a substantially smaller dynamic range than its standard-RL counterpart.

<!-- chunk {"id": "body-1004", "role": "body", "section": "\\\\nowfnt@font@subsection7.1.5 Why are the TV and $\\chi^{2}$ cases markedly different?", "weight": 1.0} -->

This favorable low-variance statistical property ultimately leads to improved data efficiency and explains why robust RL can require fewer samples than standard RL under TV uncertainty.

<!-- chunk {"id": "body-1005", "role": "body", "section": "\\\\nowfnt@font@subsection7.1.5 Why are the TV and $\\chi^{2}$ cases markedly different?", "weight": 1.0} -->

*$\chi^{2}$ uncertainty.* The situation is fundamentally different for uncertainty sets based on the $\chi^{2}$ divergence. In this case, $\delta_{\textsf{robust}}$ becomes highly nonlinear and can significantly amplify the model estimation error $P^{\textsf{nom}}-\widehat{P}^{\textsf{nom}}$. This effect stems from the heterogeneous structure of the $\chi^{2}$ uncertainty sets, which varies across states and depends strongly on the specific center of the set ($P^{\textsf{nom}}$ or $\widehat{P}^{\textsf{nom}}$). As a result, small perturbations in the nominal transition kernel can induce substantially larger perturbations in the robust Bellman update. This amplification effect leads to the increased sample complexity observed under $\chi^{2}$ uncertainty.

<!-- chunk {"id": "body-1006", "role": "body", "section": "\\\\nowfnt@font@section7.2 Competitive multi-agent RL", "weight": 1.0} -->

The field of multi-agent reinforcement learning (MARL) studies how multiple agents interact and make decisions in a shared dynamic environment. Recent breakthroughs in game playing and multi-robot control epitomize its broad applicability. In many applications, however, agents have conflicting objectives and must act strategically to maximize their individual utilities. Such competitive interactions are commonly modeled as Markov games (MGs) --- also known as stochastic games --- which provide a mathematically rigorous and versatile framework for studying competitive MARL.

<!-- chunk {"id": "body-1007", "role": "body", "section": "\\\\nowfnt@font@section7.2 Competitive multi-agent RL", "weight": 1.0} -->

In competitive settings, the goal is typically to learn certain equilibrium strategy profiles, most notably the Nash equilibria. A key challenge in modern applications is data efficiency: agents often have little prior knowledge of the environment and must learn effective strategies through interaction, often in high-dimensional environments. Despite significant progress, the sample complexity of learning equilibrium strategies in MARL was poorly understood until fairly recently, even in the fundamental setting of two-player zero-sum Markov games.

<!-- chunk {"id": "body-1008", "role": "body", "section": "\\\\nowfnt@font@subsection7.2.1 Markov games: preliminaries", "weight": 1.0} -->

In this section, we introduce the basic framework of Markov games, together with two important solution concepts: Nash equilibrium and coarse correlated equilibrium. For simplicity, we restrict our attention to finite-horizon, non-stationary Markov games.

<!-- chunk {"id": "body-1009", "role": "body", "section": "\\\\nowfnt@font@paragraphMarkov games", "weight": 1.0} -->

A finite-horizon, non-stationary multi-agent general-sum Markov game, denoted by $\mathcal{MG}=\big\{{\mathcal{S}},\{{\mathcal{A}}_{i}\}_{1\leq i\leq m},H,P,r\big\}$, models the interaction of $m$ agents in a shared dynamic environment, where agents may have competing objectives. The components of $\mathcal{MG}$ are defined as follows. ${\mathcal{S}}=\{1,\cdots,S\}$: the state space of the shared environment, consisting of $S$ different states. $\mathcal{A}_{i}=\{1,\cdots,A_{i}\}$: the action space of the $i$-th agent ($1\leq i\leq m$), consisting of $A_{i}$ actions.

<!-- chunk {"id": "body-1010", "role": "body", "section": "\\\\nowfnt@font@paragraphMarkov games", "weight": 1.0} -->

$\mathcal{A}$ and $\mathcal{A}_{-i}$: the joint action space of all agents and the joint action space excluding agent $i$, respectively, defined by Throughout, we use $\bm{a}\in{\mathcal{A}}$ (resp. $\bm{a}_{-i}\in{\mathcal{A}}_{-i}$) to denote a joint action profile of all agents (resp. all agents except agent $i$). $H$: the horizon length. $P=\{P_{h}\}_{1\leq h\leq H}$, with $P_{h}:{\mathcal{S}}\times{\mathcal{A}}\rightarrow\Delta({\mathcal{S}})$: the probability transition kernel of $\mathcal{MG}$.

<!-- chunk {"id": "body-1011", "role": "body", "section": "\\\\nowfnt@font@paragraphMarkov games", "weight": 1.0} -->

Specifically, for any $(s,\bm{a},h)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]$, $r_{i,h}(s,\bm{a})$ stands for the immediate reward received by agent $i$ at step $h$ when the Markov game is in state $s$ and the joint action profile is $\bm{a}$. Throughout, rewards are assumed to be normalized so that $r_{i,h}(s,\bm{a})\in$ for any $(s,\bm{a},h,i)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]\times[m]$.

<!-- chunk {"id": "body-1012", "role": "body", "section": "\\\\nowfnt@font@paragraphMarkov games", "weight": 1.0} -->

An important special case is the *two-player zero-sum Markov game*, which satisfies denoted by $\mathcal{MG}=\big\{{\mathcal{S}},\{{\mathcal{A}}_{1},{\mathcal{A}}_{2}\},H,P,r\big\}$. Following standard convention, we assume that $r_{1,h}\geq 0$ for all $h\in[H]$,^22^ 2 Since $r_{2,h}=-r_{1,h}\leq 0$, the reward normalization assumption is violated for player 2. This can be remedied by adding a constant shift to $r_{2,h}$, which typically does not affect the equilibrium strategies or the learning problem. and refer to player 1 and player 2 as the *max-player* and *min-player*, respectively. See Figure 7.1 for an illustration.

<!-- chunk {"id": "body-1013", "role": "body", "section": "\\\\nowfnt@font@paragraphMarkov policies", "weight": 1.0} -->

Having specified the dynamics of a Markov game, we now turn to the policies used by the agents. Throughout this section, we focus on the class of *Markov policies*, under which each agent's action depends only on the current state $s$ and the current step number $h$, and not on the previously visited states of the game.

<!-- chunk {"id": "body-1014", "role": "body", "section": "\\\\nowfnt@font@paragraphMarkov policies", "weight": 1.0} -->

A joint Markov policy can be defined analogously: we let $\pi=(\pi_{1},\ldots,\pi_{m}):{\mathcal{S}}\times[H]\rightarrow\Delta({\mathcal{A}})$ represent a joint Markov policy of all agents, where the joint actions of all agents in state $s$ and step $h$ are chosen according to the joint distribution specified by $\pi_{h}(\cdot\,|\,s)=(\pi_{1,h},\ldots,\pi_{m,h})(\cdot\,|\,s)\in\Delta({\mathcal{A}})$. For any given joint policy $\pi$, we employ $\pi_{-i}$ to represent the policies of all agents except agent $i$, and similarly use $\pi_{-i,h}$ to denote the corresponding policies at step $h$.

<!-- chunk {"id": "body-1015", "role": "body", "section": "\\\\nowfnt@font@paragraphMarkov policies", "weight": 1.0} -->

Additionally, a joint policy $\pi$ is said to be a product policy if the agents act independently under $\pi$; equivalently, this means the joint action distribution factorizes across agents. In this case, we write $\pi=\pi_{1}\times\cdots\times\pi_{m}$ to indicate that $\pi$ is a product policy.

<!-- chunk {"id": "body-1016", "role": "body", "section": "\\\\nowfnt@font@paragraphValue functions", "weight": 1.0} -->

Consider a Markovian trajectory $\{(s_{h},\bm{a}_{h})\}_{1\leq h\leq H}$, where $s_{h}\in{\mathcal{S}}$ is the state and $\bm{a}_{h}\in{\mathcal{A}}$ is the joint action profile at step $h$. For any given joint policy $\pi$ and any step $h\in[H]$, the value function $V_{i,h}^{\pi}:{\mathcal{S}}\rightarrow\mathbb{R}$ of agent $i$ is defined as where the expectation is taken over the Markovian trajectory with the $m$ agents jointly executing policy $\pi$ (conditional on $s_{h}=s$).

<!-- chunk {"id": "body-1017", "role": "body", "section": "\\\\nowfnt@font@paragraphValue functions", "weight": 1.0} -->

Similarly, we define the Q-function $Q_{i,h}^{\pi}:{\mathcal{S}}\times{\mathcal{A}}\rightarrow\mathbb{R}$ of the $i$-th agent under policy $\pi$ as follows which differs from $V_{i,h}^{\pi}(s)$ only in that the action at step $h$ is fixed to be $\bm{a}$.

<!-- chunk {"id": "body-1018", "role": "body", "section": "\\\\nowfnt@font@paragraphValue functions", "weight": 1.0} -->

In addition, consider the case where all agents except agent $i$ follow the joint policy $\pi_{-i}$, while agent $i$ independently executes a policy $\pi^{\prime}_{i}$. We denote by $V_{i,h}^{\pi^{\prime}_{i}\times\pi_{-i}}$ the value function resulting from this joint policy $\pi^{\prime}_{i}\times\pi_{-i}$.

<!-- chunk {"id": "body-1019", "role": "body", "section": "\\\\nowfnt@font@paragraphValue functions", "weight": 1.0} -->

Optimizing over all policies $\pi^{\prime}_{i}$ of agent $i$, we further define It is well known that there exists at least one policy, denoted by $\pi_{i}^{\star}\big(\pi_{-i}\big):{\mathcal{S}}\times[H]\rightarrow\Delta(\mathcal{A}_{i})$, that can simultaneously attain $V_{i,h}^{\star,\pi_{-i}}(s)$ for all $h\in[H]$ and all $s\in{\mathcal{S}}$. Such a policy is often referred to as a *best-response policy*. Importantly, the best-response policy $\pi_{i}^{\star}\big(\pi_{-i}\big)$ is the best among all policies of the $i$-th agent executed independently of $\pi_{-i}$.

<!-- chunk {"id": "body-1020", "role": "body", "section": "\\\\nowfnt@font@paragraphValue functions", "weight": 1.0} -->

Furthermore, if we freeze $\pi_{-i}$, then the Bellman optimality condition for agent $i$ can be expressed as) for all $(s,h,i)\in{\mathcal{S}}\times[H]\times[m]$, where the joint action profile $\bm{a}$ is composed of agent $i$'s action $a_{i}$ and the remaining agents' actions $\bm{a}_{-i}$. The terminal value function is set to be $V_{i,H+1}^{\star,\pi_{-i}}=0$.

<!-- chunk {"id": "body-1021", "role": "body", "section": "\\\\nowfnt@font@paragraphEquilibria of Markov games", "weight": 1.0} -->

In a multi-agent Markov game, each agent wishes to maximize its own value function. Since agents may have competing objectives, identifying appropriate equilibrium solutions has become a central theme in the study of Markov games. Two of the most widely studied solution concepts are the Nash equilibrium (NE) and the coarse correlated equilibrium (CCE), which we briefly introduce below.

<!-- chunk {"id": "body-1022", "role": "body", "section": "\\\\nowfnt@font@paragraphEquilibria of Markov games", "weight": 1.0} -->

Nash equilibrium (NE). A product policy $\pi=\pi_{1}\times\cdots\times\pi_{m}$ is said to be a (mixed-strategy) Nash equilibrium of $\mathcal{MG}$ if the following holds: In other words, conditional on the current policies of all other agents and the assumption that all agents take actions independently, no agent can improve its value by unilaterally deviating from its current policy. Thus, under a Nash equilibrium, every agent is playing a best response to the policies of the opponents.

<!-- chunk {"id": "body-1023", "role": "body", "section": "\\\\nowfnt@font@paragraphEquilibria of Markov games", "weight": 1.0} -->

Coarse correlated equilibrium (CCE). A joint policy $\pi$ is said to be a coarse correlated equilibrium of $\mathcal{MG}$ if Like a Nash equilibrium, a CCE guarantees that no agent can benefit from a unilateral deviation performed independently of the others. The key distinction is that a CCE permits correlation among the agents' actions, whereas a Nash equilibrium requires the joint policy to factorize across agents. Consequently, every Nash equilibrium is also a CCE, although the converse does not generally hold.

<!-- chunk {"id": "body-1024", "role": "body", "section": "\\\\nowfnt@font@paragraphEquilibria of Markov games", "weight": 1.0} -->

For general-sum Markov games, computing a Nash equilibrium is well known to be computationally intractable in general (specifically, PPAD-hard). This computational barrier motivates the study of alternative equilibrium notions, such as the CCE, which can often be computed efficiently via standard mathematical programming techniques. Another widely studied notion is the correlated equilibrium (CE), which sits between NE and CCE; we omit a detailed discussion of the CE in this chapter.

<!-- chunk {"id": "body-1025", "role": "body", "section": "\\\\nowfnt@font@subsection7.2.2 Problem formulation", "weight": 1.0} -->

In many applications, the underlying Markov game is unknown and must be learned from data. As in single-agent RL, MARL has been studied under a variety of data collection mechanisms. To keep the exposition focused and concise, this section restricts attention to the generative-model setting. While idealized, this framework already captures some challenges unique to multi-agent scenarios and provides a useful starting point for understanding other important settings, including online Markov games and offline Markov games.

<!-- chunk {"id": "body-1026", "role": "body", "section": "\\\\nowfnt@font@paragraphSampling from a generative model", "weight": 1.0} -->

Throughout this section, we assume access to a generative model. In each query, the learner may choose an arbitrary state-action-step tuple $(s,\bm{a},h)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]$ and obtain an independent sample Here and throughout the section, we use boldface $\bm{a}$ to emphasize that it represents a joint action profile of all agents.

<!-- chunk {"id": "body-1027", "role": "body", "section": "\\\\nowfnt@font@paragraphSampling from a generative model", "weight": 1.0} -->

While this sampling model resembles its counterpart in single-agent RL, the resulting statistical challenges can be markedly different. In particular, whereas a nearly uniform allocation of samples across state-action-step tuples is often sufficient in single-agent RL, data-efficient learning in Markov games frequently requires highly adaptive sampling strategies, as we shall illustrate momentarily.

<!-- chunk {"id": "body-1028", "role": "body", "section": "\\\\nowfnt@font@paragraphGoal", "weight": 1.0} -->

In practice, it might be challenging to compute an exact equilibrium, and instead one would seek to find approximate solutions. Accordingly, the goal of this section is to learn an $\varepsilon$-approximate equilibrium (either NE or CCE) of $\mathcal{MG}=\big\{{\mathcal{S}},\{{\mathcal{A}}_{i}\}_{1\leq i\leq m},H,P,r\big\}$ using as few samples as possible, or equivalently, with a minimal number of calls to the generative model.

<!-- chunk {"id": "body-1029", "role": "body", "section": "\\\\nowfnt@font@paragraphGoal", "weight": 1.0} -->

To formalize this objective, we need to define the $\varepsilon$-approximate equilibrium.

<!-- chunk {"id": "body-1030", "role": "body", "section": "\\\\nowfnt@font@paragraphGoal", "weight": 1.0} -->

NE --- or more concisely, $\varepsilon$-Nash --- if the resultant suboptimality gap obeys $\mathsf{gap}(\pi_{\mathsf{NE}})\leq\varepsilon$.

<!-- chunk {"id": "body-1031", "role": "body", "section": "\\\\nowfnt@font@paragraphGoal", "weight": 1.0} -->

Similarly, a joint (and possibly correlated) policy $\pi_{\mathsf{CCE}}$ is said to be an $\varepsilon$-approximate CCE --- or more concisely, $\varepsilon$-CCE --- if $\mathsf{gap}(\pi_{\mathsf{CCE}})\leq\varepsilon$. A key objective is therefore to characterize the sample complexity required to learn such $\varepsilon$-approximate equilibria.

<!-- chunk {"id": "body-1032", "role": "body", "section": "\\\\nowfnt@font@subsection7.2.3 A model-based algorithm", "weight": 1.0} -->

A straightforward and natural model-based approach to equilibrium learning in Markov games is the plug-in estimator, which first constructs an empirical estimate of the underlying Markov game from data samples and then computes an equilibrium of the empirical Markov game using classical planning methods. More specifically, the procedure consists of the following two stages.

<!-- chunk {"id": "body-1033", "role": "body", "section": "\\\\nowfnt@font@subsection7.2.3 A model-based algorithm", "weight": 1.0} -->

Model estimation. For each state-joint-action-step tuple $(s,\bm{a},h)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]$, draw $N$ independent samples from the generative model: Using these samples, construct an empirical transition kernel $\widehat{P}$ according to for every $(s,\bm{a},h)\in{\mathcal{S}}\times{\mathcal{A}}\times[H]$. That is, $\widehat{P}_{h}(s^{\prime}\mid s,\bm{a})$ records the empirical frequency with which the tuple $(s,\bm{a},h)$ transitions to state $s^{\prime}$.

<!-- chunk {"id": "body-1034", "role": "body", "section": "\\\\nowfnt@font@subsection7.2.3 A model-based algorithm", "weight": 1.0} -->

Planning. Compute either a Nash equilibrium $\widehat{\pi}_{\mathsf{NE}}$ or a coarse correlated equilibrium $\widehat{\pi}_{\mathsf{CCE}}$ of $\widehat{\mathcal{MG}}$ using an appropriate planning oracle. For instance, NE in two-player zero-sum Markov games can be efficiently computed by Nash value iteration, while CCE in general-sum Markov games can be obtained using linear-programming-based methods, no-external-regret learning dynamics, among others.

<!-- chunk {"id": "body-1035", "role": "body", "section": "\\\\nowfnt@font@subsection7.2.3 A model-based algorithm", "weight": 1.0} -->

The above plug-in estimator provides perhaps the most direct way of extending model-based algorithms for single-agent RL (see Section 3.5) to the problem of equilibrium learning. A natural question is therefore: how many samples are required for this approach to compute an approximate equilibrium? The following theorem provides an answer.

<!-- chunk {"id": "body-1036", "role": "body", "section": "\\\\nowfnt@font@subsection7.2.4 Breaking the curse of multi-agency", "weight": 1.0} -->

Motivated by the goal of overcoming the curse of multi-agency in Markov games, a recent line of work sought to design equilibrium learning algorithms that can achieve a significantly improved sample complexity than the plug-in estimator discussed in Section 7.2.3. We discuss one such algorithm, termed Q-FTRL, developed by Li et al. for the generative-model setting.

<!-- chunk {"id": "body-1037", "role": "body", "section": "\\\\nowfnt@font@subsection7.2.4 Breaking the curse of multi-agency", "weight": 1.0} -->

At a high level, Q-FTRL combines two powerful ideas from the RL and online learning literature: optimism in the face of uncertainty, implemented through upper confidence bounds (UCBs) as in online RL (see Chapter 5), and online adversarial learning via the Follow-the-Regularized-Leader (FTRL) framework. A key feature of the algorithm is its use of adaptive sampling, which directs data collection toward statistically informative regions of the state-joint-action space from each agent's perspective independently, and thereby mitigates the curse of multi-agency. This stands in sharp contrast to the single-agent generative-model setting discussed in Chapter 3, where a uniform, non-adaptive allocation of samples is often sufficient. More broadly, Q-FTRL reveals how ideas originating from online RL (see Chapter 5) can play a pivotal role even in the generative-model setting.

<!-- chunk {"id": "body-1038", "role": "body", "section": "\\\\nowfnt@font@subsection7.2.4 Breaking the curse of multi-agency", "weight": 1.0} -->

Since the Q-FTRL algorithm is considerably more sophisticated than the model-based methods introduced in previous chapters, we omit full algorithmic details and refer the interested reader to Li et al. for a complete description. In the sequel, we present its statistical guarantees and discuss their implications.

<!-- chunk {"id": "body-1039", "role": "body", "section": "\\\\nowfnt@font@section7.3 Federated RL", "weight": 1.0} -->

Collecting, through a single agent, an enormous amount of data required by RL is often prohibitively time-consuming and, in many applications, infeasible. As a result, practical implementations of RL systems often deploy multiple agents to interact with the environment and gather data in parallel. This decentralized data-collection paradigm has motivated the development of distributed and federated RL algorithms, enabling agents to collaboratively learn an optimal policy without actually communicating the collected data to a centralized server. Ideally, such methods would achieve a linear speedup with respect to the number of participating agents.

<!-- chunk {"id": "body-1040", "role": "body", "section": "\\\\nowfnt@font@section7.3 Federated RL", "weight": 1.0} -->

This federated approach to RL has attracted growing attention, as it significantly reduces bandwidth requirements while offering improved privacy and security guarantees compared to fully centralized approaches. At the same time, the federated setting introduces new statistical and algorithmic challenges that are absent in classical single-agent RL. In this section, we use federated Q-learning as a representative example to illustrate some of these challenges and discuss the fundamental statistical questions arising due to communication constraints.

<!-- chunk {"id": "body-1041", "role": "body", "section": "\\\\nowfnt@font@subsection7.3.1 Federated synchronous Q-learning", "weight": 1.0} -->

As a case study, we consider federated synchronous Q-learning, in which all state-action pairs are updated simultaneously, and each agent is assumed to have access to a generative model (or simulator). This provides a natural framework for studying the interplay between communication constraints and statistical efficiency in federated RL.

<!-- chunk {"id": "body-1042", "role": "body", "section": "\\\\nowfnt@font@paragraphProblem setup", "weight": 1.0} -->

Consider a federated RL setting with $K$ agents interacting with the same discounted infinite-horizon MDP $\mathcal{M}=\{{\mathcal{S}},{\mathcal{A}},P,r,\gamma\}$. We focus on the *synchronous* setting, where each agent $k\in[K]$ has access to the generative model of the underlying MDP. At iteration $t$, for every state-action pair $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, each agent $k$ can independently query the generative model and obtain a fresh sample The agents perform local updates using their own samples and may periodically synchronize their estimates through a central server. The goal is to collaboratively learn the optimal Q-function $Q^{\star}$, while reducing the communication overhead associated with synchronizing the agents' local estimates.

<!-- chunk {"id": "body-1043", "role": "body", "section": "\\\\nowfnt@font@paragraphAlgorithm description: FedSynQ", "weight": 1.0} -->

We now describe a natural federated synchronous Q-learning algorithm, dubbed FedSynQ, which alternates between local Q-learning updates and periodic synchronization across agents. The complete procedure is summarized in Algorithm 15.

<!-- chunk {"id": "body-1044", "role": "body", "section": "\\\\nowfnt@font@paragraphAlgorithm description: FedSynQ", "weight": 1.0} -->

The FedSynQ algorithm initializes, at each agent $k\in[K]$, a local Q-function estimate $Q_{0}^{k}=Q_{0}$. At the beginning of each iteration $t\geq 1$, agent $k$ maintains a local Q-function estimate $Q_{t-1}^{k}$ together with the corresponding value function estimate $V_{t-1}^{k}$: Each iteration $t$ performs the following two steps.

<!-- chunk {"id": "body-1045", "role": "body", "section": "\\\\nowfnt@font@paragraphAlgorithm description: FedSynQ", "weight": 1.0} -->

Local updates. Each agent $k$ first updates *all* entries of its local Q-function estimate $Q_{t-1}^{k}$ independently using the standard synchronous Q-learning update rule, yielding the following *intermediate* Q-function estimate: for all $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$, where $s_{t}^{k}(s,a)$ is generated according to (7.27), and $0<\eta<1$ is the learning rate.

<!-- chunk {"id": "body-1046", "role": "body", "section": "\\\\nowfnt@font@paragraphAlgorithm description: FedSynQ", "weight": 1.0} -->

Periodic synchronization and averaging. Every $\tau\geq 1$ iterations --- where $\tau$ denotes the synchronization period --- the agents synchronize their local Q-function estimates through a central server. At each synchronization round, the server averages the intermediate Q-function estimates $\{Q_{t-\frac{1}{2}}^{k}\}_{k=1}^{K}$ and broadcasts the resulting estimate back to all agents. Consequently, the updated Q-function estimate at the end of iteration $t$ can be expressed as for all $(s,a)\in{\mathcal{S}}\times{\mathcal{A}}$.

<!-- chunk {"id": "body-1047", "role": "body", "section": "\\\\nowfnt@font@paragraphAlgorithm description: FedSynQ", "weight": 1.0} -->

After $T$ iterations, the FedSynQ algorithm outputs the averaged Q-function estimate Without loss of generality, we assume that $T$ is divisible by the synchronization period $\tau$. The resulting communication complexity can be measured by which corresponds to the total number of communication rounds.

<!-- chunk {"id": "body-1048", "role": "body", "section": "\\\\nowfnt@font@paragraphAlgorithm description: FedSynQ", "weight": 1.0} -->

1 inputs: discount factor γ, reward function r, learning rate 0 < η < 1, number of agents K, synchronization period τ, number of iterations T, initial guess Q0. 2 initialize Q0k ← Q0 for all k. 5 draw $s_{t}^{k}(s,a)\overset{\mathrm{ind.}}{\sim}P(\cdot\,|\,s,a)$ for every (s, a) ∈ 𝒮 × 𝒜. 6 compute $Q_{t-\frac{1}{2}}^{k}$ according to (7.28). 7 compute Qtk according to (7.29). 8 return: ${Q}_{T}=\frac{1}{K}\sum_{k}Q_{T}^{k}$. Algorithm 15: Federated synchronous Q-learning (FedSynQ)

<!-- chunk {"id": "body-1049", "role": "body", "section": "\\\\nowfnt@font@paragraphTheoretical guarantees", "weight": 1.0} -->

We are now in a position to establish non-asymptotic performance guarantees for FedSynQ.

<!-- chunk {"id": "body-1050", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

Theorem 7.9. ‣ \nowfnt@font@paragraphTheoretical guarantees. ‣ \nowfnt@font@subsection7.3.1 Federated synchronous Q-learning ‣ \nowfnt@font@section7.3 Federated RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective") implies that, to obtain an $\varepsilon$-accurate estimate of the optimal Q-function in an $\ell_{\infty}$ sense, each agent requires at most samples, where each agent draws $SA$ samples at each iteration. This theorem yields several implications as follows.

<!-- chunk {"id": "body-1051", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

Linear speedup. The per-agent sample complexity in (7.31) enjoys a linear improvement with respect to the number of agents $K$. For comparison, recall from Chapter 4 that the sharp sample complexity of single-agent synchronous Q-learning is $\widetilde{\Theta}\left(\frac{SA}{(1-\gamma)^{4}\varepsilon^{2}}\right)$ for $\varepsilon\in$. Consequently, the federated setting provably achieves faster learning whenever $K\gtrsim\frac{1}{1-\gamma}$ up to logarithmic factors, provided that $\varepsilon\in$.

<!-- chunk {"id": "body-1052", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

Communication efficiency. A key feature of this federated setting is the use of periodic averaging to reduce communication costs. According to (7.30a. ‣ \nowfnt@font@paragraphTheoretical guarantees. ‣ \nowfnt@font@subsection7.3.1 Federated synchronous Q-learning ‣ \nowfnt@font@section7.3 Federated RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")), the above theory requires the synchronization period $\tau$ to scale inversely with the learning rate $\eta$, suggesting that more frequent communication may be needed to compensate for the greater discrepancy of local updates under larger learning rates. To gain further insight, consider the regime where $K\gtrsim\frac{1}{1-\gamma}$ and $\varepsilon\lesssim\frac{1}{K(1-\gamma)^{2}}$. Substituting the learning rate (7.30c. ‣ \nowfnt@font@paragraphTheoretical guarantees.

<!-- chunk {"id": "body-1053", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

‣ \nowfnt@font@subsection7.3.1 Federated synchronous Q-learning ‣ \nowfnt@font@section7.3 Federated RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) into the upper bound (7.30a. ‣ \nowfnt@font@paragraphTheoretical guarantees. ‣ \nowfnt@font@subsection7.3.1 Federated synchronous Q-learning ‣ \nowfnt@font@section7.3 Federated RL ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")) suggests a feasible synchronization period as This leads to a communication complexity no larger than which is nearly independent of the target accuracy level $\varepsilon$.

<!-- chunk {"id": "body-1054", "role": "body", "section": "\\\\nowfnt@font@paragraphImplications", "weight": 1.0} -->

Finally, we note that the communication efficiency of FedSynQ can be further improved by employing more orchestrated communication schedules; see, e.g., Woo et al.; Salgia and Chi.

<!-- chunk {"id": "body-1055", "role": "body", "section": "\\\\nowfnt@font@subsection7.3.2 Trade-offs between statistical and communication efficiency", "weight": 1.0} -->

A central challenge in the design of federated RL algorithms, including federated Q-learning, is to address the natural tension between sample and communication complexities. At one extreme, one may adopt a fully centralized approach that gathers all locally collected data at a central server and then runs a statistically optimal RL algorithm using all samples. While this naïve strategy trivially achieves the optimal sample complexity, it incurs a very large --- and often prohibitive --- communication cost. In contrast, several recently proposed federated RL algorithms (e.g., Khodadadian et al.; Woo et al. ) operate in a more communication-efficient fashion. By reducing the frequency of synchronization between agents and a central server, these methods significantly lower communication costs relative to the fully centralized approach, albeit often at the expense of suboptimal sample complexity.

<!-- chunk {"id": "body-1056", "role": "body", "section": "\\\\nowfnt@font@subsection7.3.2 Trade-offs between statistical and communication efficiency", "weight": 1.0} -->

These results hint at the existence of a fundamental trade-off between sample and communication complexities in federated RL. To fully appreciate the statistical benefits from collaboration, one must understand the price of collaboration, i.e., the minimum amount of communication required to realize such gains. In what follows, we study this trade-off within the class of federated Q-learning algorithms with intermittent communication, which encompasses various communication-efficient schemes.

<!-- chunk {"id": "body-1057", "role": "body", "section": "\\\\nowfnt@font@paragraphIntermittent-communication protocols", "weight": 1.0} -->

Consider a popular class of intermittent communication protocols in federated learning. Under such protocols, agents communicate intermittently --- namely, only at selected synchronization rounds --- sharing their updated estimates of $Q^{\star}$ either with one another or through a central server. Between communication rounds, each agent performs local stochastic-approximation-type updates using only its locally available data, much like a single-agent Q-learning algorithm. As such, intermittent communication provides a natural framework to extend single-agent Q-learning to the federated setting while reducing communication costs. This class of protocols has been extensively studied in federated learning and distributed optimization and has played a central role in establishing communication lower bounds for distributed stochastic optimization problems.

<!-- chunk {"id": "body-1058", "role": "body", "section": "\\\\nowfnt@font@paragraphIntermittent-communication protocols", "weight": 1.0} -->

A generic federated Q-learning algorithm with intermittent communication is outlined in Algorithm 16. This generic algorithm is specified by five parameters: the total number of updates $T$; the number of communication rounds $C_{\mathsf{round}}$; a step size schedule $\{\eta_{t}\}_{t=1}^{T}$; a communication schedule $\mathcal{C}=\{t_{r}\}_{r=1}^{R}$; At iteration $t$, each agent $k$ computes $\{\widehat{{\mathcal{T}}}_{b}(Q_{t-1}^{k})\}_{b=1}^{B}$, a minibatch of i.i.d.

<!-- chunk {"id": "body-1059", "role": "body", "section": "\\\\nowfnt@font@paragraphIntermittent-communication protocols", "weight": 1.0} -->

sample Bellman operators $\widehat{{\mathcal{T}}}_{b}(\cdot)$, $b=1,\ldots,B$, applied to its current estimate $Q_{t-1}^{k}$, using $B$ samples from the generative model for each $(s,a)$ pair, and obtains an intermediate local estimate using the Q-learning update rule as follows: Here, $\eta_{t}\in(0,1]$ denotes the learning rate at iteration $t$. The resulting intermediate estimates are synchronized and averaged according to the communication schedule $\mathcal{C}=\{t_{r}\}_{r=1}^{C_{\mathsf{round}}}$ (which consists of $C_{\mathsf{round}}$ synchronization rounds). Specifically, Here, the averaging step may be replaced by any distributed mean estimation routine, including variants that include compression to control the bit-level costs.

<!-- chunk {"id": "body-1060", "role": "body", "section": "\\\\nowfnt@font@paragraphIntermittent-communication protocols", "weight": 1.0} -->

Without loss of generality, we assume $t_{C_{\mathsf{round}}}=T$, i.e., the final iterates are always synchronized. Evidently, the number of samples taken per agent for each state-action pair is $N=BT$.

<!-- chunk {"id": "body-1061", "role": "body", "section": "\\\\nowfnt@font@paragraphIntermittent-communication protocols", "weight": 1.0} -->

1 input: discount factor γ, reward function r, number of iterations T, learning rates {ηt}t = 1T, number of synchronization rounds R, synchronization schedule 𝒞 = {tr}r = 1R, batch size B. 2 initialize Q0k ← 0 for all 1 ≤ k ≤ K. 5 compute $Q_{t-\frac{1}{2}}^{k}$ according to (7.32). 6 compute Qtk according to (7.33). Algorithm 16: A generic federated Q-learning algorithm 𝒜

<!-- chunk {"id": "body-1062", "role": "body", "section": "Remark 7.3 (Tightness of the communication lower bound)", "weight": 1.0} -->

Salgia and Chi developed a companion variance-reduced federated Q-learning algorithm that simultaneously achieves order-optimal sample and communication complexities, thereby establishing the tightness of the communication lower bound presented above.

<!-- chunk {"id": "body-1063", "role": "body", "section": "\\\\nowfnt@font@section7.4 Statistical inference in RL", "weight": 1.0} -->

While most of this monograph has focused on learning value functions and near-optimal policies, many practical RL applications also require reliable measures of uncertainty to assess the quality of these estimates. For instance, constructing valid confidence intervals for value functions is often an important step in supporting downstream decision-making, not to mention its key role in the design of UCB- and LCB-based algorithms discussed in previous chapters. Achieving statistically efficient inference and uncertainty quantification typically requires establishing a distributional theory for the estimators of interest. Motivated by the high-dimensional nature of modern RL problems, a substantial body of recent work has focused on developing non-asymptotic distributional guarantees that remain valid well beyond classical asymptotic regimes. Moreover, since many RL algorithms produce estimates through iterative updates, statistical inference often needs to be developed in a manner that accommodates the online, iterative nature of the learning procedure.

<!-- chunk {"id": "body-1064", "role": "body", "section": "\\\\nowfnt@font@section7.4 Statistical inference in RL", "weight": 1.0} -->

We note that statistical inference for RL is a broad and rapidly growing area; see Shi for a recent overview. In this section, rather than attempting a comprehensive treatment, we use TD learning as a case study to illustrate some of the key ideas in enabling statistical inference and non-asymptotic distributional theory for RL. Recall that in Section 4.2, we have established non-asymptotic convergence guarantees of synchronous TD learning and showed that its sample complexity in the generative-model setting achieves minimax-optimal rates; such results, however, typically suppress pre-constants and logarithmic factors, both of which can have a substantial impact on the accuracy of the resulting confidence intervals. A complementary thread of work focused on the asymptotic behavior of TD learning, demonstrating that, when combined with Polyak-Ruppert averaging, the TD iterates converge to a Gaussian distribution in the asymptotic large-sample limit (e.g., Fort; Mou et al.; Borkar et al.; Li et al. ). While informative, such asymptotic results may not directly address finite-sample inference.

<!-- chunk {"id": "body-1065", "role": "body", "section": "\\\\nowfnt@font@section7.4 Statistical inference in RL", "weight": 1.0} -->

In this section, we review some recent developments that extend these results to develop non-asymptotic distributional guarantees for the finite-sample regime.

<!-- chunk {"id": "body-1066", "role": "body", "section": "\\\\nowfnt@font@subsection7.4.1 Setting and algorithm", "weight": 1.0} -->

For concreteness, we focus on a simple variant of TD learning for estimating the value function $V^{\pi}$ of a fixed policy $\pi$ in a discounted infinite-horizon MDP $\mathcal{M}=({\mathcal{S}},{\mathcal{A}},P,r,\gamma)$. Akin to Section 4.2, we consider here an idealized setting in which the agent has access to a sequence of i.i.d. samples; specifically, the data sequence consists of for some state distribution $\mu\in\Delta({\mathcal{S}})$ satisfying $\lambda_{0}=\min_{s\in S}\mu(s)>0$. In practice, the state-action-reward tuples are often generated sequentially along a Markovian trajectory; here, we adopt the i.i.d. setting to simplify the exposition and avoid additional technical complications.

<!-- chunk {"id": "body-1067", "role": "body", "section": "\\\\nowfnt@font@subsection7.4.1 Setting and algorithm", "weight": 1.0} -->

The TD learning variant considered in this section maintains an estimate $V_{t}:{\mathcal{S}}\to\mathbb{R}$ of the target value function and utilizes one sample tuple in each iteration. At iteration $t$, it updates the value estimate according to where $0<\eta_{t}<1$ denotes the learning rate at iteration $t$.

<!-- chunk {"id": "body-1068", "role": "body", "section": "\\\\nowfnt@font@subsection7.4.1 Setting and algorithm", "weight": 1.0} -->

As discussed in Section 4.2, TD learning can be viewed as a stochastic approximation procedure for finding the fixed point of the Bellman operator. A classical technique for reducing the variability of the iterates and improving asymptotic statistical efficiency is Polyak-Ruppert averaging, which forms the final estimate by averaging all iterates (e.g., Mou et al.; Durmus et al.; Borkar et al.; Srikant; Wu et al.): A key step toward statistical inference for TD learning is to characterize the distribution of the value estimation error of the Polyak-Ruppert averaged TD estimator.

<!-- chunk {"id": "body-1069", "role": "body", "section": "\\\\nowfnt@font@subsection7.4.2 Distributional theory of TD learning", "weight": 1.0} -->

Classical theory in stochastic approximation established that, with an appropriate choice of the learning rate schedule, the averaged iterates of a broad class of stochastic approximation algorithms --- including TD learning --- converge asymptotically to a Gaussian distribution as $T\to\infty$ with all other problem parameters held fixed. Specializing to the averaged TD estimator, this asymptotic normality says where ${\Lambda}^{\star}$ is the associated (asymptotic) covariance matrix defined as Here, the definition of the matrix $P_{\pi}$ can be found in (2.19), $\mathsf{diag}(\mu)$ denotes a diagonal matrix with diagonal entries being $\{\mu(s)\}_{1\leq s\leq S}$, and $\Gamma$ is a diagonal matrix whose $s$-th diagonal entry is given by $\{\Gamma_{s,s}\}_{1\leq s\leq S}$.

<!-- chunk {"id": "body-1070", "role": "body", "section": "\\\\nowfnt@font@subsection7.4.2 Distributional theory of TD learning", "weight": 1.0} -->

Intuitively, $\Gamma_{s,s}$ captures the variance of the TD error at each state, weighted by the state distribution $\mu$.

<!-- chunk {"id": "body-1071", "role": "body", "section": "\\\\nowfnt@font@subsection7.4.2 Distributional theory of TD learning", "weight": 1.0} -->

It remains to strengthen this asymptotic guarantee by establishing a finite-sample, high-dimensional Gaussian approximation for $\overline{\Delta}_{T}$, which has attracted considerable recent attention (e.g., Srikant; Wu et al.; Samsonov et al.). To this end, a natural tool is the Berry-Esseen bound, which provides an estimate of the distance between the distribution of an estimator and its Gaussian approximation. In high-dimensional settings, such bounds are particularly useful because they yield uniform guarantees over rich classes of sets (e.g., convex sets), thereby enabling the construction of confidence regions with finite-sample validity. Throughout this subsection, we measure the discrepancy between two probability distributions $P$ and $Q$ using the convex distance where $\mathscr{C}_{d}$ is the class of all convex sets in $\mathbb{R}^{d}$.

<!-- chunk {"id": "body-1072", "role": "body", "section": "\\\\nowfnt@font@subsection7.4.2 Distributional theory of TD learning", "weight": 1.0} -->

Recalling the definition of the TV distance $\mathsf{TV}(P,Q)$ in (1.2a), we have $d_{\mathsf{cvx}}(P,Q)\leq\mathsf{TV}(P,Q).$ The following theorem provides a non-asymptotic Berry-Esseen bound.

<!-- chunk {"id": "body-1073", "role": "body", "section": "\\\\nowfnt@font@subsection7.4.3 Statistical inference", "weight": 1.0} -->

The distributional theory in Theorem 7.11 shows that the distribution of $\sqrt{T}\,\overline{\Delta}_{T}$ is well approximated by a Gaussian distribution with covariance matrix $\Lambda^{\star}$ in finite samples, which naturally suggests a route to statistical inference through Gaussian confidence regions. The main obstacle is that the covariance matrix $\Lambda^{\star}$ is unknown and must be estimated from data. We therefore begin by introducing an estimator of $\Lambda^{\star}$, before showing how it can be used to construct finite-sample confidence sets.

<!-- chunk {"id": "body-1074", "role": "body", "section": "\\\\nowfnt@font@paragraphCovariance matrix estimation", "weight": 1.0} -->

Several approaches have been proposed for estimating covariance matrices in stochastic approximation and RL, such as *plug-in estimation* and *bootstrapping*. Here, we present a computationally efficient online plug-in estimator for $\Lambda^{\star}$, as studied in Wu et al., 2024.

<!-- chunk {"id": "body-1075", "role": "body", "section": "\\\\nowfnt@font@paragraphCovariance matrix estimation", "weight": 1.0} -->

Specifically, denoting by $e_{s}$ the $s$-th standard basis vector, we define as estimators of ${A}$ and ${\Gamma}$, respectively. Here, the weights $\{w_{t,T}\}_{1\leq t\leq T}$ in $\widehat{{\Gamma}}_{T}$ are chosen as the rationale is that later iterations tend to be more accurate and therefore provide more reliable information about the covariance matrix. We take to be the final estimator of ${\Lambda}^{\star}$. Crucially, the estimator $\widehat{{\Lambda}}_{T}$ can be computed and updated in an online fashion.

<!-- chunk {"id": "body-1076", "role": "body", "section": "\\\\nowfnt@font@paragraphConfidence sets", "weight": 1.0} -->

Equipped with the covariance estimator $\widehat{\Lambda}_{T}$, we now describe a general procedure for constructing convex confidence sets for $V^{\pi}$. Given a prescribed confidence level $1-\alpha\in$, it suffices to choose any convex set $\mathcal{C}_{\alpha}$ that contains at least $1-\alpha$ probability mass under the Gaussian distribution $\mathcal{N}\big(\overline{V}_{T},\widehat{\Lambda}_{T}/T\big)$; that is, with $V\sim\mathcal{N}\big(\overline{V}_{T},\widehat{{\Lambda}/T}\big)$. By the Gaussian approximation in Theorem 7.11, such sets serve as approximate confidence regions for $V^{\pi}$. Natural choices of $\mathcal{C}_{\alpha}$ include, but not limited to, the following.

<!-- chunk {"id": "body-1077", "role": "body", "section": "\\\\nowfnt@font@paragraphConfidence sets", "weight": 1.0} -->

Hyper-rectangles, yielding simultaneous confidence intervals of the form where $\widehat{R}>0$ is the (random) quantile of the $\ell_{\infty}$ norm of a centered Gaussian random vectors with covariance $\widehat{{\Lambda}}_{T}/{T}$. This quantile can be calculated efficiently via simulations.

<!-- chunk {"id": "body-1078", "role": "body", "section": "\\\\nowfnt@font@paragraphConfidence sets", "weight": 1.0} -->

*Ellipsoids* or *balls*, for example where $R$ is the $1-\alpha$ quantile of the $\chi^{2}(d)$ distribution.

<!-- chunk {"id": "body-1079", "role": "body", "section": "\\\\nowfnt@font@section7.5 RL with human feedback", "weight": 1.0} -->

Reinforcement learning from human feedback (RLHF), a paradigm to fine-tune large language models (LLMs), has been shown to be instrumental in significantly improving the helpfulness, truthfulness and controllability of LLMs. Roughly speaking, there are two critical components of RLHF: reward modeling, which maps human preference rankings into a quantitative reward function that can guide policy improvement; and RL fine-tuning, which seeks to adjust LLM output to align with human preferences by leveraging the learned reward function, i.e., increasing the probability of preferred answers and decreasing the probability of unfavored answers.

<!-- chunk {"id": "body-1080", "role": "body", "section": "\\\\nowfnt@font@section7.5 RL with human feedback", "weight": 1.0} -->

Evidently, the curation of preference data is instrumental in the performance of RLHF, which is commonly modeled as pairwise comparisons from a Bradley-Terry ranking model. In particular, given a query $x$, human annotators choose a preferred answer from two candidate answers $y_{1}$ and $y_{2}$ generated by an LLM. Despite the simple form, collecting large-scale and high-quality preference data can be expensive and time-consuming. Depending on the availability of preference data, two paradigms of RLHF are considered: *offline* RLHF, where only a pre-collected preference dataset is available, possibly generated from a pre-trained LLM after supervised fine-tuning (SFT); and *online* RLHF, where additional preference data can be collected adaptively to improve alignment.

<!-- chunk {"id": "body-1081", "role": "body", "section": "\\\\nowfnt@font@section7.5 RL with human feedback", "weight": 1.0} -->

While there has been significant work on the theoretical underpinnings of RLHF that seeks to uncover algorithmic improvements, significant challenges remain, particularly concerning how to incorporate estimates of reward uncertainty without explicitly estimating the reward, given that it is often desirable to only maintain the policy itself.

<!-- chunk {"id": "body-1082", "role": "body", "section": "\\\\nowfnt@font@subsection7.5.1 Background", "weight": 1.0} -->

In RLHF, a language model is described by a policy $\pi$, which generates an answer $y\in\mathcal{Y}$ given a prompt $x\in\mathcal{X}$ according to the conditional probability distribution $\pi(\cdot\,|\,x)$. The standard RLHF process consists of four stages: supervised fine-tuning (SFT), preference data generation, reward modeling, and RL fine-tuning. In the SFT stage, a language model $\pi_{\textsf{sft}}$ is obtained by fine-tuning a pre-trained LLM with supervised learning. The remaining stages continue training by leveraging the preference data, which we elaborate below.

<!-- chunk {"id": "body-1083", "role": "body", "section": "\\\\nowfnt@font@paragraphReward modeling from preference data", "weight": 1.0} -->

An oracle (e.g., a human labeler or a scoring model) evaluates the quality of two answers $y_{1}$ and $y_{2}$ given prompt $x$ and reveals its preference. A widely used approach for modeling the probability of pairwise preferences is the Bradley--Terry model: where $y_{1}\succ y_{2}$ indicates that $y_{1}$ is preferred over $y_{2}$, $r^{\star}:\mathcal{X}\times\mathcal{Y}\to\mathbb{R}$ is the ground truth reward function, and $\sigma:\mathbb{R}\to$ is the logistic function. A preference data sample is denoted by a tuple $(x,y_{+},y_{-})$, where $y_{+}$ (resp. $y_{-}$) is the preferred (resp. unpreferred) answer in the comparison.

<!-- chunk {"id": "body-1084", "role": "body", "section": "\\\\nowfnt@font@paragraphReward modeling from preference data", "weight": 1.0} -->

Given a preference dataset $\mathcal{D}=\bigl\{(x^{i},y_{+}^{i},y_{-}^{i})\bigr\}$ composed of independent samples, one natural idea to estimate the reward function $r$ is via maximum likelihood estimation (MLE): where $\ell(r,\mathcal{D})$ is the negative log-likelihood of $\mathcal{D}$, given as

<!-- chunk {"id": "body-1085", "role": "body", "section": "\\\\nowfnt@font@paragraphRL fine-tuning", "weight": 1.0} -->

With a reward model $r$ in hand, we seek to fine-tune the policy $\pi$ to achieve an ideal balance between the expected reward and its distance from an initial reference policy $\pi_{\mathsf{ref}}$, which is typically set the same as $\pi_{\textsf{sft}}$. This is achieved by maximizing the KL-regularized value function $J(r,\pi)$, defined as where $\mathsf{KL}\big({{\pi_{1}}\,\|\,{\pi_{2}}}\big)$ is the KL divergence from $\pi_{1}$ to $\pi_{2}$, and $\beta>0$ is a regularization parameter. Consequently, the RL fine-tuned policy $\pi_{r}$ with respect to the reward $r$ satisfies which admits a closed-form solution, i.e., Here, $Z(r,x)$ is a normalization factor given by

<!-- chunk {"id": "body-1086", "role": "body", "section": "\\\\nowfnt@font@paragraphDirect preference optimization", "weight": 1.0} -->

The closed-form solution (7.49) allows us to write the reward function $r$ in turn as Plugging the above equation into the reward MLE (7.45), we obtain the seminal formulation of direct preference optimization (DPO) over the policy space, An important advantage of this formulation is that it completely avoids the explicit learning of the reward model, where the normalization factor $Z(r,x)$ cancels out in (7.52), as it is formidable to compute when the number of responses $|\mathcal{Y}|$ is large.

<!-- chunk {"id": "body-1087", "role": "body", "section": "\\\\nowfnt@font@subsection7.5.2 Value-incentivized preference optimization", "weight": 1.0} -->

A major caveat of the standard RLHF framework concerns the lack of accounting for reward uncertainty, which is known to be indispensable in the success of standard RL paradigms in both online and offline settings as seen repetitively in this monograph. This motivates the design of a principled mechanism that can be easily integrated into the RLHF pipeline, while bypassing the difficulties of explicit uncertainty estimation in LLMs.

<!-- chunk {"id": "body-1088", "role": "body", "section": "\\\\nowfnt@font@subsection7.5.2 Value-incentivized preference optimization", "weight": 1.0} -->

In view of the suboptimality of naive MLE for reward estimation, it is tempting to regularize the reward estimate towards those with higher returns which measures the resulting value function for the given reward if one acts according to its optimal policy. However, in RLHF, by the definition (7.44), the reward function $r^{\star}$ is only identifiable up to a prompt-dependent global shift. Specifically, suppose that $r_{1}(x,y)$ and $r_{2}(x,y)$ are two reward functions that only differ by a prompt-dependent shift $c(x)$, i.e., $r_{1}(x,y)=r_{2}(x,y)+c(x)$.

<!-- chunk {"id": "body-1089", "role": "body", "section": "\\\\nowfnt@font@subsection7.5.2 Value-incentivized preference optimization", "weight": 1.0} -->

It follows that $r_{1}(x,y_{1})-r_{1}(x,y_{2})=r_{2}(x,y_{1})-r_{2}(x,y_{2})$, which means that the two reward functions are not distinguishable in terms of the log-likelihood function since $\ell(r_{1},\mathcal{D})=\ell(r_{2},\mathcal{D})$. However, their respective returns are shifted by $J^{\star}(r_{1})=J^{\star}(r_{2})+\mathbb{E}_{x\sim\rho}\bigl[c(x)\bigr]$, making $J^{\star}(r)$ improper to be used directly as a regularizer.

<!-- chunk {"id": "body-1090", "role": "body", "section": "\\\\nowfnt@font@subsection7.5.2 Value-incentivized preference optimization", "weight": 1.0} -->

To resolve this challenge, we introduce a calibrated value function with respect to a calibration policy $\pi_{\mathsf{cal}}$, given as This calibrated value function is invariant to prompt-dependent shifts of the reward: if $r_{1}(x,y)=r_{2}(x,y)+c(x)$, then $J(r_{1},\pi;\pi_{\mathsf{cal}})=J(r_{2},\pi;\pi_{\mathsf{cal}})$ for any policy $\pi$. We further define the optimal calibrated value which measures the best KL-regularized improvement over the calibration policy under the reward model $r$.

<!-- chunk {"id": "body-1091", "role": "body", "section": "\\\\nowfnt@font@subsection7.5.2 Value-incentivized preference optimization", "weight": 1.0} -->

Cen et al. proposes a regularized MLE of the Bradley-Terry model (7.45) called value-incentivized preference optimization (VPO), which appends the regularization term $J^{\star}(r;\pi_{\mathsf{cal}})$ to the negative log-likelihood incentivizing the algorithm to favor (resp. avoid) reward models with higher calibrated value $J^{\star}(r;\pi_{\mathsf{cal}})$ in the online (resp. offline) setting. Here, $\alpha>0$ is a constant controlling the strength of regularization, and $\mathsf{sign}$ is set to $1$ in the online setting and $-1$ in the offline setting, corresponding to the optimism and pessimism for online and offline RL, explained in earlier chapters.

<!-- chunk {"id": "body-1092", "role": "body", "section": "\\\\nowfnt@font@subsection7.5.2 Value-incentivized preference optimization", "weight": 1.0} -->

At first glance, the objective function for VPO (7.56) does not immediately imply a computationally-efficient algorithm due to the presence of $J^{\star}(r;\pi_{\mathsf{cal}})$. However, by exploiting the same closed-form solution for the optimal policy given the reward in (7.49), and the reward representation inferred from the policy via (7.51), we can explicitly express $J^{\star}(r;\pi_{\mathsf{cal}})$ as where (i) follows because the bracketed term is independent of $y$ (c.f. (7.49)) and (ii) follows by rearranging (7.49).

<!-- chunk {"id": "body-1093", "role": "body", "section": "\\\\nowfnt@font@subsection7.5.2 Value-incentivized preference optimization", "weight": 1.0} -->

Given this key ingredient, we can then rewrite (7.56) to directly optimize the policy, in a flavor similar to DPO, as Observing that in the last term $\mathop{\mathbb{}}{E}\limits_{x\sim\rho,y\sim\mathcal{\pi}_{\mathsf{cal}}(\cdot|x)}\bigl[\log\pi(y|x)-\log\pi_{\mathsf{ref}}(y|x)\bigr]$ of (7.58), the the reference policy $\pi_{\mathsf{ref}}(y|x)$ does not impact the optimization solution, we can change it to which amounts to adding a KL regularization to the original DPO formulation and offers an interesting interpretation as pushing $\pi$ against/towards $\mathcal{\pi}_{\mathsf{cal}}$ in the online/offline settings, respectively, unveiling the role of reward calibration in RLHF.

<!-- chunk {"id": "body-1094", "role": "body", "section": "\\\\nowfnt@font@subsection7.5.2 Value-incentivized preference optimization", "weight": 1.0} -->

In what follows, we elaborate on the development of VPO in the online setting and its possible improvement. For simplicity, we restrict attention to the linear approximation of the reward model.

<!-- chunk {"id": "body-1095", "role": "body", "section": "\\\\nowfnt@font@subsection7.5.3 Theory and improvement for online RLHF", "weight": 1.0} -->

The online RLHF procedure extends training by performing reward learning and policy learning iteratively, with a growing preference dataset collected by using the current policy. We use $\pi^{(t)}$ to denote the policy used in the $t$-th iteration, where the superscript ^(t)^ indicates iteration $t$ in the online setting. The $t$-th iteration of VPO for online RLHF consists of the following steps: New preference data generation. We sample a new prompt $x^{(t)}\sim\rho$ and two answers $y_{1}^{(t)},y_{2}^{(t)}\sim\pi^{(t)}\bigl(\cdot|x^{(t)}\bigr)$, query the preference oracle and append $\bigl(x^{(t)},y_{+}^{(t)},y_{-}^{(t)}\bigr)$ to the preference dataset.

<!-- chunk {"id": "body-1096", "role": "body", "section": "\\\\nowfnt@font@subsection7.5.3 Theory and improvement for online RLHF", "weight": 1.0} -->

Reward learning. We train a reward model with preference data $\mathcal{D}^{(t)}\coloneqq\Bigl\{\bigl(x^{(s)},y_{+}^{(s)},y_{-}^{(s)}\bigr)\Bigr\}_{s=1}^{t}$ by minimizing the regularized negative log-likelihood, i.e., Policy learning. This step trains the policy by solving the RL fine-tuning problem: In view of the development in Section 7.5.2, the reward learning and policy learning steps can be combined and instead, it is adequate to execute the policy update rule specified in (7.58) using the preference data $\mathcal{D}^{(t)}$ availabel at the $t$-th iteration. We summarize the detailed procedure in Algorithm 17.

<!-- chunk {"id": "body-1097", "role": "body", "section": "\\\\nowfnt@font@paragraphTheoretical guarantees", "weight": 1.0} -->

Encouragingly, VPO admits appealing theoretical guarantees under linear function approximation. The next theorem demonstrates that Algorithm 17 achieves $\widetilde{O}\bigl(\sqrt{T}\bigr)$ cumulative regret under mild assumptions.

<!-- chunk {"id": "body-1098", "role": "body", "section": "\\\\nowfnt@font@paragraphAdaptive calibration policy", "weight": 1.0} -->

The online procedure above fixes the calibration distribution $\mathcal{\pi}_{\mathsf{cal}}$ throughout training. This fixed choice is useful for eliminating the shift ambiguity of the reward function inherent in the Bradley-Terry model, but it also determines which reward differences are emphasized by the optimistic reward estimate and can hinder the exploration. Li and Yan identifies two opportunities to improve upon VPO: Instead of using a fixed $\mathcal{\pi}_{\mathsf{cal}}$, one can adaptively update the calibration policy, in particular, using the current policy $\pi^{(t)}$; Instead of drawing both responses following $\pi^{(t)}$, one can sample the responses following $\pi^{(t-1)}$ and $\pi^{(t)}$, respectively.

<!-- chunk {"id": "body-1099", "role": "body", "section": "\\\\nowfnt@font@paragraphAdaptive calibration policy", "weight": 1.0} -->

This leads to a refinement of VPO which in the $t$-th iteration, adaptively uses the current policy $\pi^{(t)}$ as the calibration policy: In the case of multi-armed bandits, this yields a regret bound of order $T^{(\beta+1)/(\beta+2)}$ up to polynomial dependency with other problem parameters. When $\beta=0$, the rate reduces to the usual $\widetilde{O}\bigl(\sqrt{T}\bigr)$ form. In general, the slower exponent in $T$ reflects the trade-off between reward maximization and the KL regularization strength, while avoiding the exponential dependence on quantities such as $r_{\max}/\beta$ that can appear under fixed-calibration sampling protocols such as VPO (cf. Theorem 7.12). ‣ \nowfnt@font@paragraphTheoretical guarantees.

<!-- chunk {"id": "body-1100", "role": "body", "section": "\\\\nowfnt@font@paragraphAdaptive calibration policy", "weight": 1.0} -->

‣ \nowfnt@font@subsection7.5.3 Theory and improvement for online RLHF ‣ \nowfnt@font@section7.5 RL with human feedback ‣ Chapter 7 Extensions ‣ Statistical Foundations of Reinforcement Learning: A Non-Asymptotic Perspective")).

<!-- chunk {"id": "body-1101", "role": "body", "section": "\\\\nowfnt@font@paragraphDistributionally robust RL", "weight": 1.0} -->

Beyond the discounted infinite-horizon setting, distributionally robust RL has also been studied for finite-horizon MDPs, average-reward MDPs, constrained RL, and multi-agent RL. Several other forms of uncertainty sets have been studied in the literature as well. For instance, Wang and Zou considered $R$-contamination uncertain sets and developed a provably robust Q-learning algorithm for the online setting, whereas Clavier et al. studied the $\ell_{p}$-based uncertainty sets under the generative model. Another widely studied class of uncertainty sets is based on KL divergence. In this context, Yang et al.; Panaganti and Kalathil; Zhou et al.; Shi and Chi; Xu et al.; Wang et al.; Blanchet et al.; Wang et al.; Liang et al.; Wang et al. investigated the statistical performance of various algorithms under several sampling mechanisms.

<!-- chunk {"id": "body-1102", "role": "body", "section": "\\\\nowfnt@font@paragraphDistributionally robust RL", "weight": 1.0} -->

Last but not least, distributionally robust RL has also been extended beyond the tabular setting. We refer the interested reader to Badrinath and Kalathil; Ramesh et al.; Panaganti et al.; Wang et al.; Liu and Xu; Mandal et al. for recent developments involving function approximation.

<!-- chunk {"id": "body-1103", "role": "body", "section": "\\\\nowfnt@font@paragraphMarkov games", "weight": 1.0} -->

Moving beyond the generative-model setting, a recent line of work has focused on the design and analysis of a class of online MARL algorithms known as *V-learning*, which leverages online adversarial learning techniques and adaptive sampling to mitigate the curse of multi-agents. We refer the interested reader to these papers for algorithmic details. Importantly, V-learning was the first framework to reveal the following striking statistical phenomenon: what ultimately matters in the sample complexity is the largest individual action space $\max_{1\leq i\leq m}A_{i}$, as opposed to the size of the joint action space $\prod_{i=1}^{m}A_{i}$. This insight leads to substantial improvements in data efficiency and helps overcome one of the principal obstacles in multi-agent RL.

<!-- chunk {"id": "body-1104", "role": "body", "section": "\\\\nowfnt@font@paragraphMarkov games", "weight": 1.0} -->

Despite this significant progress, the current theoretical guarantees for V-learning remain suboptimal in their horizon dependence. More broadly, the fundamental statistical limits of online learning in Markov games remain unsettled and appear to be considerably more subtle than their single-agent counterparts. For instance, the optimal horizon dependence is still unknown: it remains unclear whether the minimax sample complexity of equilibrium learning should exhibit the same $H^{3}$ dependence (in terms of the number of episodes required) that arises in single-agent online RL, or whether the multi-agent setting gives rise to fundamentally different horizon scaling. Progress on such questions has been hindered both by the challenge of developing sharper upper-bound analyses and by the difficulty of constructing tight lower bounds.

<!-- chunk {"id": "body-1105", "role": "body", "section": "\\\\nowfnt@font@paragraphMarkov games", "weight": 1.0} -->

In addition to online Markov games and the generative-model setting, the curse of multi-agency also manifests itself in offline MARL, where it has been addressed in work such as Cui and Du; Yan et al.. Moreover, while our discussion has focused primarily on competitive Markov games, several other important variants have received considerable attention, including Markov potential games and robust Markov games. The sample complexity of MARL under function approximation has likewise been investigated, with particular emphasis on mitigating the curse of multi-agents; see, for example, Dai et al.; Cui et al.; Wang et al.. Finally, Yang et al.; Liu et al. developed efficient exploration mechanisms for online MARL that avoid explicit uncertainty estimation while still achieving strong performance.

<!-- chunk {"id": "body-1106", "role": "body", "section": "\\\\nowfnt@font@paragraphFederated RL", "weight": 1.0} -->

A growing body of recent work has investigated the sample complexity of federated value-based algorithms in various settings, such as online RL, offline RL, asynchronous Q-learning, average-reward RL, and heterogeneous RL. Federated variants of model-based RL algorithms have also been studied; see, for example, Labbi et al.; Zhou et al.. In addition to policy learning, several recent studies; Tian et al., 2024 Under Markov Sampling")) established that a single round of communication is sufficient to achieve linear speedup of TD learning for policy evaluation. Note that these results do not contradict the communication lower bounds established by Salgia and Chi, which concern Q-learning for *policy learning*.

<!-- chunk {"id": "body-1107", "role": "body", "section": "\\\\nowfnt@font@paragraphStatistical inference in RL", "weight": 1.0} -->

Moving beyond the i.i.d. data setting (7.34) discussed in this chapter and in Mou et al.; Wu et al.; Bhandari et al.; Samsonov et al., there has been substantial recent progress on statistical analysis and inference for Markov-chain-based RL algorithms driven by Markovian sample trajectories; see, e.g., Bhandari et al., 2018; Mou et al., 2020; Fan et al., 2025b; Li et al., 2022b; Ramprasad et al., 2023; Samsonov et al., 2024b; Li et al., 2023d; Samsonov et al., 2024a; Srikant, 2025. The state-of-the-art finite-sample distributional guarantees for Polyak-Ruppert averaged TD learning (e.g., finite-sample Berry-Esseen bounds) have been developed by Wu et al., 2025; Srikant, 2025.

<!-- chunk {"id": "body-1108", "role": "body", "section": "\\\\nowfnt@font@paragraphStatistical inference in RL", "weight": 1.0} -->

Beyond settings in which samples are generated under a fixed policy, it is also important to study statistical inference in online environments, where data are collected adaptively through sequential interaction with the environment. In such scenarios, adaptive data collection induces intricate dependencies across observations, often invalidating classical inferential techniques developed for independent data. Motivated by these challenges, a recent line of work has investigated statistical inference in bandit problems with adaptively collected data. For instance, one important insight emerging from this literature is that UCB-type algorithms can serve not only as efficient exploration strategies but also as mechanisms for valid statistical inference. Extending these ideas beyond bandits and developing principled inferential paradigms for online RL remains an important direction for future research.

<!-- chunk {"id": "body-1109", "role": "body", "section": "\\\\nowfnt@font@paragraphRLHF", "weight": 1.0} -->

RLHF has been attracting considerable attention in recent years, and, in particular, the connection to the classical statistical ranking formulation has been explored. Besides the Bradley-Terry model, other ranking models have also been considered for RLHF, including but not limited to the Mallows model. Concurrent with VPO, several papers have proposed similar regularization techniques to impose the principles of optimism and pessimism, respectively, for online and offline RLHF, e.g., Xie et al.; Zhang et al.; Liu et al.. Another popular approach to RLHF is via game-theoretic formulations, e.g., Azar et al., which are less prone to reward hacking. Finally, we refer the interested reader to Liu et al. for a recent survey of RLHF from a statistical perspective.

<!-- chunk {"id": "body-1110", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

In this monograph, we have developed a non-asymptotic statistical perspective on reinforcement learning, focusing primarily on tabular MDPs under three canonical sampling mechanisms: access to a simulator, online exploration, and offline data. By emphasizing sharp dependencies of the statistical performance on salient problem parameters --- especially the dimension of the state-action space and the planning horizon --- our treatment highlights the critical role of the data-collection mechanism in shaping both the fundamental statistical limits and the algorithmic principles needed to attain them.

<!-- chunk {"id": "body-1111", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

Several recurring themes have emerged from the non-asymptotic viewpoints developed throughout this monograph, and we highlight a few of them below. First, obtaining sharp finite-sample guarantees requires exploiting the intrinsic Bellman structure of MDPs, rather than relying solely on generic concentration-of-measure arguments. Techniques such as variance-aware analyses, leave-one-out decoupling arguments, and carefully calibrated uncertainty quantification play a pivotal role in overcoming substantial sample-size barriers and enabling statistically optimal RL algorithms. Second, optimism and pessimism arise as complementary guiding principles: optimism drives efficient exploration in online RL, whereas pessimism guards against distribution shift and insufficient coverage in offline RL. In settings beyond these canonical sampling paradigms, the two seemingly opposing principles may even need to be carefully integrated in order to achieve statistical efficiency. Third, the comparison between model-based and model-free approaches reveals a persistent gap in statistical performance.

<!-- chunk {"id": "body-1112", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

Model-based methods, often coupled with carefully designed uncertainty quantification, remain the only class of approaches known to provably attain minimax-optimal sample complexity across the entire accuracy regime --- including the most sample-starved settings --- under the three canonical sampling mechanisms studied in this monograph. By contrast, classical model-free methods such as Q-learning may suffer from inherent statistical inefficiency and frequently require sophisticated algorithmic modifications even to achieve asymptotically optimal statistical guarantees.

<!-- chunk {"id": "body-1113", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

Taken collectively, the developments covered in this monograph illustrate both the remarkable progress and the substantial challenges that continue to shape modern statistical RL. Ultimately, we hope that this monograph equips new researchers with some of the core conceptual and technical toolkits of the field, while motivating further theoretical and algorithmic investigations.

<!-- chunk {"id": "body-1114", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

Naturally, the scope of this monograph has been selective, and many important directions in modern RL fall outside its coverage. Below, we briefly highlight a few representative examples.

<!-- chunk {"id": "body-1115", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

Beyond discounted and episodic settings. This monograph has focused primarily on discounted infinite-horizon MDPs and finite-horizon episodic MDPs. A few other formulations have also received considerable attention in the RL literature. One classic and practically important example is average-reward RL, where performance is measured by the long-run average reward rather than by a discounted or finite-horizon return. Average-reward formulations arise naturally in continuing tasks and long-running control systems and often require techniques that differ substantially from those used in discounted or episodic settings. Significant recent progress has been made in designing efficient algorithms and establishing non-asymptotic performance guarantees in the context of average-reward MDPs, although many fundamental statistical questions remain open.

<!-- chunk {"id": "body-1116", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

Policy optimization and actor-critic methods. Policy optimization constitutes another major paradigm in modern RL, which seeks to improve parameterized policies directly through optimization-based procedures. Owing to their flexibility in accommodating rich policy parameterizations, policy-gradient methods and their variants (e.g., natural policy gradient methods, trust-region methods, and proximal policy optimization) have played a central role in the successes of deep RL and have attracted substantial theoretical attention (e.g., Agarwal et al.; Mei et al.; Cen et al.; Li et al.; Lan; Zhan et al.; Bhandari and Russo ). Actor-critic methods further combine policy optimization with value estimation, using a critic to evaluate the current policy and guide its improvement. Despite their empirical effectiveness and statistical studies; Cai et al., 2020; Yuan et al., 2023; Chen and Zhao, 2023; Tan et al., 2025), the statistical foundations of policy optimization and actor--critic methods remain considerably less developed than those of the model-based and value-based approaches discussed throughout this monograph.

<!-- chunk {"id": "body-1117", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

RL in continuous time and continuous spaces. While this monograph has focused on finite-state, finite-action MDPs, many important applications involve continuous state-action spaces and/or continuous-time dynamics. Such settings are intimately connected to stochastic control and introduce a range of statistical, computational, and modeling challenges. From a statistical perspective, finite-sample guarantees for both sample complexity and regret have been established for a few structured models, most notably linear-quadratic regulators (e.g., Abbasi-Yadkori and Szepesvári; Dean et al.; Simchowitz and Foster; Zheng et al. ); Zhang et al.; Wang and Janson ). Note that rigorous learning guarantees in continuous domains often rely on additional structural assumptions, such as linearity, kernel structure, or other forms of tractable function approximation.

<!-- chunk {"id": "body-1118", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

Beyond the directions highlighted above, a number of other active research areas continue to shape the development of modern RL. We conclude by singling out several directions that have recently attracted significant attention and are likely to play an important role in the future development of the field.

<!-- chunk {"id": "body-1119", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

Hybrid RL. While this monograph has addressed generative models, offline RL, and online RL as separate sampling mechanisms, it has omitted important settings in which an agent has simultaneous access to multiple data collection mechanisms. For example, an agent may be allowed to perform a limited amount of online exploration while also leveraging a pre-collected offline dataset, or it may be able to collect samples in real time while making extensive use of a simulator. Such hybrid RL settings have garnered significant recent attention from both theoretical and practical perspectives, offering insights that extend far beyond the studies of online RL, offline RL, and generative models in isolation.

<!-- chunk {"id": "body-1120", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

Towards more general function approximation. The tabular theory developed in this monograph should be viewed as a starting point rather than an endpoint for understanding the statistical principles underlying RL. A central objective of modern RL theory is to understand learning and decision-making with rich function approximation (e.g., Foster et al.; Fan et al.; Chen et al.; Yang et al. ). Existing theoretical guarantees beyond the tabular setting, however, typically rely on highly structured function classes, such as linear models, kernel methods, low-rank representations, or other settings that admit tractable statistical and computational analyses. Although these frameworks have yielded important conceptual and technical insights, they remain far from capturing the highly expressive function approximators used in modern practice, most notably deep neural networks. Bridging this gap will require fundamentally new ideas that go well beyond current theories of linear and low-complexity function approximation.

<!-- chunk {"id": "body-1121", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

Partially observable MDPs (POMDPs). The MDP framework considered throughout this monograph assumes full observability of the underlying state. In many applications, however, agents must make decisions based only on noisy or partial observations, leading to partially observable MDPs (POMDPs). The presence of unobserved states introduces substantial statistical and computational challenges, as optimal decisions may depend on the entire observation history rather than the current observation alone. Consequently, both learning, planning, and policy evaluation become significantly more difficult than in fully observable MDPs. From a statistical perspective, obtaining rigorous finite-sample guarantees often requires additional structural assumptions, such as observability, low-rank structure, or suitable mixing conditions. Despite remarkable recent progress (e.g., Liu et al.; Golowich et al.; Uehara et al.; Shi et al.; Zhan et al.; Chen et al. ), the statistical foundations of POMDPs remain considerably less mature than those of fully observable MDPs.

<!-- chunk {"id": "body-1122", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

Transfer learning for RL from heterogeneous data. Another compelling frontier is the development of RL methods that can effectively leverage heterogeneous data sources. Classical offline RL frameworks often assume that historical data are drawn from a single homogeneous population. In contrast, real-world applications such as personalized medicine, recommendation systems, and e-commerce routinely involve data collected from diverse subpopulations. Naively pooling these multi-source datasets and treating them as arising from a common distribution often leads to suboptimal statistical performance, as it fails to exploit the latent similarities and structural relationships across sources. Addressing this challenge requires new algorithmic and statistical foundations that can effectively integrate transfer learning into RL. The goal is to enable RL agents to effectively leverage information across related domains, populations, or environments, thereby improving sample efficiency and generalization while maintaining strong statistical guarantees.

<!-- chunk {"id": "body-1123", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

The interplay between RL and diffusion models. Diffusion models have recently emerged as a powerful generative framework for RL and control, with applications ranging from diffusion policies for imitation learning and offline RL to diffusion-based planning and policy optimization. Their ability to represent complex, multimodal action distributions makes them particularly appealing for high-dimensional decision-making problems. Conversely, RL and control have increasingly been employed to improve and fine-tune diffusion models themselves, enabling alignment with downstream objectives that are difficult to specify through conventional likelihood-based training alone. Despite substantial empirical progress, the statistical and algorithmic foundations of these developments remain significantly underdeveloped, which point to a rich and rapidly growing research agenda at the intersection of RL and generative AI.

<!-- chunk {"id": "body-1124", "role": "body", "section": "Chapter 8 Concluding remarks", "weight": 1.0} -->

RL for reasoning in foundation models. Recent years have witnessed a remarkable expansion of RL beyond its traditional applications in sequential decision-making. In particular, RL has emerged as a cornerstone of the post-training and alignment pipelines for foundation models, where it is increasingly deployed to enhance reasoning, planning, and other high-level cognitive capabilities. Unlike the settings studied in this monograph, the underlying environments are often generated by large language models themselves, the action spaces consist of long sequences of tokens, and rewards may be sparse, delayed, and derived from automated verifiers and/or human feedback. These introduce a host of new statistical and algorithmic questions concerning exploration, credit assignment, reward design, and the interplay between RL training and model architecture. Developing a principled theoretical framework that explains when and how RL improves reasoning in foundation models has emerged as an important frontier of modern RL (see, e.g., Kim et al.; Shang et al.; Huang et al.; Foster et al.; Zhao et al.; Ran-Milo et al.; Chen et al.; Yang et al. ).
