<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Dash2Sim: Driving Simulation from in-the-wild Dashcam Videos in Work Zones

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Self-driving simulations rely on fleet data collected in a few cities or on hand-crafted synthetic scenes. Dashcam videos cover a far broader range of locations and situations, including long-tailed scenarios such as work zones. Dash2Sim constructs metric, geo-referenced 4D logs from monocular dashcam videos, pairing observations with trajectories, depth, and tracked objects. We introduce ROADWork4D, a benchmark for autonomous driving in work zones across 17 US cities, built by augmenting ROADWork dashcam videos with recovered 4D logs. ROADWork4D provides 4,244 scenes for end-to-end planning and 2,201 scenes for privileged closed-loop planning, supporting both training and evaluation. On closed-loop planning, rule-based and hybrid planners outperform learned planners, while temporary work-zone channels remain challenging across planner families. For end-to-end planning, fine-tuning addresses the primary work-zone challenge of lateral placement, reducing lateral trajectory error by 65%. Recovered depth improves novel-view synthesis, including a 19% reduction in CLIP-FID, providing supervision for sensor simulation.

<!-- chunk {"id": "body-0003", "role": "body", "section": "Introduction", "weight": 1.5} -->

Cameras, LiDAR, Tracks Cameras, LiDAR, Radar, Maps, Tracks Cameras, LiDAR, Maps, Tracks LiDAR, Embeddings, Maps, Tracks Cameras, LiDAR, Maps, Tracks Cameras, LiDAR, Maps, Tracks Cameras, LiDAR, Maps, Tracks Cameras, LiDAR, Maps, Tracks Cameras, LiDAR, Maps, Tracks Camera, Depth, Maps, Tracks Table 1: Comparison with existing driving datasets and benchmarks. We compare data sources, scale, scene representations, and support for End-to-End and Closed-Loop planning. Argoverse 2 counts refer to its sensor collection.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Dashboard cameras have become standard equipment on consumer vehicles. The footage they collectively produce, even just the fraction uploaded to public video platforms, spans more cities and unusual situations than any publicly available autonomous vehicle dataset. However, exploiting this data for learning how to drive autonomously is underexplored. Work zones specifically are a persistent failure mode for commercial driving systems in 2026. Instrumented fleets are expensive to scale, making it difficult to collect rare driving situations such as work zones in sufficient numbers (Tab. 1). This paper asks: Can ordinary dashcam footage give us useful training and evaluation data for driving situations that existing datasets cover poorly?

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

We introduce ROADWork4D, a benchmark for autonomous driving in work zones with 4,244 scenes across 17 US cities. Our system, Dash2Sim, constructs the benchmark by recovering physically grounded 4D logs from monocular dashcam videos in the ROADWork dataset. By recovering structured logs from existing dashcam footage, we make it possible to study rare driving situations at scale without collecting each scene with an instrumented fleet.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Accurate 4D scene recovery from monocular imagery is difficult and considered brittle. For end-to-end planning, the 4D driving log at a minimum needs metric trajectories. The monocular setting is especially hard since forward driving motion does not provide significant parallax. Our first observation is that street imagery can help recover scene geometry by acting as reliable anchor references. This recovery itself enables training and evaluation of end-to-end planners (*e.g*. VLA models), while the recovered depth supports novel-view synthesis and generative conditioning.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

However, driving is an active task with multi-object interactions requiring closed-loop simulation. Closed-loop simulation (with privileged planning ) sets a higher bar for 4D recovery: it requires metric and geo-referenced trajectories, localized objects and agents with consistent identities, and mutual consistency among trajectories, agents, objects, and the map for planner rollouts. Our second observation is that the recorded driving provides a mechanism for checking this consistency. We use non-reactive replay with an independent map source to assess compatibility of recovered logs with the closed-loop simulation setup.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

We make the following contributions toward enabling autonomous driving on long-tailed driving scenes: A New Benchmark for Long-Tail Driving. To our knowledge, ROADWork4D is the first large-scale benchmark comprised of metric, geo-referenced scenes recovered from in-the-wild dashcam videos to support both end-to-end learning and closed-loop driving evaluation. Our results support the feasibility of scaling driving data in rare situations with abundant dashcam videos.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

Closed-loop Planning. We show that Hybrid Pluto and rule-based PDM-Closed outperform all learned planners by up to 40 points (§4.1) but still perform poorly overall in work-zone driving. Work-zone layouts emerge as the primary generalization challenge, showing the need for dashcam-derived datasets.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

End-to-end Planning. Fine-tuning an end-to-end planner addresses the primary challenge of lateral placement in channel-sensitive work zones, reducing lateral trajectory prediction error by 65% (§4.2). We observe that adding data from more cities improves both closed-loop and end-to-end planning performance.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Introduction", "weight": 1.5} -->

Novel-View Synthesis and Generative Conditioning. The recovered depth improves novel-view synthesis by up to 19% on perceptual metrics (§4.3), opening the door for sensor simulation from in-the-wild videos. We also explore generative synthesis conditioned on our recovered depth, showing results for ego camera control and agent view synthesis from another vehicle's perspective (§4.4).

<!-- chunk {"id": "body-0012", "role": "body", "section": "Learning from In-the-wild Data", "weight": 1.0} -->

Advances in vision and robotics capabilities increasingly come from new, in-the-wild data sources rather than more in-domain collection: pooling heterogeneous robot logs across embodiments, distilling web-scale video into manipulation policies, curating web imagery for multimodal learning, and using internet-scale data for end-to-end planning. Many in-the-wild dashcam datasets provide long-tail data primarily for 2D perception. Earlier efforts replay extracted vehicle trajectories as scripted scenarios inside a synthetic engine rather than recovering the full scene. Building on work that recovers depth and view-synthesis supervision from internet imagery and metric geometry from aerial and street imagery, ROADWork4D extends this approach to 4D logs for end-to-end planning and privileged closed-loop evaluation.

<!-- chunk {"id": "body-0013", "role": "body", "section": "Autonomous Driving and Simulation", "weight": 1.0} -->

Autonomous driving simulation falls into two categories. The first builds on data collected by instrumented fleets driving through a small number of cities, with rare-scenario variants also drawn from fleets. The second relies on synthetic simulators, with rare and adversarial scenarios created by hand. We compare benchmark coverage and simulation protocols in §D.4. Another direction of work addresses sensor simulation, either via generative models or via neural rendering. Both directions require rich conditioning signals and largely rely on fleet data sources. Dash2Sim provides physically grounded 4D logs at scale, along with conditioning for sensor simulation, layout, and behavior generation from monocular video.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Planning for Autonomous Driving", "weight": 1.0} -->

Deployable planners are developed on closed-loop simulators, with rule-based, learned, and hybrid planners all actively explored in the privileged planning setting. End-to-end planners are also being heavily explored; they primarily target image-to-trajectory evaluation, are generally evaluated using fleet-derived benchmarks, and assume multi-modal sensor inputs. In both settings, all of these methods are trained and evaluated on fleet logs, which have limited long-tail coverage. We propose the ROADWork4D-CL benchmark for training and evaluation on closed-loop long-tail scenarios. ROADWork4D-E2E additionally supports end-to-end training and evaluation from dashcams.

<!-- chunk {"id": "body-0015", "role": "body", "section": "Constructing ROADWork4D", "weight": 1.0} -->

ROADWork4D pairs dashcam videos with metric ego trajectories, dense depth, and tracked 3D agents and objects supporting many applications. Metric trajectories provide supervision for end-to-end planning, tracked agents and objects support privileged closed-loop evaluation, and dense depth supports novel-view synthesis and generative conditioning.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Constructing ROADWork4D", "weight": 1.0} -->

We construct these attributes with Dash2Sim. We anchor reconstruction to street imagery, detect and track agents and objects in 2D, lift them to 3D conditioned on the recovered depth, and produce logs compatible with existing simulators. §C details the pipeline, including how we detect and track long-tailed objects.

<!-- chunk {"id": "body-0017", "role": "body", "section": "Metric Monocular Reconstruction with Street Imagery", "weight": 1.0} -->

Monocular reconstruction is a critical element of 4D driving log recovery but is scale-ambiguous and forward motion in driving does not offer enough parallax for reliable reconstruction. But street imagery provides dense, GPS-tagged anchors, building on prior work on localization. We retrieve street images, and run SfM over the dashcam and street images together. A similarity transform from the SfM-recovered street imagery poses to their known GPS locations then transfers scale and geo-references the dashcam trajectory. Including street imagery provides high reconstruction accuracy for monocular videos. A detailed description of our approach is provided in §C.1 and we verify our pose estimates on nuScenes-mini in §3 (Table 2). Finally, we use dashcam GPS only to narrow down retrieval of street imagery, and visual place recognition can potentially replace it when no GPS is available (§C.3).

<!-- chunk {"id": "body-0018", "role": "body", "section": "Constructing the Privileged Closed-Loop Benchmark", "weight": 1.0} -->

Passive sensorimotor (open-loop) evaluation does not necessarily reflect true driving performance compared to active sensorimotor (closed-loop) evaluation. Closed-loop evaluation lets the planner control the simulated vehicle and respond to the consequences of its decisions. We consider the privileged planning setup, where the planner receives agent states and a map directly. We first check whether the recovered entities are consistent enough to support simulation.

<!-- chunk {"id": "body-0019", "role": "body", "section": "Constructing the Privileged Closed-Loop Benchmark", "weight": 1.0} -->

All our source videos correspond to drivers completing their routes without any incidents. So, good driving in the real world must be reflected in the simulator's score. We replay the recorded ego trajectory as the planner's output and roll out with non-reactive agents on an independently maintained map. The simulator scores the recovered trajectory against the recovered objects and agents and the map. We select ROADWork4D-CL using nuPlan and an OpenStreetMap-derived map, with scenarios scoring above 90 under channel-insensitive replay. The score measures compatibility with the privileged closed-loop simulation. We discuss how map errors and the simulator's driving criteria affect this selection in §A.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Data source", "weight": 1.0} -->

We use the ROADWork dataset as our primary data source, as it provides dashcam video recordings of navigating through work zones across the U.S. We recover 4,244 scenarios from 4,375 source videos to form ROADWork4D. Our dataset spans 17 US cities and 724.5 km of recovered ego trajectory, with 142,863 instance tracks providing 2.74 M per-frame 3D boxes across both common dynamic agents and long-tailed road objects.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Dataset Splits", "weight": 1.0} -->

ROADWork4D-E2E uses all 4,244 recovered scenes, with 3,732 for training and 512 held out for evaluation. ROADWork4D-CL comprises 2,201 selected scenes, with 1,689 for training and the same evaluation set. Both benchmarks cover 17 cities. For the training-data comparison, CL denotes the 1,689 shared training scenes, E2E-Only the 2,043 additional training scenes, and E2E their union. All models use the same held-out evaluation set.

<!-- chunk {"id": "body-0022", "role": "body", "section": "Dataset Splits", "weight": 1.0} -->

Street imagery (Ours) Table 2: Street imagery improves sparse reconstruction on nuScenes-mini. Street imagery raises reconstruction success (Recon.) from 43% to 100% and recovers near-unit scale. Coarse GPS retains street imagery but uses noisy position anchors, increasing scale and relative translation errors. We report median scale ratios and pose errors across daytime scenes. ∗Results over successfully reconstructed scenes only.

<!-- chunk {"id": "body-0023", "role": "body", "section": "Annotation Validation", "weight": 1.0} -->

Our dashcam videos lack ground-truth ego poses and LiDAR, so we use nuScenes-mini for pose and sparse geometry evaluation. Anchoring with street imagery recovers metric ego trajectories with median translation error within 10 cm and rotation error within $1^{\circ}$ (Table 2). Anchoring with street imagery also introduces a 3--9 m global alignment error (§C.2), which matters for map-based simulation and is not captured by trajectory metrics after alignment. We validate the value of our recovered depth via novel-view synthesis (§4.3). We also show that dashcam GPS, while useful, is not necessary for street imagery retrieval (§C.3). We validate 3D object lifting on a long-tailed dataset, WorkZone3D (§C.5).

<!-- chunk {"id": "body-0024", "role": "body", "section": "Annotation Validation", "weight": 1.0} -->

Dash2Sim (MP-SfM) Table 3: Dense depth agreement with sparse geometry. Dash2Sim achieves the strongest agreement with COLMAP on the 512-scene evaluation set. The gap to feedforward models grows at the tighter δ0.5 and δ0.25 thresholds. δt measures agreement within a depth ratio of 1.25t (§C.2).

<!-- chunk {"id": "body-0025", "role": "body", "section": "Role of Street Imagery for Sparse Geometry Recovery", "weight": 1.0} -->

We test whether street imagery enables the metric recovery needed to construct driving benchmarks from monocular dashcam videos (Table 2). Replacing panorama anchors with simulated consumer-grade GPS increases translation RPE from $0.11$ m to $4.01$ m and the recovered scale ratio from $1.002$ to $1.610$. Removing street imagery causes reconstruction to fail on more than half the scenes due to insufficient monocular parallax. Street imagery thus provides both metric anchors and the cross-view diversity needed for SfM convergence for monocular driving videos. We additionally assess the accuracy of recovered sparse geometry against LiDAR points of nuScenes-mini (Tab. C.1).

<!-- chunk {"id": "body-0026", "role": "body", "section": "Dense Depth Agreement with Sparse Geometry", "weight": 1.0} -->

Having validated sparse geometry recovery, we use the recovered SfM points as a reference for our dashcam videos, where LiDAR is unavailable. Similar to MegaDepth, we evaluate dense depth through agreement with sparse SfM geometry on our 512-scene held-out evaluation set. We compare with VGGT, VGGT-$\Omega$, and MapAnything, excluding sky regions and aligning scale per sequence (§C.2).

<!-- chunk {"id": "body-0027", "role": "body", "section": "Dense Depth Agreement with Sparse Geometry", "weight": 1.0} -->

Table 3 shows that depth recovered by Dash2Sim using MP-SfM achieves the strongest agreement across all metrics, with VGGT-$\Omega$ the closest feedforward alternative. As the depth estimates improve, standard thresholds become less sensitive to the remaining errors. The advantage is especially pronounced at tighter thresholds, e.g. $\delta_{0.25}$: 79.18% versus 51.18%, a gain of 28.00 points. These results suggest that feedforward models leave room for further gains in geometric precision compared to optimization based reconstruction on the in-the-wild dashcam videos needed to expand driving data beyond fleet collection.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Privileged Closed-Loop Planning", "weight": 1.0} -->

Temporary work-zone channels can require lane changes and departures from mapped lane centerlines. We use ROADWork4D-CL to study how privileged planners handle these long-tailed layouts in closed-loop simulation.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Setup", "weight": 1.0} -->

We evaluate PlanTF, Diffusion Planner, Pluto (learned and hybrid variants), and PDM-Closed. The learned planners are trained on 1 million nuPlan scenario tokens without fine-tuning on ROADWork4D-CL, except for when we train PlanTF to check learnability and generalization across cities. Each planner receives the inputs according to the nuPlan protocol, and we do not modify any baseline. We report non-reactive (CLS-NR) and IDM-reactive (CLS-R) closed-loop scores with one change in the definition of drivable area to include work-zone-specific channel sensitivity (§B.1).

<!-- chunk {"id": "body-0030", "role": "body", "section": "Results and Insights", "weight": 1.0} -->

Our results show that a counterintuitive finding from prior work, shown on regular driving scenarios, extends to work-zone scenarios: rule-based and hybrid planners generalize better than learned planners. The hybrid planner, Pluto, achieves the highest overall score by combining a learned planner with a rule-based safety mechanism. A rule-based planner is not far behind, outperforming all purely learned planners by 20 to 35 points in non-reactive evaluation (Table 4).

<!-- chunk {"id": "body-0031", "role": "body", "section": "Results and Insights", "weight": 1.0} -->

Generalization Analysis of Planners. Among the learned planners, Pluto outperforms PlanTF and Diffusion Planner by a large margin, and each learned planner fails differently (Fig. 5).

<!-- chunk {"id": "body-0032", "role": "body", "section": "Results and Insights", "weight": 1.0} -->

Role of Channel Sensitivity in Work Zones. In channel-sensitive evaluation, the drivable area is restricted to only the lane segments along the ground-truth route the human driver followed. In channel-insensitive evaluation, all mapped lane segments are considered drivable (details in §B.1). Lane closures, merges, and detours in work zones frequently require crossing into adjacent lanes or taking alternate paths, a failure mode autonomous vehicles also exhibit.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Results and Insights", "weight": 1.0} -->

All planners improve in channel-insensitive mode (Table 5). Pluto shows the largest score improvement and a reduction in DAC failure rate. We observe that compared to PlanTF and Diffusion Planner, Pluto's input representation includes reference lines that encode lane centerlines, which likely provide additional structure for planning in normal driving but reduce channel sensitivity when work-zone closures require deviation from lane centerlines. PDM-Closed shows a similar pattern, indicating that centerline following, while helpful in normal driving, is likely suboptimal for navigating work zones.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Results and Insights", "weight": 1.0} -->

Additional Insights. In §B.1, we further analyze the effect of static work zone objects on planner performance. Removing dynamic agents has little effect on overall scores, indicating that work zone layouts are the primary generalization challenge for privileged motion planners. Also, to verify if motion planning is learnable from ROADWork4D, we train PlanTF on increasing amounts of data, and observe that data from even one city improves performance on the full 17-city set. We observe that it nearly matches zero-shot Diffusion Planner in performance when trained on all cities. The supplemental analysis also examines ego progress and drivable-area compliance, and includes qualitative planner rollouts.

<!-- chunk {"id": "body-0035", "role": "body", "section": "End-to-End Planning", "weight": 1.0} -->

End-to-end planners map camera input directly to trajectories, but they are trained and evaluated on fleet logs with limited long-tail coverage (§2). ROADWork4D-E2E pairs dashcam observations with recovered metric trajectories for learning to predict future waypoints from recorded driving. We consider the state-of-the-art Vision-Language-Action Model (VLA) planner, OneVL, and evaluate its performance on ROADWork4D-E2E, our end-to-end planning benchmark derived from ROADWork4D.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Setup", "weight": 1.0} -->

OneVL is trained on the NAVSIM benchmark and predicts 8 future waypoints over a 4 s horizon from a given image and ego state, without privileged perception or a map as input. We report performance on the 512-scene held-out set shared with ROADWork4D-CL (§B.2). For fine-tuning the VLA, we use 3,732 training scenes from all 17 cities, and employ LoRA fine-tuning following.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Results and Insights", "weight": 1.0} -->

Zero-shot VLAs perform poorly on work zones regardless of their reasoning paradigm (Table 6), consistent with the poor generalization in closed-loop planning (§4.1). Fine-tuning on all 3,732 training scenes reduces ADE from 1.390 m to 0.808 m, a gain much larger than the differences across reasoning variants. After fine-tuning, the reasoning variants perform similarly to answer-only, with Latent-CoT slightly improving ADE from 0.808 m to 0.804 m (Table 6).

<!-- chunk {"id": "body-0038", "role": "body", "section": "Results and Insights", "weight": 1.0} -->

Planner Error Analysis. Fine-tuning improves the lateral motion error (0.31 m to 0.11 m) and the heading error by roughly $3\times$ (Fig. 7). Lateral placement also remains challenging in privileged closed-loop evaluation, where planners receive recovered agent states and a map directly (Table 5).

<!-- chunk {"id": "body-0039", "role": "body", "section": "Results and Insights", "weight": 1.0} -->

Training Data Comparison. For Answer-Only, the 1,689 CL training scenes give 0.827 m ADE, versus 0.847 m for the 2,043 E2E-Only scenes. Training on all 3,732 scenes gives the lowest ADE (0.808 m) and FDE (2.034 m) in this comparison (Table 6). Scenes excluded by our closed-loop selection criterion can therefore still provide useful supervision for end-to-end planning (§A).

<!-- chunk {"id": "body-0040", "role": "body", "section": "Results and Insights", "weight": 1.0} -->

Scaling Training Across Cities. We use the same CL training scenes and city groups for both planning tasks to compare how training across cities affects closed-loop and end-to-end performance. Training on a single city (Los Angeles) reduces mean ADE from 1.390 m to 0.943 m and improves prediction in 15 of the other 16 cities (§B.2). Adding cities improves accuracy monotonically up to 10 cities (0.824 m), after which the marginal utility plateaus (Fig. 6, left). We observe similar trends in closed-loop planning (Fig. B.3), showing that scaling training across cities benefits both.

<!-- chunk {"id": "body-0041", "role": "body", "section": "Results and Insights", "weight": 1.0} -->

Analysis Across Temporal Horizons. Fine-tuned models outperform zero-shot at every prediction horizon (Fig. 6, right). The models trained on 1 and 17 cities are nearly indistinguishable for the first 1.5 s and differ mainly at prediction horizons beyond 1.5 s. Note that better long-horizon planning is necessary in work zones, as the model must anticipate the work-zone layout, such as an upcoming lane shift, rather than extrapolating its current motion.

<!-- chunk {"id": "body-0042", "role": "body", "section": "Results and Insights", "weight": 1.0} -->

Additional Insights. In §B.2, we further analyze per-city generalization, reasoning supervision from recovered 3D annotations, and trace augmentation for Text-CoT. We show qualitative examples of predicted trajectories and reasoning after fine-tuning.

<!-- chunk {"id": "body-0043", "role": "body", "section": "Gaussian Splat Reconstruction", "weight": 1.0} -->

Directly evaluating depth recovered from in-the-wild imagery is difficult because ground-truth depth is unavailable. Following prior work, we use novel-view synthesis as a practical downstream evaluation: whether the depth recovered by Dash2Sim improves rendering of held-out views. This also showcases one necessary ingredient for sensor simulation, which can test perception-dependent failures by rendering sensor streams during simulation rollouts.

<!-- chunk {"id": "body-0044", "role": "body", "section": "Setup", "weight": 1.0} -->

We reconstruct 100 geographically diverse ROADWork4D scenes (due to computational limitations) with the widely adopted OmniRe framework for novel-view synthesis using Gaussian Splatting. The baseline uses random splat initialization and photometric optimization. OmniRe + Ours uses our recovered depth (§3) for splat initialization and an inverse-depth $\ell_{1}$ loss. Every 10th frame is held out for novel-view evaluation following.

<!-- chunk {"id": "body-0045", "role": "body", "section": "Reconstruction quality", "weight": 1.0} -->

Depth supervision improves every metric on the held-out test split (Table 7). LPIPS improves by 14%, CLIP-FID by 19%, DreamSim by 16%, and PSNR improves by 0.9%.

<!-- chunk {"id": "body-0046", "role": "body", "section": "Reconstruction quality", "weight": 1.0} -->

Since small long-tail objects occupy few pixels, we also evaluate rendering quality on object crops across work zone categories. Depth supervision improves LPIPS across all nine categories, with the largest gain on cones ($20\%$). Figure 8 shows visual comparisons: depth improves perceptual details of both common and long-tailed objects, including legibility of temporary signage that end-to-end models must interpret to navigate work zones.

<!-- chunk {"id": "body-0047", "role": "body", "section": "Reconstruction quality", "weight": 1.0} -->

Additional Insights. Full-split results (§B.3) also show improved rendering of training views, implying that depth regularizes the underlying Gaussian Splat representations. We also show initial results of rendering additional camera viewpoints.

<!-- chunk {"id": "body-0048", "role": "body", "section": "Camera-Controlled Generative Synthesis", "weight": 1.0} -->

Generative world models show potential for generating controllable driving scenarios for training and evaluation. Depth-conditioned video models use geometry rendered along a camera trajectory to guide generation and complete regions unseen from the source viewpoints.

<!-- chunk {"id": "body-0049", "role": "body", "section": "Camera-Controlled Generative Synthesis", "weight": 1.0} -->

To explore the potential of generative world model conditioning, we treat the camera control problem as an inpainting problem over point-cloud renderings as conditioning input to a generative video model. We render our recovered point clouds along the requested camera trajectory and condition MiniMax H3 on these renderings and the source video to complete missing regions. Our recovered depth is good enough (see §3) to directly condition generative models for camera control under large viewpoint changes.

<!-- chunk {"id": "body-0050", "role": "body", "section": "Conclusion", "weight": 1.5} -->

Dash2Sim improves accessibility by enabling learning from in-the-wild videos, a widely available data source, extending the long-tail coverage established by ROADWork from the 2D to the 4D regime. ROADWork4D provides 4,244 recovered work-zone driving scenes across 17 cities for studying autonomous driving from dashcams. Qualitative results on other dashcam video datasets (Fig. B.10) show Dash2Sim's broader applicability.

<!-- chunk {"id": "body-0051", "role": "body", "section": "Conclusion", "weight": 1.5} -->

We show that planners trained and evaluated on fleet data do not generalize reliably to long-tailed work zone scenarios. We identify channel sensitivity as the major bottleneck of planning in work zones. Training on our data significantly reduces lateral trajectory error, and adding data from more cities improves planning performance. Our recovered depth improves rendering of small objects like temporary traffic control signs and conditions generative models for camera control, including views from another vehicle.

<!-- chunk {"id": "body-0052", "role": "body", "section": "Conclusion", "weight": 1.5} -->

Limitations and Future Work. A single camera may leave important aspects of the scene unobserved and be insufficient for learning some driving behaviors. Errors in reconstruction, and object and agent recovery and mismatched maps can affect recovered logs. Our closed-loop benchmark is constructed for nuPlan and extending it to other simulators will add requirements. We discuss these limitations, agent behavior, and deployment validation in §E. Improving 4D reconstruction, fleet-like sensor generation from dashcams, learned traffic models, and real-world validation are promising future research directions.

<!-- chunk {"id": "body-0053", "role": "body", "section": "Usage Statement", "weight": 1.0} -->

We have used AI assistance from OpenAI Codex and Claude Code for writing code, running experiments, and polishing the text in the manuscript. We have reviewed all the outputs from these LLMs (including any code artifacts and experimental scripts), and have manually reviewed and referenced the text, references, code and the associated data. We take full responsibility for all results and content included in the manuscript.
