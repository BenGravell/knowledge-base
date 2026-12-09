<!-- arxiv-full-text:v1 {"arxiv_id": "2612.05215", "source": "arxiv-html"} -->

## Introduction

Figure 1: Planning with imperfect predictions. GaussPilot uses trajectory-conditioned Gaussian querying over both historical observations and future predictions. Compared to a future-BEV baseline that relies more heavily on predicted futures, GaussPilot achieves more robust planning performance across different types and severities of prediction errors, as shown by the PDMS results.

End-to-end autonomous driving systems often anticipate how the surrounding environment may evolve based on raw sensor inputs, such as camera images and LiDAR point clouds, before planning the ego vehicle's next motion. Future prediction provides a natural way to make such information available. Recent studies have leveraged world models to improve driving through future feature prediction, or to evaluate candidate trajectories using predicted bird's-eye-view (BEV) states. These approaches establish a useful connection between forecasting and planning, where information about future scene evolution can support decisions made from current observations.

However, using the predicted future information to enhance the planning remains challenging when there are errors in the predictions. Over-reliance on imperfect predictions tends to make a model have incorrect assessments of potential collisions and free space, hence negatively affecting trajectory planning and selection. This limitation motivates us to design an interface that allows the planner to integrate future information from different locations and times in a robust way. By attending to both future predictions and actual observations, the planner can still benefit from future information even when the predictions are spatially and temporally imperfect.

Gaussian representations provide a natural basis for this interface. An explicit Gaussian associates a learned feature with a spatial center and extent, making geometric information available alongside latent scene content. GaussianFusion has demonstrated how such representations can integrate multi-sensor observations and support trajectory refinement. We build on this Gaussian representation to expose predicted scene evolution through trajectory-conditioned queries. The focus is on how candidates retrieve spatial and temporal evidence from a shared forecast.

We introduce GaussPilot, an end-to-end driving framework that plans by querying history and future Gaussian scene representations. Given a short observation history encoded by a frozen GaussianFusion encoder, our *Gaussian Scene Forecaster* (GSF) predicts future Gaussian features, which are then combined with observed Gaussians to form a shared scene memory. A *Predictive Trajectory Generator* (PTG) proposes candidate trajectories, while a *Latent Simulator Proxy* (LSP) evaluates them by querying this memory conditioned on each trajectory. This allows each trajectory to access reliable information from history and predicted representations across different locations and times, even when future predictions are imperfect, as shown in Fig. 1. The scene forecast is computed only once and shared across candidates, enabling trajectory evaluation directly in feature space without decoding future occupancy maps. We evaluate GaussPilot on open-loop NAVSIM and closed-loop NavSafe-$\infty$, achieving 93.9 PDMS on NAVSIM v1, 91.3 EPDMS on NAVSIM v2, and 71.92 Driving Score with a 57.71% Success Rate on NavSafe-$\infty$, demonstrating leading performance across both evaluation settings.

Contributions. Our contributions are threefold: (*i*) we introduce GaussPilot, an end-to-end driving framework that predicts future Gaussian scene representations and uses them alongside current observations for trajectory generation and evaluation; (*ii*) we develop a trajectory-conditioned Gaussian querying mechanism that allows the planner to gather information from different spatial locations and prediction times. We demonstrate that this approach enables effective planning even when future predictions are imperfect; and (*iii*) we show that GaussPilot achieves leading performance on both open-loop NAVSIM and closed-loop NavSafe-$\infty$ benchmarks, demonstrating the effectiveness of future-aware Gaussian-based planning.

## Related work

### End-to-end planning and trajectory scoring

End-to-end planners map sensor observations directly to future ego trajectories. Early methods regress the ego trajectory from a learned scene representation, often supervised with intermediate perception and prediction tasks such as detection, mapping, and motion forecasting. Since several trajectories can be reasonable in the same scene, later methods produce multiple candidates, either by predicting a distribution over a discrete trajectory vocabulary or by generating trajectories with diffusion and flow-matching models. Selecting among candidates is commonly done by scoring each trajectory. Such evaluations use either rule-based scores computed by forward-simulating each proposal or scorers trained to predict simulator-based metrics. Another line of work optimizes trajectory generators with reinforcement learning, using rewards derived from simulator scores. Our LSP learns to estimate simulator-based planning scores from observed and predicted Gaussian scene features, using candidate trajectories as queries. It guides PTG optimization and compares candidates at inference.

### World models for planning

World models predict how a driving scene evolves and have been used to inform planning through several representations. Some image- and video-based world models predict future camera observations jointly with ego trajectories, while others use them to compare driving maneuvers with image-based rewards or as auxiliary supervision and intermediate reasoning for vision-language-action planners. Occupancy-based world models forecast 3D semantic occupancy, which can be predicted jointly with ego motion or conditioned on ego actions and evaluated with occupancy-based planning costs, while recent tokenizers improve the efficiency of long-horizon occupancy forecasting. Other methods predict future scene features without decoding them into images or occupancy. Latent world models predict future features from current features and ego trajectories as a self-supervised objective, and BEV world models predict future BEV features that are used to refine or evaluate candidate trajectories. Closest to our LSP, WoTE rolls out a future BEV state for every candidate trajectory and scores each candidate from these states with a reward model trained on simulator scores, and World4Drive similarly predicts a separate future latent for each driving intention before selecting a trajectory. These candidate-conditioned approaches associate different trajectories or intentions with separate future predictions. GaussPilot predicts a Gaussian future shared by all candidates, and evaluates each trajectory through attention over observed and predicted scene tokens without decoding future images, occupancy, or a dense BEV grid.

### Gaussian representations for driving

Gaussian primitives have emerged as a sparse, spatially structured alternative to dense voxel and BEV grids for representing driving scenes. For perception, semantic Gaussians refined from camera or LiDAR features are converted into 3D occupancy, and differentiable splatting is used to build BEV features or to provide rendering-based supervision. Per-scene 3DGS reconstructions of driving logs also serve as sensor simulators for closed-loop evaluation and reinforcement learning. Beyond single frames, several works model how Gaussian scenes evolve over time: they propagate historical Gaussians for streaming occupancy, forecast future occupancy and motion with Gaussian world models, or pre-train Gaussian-centric latent world models. A smaller set of methods plans from Gaussians directly, using forecast Gaussian flows, jointly learned Gaussian simulators, or a cascade planning head that queries current-frame Gaussians. GaussPilot forecasts the planar Gaussians of a frozen encoder, including their features, centers, scales, and orientations, as residual updates. It keeps the forecast as a shared token representation and evaluates candidate trajectories through spatiotemporal attention over observed and predicted Gaussian features.

Figure 2: Overview of GaussPilot. A frozen encoder extracts historical Gaussian representations, and GSF forecasts future features and spatial attributes. PTG generates candidate trajectories from their shared scene memory. LSP uses waypoint queries to gather evidence across locations and times, predicts simulator sub-scores, and selects a trajectory. Teacher tokens encoded from future sensors supervise GSF during training. Simulator feedback trains LSP and guides PTG optimization.

## Method

GaussPilot uses predicted scene evolution to inform planning while retaining evidence from observed history. A Gaussian Scene Forecaster (GSF) predicts future Gaussian tokens, which are combined with historical tokens into a shared scene memory. A Predictive Trajectory Generator (PTG) proposes candidate trajectories from this memory, and a Latent Simulator Proxy (LSP) evaluates them through trajectory-conditioned queries. These queries gather evidence across locations and times, so that useful information in imperfect forecasts remains accessible alongside actual observations.

As shown in Fig. 2, at frame $t$, GaussPilot receives historical sensor observations $o_{t-N_{p}:t}$, the corresponding ego poses, and the current ego status $s_{t}$. The history contains $N_{p}$ preceding frames and the current frame, while $N_{f}$ future frames define the planning horizon, with consecutive frames $\Delta t$ apart. The output is a trajectory $\tau=(p_{1},\ldots,p_{T})\in\mathbb{R}^{T\times 3}$, where $p_{j}=(x_{j},y_{j},\psi_{j})$ gives planar position and heading in the current ego frame at step $t+j$, for $j=1,\ldots,T$ and $T=N_{f}$. The framework is summarized as | | $\displaystyle\hat{\mathcal{G}}_{t+1:t+N_{f}}$ | $\displaystyle=\mathrm{GSF}_{\phi}(\mathcal{H}_{t}),$ | | \(1\) | | | $\displaystyle\mathcal{Z}$ | $\displaystyle=\mathcal{E}_{\eta}\big(\mathcal{G}_{t-N_{p}:t},\hat{\mathcal{G}}_{t+1:t+N_{f}},s_{t}\big),$ | | | | | $\displaystyle\{\tau_{k}\}_{k=1}^{K}$ | $\displaystyle=\mathrm{PTG}_{\theta}(\mathcal{Z};v_{0}),$ | | | | | $\displaystyle\hat{\tau}$ | $\displaystyle=\arg\max_{\tau\in\{\tau_{k}\}_{k=1}^{K}}\hat{S}_{\xi}(\tau,\mathcal{Z}),$ | | | where $K$ is the number of candidates, $\hat{\tau}$ is the selected trajectory, and $v_{0}$ is the current speed. $\mathcal{H}_{t}$ collects historical Gaussian tokens, sensor features, and ego information. $\mathcal{E}_{\eta}$ constructs the shared scene memory. $\hat{S}_{\xi}$ is the LSP score. The parameter groups $\phi,\eta,\theta,\xi$ belong to GSF, the memory embedding, PTG, and LSP, respectively.

### Gaussian scene forecaster

### Gaussian scene representation

The frozen GaussianFusion encoder represents each frame $i$ as a set $\mathcal{G}_{i}$ of $N$ Gaussian tokens, indexed by slots $n=1,\ldots,N$. Each token carries a feature $f_{i,n}$. Its geometric attributes, when available, are $a_{i,n}=(\mu_{i,n},g_{i,n})$: $\mu_{i,n}\in\mathbb{R}^{2}$ is a BEV center, and $g_{i,n}$ collects log-scale values and a planar unit heading vector. We write $f_{i}$ and $a_{i}$ for the features and available attributes of frame $i$, arranged in slot order. Hats on Gaussian features and attributes denote GSF predictions. Keeping latent features and available geometry together exposes scene content and spatial structure to the trajectory-conditioned querying in Sec. 3.3.

Historical frames are encoded independently, and centers and headings are transformed into the ego frame at time $t$. The encoder reuses the same slot queries and initial anchors across frames. This provides fixed indices for temporal attention and regression without cross-frame matching, but does not guarantee persistent object identities.

### Spatiotemporal forecasting

GSF embeds the historical scene tokens and adds $N_{q}$ learnable track queries. These queries are trained with auxiliary track supervision to provide object-level temporal information.

The forecasting backbone contains $L$ Transformer blocks combining (i) temporal self-attention across frames at each Gaussian-slot and track-query index; (ii) spatial self-attention within each frame; (iii) deformable cross-attention to historical camera and LiDAR features; and (iv) cross-attention from future tokens to historical Gaussian and track representations.

After the $L$ blocks, linear heads decode the future tokens into features and available geometric attributes as residuals relative to the current-frame slot: | | $\displaystyle\hat{f}_{t+j,n}$ | $\displaystyle=f_{t,n}+\Delta f_{j,n},$ | | \(2\) | | | $\displaystyle\hat{a}_{t+j,n}$ | $\displaystyle=a_{t,n}\oplus\Delta a_{j,n},$ | | | for $j=1,\ldots,N_{f}$. Feature updates apply to all slots, and attribute updates apply only to slots that carry both a center and geometric attributes. The operator $\oplus$ adds residuals to the centers and log-scales and normalizes the heading vector. The prediction heads are zero-initialized, so forecasting starts from a static copy of the current representation.

### Forecast supervision

Following feature-space forecasting, we train GSF by distilling teacher tokens extracted from logged future sensors with the frozen encoder. Logged future ego poses are used only to align target geometry to the current ego frame and are not provided to GSF. The training objective is | | $\displaystyle\mathcal{L}_{\mathrm{GSF}}={}$ | $\displaystyle\sum_{j=1}^{N_{f}}\Big[\ell_{f}(\hat{f}_{t+j},f_{t+j})+\ell_{a}(\hat{a}_{t+j},a_{t+j})\Big]$ | | \(3\) | | | | $\displaystyle+\lambda_{\mathrm{trk}}\mathcal{L}_{\mathrm{trk}},$ | | | where $\ell_{f}$ aggregates token-feature smooth-$\ell_{1}$ losses over all slots, while $\ell_{a}$ combines weighted center and geometry smooth-$\ell_{1}$ losses over corresponding slots with available predicted and teacher attributes. Unhatted future features and attributes are teacher targets. GSF predicts the representation that will be used directly by the planner, without decoding future images or occupancy. $\mathcal{L}_{\mathrm{trk}}$ provides auxiliary supervision from annotated tracks, weighted by $\lambda_{\mathrm{trk}}\geq 0$. After pretraining, GSF is frozen. Track queries remain internal forecasting states of GSF at inference and are not passed to the planner.

### Shared scene memory

To retain observed evidence while using predicted scene changes, $\mathcal{E}_{\eta}$ embeds historical and forecast tokens into a common space of width $D$. We denote the history and future frame indices by $\mathcal{I}_{\mathrm{h}}=\{t-N_{p},\ldots,t\}$ and $\mathcal{I}_{\mathrm{f}}=\{t+1,\ldots,t+N_{f}\}$, with $\mathcal{I}=\mathcal{I}_{\mathrm{h}}\cup\mathcal{I}_{\mathrm{f}}$. For $i\in\mathcal{I}_{\mathrm{h}}$, $\bar{f}_{i,n}$ and $\bar{a}_{i,n}=(\bar{\mu}_{i,n},\bar{g}_{i,n})$ denote observed features and available attributes. For $i\in\mathcal{I}_{\mathrm{f}}$, they denote GSF predictions. Each scene token is embedded as where $\mathrm{Proj}_{\eta}$ applies layer normalization and a linear projection. The learned type embedding $\chi_{n}$ indicates whether slot $n$ carries geometry. The geometric embedding $h_{i,n}=\rho\big(\gamma(\bar{\mu}_{i,n}),\gamma(\bar{g}_{i,n})\big)$ uses an MLP $\rho$ and sinusoidal encodings $\gamma$. Relative time $\delta_{i}=(i-t)\Delta t$ in seconds is encoded by the fixed sinusoidal function $\gamma_{\mathrm{time}}$. All terms in Eq. have dimension $D$. Stacking $z_{i,n}$ for $i\in\mathcal{I}$ and $n=1,\ldots,N$, together with one ego-status embedding $z_{\mathrm{ego}}$, gives $\mathcal{Z}\in\mathbb{R}^{N_{Z}\times D}$, where $N_{Z}=(N_{p}+1+N_{f})N+1$.

### Predictive trajectory generator

PTG uses a Transformer decoder whose planning query attends to $\mathcal{Z}$, conditioning candidate generation on both observations and predicted scene evolution. Additional agent queries receive an auxiliary detection loss. The nominal-control predictor $\pi_{\theta}$ uses a $\tanh$ head to produce $c_{\theta}=\pi_{\theta}(\mathcal{Z})\in^{T\times 2}$. An affine map $\mathcal{U}$ acts at each step to produce bounded physical controls $u_{j}=(\alpha_{j},\kappa_{j})$, denoting acceleration and path curvature. The differentiable planar kinematic rollout $\mathrm{Roll}$ maps this control sequence to a trajectory from the current ego pose and speed $v_{0}$. As in differentiable motion planning, the control-to-trajectory mapping allows trajectory-level gradients to reach the controls (refer to Sec. 3.4).

PTG generates candidates by perturbing the normalized controls: | | $\displaystyle c^{(k)}$ | $\displaystyle=\operatorname{clip}_{}\big(c_{\theta}+\sigma_{k}\epsilon_{k}\big),$ | | \(5\) | | | $\displaystyle\tau_{k}$ | $\displaystyle=\mathrm{Roll}\big(\mathcal{U}(c^{(k)});v_{0}\big).$ | | | Here $\epsilon_{k}\in\mathbb{R}^{T\times 2}$ is a control perturbation, and its scale $\sigma_{k}\geq 0$ cycles through a predefined set across candidates. The nominal plan is retained with $\epsilon_{1}=0$. These candidates explore local variations in speed and curvature for the evaluation by LSP.

### Latent simulator proxy

An interaction may remain informative even when its predicted location or timing is inaccurate. LSP therefore evaluates each candidate by gathering evidence across locations and times from the shared Gaussian memory. Following simulator-supervised ^††^ The following "simulator" refers to the official (E)PDM-Scorer operating on ground truth, not our Latent Simulator Proxy (LSP). trajectory scoring, LSP maps the retrieved information to planning sub-scores.

### Waypoint queries

For a candidate $\tau$, we omit its index $k$ from the query notation. We encode each waypoint's position, heading, and time to make retrieval depend on the motion being evaluated: where $\omega$ is an MLP, $j=1,\ldots,T$, and $\gamma_{\mathrm{time}}$ is shared with Eq.. A learnable summary query $q_{0}$ aggregates trajectory-level information.

### Trajectory-based Gaussian querying

LSP contextualizes the scene memory once per scene by alternating self-attention within frames and across all frames, giving $\tilde{\mathcal{Z}}$ with tokens $\tilde{z}_{i,n}$. All candidates query this same contextualized memory. Each candidate's queries attend to one another and cross-attend to $\tilde{\mathcal{Z}}$, with access to all historical and predicted tokens. For one attention head, with its index omitted, the logit between waypoint query $q_{j}$ and a Gaussian token $(i,n)$ with an available center is | | $\displaystyle e_{j,(i,n)}={}$ | $\displaystyle\frac{(W_{Q}q_{j})^{\top}(W_{K}\tilde{z}_{i,n})}{\sqrt{d}}$ | | \(7\) | | | | $\displaystyle+b\!\left(R(\psi_{j})^{\top}(\bar{\mu}_{i,n}-p_{j}^{xy})\right),$ | | | where $q_{j}$ denotes the current query state at this attention block, $W_{Q},W_{K}\in\mathbb{R}^{d\times D}$ are learned projections, and $d$ is the per-head query/key width. With $p_{j}^{xy}=(x_{j},y_{j})^{\top}$ and the planar rotation $R(\psi_{j})$, the learned per-head map $b$ receives the Gaussian center expressed in the frame of waypoint $j$. It returns a scalar bias sampled bilinearly with zero padding. For the summary query and tokens without a center, including the ego-status token, only the dot-product term is used. A softmax over all $N_{Z}$ memory tokens produces attention weights. The bias uses Gaussian geometry as a soft spatial cue while keeping information at other locations and times accessible.

### Trajectory scoring

After query self- and cross-attention, a linear head followed by a sigmoid maps the output summary query to one sub-score per simulator metric, forming $\hat{\mathbf{s}}(\tau,\mathcal{Z})=(\hat{s}_{m}(\tau,\mathcal{Z}))_{m\in\mathcal{M}}$ with entries in $$. The LSP score is where $\mathcal{M}$ is the benchmark-specific metric set and $\Phi$ is the fixed score aggregation rule. The sub-scores assess aspects such as collision avoidance, driving-rule compliance, progress, and comfort. The highest-scoring candidate is selected. Neither future sensor observations nor simulator evaluations are needed at inference.

### Prediction-guided training

The GaussianFusion encoder and pretrained GSF remain frozen during planner training, while the memory embedding $\mathcal{E}_{\eta}$ is trained jointly with PTG and LSP. We first initialize PTG with an $\ell_{1}$ behavior-cloning (BC) loss and its auxiliary detection loss. Training then alternates between collecting simulator-scored candidates and optimizing on an accumulated buffer. LSP is warmed up before its scores are used to optimize PTG.

### Simulator feedback

For each training scene indexed by $\nu$, the simulator scores the nominal plan and its perturbations against the logged future, yielding a sub-score vector $\mathbf{s}=(s_{m})_{m\in\mathcal{M}}$ with entries in $$. The buffer $\mathcal{B}$ accumulates records $(\nu,\tau,\mathbf{s})$ across rounds. We write $\mathcal{B}_{\nu}$ for the trajectories buffered for scene $\nu$, and $S_{\nu}(\tau)=\Phi(\mathbf{s})$ for the aggregate simulator score in the corresponding record.

World4Drive ICCV’25 [a] EPDMS scores are computed using the corrected official implementation; see the official repository of for details. [b] The results are reported in CoWorld-VLA Table 1: NAVSIM v1 and v2 open-loop results. C: camera; L: LiDAR. Higher is better for all metrics. ”–” denotes unreported results.

Closed-loop ability scores Human Driver Reference MTDrive–SFT arXiv’26 MTDrive–mtGRPO arXiv’26 Table 2: NavSafe-∞ closed-loop results. Mean±std over three seeds. C: camera; L: LiDAR. Higher is better for all metrics.

### Fitting LSP

The LSP objective is where $\mathcal{Z}_{\nu}$ is the scene memory of scene $\nu$ and $\mathrm{BCE}$ is binary cross-entropy with targets in $$. Inputs contain actual GSF predictions, not future teacher tokens, while targets come from simulator evaluation against the logged future. This pairing trains LSP to relate imperfect scene representations to planning utility using the same forecasting model at training and inference. $\mathcal{L}_{\mathrm{proxy}}$ then updates LSP and $\mathcal{E}_{\eta}$, and the auxiliary detection loss updates PTG and $\mathcal{E}_{\eta}$.

### Updating PTG

PTG is updated through the LSP score of its nominal plan $\tau_{\theta}=\mathrm{Roll}\big(\mathcal{U}(\pi_{\theta}(\mathcal{Z}_{\nu}));v_{0}\big)$: | | $\displaystyle\mathcal{L}_{\mathrm{gen}}={}$ | $\displaystyle-\lambda_{S}\hat{S}_{\xi}(\tau_{\theta},\mathcal{Z}_{\nu})+\lambda_{\mathrm{bc}}\|\tau_{\theta}-\tau_{\nu}^{+}\|_{1},$ | | \(10\) | | | $\displaystyle\tau_{\nu}^{+}={}$ | $\displaystyle\arg\max_{\tau\in\mathcal{B}_{\nu}}S_{\nu}(\tau),$ | | | where $\lambda_{S},\lambda_{\mathrm{bc}}\geq 0$ weight proxy utility and behavior cloning, respectively, and $\tau_{\nu}^{+}$ is the highest-scoring buffered trajectory for scene $\nu$. $\mathcal{L}_{\mathrm{gen}}$ is differentiated with respect to $\theta$ only: the LSP parameters are held fixed, and the scene memory is treated as a constant both as the input of PTG and as the context of LSP. The learned planning utility guides PTG through gradients of the waypoint encoding, relative-position bias, and kinematic rollout. The behavior-cloning term encourages proximity to the highest-scoring buffered trajectory, with $\lambda_{\mathrm{bc}}$ decaying over rounds.

Figure 3: Candidate selection under controlled prediction errors. Future tokens are extracted from logged future sensor frames by the frozen encoder. We perturb vehicle and pedestrian representations with localization error, representation error, missed detections, or false positives, one error type at a time. All variants select from the same 64 candidates. Curves report mean NAVSIM v1 navtest PDMS over three seeds. Rightmost labels show the most severe level.

Figure 4: Planning across forecast-accuracy levels. Unlike Fig. 3, we use the actual future predictions generated by GSF rather than artificially injected errors. We divide the navtest scenes into four equal-size groups, from Best to Poor, based on prediction accuracy measured by Gaussian token latent features (left) and dynamic-object IoU within the critic region (right). All variants are evaluated on the same scene groups. Colors and markers follow Fig. 3.

Figure 5: Visual analysis. Each example shows the plan at t0 and logged camera frames with predicted BEVs over the next 4 s. Green and blue denote the selected plan and recorded human trajectory. Thin green curves at t0 show candidates. Orange Gaussians decode as vehicles, and black boxes denote ground truth agents. Δ is the highlighted vehicle’s longitudinal prediction error. Positive values indicate predictions ahead of ground truth. Future images and occupancy decoding are used only for visualization.

## Experiments

### Setup

### Benchmarks and metrics

We train on NAVSIM navtrain and evaluate on navtest, using PDMS and EPDMS from the v1 and v2 metric suites. Closed-loop evaluation uses NavSafe-$\infty$, with 280 scenarios across 28 safety event types. In NavSafe-$\infty$, we report driving score, success rate, driving efficiency, comfort, and four category-level ability scores over three seeds.

### Implementation and training

The frozen Gaussian encoder processes images from three front cameras and LiDAR point clouds. GSF predicts eight future Gaussian representations over 4 s from four observations spanning 1.5 s. GSF is trained for 8 epochs with frozen-encoder targets. PTG receives 3 imitation-learning (IL) epochs followed by 20 planner-training rounds. NAVSIM's PDM scorer supervises LSP, which guides PTG optimization with behavior-cloning regularization.

### Quantitative results

### NAVSIM

In Table 1, the full model reaches 93.9 PDMS and 91.3 EPDMS. The final PDMS exceeds RAP-DINO, the second best model in v1, by 0.1. EPDMS exceeds GeoWorldAD by 0.9. It is worth highlighting that the final PDMS exceeds GaussianFusion by 1.9, as our GaussPilot borrows its Gaussian encoder. This implies that our design can enhance Gaussian-based planners by leveraging future prediction.

### NavSafe-$\infty$

GaussPilot also runs on NavSafe-$\infty$ to evaluate its closed-loop performance. In Table 2, GaussPilot achieves $71.92\pm 1.18$ DS and $57.71\pm 1.79\%$ SR, both of which are the highest among comparable policies. It also achieves the highest scores in all four closed-loop abilities, demonstrating leading closed-loop performance. [c] Imitation Planner: an imitation-only PTG plus 63 perturbations [d] GaussianFusion Proposal: original 64 proposals from GaussianFusion [e] LSP-Optimized Planner: zero-initialized trajectories refined by gradient ascent on the LSP score. Table 3: Component ablation. When PTG is removed, we evaluate three alternative trajectory generation strategies. Δ denotes the PDMS difference relative to the full model.

### Robustness

We compare four scoring variants that use Gaussian or BEV future representations, with or without historical Gaussian tokens. For a fair comparison, BEV features are constructed from the same future Gaussian tokens, and all variants evaluate the same set of 64 candidate trajectories. We investigate GaussPilot's robustness to imperfect predictions through controlled perturbations, naturally occurring forecast errors, and qualitative examples, respectively.

### Controlled perturbations

Fig. 3 shows that GaussPilot consistently maintains the highest PDMS across all error types and severity levels tested. Historical evidence is particularly beneficial under false positives. With the most severe perturbations, the full model achieves 94.82 PDMS, compared with 89.60 for future-only Gaussian querying. Gaussian querying also outperforms the BEV-based alternative when both retain historical observations, shown by 95.24 *vs*. 92.13 PDMS at a 75% missed-detection rate. The results support the contributions of historical evidence and the Gaussian querying to robust candidate selection.

### Natural forecast errors

GaussPilot's advantage persists with actual GSF predictions as shown in Fig. 4. GaussPilot achieves the highest PDMS across all forecast-quality groups under both accuracy measures. Even in the poorest-quality groups, it exceeds the strongest alternative by 1.85 and 0.79 PDMS, respectively. The results highlight querying Gaussian futures can effectively support robust planning despite imperfect future predictions.

### Qualitative analysis

Figure 5 demonstrates GaussPilot's robustness against small, moderate, and large errors by showing car following and turning. Forecast errors are small in the first example but reach 8.9 m in the final left-turn example. Despite the large error, the selected plan still follows the turn safely without colliding with the front vehicle. Together, these results support GaussPilot's robustness to imperfect future predictions through joint access to observed and predicted Gaussian representations.

### Ablation studies

Table 3 shows that removing GSF reduces PDMS from 93.9 to 92.3, while removing LSP yields 87.0. This highlights the importance of a risk-aware LSP when choosing a trajectory. Replacing PTG with an imitation planner, GaussianFusion proposals, or direct LSP-based optimization achieves 91.1, 91.0, and 90.9, respectively. These results validate the complementary contributions of future prediction, candidate generation, and trajectory evaluation.

## Conclusion

We presented GaussPilot, a planning framework that combines observed Gaussian representations with a shared forecast of future scene features and geometry. Candidate trajectories query this memory through full spatiotemporal attention, and simulator-supervised trajectory evaluation guides both generator optimization and candidate selection. The final model achieves top-ranking performance among the compared methods on both open- and closed-loop benchmarks. GaussPilot supports planning directly from Gaussian scene forecasts without decoding future occupancy maps. Its reliability remains dependent on the forecast and learned evaluator.

### Limitations

Although GaussPilot achieves strong overall planning scores, it relies on the reward learned by LSP, and we observe that optimization continuously balances different sub-metrics to improve the overall objective, *e.g*. trading off collision-related metrics against ego progress. This suggests that a single fixed reward may not fully capture the diverse driving objectives required across different scenarios. A promising future direction is to move toward an agentic, multi-model framework, where specialized models or policies can be orchestrated under different driving modes and objectives while retaining an end-to-end decision pipeline.
