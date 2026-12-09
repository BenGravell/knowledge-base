<!-- arxiv-full-text:v1 {"arxiv_id": "2610.06210", "source": "arxiv-html"} -->

## Introduction

Trajectory forecasting predicts agents' future motion from their observed histories, road context, and interactions with other agents. As an agent moves, the relevant lanes and neighboring agents change. Autoregressive forecasting can update this context after each predicted segment. The key design choice is what motion representation to pass to the next prediction step. We propose MoCAR (Motion-code Coordinate-aware AutoRegression) to learn continuous motion codes for this purpose. Each code captures local trajectory geometry and the reference-frame transition induced by the segment. Predicted codes directly condition subsequent steps, while decoded endpoints update the local scene context. We refer to this direct reuse of the prediction state as *clean autoregression*.

Learning a reusable motion unit poses three challenges. First, position, velocity, heading, and curvature vary continuously. The representation must preserve the small differences between nearby motions. Second, the same observed history can lead to different futures, such as going straight, turning, or yielding. Third, each predicted segment changes the position and heading used to query nearby lanes and agents. Unlike visual tokens that tile a fixed image grid, a motion token represents a *state transition*. It must describe local trajectory geometry and the relative pose change that establishes the next frame. MoCAR addresses these requirements with coordinate-aware continuous codes and separate rollout branches for multiple possible futures.

Existing forecasting methods use different prediction units and decoding pipelines (Figure 1). Vectorized and query-based encoder--decoder methods achieve strong forecasting performance. Many use goal candidates, motion queries, anchor-informed proposals, or refinement stages. DONUT unifies history encoding and future rollout in a decoder-only model. It updates the local frame along predicted segments, but each step still generates, refines, and re-embeds a trajectory segment. Proposal generation, refinement, and feedback re-encoding introduce additional computation. Task-specific decoding designs can also limit the reuse of learned motion representations across datasets and prediction horizons. MoCAR instead learns continuous motion codes that jointly represent local trajectory shape and the induced frame transition. Each predicted code directly conditions the next prediction, while decoding supplies the trajectory and the next scene anchor. Forecasting therefore follows a shared next-code prediction rule over reusable motion units, without feedback re-encoding or additional refinement.

We learn the motion codes with a variational autoencoder. Each trajectory segment is normalized using the position and heading of its endpoint. The code thus captures local motion geometry and the reference-frame transition induced by the segment. Following DONUT's history-conditioning strategy, codes from observed segments form a teacher-forced prefix. A shared causal predictor generates future codes using temporal memory, map context, and interactions among agents and modes. Learned mode embeddings initialize $K$ rollout branches for different future hypotheses. The tokenizer and de-tokenizer are pretrained for reconstruction and then jointly optimized with the forecaster. Weak KL regularization promotes a smooth code space, while latent alignment supervises predicted codes. This yields a single-stage decoder-only forecaster.

The learned code space also provides a reusable vocabulary of local state transitions. Endpoint normalization removes dependence on global position and orientation. This is useful for cross-dataset transfer, where observation and prediction horizons, coordinate conventions, and motion distributions can change. On Argoverse (AV) benchmarks, MoCAR achieves top-tier AV2 accuracy, strong AV2-to-AV1 zero-shot transfer, and improved performance on turn-heavy scenes. Controlled ablations examine code learning and direct code feedback. A matched-stride comparison also shows lower latency than the strong baseline DONUT.

Our contributions are summarized as follows: We introduce coordinate-aware continuous motion codes for trajectory segments. Each code represents local motion geometry and the reference-frame transition needed for the next scene update.

We formulate trajectory forecasting as persistent latent autoregression over these codes. To our knowledge, MoCAR is the first decoder-only trajectory forecaster to directly predict and reuse such codes. It requires no trajectory-space re-tokenization or additional refinement.

We demonstrate strong AV2 performance, AV2-to-AV1 zero-shot transfer, and gains on turn-heavy scenes. Controlled ablations examine the contributions of motion-code learning and persistent feedback. Matched-stride evaluation shows lower latency than the strong decoder-only baseline DONUT.

Our code is publicly available at

## Related Work

### Vectorized and query-based motion forecasting

Motion forecasting for autonomous driving has increasingly adopted vectorized scene representations. VectorNet, HiVT, HDGT, Wayformer, and QCNet model map-agent interactions using polylines, graphs, and attention. Query-based methods introduce intention localization, anchor-informed proposals, and decomposed query designs. Other approaches refine trajectory predictions with tube queries or adapt refinement to the scene. These methods use specialized queries, proposals, or refinement modules to generate future trajectories. MoCAR learns reusable local motion units and predicts them sequentially with a shared causal model. Each predicted unit directly conditions the next step as the scene context is updated.

### Autoregressive motion forecasting and simulation

MotionLM and Trajeglish model traffic through autoregressive prediction over discrete motion tokens. Both condition their motion decoders on encoded scene context. SMART uses discrete motion tokens with a decoder-only transformer for multi-agent simulation. BehaviorGPT uses a homogeneous autoregressive transformer and predicts trajectory patches. DONUT unifies history encoding and future rollout in a decoder-only forecasting model. Its proposer--refiner module generates trajectory segments. These segments update the local reference frame and are re-embedded as input for the next step. MoCAR directly predicts continuous motion codes and reuses them as the feedback state. Decoded endpoints provide the reference poses for subsequent scene updates. The rollout uses no trajectory-space re-tokenization or additional refinement.

### Motion tokenization and latent motion representations

Generative trajectory models include VAE-based latent-variable models. Other approaches use diffusion, normalizing flows, or flow matching. Many of these models generate a complete future trajectory or use a latent variable for the full prediction horizon. Discrete tokenization offers another way to represent motion. MoCAR learns continuous VAE-based codes for local trajectory segments. Each segment is normalized using the position and heading of its endpoint. Its code captures both local trajectory geometry and the reference-frame transition needed for the next scene update. This continuous representation is learned jointly with the predictor and directly reused during autoregressive rollout.

## Method

### Problem formulation

We consider a vectorized driving scene with $A$ agents and $M$ map elements. At timestep $t$, agent $i$ has state $\mathbf{x}_{i}^{t}=(\mathbf{p}_{i}^{t},\mathbf{v}_{i}^{t},\theta_{i}^{t},\gamma_{i})$. Here, $\mathbf{p}_{i}^{t}\in\mathbb{R}^{2}$ and $\mathbf{v}_{i}^{t}\in\mathbb{R}^{2}$ denote position and velocity. The heading is $\theta_{i}^{t}$, and $\gamma_{i}$ denotes the agent category. The observed history is $\mathbf{X}_{i}=\{\mathbf{x}_{i}^{t}\}_{t=1}^{T_{h}}$. The map contains vectorized elements $\mathcal{M}=\{L_{j}\}_{j=1}^{M}$. Each element contains sampled points and semantic attributes such as lane type or boundary type.

Given $\{\mathbf{X}_{i}\}_{i=1}^{A}$ and $\mathcal{M}$, the model predicts $K$ future trajectories $\hat{\mathbf{Y}}_{i}^{(k)}=\{(\hat{\mathbf{p}}_{i}^{t,k},\hat{\theta}_{i}^{t,k})\}_{t=T_{h}+1}^{T_{h}+T_{f}}$. Their probabilities $\{\pi_{i}^{(k)}\}_{k=1}^{K}$ satisfy $\sum_{k=1}^{K}\pi_{i}^{(k)}=1$. We represent motion as a sequence of local segments and forecast by autoregressive next-code prediction in a continuous latent space.

### Coordinate-aware continuous motion codes

We split each trajectory into segments of $P$ points with stride $S=P-1$. For segment index $c$, $\tau_{c}$ denotes the endpoint timestep. The segment of agent $i$ is $\mathcal{S}_{i,c}=\{(\mathbf{p}_{i}^{\tau_{c}-S+j},\theta_{i}^{\tau_{c}-S+j},\mathbf{v}_{i}^{\tau_{c}-S+j})\}_{j=0}^{P-1}$. Adjacent segments share one boundary point, as shown in Figure 2. Within each segment, we derive transition features including displacement, velocity direction, and heading change.

Each segment is represented in the local coordinate frame of its endpoint anchor $\mathbf{r}_{i,c}=(\mathbf{p}_{i}^{\tau_{c}},\theta_{i}^{\tau_{c}})$: Here, $R(\cdot)$ denotes the 2D rotation matrix and $\mathrm{wrap}(\cdot)$ maps angles to $-\pi,\pi)$. The endpoint lies at the origin, and the local $x$-axis follows its heading. The normalized segment retains its start pose relative to the endpoint. This relative pose specifies the translation and rotation between consecutive endpoint frames. The motion code therefore jointly represents local trajectory shape and the associated frame transition. This allows the same local motion pattern to be reused at different scene locations and orientations.

Figure 2: Coordinate-aware motion segment. Each local trajectory segment is normalized in the coordinate frame of its endpoint anchor and encoded as a continuous motion code. This code jointly represents local geometry and the induced frame transition, making it the autoregressive prediction unit in MoCAR.

We learn the motion-code space with a variational autoencoder. The encoder maps a normalized segment to a Gaussian distribution $q_{\phi}(\mathbf{z}_{i,c}\mid\tilde{\mathcal{S}}_{i,c})=\mathcal{N}(\boldsymbol{\mu}_{i,c},\mathrm{diag}(\boldsymbol{\sigma}_{i,c}^{2}))$. The decoder reconstructs the local segment as $\hat{\mathcal{S}}_{i,c}=D_{\psi}(\mathbf{z}_{i,c})$. We call $\mathbf{z}_{i,c}$ a *motion code*, or *token*. The *motion-code space* comprises the tokenizer, de-tokenizer, and their continuous latent representation. We use the deterministic encoder mean $\boldsymbol{\mu}_{i,c}$ for historical conditioning and ground-truth future targets in latent supervision.

Reconstruction pretraining teaches the tokenizer and de-tokenizer to preserve local motion geometry and frame transitions. During forecasting, the decoder receives predicted codes, which may differ from those produced by the encoder. Latent alignment supervises these predictions toward the encoded future segments, while weak KL regularization encourages a smooth motion-code space. Joint optimization then adapts this representation to forecasting. A smaller learning rate for the tokenizer and de-tokenizer helps preserve their learned reconstruction structure.

### Decoder-only motion-code autoregression

Figure 3: Decoder-only motion-code autoregression in MoCAR. Historical segments are tokenized into a teacher-forced motion-code prefix, and future prediction rolls out autoregressively in latent space. Mode embeddings separate latent rollout branches, while the predictor updates each branch using temporal, map, agent, and mode interactions before decoding the next segment and endpoint anchor. MoCAR therefore forecasts directly in code space, without trajectory-space re-tokenization or proposal-and-refinement pipelines.

Figure [3 illustrates the rollout. Let $C_{h}$ and $C_{f}$ denote the numbers of historical and future motion segments. Historical codes are obtained as $\mathbf{z}_{i,c}^{\mathrm{gt}}=\boldsymbol{\mu}_{i,c}$ for $c=1,\ldots,C_{h}$. Following DONUT's history-conditioning strategy, these codes form a teacher-forced conditioning prefix. The historical marker in Figure 3 identifies this observed prefix. Teacher forcing applies only to the observed history; future prediction is free-running.

Future forecasting starts from the last historical code. A mode represents one of the $K$ possible future hypotheses. We initialize a mode-specific hidden state: Here, $W_{z}$ projects a motion code into the predictor's hidden dimension. The learned embedding $\mathbf{e}_{k}$ separates rollout branches and appears as the future mode marker in Figure 3. At inference, each mode follows a deterministic code rollout conditioned on observed motion and the evolving scene.

At future step $c=C_{h}+1,\ldots,C_{h}+C_{f}$, the predictor updates the hidden state using scene context and predicts the next motion code. The code is decoded into a segment and projected back to hidden space: Here, $\hat{\cdot}$ denotes predicted quantities. The scene context $\mathcal{C}_{c}$ includes temporal memory, map elements, neighboring agents, and other modes.

### Persistent latent autoregression

The predicted motion code $\hat{\mathbf{z}}_{i,k,c}$ directly forms the next hidden state through $W_{z}$ and the mode embedding. The decoded segment supplies the trajectory and endpoint anchor $\hat{\mathbf{r}}_{i,k,c}$ for the next scene update. Using these codes as autoregressive states lets the predictor model successive local motions together with their changes of reference frame. This persistent code feedback avoids trajectory-space re-tokenization. Each code decodes to a motion segment without an additional refinement stage. Temporal attention separately reuses per-layer caches of projected keys and values from earlier hidden states (Appendix A.4).

### Scene-conditioned latent update

Scene context is built around the latest available endpoint anchor. The first future step uses the last historical anchor; later steps use the preceding predicted anchor. The map is encoded into features $\mathbf{G}=\{\mathbf{g}_{j}\}_{j=1}^{M}$. Each map element is anchored at the midpoint of its entrance boundary, with the entrance direction as its heading. Local interaction graphs are updated around the current anchor during rollout.

Map-to-segment edges connect the current hidden state to nearby map elements. Agent-to-agent edges connect nearby agents within the same mode. Temporal edges connect the current hidden state to the states of historical and previously predicted tokens. Mode-to-mode edges connect the hidden states of different hypotheses for the same agent. These scene-conditioning components are adapted from prior work. MoCAR's contribution is the coordinate-aware continuous motion-code formulation and its persistent autoregressive feedback.

For an edge from source $u$ to target $v$ with anchor poses $(\mathbf{p}_{u},\theta_{u})$ and $(\mathbf{p}_{v},\theta_{v})$, we encode Here, $\mathbf{d}_{v}=(\cos\theta_{v},\sin\theta_{v})$ is the heading direction, and $\angle(\cdot,\cdot)$ denotes the signed bearing angle. The segment-time offset $\Delta c$ is used only for temporal edges. This encoding describes $u$ in $v$'s local frame. Fourier features embed the relative geometry for attention.

The predictor applies a stack of context-update blocks to the hidden state. Each block applies temporal, map-to-segment, and agent-to-agent attention in sequence. Mode-to-mode attention is applied once after the final block. Relative geometric encodings modulate the key and value projections in the temporal, map, and agent attention layers.

At the final future prediction step, an MLP produces $\pi_{i}^{(k)}$ from each mode's updated hidden state. These probabilities score the $K$ complete predicted trajectories. Appendix A.4 provides the detailed computations.

### Training objectives

The motion-code tokenizer and de-tokenizer are trained with a VAE objective Here, $\mathcal{L}_{\mathrm{rec}}$ supervises local segment positions, headings, and velocities. It also includes auxiliary bridge supervision for segment connection (Appendix A.3 ‣ Appendix A Implementation details ‣ MoCAR: Motion-code Coordinate-aware AutoRegression for Continuous Trajectory Forecasting")).

For future trajectory supervision, we use winner-takes-all. The best mode is $k_{i}^{\star}=\arg\min_{k}\sum_{t=T_{h}+1}^{T_{h}+T_{f}}\|\hat{\mathbf{p}}_{i}^{t,k}-\mathbf{p}_{i}^{t}\|_{2}$. This mode receives the position and heading losses where the time sums cover the future horizon.

We also align predicted future codes with encoder means from the corresponding ground-truth segments: Here, $c$ indexes future segments. Each target $\boldsymbol{\mu}_{i,c}^{\mathrm{gt}}$ is computed from the ground-truth segment normalized in its own endpoint frame. These encoder means supply training targets; rollout uses predicted codes and anchors.

Mode probabilities are trained with a distance-based soft classification loss Historical segments also receive position and heading supervision. Their weighted loss is $\mathcal{L}_{\mathrm{hist}}$, with coefficients listed in Appendix A.5. The total objective is $\mathcal{L}=\lambda_{\mathrm{vae}}\mathcal{L}_{\mathrm{vae}}+\lambda_{\mathrm{traj}}\mathcal{L}_{\mathrm{traj}}+\lambda_{\mathrm{head}}\mathcal{L}_{\mathrm{head}}+\lambda_{\mathrm{align}}\mathcal{L}_{\mathrm{align}}+\lambda_{\mathrm{cls}}\mathcal{L}_{\mathrm{cls}}+\mathcal{L}_{\mathrm{hist}}$.

## Experiments

We first evaluate forecasting accuracy, zero-shot transfer, and performance on turn-heavy scenes. We then examine computational cost and motion-code structure, followed by controlled ablations of the representation and autoregressive feedback.

### Experimental setup

Datasets. We evaluate on Argoverse 2 (AV2) and Argoverse 1 (AV1). AV2 contains 250k scenarios collected across six cities with 5 s of history and 6 s prediction; AV1 has 2 s of observation and 3 s prediction. We use AV2 as the primary benchmark; AV1 is used to evaluate cross-dataset transfer and the reusability of the learned motion-code representation across different observation and prediction horizons.

Evaluation metrics. Following standard protocols, we report minADE~K~, minFDE~K~, b-minFDE~K~, and MR~K~ with $K=6$ unless otherwise specified. All ablations use the AV2 validation set unless otherwise stated.

Implementation details. We use $K=6$ modes, hidden dimension 128, 8 attention heads, and 24-D motion codes. Each segment contains $P=16$ points with stride $S=P-1=15$ by default, so the 60-step AV2 future is represented by four codes and the 30-step AV1 future by two. After reconstruction pretraining, the tokenizer and de-tokenizer are jointly optimized with the predictor at a smaller learning rate. During rollout, local map and agent interaction graphs are rebuilt around the current predicted anchor. We train with AdamW and cosine decay, without ensembling or test-time augmentation. Appendix A provides the full training configuration, and Appendix F details the shared AV1 preprocessing used by all compared methods.

### Main results

### Comparison with state-of-the-art methods

Table 1 compares MoCAR with representative non-ensemble methods on the AV2 test set. MoCAR reaches 1.17 minFDE~6~, 0.62 minADE~6~, 0.13 MR~6~, and 1.83 b-minFDE~6~. It matches the best MR~6~, tying or near-tying the remaining multimodal metrics. This performance is achieved with a single-stage decoder-only next-code formulation, without trajectory-space re-tokenization or additional refinement.

Table 1: Comparison with state-of-the-art non-ensemble methods on the AV2 test set. MoCAR reaches DeMo/DONUT-level performance without trajectory queries or explicit refinement. Best results are in bold, and second-best results are underlined.

Table 2: Zero-shot transfer to AV1 validation. All methods use AV2-trained checkpoints with identical preprocessing. Full AV1 evaluation appears in Appendix F.

Table 3: Performance on the AV2 validation set stratified by future turning angle. The turn-heavy subset contains samples whose ground-truth future trajectory has a heading change of at least 45∘.

### Cross-dataset zero-shot transfer to AV1

If a coordinate-aware motion-code space captures reusable local motion primitives rather than dataset-specific trajectory statistics, it should transfer across datasets. We test this by directly evaluating AV2-trained checkpoints on AV1 without fine-tuning. This setting is challenging because the datasets differ in observation and prediction horizons, available motion states, and agent-label conventions. All methods use the same preprocessing and masking protocol. Velocity and heading are derived from smoothed historical position sequences, and unavailable historical steps are masked out. Metrics are computed over the original 3 s AV1 future. The shared 10 Hz sampling rate preserves the 1.5 s duration of each 16-point segment. Appendix F details preprocessing and agent-label mapping.

As shown in Table 2, MoCAR achieves the best results on all four multimodal metrics. It reaches 1.24 minFDE~6~, compared with 1.55 for QCNet, the strongest external baseline on this metric. This supports our hypothesis that endpoint-normalized continuous motion codes provide a reusable autoregressive vocabulary across different horizons and coordinate conventions. A further ablation shows that training-time positional-noise augmentation benefits zero-shot transfer, consistent with improved robustness to position-derived motion inputs (Appendix F).

### Performance on turn-heavy scenarios

On the AV2 validation set, we evaluate 3,007 cases whose ground-truth future heading change is at least $45^{\circ}$. QCNet and DONUT serve as encoder--decoder and autoregressive baselines. This subset stresses two properties of the forecasting formulation. Large turns require map context and neighboring agents to be updated along the future path, motivating step-wise autoregressive rollout. They also induce large reference-frame changes between consecutive segments, making autoregressive-state consistency important. DONUT updates context during trajectory-space rollout, while MoCAR additionally keeps each generated code as a persistent latent token.

As shown in Table 3, all methods degrade on turn-heavy cases. MoCAR achieves the lowest minFDE~6~, minADE~6~, and MR~6~ among the compared methods and remains comparable on lower-turning cases. These results support coordinate-aware latent autoregression for complex maneuvers. Additional refinement comparisons and qualitative visualizations are provided in Appendices E and G.

#Params

MoCAR (matched stride) Table 4: Parameter count and GPU inference latency on a single Nvidia RTX 4090, measured per scenario with batch size B = 1. Stride is the number of timesteps advanced per segment and does not apply to QCNet.

### Further analysis

### Computational cost

Table 4 reports parameter count and GPU inference latency for representative encoder--decoder and autoregressive baselines, QCNet and DONUT, on a single Nvidia RTX 4090. MoCAR uses per-layer K/V caching and avoids feedback re-encoding, while retaining decoding for trajectories and scene updates. At a matched stride of 10, it takes 97.9 ms per scenario, a 22.7% latency reduction relative to DONUT under the same timing protocol. The default stride of 15 uses fewer rollout steps and takes 66.8 ms. Compared with QCNet, MoCAR incurs extra cost from autoregressive context updates, but retains real-time GPU inference speed ($>10\,\mathrm{fps}$) and supports step-wise map and interaction reasoning under evolving local frames.

Figure 4: Learned motion-code space. t-SNE visualization of encoder means from 50,000 AV2 validation segments, colored by agent type, mean speed, and turn angle. The learned space organizes segments by agent category and motion dynamics, suggesting that the latent codes capture fine-grained motion primitives.

### Structure of the learned motion-code space

To inspect whether the learned codes form a meaningful motion vocabulary, we apply t-SNE to the encoder means of 50,000 AV2 validation segments (Figure 4). The embedding is structured by both agent type and motion dynamics: vehicle segments form the dominant manifold, while pedestrians, cyclists, and other vulnerable road users occupy more peripheral regions. Coloring the same embedding by speed and turn angle reveals smooth local variation rather than fragmented clusters. Pedestrians concentrate in lower-speed regions but exhibit diverse turning directions, whereas vehicles and buses show more regular turn-angle patterns, consistent with stronger constraints from road geometry and traffic rules. Cyclists occupy mixed regions with relatively high speeds and varied turns. These patterns suggest that MoCAR learns a continuous motion vocabulary that preserves fine-grained similarities across agent types, speeds, and curvatures, complementing the quantitative ablations in Section 4.4.

### Motion-code reconstruction

Across motion categories on AV2 validation, mean position reconstruction error over local 1.5 s segments ranges from 0.02 m for stationary motion to 0.16 m for very sharp turns. These results indicate that the codes preserve local motion geometry. Appendix D provides the full breakdown of position and heading errors by motion type.

### Ablation studies

### Motion-code design

Table 5 examines how code capacity and segment granularity affect forecasting accuracy and the number of autoregressive steps. Increasing the code dimension from 16 to 24 improves minFDE~6~ from 1.23 to 1.17. A further increase to 32 brings no additional gain. Thus, $z=24$ strikes a good balance between representational capacity and predictability. Varying the stride at $z=24$ shows a complementary trade-off. We set $P=S+1$ so adjacent segments always share one boundary point; longer strides shorten the rollout but gradually degrade performance. Strides 10 and 15 give comparable accuracy, and we choose stride 15 for fewer rollout steps and lower latency (Table 4). Both start and endpoint anchoring use local pose normalization. Endpoint anchoring expresses each segment in the latest pose used for the next scene update and improves over start anchoring (Appendix B.2).

Table 5: Ablation on motion-code design on the AV2 validation set.

Raw geometric MLP encoder–decoder Same-architecture GRU (forecasting only) w/o latent-alignment loss ℒalign Frozen pretrained tokenizer–de-tokenizer MoCAR (re-encoding feedback) Table 6: Ablation on motion-code representation, training, and feedback on AV2 validation. Best results are in bold.

### Motion-code learning and feedback

Table 6 examines the motion-code representation, its training objectives, and the feedback state used during rollout. We first compare the full model with two forecasting-only controls: a lightweight MLP encoder--decoder over flattened endpoint-normalized step features, and the same GRU tokenizer--de-tokenizer used by MoCAR. Both retain a learned continuous autoregressive interface, but omit reconstruction pretraining, reconstruction loss, KL regularization, and latent alignment. Both controls perform worse than the full model. With the same GRU architecture, the full motion-code training scheme reduces minFDE~6~ from 1.27 to 1.17. This comparison demonstrates the benefit of the learning scheme beyond the tokenizer architecture.

Removing $\mathcal{L}_{\mathrm{align}}$ degrades forecasting, showing that predicted codes benefit from supervision toward ground-truth encoder codes. Removing the KL regularizer effectively turns the tokenizer into an autoencoder and causes a more pronounced drop, consistent with the benefit of a smooth latent space during rollout. Freezing the pretrained tokenizer--de-tokenizer also hurts, indicating that reconstruction-only pretraining is not fully aligned with forecasting. Together, these results show the importance of latent alignment, weak KL regularization, and joint tokenizer--predictor optimization for latent autoregressive forecasting. A weight comparison in Appendix A.5 also favors weak latent alignment over both no alignment and a stronger penalty.

We also compare direct code reuse with re-encoding decoded segments, keeping the predictor, VAE, losses, data, and training schedule fixed. Both variants decode segments for anchor and scene updates; only the state passed to the next prediction changes. Direct reuse improves all four 6 s metrics, reducing minFDE~6~ from 1.21 to 1.17. Short-horizon errors are comparable, while the benefit of direct reuse becomes clearer later in the rollout (Appendix B.3). This controlled comparison supports preserving the predicted motion code as a persistent state over repeated rollout.

## Conclusion

MoCAR formulates trajectory forecasting as next-code prediction over continuous motion codes that jointly represent local trajectory geometry and the induced reference-frame transition. Predicted codes directly condition subsequent predictions, while decoded endpoints update the scene context in a single-stage decoder-only architecture. Experiments show strong AV2 forecasting accuracy and AV2-to-AV1 zero-shot transfer, with improved performance on turn-heavy scenes. MoCAR also achieves lower latency than DONUT at a matched stride. Controlled ablations support joint representation learning and persistent code reuse during rollout. More broadly, MoCAR suggests that endpoint-normalized continuous motion codes can serve as reusable state-transition tokens for autoregressive modeling of physical motion. This abstraction may extend beyond road-agent forecasting, since many robotic, aerial, and embodied systems also require continuous rollout under evolving local coordinate frames.

### Limitations

Motion-code and frame-estimation errors can accumulate during rollout, particularly for rare or sharp maneuvers. Transfer has been evaluated only from AV2 to AV1 at a shared 10 Hz sampling rate; other rates require temporal resampling or adaptation of the code duration. Mode scores are evaluated for ranking rather than calibrated uncertainty, and their suitability for downstream planning remains untested.
