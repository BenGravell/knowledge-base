<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Argus: From Rasterized-Camera Self-Play to Real-Camera Driving

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Self-play reinforcement learning (RL) in simulation lets driving scale with compute rather than with logged human data, but learning from scratch takes billions of steps, so observations must be cheap to render. Rasterized camera views show what driving mostly depends , the road, lanes, road users, and traffic lights, at a fraction of the cost of realistic images, and through a pretrained image encoder such as DINOv3, a real camera image resembles its raster. We present Argus, a camera policy that inherits all of its driving skills from Argus-Raster, a raster policy trained by self-play, interleaved toward the end of its training with single-agent PPO in logged scenes. Only its pretrained image encoder is aligned: it learns to match Argus-Raster's features on a raster twin of the scene, drawn from the perception labels that driving datasets provide. Its driving comes from 5M hours of RL in simulation, so Argus needs little camera data. Aligned on only 2.2 hours of reconstructed camera views of driving scenes, it already beats the best camera planner on AlpaSim PAI, a model trained on 1, 800 hours of driving.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Aligned on 25 hours of such views, Argus outperforms in closed loop on AlpaSim and HUGSIM every camera policy we compare , learned by imitation or transferred from self-play, by 5.8 points on PAI and 4.9 on nuPlan, and Argus+, with a larger image backbone, is ahead of every planner it is compared with on AlpaSim, HUGSIM, NavSafe-infinity, and Odyssey, with 87.3 on PAI.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

End-to-end driving policies that run on real cameras mostly learn by imitating logged human driving, so they inherit the coverage of the logs, and their errors compound in closed loop. Self-play reinforcement learning (RL) offers another route: one policy drives every agent of a simulated scene, learns from rewards alone, and reaches robust driving with no human data, so driving improves with compute instead of with logs. Its simulators, however, are mostly perception-free: learning to drive from scratch takes billions of steps, and rendering realistic camera images at each of them is out of reach, so their policies read the simulator state directly, a privileged input that no real sensor provides. Rasters avoid choosing between costly realistic images and a privileged state: they keep the simulated world simple while showing it through cameras. Driving mostly depends on where the road, the lanes, the other road users, and the traffic lights are in each view of the car, much more than on texture, lighting, or weather. A raster drawn from the cameras of the car shows exactly this with flat colors, and it is cheap enough to render that self-play keeps its scale. A raster also shows only what the cameras can see.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

A policy that reads the privileged state can rely on agents hidden behind others and on their exact speeds, which no camera policy can recover. Such gaps between what a teacher and its student observe limit the student, whereas a policy that learns from rasters never relies on what the cameras cannot see.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

A real car, however, sees camera images, not rasters. This gap is smaller than it looks, because strong pretrained image encoders already describe an image much as a raster does. Trained without labels on over a billion images, encoders such as DINOv3 group the pixels of each object, such as a car or a pedestrian, under one consistent semantic description, which changes little with texture, lighting, or weather, the very details that a raster leaves out. Aligning such an encoder to a policy learned on rasters then only maps one description of the layout onto another, which little data can teach. The simulator thus does not have to look real: seen through the encoder, a real image already resembles its raster.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

Argus builds on this observation in two phases. First, in simulation, the raster policy Argus-Raster learns to drive by self-play on rasterized camera views, over 5M hours of driving. Toward the end of its training, self-play is interleaved with single-agent PPO in logged scenes, which adapts it to the traffic of the logs. A trajectory head, trained last on the frozen policy, then lets it output plans. Second, an alignment brings it to real cameras. For each camera view of a real scene, the rasterizer used in self-play renders a raster twin from the same scene state: the HD map, the 3D boxes of the road users, and the traffic-light states (Fig. 1, left). These are perception labels, which driving datasets already provide, and no trajectory is ever a target. They can even come from automatic detection and tracking, as in the Waymo Open Motion Dataset. A DINOv3 encoder replaces the raster encoder of Argus-Raster and is aligned so that the frozen driving head acts on each camera view as it acts on its twin.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

The network that learned to drive in simulation is thus the one that drives from real cameras: 25 hours of reconstructed camera views of real scenes teach Argus to see, and all of its driving skills are learned in simulation.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

We evaluate Argus in closed loop on four benchmarks: AlpaSim, on its PAI and nuPlan tracks, HUGSIM, NavSafe-$\infty$, which gathers safety-critical scenarios, and Odyssey. Argus needs little camera data: aligned on only 2.2 h of reconstructed views, it already achieves strong driving performance on the PAI track of AlpaSim (Fig. 1, middle). Aligned on NuRec and WorldEngine scenes, it outperforms every imitation-learned camera planner we evaluate, all larger than it, everywhere but on Odyssey in reactive traffic, and Argus+, aligned from a larger image backbone, outperforms them everywhere (Fig. 1, right). It also outperforms the prior methods that bring self-play to cameras, whether they distill a privileged teacher into a camera student or align an image encoder to a vectorized privileged policy. Finally, analyses and ablations study why it works, from learning on rasters over a vectorized state to the design of its trajectory head and alignment.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

Our contributions are: Argus, a camera driving policy whose driving is learned entirely by RL on rasterized camera views in simulation, in self-play and in logged scenes, and brought to real cameras by aligning a pretrained image encoder to the frozen driving head of Argus-Raster through raster twins of the same scenes.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Introduction", "weight": 1.5} -->

State-of-the-art closed-loop results among camera policies, ahead of imitation-learned camera planners and of the methods that bring self-play to cameras: on AlpaSim, whose reconstructions provide the alignment views, and on HUGSIM and NavSafe-$\infty$, simulators that the alignment never sees. Argus+, aligned with the same recipe and data from a larger image backbone, is ahead on all of these and on a third such simulator, Odyssey.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Introduction", "weight": 1.5} -->

Analyses of why Argus works: a policy learned on rasters transfers to real cameras better than a vectorized one, our recipe gives it a robust trajectory head, and a few hours of reconstructed camera views suffice to align it.

<!-- chunk {"id": "body-0013", "role": "body", "section": "End-to-end driving", "weight": 1.0} -->

Most camera driving policies learn by imitating logged human driving. They range from planners that unify perception and prediction and sensor-fusion transformers to diffusion and scoring-based planners and vision-language models. Imitation inherits the coverage of the logs, so some planners are refined in closed loop or by search. Evaluation has moved the same way: open-loop scores on logs reflect closed-loop driving poorly, so recent benchmarks drive the policy in pseudo-simulation or in real scenes reconstructed by neural rendering, such as HUGSIM and AlpaSim. Argus learns to drive from rewards in simulation rather than from human demonstrations, and we evaluate it in closed loop, where its own driving changes what it sees next.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Self-play RL for driving", "weight": 1.0} -->

Self-play trains driving policies against copies of themselves in simulation. Gigaflow runs it over 1.6 billion kilometers of simulated driving and reaches state-of-the-art results on three benchmarks with no human data. GPUDrive and PufferDrive make such simulation fast and open, TerraZero generates its scenes procedurally, and CaRL scales RL planners with a simple route-completion reward. Human-regularized self-play adds a small amount of human driving data, so that self-play policies become compatible with human traffic. All these policies observe a privileged state. Pictura adds a rasterizer to PufferDrive and trains the first large-scale self-play policy directly from rendered camera views, which it evaluates in simulation. Argus-Raster follows this idea, with rasters adapted to ease the alignment to real images.

<!-- chunk {"id": "body-0015", "role": "body", "section": "From privileged teachers to cameras", "weight": 1.0} -->

Learning by Cheating set the template: a teacher with privileged inputs supervises a sensorimotor student. Recent methods take an RL teacher on a vectorized state and distill it into a separate camera planner (Tab. 1), offline or with DAgger, in a box-world renderer or a neural simulator. The camera planner thus learns to drive a second time, by imitation, and LEAD shows that the asymmetries between learner and expert limit such students. Gigapixel obtains each DAgger label by forking the simulator at the state that its student reached and rolling the teacher out from there, whereas our trajectory head collects its labels online during self-play, from the rollout itself. TerraTransfer instead keeps the frozen head of its vectorized teacher and trains image encoders on (image, state) pairs from driving logs. These encoders are asked to reproduce a latent of the privileged state, which is unlike an image and can hold what a camera cannot see, such as occluded agents and exact speeds.

<!-- chunk {"id": "body-0016", "role": "body", "section": "From privileged teachers to cameras", "weight": 1.0} -->

Argus also deploys the network learned in simulation, but Argus-Raster already sees camera views rendered in simulation, so the transfer to real cameras stays between two camera views of the same scene. Sec. 4.4 tests this difference directly, with a vectorized policy aligned by the same recipe.

<!-- chunk {"id": "body-0017", "role": "body", "section": "Bridging simulated and real images", "weight": 1.0} -->

A driving policy trained in simulation on semantic segmentation transfers to a real vehicle once a perception module predicts it from real images. Self-supervised encoders such as DINOv3 learn such semantics without labels, and Argus uses one as this bridge. Unpaired domain adaptation aligns feature distributions, and relational distillation matches relations between samples, as the structural loss of TerraTransfer does; with paired data, RAP and Gigapixel align the scene tokens of one backbone across real and rendered frames, both to train a camera planner by imitation. In Argus, only Argus-Raster reads the raster twin, during alignment, and the deployed policy drives from camera images. Argus matches the latents of a large image backbone to those of the raster encoder of Argus-Raster, and distills its policy.

<!-- chunk {"id": "body-0018", "role": "body", "section": "Argus: from simulation to real cameras", "weight": 1.0} -->

Argus is built in two phases (Fig. 2). It first learns to drive in a raster world, where copies of Argus-Raster drive every agent and learn from one another's mistakes; Sec. 3.1 describes this phase. Only then does it learn to see: Sec. 3.2 gives it an encoder of real images and keeps its driving head frozen, so everything that RL taught it in closed loop carries over to real cameras in the camera policy Argus. By default, both drive with their trajectory head.

<!-- chunk {"id": "body-0019", "role": "body", "section": "A simulator that renders cameras", "weight": 1.0} -->

Driving learned in simulation is more likely to carry over to real cameras if the policy already sees the world as a camera does. Argus-Raster therefore learns in a fast driving simulator built on PufferDrive. *Cameras.* As in Pictura, the simulator renders the camera views of every controlled agent at every step. Each vehicle draws its camera rig from a pool at the start of an episode, and the renderer supports both pinhole and lens cameras. *Views.* The views show flat-shaded road users, lanes, road markings, and traffic lights, with the perspective and the occlusions of a camera. Elements with no physical counterpart in an image are dropped, and buildings are painted black so that they only occlude. *Scenes.* The maps are road networks converted to the simulator. Their scenes range from empty roads to locally dense traffic of up to 300 road users. Pedestrians cross the road, and parked cars line the curbs. Agents move as kinematic bicycles driven through jerk, as in Gigaflow (Sec. A.1).

<!-- chunk {"id": "body-0020", "role": "body", "section": "Self-play at scale", "weight": 1.0} -->

In this simulator, copies of Argus-Raster drive every agent of a scene: vehicles, cyclists, and pedestrians. Argus-Raster learns by PPO from the rewards that all of them collect. Since every agent is a learner, one run gathers billions of agent steps of closed-loop interaction without a single human label. The rewards follow Gigaflow. Reaching the waypoints of the route is rewarded. Collisions, leaving the road, and running red lights and stop signs are penalized. Shaping terms reward progress and lane keeping and penalize discomfort and overspeed (see Sec. A.2 for the rewards). At every spawn, each agent also draws its own reward coefficients, dynamics multipliers, and speed cap. A single policy thus learns a whole population of driving styles and vehicles.

<!-- chunk {"id": "body-0021", "role": "body", "section": "One driving head shared across camera rigs", "weight": 1.0} -->

Each agent observes a single frame of the rasterized views $\mathbf{x}^{\text{ras}}$ of its cameras. It also observes its ego state and a conditioning vector of its goals and of what it drew at spawn; we write $\mathbf{s}$ for the two together. As in Gigaflow, it chooses an action $a$ from the distribution $\pi(a\mid\mathbf{x}^{\text{ras}},\mathbf{s})$ over a set $\mathcal{A}$ of 12 jerks. Each action pairs a longitudinal jerk in $\{-15,-4,0,4\}$ m/s^3^ with a lateral jerk in $\{-4,0,4\}$ m/s^3^. PPO also learns a critic that estimates the value $V^{\pi}(\mathbf{x}^{\text{ras}},\mathbf{s})$, the return expected from this state under $\pi$.

<!-- chunk {"id": "body-0022", "role": "body", "section": "One driving head shared across camera rigs", "weight": 1.0} -->

To make later deployment flexible, the network is designed so that its driving part is shared across camera rigs. The network therefore splits into an encoder $E$ of the raster views and a head $H$. The head maps the output of $E$ and $\mathbf{s}$ to both the distribution over $\mathcal{A}$ and the value: The encoder $E$ works in two transformer stages. A raster backbone $C$ first summarizes each of the $K$ cameras into a few tokens. It also receives the viewing direction of every image patch, so the same weights serve different cameras. A scene pooler $P$ then gathers the tokens of all cameras into a fixed number of scene latents: $E(\mathbf{x}^{\text{ras}})=P\big(\{C(\mathbf{x}^{\text{ras}}_{k})\}_{k=1}^{K}\big)$. This pooler is a set encoder over the cameras. Whatever the rig, the head thus receives the same latents.

<!-- chunk {"id": "body-0023", "role": "body", "section": "One driving head shared across camera rigs", "weight": 1.0} -->

The rest of Argus builds on this property. One head drives with every rig of the self-play pool, and the alignment only has to reproduce these latents, whatever the rig of each log. In $H$, a transformer trunk combines the scene latents with $\mathbf{s}$. Two linear heads read its learned output tokens: one gives the distribution over the 12 actions, the other $V^{\pi}$. Of these two heads, the action head drives; the trajectory head added in Sec. 3.1 drives by default. Fig. 5 in Sec. A.3 shows the architecture.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Extending self-play to logged traffic", "weight": 1.0} -->

Self-play traffic is not human traffic. Moreover, log-replay driving tasks replay traffic that does not react to the ego. Self-play is therefore extended with a second world, in the same PPO training: in every batch, its own self-play world runs side by side with logged scenes that are converted to the simulator and rasterized. In the logged scenes, it drives the ego while every other agent replays its log, as in the non-reactive traffic in which CaRL trains its PPO planner. Its goals lie on the logged route when the log provides one, and its reward can be adapted to the task's driving rules. The log sets the scene and the traffic, but the logged trajectory of the ego is never a training target. Argus-Raster thus learns to drive among humans without imitating one. In its own world, it keeps driving every agent, so it retains its skills.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Trajectory head by online self-distillation", "weight": 1.0} -->

Many driving stacks expect a planned trajectory, whereas self-play systems output one action per step. Rather than learning to plan by RL from scratch, Argus-Raster teaches itself. A trajectory head is added to the frozen network and learns online, in the rollouts of the policy, to predict the paths that the action head drives. This head generates a plan by flow matching on top of the frozen trunk. It reads the scene latents, the action read-out of the trunk, and the action that the action head chooses. From them, it predicts the short plan that the action head then drives. When the trajectory head drives, a controller tracks this plan. All other weights are shared with the action head, which stays unchanged. To train it, the two heads take turns driving: the action head drives a segment, then hands over to the trajectory head for the next one. The trajectory head learns from the states where the action head drives. Its target is the path that the action head then drives until the next handover. As in DAgger, the trajectory head thus drives during its own training. Each segment of the action head starts from a state that the trajectory head reached, so its targets teach the trajectory head to recover from its own errors.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Trajectory head by online self-distillation", "weight": 1.0} -->

With labels from the rollout itself, training needs no separate expert rollout, no copy of the simulator state, and no replay buffer.

<!-- chunk {"id": "body-0027", "role": "body", "section": "Argus: alignment to camera images", "weight": 1.0} -->

(a) AlpaSim, PAI and nuPlan tracks † nonlinear MPC, py123d_garage; ‡ as reported by OPTED, scored before AlpaSim’s corridor fix (see Sec. B.2); ⋄ SimScale checkpoint Baselines as published, collected by py123d_garage. Our runs: DrivoR (SimScale), Argus and Argus+ (mean of 3 seeds on NavSafe-∞). Table 2: Closed-loop results on AlpaSim, NavSafe-∞ and Odyssey. (a) AlpaSim, PAI and nuPlan tracks. Score: official AlpaSim metric, route progress capped at 80%, zero for a failed scene; Prog.: progress along the logged route, clamped to per scene (%); km/inf.: km per at-fault collision or off-road event; full metrics in Tab. 13. Each baseline with the better of AlpaSim’s two MPCs; bold, underlined: best, second best. (b) NavSafe-∞: driving score and success rate.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Argus: alignment to camera images", "weight": 1.0} -->

(c) Odyssey: route driving score in non-reactive and reactive traffic. Numbers of (b, c) in Tab. 14.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Argus: alignment to camera images", "weight": 1.0} -->

Argus-Raster learns to drive from raster views, while a real car records camera images. The alignment brings it to these images without changing how it drives: it trains only a new encoder, and the driving head that RL optimized in closed loop stays frozen. The encoder learns from pairs of a camera frame and a raster view of the same scene.

<!-- chunk {"id": "body-0030", "role": "body", "section": "Raster twins", "weight": 1.0} -->

Driving logs already contain what the rasterizer of the simulator needs to create the raster views: 3D boxes, traffic-light states, and an HD map, next to the camera images. For each frame, this rasterizer draws the map, the road users, and the traffic lights through the cameras of that frame. The result is the raster twin $\mathbf{x}^{\text{ras}}$ of the real frame, with $\mathbf{s}$ filled from the log. Its encoder $E$ gives the target latents $E(\mathbf{x}^{\text{ras}})$. The twin inherits the limits of the logs and the map, such as errors in the logged boxes and light states. In our experiments, the camera views are reconstructed by AlpaSim from logged scenes, along drives of Argus-Raster; these scenes give no light states, so the lights are drawn unlit, and the twin is seen through the closest PAI rig or the nuPlan rig (Sec. A.6).

<!-- chunk {"id": "body-0031", "role": "body", "section": "An image encoder that mirrors the raster one", "weight": 1.0} -->

The camera policy replaces the raster encoder $E$ with an image encoder $E^{\prime}$ of camera images $\mathbf{x}^{\text{cam}}$ and keeps the driving head $H$ of Eq. 1 frozen. $E^{\prime}$ mirrors the two stages of $E$, so that each stage has a raster counterpart. An image backbone $B$ takes the place of the raster backbone $C$. An adapter $A$, also a set encoder over the cameras, takes the place of the scene pooler $P$. Thus $E^{\prime}(\mathbf{x}^{\text{cam}})=A\big(\{B(\mathbf{x}^{\text{cam}}_{k})\}_{k=1}^{K}\big)$, and the frozen head gives the camera policy and its value: The backbone $B$ is a pretrained vision transformer adapted with LoRA, so the camera policy starts from the visual knowledge of large-scale pretraining.

<!-- chunk {"id": "body-0032", "role": "body", "section": "An image encoder that mirrors the raster one", "weight": 1.0} -->

Learned scene tokens are added to its input, and their outputs are the scene tokens of the camera. The adapter $A$ maps them to the summary tokens that $C$ gives for that camera. Its last part is a trainable copy of the scene pooler $P$, which gathers the tokens of all cameras into the latents that $H$ reads. Sec. A.6 details the LoRA and the adapter.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Losses", "weight": 1.0} -->

The image encoder $E^{\prime}$ is trained with three standard losses for aligning a student to a frozen policy. The latent loss $\mathcal{L}_{\text{lat}}$ regresses the camera latents $E^{\prime}(\mathbf{x}^{\text{cam}})$ onto the raster latents $E(\mathbf{x}^{\text{ras}})$, as RAP and Gigapixel align the scene tokens of real and rendered frames. The policy loss $\mathcal{L}_{\text{KL}}$ is the KL divergence between the action distributions $\pi(\cdot\mid\mathbf{x}^{\text{ras}},\mathbf{s})$ and $\pi_{\text{cam}}(\cdot\mid\mathbf{x}^{\text{cam}},\mathbf{s})$, as in policy distillation.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Experimental results", "weight": 1.0} -->

The experiments answer three questions. Does a policy that learned to drive by RL on raster views drive better from real cameras than the camera planners trained on logged driving (Sec. 4.2)? What do self-play, its extension to logged traffic, and the trajectory head bring to Argus-Raster (Sec. 4.3)? How much of its driving does the alignment keep, and does a raster policy keep more than a vectorized one (Sec. 4.4)? Sec. 4.1 gives the setup, and Sec. 4.5 the ablations.

<!-- chunk {"id": "body-0035", "role": "body", "section": "Setup", "weight": 1.0} -->

Learning in simulation. Argus-Raster has 4.9M parameters, 2.9M without its trajectory head; its raster encoder turns the $96{\times}54$ camera rasters into 32 latents, read by its driving head. It trains by self-play on 8 CARLA towns and 4 nuPlan cities, with camera rigs drawn from a pool of ten. Self-play runs PPO for about 60B agent steps of 0.3 s on 260 A100 GPUs, which simulate about 1.33M agents in parallel, for 2.1k A100 GPU-hours. The self-play of Argus-Raster is then extended to logged traffic: a quarter of its environments keep running its self-play world, and the others replay 1,458 of the 1,761 training scenes of the PAI track and the 12,861 scenes of NAVSIM navtrain, the training split of the nuPlan track, as AlpaSim runs them. This one Argus-Raster serves every benchmark. The run lasts 342M steps, a quarter of them in the self-play world, for 32 H100 GPU-hours.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Setup", "weight": 1.0} -->

Its trajectory head, which plans 3 s ahead as 10 poses 0.3 s apart, is trained last, on the frozen network in these logged scenes, and its probability of driving after a handover (Sec. 3.1) is linearly warmed up to 1, for 32 H100 GPU-hours as well.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Setup", "weight": 1.0} -->

Alignment. The backbone of Argus is a DINOv3 ViT-S/16 with LoRA of rank 32, and its adapter maps the backbone tokens to the 32 latents of the raster encoder (Sec. 3.2). A single Argus is aligned from this Argus-Raster for every benchmark, on the reconstructed camera frames that AlpaSim produces along its drives in the training scenes of its two tracks, NuRec reconstructions of PAI and WorldEngine reconstructions of NAVSIM navtrain. Keeping only the drives with an AlpaSim score of 1 (Sec. B.1; studied in Sec. C.4.1) leaves 25 h of driving, 8.7 h on NuRec and 16.1 h on WorldEngine (Sec. A.6). The alignment takes 48 H100 GPU-hours, about 86 A100 GPU-hours (Tab. 12). We also align Argus+ with the same recipe and data from a larger backbone, DINOv2 ViT-B/14, for 328 A100 GPU-hours (Tab. 12).

<!-- chunk {"id": "body-0038", "role": "body", "section": "Setup", "weight": 1.0} -->

Benchmarks. We evaluate in closed loop on the PAI and nuPlan tracks of AlpaSim, on NavSafe-$\infty$ and Odyssey (panels (a), (b), and (c) of Tab. 2), and on HUGSIM (Tab. 3), all in their default settings and with their official scores; HUGSIM's official HD-Score scores the trajectory that a policy plans. On HUGSIM, we also report the realized HD-Score of TerraTransfer, which scores the path that the ego drove instead, and its non-default 10 Hz setting, which matches the 0.1 s step of our policies. On AlpaSim and HUGSIM, our policies drive with their trajectory head unless marked w/ action, and with one fixed setting of their conditioning (Sec. A.2).

<!-- chunk {"id": "body-0039", "role": "body", "section": "Setup", "weight": 1.0} -->

Baselines. The baselines fall into two groups. *Camera planners* (Tabs. 2 and 3). Imitation-learned planners, vision-language models, and planners refined in closed loop or by search. Several planners also have a checkpoint trained on the synthetic data of SimScale, marked (SimScale). Unless marked as reported by another work (Sec. B.2), each row is our run of the released checkpoint, and one closed-loop refinement is our reimplementation. *RL teachers distilled to cameras* (Tab. 3). Gigapixel and DriveZero release no camera policy, and TerraTransfer evaluates under its own protocol; we compare with the results these papers publish, for themselves and for the planners they evaluate.

<!-- chunk {"id": "body-0040", "role": "body", "section": "Setup", "weight": 1.0} -->

See App. A for the implementation of each stage and App. B for the protocol of each benchmark and baseline.

<!-- chunk {"id": "body-0041", "role": "body", "section": "Comparison with camera planners", "weight": 1.0} -->

(a) Default setting, 436 official scenarios, by source dataset Table 3: Closed-loop results on HUGSIM. (a) Scores split by the dataset each scenario comes: nuScenes, PandaSet, KITTI-360, and Waymo; bold, underlined: best, second best. (b) The protocol of Gigapixel and DriveZero. (c) The protocol of TerraTransfer. See Sec. C.1 for the detailed scores.

<!-- chunk {"id": "body-0042", "role": "body", "section": "Comparison with camera planners", "weight": 1.0} -->

Argus outperforms imitation-learned camera planners. Tab. 2 compares Argus with camera planners on AlpaSim, NavSafe-$\infty$, and Odyssey, and Tab. 3 on HUGSIM. The default Argus is smaller than every camera planner we evaluate, with 31.7M parameters, and is aligned on 25 h of reconstructed camera views, against 1,800 h of logged driving for TransFuser-K1 and 80k h for Alpamayo 1, a vision-language model about 330 times its size. Yet it drives better than every camera planner on AlpaSim, HUGSIM, and NavSafe-$\infty$, and on Odyssey in non-reactive traffic, second only to SafeDrive in reactive traffic. On the two tracks of AlpaSim (Tab. 2a), it leads the best camera planner by 5.8 and 4.9 points, and Alpamayo 1 by 28.2 on PAI.

<!-- chunk {"id": "body-0043", "role": "body", "section": "Comparison with camera planners", "weight": 1.0} -->

Argus+, with a larger image backbone, reaches 87.3 on PAI and 96.1 on nuPlan, 78.9 on NavSafe-$\infty$, and 49.0 and 53.4 on Odyssey, where it also leads in reactive traffic: the recipe scales with the image encoder, though not on HUGSIM, where it scores 52.2. Its lead grows where driving is hardest: on HUGSIM (Tab. 3), its HD-Score is 48% above that of the best camera planner, 53.6 against 36.1, a lead that holds under the realized HD-Score and at 10 Hz (Sec. C.1), and on the safety-critical scenarios of NavSafe-$\infty$ (Tab. 2b), its success rate is 11.1 points higher, 72.9 against 61.8. Driving learned by RL in simulation thus carries over to camera images, making up for a smaller model and less camera data.

<!-- chunk {"id": "body-0044", "role": "body", "section": "Comparison with camera planners", "weight": 1.0} -->

It also outperforms prior self-play camera policies. Tab. 1 lists the methods that bring a self-play policy to cameras: Gigapixel, DriveZero, OPTED, and TerraTransfer. All four start from a self-play policy that reads a privileged vectorized state, while Argus starts from one that already drives from rasterized camera views, whose driving head relies on visual cues that real images also show. None of them releases a trained camera policy, so we run Argus under the protocol of each and compare with the numbers they publish. On the PAI track of AlpaSim, OPTED, which trains LTFv6 with DAgger from its self-play teacher, reports 41.8, against 84.2 for Argus (Tab. 2a), though scored before AlpaSim's corridor fix, so the two are not strictly comparable. Gigapixel and DriveZero report the official HD-Score on the 345 scenarios of HUGSIM's pre-challenge release in its default setting (Sec. B.1 details how we run this simulator).

<!-- chunk {"id": "body-0045", "role": "body", "section": "Comparison with camera planners", "weight": 1.0} -->

Under this protocol, Argus reaches 54.1, against 46.6 for DriveZero-Scale and 38.5 for Gigapixel (Tab. 3b). TerraTransfer reports its realized HD-Score (Sec. B.1), which scores the path that the ego drove, on the 88 scenarios from nuScenes in the non-default 10 Hz setting. Under this protocol, Argus reaches 62.1, against 49.0 for TerraTransfer (Tab. 3c). Across these protocols, Argus leads every method that aligns or distills a vectorized policy, which supports that a raster policy is easier to bring to real images.

<!-- chunk {"id": "body-0046", "role": "body", "section": "Building Argus-Raster", "weight": 1.0} -->

+ traj. head: Argus-Raster Table 4: From self-play to Argus-Raster, on raster views at 10 Hz: AlpaSim scene score (PAI, nuPlan), HUGSIM realized HD-Score; best camera planner: TransFuser-K1, DrivoR, LTFv6 (Tabs. 2, 16).

<!-- chunk {"id": "body-0047", "role": "body", "section": "Building Argus-Raster", "weight": 1.0} -->

Self-play alone already drives well. Without a single driving log, the self-play-only policy already competes with planners trained on large driving corpora (Tab. 4). Driving with actions on raster views, with every simulator at 10 Hz, it scores 61.1 on PAI, above the 56.0 of Alpamayo 1, a vision-language model of 10.5B parameters. On HUGSIM, its realized HD-Score of 75.7 tops every policy we evaluate, far above the 51.3 of the best camera planner (Tabs. 4 and 16). Lastly, we compare it with its closest counterpart, Alberti, the driving policy that Pictura trains by self-play, in the protocol of Pictura on the CARLA maps. It is far safer: its collision rate is 0.002 against 0.060, and it drives 106 km per infraction against 12, though it reaches fewer goals (Tab. 10 in Sec. C.3).

<!-- chunk {"id": "body-0048", "role": "body", "section": "Building Argus-Raster", "weight": 1.0} -->

Extending self-play to logged traffic closes the gap. On AlpaSim, however, the self-play-only policy trails the best camera planners, by 17.3 points on PAI and 7.1 on nuPlan (Tab. 4). AlpaSim differs from self-play in two ways. Its cars replay their logs and do not slow down when the ego brakes, so a cautious ego is hit from behind, a known log-replay artifact. Its logs also include highway drives, faster than self-play's towns and cities allow. Extending training with a mix of self-play and single-agent logged scenes for 342M steps, under 1% of its 60B training steps, raises its score to 89.3 on PAI and 96.2 on nuPlan, above every camera planner, at a cost of 4.5 points on HUGSIM, where its 71.2 stays well above the best planner's 51.3.

<!-- chunk {"id": "body-0049", "role": "body", "section": "Building Argus-Raster", "weight": 1.0} -->

Trajectory head drives as well as actions. The trajectory head, trained last on the frozen network, produces trajectories, as end-to-end planners commonly do. Using it to drive (last row of Tab. 4), Argus-Raster stays within 0.6 points of its scores with actions on every benchmark: turning the policy into a planner costs no driving quality.

<!-- chunk {"id": "body-0050", "role": "body", "section": "Rendered-camera versus vectorized policy", "weight": 1.0} -->

Most driving self-play policies do not observe the scene with visual cues: they read a vectorized state that the simulator gives them. We train such a policy, Vectorized, with the same RL recipe in self-play as Argus-Raster (Sec. B.2). Fig. 3 follows each of the two policies from simulation (blue) to the camera policy aligned from it with the same losses and data (orange); as Vectorized has no scene latents, the latent loss of its camera policy targets the pooled features of its observed elements. With this privileged input, Vectorized drives on par with Argus-Raster (blue): 90.9 against 88.8 on PAI, and 71.9 against 71.8 on HUGSIM. Argus-Raster, however, learns to drive from the same visual cues that the camera policy later receives, while Vectorized relies on a state that cameras do not give, asking the alignment to act on information it cannot observe.

<!-- chunk {"id": "body-0051", "role": "body", "section": "Rendered-camera versus vectorized policy", "weight": 1.0} -->

As a result, the camera policy aligned from Argus-Raster keeps a larger share of its score (orange in Fig. 3): 95% on PAI and 97% on HUGSIM, against 66% and 75% for the one aligned from Vectorized.

<!-- chunk {"id": "body-0052", "role": "body", "section": "Ablations", "weight": 1.0} -->

We ablate the trajectory head and the alignment (Sec. C.4).

<!-- chunk {"id": "body-0053", "role": "body", "section": "Ablations", "weight": 1.0} -->

Trajectory head. The trajectory head learns by DAgger: it drives during its own training, so it also learns from the states its own plans lead to (Sec. 3.1). Against behavior cloning, where it learns only from the states of the action head (Tab. 5a), DAgger pays off where errors compound: on the long scenes of PAI, 84.2 against 82.1, and on the harder scenarios of HUGSIM, 56.7 against 55.2, while the two are level on the short scenes of nuPlan, 95.9 and 96.0. The flow head also beats two MLP heads trained the same way, 81.7 and 76.3 on PAI: one that regresses a single plan with an L2 loss (MSE), and one that handles multi-modality by predicting 8 plans, trained winner-takes-all (WTA), as in DrivoR.

<!-- chunk {"id": "body-0054", "role": "body", "section": "Ablations", "weight": 1.0} -->

Alignment losses. The alignment of Argus simply sums three standard losses of prior alignment and distillation methods, with equal weights (Sec. 3.2). Tab. 5b removes each in turn, and no setting is best everywhere: without $\mathcal{L}_{V}$ on PAI (84.5), without $\mathcal{L}_{\text{KL}}$ on HUGSIM (59.1), and all three on nuPlan (95.9). The latent loss alone is a strong candidate, on par with all three on PAI (84.0 against 84.2) and above them on HUGSIM (59.1 against 56.7), while removing it costs 15.9 points on PAI. This further supports designing the self-play policy for alignment: since Argus-Raster drives from the same visual cues as the camera policy, matching its latents carries most of its driving. Every combination with the latent loss beats all camera planners on the three benchmarks (Tabs. 2 and 15): the alignment is robust to its losses, and weighting them may help further.

<!-- chunk {"id": "body-0055", "role": "body", "section": "Ablations", "weight": 1.0} -->

Alignment data. Fig. 4 varies the amount of camera views used for the alignment, and shows that little is needed: a quarter of our 1,579 collected NuRec scenes (Sec. A.6), 2.2 h of reconstructed views, already scores 80.1 on PAI, above the 78.4 of the best camera planner, TransFuser-K1, which imitates 1,800 h of logged driving. Half of the scenes score 82.9, within a point of the 83.9 reached with all of them. Argus thus needs little camera data: its driving comes from 5M hours of RL in simulation, and compute spent there, not camera hours, is what buys its performance.

<!-- chunk {"id": "body-0056", "role": "body", "section": "Conclusion", "weight": 1.5} -->

Argus shows that a policy learned by RL on rasterized camera views transfers to realistic camera images by aligning only its image encoder. Its driving head relies on visual cues that a pretrained image encoder also finds in real images, so a few hours of reconstructed camera views suffice, where imitation-learned planners need thousands of hours of logged driving. The camera policy keeps most of the driving of the raster policy, far more than one aligned from a vectorized policy, and outperforms in closed loop every imitation-learned camera planner we evaluate, everywhere but on Odyssey in reactive traffic. Driving skills can thus be bought with simulation compute. A larger image backbone already closes that gap and raises the PAI score from 84.2 to 87.3, though not the HUGSIM score, so stronger image encoders should carry more of the driving of the raster policy.

<!-- chunk {"id": "body-0057", "role": "body", "section": "Limitations", "weight": 1.5} -->

The raster twins need a few hours of 3D boxes, maps, and traffic-light states, which can be noisy, for the alignment. Our camera views are reconstructed: aligning on the logged frames also drives well, and evaluating on deployed camera data remains open.
