<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

ColNav: Uncertainty-Aware Spacetime Collision Checking with Bounding Volume Hierarchies

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Safe navigation for mobile robots in dynamic and uncertain environments requires planning paths that avoid collisions with other moving targets. Typically this involves forward propagating the robot motion and checking for collisions at sampled points in space and time. Such methods can miss collisions between sampled points and are not robust to uncertainty in the state estimates. We propose ColNav, a robust collision check formulation with geometric volumes. The key aspect of our approach is encoding the uncertainty in the targets' and the ego robot's positions and velocities into spacetime tubes, in two variants that consume bounded-set and Gaussian uncertainty descriptions, respectively. The tubes are organised in bounding volume hierarchies, so that a single tree traversal covers the entire horizon, rather than testing sampled time instants, and returns a robust geometric certificate together with an estimate of the time to collision. Static and dynamic obstacles share the same representation. Our approach reaches the goal with a 100% success rate under prediction model mismatch, where the best baseline reaches 65%, and maintains up to three times the clearance in dense traffic. We also validate real-time operation on a physical robot.

<!-- chunk {"id": "body-0003", "role": "body", "section": "Introduction", "weight": 1.5} -->

Mobile robots such as unmanned aerial vehicles (UAVs), ground vehicles (UGVs), and autonomous underwater vehicles (AUVs) typically operate in uncertain, dynamic environments and require real-time decision-making for safe navigation. Planning collision-free paths is necessary for robots operating in such environments. In practice, the robot can only estimate the states of the other agents through noisy sensor measurements, and the future motion has to be predicted. Planning safe paths with efficient collision checking in dynamic environments with uncertain state estimates remains a challenge.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

In this paper, we address uncertainty-aware collision checking for real-time planning in dynamic environments. The uncertainty in the predicted target states grows with the look-ahead time, and a check against a single predicted nominal trajectory becomes progressively less reliable over the horizon. Robust and fast planning instead requires efficient collision checks that reason about the set of states the ego robot and the targets can potentially occupy over the horizon.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

A common way to check for collisions in candidate paths for the robot is to forward propagate the motion of the body and test for intersections with obstacle boundaries for sampled points in space and time. These methods depend on time discretisation and can miss collisions that occur between sampled points, and can become inefficient for dynamic environments. Spacetime and continuous time methods treat the time-parametrised path as a curve in 3D. However, these methods generally plan on nominal predicted trajectories and therefore ignore uncertainties in the estimated and predicted states.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Fig. 1: Illustration of our approach in an experiment with UGVs. Our key idea is to turn uncertainty into geometry by encoding estimated and predicted uncertainty of each robot into its spacetime tube. A single BVH query over the whole horizon then certifies a trajectory and returns time to conflict.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

Localisation and target tracking systems typically provide covariance estimates or other uncertainty quantification of tracked targets' positions and velocities by fusing sensor observations. However, this information is rarely directly exploited in the planning or obstacle avoidance systems. Probabilistic collision avoidance methods often evaluate a risk or probability of collision by integrating over the planning horizon. They do not yield a fast worst-case geometric certificate to aid real-time planning requirements, for instance with sampling-based planners.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

To address these challenges, we propose ColNav, a novel approach for robust spacetime collision checking under estimation and prediction uncertainty. ColNav formulates a worst-case collision check on bounded sets and Gaussian state uncertainty into geometric volumes. Our approach can support different types of uncertainty quantification and is a natural fit for both Gaussian filters and set-membership estimators. In this paper, we show uncertainties over the planning horizon can be propagated in the spacetime tubes using bounded sets and Kalman Filter predictions. For efficient volume representation and intersection checking, we use bounding volume hierarchies (BVHs). This enables efficient and robust collision checks that give a geometric worst-case certificate along with the time of collision, which can be used for real-time planning by integrating ColNav with sampling-based planners. We perform closed-loop evaluations for navigation with an object tracker and sampling-based planner, and validate real-time operation on a physical robot.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

To summarise, our contributions are as follows: A robust spacetime collision checking formulation that encodes estimation and prediction uncertainty in the tubes, with two variants for bounded-set (ColNav-R) and Gaussian uncertainty (ColNav-C).

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

We build spacetime tubes with BVHs and provide a unified representation for both static and dynamic obstacles. A single traversal of the tree returns a worst-case certificate under stated assumptions, along with the time to conflict.

<!-- chunk {"id": "body-0011", "role": "body", "section": "Introduction", "weight": 1.5} -->

Evaluations in simulation show fewer missed collisions and higher success rates than baselines that use constant uncertainty over the horizon, and a discrete checker with growing uncertainty bands. Real robot experiments validate our approach for real-time planning. We will open-source our code to support further research.

<!-- chunk {"id": "body-0012", "role": "body", "section": "III-A Problem Statement", "weight": 1.0} -->

We consider a robot (the *ego robot*) navigating in 2D in an uncertain dynamic environment with static and dynamic obstacles (*targets*). Given a nominal, planned trajectory $\gamma_{o}$ for some finite horizon $T$, we seek to certify if the trajectory is collision-free, taking into account uncertainty in localisation, control, and target motion predictions.

<!-- chunk {"id": "body-0013", "role": "body", "section": "III-A Problem Statement", "weight": 1.0} -->

In this work, we assume constant velocity (CV) dynamics for the targets. This could in principle be replaced with more elaborate trajectory prediction models for target intent. However, integrating our approach with such a system is out of scope of this paper.

<!-- chunk {"id": "body-0014", "role": "body", "section": "III-B Workspace-time", "weight": 1.0} -->

Each robot moves in the plane, with the position of robot $i$ at time $t$ denoted $p_{i}(t)\in\mathbb{R}^{2}$. We append time as a third coordinate to form the workspace-time, which we will refer to as just *spacetime* for the remainder of this paper: A time-parametrised trajectory is a curve $t\mapsto(p_{i}(t),t)\subset\mathcal{Z}$, i.e. the lift of the planar motion into spacetime. The key advantage of this lift is that the temporal coupling of a collision is encoded geometrically: two trajectory curves can only intersect at equal $t$, so a spacetime intersection automatically enforces simultaneity. Projecting a spacetime curve onto $\mathbb{R}^{2}$ recovers the geometric path. The 2-D path and the speed profile together determine the curve.

<!-- chunk {"id": "body-0015", "role": "body", "section": "III-C From Curves to Volumes", "weight": 1.0} -->

Fig. 2: Construction of the spacetime volumes for a crossing encounter between the ego robot (green) and a target (blue), over a horizon T. (left) Sweeping the nominal trajectories (dashed) by the body extents, with the safety margin applied to the ego robot, gives tubes of constant cross-section. (middle) Propagating the uncertainty gives ℛo and ℛi, whose intersection is shaded. (right) The same volumes organised in bounding volume hierarchies, with the conflict as the trees report it in red. The boxes over-approximate the intersection and serve only to prune. The triangle-triangle test at the leaves resolves it exactly for the meshes.

<!-- chunk {"id": "body-0016", "role": "body", "section": "III-C From Curves to Volumes", "weight": 1.0} -->

Robots have a finite physical extent. Robot $i$'s shape is modelled as a compact convex set $\mathcal{K}_{i}\subset\mathbb{R}^{2}$, where $\mathcal{K}_{i}$ is expressed in the robot's body frame, aligned to its heading $\psi_{i}$. We assume that the heading is aligned with the robot's velocity direction (no drift), and that the body extent is aligned with the nominal heading. The effect of heading errors on the body extent is discussed in Sec. IV-A. The shapes of objects being tracked are assumed to be known. However, this can be generalised by applying extended object tracking algorithms to estimate the shape along with the kinematic states for objects of arbitrary shapes, but it is out of scope for this study.

<!-- chunk {"id": "body-0017", "role": "body", "section": "III-C From Curves to Volumes", "weight": 1.0} -->

For a finite time horizon, $t\in[0,T]$, the region occupied by robot $i$ in spacetime is a tube. Given the spacetime tubes of two robots, collision between the robots is a non-empty intersection of their tubes (Fig. 2). A safety distance $d_{s}\geq 0$ is incorporated by dilating the ego robot's tube by $B(d_{s})$.

<!-- chunk {"id": "body-0018", "role": "body", "section": "III-D Uncertainty Representation", "weight": 1.0} -->

To directly encode uncertainty into the spacetime tubes, we make appropriate assumptions and dilate the spacetime tubes, turning the intersection test into a robust collision check (see Fig. 2). The ego robot follows a nominal path $\gamma_{o}$ with speed $\bar{u}(t)$ through the means of a path-following controller and speed controller, respectively. Its localisation and tracking errors are small when compared to the uncertainty in targets' predicted states over the horizon. We therefore assume its spacetime volume does not grow over the considered horizon. We consider the states of the targets to be estimated by the ego robot using a target tracking filter that estimates the pose and velocity of the targets. The target spacetime volumes grow throughout the horizon as the uncertain speed and velocity direction estimates are assumed to lie in some bounded sets. The specific volume obtained depends on our assumptions and how these sets are constructed, based on information provided by the tracking filter (Sec. IV).

<!-- chunk {"id": "body-0019", "role": "body", "section": "III-D Uncertainty Representation", "weight": 1.0} -->

We write $\mathcal{X}_{o}(t)$ and $\mathcal{X}_{i}(t)$ for the resulting uncertainty bands, the sets in which the position error of the ego robot $o$ and target $i$ are assumed to lie at time $t$. By the assumptions above, $\mathcal{X}_{o}$ is constant over the horizon while $\mathcal{X}_{i}(t)$ grows with it, and both are given explicitly in Sec. IV, where these bands are used to formulate the robust collision test.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Spacetime Volume Generation for Robust Collision Checking", "weight": 1.0} -->

In this section we first state the robust collision test and the assumptions under which it certifies a trajectory, and then present two methods for constructing the uncertainty bands it relies. Fig. 2 illustrates the method. The tracker's estimates and uncertainties are turned into uncertainty bands, either from bounded sets (ColNav-R, Sec. IV-B) or from EKF predictions (ColNav-C, Sec. IV-C), and the resulting volumes are meshed and organised in BVHs (Sec. V-B). One traversal then evaluates the robust test of Sec. IV-A over the whole horizon and returns an estimate of the time to conflict.

<!-- chunk {"id": "body-0021", "role": "body", "section": "IV-A The Robust Collision Test", "weight": 1.0} -->

In the robust formulation, every uncertain quantity is confined to a bounded set, and we determine whether a collision occurs for any admissible realisation. A trajectory can collide with target $i$ if the spacetime reachable volumes intersect, where $\mathcal{R}_{o}$ and $\mathcal{R}_{i}$ denote the reachable tubes of the ego robot and an arbitrary target $i$, defined as with cross-section of the tube at time $t$, $\mathcal{C}_{i}(t)$ computed as i.e., the body extent $\mathcal{K}_{i}$ inflated by the uncertainty band $\mathcal{X}_{i}$ and the safety margin $B(d_{s})$ for the ego robot. A trajectory is declared collision-free only if fails for every target and every static obstacle. The resulting certificate holds under the following assumptions: The heading error does not rotate the body extent, i.e. $\mathcal{K}_{i}$ stays aligned with the nominal heading.

<!-- chunk {"id": "body-0022", "role": "body", "section": "IV-A The Robust Collision Test", "weight": 1.0} -->

A heading error $\theta$ moves a point of the body by at most $2r_{i}\sin(|\theta|/2)$, where $r_{i}$ is the circumradius of $\mathcal{K}_{i}$. This displacement can be absorbed by the safety margin $d_{s}$, as the test depends only on the combined margin of both robots.

<!-- chunk {"id": "body-0023", "role": "body", "section": "IV-A The Robust Collision Test", "weight": 1.0} -->

The ego tube, which follows a curved path, is resolved finely enough that the interpolation error between stations (Sec. V-A) is negligible compared to the safety margin $d_{s}$.

<!-- chunk {"id": "body-0024", "role": "body", "section": "IV-A The Robust Collision Test", "weight": 1.0} -->

If, in addition, the true states lie in the assumed bounded sets, a negative test certifies that no admissible realisation collides over the horizon. When the sets are confidence regions, the certificate is conditional on the true states lying in those regions. For the Gaussian regions of Sec. IV-C, this holds per time instant under the linearised model, not jointly over the horizon.

<!-- chunk {"id": "body-0025", "role": "body", "section": "IV-A The Robust Collision Test", "weight": 1.0} -->

The two methods below differ only in how the band $\mathcal{X}_{i}(t)$ in is obtained. The first (*ColNav-R*) builds *reachable tubes* by assuming the positions and velocities lie in bounded sets, giving a volume that contains every admissible realisation. The second (*ColNav-C*) builds *confidence tubes* by propagating the tracker covariance with an extended Kalman Filter (EKF) and thresholding at $k\sigma$, giving a volume whose cross-section at each time contains the target with a stated probability under the linearised prediction.

<!-- chunk {"id": "body-0026", "role": "body", "section": "IV-B ColNav-R: Spacetime Tubes from Bounded Sets", "weight": 1.0} -->

In this section, we discuss one approach to compute the uncertainty bands, i.e. $\mathcal{X}(t)$ in from bounded sets.

<!-- chunk {"id": "body-0027", "role": "body", "section": "IV-B ColNav-R: Spacetime Tubes from Bounded Sets", "weight": 1.0} -->

Sweeping the bands, the displacement at time $t$ lies in the annular sector of radii $t(\hat{s}_{i}-\delta s_{i})$ and $t(\hat{s}_{i}+\delta s_{i})$ spanning $\pm\delta\psi_{i}$ about $\hat{\psi}_{i}$. We use the body-frame box, which is an outer approximation of the reachable set whose extents along the along-track and cross-track directions, $\hat{u}$ and $\hat{n}$, are given: where $\hat{s}_{i}t(1-\cos\delta\psi_{i})$ in accounts for the curvature of the sector, whose corners at $\psi_{i}=\hat{\psi}_{i}\pm\delta\psi_{i}$ fall short of the nominal displacement $\hat{s}_{i}t$.

<!-- chunk {"id": "body-0028", "role": "body", "section": "IV-B ColNav-R: Spacetime Tubes from Bounded Sets", "weight": 1.0} -->

The uncertainty band $\mathcal{X}_{i}(t)$ is the body-frame box with half-widths $\sigma_{\parallel,i}(t)$ and $\sigma_{\perp,i}(t)$, which contains the sector for $\delta\psi_{i}\leq\pi/2$ and $\delta s_{i}\leq\hat{s}_{i}$.

<!-- chunk {"id": "body-0029", "role": "body", "section": "IV-B ColNav-R: Spacetime Tubes from Bounded Sets", "weight": 1.0} -->

*Ego robot:* We assume the localisation error in the state estimation to be the main source of the position error, and take $\sigma_{\parallel,o}$, $\sigma_{\perp,o}$ to be constant for the ego. Therefore, the ego tube $\mathcal{R}_{o}$ has a fixed-size cross-section along the horizon that depends on the extent of the robot, the safety margin $d_{s}$ and a set from which we assume the initial position is contained.

<!-- chunk {"id": "body-0030", "role": "body", "section": "IV-B ColNav-R: Spacetime Tubes from Bounded Sets", "weight": 1.0} -->

The bands $\mathcal{X}_{o}$ and $\mathcal{X}_{i}(t)$ complete the cross-section, and with it the volumes -. Constant half-widths $\sigma_{\parallel,o},\sigma_{\perp,o}$ are used for the ego robot, and the half-widths - for the targets.

<!-- chunk {"id": "body-0031", "role": "body", "section": "IV-B ColNav-R: Spacetime Tubes from Bounded Sets", "weight": 1.0} -->

*Source of the bounds:* The construction is agnostic to how the bounded sets are obtained. Set-membership estimators under unknown-but-bounded noise, such as zonotopic Kalman Filters, return a set that provably contains the state. For Gaussian filters, the bounded sets can be taken as $k\sigma$ regions of the estimated covariance and the reachable sets are conditional on the probability that the true state lies in those regions. In the latter case, we set $\delta s_{i}=k\sigma_{s,i}$ and $\delta\psi_{i}=k\sigma_{\psi,i}$, with the errors in heading $\sigma_{\psi}$, speed $\sigma_{s}$, and position typically obtained from an object tracker.

<!-- chunk {"id": "body-0032", "role": "body", "section": "IV-B ColNav-R: Spacetime Tubes from Bounded Sets", "weight": 1.0} -->

If the covariances in the positions are known, the initial half-widths are $k\sigma_{\parallel,i}$ and $k\sigma_{\perp,i}$, with the body-frame standard deviations computed as where $[P_{i}]_{pp}$ denotes the covariance matrix of the position $\bar{p}=[x,y]^{\top}$, which can be obtained from the object tracker. The rotation matrix $R_{\psi,i}=[\hat{u}\;\;\hat{n}]$ transforms $[P_{i}]_{pp}$ into body frame, thereby obtaining $\sigma_{\parallel,i}$ and $\sigma_{\perp,i}$. For the ego robot we can use a $k\sigma$ envelope of its position covariance $[P_{o}]_{pp}$.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Mean propagation with the tubes", "weight": 1.0} -->

Each target is tracked by an EKF with state vector for target $i$ in the polar form $\mathbf{x}_{i}=[x_{i},\,y_{i},\,s_{i},\,\psi_{i}]$, with CV dynamics described as follows: where target $i$ with an estimated position $p_{i}=[x_{i},\,y_{i}]^{\top}$ moves at constant speed $s_{i}$ along constant heading $\psi_{i}$. Therefore, given states $\mathbf{x}_{i}$ of target $i$, the mean position at time $t$ is propagated with CV prediction.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Covariance propagation with the tubes", "weight": 1.0} -->

We propagate the EKF covariance forward in time with continuous-time EKF predictions: where $\Phi_{i}(t)$ is the linearised transition matrix, $\Phi_{i}=I+A_{i}t$, and $A_{i}$ is the Jacobian, and $Q_{i}(t)$ is the accumulated process noise over the horizon, from the injected acceleration and turn-rate noise.

<!-- chunk {"id": "body-0035", "role": "body", "section": "Covariance propagation with the tubes", "weight": 1.0} -->

It is built from a continuous white-noise-acceleration (CWNA) model: on a single scalar axis $[p,\dot{p}]^{\top}$ driven by white acceleration of power spectral density (PSD) $q$, the accumulated covariance over a horizon $t$ is For the polar CV model, white noise enters from acceleration (PSD $q_{s,i}=\sigma_{a,i}^{2}$) on speed $s$ and turn rate (PSD $q_{\psi,i}=\sigma_{\omega,i}^{2}$) on heading $\psi$, collected in $Q_{c,i}=\mathrm{diag}(q_{s,i},\,q_{\psi,i})$ and injected onto the velocity states through $G=[\,0_{2\times 2}\ \ I_{2}\,]^{\top}$.

<!-- chunk {"id": "body-0036", "role": "body", "section": "Covariance propagation with the tubes", "weight": 1.0} -->

Since the CV Jacobian is nilpotent ($A_{i}^{2}=0$), $\Phi_{i}(t)=I+A_{i}t$ is the exact transition matrix of the model linearised at the current estimate, and the accumulated process noise evaluates in closed form to where $J_{i}$ is the velocity Jacobian of the polar model and the non-zero block of $A_{i}$, defined as where $\nu_{i}=(s_{i},\psi_{i})$. Mapping the velocity-state process noise into position through $J_{i}Q_{c,i}J_{i}^{\top}$ is the standard input-Jacobian construction of the state-space process noise. Each block of is the matching entry of the scalar CWNA structure with the scalar $q$ replaced by the two-channel $Q_{c,i}$.

<!-- chunk {"id": "body-0037", "role": "body", "section": "Covariance propagation with the tubes", "weight": 1.0} -->

$\sigma_{\perp,i}(t)$ are obtained by projecting the predicted position covariance $[P_{i}(t)]_{pp}$ onto the body-frame axes.

<!-- chunk {"id": "body-0038", "role": "body", "section": "Covariance propagation with the tubes", "weight": 1.0} -->

*Anisotropic uncertainty ellipse:* unlike Sec. IV-B, where the band is the body-frame box -, here $\mathcal{X}_{i}(t)$ is the $k\sigma$ ellipse of the predicted position block, with body-frame semi-axes $k\sigma_{\parallel,i}(t)$ and $k\sigma_{\perp,i}(t)$. The two bands enter the mesh construction of Sec. V-A through their support functions alone, so the volumes, the BVHs and the queries are otherwise identical.

<!-- chunk {"id": "body-0039", "role": "body", "section": "Numerical Implementation", "weight": 1.0} -->

In this section, we describe how the tubes - are constructed as meshes and how the robust test is evaluated efficiently with BVHs. Each volume is tessellated into a triangle mesh and organised in a BVH, a binary tree of nested AABBs. Two meshes are tested by descending both trees together while pruning every pair of subtrees whose boxes are disjoint. Both dynamic and static obstacles share a common representation. The meshes and BVHs of all targets and obstacles form a scene built once per control cycle. The BVH implementation is built using threepp, whose bindings provide the curve primitives and the BVH.

<!-- chunk {"id": "body-0040", "role": "body", "section": "V-A Mesh Generation", "weight": 1.0} -->

Each volume is built according to -. The horizon is divided into $n_{t}$ time stations, at each of which the cross-section $\mathcal{C}(t)$ of is approximated as a ring of $n_{r}$ vertices in the constant-time plane, and consecutive rings are joined by quads. The construction relies on support functions.

<!-- chunk {"id": "body-0041", "role": "body", "section": "V-A Mesh Generation", "weight": 1.0} -->

For a compact set $\mathcal{A}\subset\mathbb{R}^{2}$ and a direction $d(\phi)=(\cos\phi,\sin\phi)^{\!\top}$, the support function $h_{\mathcal{A}}(\phi)=\max_{a\in\mathcal{A}}d(\phi)^{\!\top}a$ locates the supporting line of $\mathcal{A}$ with normal $d(\phi)$, so that $\mathcal{A}$ lies in the half-plane $\{x:d(\phi)^{\!\top}x\leq h_{\mathcal{A}}(\phi)\}$, and a convex set is the intersection of these half-planes over all $\phi$.

<!-- chunk {"id": "body-0042", "role": "body", "section": "V-A Mesh Generation", "weight": 1.0} -->

They are additive under Minkowski sums, $h_{\mathcal{A}\oplus\mathcal{B}}=h_{\mathcal{A}}+h_{\mathcal{B}}$, and positively homogeneous, $h_{\lambda\mathcal{A}}=\lambda h_{\mathcal{A}}$ for $\lambda\geq 0$, which is what makes them convenient here: a cross-section assembled from several uncertainty terms is evaluated as a sum of scalars per direction, and no set is ever formed explicitly.

<!-- chunk {"id": "body-0043", "role": "body", "section": "V-A Mesh Generation", "weight": 1.0} -->

The support of is the sum of its terms, where a rectangular body of length $l_{i}$ and width $w_{i}$ contributes $h_{\mathcal{K}_{i}}(\phi)=\tfrac{l_{i}}{2}|\cos\phi|+\tfrac{w_{i}}{2}|\sin\phi|$ and the safety margin contributes the constant $d_{s}$ to the ego robot only. Only the band term distinguishes the two methods of Sec. IV: where is the box of ColNav-R, with half-widths -, and the ellipse of ColNav-C, with $\Sigma_{i}(t)=R^{\!\top}_{\psi,i}[P_{i}(t)]_{pp}R_{\psi,i}$ the predicted position block rotated into the body frame. Both reduce with $k=0$ to the body extent and the safety margin alone, and the ego robot is obtained from either with constant half-widths.

<!-- chunk {"id": "body-0044", "role": "body", "section": "V-A Mesh Generation", "weight": 1.0} -->

The ring is the polygon of the supporting lines at the $n_{r}$ directions, each vertex the intersection of two consecutive lines. A convex set lies inside all of its supporting half-planes, so the ring circumscribes $\mathcal{C}(t)$ and each ring is a certified outer approximation of its cross-section: the rectangular terms are reproduced exactly when the sampled directions include the body axes, since the supporting lines then pass through the corners, while the curved terms are over-covered by at most a factor $\sec(\pi/n_{r})$.

<!-- chunk {"id": "body-0045", "role": "body", "section": "V-A Mesh Generation", "weight": 1.0} -->

Between stations the mesh interpolates linearly. For the targets and static obstacles, this is exact whenever the centre moves at constant velocity and the half-widths are affine in $t$, as they are for ColNav-R by -. For ColNav-C, the interpolation over-covers wherever $h_{\mathcal{X}_{i}}(\phi,t)$ is convex in $t$, as it is absent a negative position-velocity correlation. For the ego robot, whose path is curved and whose body axes rotate, the interpolated mesh only approximates the swept volume. Its error per interval is at most $\kappa_{\max}\ell^{2}/8+r_{o}\,\Delta\psi$, where $\ell$ and $\Delta\psi$ are the arc length and heading change between consecutive stations, $\kappa_{\max}$ is the maximum path curvature and $r_{o}$ the circumradius of $\mathcal{K}_{o}$.

<!-- chunk {"id": "body-0046", "role": "body", "section": "V-A Mesh Generation", "weight": 1.0} -->

Assumption (A2) requires this error to be small compared with $d_{s}$.

<!-- chunk {"id": "body-0047", "role": "body", "section": "V-A Mesh Generation", "weight": 1.0} -->

*Targets:* the station centres lie on the segment from $(\hat{p}_{i},0)$ to $(\hat{p}_{i}+\hat{s}_{i}T\hat{u}_{i},\,T)$ given by the CV prediction, and the body axes are constant over the horizon.

<!-- chunk {"id": "body-0048", "role": "body", "section": "V-A Mesh Generation", "weight": 1.0} -->

*Ego robot:* the waypoints, each with a leg speed $\bar{u}_{j}$, define a Catmull-Rom path that is sampled at $n_{s}$ points equally spaced in arc length, lifted to time by and thinned to the $n_{t}$ stations with a central-difference tangent at each. By Sec. III-D the cross-section is the same at every station, so only the centre and the body axes vary along the horizon.

<!-- chunk {"id": "body-0049", "role": "body", "section": "V-A Mesh Generation", "weight": 1.0} -->

*Static obstacles* are prisms spanning $[0,T]$: a cylinder for circular regions, or a polygon for arbitrary, possibly concave, footprints. A concave footprint is extruded directly rather than through -, which assumes a convex cross-section. The BVH and the queries of Sec. V-B are unaffected.

<!-- chunk {"id": "body-0050", "role": "body", "section": "V-B BVH Construction and Queries", "weight": 1.0} -->

Each mesh is organised in a BVH by recursively sorting its triangles by centroid along the longest axis of the node box and splitting at the median, until a node holds at most $L$ triangles. The robust test is the simultaneous descent of both trees. Node pairs with disjoint boxes are pruned, and leaf pairs are resolved by Möller's exact triangle-triangle test, which also yields the segment on which two triangles intersect. These segments sample $\partial\mathcal{R}_{o}\cap\partial\mathcal{R}_{i}$, as shown in Fig. 2. Before the traversal, the cross-sections at $t=0$, i.e. the first rings of both meshes, are tested for overlap in the plane, using a separating-axis test for convex rings. If they overlap, a conflict with $t^{\star}_{i}=0$ is reported. Otherwise, the volumes intersect if and only if their lateral surfaces do, since cross-sections that are disjoint at $t=0$ must touch before they overlap.

<!-- chunk {"id": "body-0051", "role": "body", "section": "V-B BVH Construction and Queries", "weight": 1.0} -->

The time-to-conflict $t^{\star}_{i}$ is estimated from the earliest segment midpoint. Each triangle spans one station interval $\Delta t=T/(n_{t}-1)$, so this estimate exceeds the true earliest conflict time by at most $\Delta t/2$ (0.09 s in our setup). The position coordinates of the same segment locate the conflict.

<!-- chunk {"id": "body-0052", "role": "body", "section": "Results and Discussion", "weight": 1.0} -->

In this section, we evaluate ColNav and compare it with fast discrete and continuous collision checkers. First, we evaluate how reliably ColNav detects collisions by driving the robot on a fixed nominal path, and test its robustness in scenarios with prediction model mismatch and degraded sensors. In the closed-loop evaluation, each checker is used inside a sampling-based receding-horizon planner, and we measure success rates in reaching the goal and minimum clearance to obstacles. Real robot validation is also performed with a UGV.

<!-- chunk {"id": "body-0053", "role": "body", "section": "VI-A Setup", "weight": 1.0} -->

We use the F1-tenth simulator and use an Ackermann-steering UGV for the experiments. For tracking targets in the environment, the joint probabilistic data association (JPDA) filter is used. Both versions of ColNav are driven by the same JPDA tracker so that the comparison isolates the uncertainty envelope model rather than the estimator. For ColNav-R the initial sets are formed as $k\sigma$ regions of the tracker's position and velocity covariances. With ColNav-C, the covariance is propagated directly.

<!-- chunk {"id": "body-0054", "role": "body", "section": "VI-A Setup", "weight": 1.0} -->

We evaluate ColNav-R and ColNav-C against the following collision checkers chosen as baselines: (i) a discrete checker from FCL where we inflate the targets by a $k\sigma$ envelope of $\sigma_{\parallel,i},\sigma_{\perp,i}$ constant over the horizon; (ii) FCL discrete checker with targets inflated with the bounded set uncertainty -; (iii) a swept volume BVH checker, analogous to the approach of, with target uncertainty accounted the same way as (i); The extent of the ego robot is inflated with the safety margin and the localisation uncertainty for all checkers, as described in Sec. IV-A.

<!-- chunk {"id": "body-0055", "role": "body", "section": "VI-A Setup", "weight": 1.0} -->

Three scenarios are used for the evaluations, where the ego robot is moving on a nominal path towards a goal and has to avoid approaching targets: (i) scenario 1 with two targets crossing at $2-3$ times the speed of the ego; (ii) scenario 2 with two targets manoeuvring at a constant turn rate; (iii) a traffic scenario with five crossing targets with constant velocities. We simulate the scenarios under two sensor noise conditions, with $\eta=0.02$ m for the nominal lidar range noise, and $\eta=0.10$ represents a degraded sensor case.

<!-- chunk {"id": "body-0056", "role": "body", "section": "VI-A Setup", "weight": 1.0} -->

For the closed-loop evaluation, we evaluate ColNav and the other collision checkers for real-time planning with a sampling-based receding horizon planner. With ColNav, the target and obstacle BVHs are built and checked for collisions against each candidate trajectory. The planner evaluates a finite set of discretised control behaviours with each candidate $\gamma_{j}$ corresponding to a fixed speed $u_{j}\in\{0,..,u_{c}\}$ m/s and heading $\psi_{j}\in\{-\psi_{m},..,\psi_{m}\}$ over the planning horizon. Each candidate trajectory is given a cost: where $c\in\{0,1\}$ and $t^{\star}_{j}$ is the minimum time to a conflict if there are collisions, and $c=0$ in case there are none. The costs penalise changes in speed $\Delta u$ and heading $\Delta\psi$, with an additional penalty slowing from the cruise speed $u_{c}=2$ m/s.

<!-- chunk {"id": "body-0057", "role": "body", "section": "VI-A Setup", "weight": 1.0} -->

We use a horizon $T=3$ s with time steps of $0.3$ s.

<!-- chunk {"id": "body-0058", "role": "body", "section": "VI-B Open-loop evaluation", "weight": 1.0} -->

In this experiment, we simulate the ego robot along a fixed nominal path. The collision detectors are evaluated on their false negative rates (FNR), computed by checking for collisions at the planning steps using the predicted motion of the targets with the CV model against ground truth by testing if bodies actually overlap during this horizon. We run these evaluations over $20$ trials for $k=0,1,2,3$, and the cumulative FNRs are summarised in Fig. 3.

<!-- chunk {"id": "body-0059", "role": "body", "section": "VI-B Open-loop evaluation", "weight": 1.0} -->

Fig. 3: FNR plotted for scenarios 1 and 2 under nominal and degraded sensor conditions. Discrete and BVH-swept maintain a constant kσ envelope over the horizon. Discrete-R uses the same growing bands as ColNav-R but tests at sampled times.

<!-- chunk {"id": "body-0060", "role": "body", "section": "VI-B Open-loop evaluation", "weight": 1.0} -->

In both scenarios, the FNR largely remains flat with increasing $k$ for the baselines that assume constant uncertainty throughout the horizon. In scenario 1, the FNR falls to near zero with both ColNav variants and discrete-R for $k=3$, whereas for the swept-BVH checker, it is $0.122$, despite the FPR being comparable for all the checkers, in the range of $0.05-0.07$. This reveals that an uncertainty envelope growing with time reduces missed collisions, as opposed to inflating the tubes with a constant $k\sigma$ envelope. In scenario 2 with the manoeuvring targets, a new source of uncertainty enters, i.e., the error in the prediction model, and the gap between the baselines and ColNav-C is larger. ColNav-C performs better than ColNav-R in this case, even under sensor degradation. This is attributed to ColNav-C accounting for the uncertainty in the prediction model through the process noise $Q_{c}$, whereas ColNav-R only propagates uncertainties in the estimated velocity.

<!-- chunk {"id": "body-0061", "role": "body", "section": "VI-B Open-loop evaluation", "weight": 1.0} -->

However, this conservative nature of ColNav-C also results in an increase in FPR at $k=2$ by up to $5$ times that of ColNav-R and up to $2$ times greater under sensor degradation.

<!-- chunk {"id": "body-0062", "role": "body", "section": "VI-C Evaluation with a sampling-based planner", "weight": 1.0} -->

We perform closed-loop evaluations with the ego robot being controlled with the sampling-based planner, with planning costs as given. Simulations are repeated for 20 trials with each checker at $k=2$, and we define success rate as $\%$ of trials where the ego robot avoids collisions and reaches the goal. The minimum clearance ($d_{c}$) is defined as the true distance between the bodies at the closest point of approach. The mean time to reach the goal ($t_{g}$) is computed only for successful runs. The results are reported in Table I.

<!-- chunk {"id": "body-0063", "role": "body", "section": "VI-C Evaluation with a sampling-based planner", "weight": 1.0} -->

We observe that ColNav-C records the highest clearance and success rates in all scenarios. In scenario 3, discrete-R is comparable to ColNav-R on all metrics, but in scenario 2 with the manoeuvring targets, the rate of the former is lower at both noise levels. This indicates that despite using the same uncertainty bands, a discrete checker can fail under prediction uncertainty. In scenario 2, the best-performing baseline only reaches the goal in $65\%$ and $30\%$ of the trials under the two sensor noise cases. ColNav-C reaches the goal in all trials with $\eta=0.02$ and in $70\%$ of trials with $\eta=0.1$, while ColNav-R reaches it in $55\%$ and $60\%$ of the trials. The baselines reach the goal more reliably in scenario 3, but report lower clearances compared to the two ColNav variants.

<!-- chunk {"id": "body-0064", "role": "body", "section": "VI-C Evaluation with a sampling-based planner", "weight": 1.0} -->

In scenario 3, ColNav-C records $3$ and $1.6$ times the clearance of the strongest baseline, the swept BVH checker under the two noise conditions, with only $8.2\%$ and $4.6\%$ added time to reach goal.

<!-- chunk {"id": "body-0065", "role": "body", "section": "VI-C Evaluation with a sampling-based planner", "weight": 1.0} -->

The mean compute time for collision checking with ColNav with $5$ targets using $35$ candidate trajectories is $22$ ms with an Intel Core i7-12700H CPU. The discrete checker takes $2$ ms, but it operates on box primitives and does not traverse a tree. The swept BVH checker takes $42$ ms.

<!-- chunk {"id": "body-0066", "role": "body", "section": "VI-D Real Robot Experiments", "weight": 1.0} -->

We also validate our approach with end-to-end perception and collision avoidance planning on a Jetracer UGV (see Fig. 1). We implement a JPDA filter to track targets and run the sampling-based planner at $3.3$ Hz using ColNav with $35$ candidate trajectories, on a Jetson Nano with $4$ GB RAM. The ego robot navigates to a goal $4.25$ m away with $u_{c}=1$ m/s, in an environment with one static obstacle and one target that moves with a mean speed of $0.8$ m/s. We repeat five trials each with the two ColNav methods, and summarise the results in Table II.

<!-- chunk {"id": "body-0067", "role": "body", "section": "VI-D Real Robot Experiments", "weight": 1.0} -->

ColNav-C records a lower $d_{c}$ at the closest point of approach to an obstacle, contrary to the results in Sec. VI-C. This is because in the experimental scenario, the conservative nature of ColNav-C makes the ego robot choose the safer but longer path at the start of the trial that drives it around the static obstacle, as seen in Fig. 4. It avoids the target early but records lower clearance as it drives closer to the static obstacle. Meanwhile, with ColNav-R, the ego robot drives straight toward the goal and then stops and takes a longer turn to avoid the incoming target.

<!-- chunk {"id": "body-0068", "role": "body", "section": "VI-D Real Robot Experiments", "weight": 1.0} -->

Fig. 4: Snapshots from individual real robot trials depicting the obstacle, ego with its path followed, the target and its tracked trajectory, and a top-down view of their spacetime tubes. The planned path for the ego and the target predictions and their tubes are also visualised.

<!-- chunk {"id": "body-0069", "role": "body", "section": "Conclusions and Future Work", "weight": 1.0} -->

In this paper, we propose a novel approach for robust collision checking in spacetime. With our approach, prediction and estimation uncertainties are encoded into spacetime tubes, based on bounded sets and Gaussian filter uncertainty propagation. It also provides a unified representation for static and dynamic obstacles, with both built as BVHs, and a single tree traversal gives a deterministic certificate and a time to collision. Evaluations show that our approach achieves greater success rates under degraded sensor conditions and prediction model mismatch as compared to baselines that maintain a constant uncertainty over the horizon, or use a discretised checker with the same uncertainty bands. ColNav-C reports near-zero FNR at $k=3$ under sensor degradation and a mismatched prediction model. We also validate our approach in real robot experiments with a UGV.

<!-- chunk {"id": "body-0070", "role": "body", "section": "Conclusions and Future Work", "weight": 1.0} -->

This study focuses on worst-case collision testing using spacetime volumes. It gives a worst-case certificate based on the geometry for a chosen confidence level or uncertainty model. The certificate relies on assumptions (A1)-(A2). Removing them, by adding a rotation margin and an ego interpolation margin to the cross-sections, is left for future work. Future work will also extend the approach to evaluate a probabilistic collision risk metric by integrating over volume intersections. Further, in our experiments, both methods are driven by a Gaussian tracker, so the check performed by ColNav-R is conditional on the $k\sigma$ sets containing the true state. Pairing ColNav-R with a set-membership estimator is therefore a natural extension.
