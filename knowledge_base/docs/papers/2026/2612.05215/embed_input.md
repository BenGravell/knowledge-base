<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

GaussPilot: Querying Gaussian Futures for End-to-End Autonomous Driving

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Recent work has explored accurate future prediction to improve end-to-end autonomous driving by anticipating scene evolution and potential risks. However, perfect future prediction is neither realistic nor necessary for effective planning. Instead, an effective planner should remain robust to inevitable prediction errors. To address this challenge, we propose GaussPilot, a Gaussian-based planning framework that leverages imperfect future predictions through three key components: (i) a Gaussian Scene Forecaster predicts future spatial attributes and latent features, providing structured future information without requiring explicit scene reconstruction; (ii) a Predictive Trajectory Generator generates candidate trajectories by leveraging both observed and predicted Gaussian representations, enabling planning to anticipate future scene evolution; and (iii) a Latent Simulator Proxy evaluates these trajectories through spatiotemporal Gaussian attention, learns planning utility from simulator supervision, and guides trajectory generation through differentiable optimization. By querying Gaussian features, GaussPilot enables future-aware planning without requiring accurate future scene reconstruction.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Our experiments show that GaussPilot achieves top-ranking performance on both open-loop (NAVSIM v1 and v2) and closed-loop (NavSafe-infinity) benchmarks, while demonstrating robust planning under increasingly severe future prediction errors.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

End-to-end autonomous driving systems often anticipate how the surrounding environment may evolve based on raw sensor inputs, such as camera images and LiDAR point clouds, before planning the ego vehicle's next motion. Future prediction provides a natural way to make such information available. Recent studies have leveraged world models to improve driving through future feature prediction, or to evaluate candidate trajectories using predicted bird's-eye-view (BEV) states. These approaches establish a useful connection between forecasting and planning, where information about future scene evolution can support decisions made from current observations.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

However, using the predicted future information to enhance the planning remains challenging when there are errors in the predictions. Over-reliance on imperfect predictions tends to make a model have incorrect assessments of potential collisions and free space, hence negatively affecting trajectory planning and selection. This limitation motivates us to design an interface that allows the planner to integrate future information from different locations and times in a robust way. By attending to both future predictions and actual observations, the planner can still benefit from future information even when the predictions are spatially and temporally imperfect.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Gaussian representations provide a natural basis for this interface. An explicit Gaussian associates a learned feature with a spatial center and extent, making geometric information available alongside latent scene content. GaussianFusion has demonstrated how such representations can integrate multi-sensor observations and support trajectory refinement. We build on this Gaussian representation to expose predicted scene evolution through trajectory-conditioned queries. The focus is on how candidates retrieve spatial and temporal evidence from a shared forecast.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

We introduce GaussPilot, an end-to-end driving framework that plans by querying history and future Gaussian scene representations. Given a short observation history encoded by a frozen GaussianFusion encoder, our *Gaussian Scene Forecaster* (GSF) predicts future Gaussian features, which are then combined with observed Gaussians to form a shared scene memory. A *Predictive Trajectory Generator* (PTG) proposes candidate trajectories, while a *Latent Simulator Proxy* (LSP) evaluates them by querying this memory conditioned on each trajectory. This allows each trajectory to access reliable information from history and predicted representations across different locations and times, even when future predictions are imperfect, as shown in Fig. 1. The scene forecast is computed only once and shared across candidates, enabling trajectory evaluation directly in feature space without decoding future occupancy maps.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

We evaluate GaussPilot on open-loop NAVSIM and closed-loop NavSafe-$\infty$, achieving 93.9 PDMS on NAVSIM v1, 91.3 EPDMS on NAVSIM v2, and 71.92 Driving Score with a 57.71% Success Rate on NavSafe-$\infty$, demonstrating leading performance across both evaluation settings.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

Contributions. Our contributions are threefold: (*i*) we introduce GaussPilot, an end-to-end driving framework that predicts future Gaussian scene representations and uses them alongside current observations for trajectory generation and evaluation; (*ii*) we develop a trajectory-conditioned Gaussian querying mechanism that allows the planner to gather information from different spatial locations and prediction times. We demonstrate that this approach enables effective planning even when future predictions are imperfect; and (*iii*) we show that GaussPilot achieves leading performance on both open-loop NAVSIM and closed-loop NavSafe-$\infty$ benchmarks, demonstrating the effectiveness of future-aware Gaussian-based planning.

<!-- chunk {"id": "body-0010", "role": "body", "section": "End-to-end planning and trajectory scoring", "weight": 1.0} -->

End-to-end planners map sensor observations directly to future ego trajectories. Early methods regress the ego trajectory from a learned scene representation, often supervised with intermediate perception and prediction tasks such as detection, mapping, and motion forecasting. Since several trajectories can be reasonable in the same scene, later methods produce multiple candidates, either by predicting a distribution over a discrete trajectory vocabulary or by generating trajectories with diffusion and flow-matching models. Selecting among candidates is commonly done by scoring each trajectory. Such evaluations use either rule-based scores computed by forward-simulating each proposal or scorers trained to predict simulator-based metrics. Another line of work optimizes trajectory generators with reinforcement learning, using rewards derived from simulator scores. Our LSP learns to estimate simulator-based planning scores from observed and predicted Gaussian scene features, using candidate trajectories as queries. It guides PTG optimization and compares candidates at inference.

<!-- chunk {"id": "body-0011", "role": "body", "section": "World models for planning", "weight": 1.0} -->

World models predict how a driving scene evolves and have been used to inform planning through several representations. Some image- and video-based world models predict future camera observations jointly with ego trajectories, while others use them to compare driving maneuvers with image-based rewards or as auxiliary supervision and intermediate reasoning for vision-language-action planners. Occupancy-based world models forecast 3D semantic occupancy, which can be predicted jointly with ego motion or conditioned on ego actions and evaluated with occupancy-based planning costs, while recent tokenizers improve the efficiency of long-horizon occupancy forecasting. Other methods predict future scene features without decoding them into images or occupancy. Latent world models predict future features from current features and ego trajectories as a self-supervised objective, and BEV world models predict future BEV features that are used to refine or evaluate candidate trajectories. Closest to our LSP, WoTE rolls out a future BEV state for every candidate trajectory and scores each candidate from these states with a reward model trained on simulator scores, and World4Drive similarly predicts a separate future latent for each driving intention before selecting a trajectory.

<!-- chunk {"id": "body-0012", "role": "body", "section": "World models for planning", "weight": 1.0} -->

These candidate-conditioned approaches associate different trajectories or intentions with separate future predictions. GaussPilot predicts a Gaussian future shared by all candidates, and evaluates each trajectory through attention over observed and predicted scene tokens without decoding future images, occupancy, or a dense BEV grid.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Gaussian representations for driving", "weight": 1.0} -->

Gaussian primitives have emerged as a sparse, spatially structured alternative to dense voxel and BEV grids for representing driving scenes. For perception, semantic Gaussians refined from camera or LiDAR features are converted into 3D occupancy, and differentiable splatting is used to build BEV features or to provide rendering-based supervision. Per-scene 3DGS reconstructions of driving logs also serve as sensor simulators for closed-loop evaluation and reinforcement learning. Beyond single frames, several works model how Gaussian scenes evolve over time: they propagate historical Gaussians for streaming occupancy, forecast future occupancy and motion with Gaussian world models, or pre-train Gaussian-centric latent world models. A smaller set of methods plans from Gaussians directly, using forecast Gaussian flows, jointly learned Gaussian simulators, or a cascade planning head that queries current-frame Gaussians. GaussPilot forecasts the planar Gaussians of a frozen encoder, including their features, centers, scales, and orientations, as residual updates.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Gaussian representations for driving", "weight": 1.0} -->

It keeps the forecast as a shared token representation and evaluates candidate trajectories through spatiotemporal attention over observed and predicted Gaussian features.

<!-- chunk {"id": "body-0015", "role": "body", "section": "Method", "weight": 1.0} -->

GaussPilot uses predicted scene evolution to inform planning while retaining evidence from observed history. A Gaussian Scene Forecaster (GSF) predicts future Gaussian tokens, which are combined with historical tokens into a shared scene memory. A Predictive Trajectory Generator (PTG) proposes candidate trajectories from this memory, and a Latent Simulator Proxy (LSP) evaluates them through trajectory-conditioned queries. These queries gather evidence across locations and times, so that useful information in imperfect forecasts remains accessible alongside actual observations.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Gaussian scene representation", "weight": 1.0} -->

The frozen GaussianFusion encoder represents each frame $i$ as a set $\mathcal{G}_{i}$ of $N$ Gaussian tokens, indexed by slots $n=1,\ldots,N$. Each token carries a feature $f_{i,n}$. Its geometric attributes, when available, are $a_{i,n}=(\mu_{i,n},g_{i,n})$: $\mu_{i,n}\in\mathbb{R}^{2}$ is a BEV center, and $g_{i,n}$ collects log-scale values and a planar unit heading vector. We write $f_{i}$ and $a_{i}$ for the features and available attributes of frame $i$, arranged in slot order. Hats on Gaussian features and attributes denote GSF predictions. Keeping latent features and available geometry together exposes scene content and spatial structure to the trajectory-conditioned querying in Sec. 3.3.

<!-- chunk {"id": "body-0017", "role": "body", "section": "Gaussian scene representation", "weight": 1.0} -->

Historical frames are encoded independently, and centers and headings are transformed into the ego frame at time $t$. The encoder reuses the same slot queries and initial anchors across frames. This provides fixed indices for temporal attention and regression without cross-frame matching, but does not guarantee persistent object identities.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Spatiotemporal forecasting", "weight": 1.0} -->

GSF embeds the historical scene tokens and adds $N_{q}$ learnable track queries. These queries are trained with auxiliary track supervision to provide object-level temporal information.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Spatiotemporal forecasting", "weight": 1.0} -->

The forecasting backbone contains $L$ Transformer blocks combining (i) temporal self-attention across frames at each Gaussian-slot and track-query index; (ii) spatial self-attention within each frame; (iii) deformable cross-attention to historical camera and LiDAR features; and (iv) cross-attention from future tokens to historical Gaussian and track representations.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Spatiotemporal forecasting", "weight": 1.0} -->

After the $L$ blocks, linear heads decode the future tokens into features and available geometric attributes as residuals relative to the current-frame slot: | | $\displaystyle\hat{f}_{t+j,n}$ | $\displaystyle=f_{t,n}+\Delta f_{j,n},$ | | \(2\) | | | $\displaystyle\hat{a}_{t+j,n}$ | $\displaystyle=a_{t,n}\oplus\Delta a_{j,n},$ | | | for $j=1,\ldots,N_{f}$. Feature updates apply to all slots, and attribute updates apply only to slots that carry both a center and geometric attributes. The operator $\oplus$ adds residuals to the centers and log-scales and normalizes the heading vector. The prediction heads are zero-initialized, so forecasting starts from a static copy of the current representation.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Forecast supervision", "weight": 1.0} -->

Following feature-space forecasting, we train GSF by distilling teacher tokens extracted from logged future sensors with the frozen encoder. Logged future ego poses are used only to align target geometry to the current ego frame and are not provided to GSF.

<!-- chunk {"id": "body-0022", "role": "body", "section": "Forecast supervision", "weight": 1.0} -->

The training objective is | | $\displaystyle\mathcal{L}_{\mathrm{GSF}}={}$ | $\displaystyle\sum_{j=1}^{N_{f}}\Big[\ell_{f}(\hat{f}_{t+j},f_{t+j})+\ell_{a}(\hat{a}_{t+j},a_{t+j})\Big]$ | | \(3\) | | | | $\displaystyle+\lambda_{\mathrm{trk}}\mathcal{L}_{\mathrm{trk}},$ | | | where $\ell_{f}$ aggregates token-feature smooth-$\ell_{1}$ losses over all slots, while $\ell_{a}$ combines weighted center and geometry smooth-$\ell_{1}$ losses over corresponding slots with available predicted and teacher attributes. Unhatted future features and attributes are teacher targets.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Forecast supervision", "weight": 1.0} -->

GSF predicts the representation that will be used directly by the planner, without decoding future images or occupancy. $\mathcal{L}_{\mathrm{trk}}$ provides auxiliary supervision from annotated tracks, weighted by $\lambda_{\mathrm{trk}}\geq 0$. After pretraining, GSF is frozen. Track queries remain internal forecasting states of GSF at inference and are not passed to the planner.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Shared scene memory", "weight": 1.0} -->

For $i\in\mathcal{I}_{\mathrm{f}}$, they denote GSF predictions. Each scene token is embedded as where $\mathrm{Proj}_{\eta}$ applies layer normalization and a linear projection. The learned type embedding $\chi_{n}$ indicates whether slot $n$ carries geometry. The geometric embedding $h_{i,n}=\rho\big(\gamma(\bar{\mu}_{i,n}),\gamma(\bar{g}_{i,n})\big)$ uses an MLP $\rho$ and sinusoidal encodings $\gamma$. Relative time $\delta_{i}=(i-t)\Delta t$ in seconds is encoded by the fixed sinusoidal function $\gamma_{\mathrm{time}}$. All terms in Eq. have dimension $D$.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Predictive trajectory generator", "weight": 1.0} -->

PTG uses a Transformer decoder whose planning query attends to $\mathcal{Z}$, conditioning candidate generation on both observations and predicted scene evolution. Additional agent queries receive an auxiliary detection loss. The nominal-control predictor $\pi_{\theta}$ uses a $\tanh$ head to produce $c_{\theta}=\pi_{\theta}(\mathcal{Z})\in^{T\times 2}$. An affine map $\mathcal{U}$ acts at each step to produce bounded physical controls $u_{j}=(\alpha_{j},\kappa_{j})$, denoting acceleration and path curvature. The differentiable planar kinematic rollout $\mathrm{Roll}$ maps this control sequence to a trajectory from the current ego pose and speed $v_{0}$. As in differentiable motion planning, the control-to-trajectory mapping allows trajectory-level gradients to reach the controls (refer to Sec. 3.4).

<!-- chunk {"id": "body-0026", "role": "body", "section": "Predictive trajectory generator", "weight": 1.0} -->

PTG generates candidates by perturbing the normalized controls: | | $\displaystyle c^{(k)}$ | $\displaystyle=\operatorname{clip}_{}\big(c_{\theta}+\sigma_{k}\epsilon_{k}\big),$ | | \(5\) | | | $\displaystyle\tau_{k}$ | $\displaystyle=\mathrm{Roll}\big(\mathcal{U}(c^{(k)});v_{0}\big).$ | | | Here $\epsilon_{k}\in\mathbb{R}^{T\times 2}$ is a control perturbation, and its scale $\sigma_{k}\geq 0$ cycles through a predefined set across candidates. The nominal plan is retained with $\epsilon_{1}=0$. These candidates explore local variations in speed and curvature for the evaluation by LSP.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Latent simulator proxy", "weight": 1.0} -->

An interaction may remain informative even when its predicted location or timing is inaccurate. LSP therefore evaluates each candidate by gathering evidence across locations and times from the shared Gaussian memory. Following simulator-supervised ^††^ The following "simulator" refers to the official (E)PDM-Scorer operating on ground truth, not our Latent Simulator Proxy (LSP). trajectory scoring, LSP maps the retrieved information to planning sub-scores.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Waypoint queries", "weight": 1.0} -->

For a candidate $\tau$, we omit its index $k$ from the query notation. We encode each waypoint's position, heading, and time to make retrieval depend on the motion being evaluated: where $\omega$ is an MLP, $j=1,\ldots,T$, and $\gamma_{\mathrm{time}}$ is shared with Eq.. A learnable summary query $q_{0}$ aggregates trajectory-level information.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Trajectory-based Gaussian querying", "weight": 1.0} -->

LSP contextualizes the scene memory once per scene by alternating self-attention within frames and across all frames, giving $\tilde{\mathcal{Z}}$ with tokens $\tilde{z}_{i,n}$. All candidates query this same contextualized memory. Each candidate's queries attend to one another and cross-attend to $\tilde{\mathcal{Z}}$, with access to all historical and predicted tokens.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Trajectory-based Gaussian querying", "weight": 1.0} -->

With $p_{j}^{xy}=(x_{j},y_{j})^{\top}$ and the planar rotation $R(\psi_{j})$, the learned per-head map $b$ receives the Gaussian center expressed in the frame of waypoint $j$. It returns a scalar bias sampled bilinearly with zero padding. For the summary query and tokens without a center, including the ego-status token, only the dot-product term is used. A softmax over all $N_{Z}$ memory tokens produces attention weights. The bias uses Gaussian geometry as a soft spatial cue while keeping information at other locations and times accessible.

<!-- chunk {"id": "body-0031", "role": "body", "section": "Trajectory scoring", "weight": 1.0} -->

After query self- and cross-attention, a linear head followed by a sigmoid maps the output summary query to one sub-score per simulator metric, forming $\hat{\mathbf{s}}(\tau,\mathcal{Z})=(\hat{s}_{m}(\tau,\mathcal{Z}))_{m\in\mathcal{M}}$ with entries in $$. The LSP score is where $\mathcal{M}$ is the benchmark-specific metric set and $\Phi$ is the fixed score aggregation rule. The sub-scores assess aspects such as collision avoidance, driving-rule compliance, progress, and comfort. The highest-scoring candidate is selected. Neither future sensor observations nor simulator evaluations are needed at inference.

<!-- chunk {"id": "body-0032", "role": "body", "section": "Prediction-guided training", "weight": 1.0} -->

The GaussianFusion encoder and pretrained GSF remain frozen during planner training, while the memory embedding $\mathcal{E}_{\eta}$ is trained jointly with PTG and LSP. We first initialize PTG with an $\ell_{1}$ behavior-cloning (BC) loss and its auxiliary detection loss. Training then alternates between collecting simulator-scored candidates and optimizing on an accumulated buffer. LSP is warmed up before its scores are used to optimize PTG.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Simulator feedback", "weight": 1.0} -->

For each training scene indexed by $\nu$, the simulator scores the nominal plan and its perturbations against the logged future, yielding a sub-score vector $\mathbf{s}=(s_{m})_{m\in\mathcal{M}}$ with entries in $$. The buffer $\mathcal{B}$ accumulates records $(\nu,\tau,\mathbf{s})$ across rounds. We write $\mathcal{B}_{\nu}$ for the trajectories buffered for scene $\nu$, and $S_{\nu}(\tau)=\Phi(\mathbf{s})$ for the aggregate simulator score in the corresponding record.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Simulator feedback", "weight": 1.0} -->

World4Drive ICCV’25 [a] EPDMS scores are computed using the corrected official implementation; see the official repository of for details. [b] The results are reported in CoWorld-VLA Table 1: NAVSIM v1 and v2 open-loop results. C: camera; L: LiDAR. Higher is better for all metrics. ”–” denotes unreported results.

<!-- chunk {"id": "body-0035", "role": "body", "section": "Simulator feedback", "weight": 1.0} -->

Closed-loop ability scores Human Driver Reference MTDrive–SFT arXiv’26 MTDrive–mtGRPO arXiv’26 Table 2: NavSafe-∞ closed-loop results. Mean±std over three seeds. C: camera; L: LiDAR. Higher is better for all metrics.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Fitting LSP", "weight": 1.0} -->

The LSP objective is where $\mathcal{Z}_{\nu}$ is the scene memory of scene $\nu$ and $\mathrm{BCE}$ is binary cross-entropy with targets in $$. Inputs contain actual GSF predictions, not future teacher tokens, while targets come from simulator evaluation against the logged future. This pairing trains LSP to relate imperfect scene representations to planning utility using the same forecasting model at training and inference. $\mathcal{L}_{\mathrm{proxy}}$ then updates LSP and $\mathcal{E}_{\eta}$, and the auxiliary detection loss updates PTG and $\mathcal{E}_{\eta}$.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Updating PTG", "weight": 1.0} -->

$\lambda_{S},\lambda_{\mathrm{bc}}\geq 0$ weight proxy utility and behavior cloning, respectively, and $\tau_{\nu}^{+}$ is the highest-scoring buffered trajectory for scene $\nu$.

<!-- chunk {"id": "body-0038", "role": "body", "section": "Updating PTG", "weight": 1.0} -->

$\mathcal{L}_{\mathrm{gen}}$ is differentiated with respect to $\theta$ only: the LSP parameters are held fixed, and the scene memory is treated as a constant both as the input of PTG and as the context of LSP. The learned planning utility guides PTG through gradients of the waypoint encoding, relative-position bias, and kinematic rollout. The behavior-cloning term encourages proximity to the highest-scoring buffered trajectory, with $\lambda_{\mathrm{bc}}$ decaying over rounds.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Benchmarks and metrics", "weight": 1.0} -->

We train on NAVSIM navtrain and evaluate on navtest, using PDMS and EPDMS from the v1 and v2 metric suites. Closed-loop evaluation uses NavSafe-$\infty$, with 280 scenarios across 28 safety event types. In NavSafe-$\infty$, we report driving score, success rate, driving efficiency, comfort, and four category-level ability scores over three seeds.

<!-- chunk {"id": "body-0040", "role": "body", "section": "Implementation and training", "weight": 1.0} -->

The frozen Gaussian encoder processes images from three front cameras and LiDAR point clouds. GSF predicts eight future Gaussian representations over 4 s from four observations spanning 1.5 s. GSF is trained for 8 epochs with frozen-encoder targets. PTG receives 3 imitation-learning (IL) epochs followed by 20 planner-training rounds. NAVSIM's PDM scorer supervises LSP, which guides PTG optimization with behavior-cloning regularization.

<!-- chunk {"id": "body-0041", "role": "body", "section": "NAVSIM", "weight": 1.0} -->

In Table 1, the full model reaches 93.9 PDMS and 91.3 EPDMS. The final PDMS exceeds RAP-DINO, the second best model in v1, by 0.1. EPDMS exceeds GeoWorldAD by 0.9. It is worth highlighting that the final PDMS exceeds GaussianFusion by 1.9, as our GaussPilot borrows its Gaussian encoder. This implies that our design can enhance Gaussian-based planners by leveraging future prediction.

<!-- chunk {"id": "body-0042", "role": "body", "section": "NavSafe-$\\infty$", "weight": 1.0} -->

GaussPilot also runs on NavSafe-$\infty$ to evaluate its closed-loop performance. In Table 2, GaussPilot achieves $71.92\pm 1.18$ DS and $57.71\pm 1.79\%$ SR, both of which are the highest among comparable policies. It also achieves the highest scores in all four closed-loop abilities, demonstrating leading closed-loop performance. [c] Imitation Planner: an imitation-only PTG plus 63 perturbations [d] GaussianFusion Proposal: original 64 proposals from GaussianFusion [e] LSP-Optimized Planner: zero-initialized trajectories refined by gradient ascent on the LSP score. Table 3: Component ablation. When PTG is removed, we evaluate three alternative trajectory generation strategies. Δ denotes the PDMS difference relative to the full model.

<!-- chunk {"id": "body-0043", "role": "body", "section": "Robustness", "weight": 1.0} -->

We compare four scoring variants that use Gaussian or BEV future representations, with or without historical Gaussian tokens. For a fair comparison, BEV features are constructed from the same future Gaussian tokens, and all variants evaluate the same set of 64 candidate trajectories. We investigate GaussPilot's robustness to imperfect predictions through controlled perturbations, naturally occurring forecast errors, and qualitative examples, respectively.

<!-- chunk {"id": "body-0044", "role": "body", "section": "Controlled perturbations", "weight": 1.0} -->

Fig. 3 shows that GaussPilot consistently maintains the highest PDMS across all error types and severity levels tested. Historical evidence is particularly beneficial under false positives. With the most severe perturbations, the full model achieves 94.82 PDMS, compared with 89.60 for future-only Gaussian querying. Gaussian querying also outperforms the BEV-based alternative when both retain historical observations, shown by 95.24 *vs*. 92.13 PDMS at a 75% missed-detection rate. The results support the contributions of historical evidence and the Gaussian querying to robust candidate selection.

<!-- chunk {"id": "body-0045", "role": "body", "section": "Natural forecast errors", "weight": 1.0} -->

GaussPilot's advantage persists with actual GSF predictions as shown in Fig. 4. GaussPilot achieves the highest PDMS across all forecast-quality groups under both accuracy measures. Even in the poorest-quality groups, it exceeds the strongest alternative by 1.85 and 0.79 PDMS, respectively. The results highlight querying Gaussian futures can effectively support robust planning despite imperfect future predictions.

<!-- chunk {"id": "body-0046", "role": "body", "section": "Ablation studies", "weight": 1.0} -->

Table 3 shows that removing GSF reduces PDMS from 93.9 to 92.3, while removing LSP yields 87.0. This highlights the importance of a risk-aware LSP when choosing a trajectory. Replacing PTG with an imitation planner, GaussianFusion proposals, or direct LSP-based optimization achieves 91.1, 91.0, and 90.9, respectively. These results validate the complementary contributions of future prediction, candidate generation, and trajectory evaluation.

<!-- chunk {"id": "body-0047", "role": "body", "section": "Conclusion", "weight": 1.5} -->

We presented GaussPilot, a planning framework that combines observed Gaussian representations with a shared forecast of future scene features and geometry. Candidate trajectories query this memory through full spatiotemporal attention, and simulator-supervised trajectory evaluation guides both generator optimization and candidate selection. The final model achieves top-ranking performance among the compared methods on both open- and closed-loop benchmarks. GaussPilot supports planning directly from Gaussian scene forecasts without decoding future occupancy maps. Its reliability remains dependent on the forecast and learned evaluator.

<!-- chunk {"id": "body-0048", "role": "body", "section": "Limitations", "weight": 1.5} -->

Although GaussPilot achieves strong overall planning scores, it relies on the reward learned by LSP, and we observe that optimization continuously balances different sub-metrics to improve the overall objective, *e.g*. trading off collision-related metrics against ego progress. This suggests that a single fixed reward may not fully capture the diverse driving objectives required across different scenarios. A promising future direction is to move toward an agentic, multi-model framework, where specialized models or policies can be orchestrated under different driving modes and objectives while retaining an end-to-end decision pipeline.
