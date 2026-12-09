<!-- embedding-input:v1 -->

<!-- chunk {"id": "metadata-0001", "role": "metadata", "section": "Metadata", "weight": 3.0} -->

e-means: Outperforming k-means (in One-tenth the Epochs)

<!-- chunk {"id": "abstract-0002", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

Lloyd's k-means algorithm is a long-running standard for clustering, with applications in data analysis, retrieval, quantization and data curation. In this paper, we introduce an exponential moving average optimization procedure for k-means with mini-batch updates, powered by modern deep learning machinery and new insights. We also establish scaling laws on how decay rate and batch size impact final performance. This gives us a formulaic rule to fix them for multiple problem sizes and embedding datasets, without the need for any hyperparameter sweep. The resulting clustering algorithm, coined e-means, is much faster than Lloyd k-means and converges to lower losses, frequently even beating k-means++. On a wide array of embeddings datasets, it beats the loss of Lloyd k-means at 25 epochs in 0.7 to 1.6 epochs, which translates to 12-102x GPU wall-clock speedups compared to state-of-the-art k-means implementations.

<!-- chunk {"id": "abstract-0003", "role": "abstract", "section": "Abstract", "weight": 2.0} -->

As an example, e-means partitions DINO10B, a dataset of 10 billion DINO embeddings, into 16 million clusters in only 1.5 epochs with approximate assignment, reaching a loss below Lloyd's at 25 epochs.

<!-- chunk {"id": "body-0004", "role": "body", "section": "Introduction", "weight": 1.5} -->

Given a fixed dataset $X=\{x_{1},x_{2},\dots,x_{n}\}\subset\mathbb{R}^{d}$ and an integer $k$, $k$-means aims at finding a set of $k$ centroids $\mathcal{C}=(c_{1},\dots,c_{k})$ minimizing the mean squared distance between samples and their nearest centroid: This problem has applications in clustering, compression, indexing for retrieval, image segmentation or data curation, to mention only a few. Recently, it has also been used in LLM stacks to compress the attention cache or sparsify the attention.

<!-- chunk {"id": "body-0005", "role": "body", "section": "Introduction", "weight": 1.5} -->

The full-batch k-means algorithm, also referred to as the *Lloyd algorithm*, starts from an initial set of centroids. At each iteration, Lloyd performs full-dataset assignment to the centroids and then updates each centroid as a mean of its assigned points. The optimization is guaranteed to converge to a local minimum in a finite number of iterations. In practice, the number of iterations (or epochs) is capped.

<!-- chunk {"id": "body-0006", "role": "body", "section": "Introduction", "weight": 1.5} -->

Another line of work, known as mini-batch k-means, updates the centroids from mini-batches rather than from the whole dataset. It has proven itself a low-latency alternative to full-batch Lloyd for web-scale clustering. It is also used in streaming settings, where the incoming data may undergo concept drift, codebook learning inside VQ-VAEs being an example.

<!-- chunk {"id": "body-0007", "role": "body", "section": "Introduction", "weight": 1.5} -->

Where mini-batch $k$-means has been compared to Lloyd, it typically has a higher approximation error, though with faster convergence. For static fixed datasets, Lloyd remains the default in the literature, reaching the lowest MSE when run with enough iterations or combined with initialization schemes. Sculley 's mini-batch $k$-means and MacQueen 's sequential formulation are the most influential mini-batch implementations with a gradient descent update rule. In both, a centroid is the running mean of the points assigned to it throughout the training.

<!-- chunk {"id": "body-0008", "role": "body", "section": "Introduction", "weight": 1.5} -->

Our approach, e-means, applies a specialized optimization procedure based on exponential moving average (EMA) updates with mini-batches. Where VQ-VAEs use EMA to track a shifting embedding distribution, we apply several modifications to retarget it at the canonical $k$-means problem, i.e. minimizing MSE on a fixed dataset. Our method comes with a scaling law that sets its batch size and decay rate from the problem configuration, so e-means requires as little hyperparameter tuning as Lloyd. It consistently converges to lower losses an order of magnitude faster than Lloyd, vastly outperforming previous mini-batch k-means approaches and requiring unlike them no hyperparameter sweep. On datasets small enough for the global optimum to be computed exactly, it also reaches that optimum more often than Lloyd: we provide an in-depth study of k-means' global optima in Appendix O").

<!-- chunk {"id": "body-0009", "role": "body", "section": "Introduction", "weight": 1.5} -->

We introduce two variants of e-means that address important practical use-cases. The first variant, *e-means-ivf*, addresses larger-scale settings, where the number of centroids becomes prohibitive for exhaustive assignment. This variant hence relies on approximate nearest neighbor search with an inverted file for nearest-centroid assignment. The second variant, *e-means-balanced*, provides balanced clustering, which is of interest in particular for indexing structures. It adds one bias per cluster to the assignment, so that all clusters reach nearly the same size at almost no extra cost. Used as an inverted-file index, it gives a higher recall than Lloyd's k-means in all 16 configurations we tested, and a much more predictable search latency (Appendix B")). Our experiments show that it outperforms previous state of the art balanced clustering methods in all aspects: not only does it train faster, but it also reaches a better trade-off between distortion and balance.

<!-- chunk {"id": "body-0010", "role": "body", "section": "Introduction", "weight": 1.5} -->

In summary, with e-means we make the following contributions: A modern optimization strategy for mini-batch k-means: We specialize EMA optimization to k-means in multiple ways: we couple it with a decaying schedule on the learning rate, we improve the initialization and the dead-cluster revival strategy, and we introduce a finalization stage that reduces the training loss for a negligible runtime penalty at the end of the training. Our proposal significantly improves mini-batch k-means while being robust to a wide array of configurations (Section 4")).

<!-- chunk {"id": "body-0011", "role": "body", "section": "Introduction", "weight": 1.5} -->

Scaling laws for automatic hyperparameter tuning: we explore how the batch size and the decay/learning rate influence clustering performance, and how their optimal values scale with the input configuration (Section 4.3")). From that study, we provide equations to automatically select hyperparameters from the problem configuration. e-means-ivf further accelerates clustering using approximate assignment for the larger-scale settings, see Appendix A"). e-means-balanced provides a better MSE-balance trade-off than previous approaches, which yields improvement for approximate nearest neighbor search based on inverted files. See Appendix B").

<!-- chunk {"id": "body-0012", "role": "body", "section": "Introduction", "weight": 1.5} -->

A scalable method and package for practitioners: we evaluate e-means on a wide collection of embeddings datasets. On average, it takes 1.1 epochs to drop below the test MSE of Lloyd at 25 epochs. We compare its speed-loss tradeoff to state-of-the-art libraries, Faiss on CPU, Flash-KMeans on GPU (Section 5")).

<!-- chunk {"id": "body-0013", "role": "body", "section": "Introduction", "weight": 1.5} -->

DINO10B, a new 10B dataset of DINO features to evaluate clustering at very large scale (Appendix M")). It also serves as a benchmark for approximate nearest neighbor search.

<!-- chunk {"id": "body-0014", "role": "body", "section": "Mini-batch k-means", "weight": 1.0} -->

The canonical formulations are MacQueen's sequential rule and Sculley's scalable mini-batch version. Both are stochastic gradient descent with a decreasing step satisfying convergence properties to local minima. Variants continue to appear, reusing bounds across nested subsets, targeting streams in which the distribution shifts, or using hybrids with Lloyd algorithm. What none of them supplies is a way to *adapt* the batch size and the step for a given problem. A practitioner facing an unfamiliar dataset is therefore left to guess, reducing the practicality of these methods. A centroid can also end up with no points assigned to it and remain that way, a pathology addressed by very few methods.

<!-- chunk {"id": "body-0015", "role": "body", "section": "Exponential moving-average centroids", "weight": 1.0} -->

Many vector-quantized autoencoders maintain their centroid as an exponential moving average of the points assigned to it, and neural audio codecs hardened the rule by reviving dead centroids. The update rule is a hard-assignment form of EM with decayed statistics. This line of work is never compared to Lloyd's full-batch k-means, because EMA centroids typically target moving distributions. The EMA decay is typically treated as an inherited constant. Some autoencoders alternatively use backpropagation on the centroids, most often with Adam optimizer.

<!-- chunk {"id": "body-0016", "role": "body", "section": "Enhancements to k-means", "weight": 1.0} -->

Multiple lines of work aim at accelerating k-means: bounds that skip distances which cannot change an assignment, early exit from the distance comparison, and tuned library and GPU kernels. Seeding improves its initialization. Coresets replace the data with a small weighted sample as a low-cost approximation. These methods were developed for Lloyd and in principle transfer to mini-batch update. We consider them as orthogonal to our study. Yet we include the state-of-the-art distance-pruning method SuperKMeans in our CPU experiments.

<!-- chunk {"id": "body-0017", "role": "body", "section": "Improved EMA for mini-batch k-means", "weight": 1.0} -->

We describe our optimization in Algorithm 1"). We adopt the exponential moving average (EMA) rule of van den Oord et al. to update the centroids. We combine it with cosine-scheduled decay and an improved dead-cluster revival strategy. We modify the initialization rule and use two finalization strategies that further decrease either the training or the test loss. These enhancements substantially improve the EMA updates for the $k$-means problem. We provide results with other optimizers in Appendix G").

<!-- chunk {"id": "body-0018", "role": "body", "section": "EMA optimization strategy", "weight": 1.0} -->

$T$ denotes the *number of epochs*, one epoch being a single pass over all $n$ training points in random order, and $B$ the number of points in a training batch. A run therefore performs $M=T\lfloor n/B\rfloor$ updates. For each cluster $j\in\{1,\dots,k\}$, the algorithm maintains a count $N_{j}\in\mathbb{R}_{+}$ and a sum $S_{j}\in\mathbb{R}^{d}$. Given a batch $\mathcal{B}$, these are updated by an exponential moving average with decay $\gamma\in0,1)$: where $n_{j}$ and $s_{j}$ are the count and the sum that the batch contributes to cluster $j$, and $a(x)=\arg\min_{j}\lVert x-c_{j}\rVert^{2}$ assigns each point to its nearest centroid. The centroids themselves are never stored: they are read off as the ratio

<!-- chunk {"id": "body-0019", "role": "body", "section": "Initialization", "weight": 1.0} -->

We initialize $N_{j}$ at a small value of $10^{-10}$, and $S_{j}=N_{j}*c_{j}^{}$ makes Equation [4") return the prescribed initial centroids exactly, while making the initialization carry minimal weight compared to later updates. The decay may vary across updates, in which case we write $(\gamma_{t})_{t=0..M}$.

<!-- chunk {"id": "body-0020", "role": "body", "section": "Annealing the step", "weight": 1.0} -->

We increase the decay over iterations, so that the optimization stabilizes progressively. Thus, what we anneal is a step size $\alpha=1-\gamma$. We anneal $\alpha$ on a cosine schedule from a peak $\alpha_{0}$ on the first update down to a floor $\varepsilon\alpha_{0}$ on the last: where $t\in\{0,\dots,M-1\}$ is the batch number. This progressively stabilizes the movement of centroids, however to the best of our knowledge it has never been used in this context. We ablate it in Appendix I.3"). It lowers the training MSE in all 8 configurations tested, by $0.28\%$ to $0.92\%$, and the test MSE stays within $0.11\%$ of that of a tuned fixed step.

<!-- chunk {"id": "body-0021", "role": "body", "section": "Dead cluster revival", "weight": 1.0} -->

In all k-means implementations, a cluster can stop receiving points and remain unused, turning into a "dead centroid". To address this issue, every $F$ batches ($F\,{=}\,5$ by default) we reassign clusters whose removal cost is estimated to be the lowest. For these clusters, we rebuild the centroid by splitting a "donor" cluster, the donors being ranked by a running estimate of the reduction in error that adding a new centroid in that region would yield. We describe the revival procedure in more detail in Appendix J.1").

<!-- chunk {"id": "body-0022", "role": "body", "section": "Ablation", "weight": 1.0} -->

Table 1") ablates every component of the recipe, which initializes centroids from random vectors of the dataset. Dead-cluster revival has the highest influence. The vanilla solution of VQ-VAE to resample from data is suboptimal. The others have influence in a fraction of a percent. Initialization with k-means++ improves results at $T\,{=}\,3$, but its computational cost is high: for low amounts of epochs it is better not to use this initialization but train longer (Appendix I.1")).

<!-- chunk {"id": "body-0023", "role": "body", "section": "Finalization strategy: optimizing for train or test", "weight": 1.0} -->

We propose two novel strategies to compute the final centroids, which either favor the performance on the training vectors, or generalize better to new vectors. The choice of the strategy depends on the application. Either finalization strategy has a negligible computational cost, so it is even possible for a single training to produce two sets of centroids.

<!-- chunk {"id": "body-0024", "role": "body", "section": "Optimizing for train: last-epoch-mean", "weight": 1.0} -->

In the last epoch, we record the assignment of all training points. We define a cluster's *last-epoch-mean* centroid as the average of the points assigned to it. Since this step reuses the last-epoch assignments it has negligible complexity, and is guaranteed to decrease the train MSE. We use this as the default finalization step throughout our experiments.

<!-- chunk {"id": "body-0025", "role": "body", "section": "Optimizing for out-of-sample: slow-EMA of centroids", "weight": 1.0} -->

Some applications do not seek to decrease the training MSE specifically, but aim at generalizing beyond the training set. To that end, we use an extra set of slow EMAs controlled by a single half-life hyper-parameter $h$. These EMAs accumulate centroid counts and sums using the same rules as $S_{j}$ and $N_{j}$, but with a slower decay. They observe and accumulate the datapoints assigned to each cluster, follow the same splitting logic but without being used during training. Their update during training has a negligible runtime impact.

<!-- chunk {"id": "body-0026", "role": "body", "section": "Optimizing for out-of-sample: slow-EMA of centroids", "weight": 1.0} -->

Table 1") shows the impact of our two finalization strategies on the train and test MSE during the different epochs. The last-epoch mean improves the train MSE compared to having no finalization, while the slow-EMA improves the test MSE. The impact of both of these finalization schemes is most substantial for problems with low $n/k$ (Appendix K")).

<!-- chunk {"id": "body-0027", "role": "body", "section": "Optimizing for out-of-sample: slow-EMA of centroids", "weight": 1.0} -->

1: X = {x1, …, xn}; clusters k; epochs T; batch size B; revival threshold τ 2: c1, …, ck← RandomChoice(X, k) ⊳ random initialization 5: for each batch ℬ of B points from a fresh shuffle of X do 7: a(x) ← arg minj‖x − Sj/Nj‖2 for every x ∈ ℬ ⊳ assign to clusters 11: S, N← ReviveDeadClusters(τ, t, S, N) ⊳ dead cluster revival 12: relabel the points whose centroid was revived later in the last epoch 13: set $c_{j}=\frac{1}{|A_{j}|}\sum_{i\in A_{j}}x$, where Aj = a−1({j}) ⊳ last-epoch mean finalization 14: return cj, for j = 1, …, k, and a(x), for all x ∈ X Algorithm 1 Mini-batch k-means with EMA centroid updates. T is the number of epochs; one epoch is one pass over the n points.

<!-- chunk {"id": "body-0028", "role": "body", "section": "Optimizing for out-of-sample: slow-EMA of centroids", "weight": 1.0} -->

Updates over j apply to all j = 1, …, k. Details on line 12 are given in Appendix J.1.

<!-- chunk {"id": "body-0029", "role": "body", "section": "Scaling laws for EMA updates", "weight": 1.0} -->

We are given the size of the clustering problem, $n$ points, $k$ clusters, and a compute budget of $T$ epochs. Our goal is to infer the batch size $B$ and the cosine schedule's peak step $\alpha_{0}$ to run. We first provide a law to fit the optimal $\alpha_{0}$ as a function of $(k,n,T,B)$. Then, we fit $B$ as a function of $(k,n,T)$. Throughout, we use scaling laws that are linear in log space. Other scaling expressions are evaluated in Appendix D"), and found to be equivalent or inferior. We fit our scaling laws on the validation MSE of a single dataset (DEEP, Babenko and Lempitsky ). Interestingly, we observe that the resulting laws transfer to other datasets (Table 2")) in a satisfactory manner.

<!-- chunk {"id": "body-0030", "role": "body", "section": "The decay rate law", "weight": 1.0} -->

In Section 4") we set $\alpha_{0}=1-\gamma_{0}$, the fraction of the way a centroid moves towards the points assigned to it in a single batch. For a fixed $(k,n,T,B)$, the validation MSE as a function of $\alpha_{0}$ has a minimum: too small a step under-trains, too large a step is unstable (Figure 2"), left). We fit the $\alpha_{0}$ value that yields the lowest point on this curve.

<!-- chunk {"id": "body-0031", "role": "body", "section": "The batch law", "weight": 1.0} -->

The batch size trades off quality against throughput. A wide range of batch sizes perform well, but the quality degrades quickly once the batch size exceeds a threshold. We model this threshold as the *knee*, i.e. the maximum batch size that yields a validation MSE within $+0.2\%$ of the curve's minimum. The fitting target is obtained by linear interpolation, as represented in Figure 2"). We model the knee batch size $B$ as follows: rounded to the nearest power of two and capped at $n$.

<!-- chunk {"id": "body-0032", "role": "body", "section": "The batch law", "weight": 1.0} -->

The obtained law incurs a median $0.19\%$ excess MSE when run on held-out datasets, close to the targeted $0.2\%$. This is our default batch law, which we used for $n\leq 2M$. At larger scales ($n>2M$), we divide the batch law by $8$: at these scales, throughput was equivalent with smaller batches.

<!-- chunk {"id": "body-0033", "role": "body", "section": "Fitting, and extrapolation", "weight": 1.0} -->

Both laws are ordinary least squares of the logarithm of the target on the logarithms of $k$, $n$, $T$ and, where it applies, $B$. Table 2") reports the resulting coefficients and fitting measurements. LOSO is a setting where we leave one $n$ value out of the fit and evaluate on it (on DEEP). OOD designates evaluation on randomly sampled configurations on other datasets: SIFT, SPACEV, and VIBE datasets arXiv and AG-News. Regret is the normalized MSE difference between following a law and the best hyper-parameter for that ($k$,$n$,$T$) combination, $(\mathrm{MSE}_{\mathrm{law}}-\mathrm{MSE}_{*})/\mathrm{MSE}_{*}$. We fit the decay rate law using varying batch sizes. We then fit the batch law only on runs that use the $\alpha_{0}$ decay predicted by the fitted decay law. See Appendix D") for more details.

<!-- chunk {"id": "body-0034", "role": "body", "section": "Effect of dimensionality & Limitation", "weight": 1.0} -->

Our scaling laws have been tuned for relatively high-dimensional datasets. A key challenge to refine the scaling law is that, in general, we don't know the local intrinsic dimensionality of the data, which is the one that matters.

<!-- chunk {"id": "body-0035", "role": "body", "section": "e-means-ivf: Approximate assignment for even faster clustering", "weight": 1.0} -->

Assigning training vectors to their closest centroids is a nearest-neighbor search problem, which is solved efficiently with approximate nearest-neighbor search (ANNS) when scaling up the number of centroids. By default, e-means computes exact distances between the training vectors and all centroids. At scale, this brute-force distance calculation becomes prohibitive. To address this issue, we can index the centroids to prune the search space. Thanks to its flexibility and high GPU efficiency, we adopt an IVF index: the centroids are partitioned into buckets defined by meta-centroids, and each query vector only visits a few nearest buckets. We refer to this variant as e-means-ivf. Appendix A") describes in more detail this large-scale implementation and its effect on convergence. Table 3") compares the compute needed to reach Lloyd's test loss at 25 epochs with exact and IVF assignment, on subsets of DINO10B, with the test loss measured on held-out database vectors.

<!-- chunk {"id": "body-0036", "role": "body", "section": "e-means-ivf: Approximate assignment for even faster clustering", "weight": 1.0} -->

IVF assignment is $1.7\times$ cheaper at 10M, $8.4\times$ cheaper at 100M, $10.6\times$ cheaper at 1B and $86\times$ cheaper at 10B, where it trains 16.7M centroids in less than one GPU-day. On CPU, e-means-ivf is also $2.6\times$ faster than e-means at 10M (Appendix A"), Table 9")).

<!-- chunk {"id": "body-0037", "role": "body", "section": "e-means-balanced: clustering with even cluster sizes", "weight": 1.0} -->

Balanced clustering is required for applications such as inverted file indexes for nearest-neighbor search, or sharded storage. Hence we introduce *e-means-balanced*, the variant of e-means for balanced clustering. We assign a learnable bias term $b_{j}$ to each cluster that penalizes oversized clusters and favors underpopulated ones. Each vector $x$ is then assigned to the cluster progressively driving the assignments toward equal-sized clusters without altering the core objective. This update has a clean theoretical grounding: the biases are the dual variables of the balanced assignment problem, and each mini-batch yields a cheap dual-ascent step on them, which drives the partition towards equal sizes. Appendix B") details the algorithm and its results, including nearest-neighbor search with an IVF index built on the balanced clusters.

<!-- chunk {"id": "body-0038", "role": "body", "section": "Datasets and baselines", "weight": 1.0} -->

We evaluate e-means experimentally on multiple vector datasets covering image and text modalities in different configurations. We run our clustering experiments on dataset sizes ranging from $1$ million to $1$ billion. We detail the datasets in Appendix C").

<!-- chunk {"id": "body-0039", "role": "body", "section": "Datasets and baselines", "weight": 1.0} -->

We report experiments with a number of clusters $k$ ranging from $4\sqrt{n}$ to $32\sqrt{n}$, according to previous work, except at 1B scale where we set $k$ to 1M. The configuration of the baseline k-means implementations we compare with are detailed in Appendix E"). We report primarily test MSE, see Appendix H") for the corresponding training MSE results.

<!-- chunk {"id": "body-0040", "role": "body", "section": "No hyperparameter is tuned for any experiment", "weight": 1.0} -->

The batch size $B$ and decay $\gamma$ are chosen following our formulaic scaling laws (Table 2")). The scaling laws were estimated on the DEEP dataset only (we remind this with a \* suffix when reporting results on this dataset). The laws have few parameters, which limits the risk of overfitting. We fit the scaling laws of Equation 6") and 7") using 75k optimization runs. They are fitted with configurations at $10^{5}\leq n\leq 10^{8}$, $256\leq k\leq 65,536$. We use only $(k,n)$ combinations such that $n/k\geq 8$.

<!-- chunk {"id": "body-0041", "role": "body", "section": "No hyperparameter is tuned for any experiment", "weight": 1.0} -->

We run our method only up to $T\,{=}\,25$ epochs. More epochs did not improve convergence in practice.

<!-- chunk {"id": "body-0042", "role": "body", "section": "Initialization", "weight": 1.0} -->

We use random initialization for e-means: we sample centroids from the dataset uniformly without replacement. While k-means++ and scalable k-means++ slightly improve our results (Table 1")), their sequential nature makes them much slower than our actual runs to convergence. Therefore we do not combine them with e-means in our experiments.

<!-- chunk {"id": "body-0043", "role": "body", "section": "Scoring", "weight": 1.0} -->

For each dataset, we report the MSE on a held-out set. We use the provided held-out vectors when they are available, or select a subset of $20,000$ vectors of the database that is removed from the training vectors, with deduplication to avoid contamination. We split this set further into 50% of validation (used to train the scaling laws) and 50% of test set. Reported results are on the test set. The metrics used are: The Mean Squared Error (MSE): $\text{MSE}(X,\mathcal{C})=\frac{1}{n}\sum_{i=1}^{n}\|x_{i}-c_{a(i)}\|^{2}.$ Relative MSE against Lloyd: $\frac{\text{MSE}-\text{MSE}_{\textrm{Lloyd@25}}}{\text{MSE}_{\textrm{Lloyd@25}}}$. As a reference, we measure Lloyd at 25 epochs, which is the default in the Faiss library.

<!-- chunk {"id": "body-0044", "role": "body", "section": "Hardware and Implementation", "weight": 1.0} -->

GPU experiments use H100 80GB GPUs. As in Flash-KMeans, our GPU implementation examines centroids in blocks and keeps only the nearest one found so far for each point, rather than storing the full $B\,{\times}\,k$ distance matrix. Appendix L") describes our CuTe GPU kernels and how we use, FP8, and INT8 for assignment. CPU runs use two Xeon Platinum 8462Y+ (64 physical cores), and Faiss for assignment of batches to centroids ^11^ 1 In our experiments, we deactivate Faiss's automatic sub-sampling, which limits points per cluster at $256$.. We use scikit-learn's implementation of k-means++, which is an improvement over the original algorithm as shown in Appendix I.2").

<!-- chunk {"id": "body-0045", "role": "body", "section": "Flops-MSE tradeoff", "weight": 1.0} -->

In Figure 3") we report the algorithmic improvements of e-means compared to other k-means methods. The FLOPs in e-means are comparable to Lloyd for each epoch, as they are dominated by the assignment step of vectors to centroids. Therefore we report the loss decrease over a fixed number of epochs. We provide results on four datasets at two scales, on both train and test loss. We compare e-means to two variants of Lloyd, one with random initialization and the other with k-means++. The mini-batch baselines, the canonical Sculley and the more recent Staleness-Reduction, also start from random initialization and we tune their hyper-parameters on the validation set (Appendix E")). Results are outstanding: e-means ends below Lloyd on every dataset and both metrics. The mini-batch baselines beat Lloyd at one epoch but converge at a similar MSE, trading quality for speed.

<!-- chunk {"id": "body-0046", "role": "body", "section": "Speedup against state-of-the-art clustering methods", "weight": 1.0} -->

In this part, we measure the time-MSE tradeoff of our method against the state of the art, on both CPU and GPU. On CPU, we compare against Faiss, which we found to be the fastest Lloyd implementation. We also compare against distance-pruning methods, which reduce computation by skipping unnecessary distance calculations. Among these we use SuperKMeans, which we found to be the strongest distance pruning method in our setting, outperforming Elkan's and Yinyang k-means. SuperKMeans prunes distance computations between database vectors and centroids using ADSampling.

<!-- chunk {"id": "body-0047", "role": "body", "section": "Speedup against state-of-the-art clustering methods", "weight": 1.0} -->

We present our results on GPU against Flash-KMeans, the state-of-the-art GPU implementation. We also include Faiss-GPU and cuML. On GPU, distance pruning techniques such as SuperKMeans do not parallelize well, thus we do not include them in our comparison. We show both scales in Figure 4"): $n=10$M with $k=65{,}536$ clusters and $n=100$M with $k=262{,}144$ clusters. Against state-of-the-art Flash-KMeans, on all datasets evaluated, we reach their loss at 25 iterations $10{\times}$ faster or more while converging to a better loss.

<!-- chunk {"id": "body-0048", "role": "body", "section": "Speedup against state-of-the-art clustering methods", "weight": 1.0} -->

(b) GPU: k = 65, 536 at 10 M (upper), k = 262, 144 at 100 M (lower) Figure 4: Test error against wall-clock time. (a) on CPU, 64 cores. (b) on one GPU, at ten million points (upper) and then at a hundred million (lower). The y axis is test MSE as a percentage difference from the reference each half is measured against at 25 iterations: Faiss in (a) and Flash-KMeans in (b). For e-means, every marker is an independent run with a fixed T, batch and step. Curves are the median over 10 seeds. The numbers on some of the curves indicate the epoch counts for the corresponding points.

<!-- chunk {"id": "body-0049", "role": "body", "section": "Speedup against state-of-the-art clustering methods", "weight": 1.0} -->

(a) Epochs to Flash@25 MSE (b) Wall-clock speedup vs Flash-KMeans Table 4: How many epochs to match Flash-KMeans at several dataset scales? (a): We increase the number of epochs by steps of 0.2 (0.1 below one epoch) until the test MSE drops below that of Flash-KMeans at 25 epochs. (b) the wall-clock speedup at that number of epochs. Medians of the per-seed values over 10 seeds up to 100M, and 5 seeds at 1B. The experiments at scales 1M-100M are run on 1 GPU, 8 GPU for 1B.

<!-- chunk {"id": "body-0050", "role": "body", "section": "Speedup against state-of-the-art clustering methods", "weight": 1.0} -->

We summarize the speedup figures in Table 4") using the number of epochs our method needs to reach Flash's MSE at 25 epochs. This number goes from 0.7 to 1.6 epochs, translating to 13.4x to 102.1x wall-clock speedups against Flash-KMeans, on top of reaching better loss at convergence. Table 5") displays the MSE on 8 configurations: with random initialization, three epochs of e-means outperform Flash-KMeans at 25 iterations on all 8 setups. When Flash-KMeans is initialized with k-means++, e-means still has the lower median error after 5 epochs on all 8 configurations, though the margin narrows to between $0.30\%$ and $0.85\%$. Initializing e-means with k-means++ does not meaningfully improve its results (see Appendix I.1")) Appendix F") reports additional evaluations on more settings.

<!-- chunk {"id": "body-0051", "role": "body", "section": "Speedup against state-of-the-art clustering methods", "weight": 1.0} -->

They show that e-means outperforms baseline methods on synthetic data, in settings where $n/k$ is very large (i.e. outside the regime given by the square root rule) and on more datasets from the VIBE benchmark. greedy k-means++ init Table 5: Test MSE at a fixed epoch budget. We report the median MSE over 10 seeds.

<!-- chunk {"id": "body-0052", "role": "body", "section": "Clustering quality at convergence", "weight": 1.0} -->

We take a closer look at the distribution of final losses obtained by our method and by k-means, this time at full convergence. In Figure 5"), we report the MSE histograms on 3 datasets against Lloyd k-means with random and greedy k-means++ initialization. e-means always uses random initialization. Both on train and test MSE, e-means reaches the lowest losses, outperforming by a large margin the Lloyd initialized with k-means++. At tiny scale ($n\leq 40$), where the global optimum can be computed exactly, the same comparison shows that e-means also comes closer to it than Lloyd on most datasets (Appendix O")). We report results for the *greedy* k-means++ initialization, which yields the best results (Appendix I.2")). Note, the k-means++ initialization is notoriously difficult to implement efficiently because it cannot be parallelized. Several works improve its efficiency, but our results show that even discounting for a possibly faster implementation, k-means++ cannot reduce the MSE as well as e-means on evaluated datasets.

<!-- chunk {"id": "body-0053", "role": "body", "section": "Conclusion", "weight": 1.5} -->

A wide set of experiments on embedding datasets shows that e-means reaches the 25-epoch loss of state-of-the-art Lloyd implementations more than an order of magnitude faster on average, and achieves a lower loss that k-means++-initialized Lloyd algorithm when training longer. The scaling laws predicting the method hyperparameters are robust: they perform well on unseen datasets and settings that are several orders of magnitude higher than the set on which they have been determined. e-means thus represents an algorithmic performance leap, making large-scale clustering significantly more practical and accessible: it requires no long initialization scheme and no hyper-parameter sweep by the user.

<!-- chunk {"id": "body-0054", "role": "body", "section": "Conclusion", "weight": 1.5} -->

Last but not least, we introduce two variations on our core algorithm. The first takes advantage of approximate nearest neighbor search to further speed-up the clustering at very large scale, providing in practice a very large speedup (at least an order of magnitude) for very large codebooks. This approximate variant is built upon an inverted file, hence its name *e-means-ivf*. The other variant, *e-means-balanced*, is a balanced clustering method, which provides a significantly better compromise than the state of the art in terms of the trade-off between MSE and having a balanced cluster population, while providing much faster training. Having even cluster sizes is especially useful for indexing use-cases, as shown in Appendix B").
