<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Drive-JEPA: Video JEPA Meets Multimodal Trajectory Distillation for End-to-End Driving

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

End-to-end autonomous driving increasingly leverages self-supervised video pretraining to learn transferable planning representations. However, pretraining video world models for scene understanding has so far brought only limited improvements. This limitation is compounded by the inherent ambiguity of driving: each scene typically provides only a single human trajectory, making it difficult to learn multimodal behaviors. In this work, we propose Drive-JEPA, a framework that integrates Video Joint-Embedding Predictive Architecture (V-JEPA) with multimodal trajectory distillation for end-to-end driving. First, we adapt V-JEPA for end-to-end driving, pretraining a ViT encoder on large-scale driving videos to produce predictive representations aligned with trajectory planning. Second, we introduce a proposal-centric planner that distills diverse simulator-generated trajectories alongside human trajectories, with a momentum-aware selection mechanism to promote stable and safe behavior. When evaluated on NAVSIM, the V-JEPA representation combined with a simple transformer-based decoder outperforms prior methods by 3 PDMS in the perception-free setting.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

The complete Drive-JEPA framework achieves 93.3 PDMS on v1 and 87.8 EPDMS on v2, setting a new state-of-the-art.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

End-to-end autonomous driving has emerged as a promising paradigm that directly maps raw sensor observations to driving actions using a unified neural model. By eliminating hand-designed intermediate representations used in traditional modular pipelines, end-to-end approaches aim to reduce information loss and improve scalability by learning directly from large collections of human driving data.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

Recently, end-to-end autonomous driving increasingly seeks to leverage self-supervised video pretraining to learn transferable representations for planning. However, pretraining video world models for scene understanding has so far brought only limited improvements. Existing approaches in this direction largely fall into two categories. First, video-generative methods, such as VaVAM and Epona, learn representations by reconstructing or generating videos and then transfer them to planning, but this pixel-level objective incurs heavy computation and may over-emphasize visual details that are irrelevant to decision making. Second, to reduce cost, latent world models predict compact feature dynamics (e.g., LAW predicts feature $T{+}1$ from feature $T$, and World4Drive further introduces pretrained foundation models to enrich latent targets. However, these latent approaches are typically used as auxiliary objectives and have not demonstrated clear benefits from scaling up pretraining.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Orthogonally, end-to-end driving faces a supervision bottleneck: each scene typically provides only a single human trajectory, despite inherently multimodal futures. Prior works address this by generating multimodal trajectories through either discrete or continuous formulations. Discrete approaches such as VAD v2 and Hydra-MDP cluster trajectories into a fixed vocabulary and predict scores reflecting safety and comfort; however, their expressiveness is fundamentally limited by the coverage and quality of anchor trajectories, leading to poor generalization in out-of-vocabulary scenarios. Alternatively, diffusion-based methods, including DiffusionDrive and GoalFlow, model multimodal trajectory distributions via iterative sampling, which has shown strong generative capability. Nevertheless, these approaches remain constrained by supervision from single human trajectories per scene, inherently limiting the diversity of learned behaviors.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

In this work, we propose Drive-JEPA, an end-to-end autonomous driving framework that addresses the above two bottlenecks in a unified way. First, we adapt V-JEPA to the driving domain to learn planning-aligned predictive representations from large-scale raw videos, improving transfer beyond prior world-model pretraining. Second, we introduce multimodal trajectory distillation that distills knowledge from simulators into a proposal-centric planner, providing diverse supervision beyond single human trajectories and enabling safer multimodal decision making.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

Specifically, our framework consists of three components: Driving Video Pretraining, Multimodal Trajectory Distillation, and Momentum-aware Trajectory Selection. In the first module, we curate a large-scale driving video dataset and pretrain a ViT-based vision encoder using V-JEPA, which learns predictive representation by predicting future latent with effective mode collapse prevention. In the second module, the waypoint-anchored proposals generation leverages deformable attention to aggregate BEV features at trajectory waypoints and refine proposals iteratively. To increase diversity, proposals are supervised using both human trajectories and simulator-generated multimodal trajectories that satisfy safety and comfort constraints, enabling effective knowledge distillation from the simulator. Finally, the selection module assigns scores to all candidates by predicting collision risk, traffic-rule compliance, and comfort, and further incorporates a momentum-aware penalty to reduce frame-to-frame trajectory distortion.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

We validate Drive-JEPA on NAVSIM v1, NAVSIM v2, and Bench2Drive. Drive-JEPA achieves 93.7 PDMS on NAVSIM v1 and 87.8 EPDMS on NAVSIM v2, setting a new state of the art. Notably, with only a single front-view camera and a lightweight transformer planner, our V-JEPA-pretrained model outperforms prior work by 3 PDMS in the perception-free setting, highlighting the effectiveness of V-JEPA pretraining for planning. On Bench2Drive, the Multimodal Trajectory Distillation consistently improves driving quality, demonstrating the benefit of diverse supervision for generating safe, multimodal trajectories.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

Our contributions can be summarized as follows: We introduce V-JEPA pretraining to end-to-end autonomous driving, boosting performance in both perception-based and perception-free settings.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Introduction", "weight": 1.5} -->

We propose a novel multimodal trajectories supervision to distill simulator knowledge to a proposal-centric framework, generating diverse multimodal trajectories.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Introduction", "weight": 1.5} -->

We design a momentum-aware trajectory selection module, enhancing driving comfort.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Introduction", "weight": 1.5} -->

Our method achieves a new state of the art on NAVSIM v1 and NAVSIM v2. In addition, our method achieves strong performance on NAVSIM even without relying on perception annotations.

<!-- chunk {"id": "body-0014", "role": "body", "section": "End-to-end autonomous driving", "weight": 1.0} -->

Early works such as ALVINN and PilotNet leverage large-scale human driving data to learn policies that map sensor observations directly to control actions. However, these models often lack interpretability and can degrade due to issues such as causal confusion. To mitigate this, recent studies incorporate intermediate representations and auxiliary supervision to improve robustness. Transfuser fuses LiDAR and camera features in the BEV space and strengthens BEV features with BEV segmentation and 3D detection supervision. Going further, UniAD unifies the full stack of driving tasks---including tracking, mapping, and motion prediction---within a single framework jointly optimized with planning. VAD explores compact vectorized scene representations for efficiency, while SparseDrive proposes a query-centric sparse structure as a BEV-free alternative. DriveTransformer further improves efficiency by using a small set of learned queries to aggregate multi-view image features. Moreover, DiffusionDrive and GoalFlow investigate diffusion-based end-to-end trajectory generation.

<!-- chunk {"id": "body-0015", "role": "body", "section": "End-to-end autonomous driving", "weight": 1.0} -->

A related direction, MomAD, exploits cross-frame momentum for temporal consistency but regenerates the trajectory via query-space topological matching, whereas we independently cast momentum as a lightweight selection term fused with a learned scorer that jointly weighs other safety metrics. Despite these advances, end-to-end driving remains challenging due to two fundamental requirements: capturing the spatiotemporal structure of complex scenes and modeling the inherently multimodal nature of driving behaviors.

<!-- chunk {"id": "body-0016", "role": "body", "section": "World Models for End-to-end driving", "weight": 1.0} -->

Video world models in autonomous driving predict how scenes evolve under ego actions. Recent progress in controllable video generation has enabled action-conditioned world models, suggesting their potential as learned simulators. Motivated by the idea that realistic generation implies strong dynamics understanding, several works transfer world-model knowledge to end-to-end driving. VaVIM trains a causal auto-regressive video model and extends it to generate ego trajectories, while Epona proposes a hybrid diffusion--auto-regressive predictor with a dual-stream diffusion decoder for joint video and trajectory synthesis. However, both approaches remain computationally heavy due to pixel-level reconstruction. To improve efficiency, latent world models predict future features instead of pixels. LAW integrates latent dynamics learning into end-to-end driving and achieves strong perception-free performance, and World4Drive further leverages multimodal video foundation models as richer latent targets. Nonetheless, these latent approaches have not clearly demonstrated benefits from scaling to large-scale video pretraining and may suffer from representation collapse.

<!-- chunk {"id": "body-0017", "role": "body", "section": "World Models for End-to-end driving", "weight": 1.0} -->

To overcome this, we adopt V-JEPA as an efficient latent world model with built-in collapse prevention, enabling scalable video pretraining for end-to-end driving.

<!-- chunk {"id": "body-0018", "role": "body", "section": "MultiModal Trajectories Generation", "weight": 1.0} -->

In planning tasks such as manipulation and autonomous driving, a given scenario often offers multiple action options, requiring effective multimodal modeling. Recently, VADv2 and Hydra-MDP introduce a large fixed vocabulary of trajectories by discretizing and clustering the continuous action space. For each scene, this vocabulary provides a diverse multimodal choice space for driving behaviors, and planning is performed by selecting trajectories based on predicted scores. However, this paradigm is fundamentally limited by the coverage of the vocabulary and cannot generalize to out-of-vocabulary scenes. Other works introduce diffusion models to generate multimodal trajectories. DiffusionDrive guides the diffusion process using a small fixed vocabulary, while GoalFlow uses goal points as guidance during diffusion-based generation. Compared with computationally expensive diffusion-based methods, proposal-centric approaches such as iPad iteratively refine a set of trajectory proposals using efficient deformable attention. Compared with Hydra-MDP, iPad's proposals can be viewed as an online-generated continuous vocabulary; however, its candidates are supervised purely by a single human trajectory per scene, which limits diversity.

<!-- chunk {"id": "body-0019", "role": "body", "section": "MultiModal Trajectories Generation", "weight": 1.0} -->

In contrast, our Multimodal Trajectory Distillation breaks this limitation by distilling knowledge from simulator-generated trajectories.

<!-- chunk {"id": "body-0020", "role": "body", "section": "End-to-end Autonomous Driving", "weight": 1.0} -->

In the task of end-to-end autonomous driving, the objective is to estimate the future trajectory of the ego vehicle in the form of waypoints. Formally, let $I_{t}=\{I_{t}^{1},I_{t}^{2},\ldots,I_{t}^{N}\}$ denote the set of $N$ surrounding multi-view images captured at time step $t$. The model is expected to predict a sequence of waypoints $W_{t}=\{w_{t}^{1},w_{t}^{2},\ldots,w_{t}^{M}\}$, where each waypoint $w_{t}^{i}=(x_{t}^{i},y_{t}^{i},\psi_{t}^{i})$ represents the predicted BEV position and heading angle of the ego vehicle at time step $t+i$. Here, $M$ denotes the number of future positions to be predicted.

<!-- chunk {"id": "body-0021", "role": "body", "section": "End-to-end Autonomous Driving", "weight": 1.0} -->

In addition, the model also takes as input the ego status of the vehicle, which includes the driving command (e.g., left, forward, right), speed, and acceleration.

<!-- chunk {"id": "body-0022", "role": "body", "section": "V-JEPA", "weight": 1.0} -->

V-JEPA learns predictive video representations by estimating the latent representation of a target view $y$ from a masked view $x$, where a subset of spatiotemporal patches are randomly dropped. The method adopts a meta-architecture with an encoder $E_{\theta}(\cdot)$ that extracts video features and a predictor $P_{\phi}(\cdot)$ that predicts the representations at masked locations. The encoder and predictor are optimized jointly with where $\Delta_{y}$ is a learnable mask token indicating the dropped patch locations. The target branch uses a stop-gradient operator $\mathrm{sg}(\cdot)$ and an exponential moving average encoder $E_{\bar{\theta}}$ (with parameters $\bar{\theta}$) to stabilize training and avoid representation collapse. The loss is computed only on masked positions. Both $E_{\theta}(\cdot)$ and $P_{\phi}(\cdot)$ are instantiated as Vision Transformers (ViTs).

<!-- chunk {"id": "body-0023", "role": "body", "section": "Driving Video Pretraining", "weight": 1.0} -->

To enhance the representation for planning through self-supervised video pretraining, prior works explored pixel-space driving world models and latent world models. While the former faces expensive computation and the latter fails to scale, we propose to leverage V-JEPA in large-scale driving video pretraining.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Driving Video Dataset Curation and Scaling", "weight": 1.0} -->

We initialize the ViT encoder with parameters released by V-JEPA 2. To bridge the domain gap, we curate a large-scale driving video dataset from three publicly available datasets: CoVLA, DrivingDojo, and OpenScene(trainval split). All videos are captured from a front-view camera and processed into 8-frame clips at a resolution of $512\times 256$ and 2 Hz. We adopt the V-JEPA objective to train the ViT encoder in a self-supervised manner on this curated dataset. As shown in Table 1, thanks to the efficiency of the latent prediction task and effective mode-collapse prevention, we successfully scale pretraining to 330 hours with lower computational cost than prior methods.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Perception-free End-to-End Autonomous Driving", "weight": 1.0} -->

Following prior world-model-based end-to-end driving works, we adopt a perception-free setting for evaluation, where the model is supervised solely by human trajectories without relying on perception annotations. Given spatiotemporal features extracted by the ViT encoder from the front-view image, future waypoints are predicted using a transformer decoder with learnable queries. Given the front-view inputs $I_{t}^{1}$ and $I_{t-1}^{1}$, we extract spatiotemporal features using the pretrained ViT encoder and denote them as $\mathbf{F}_{t}\in\mathbb{R}^{N_{f}\times D}$. We introduce $M$ learnable query embeddings $\mathbf{Q}\in\mathbb{R}^{M\times D}$, each corresponding to one future waypoint.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Perception-free End-to-End Autonomous Driving", "weight": 1.0} -->

Despite its simplicity, this setup significantly outperforms prior methods (Table 1), highlighting the effectiveness of V-JEPA-based driving video pretraining.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Waypoint-anchored Proposals Generation", "weight": 1.0} -->

Building upon the strong representations from Driving Video Pretraining, we design a planner that follows a proposal-selection paradigm. As mentioned before, a fixed vocabulary can be seen as proposals but suffers from discretization error. Inspired by iPad, we instead generate proposals online.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Waypoint-anchored Proposals Generation", "weight": 1.0} -->

Given the visual features $\mathbf{F}_{t}\in\mathbb{R}^{N_{f}\times D}$ and ego status at time $t$, we project the ego status by a linear layer into an ego feature $\mathbf{e}_{t}\in\mathbb{R}^{1\times D}$. The proposal queries are initialized as $\mathbf{Q}_{0}\in\mathbb{R}^{N_{p}\times M\times D}$ by adding $\mathbf{e}_{t}$ to learnable positional embeddings, where $N_{p}$ is the number of waypoint-trajectory proposals and $M$ is the number of future waypoints. We iteratively refine the proposal queries $\mathbf{Q}_{\ell}$ for $L$ iterations.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Waypoint-anchored Proposals Generation", "weight": 1.0} -->

At iteration $\ell$, an MLP decodes $\mathbf{Q}_{\ell}$ into waypoint-trajectory proposals $\tilde{W}_{\ell}=\{\tilde{W}_{\ell}^{(n)}\}_{n=1}^{N_{p}}$, with $\tilde{W}_{\ell}\in\mathbb{R}^{N_{p}\times M\times 3}$ and each waypoint $(x,y,\psi)$. Using these explicit waypoint locations as anchors, we refine the queries by exchanging information among proposals and aggregating features from $\mathbf{F}_{t}$ around each predicted waypoint via lift-splat BEV feature sampling. We then update the queries with a lightweight MLP: where WADA denotes Waypoint-anchored Deformable Attention.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Waypoint-anchored Proposals Generation", "weight": 1.0} -->

Because the final trajectory for planning is selected from $\tilde{W}_{L}$, its distribution is critical. Given a human trajectory $W_{t}$ and the intermediate proposals $\{\tilde{W}_{\ell}\}_{\ell=0}^{L-1}$, a naive way to guide $\tilde{W}_{\ell}$ is using the minimum-over-$N$ loss with discounted supervision across iterations: where $\lambda=0.1$ down-weights earlier iterations to encourage coarse-to-fine refinement.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Waypoint-anchored Proposals Generation", "weight": 1.0} -->

However, in autonomous driving, there are often multiple valid choices beyond the single human trajectory for a scene. This naive guidance method limits the multimodality of the proposals. We present our solution in the next section.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Multimodal Trajectories Distillation", "weight": 1.0} -->

To alleviate sparse supervision from a single human trajectory per scene, we distill knowledge from rule-based simulators. HydraMDP performs hydra-distillation by learning scores over a fixed vocabulary. Instead, we let the simulator provide multimodal trajectory targets to guide the proposal distribution.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Multimodal Trajectories Distillation", "weight": 1.0} -->

Concretely, we start by building a trajectory vocabulary following VADv2 and HydraMDP, but use the vocabulary for a different purpose. We gather all trajectories in the training dataset, which includes more than 100k trajectories. Then we use a clustering method, k-means, to select trajectory centers. We select 8192 centers as the trajectory vocabulary, balancing coverage and computational cost. For each scene in the training dataset, we select high quality multimodal trajectories from the vocabulary using rule-based simulators. Following NAVSIM v2, we calculate the EPDM score for all trajectories. We refer to the Appendix A for the detailed definition. Specifically, we first run a PID controller to convert 8 waypoints into a denser 41-point trajectory. Then, at each timestep, we replay other road agents, traffic lights, etc., and compute collisions and other metrics. The rule-based simulator in NAVSIM v2 is designed only for evaluation. We further improve the vectorized computation efficiency to meet large-scale offline scoring needs.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Multimodal Trajectories Distillation", "weight": 1.0} -->

After obtaining scores for all trajectories in the vocabulary across all scenes in the training dataset, we select a group of multimodal trajectories $\mathcal{P}_{t}=\{P_{t}^{1},\ldots,P_{t}^{N_{pseudo}}\}$ for each scene by ranking and thresholding. During training, we use these multimodal trajectories as pseudo-teachers to guide the proposals, instead of a single human trajectory. The final $\mathcal{L}_{traj}$ is defined as: Here, the $\min$ operator takes the minimum over the proposal index $n\in\{1,\ldots,N_{p}\}$ at iteration $\ell$. As shown in Figure 3, without Multimodal Trajectories Distillation (MTD), the proposals exhibit clear mode collapse; with MTD, they become multimodal.

<!-- chunk {"id": "body-0035", "role": "body", "section": "Momentum-aware Trajectory Selection", "weight": 1.0} -->

To select the best trajectory among the proposal set for planning, we train a neural scorer to evaluate the final proposals $\{\tilde{W}_{L}^{(n)}\}_{n=1}^{N_{p}}$. Concretely, we apply max pooling over the waypoint dimension to the proposal queries $\mathbf{Q}_{L}\in\mathbb{R}^{N_{p}\times M\times D}$ to obtain pooled features $\bar{\mathbf{Q}}_{L}\in\mathbb{R}^{N_{p}\times D}$, which are then fed into a multi-layer perceptron (MLP) to produce proposal scores $S\in\mathbb{R}^{N_{p}\times 1}$. The scorer is trained with a binary cross-entropy (BCE) loss: where $\mathrm{BCE}(x,y)=-y\log x-(1-y)\log(1-x)$.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Momentum-aware Trajectory Selection", "weight": 1.0} -->

The supervision $\hat{S}$ is derived from simulator-based EPDMS evaluation and is also used to define candidate pseudo-targets $\mathcal{P}_{t}=\{P_{t}^{1},\ldots,P_{t}^{N_{pseudo}}\}$.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Momentum-aware Trajectory Selection", "weight": 1.0} -->

While Multimodal Trajectory Distillation improves proposal diversity, it can amplify temporal inconsistency, increasing discomfort due to larger variation across adjacent time frames. To mitigate this, we make the score momentum-aware by incorporating a comfort term. Let $\hat{W}_{t-1}$ denote the selected trajectory at the previous time frame. We compute a distortion-based comfort score $S_{c}\in\mathbb{R}^{N_{p}\times 1}$ by comparing $\hat{W}_{t-1}$ with each current proposal in $\{\tilde{W}_{L}^{(n)}\}_{n=1}^{N_{p}}$, and recalibrate the learned score via where the weights are following NAVSIM v2. Finally, the selected trajectory is formalized as where $S_{n}$ denotes the recalibrated score of proposal $\tilde{W}_{L}^{(n)}$.

<!-- chunk {"id": "body-0038", "role": "body", "section": "Losses", "weight": 1.0} -->

In end-to-end driving tasks, it is important to add auxiliary tasks to enhance the model's environment understanding capability, e.g., BEV map segmentation, 3D object detection, and tracking. However, these traditional dense understanding tasks are computationally intensive. Here we use the lightweight auxiliary tasks instead, which contain rich spatiotemporal signals and are compatible with the proposal-centric design.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Losses", "weight": 1.0} -->

We use two auxiliary tasks: proposal-centric mapping and collision prediction. For the first task, our model predicts the on-road and on-route probabilities of the proposed waypoints in $\tilde{W}_{\ell}$, denoted as $R\in\mathbb{R}^{N_{p}\times M\times 2}$. The proposal-centric mapping loss is $\mathcal{L}_{map}=\mathrm{BCE}(R,\hat{R})$. For proposal-centric collision prediction, we estimate the collision probability $A_{v}$ of waypoints in $\tilde{W}_{\ell}$ using log-replay simulation. This task not only requires the model to detect surrounding objects, but also to understand their moving pattern.

<!-- chunk {"id": "body-0040", "role": "body", "section": "Losses", "weight": 1.0} -->

Our Drive-JEPA is end-to-end differentiable. The training loss is defined as: where $w_{score}=1$, $w_{map}=2$ and $w_{colli}=1$.

<!-- chunk {"id": "body-0041", "role": "body", "section": "Dataset and Metrics", "weight": 1.0} -->

We evaluate our method on three benchmarks, including NAVSIM v1, NAVSIM v2 and Bench2Drive.

<!-- chunk {"id": "body-0042", "role": "body", "section": "NAVSIM v1", "weight": 1.0} -->

NAVSIM is a real-world dataset based on OpenScene and NuPlan. It contains 103k and 12k diverse and challenging driving scenarios for model training (Navtrain) and evaluation (Navtest), and introduces simulation-based metrics to better review closed-loop planning capability through open-loop evaluation. During evaluation, the output trajectory is evaluated by a simulator to get rule-based simulation metric scores, including No at-fault Collisions(NC), Drivable Area Compliance(DAC), Time to Collision with bounds(TTC), Ego Progress(EP) and Comfort(C).

<!-- chunk {"id": "body-0043", "role": "body", "section": "NAVSIM v2", "weight": 1.0} -->

Compared with NAVSIM v1, NAVSIM v2 strengthens driving-quality evaluation by extending PDMS to EPDMS with richer rule-compliance and comfort assessment. It adds Driving Direction Compliance (DDC), Traffic Light Compliance (TLC), and Lane Keeping (LK) to better capture traffic-rule adherence, and replaces the original comfort term with History Comfort (HC) and Extended Comfort (EC) to evaluate both short- and longer-horizon smoothness.

<!-- chunk {"id": "body-0044", "role": "body", "section": "Bench2Drive", "weight": 1.0} -->

Bench2Drive is a closed-loop evaluation benchmark based on CARLA, designed to assess end-to-end autonomous driving systems in interactive urban scenarios. The evaluation includes 220 routes spanning 44 diverse, interactive scenarios. Official metrics include Driving Score (DS), Success Rate (SR), Efficiency and Comfortness, which collectively measure navigation performance, safety, and rule adherence. For detailed metric definitions, see Appendix A.

<!-- chunk {"id": "body-0045", "role": "body", "section": "Implementation Details", "weight": 1.0} -->

In the Driving Video Pretraining stage, we use 8 H800 GPUs and train for 50 epochs, which takes about 3 days. The Drive-JEPA planners are trained on two NVIDIA A30 GPUs for 20 epochs with a total batch size of 64, using the Adam optimizer with a learning rate of $1\times 10^{-4}$, while the ViT encoder uses a learning rate of $1\times 10^{-5}$. We set $N_{p}=32$ proposals, which is efficient while achieving strong performance in our ablation studies. We use only the front-view camera, resized to $512\times 256$. Despite using fewer input images than prior methods and no LiDAR, we outperform them. See Appendix B for details.

<!-- chunk {"id": "body-0046", "role": "body", "section": "Main Results", "weight": 1.0} -->

Results on NAVSIM v1 As shown in Table 2, Drive-JEPA achieves the best PDMS with both and ViT/L backbones, surpassing the strongest prior method DriveSuprim by 0.2 PDMS under ViT/L. Notably, while maintaining high safety metrics such as NC and TTC, our method achieves the best DAC and Ego Progress, resulting in safer yet more assertive driving.

<!-- chunk {"id": "body-0047", "role": "body", "section": "Main Results", "weight": 1.0} -->

Perception-free End-to-end Autonomous Driving We also evaluated our method in a perception-free setting, where we use a simple decoder with the pretrained ViT encoder as described in 3.2. As shown in Table 2, our method surpasses previous methods by a large margin, regardless of backbone size. The PDMS is even close to SOTA methods that rely on perception annotations, demonstrating the strength of V-JEPA pretraining.

<!-- chunk {"id": "body-0048", "role": "body", "section": "Main Results", "weight": 1.0} -->

Results on NAVSIM v2 NAVSIM v2 has more sophisticated metrics than NAVSIM v1. Our method still outperformances all prior methods. While prior methods struggle with EC, our method performs quite well while achieving good results on safety metrics, traffic rule compliance and Ego Progress.

<!-- chunk {"id": "body-0049", "role": "body", "section": "Main Results", "weight": 1.0} -->

Results on Bench2Drive Bench2Drive evaluates autonomous agents in close-loop simulation. Our method achieves the best Driving Score with very competitive Efficiency. Our method surpasses another proposal-centric method iPad by 4 in Driving Score, identifying the effectiveness of Multimodal Trajectories Distillation. $85.8_{\scriptsize{\color[rgb]{0,0.5,0}+1.7}}$ $86.1_{\scriptsize{\color[rgb]{0,0.5,0}+2.0}}$ $84.5_{\scriptsize{\color[rgb]{0,0.5,0}+0.4}}$ $87.8_{\scriptsize{\color[rgb]{0,0.5,0}+3.7}}$ Table 6: Ablation study of the proposed modules on NAVSIM v2.

<!-- chunk {"id": "body-0050", "role": "body", "section": "Ablation Studies", "weight": 1.0} -->

Ablation studies on proposed modules We first conducted ablation studies on the proposed modules: $\mathcal{M}_{1}$: V-JEPA 2 checkpoints, $\mathcal{M}_{2}$: Driving Video Pretraining, $\mathcal{M}_{3}$: Multimodal Trajectories Distillation, and $\mathcal{M}_{4}$: Momentum-aware Trajectory Selection. As shown in Table 6, replacing with the ViT released by V-JEPA 2 ($\mathcal{M}_{1}$) improves EPDMS. Our Driving Video Pretraining further boosts performance by reducing the domain gap ($\mathcal{M}_{2}$). After adding $\mathcal{M}_{3}$, the framework achieves better $\mathcal{D}$ (Diversity) and overall metrics, which is also supported by the validation score curve in Figure 5. However, the increased diversity results in worse EC.

<!-- chunk {"id": "body-0051", "role": "body", "section": "Ablation Studies", "weight": 1.0} -->

Finally, adding $\mathcal{M}_{4}$ not only largely boosts EC to 84.8, but also sets a new best record on EPDMS.

<!-- chunk {"id": "body-0052", "role": "body", "section": "Ablation Studies", "weight": 1.0} -->

Ablation study on the number of Pseudo Teacher Trajectories. As shown in Table 7, we tried $N_{pseudo}=0,1,2,4,8$ pseudo-teacher trajectories. While the correlation between $N_{pseudo}$ and EPDMS is not very strong, using pseudo-teacher trajectories consistently performs better than using none ($N_{pseudo}=0$).

<!-- chunk {"id": "body-0053", "role": "body", "section": "Ablation Studies", "weight": 1.0} -->

Ablation on Driving Video Pretraining. We use the same simple decoder with encoders pretrained by mainstream pretraining methods. As shown in Table 5, V-JEPA 2 performs the best among them. MAE and DepthAnything could not converge. This highlights the strength of the V-JEPA objective for video pretraining. In this work, we curated a large driving video dataset. The ViT/L encoder trained on this dataset with the V-JEPA objective further boosts performance, surpassing the SOTA Epona by 3 PDMS.

<!-- chunk {"id": "body-0054", "role": "body", "section": "Conclusion", "weight": 1.5} -->

We proposed Drive-JEPA, an end-to-end driving framework that combines V-JEPA video pretraining with multimodal trajectory distillation to mitigate imitation-learning modal collapse. Pretraining a ViT encoder on large-scale driving videos yields strong planning representations, enabling a simple decoder to achieve competitive perception-free performance. Distilling simulator-guided pseudo-teacher trajectories improves proposal diversity, and momentum-aware selection further enhances temporal stability and comfort. Drive-JEPA achieves state-of-the-art results on NAVSIM v1/v2 and improves closed-loop performance on Bench2Drive.
