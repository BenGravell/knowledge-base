<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Runtime Safety Assurance for Learning-enabled Control of Autonomous Driving Vehicles

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Providing safety guarantees for Autonomous Vehicle (AV) systems with machine-learning-based controllers remains a challenging issue. In this work, we propose Simplex-Drive, a framework that can achieve runtime safety assurance for machine-learning enabled controllers of AVs. The proposed Simplex-Drive consists of an unverified Deep Reinforcement Learning (DRL)-based advanced controller (AC) that achieves desirable performance in complex scenarios, a Velocity-Obstacle (VO) based baseline safe controller (BC) with provably safety guarantees, and a verified mode management unit that monitors the operation status and switches the control authority between AC and BC based on safety-related conditions. We provide a formal correctness proof of Simplex-Drive and conduct a lane-changing case study in dense traffic scenarios. The simulation experiment results demonstrate that Simplex-Drive can always ensure operation safety without sacrificing control performance, even if the DRL policy may lead to deviations from the safe status.

<!-- chunk {"id": "body-0003", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

As higher levels of autonomy and intelligence of Autonomous Vehicles (AV) are demanded, there is a growing trend of utilizing data-driven machine-learning (ML) techniques (e,g, Deep Reinforcement Learning, DRL) in AV systems, due to their model-free flexibility and experience learning capabilities. The machine-learning based approaches can achieve superior performance in the control of systems with complex dynamics in dynamic environments.

<!-- chunk {"id": "body-0004", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

However, the integration of ML components in the system control framework poses a significant challenge to the safety verification of AV systems. The black-box nature of ML units and lack of explicit logic explainability, prevent using conventional formal verification methods at the design time. The control policies of ML units are derived from the training dataset, hence their safety assurance are implicitly determined by the training data. However, there are no applicable metrics and approaches for the validation and verification of datasets, and hence data-driven component. As a result, the lack of safety assurance prohibits the massive application of ML techniques in safety-critical AV systems.

<!-- chunk {"id": "body-0005", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

To address the above challenge, in this paper we seek to leverage the runtime assurance approach and propose a Simplex-Drive framework for the control of AVs. The framework is built upon the basic Simplex architecture, where the system keeps track of its status at run time, and if necessary, switches the control authority from an unverified performance controller to a proved safe controller to guarantee the runtime safety. When the safe controller is in control, we further incorporate a verified mechanism to enable Simplex-Drive to switch the authority back to the performance controller if safe states can be recovered, so as to restore control performance. In this manner, the system can incorporate ML-based components without requiring correct-by-construction properties at the design stage, while still ensuring provable safety of the overall composite system at run time. Taking the advantage of the Simplex-Drive architecture, this study focuses on the runtime assurance design of Reinforcement Learning-enabled AV controllers with applications to lane-changing scenarios. The primary contributions of this paper are as follows: Development of the novel Simplex-Drive architecture for the control of AVs, which can provide provable runtime safety assurance for control systems containing data-driven components.

<!-- chunk {"id": "body-0006", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

Development of a control module with runtime assurance for lane-changing control of AVs, which consists of an unverified DRL-based performance controller and a verified Optimal Reciprocal Collision Avoidance (ORCA, ) based safe controller. We provide formal safety specifications for lane-changing control tasks and a set of formal proofs of the correctness of the overall framework.

<!-- chunk {"id": "body-0007", "role": "body", "section": "INTRODUCTION", "weight": 1.5} -->

Demonstration of the advantages of Simplex-Drive through comparative evaluations based on a number of simulated lane-changing scenarios. The open-source code of Simplex-Drive is available:\The remainder of the paper is organized as follows: Section II reviews the related work. Details of the proposed Simplex-Drive framework are presented in Section III, followed by experimental results and analyses in Section IV. The paper is concluded in Section V.

<!-- chunk {"id": "body-0008", "role": "body", "section": "III-A Overview of Simplex-Drive framework", "weight": 1.0} -->

The overall Simplex-Drive framework is illustrated in Fig. 1. The framework consists of three major components: namely the Advanced performance controller (AC), the Baseline safe controller (BC) and the Mode management unit(MM).

<!-- chunk {"id": "body-0009", "role": "body", "section": "III-A Overview of Simplex-Drive framework", "weight": 1.0} -->

Fig. 1: The system diagram of the proposed Simplex-Drive framework for the machine learning based autonomous vehicle control with safety assurance. AC is used to achieve desired performance and BC for safety assurance. MM monitors the operation condition and switches between these two control authorities.

<!-- chunk {"id": "body-0010", "role": "body", "section": "III-A Overview of Simplex-Drive framework", "weight": 1.0} -->

The dynamics of the controlled vehicle is given by $s_{t+1}=f(s_{t},u_{t})$, where $s_{t}\in\mathcal{S}$ and $u_{t}\in\mathcal{U}$ denote the sate and control at time step $t$, respectively. We denote with $CM_{t}\in\{\verb|AC,BC|\}$ as the control mode determined by MM unit at time step $t$, where $\verb|AC,BC|$ indicate the AC (BC) controller has the control authority, respectively. Let $u^{AC}_{t},u^{BC}_{t}$ be the control control output of AC and BC controller.

<!-- chunk {"id": "body-0011", "role": "body", "section": "III-A Overview of Simplex-Drive framework", "weight": 1.0} -->

The AC is data-driven and maps the current sate into a control action: $u^{AC}_{t+1}=\pi_{\theta}^{AC}(s_{t})$. In this study, AC can be obtained by training the DRL policy. In contrast, the BC ($u^{BC}_{t+1}=\pi^{BC}(s_{t})$) is required to be designed with provable safety guarantee. In the case study of this paper, we design a BC based on the ORCA principle, which is proven to preserve collision avoidance property. The MM monitors the state $s_{t}$ at runtime and switches control authority from AC to BC if $u^{AC}_{t}$ will lead the system to an unrecoverable state (i.e. a state where the system cannot guarantee safety property) at some time step in the future. When $CM_{t}=\verb|BC|$, the MM can also switches the mode back to $\verb|AC|$ to resume AC control if the system returns to a recoverable state.

<!-- chunk {"id": "body-0012", "role": "body", "section": "III-A Overview of Simplex-Drive framework", "weight": 1.0} -->

Both MM and BC are proven to guarantee safety properties, while AC is not required to be verified correct-by-construction.

<!-- chunk {"id": "body-0013", "role": "body", "section": "III-B The Deep Reinforcement Learning Controller", "weight": 1.0} -->

For lane-change scenarios, the process of generating vehicle control commands can be formulated as a Markov Decision Process (MDP) $<S,A,P,r,S,\gamma>$. We use the terms "state" to describe the status of the surrounding environment, which can be observed by the agent. Without loss of generality, we assume a continuous action space $a\in A$ for the agent. Let $\pi_{\theta}(a|s)$ be the policy distribution with learnable parameters $\theta$, and $P(s_{t+1}|s_{t},a_{t})$ the transition probability that measures how likely the environment transitions to $s_{t+1}$ given an action by $a_{t}\sim\pi_{\theta}(\textperiodcentered|s_{t})$. After the transition to $s_{t+1}$, the agent receives a discounted reward $r(s_{t},a_{t},s_{t+1})$.

<!-- chunk {"id": "body-0014", "role": "body", "section": "III-B The Deep Reinforcement Learning Controller", "weight": 1.0} -->

The ${\gamma}^{i}r_{t+i}$ is the discounted return. The objective of the DRL is to solve the above MDP by learning a policy that maximizes the expected total discounted rewards.

<!-- chunk {"id": "body-0015", "role": "body", "section": "III-B The Deep Reinforcement Learning Controller", "weight": 1.0} -->

Fig. 2: The network architecture of the proposed deep reinforcement learning based controller. The first two MLP layers are used for environment representation; the multi-head attention layer is used for focusing on nearest vehicles; the last two MLP layers are used for policy formulation.

<!-- chunk {"id": "body-0016", "role": "body", "section": "III-B1 The Network Architecture", "weight": 1.0} -->

To design the lane-changing control approach in autonomous driving applications, we develop a model-free policy with a multi-head attention network to map the state to continuous actions. The input states consisting of the position, velocity and heading information of the ego vehicle are fed into two fully-connected layers multi-layer perceptron (MLP) network with 128 neurons and Relu activation functions. The states of surrounding vehicles (which consists of same elements as the ego-vehicle) are sent to another MLP network with the same architecture. Then the concatenated features are sent to a multi-head attention module followed by another MLP with 2 fully connected layers that have 256 neurons. We build the multi-head attention network based on the framework proposed. The output layer has two units with tanh activation functions that output the throttle and yaw control commands as actions. The overall network architecture is shown in Fig. 2. The policy is trained under the Actor-Critics scheme.

<!-- chunk {"id": "body-0017", "role": "body", "section": "III-B2 Design of DRL-based Controller", "weight": 1.0} -->

The reward settings for training the DRL algorithm are set as follows. Reaching the target lane and pose keeping are encouraged by positive rewards, while hazardous behaviors such as collisions and violations of lane borders are penalized by negative rewards. To take the advantage of the DRL-based controller to control the AV more efficiently, we incorporate an additional efficiency-related reward term r1 and r3 to encourage the agent to complete lane-changing in a time-efficient manner. The ego vehicle receives r1 when reaching the target lane and r2 when collision occurs. r4, r5 are the rewards used to constrain the the vehicle heading.

<!-- chunk {"id": "body-0018", "role": "body", "section": "III-C The Optimal Reciprocal Collision Avoidance-based Safe Controller", "weight": 1.0} -->

$\begin{array}{cc}\begin{@subfigure}\includegraphics[height=103.50105pt]{figure/vo_new1.png}\end{@subfigure}&\begin{@subfigure}\includegraphics[height=103.50105pt]{figure/vo1.jpg}\end{@subfigure}\\$\begin{array}{cc}\begin{@subfigure}\includegraphics[height=103.50105pt]{figure/sample_action.png}\end{@subfigure}&\begin{@subfigure}\includegraphics[height=103.50105pt]{figure/m_orca2.png}\end{@subfigure}\\Fig. 3: The Proposed ORCA-Drive safe controller. (a) The reachable velocity set VB and velocity obstacle set VOA|Bτ for the ego vehicle A at the origin and the obstacle vehicle B denoted by a rectangle.

<!-- chunk {"id": "body-0019", "role": "body", "section": "III-C The Optimal Reciprocal Collision Avoidance-based Safe Controller", "weight": 1.0} -->

(b) The resultant velocity obstacle area VOA|Bτ for the ego vehicle A at the origin within a period of Δt. The computation of the optimal velocity increment dv for the ego vehicle at the origin given (c) a single obstacle vehicle and (d) multiple obstacle vehicles, respectively.

<!-- chunk {"id": "body-0020", "role": "body", "section": "III-C The Optimal Reciprocal Collision Avoidance-based Safe Controller", "weight": 1.0} -->

The Optimal Reciprocal Collision Avoidance (ORCA) approach was originally proposed for multi-robot collision avoidance and it has been theoretically proved to be able to preserve the safety property. Therefore, we utilize the ORCA as the baseline safe controller in our system to guarantee safety. Since the ORCA is originally designed for omni-directional robot, we extend the ORCA to the control of Ackermann dynamic vehicles. As shown in Fig. 3 (a), surrounding vehicles related to the ego-vehicle movements are regarded as obstacles. Considering the ego vehicle as $A$ with velocity $v_{A}$ and obstacle as $B$ with $v_{B}$, we firstly calculate the velocity reachable set of the obstacle $V_{B}$, where the upper bound and lower bounds are calculated with the maximum acceleration $a$ in a predicted time interval $\Delta t$. The left and right bounds are calculated with the maximum steering angle and the $r_{B}$ is the minimum steering radius of the obstacle vehicle with the Ackermann dynamic model.

<!-- chunk {"id": "body-0021", "role": "body", "section": "III-C The Optimal Reciprocal Collision Avoidance-based Safe Controller", "weight": 1.0} -->

$VO^{\tau}_{A|B}$ is the velocity obstacle for ego vehicle induced by $B$ for a time window $\tau$ with the current relative velocity w.r.t the obstacle vehicle (in a typical AV system configuration, velocities of surrounding vehicles can be measured using onboard sensors such as radars). $P$ is the relative position between the ego and obstacle vehicles; $\tau$ is set to 2 in our configuration; $r$ is the radius of the minimum bounding circle of the vehicle.

<!-- chunk {"id": "body-0022", "role": "body", "section": "III-C The Optimal Reciprocal Collision Avoidance-based Safe Controller", "weight": 1.0} -->

With the velocity obstacle area $VO^{\tau}_{A|B}$ at the current relative obstacle vehicle speed, it is able to generated the velocity obstacle area for a period of $\Delta t$ in the future by calculating the Minkowski Sum $VO^{\tau}_{A|B}\bigoplus V_{B}$, as shown in Fig. 3 (b). According to the original ORCA algorithm, the optimal velocity to avoid collision is generated by adding minimal velocity change $d_{v}$ to the current ego vehicle velocity $v_{A}$. In order to address the Ackermann vehicle model constraints, the actions of the ego vehicle should also satisfy the vehicle kinematic constraints. Therefore, we also calculate the velocity reachable set $V_{A}$ of the ego vehicle. Then the generated velocity $v_{opt}=v_{A}+d_{v}$ is checked to make sure it is within $V_{A}$. The action generation processes of single and multiple obstacle vehicles are illustrated in Fig. 3 (c) and the Fig. 3 (d) respectively.

<!-- chunk {"id": "body-0023", "role": "body", "section": "III-C The Optimal Reciprocal Collision Avoidance-based Safe Controller", "weight": 1.0} -->

Details of the extended ORCA (namely ORCA-Drive) algorithm are shown in Algorithm 1.

<!-- chunk {"id": "body-0024", "role": "body", "section": "III-C The Optimal Reciprocal Collision Avoidance-based Safe Controller", "weight": 1.0} -->

1: for Every prediction period t do 2: Initialize the ORCA plane list L 3: for each vehicle i∈ other vehicles do 4: Calculate the velocity reachable set Vit for vehicle i. 5: Calculate VO area VOA|it for ego-vehicle A. 6: Calculate Minkowski Sum CAA|it(Vit) = Vit⨁VOA|it. 7: Calculate minimal velocity change dVi that adjust current velocity VA to leave CAA|it(Vit). 8: Generate the ORCA plane Pi = [Li, dVi] and store Pi in L. 10: Generate velocity reachable set VA of the ego vehicle under kinematic constraint. 11: Generate Safe velocity set Us of the ego vehicle with ORCA plane list L. 12: Calculate the optimal velocity set Uopt = UA ∩ Us and get optimal velocity change dVopt. 14: for each sampled Un ∈ UA do 15: Calculate weight Wn += Worca× distance dorca to ORCA plane for all plane. 16: Calculate weight Wn += Wcurrent× distance dcurrent to current speed. 18: Vopt is the Un with highest weight.

<!-- chunk {"id": "body-0025", "role": "body", "section": "III-C The Optimal Reciprocal Collision Avoidance-based Safe Controller", "weight": 1.0} -->

20: Get the optimal speed with Vopt = Vcurrent + dVopt. Algorithm 1 ORCA-Drive Safe Controller

<!-- chunk {"id": "body-0026", "role": "body", "section": "III-D Switching logic", "weight": 1.0} -->

The safety property during operation can be formulated as a safe set: $\phi_{safet}\subseteq\mathcal{S}$, indicating the set of vehicle's states that satisfies safety properties (i.e. safe spacing, traffic rule obedience). At runtime, the system is required to always stay within $\phi_{safe}$. We define an additional recoverable region $\phi_{rec}$: Definition.

<!-- chunk {"id": "body-0027", "role": "body", "section": "III-D Switching logic", "weight": 1.0} -->

1 (recoverable region): The recoverable region is the set of states $s\in\phi_{rec}$ that satisfy the following properties: \(1\) $\mathcal{R}(s,\verb|AC|,\Delta t)\subseteq\phi_{safe}$; $\mathcal{R}(s,\verb|BC|,\infty)\subseteq\phi_{safe}$; $\mathcal{R}(\mathcal{R}(s,\verb|AC|,\Delta t),\verb|BC|,\infty)\subseteq\phi_{safe}$; where $\mathcal{R}(s_{0},MC,\Delta t)$ indicates the reachable sets of the vehicle's sates within a time interval $\Delta t$ under control mode $MC$, starting from a initial state $s_{0}$.

<!-- chunk {"id": "body-0028", "role": "body", "section": "III-D Switching logic", "weight": 1.0} -->

Therefore, $\phi_{rec}$ indicates a region from which the BC can always steer the system to safe region $\phi_{safe}$ no matter which controller is in charge.

<!-- chunk {"id": "body-0029", "role": "body", "section": "III-D Switching logic", "weight": 1.0} -->

The switching logic of the MM unit can be modeled as a finite-state automaton with two control locations (Fig.): $\verb|AC|$ and $\verb|BC|$, indicating the AC or BC is in control, respectively. The switching condition is given: In our application, the MM unit checks the sate of the system and makes decisions every $\Delta t$. We use bounded reachability analysis to predict the set of vehicle's reachable states and check for deviation from the safe region (line 1, Eq. 1).

<!-- chunk {"id": "body-0030", "role": "body", "section": "III-E Runtime Assurance of Simplex-Drive", "weight": 1.0} -->

The correctness of the overall Simplex-Drive can be verified by the following theorem: Theorem 1:Denoting $\mathcal{R}(s_{0})$ as the set of reachable states from $s_{0}$, then $\forall s\in\mathcal{R}(s_{0})$, the following invariant holds: $(MC=\verb|BC|\land s\in\phi_{safe})\lor(MC=\verb|AC|\land\mathcal{R}(s,\verb|AC|,\Delta t)\subseteq\phi_{safe})$ if the following conditions hold: \(2\) $\Delta t>T_{AC}\land\Delta t>T_{BC}$; \(3\) $\mathcal{R}(\phi_{safe},\verb|BC|,\infty)\subseteq\phi_{safe}$; \(4\) $\mathcal{R}(\phi_{rec},\verb|AC|,k\Delta

<!-- chunk {"id": "body-0031", "role": "body", "section": "III-E Runtime Assurance of Simplex-Drive", "weight": 1.0} -->

t)\subseteq\phi_{safe},k\in\mathbb{N},k>1$ where $T_{AC}$ and $T_{BC}$ denote the control interval of AC and BC.

<!-- chunk {"id": "body-0032", "role": "body", "section": "III-E Runtime Assurance of Simplex-Drive", "weight": 1.0} -->

Proof. Suppose the invariant holds at time step $t$, the theorem is proved by induction on every consecutive interval of the MM unit: \(1\) If $MC_{t}=\verb|BC|$ and there is no mode switch, all future states satisfy the invariant according to condition of Theorem 1; \(2\) If $MC_{t}=\verb|BC|$ and $\verb|BC|\rightarrow\verb|AC|$ at time $t$, this implies $s_{t}\in\phi_{rec}$.

<!-- chunk {"id": "body-0033", "role": "body", "section": "III-E Runtime Assurance of Simplex-Drive", "weight": 1.0} -->

According to condition, $\mathcal{R}(s_{t},\verb|AC|,k\Delta t)\subseteq\phi_{safe},k>1$, and the invariant holds for the next interval; \(3\) If $MC_{t}=\verb|AC|$ and there is no mode switch, this implies $\mathcal{R}(s_{t},\verb|AC|,k\Delta t)\subseteq\phi_{safe}\Rightarrow\mathcal{R}(s_{t+\Delta t},\verb|AC|,\Delta t)\subseteq\phi_{safe}$ for the next time interval \(4\) If $MC_{t}=\verb|AC|$ and $\verb|AC|\rightarrow\verb|BC|$ at time $t$, this implies $\mathcal{R}(s_{t},\verb|AC|,k\Delta t)\nsubseteq\phi_{safe}$.

<!-- chunk {"id": "body-0034", "role": "body", "section": "III-E Runtime Assurance of Simplex-Drive", "weight": 1.0} -->

However, as we have $\mathcal{R}(s_{t-\Delta t},\verb|AC|,2\Delta t)\subseteq\phi_{safe}$ (since $MC_{t}\neq\verb|AC|$ otherwise) $\Rightarrow\mathcal{R}(s_{t},\verb|AC|,\Delta t)\subseteq\phi_{safe}$. According to condition, the BC will execute at least once during the next interval. Therefore, we have $\mathcal{R}(s_{t},\verb|BC|,\infty)\subseteq\phi_{safe}$ according to condition and thus the invariant holds.

<!-- chunk {"id": "body-0035", "role": "body", "section": "III-E Runtime Assurance of Simplex-Drive", "weight": 1.0} -->

$\square$ Density = 1 (vehicle/lane) Target Lane Rate Avg_Min_Dis (m) Density = 1.5 (vehicle/lane) Target Lane Rate Avg_Min_Dis (m) Density = 2 (vehicle/lane) Target Lane Rate Avg_Min_Dis (m) TABLE I: A PERFORMANCE COMPARISON BETWEEN THE PROPOSED SIMPLEX-DRIVE APPROACH AND OTHER METHODS It is proved in that the ORCA-based BC controller can guarantee safety properties. Therefore, Theorem. 1 guarantees that if the specified conditions hold, all reachable states of the vehicle system always stay within the safe region, no matter which mode the system is currently.

<!-- chunk {"id": "body-0036", "role": "body", "section": "EXPERIMENT RESULTS", "weight": 1.0} -->

To evaluate the effectiveness and performance of the pro- posed Simplex-Drive control framework, we conducted extensive experiments in the highway-env simulation environment with different levels of complexity and operation conditions.

<!-- chunk {"id": "body-0037", "role": "body", "section": "IV-A Experiment Setup", "weight": 1.0} -->

We developed a simulated environment based on highway-env simulator for the training of the DRL-based AC. Various experiments are also conducted using this simulated environment to verify the effectiveness and safety of our framework. In the experiments, we focus on dense traffic scenarios with 3 lanes (the lane width are assumed to be fixed). The controlled ego vehicle (with initial speed $V_{ego}$) and the obstacle vehicles (with initial speed $V_{other}$) are assumed to have the same size.

<!-- chunk {"id": "body-0038", "role": "body", "section": "IV-B Comparative experiments", "weight": 1.0} -->

We compared the proposed architecture with standalone ORCA-Drive controller, AVO controller, Attention PPO controller as well as a controller with DQN and IDM in scenarios with different degrees of complexity. The AVO controller utilizes acceleration-velocity obstacle that extend the VO with acceleration constraints to calculate the velocity policy. The DQN with an IDM controller operates within a similar multi-level framework but utilizes DQN to generate high-level decisions and utilize the IDM module for vehicle control. We compared the performance of these approaches in terms of safety and efficiency-related metrics.

<!-- chunk {"id": "body-0039", "role": "body", "section": "IV-B Comparative experiments", "weight": 1.0} -->

The configurations of parameters used in the experiments are shown in TABLE II.

<!-- chunk {"id": "body-0040", "role": "body", "section": "IV-C Evaluation Metrics", "weight": 1.0} -->

The evaluation metrics used in the experiments include the target lane rate and collision rate, indicating whether the ego vehicle reaches the target lane before the epoch ends and whether the maneuver results in collisions, respectively. The Avg_Speed is the average vehicle speed at each time step which indicates the efficiency of lane-changing control. In addition, we utilize the minimal distance (Min_Dis) to other vehicles and its average during the epoch (Avg_Min_Dis) to demonstrate the degree of conservativeness of the controllers. We use the vehicle density metric to define the complexity of the environment and the traffic density. The vehicle density is defined as the average number of vehicles on each lane in the near distance. We test the controllers with scenarios with densities of 1, 1.5 and 2. Each density level is tested for 50 times and the results are averaged.

<!-- chunk {"id": "body-0041", "role": "body", "section": "IV-D Simulation Results", "weight": 1.0} -->

The simulation results are shown in TABLE I. It can be seen that the ORCA-Drive safe controller can always guarantee the safety with 0 collision during all the experiment trials. Compared with DQN and IDM-based controllers that generate continuous control, the Attention PPO controller can deal with the congested environment with better performance and maintain larger minimal spacing to surrounding vehicles. As expected, although the controller with DQN and IDM can achieve smoother trajectories, the lag between the high-level decision module and low-level control module result in delays when reacting to contingencies. The ORCA-Drive safe controller normally keeps a relative larger distance from other vehicles, compared with other controllers, and such a conservative policy generated by ORCA-Drive controller results in a relatively low average speed. In contrast, the proposed Simplex-Drive architecture (with ORCA as BC and attention PPO as AC) can achieve higher success rates while maintaining desirable driving efficiency. In addition, it can also be noticed that the proposed Simplex-Drive control architecture can deal with unexpected cases that do not occur in the DRL training process. Fig. 4 illustrates an example scenario where crashed vehicles block the lane on which the ego-vehicle is driving.

<!-- chunk {"id": "body-0042", "role": "body", "section": "IV-D Simulation Results", "weight": 1.0} -->

In this scenario, the proposed Simplex-Drive controller identifies potential unsafe states and switches to the ORCA-Drive safe control mode and thus avoids collision with crashed vehicles.

<!-- chunk {"id": "body-0043", "role": "body", "section": "IV-D Simulation Results", "weight": 1.0} -->

To further verify the safety of our switching logic, we conduct another experiment to simulate the circumstance that AC loses control. In such scenario, we use a 'dummy' controller as AC which can only output constant acceleration actions (The ORCA-Drive controller is still used as BC). We evaluate the switches between the controllers and the ratio of the two control modes' (AC and BC) active time among the overall operation time. During the experiment, the ratio of active time of BC increase from 23% to 35% when 'dummy' controller performed slow acceleration action and from 51% to 58% when 'dummy' controller performed aggressive action. The results show that the ratio of BC controller's active time increases as the the acceleration and traffic density grows, indicating that the switching logic can effectively predict potential unsafe states and take over the AC controller to ensure safety, while avoiding unnecessary frequent switching to maintain the control performance.

<!-- chunk {"id": "body-0044", "role": "body", "section": "CONCLUSION", "weight": 1.5} -->

In this paper, we have proposed Simplex-Drive, a reinforcement learning based control framework that can provide runtime safety assurance for autonomous vehicles. We have provided a set of formal proofs for the framework which can preserve safety properties all the time. Within the framework, the RL performance controller can help achieve superior control outputs; the ORCA safe controller can guarantee the drive safe conditions in challenging scenarios; the management unit can achieve smooth switching between two control modes. Simulation experiment results demonstrate that the proposed control system can provide safety guarantee without sacrificing control performance in terms of lane change success rate, lane change speed and trajectory smoothness in typical challenging autonomous driving scenarios. The proposed Simplex-Drive framework can be extended to various data-driven or model-based controllers, and serve as an attempt to develop a more general paradigm for building trustworthy AV systems. Our future work will focus on the implementation and validation of the proposed approach on physical vehicle platforms in real-world scenarios.
