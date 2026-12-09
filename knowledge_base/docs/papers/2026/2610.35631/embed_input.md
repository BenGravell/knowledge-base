<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

Efficient ADMM for Soft-Constrained Quadratic Programs via Generalized Slack Projections

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Quadratic programs (QPs) are a core building block in many applications. In practice, constraints are often softened with slack variables to guarantee feasibility. The standard approach tackles this by introducing additional decision variables, growing the resulting optimization problem. In this paper, we propose an Alternating Direction Method of Multipliers (ADMM) scheme for a broad class of convex slack penalty functions, including all l_k-norms, without increasing the problem size. The only change to the ADMM scheme is a modified slack projection function, while the remaining algorithm stays the same. We demonstrate our approach on numerical examples, showing significant speedups, and show its flexibility on an energy optimization problem.

<!-- chunk {"id": "body-0003", "role": "body", "section": "Introduction", "weight": 1.5} -->

Numerical optimization is a crucial component in many modern engineering disciplines, with applications spanning robotics, automotive systems, energy systems, and finance. QPs in particular form a fundamental building block, arising either directly from the problem formulation or as a submodule of more general algorithms such as sequential quadratic programming. We consider QPs of the form where $x\in\mathbb{R}^{n}$ are decision variables, $Q\in\mathbb{R}^{n\times n}$ is positive semidefinite, $q\in\mathbb{R}^{n}$, $A\in\mathbb{R}^{p\times n}$, and $\ell,u\in(\mathbb{R}\cup\{\pm\infty\})^{p}$ with $\ell\leq u$. Popular algorithms to solve such problems include interior-point methods as well as proximal methods, e.g., ADMM. We focus on the latter, which is particularly popular due to its simplicity, warm-startability, and cheap iterations.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

In many applications, the resulting QP might become infeasible due to model inaccuracies or sensor noise. Hence, practitioners often relax the hard constraints to guarantee that QP always admits a feasible solution. By introducing slack variables $\xi\in\mathbb{R}^{p}$, we can form the soft-constrained QP | | $\displaystyle\min_{x,\xi}$ | $\displaystyle\tfrac{1}{2}x^{\top}Qx+q^{\top}x+\Phi(\xi)$ | | (QPslack) | | | $\displaystyle\text{s.t.}$ | $\displaystyle\ell\leq Ax+\xi\leq u,$ | | | where $\Phi:\mathbb{R}^{p}\to\mathbb{R}\cup\{+\infty\}$ is a proper, closed, convex penalty function with $\Phi=0$.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

The choice of $\Phi$ encodes how constraint violations are traded off: quadratic penalties spread small violations over many constraints, $\ell_{1}$ penalties are exact if the penalty weight exceeds the dual norm of the optimal multipliers, and $\ell_{\infty}$ penalties only charge the peak violation.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Fig. 1: Top: The relaxed indicator g(z) = infξ ∈ ℝp{Φ(ξ) + I[ℓ, u](z + ξ)} replaces the hard walls of the box indicator I[ℓ, u] with relaxed penalty functions. Bottom: The resulting generalized slack projection in two dimensions. Arrows map points v to $\Proj^{\Phi}_{[\ell,u]}(v)$; in the ℓ2 panel (right), the shaded region is mapped exactly onto the box.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

However, penalties can be costly to handle with standard solvers. The standard approach to solve QPslack is to introduce $\xi_{i}$ as decision variables and reformulate the problem as a standard QP, where nonsmooth penalties require additional variables and constraints. For example, using the $\ell_{1}$ penalty $\Phi(\xi)=\alpha\|\xi\|_{1}$ with $\alpha>0$ gives the lifted problem | | $\displaystyle\min_{x,s}$ | $\displaystyle\tfrac{1}{2}x^{\top}Qx+q^{\top}x+\alpha\mathbf{1}^{\top}s$ | | \(1\) | | | $\displaystyle\text{s.t.}$ | $\displaystyle\ell-s\leq Ax\leq u+s,\quad s\geq 0,$ | | | where $s\in\mathbb{R}^{p}$ are additional decision variables.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

Since $s$ enters both bounds with opposite signs, each two-sided constraint is split into two one-sided constraints, and $s\geq 0$ adds further constraints (see Remark 1. ‣ II Solving with ADMM ‣ Efficient ADMM for Soft-Constrained Quadratic Programsvia Generalized Slack Projections")). As summarized in Table I, for $m$ soft rows, lifting increases the order of the KKT system solved in every ADMM iteration from $n+p$ up to $n+p+4m$ and, consequently, the solve time. For non-separable penalties such as the $\ell_{\infty}$ penalty, lifting can also destroy the sparsity structure needed for efficient solves of multistage problems such as model predictive control (MPC), since the shared slack variable couples all stages together. Additionally, penalty functions like the non-squared Euclidean norm must be reformulated as a second-order cone program, changing the problem class.

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

Structure-exploiting interior-point solvers such as HPIPM avoid the growth of the KKT system by eliminating the slack variables in the linear system. For ADMM, showed that squared two-norm penalties can be handled without lifting by modifying the projection step. Moreover, the proximal operator of the distance function to a convex set, which corresponds to the non-squared $\ell_{2}$ penalty, is known in closed form. However, to the best of our knowledge, no ADMM scheme handles general penalty functions without lifting.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

We extend the ADMM approach in from squared two-norm penalty functions to general *unconditional* convex penalties, i.e., penalties invariant under coordinatewise sign changes. This class includes all $\ell_{k}$-norms and separable penalties with even convex components, in particular all penalties in Table I. As illustrated in Fig. 1, the only change to the ADMM scheme is a generalized slack projection. This allows us to solve QPslack without introducing additional decision variables, resulting in faster solve times. We implement our approach as an extension of the popular open-source solver OSQP and show speedups of up to $3.4\times$ over lifting on random sparse QPs. In addition, we give an application to building energy management, motivating the use of different types of penalty functions. The code to reproduce the results is available at\

<!-- chunk {"id": "body-0011", "role": "body", "section": "Solving QP with ADMM", "weight": 1.0} -->

Our method builds on the ADMM splitting of, which we review below. For clarity, we omit details such as over-relaxation and adaptive $\rho$ updates, as including them does not impact our results and follows directly from prior work.

<!-- chunk {"id": "body-0012", "role": "body", "section": "Remark 1 (Standard Lifting)", "weight": 1.0} -->

The usual approach lifts QPslack to a standard QP by introducing additional decision variables and constraint rows. Each additional decision variable and constraint increases the KKT matrix in (9a). The resulting problem sizes are summarized in Table I, and the liftings of common penalties are detailed in Appendix A.

<!-- chunk {"id": "body-0013", "role": "body", "section": "ADMM for QPslack", "weight": 1.0} -->

In this section, we show that the ADMM scheme outlined in Section II can be adapted to solve QPslack without introducing additional decision variables, by only modifying the projection step (9c).

<!-- chunk {"id": "body-0014", "role": "body", "section": "ADMM for QPslack", "weight": 1.0} -->

Introducing the auxiliary variable $z\in\mathbb{R}^{p}$, QPslack is equivalent to | | $\displaystyle\min_{x,z,\xi}$ | $\displaystyle\tfrac{1}{2}x^{\top}Qx+q^{\top}x+\Phi(\xi)+I_{[\ell,u]}(z+\xi)$ | | \(10\) | | | $\displaystyle\text{s.t.}$ | $\displaystyle Ax=z.$ | | | The slack variable $\xi$ only appears in the last two terms of the objective. Hence, we first eliminate $\xi$, then compute the resulting $z$-update. To this end, we assume throughout that $\Phi$ is unconditional.

<!-- chunk {"id": "body-0015", "role": "body", "section": "Remark 2 (Relation to known projections)", "weight": 1.0} -->

The generalized slack projection contains three known special cases. For the hard-constrained case $\Phi=I_{\{0\}}$, we have $\prox_{\Phi/\rho}=0$, and reduces to the standard projection $\Proj_{[\ell,u]}$. For the quadratic penalty $\Phi(\xi)=\tfrac{\alpha}{2}\|\xi\|_{2}^{2}$, we have $\prox_{\Phi/\rho}(r)=\tfrac{\rho}{\rho+\alpha}r$, and recovers the smoothed projection of. For $\Phi(\xi)=\alpha\|\xi\|_{2}$, recovers the known proximal operator of the distance function $\alpha\operatorname{dist}_{[\ell,u]}$. Closed-form proximal operators of the other penalties in Table I are given in Appendix A.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Remark 2 (Relation to known projections)", "weight": 1.0} -->

Fig. 2: Our approach against explicit lifting on random sparse QPs with p = n constraints, all of them soft, for each penalty. Top: speedup, i.e., lifted over our setup-plus-solve time. Middle: ADMM iterations. Bottom: runtime breakdown, normalized to the lifted runtime (hatched: ours). Lines and bars are medians over 100 instances; shaded bands are interquartile ranges.

<!-- chunk {"id": "body-0017", "role": "body", "section": "Numerical Results", "weight": 1.0} -->

We evaluate our approach in two parts. First, we benchmark our approach against lifting QPslack to a standard QP as described in Table I on randomly generated sparse QPs with different penalty functions (Section IV-A). Second, we apply our approach to a building energy management problem where we mix different penalty functions to model different soft-constraint behaviors (Section IV-B).

<!-- chunk {"id": "body-0018", "role": "body", "section": "Numerical Results", "weight": 1.0} -->

Building on the popular open-source solver OSQP, we add support for the penalty functions outlined in Appendix A. All experiments have been implemented in Python, which interfaces with the native C code of the modified OSQP implementation. Everything was evaluated on a MacBook Pro with an M5 Pro processor and 48 GB of RAM. All detailed parameters used in the examples can be found in the code repository.

<!-- chunk {"id": "body-0019", "role": "body", "section": "IV-A Random Sparse QPs", "weight": 1.0} -->

We generate random sparse QP instances with $n$ decision variables and $p=n$ constraints. The quadratic cost is constructed as $Q=L^{\top}L+0.1I_{n}$, where the regularization $0.1I_{n}$ ensures positive definiteness, and $L$ is a sparse matrix with Gaussian-sampled entries, such that $Q$ has a density of $8\%$. The constraint matrix $A$ is a sparse matrix with Gaussian-sampled entries of density $5\%$, where each row has at least one entry and all rows are normalized to unit norm. For each problem, we randomly pick an anchor point $x_{a}\in\mathbb{R}^{n}$ and target point $x_{t}\in\mathbb{R}^{n}$. The linear cost is then constructed as $q=-Qx_{t}$, ensuring that $x_{t}$ is the unconstrained minimizer of the nominal cost.

<!-- chunk {"id": "body-0020", "role": "body", "section": "IV-A Random Sparse QPs", "weight": 1.0} -->

For each constraint row $a_{i}$ of $A$, let $\beta_{i}=a_{i}^{\top}(x_{t}-x_{a})$ be the band distance. We then construct the bounds as $\ell_{i}=a_{i}^{\top}x_{a}-0.5|\beta_{i}|$ and $u_{i}=a_{i}^{\top}x_{a}+0.5|\beta_{i}|$, centering the constraint around the anchor point, ensuring that the QP is always feasible. Since the target point is outside the constraint band, we also ensure that the optimal solution always has active constraints.

<!-- chunk {"id": "body-0021", "role": "body", "section": "IV-A Random Sparse QPs", "weight": 1.0} -->

For each problem size $n$ and penalty function listed in Table III, we generate $100$ random instances. We then take each problem instance and lift it by introducing additional decision variables to form a standard QP as summarized in Table I and Appendix A. Note that we are not considering $\ell_{2}$-norm penalties as they would require a second-order cone solver. While our implementation supports $\ell_{2}$-norm penalties, the original OSQP solver does not support second-order cone constraints. We solve both the original problem with our approach as well as the lifted problem using the same solver settings with an absolute and relative tolerance of $\epsilon_{\text{abs}}=\epsilon_{\text{rel}}=10^{-6}$ and adaptive $\rho$ with a starting value $\rho_{0}=0.1$.

<!-- chunk {"id": "body-0022", "role": "body", "section": "IV-A Random Sparse QPs", "weight": 1.0} -->

The results are shown in Fig. 2 and Table III. The proposed ADMM approach outperforms all lifted formulations by a factor of up to $3.4\times$. The speedup comes mainly from two factors: 1) the size of the KKT system is not increased, leading to faster linear system solves, and 2) the number of iterations is lower for all penalty functions except the quadratic one, while the evaluation time of $\prox_{\Phi/\rho}$ is negligible. The two formulations induce different ADMM splittings and conditioning, resulting in substantially different iteration counts for several penalties. Characterizing this difference theoretically is left for future work.

<!-- chunk {"id": "body-0023", "role": "body", "section": "IV-A Random Sparse QPs", "weight": 1.0} -->

For the $\ell_{1}$, elastic net, and Huber penalties, the speedup peaks at medium-sized problems. For small problems, the setup time, which is almost identical for both formulations, dominates and dilutes the per-iteration savings. For large problems, the nonzeros of $Q$ and $A$ grow quadratically in $n$, while lifting only adds sparse rows and columns, so the factorization cost is dominated by the original problem rather than the lifting. For the $\ell_{\infty}$ penalty, lifting adds only a single variable, so the per-iteration cost is similar for both formulations, but the lifted iteration count grows rapidly with $n$, increasing the speedup.

<!-- chunk {"id": "body-0024", "role": "body", "section": "IV-A Random Sparse QPs", "weight": 1.0} -->

Ours / Lifted Runtime [ms] TABLE III: Median setup-plus-solve time of our approach and of explicit lifting on the random QPs of Fig. 2, over 100 instances per entry.

<!-- chunk {"id": "body-0025", "role": "body", "section": "IV-B Building Energy Management with Mixed Penalties", "weight": 1.0} -->

Fig. 3: One-day building energy management schedule with a different penalty for each soft constraint group. Each panel shows a soft-constrained quantity, its band (gray), and its slack (tinted): zone temperatures against the comfort band (quadratic), grid import against the contracted limit (ℓ∞ over the day; dotted lines separate the tariff periods, labeled with the price per kWh), battery state of charge against its health band (elastic net), and the HVAC ramp rate against its limit (Huber, right axis), together with the HVAC power and its capacity (dashed).

<!-- chunk {"id": "body-0026", "role": "body", "section": "IV-B Building Energy Management with Mixed Penalties", "weight": 1.0} -->

Realistic optimization problems interacting with the real world involve multiple soft constraints encoding different intents. In this section, we consider a case study of a building energy management optimization problem. We consider a building with two thermal zones which are coupled through a door. Zone 1 is exposed to the outside on a warm summer day, while Zone 2 has an HVAC system which can provide cooling. Additionally, the building has a base load $L_{k}$ of 4 kW during occupancy (8--20 h) and 2 kW otherwise, a battery with a capacity of 20 kWh, and a grid connection with dynamic energy prices and a grid contract limit of 8 kW.

<!-- chunk {"id": "body-0027", "role": "body", "section": "IV-B Building Energy Management with Mixed Penalties", "weight": 1.0} -->

We solve an MPC problem over a single day with $N=96$ steps and a time discretization of $\Delta t=15$ min, minimizing the electricity cost: where $T_{k}\in\mathbb{R}^{2}$ are the zone temperatures, $b_{k}$ is the battery charge, $h_{k}$ is the HVAC power, $d_{k}$ is the battery discharge power, $g_{k}$ is the grid import, $\pi_{k}$ is the time-of-use price, and $\varepsilon=10^{-3}$ is a small regularization weight. The thermal dynamics (36b) follow from a zero-order-hold discretization of a two-zone thermal model, where $w_{k}$ collects the outside temperature and internal heat gains. (36d) ensures that electrical power is balanced, and the hard constraints (36e) encode physical limits such as maximum HVAC power, and battery power and capacity.

<!-- chunk {"id": "body-0028", "role": "body", "section": "IV-B Building Energy Management with Mixed Penalties", "weight": 1.0} -->

The soft constraints (36f)--(36i) are penalized by $\Phi_{j}$, $j\in\{c,g,b,r\}$, as follows: Comfort (quadratic): $\Phi_{c}(\xi^{c})=0.25\|\xi^{c}\|_{2}^{2}$\Zone temperatures should remain within $\,^{\circ}$C during occupancy (8--20 h), and $\,^{\circ}$C otherwise. Small violations are cheap while large violations are expensive.

<!-- chunk {"id": "body-0029", "role": "body", "section": "IV-B Building Energy Management with Mixed Penalties", "weight": 1.0} -->

Grid contract ($\boldsymbol{\ell_{\infty}}$): $\Phi_{g}(\xi^{g})=0.9\|\xi^{g}\|_{\infty}$\Violating the grid contract of $\bar{g}=8$ kW incurs a peak-demand charge, i.e., only the maximum violation over the day is penalized.

<!-- chunk {"id": "body-0030", "role": "body", "section": "IV-B Building Energy Management with Mixed Penalties", "weight": 1.0} -->

Battery health (elastic net): $\Phi_{b}(\xi^{b})=0.05\|\xi^{b}\|_{1}+\tfrac{1}{12}\|\xi^{b}\|_{2}^{2}$\To reduce battery degradation, the state of charge should be in $\,\%$. This should hold exactly unless violating it is necessary, and then only slightly.

<!-- chunk {"id": "body-0031", "role": "body", "section": "IV-B Building Energy Management with Mixed Penalties", "weight": 1.0} -->

HVAC ramp (Huber): $\Phi_{r}(\xi^{r})=\sum_{k}\phi(\xi^{r}_{k})$\To reduce wear, there is an HVAC power rate limit of $\bar{\omega}=1.6$ kW/h. We tolerate small violations while limiting the cost of large ones with the Huber penalty $\phi$ (Appendix A-D) with $\alpha=0.125$ and $\delta=0.5$.

<!-- chunk {"id": "body-0032", "role": "body", "section": "IV-B Building Energy Management with Mixed Penalties", "weight": 1.0} -->

The resulting schedule can be seen in Fig. 3. One can see the trade-offs of the different penalties. The comfort violation is distributed over many timesteps. A peak-demand charge is only paid once; hence, the grid import stays high over multiple timesteps. Finally, the elastic net penalty imposes sparse constraint violations, conserving the battery as much as possible. The problem is solved to an accuracy of $10^{-6}$ in 5.1 ms. For comparison, we solve it with the standard approach of lifting the problem to a QP, which takes 14.5 ms, i.e., $2.83\times$ longer. This comparison shows the benefits of having a solver which natively supports a wide range of penalty functions for soft constraints.
