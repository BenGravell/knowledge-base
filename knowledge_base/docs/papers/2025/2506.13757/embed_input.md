<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

AutoVLA: A Vision-Language-Action Model for End-to-End Autonomous Driving with Adaptive Reasoning and Reinforcement Fine-Tuning

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Recent advancements in Vision-Language-Action (VLA) models have shown promise for end-to-end autonomous driving by leveraging world knowledge and reasoning capabilities. However, current VLA models often struggle with physically infeasible action outputs, complex model structures, or unnecessarily long reasoning. In this paper, we propose AutoVLA, a novel VLA model that unifies reasoning and action generation within a single autoregressive generation model for end-to-end autonomous driving. AutoVLA performs semantic reasoning and trajectory planning directly from raw visual inputs and language instructions. We tokenize continuous trajectories into discrete, feasible actions, enabling direct integration into the language model. For training, we employ supervised fine-tuning to equip the model with dual thinking modes: fast thinking (trajectory-only) and slow thinking (enhanced with chain-of-thought reasoning). To further enhance planning performance and efficiency, we introduce a reinforcement fine-tuning method based on Group Relative Policy Optimization (GRPO), reducing unnecessary reasoning in straightforward scenarios.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Extensive experiments across real-world and simulated datasets and benchmarks, including nuPlan, nuScenes, Waymo, and CARLA, demonstrate the competitive performance of AutoVLA in both open-loop and closed-loop settings. Qualitative results showcase the adaptive reasoning and accurate planning capabilities of AutoVLA in diverse scenarios.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Autonomous driving systems typically adopt a modular paradigm, decomposing the driving task into different sub-modules, such as perception, prediction, and planning. While this design enables structured development, it may cause error accumulation and a lack of joint optimization across modules, leading to suboptimal performance. End-to-end autonomous driving has gained prominence with a unified model architecture that maps raw sensor inputs directly to final driving actions. These models are trained on human driving data, enhancing scalability and human-like behavior. Vision-based approaches have garnered significant interest due to their affordability and ease of deployment.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

However, conventional end-to-end methods primarily focus on imitating expert trajectories, lacking essential world knowledge for understanding and reasoning about surrounding environments, particularly in long-tail or challenging scenarios. Recent advances in Vision-Language Models (VLMs) have gained significant interest by introducing models capable of leveraging extensive world knowledge and powerful reasoning. These models have shown strong potential in improving adaptability and scalability across diverse driving scenarios. Building upon VLMs, Vision-Language-Action (VLA) models extend this capability to action generation, enabling embodied agents, such as robots and autonomous vehicles, to produce feasible physical actions based on visual observations and language instructions.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Despite recent progress, existing VLA models face two critical limitations in autonomous driving, as illustrated in Fig. 2. 1) Physically-infeasible or complex structure for action generation. Some models generate textual actions or waypoints directly using VLMs, but these outputs can be physically infeasible and suffer from mode collapse. To address this, recent approaches introduce intermediate meta-actions or latent action tokens, which are then processed by downstream planners or decoders to produce physically feasible trajectories. However, the intermediate representations either break the end-to-end optimization paradigm or increase model complexity and training overhead. 2) Inflexible and inefficient reasoning across diverse scenarios. Most existing models employ a fixed reasoning strategy, lacking the ability to adaptively switch between direct action outputs for straightforward scenarios and chain-of-thought (CoT) reasoning for complex ones. Although DriveVLM introduces a dual-process paradigm, it relies on separate modules (i.e., a VLM for slow reasoning and a conventional end-to-end model for fast responses), which results in a complicated architecture, increased training overhead, and limited scalability.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

To overcome these limitations, we propose AutoVLA, an end-to-end autonomous driving framework that directly integrates physical action tokens into a pretrained VLM backbone, enabling direct learning of an autoregressive planning policy, as illustrated in Fig. 1. Our unified architecture seamlessly integrates reasoning and action generation, allowing adaptive switching between direct trajectory generation and CoT reasoning. In supervised fine-tuning (SFT), we leverage both trajectory-only data and CoT reasoning data to equip the model with dual-process capabilities (fast and slow thinking). Furthermore, we propose reinforcement fine-tuning (RFT), utilizing Group Relative Policy Optimization (GRPO) with verifiable planning reward functions. This enables adaptive reasoning that balances planning accuracy and efficiency. The RFT method not only improves planning performance but also runtime efficiency by minimizing unnecessary reasoning.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

We extensively evaluate AutoVLA using real-world datasets, including nuPlan, Waymo, nuScenes, and simulation datasets such as CARLA. Experimental results demonstrate that AutoVLA achieves superior performance across various end-to-end autonomous driving benchmarks under both open-loop and closed-loop tests. Empirical results validate that our RFT approach markedly improves planning performance, enables adaptive fast and slow thinking capabilities, and reduces runtime by minimizing redundant reasoning. The main contributions of this paper are summarized as follows: We introduce AutoVLA, an end-to-end autonomous driving framework leveraging a pretrained VLM backbone integrated with physical action tokens, enabling direct policy learning and semantic reasoning from raw visual observations and language instructions.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

We propose an RL-based post-training method using GRPO to enable adaptive reasoning and further enhance the model's performance on end-to-end driving tasks.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

We demonstrate that AutoVLA achieves superior performance across multiple autonomous driving benchmarks, including both open-loop and closed-loop testing.

<!-- chunk {"id": "body-0011", "role": "body", "section": "AutoVLA", "weight": 1.0} -->

The proposed AutoVLA framework consists of two main components, as shown in Fig. 1. 1) VLM Backbone: It is capable of processing visual and textual input and generating corresponding tokens (reasoning and action), employing a unified autoregressive Transformer decoder. 2) Physical Action Token Generation: We extend the language model decoder to output physical action tokens that directly correspond to vehicle movements. These tokens are designed to comply with physical constraints and can be reliably translated into physically feasible planning trajectories.

<!-- chunk {"id": "body-0012", "role": "body", "section": "AutoVLA", "weight": 1.0} -->

Training of AutoVLA is conducted in two stages, as illustrated in Fig. 3. 1) Supervised Fine-Tuning uses ground-truth trajectory data and distills high-quality reasoning data from a large-scale VLM. 2) Reinforcement Fine-Tuning uses task-specific reward functions to optimize planning performance while improving the running efficiency by minimizing unnecessary reasoning. The details of our model and training process are illustrated below.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Framework", "weight": 1.0} -->

Model Inputs. AutoVLA takes as input multi-view, multi-frame camera data $C$ from onboard cameras, high-level navigation instructions $I$, and ego vehicle states $S$, and performs scene reasoning and trajectory planning. Specifically, we utilize three RGB cameras positioned at the front, front-left, and front-right sides of the vehicle. Each camera stream $c^{i}=[c^{i}_{t-3},c^{i}_{t-2},c^{i}_{t-1},c^{i}_{t}]$ captures four sequential frames at a frequency of 2 Hz, including the current and three preceding frames, supplying temporal information for scene dynamics. Additionally, the model employs high-level navigation instructions $I$ (e.g., Turn Left and Go Straight) to specify intended directions explicitly. The ego vehicle's state $S$ encompasses current velocity, acceleration, and historical actions.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Framework", "weight": 1.0} -->

Base VLM Model. We adopt Qwen2.5-VL-3B as the vision-language backbone of AutoVLA. Qwen2.5-VL is a series of powerful multimodal large language models that possess strong visual understanding capabilities, and the open-source nature of the Qwen2.5-VL model facilitates task-specific fine-tuning. The 3B variant offers a good trade-off between efficiency and performance, making it suitable for deployment in onboard devices.

<!-- chunk {"id": "body-0015", "role": "body", "section": "Framework", "weight": 1.0} -->

Action Tokenization. To enable trajectory planning within the language model, we discretize continuous vehicle trajectories $\mathbf{P}\in\mathbb{R}^{\tau\times d}$ into a sequence of physical action tokens $\mathbf{a}=[a_{1},\dots,a_{T}]$, where $a_{t}\in\mathcal{A}$, $T$ is the length of the tokenized predicted trajectory and each token is represented by short-term spatial position and heading movement $(\Delta x,\Delta y,\Delta\theta)$. This transforms the planning task into a next-token prediction problem, which can be conducted within the language model. We build our action codebook $\mathcal{A}=\{a_{1},a_{2},\dots,a_{K}\}$ using a K-disk clustering method, which covers the majority of vehicle movement patterns. Finally, we obtain a vehicle motion codebook that consists of $K=2048$ discrete action tokens.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Framework", "weight": 1.0} -->

Following, these action tokens are incorporated into the VLM as additional tokens (i.e., \<action_0\>, \<action_1\>,...). During inference, the model outputs a sequence of these action tokens, which are subsequently decoded into a planning trajectory using the action codebook. More details about action tokenization and trajectory decoding are provided in the Supplementary Material.

<!-- chunk {"id": "body-0017", "role": "body", "section": "Framework", "weight": 1.0} -->

Unified Reasoning and Action. AutoVLA unifies reasoning and action generation within a single autoregressive Transformer framework, enabling adaptive switching between fast and slow thinking depending on the driving scenario. In fast thinking mode, AutoVLA directly predicts physical action tokens without generating long CoT reasoning, enabling rapid responses in straightforward scenarios. In contrast, slow thinking mode involves structured CoT reasoning, where the model first analyzes the environment, identifies critical elements, and reasons through potential outcomes before deciding on the final driving action. To enable this dual thinking capability, AutoVLA is trained with a mixture of direct action supervision and reasoning-augmented data. We design system prompts and response formats to support both modes consistently.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Reasoning Data", "weight": 1.0} -->

Reasoning data provides high-quality CoT annotations that are essential for training VLMs with reasoning capabilities. In driving tasks, reasoning involves understanding complex semantics and interactions in dynamic environments. Despite its importance, the development of a high-quality, large-scale driving reasoning dataset remains a key challenge due to three major limitations: 1) limited scenario diversity and repetitive examples, 2) inadequate representation of critical perceptual cues, such as traffic signs and vehicle indicator signals, 3) low-quality reasoning process, such as repeatedly stopping at a stop sign without justification.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Reasoning Data", "weight": 1.0} -->

To address these issues, we propose an automated reasoning annotation pipeline using the advanced Qwen2.5-VL-72B model. This pipeline enables automatic generation of high-accuracy reasoning annotations and supports knowledge distillation from a large capable model to a more compact target model. The pipeline generates structured reasoning annotations across four key components: detailed scene descriptions, identification of crucial objects, prediction of surrounding agents' intentions, and determination of appropriate driving actions. To regulate the reasoning outcomes, our approach incorporates ground-truth driving actions as hints, guiding the model to produce causal explanations that explicitly link driving decisions to scene context. This structured prompting method significantly reduces nonsensical outputs and minimizes the need for manual correction.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Reasoning Data", "weight": 1.0} -->

Employing this annotation pipeline, we compile a comprehensive reasoning dataset comprising approximately 45.6k CoT reasoning annotations for the nuPlan dataset and 7.2k annotations for the Waymo end-to-end driving dataset. Additionally, we reformat and integrate DriveLM, a VQA dataset built on nuScenes and CARLA simulation data, to augment our reasoning data. Additional details and illustrative examples are provided in the Supplementary Material.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Supervised Fine-tuning", "weight": 1.0} -->

Supervised fine-tuning (SFT) is employed to train the model to generate both reasoning and action sequences. Given multi-frame camera images $C$, a high-level navigation instruction $I$, and the ego vehicle state $S$, the model is trained to produce a sequence of output tokens. The output sequence consists of language tokens $\mathbf{l}=[l_{1},\dots,l_{L}]$ for reasoning followed by action tokens $\mathbf{a}=[a_{1},\dots,a_{T}]$. To enable both fast and slow thinking during SFT, we curate training data with ground-truth assistant responses that either include only the final action tokens or combine CoT reasoning with the corresponding action tokens. In the fast-thinking mode, $\mathbf{l}$ is a fixed, short template indicating that reasoning is not needed. Conversely, in the slow-thinking mode, $\mathbf{l}$ begins with a template that introduces the need for CoT reasoning, followed by a structured sequence of reasoning.

<!-- chunk {"id": "body-0022", "role": "body", "section": "Supervised Fine-tuning", "weight": 1.0} -->

The first supervision signal is the standard causal language modeling objective, which minimizes the negative log-likelihood of the target token sequence and facilitates the reasoning capability. The other supervision signal focuses on the planning accuracy, and we introduce an auxiliary loss over action tokens $\mathbf{a}=[a_{1},\dots,a_{T}]$, which appear at positions $x_{L+1}$ to $x_{L+T}$ in the output sequence. Given an output sequence $\mathbf{x}=[l_{1},\dots,l_{L},a_{1},\dots,a_{T}]$, the loss functions are defined as: where $N=L+T$, and $p_{\theta}$ denotes the model's predicted distribution parameterized by $\theta$.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Supervised Fine-tuning", "weight": 1.0} -->

To jointly optimize reasoning and action generation, we combine the language modeling loss and the action loss into a single SFT loss function. To address the imbalance between reasoning data and action-only data, and to encourage the model to learn from examples that include CoT reasoning, we apply a per-sample weighting factor based on the presence of CoT in the ground truth. The overall loss for each training example is computed as follows: where $\lambda_{\text{a}}$ and $\lambda_{\text{cot}}$ are hyperparameters that control the relative importance.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Reinforcement Fine-tuning", "weight": 1.0} -->

To further improve the performance of AutoVLA and align it with driving requirements and task-specific rewards, we introduce a reinforcement learning-based post-training method. This RFT stage enables the model to perform adaptive reasoning and optimize planning performance. We employ the GRPO algorithm, which stabilizes training and improves convergence efficiency. Moreover, the inherent multi-modality of planning, characterized by multiple feasible trajectories in the same scenario, naturally aligns with the group-based optimization framework of GRPO.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Reinforcement Fine-tuning", "weight": 1.0} -->

Given a scenario input query $q$, comprising sensor images, the ego vehicle's state, and driving instruction, we sample a set of $G$ candidate outputs $O=\{o_{1},o_{2},\ldots,o_{G}\}$ from the old policy $\pi_{\theta_{\text{old}}}$. The current policy $\pi_{\theta}$ is then optimized using the normalized group-relative advantage $A_{i}$, by maximizing the following objective: where $\theta$ and $\theta_{old}$ denote the current and old policy parameters, $r_{i}$ is the reward for sample $o_{i}$, $\epsilon$ and $\beta$ are hyperparameters controlling the clipping range and the weight of the KL divergence regularization term, and $\pi_{\text{ref}}$ is the reference policy from the SFT stage.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Reinforcement Fine-tuning", "weight": 1.0} -->

The final reward function is defined as $r=r_{\text{Driving}}-\lambda_{r}r_{\text{CoT}}$, where the $\lambda_{r}$ denotes the balance weight. The term $r_{\text{Driving}}$ varies across benchmarks. For the nuPlan dataset, we employ the Predictive Driver Model Score (PDMS) as the driving reward, which captures aspects such as safety, comfort, travel efficiency, and other driving quality metrics. For the Waymo end-to-end driving dataset, due to the limited availability of Rater Feedback Score (RFS) annotations, we use the Average Displacement Error (ADE) as the driving reward. To discourage unnecessary long reasoning chains, we incorporate a CoT length penalty $r_{\text{CoT}}$ into the reward function. Additional implementation details are provided in the Supplementary Material.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Reinforcement Fine-tuning", "weight": 1.0} -->

Ego Status MLP Table 1: Testing Results on the NAVSIM (nuPlan) End-to-end Driving Benchmark

<!-- chunk {"id": "body-0028", "role": "body", "section": "Experimental Setup", "weight": 1.0} -->

Datasets. We train the AutoVLA model using a diverse set of real-world and simulation datasets. The nuPlan (Open-Scene) dataset contains 120 hours of large-scale driving data with eight streams of camera data and object annotations. The Waymo end-to-end driving dataset (Waymo E2E) comprises 4,021 20-second driving segments with eight streams of camera views and ego vehicle trajectories, especially focusing on challenging and long-tail scenarios, such as driving through construction areas or risky situations. The nuScenes dataset provides 1,000 urban driving scenes with six camera views. The CARLA-Garage dataset provides over 500,000 frames of simulation camera data. In addition to the collected reasoning data, we utilize the DriveLM dataset for nuScenes and CARLA datasets, by reformatting the VQA pairs to facilitate CoT reasoning.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Experimental Setup", "weight": 1.0} -->

Benchmarks. We evaluate AutoVLA on both open-loop and closed-loop benchmarks across real-world and simulated environments. Open-loop performance is assessed on two public benchmarks: the NAVSIM benchmark from the nuPlan dataset and the nuScenes benchmark. The NAVSIM benchmark employs PDMS to assess key aspects of driving behavior, such as collision and ego progress. The nuScenes benchmark uses L2 distance and collision rate as evaluation metrics. Additionally, we report our model's performance on the Waymo end-to-end driving benchmark using the RFS metric, which reflects human-judged planning quality. Closed-loop performance is evaluated on the Bench2Drive benchmark in the CARLA simulator. Bench2Drive contains 44 interactive, closed-loop scenarios under varying locations and weather conditions, using metrics such as success rate, driving score, efficiency, and comfort.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Experimental Setup", "weight": 1.0} -->

Implementation Details. Each action token corresponds to 0.5 seconds of movement, and the planning horizon is set to 5 seconds. Consequently, the model outputs 10 action tokens, from which a 5-second trajectory can be decoded. For SFT, we use a learning rate of $1\times 10^{-5}$ and the FSDP training strategy. The model is trained for 5 epochs using 8 NVIDIA L40S GPUs. We use a per-GPU batch size of 1 and accumulate gradients over 4 steps, resulting in an effective batch size of 32. The weighting parameters in the SFT loss function are set to $\lambda_{a}=1$ and $\lambda_{cot}=40$. For RFT, we employ the LoRA adapter for parameter-efficient training. The learning rate for RFT is set to $3\times 10^{-5}$, and the KL regularization weight $\beta$ is set to $0.04$. We perform a single policy update at each step, allowing the use of a simplified objective without the need for clipping or tracking the old policy.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Experimental Setup", "weight": 1.0} -->

The model is fine-tuned for $6,000$ steps, and the best-performing checkpoint is selected for evaluation. Additional details are provided in the Supplementary Material.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Main Results", "weight": 1.0} -->

This section reports the main results of the AutoVLA model for various datasets and benchmarks, with additional results included in the Supplementary Material.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Main Results", "weight": 1.0} -->

Data Scaling Results. We train AutoVLA on a mixture of the nuPlan and nuScenes datasets with varying training set sizes (10k, 50k, 100k, and the full 185k samples), with action-only supervision or with additional CoT reasoning supervision. The models are evaluated on the respective standard test sets, and the results are shown in Fig. 4. We observe that increasing the amount of training data consistently improves planning performance on both datasets. In the nuPlan dataset, when using fewer than 50k training samples, CoT reasoning does not outperform action-only in terms of PDMS and Collision Score. This is likely due to the increased difficulty of learning structured reasoning from limited data. However, as the training set size increases, models trained with CoT reasoning surpass those with action-only supervision, highlighting the scalability advantages of reasoning-augmented learning. A similar trend is observed on the nuScenes dataset: as the training set size increases, models trained with CoT reasoning consistently outperform those trained with action-only data in terms of L2 distance and collision rate.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Main Results", "weight": 1.0} -->

RFT Performance. The slow-thinking mode incurs a significantly higher runtime due to the generation of CoT reasoning compared to the fast-thinking mode, as shown in Table 2. To mitigate this overhead, we introduce RFT to enhance AutoVLA's adaptive thinking capability and avoid unnecessary reasoning in straightforward scenarios. Specifically, we apply RFT to the full-data CoT reasoning model trained via SFT to enhance its planning performance. As shown in Fig. 5(a), RFT yields a 10.6% improvement in PDMS (on the NAVSIM testing set) and a 66.8% reduction in runtime (average over 500 testing scenarios). The reward curve in Fig. 5(b) illustrates the progressive improvement of the model's policy during RFT. Experiments with different GRPO group sample sizes indicate that larger groups lead to better performance by promoting broader exploration of training samples. As illustrated in Fig. 5(c), RFT also reduces unnecessary and slow reasoning in simple scenarios, driven by the CoT length penalty that encourages fast thinking for straightforward driving cases.

<!-- chunk {"id": "body-0035", "role": "body", "section": "Main Results", "weight": 1.0} -->

A qualitative comparison shows that the SFT model produces suboptimal plans due to error accumulation in generation, whereas the RFT model (optimized via PDMS-based reward) generates better trajectories. nuPlan Benchmark Results. We evaluate AutoVLA against state-of-the-art end-to-end driving models on the NAVSIM benchmark and present results in Table 1. In best-of-N planning, we use an oracle scorer to select the optimal trajectory from six generated candidates. After RFT, AutoVLA demonstrates significantly improved performance, aligning more closely with the NAVSIM reward signal. The best-of-N strategy further enhances performance, achieving the highest PDMS. Overall, AutoVLA achieves competitive results while demonstrating scalability across diverse datasets.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Main Results", "weight": 1.0} -->

Waymo E2E Performance. We evaluate AutoVLA on the Waymo end-to-end driving dataset, which features long-tail and complex driving scenarios. The model's performance under various training settings on the test set is presented in Fig. 6. The results reveal that pretraining on a combination of nuPlan and nuScenes datasets significantly enhances performance, suggesting enhanced scene understanding through exposure to more diverse training data. Incorporating CoT reasoning in training further improves planning performance compared to action-only training. Post-training with RFT, using ADE as the reward function, achieves the best overall RFS metric. A qualitative example in a construction zone demonstrates the model's ability to reason about occlusions and generate effective detour plans.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Main Results", "weight": 1.0} -->

CARLA Closed-loop Performance. We evaluate the closed-loop driving performance of our AutoVLA model on the Bench2Drive benchmark in the CARLA simulator. The model is trained using SFT with both trajectory-only and CoT data. During testing, the planning frequency is set to 2 Hz. The results, shown in Table 3, demonstrate that AutoVLA outperforms existing end-to-end driving models in terms of overall driving score and success rate in the closed-loop test.

<!-- chunk {"id": "body-0038", "role": "body", "section": "Ablation Studies", "weight": 1.0} -->

RT-1 (Action Bin) Table 4: Action Tokenization Accuracy with Different Codebook Sizes and Methods. (DCT: discrete cosine transform; MC: movement coverage; CU: codebook usage. Bold indicates best performance, underline the second-best, and tilde the third-best.)

<!-- chunk {"id": "body-0039", "role": "body", "section": "Ablation Studies", "weight": 1.0} -->

Text Waypoint Output. We use the same mixed training set from the nuPlan and nuScenes datasets to train a model that predicts waypoints in a text format, which are then converted into a trajectory of waypoints. We evaluate its performance in an open-loop planning setting using the standard test sets. The results, shown in Table 5, indicate that our action tokenization and generation method significantly outperforms the text-based waypoint prediction approach. Additionally, due to the need to decode Table 5: Influence of Physical Action Tokenization Table 6: Performance Comparison across Different Tokenization Methods on NAVSIM numerical values, the text-based method incurs a substantially higher computational cost in generating the final trajectory. This shows the limitation of language models in handling precise numerical reasoning.

<!-- chunk {"id": "body-0040", "role": "body", "section": "Ablation Studies", "weight": 1.0} -->

Action Tokenization Methods. We evaluate reconstruction accuracy across different codebook sizes for several tokenization methods, including RT-1, FAST, and our proposed K-disk tokenization, as shown in Table 4. For RT-1, acceleration and steering rate are discretized using uniform action bins, and a kinematic model is employed to reconstruct the trajectory. However, because only trajectory-level data is available and control actions must be indirectly inferred, this binning approach yields the highest reconstruction error. The FAST tokenization method is more sensitive to codebook size than our K-disk approach, achieving comparable reconstruction accuracy only at $K=4096$. In contrast, our proposed method consistently attains the highest reconstruction accuracy across all codebook sizes.

<!-- chunk {"id": "body-0041", "role": "body", "section": "Ablation Studies", "weight": 1.0} -->

When the codebook size is small ($K=256$), reconstruction errors are significantly higher due to limited movement coverage, as many movements cannot be adequately represented by the small set of codebook tokens. As the codebook size increases beyond $K=2048$, the improvements in tokenization accuracy and movement coverage become marginal, while codebook usage decreases as many tokens remain redundant and unused. Considering this trade-off, we select $K=2048$ to balance reconstruction accuracy, movement coverage, and efficient codebook usage.

<!-- chunk {"id": "body-0042", "role": "body", "section": "Ablation Studies", "weight": 1.0} -->

Furthermore, Table 6 reports planning performance on NAVSIM (nuPlan) for different tokenization methods. Our proposed method outperforms FAST. In FAST, the discrete cosine transform converts fixed-horizon planning trajectories into variable-length token sequences, complicating the selection of appropriate token lengths and making fixed-horizon planning difficult.

<!-- chunk {"id": "body-0043", "role": "body", "section": "Conclusions", "weight": 1.0} -->

We propose AutoVLA, an end-to-end autonomous driving framework that unifies scene reasoning and action generation within a single autoregressive model. We adopt SFT to enable the model to operate in both fast thinking (direct trajectory generation) and slow thinking (enhanced with long CoT reasoning) modes. In addition, we introduce RFT to enable adaptive reasoning by penalizing unnecessary reasoning and aligning action generation with reward functions, improving both performance and efficiency. Experimental results demonstrate that AutoVLA achieves competitive performance on both open-loop and closed-loop planning benchmarks and exhibits strong reasoning capabilities.

<!-- chunk {"id": "body-0044", "role": "body", "section": "Conclusions", "weight": 1.0} -->

Limitation and Future Work. Although our model with dual-process adaptation achieves near-real-time inference (1 Hz), it remains highly GPU-dependent, requiring significant memory and computing. Future work will focus on real-time applications, optimizing runtime efficiency, and reducing computation overhead (e.g., through model quantization) to enable real-time deployment.
