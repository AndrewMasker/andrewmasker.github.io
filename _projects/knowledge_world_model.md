---
layout: page
title: Knowledge World Model
description: a JEPA-like latent belief world model
img: assets/img/projects/academic/neural_optical_flow/nof.png # TODO: replace with KWM thumbnail
importance: 2
category: personal
related_publications: false
---

{% include project_summary_style.liquid %}

<style>
  .fig-todo {
    border: 2px dashed var(--global-divider-color);
    border-radius: 0.25rem;
    padding: 1.25rem;
    margin: 1rem 0 1.5rem;
    text-align: center;
    color: var(--global-text-color-light);
  }
</style>

<div class="project-summary">
<p><strong>What it is:</strong> An action-conditioned world model for robot planning that uses a Bayes/Kalman filter architecture to propagate a latent belief "knowledge" set.</p>
<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        <!-- TODO: replace with Push-T DINO-WM vs. KWM comparison visual -->
        {% include figure.liquid loading="eager" path="assets/img/projects/academic/neural_optical_flow/2DHIT.webp" title="2D HIT comparison" alt="Placeholder comparison image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    A comparison between DINO-WM (left) and KWM (right) on fully observed Push-T.
</div>
<p><strong>What I did:</strong> I designed the method, composed of a prediction and correction model which work together to roll forward a set of knowledge tokens which can be used to plan. I built it in PyTorch, taking frozen DINOv2 visual features and robot proprioception as observations. I also ported DINO-WM from its released code as a baseline and wrote a shared cross-entropy method (CEM) / model-predictive control (MPC) planner, so both models plan with the same search settings on the Push-T task. [RESULT: e.g. "So far, KWM reaches X% success against DINO-WM's Y% on fully observed Push-T, with a 32-token state instead of DINO-WM's 588 patch tokens (3 frames of 196 patches)."] Next I'm testing a learned-target grounding loss, and occluded Push-T, where keeping a belief over time should matter most.</p>
<p><strong>Links:</strong> <a href="https://github.com/AndrewMasker/K-WM">Code (GitHub)</a></p>
</div>

Note: This project is still in progress. This page gives an overview along with the current results. More to come soon!

### Useful Skills Learned/Used

PyTorch, transformer/attention architectures, pretrained vision encoders (DINOv2), self-supervised latent world models (JEPA-style), model-predictive control (CEM/MPC), representation collapse prevention

### Background

A big part of making useful and general robotic systems like household assistants, industrial operators, and self-driving cars will undoubtedly be planning. Learned policies that cannot plan are certainly useful, especially for low-level, intuitive tasks, but they have fundamental limits when it comes to complex objectives that require serious forethought and knowledge of the consequences of actions. They are also potentially dangerous, given that they are not goal-driven and there is nothing other than the statistics of the dataset they were trained on to ensure they will take safe actions.

It is true that approaches such as vision-language-action (VLA) models must have some internal representation of the world given their ability to interact within it, but the architecture does not expose the representation in a way that is easy to plan with.

On the contrary, world models are designed explicitly such that planning can be used to choose actions. By having some representation of the state of the world along with a model of how said state will change over time given some potential actions (i.e. the world model), one can plan a sequence of actions from the initial world state to some desired world state using one of many well-principled planning methods.

One large category of world modeling approaches uses generative methods. While this is a rather diverse set of techniques, an overarching theme is prediction within the space of observations, requiring a generative architecture to predict pixels, single frames, or video segments. Due to the training targets being actual observations, training can't easily collapse, no details get thrown away, and results are highly interpretable as you can simply look at the predictions. The downside is that a lot of capacity and compute goes into details that do not matter for the task, like the exact texture of a table or the flicker of a light, and planning means generating many imagined futures in a very high-dimensional space.

Another category is composed of more JEPA-style, latent world modeling approaches. The idea, following the Joint Embedding Predictive Architecture (<a href="https://openreview.net/forum?id=BZ5a1r-kVsf">JEPA</a>) proposed by LeCun, is to encode observations into a learned latent space and make predictions there instead of in pixel space. The model is free to throw away whatever it cannot or does not need to predict, which keeps the representation compact and makes long rollouts and planning much cheaper. The catch is collapse: if the model is only asked to make its predicted latent match the encoded latent, the easiest solution is to map everything to a constant, which is perfectly predictable but completely useless. Every latent world model needs some mechanism to prevent this, and much of the design comes down to how that is done (more on this [below](#preventing-collapse)).

<a href="https://arxiv.org/abs/2411.04983">DINO-WM</a> is a good example of the latent approach. It sidesteps collapse by using a frozen, pretrained DINOv2 encoder, so the latent targets are fixed, and trains a transformer to predict the next frame's patch features from a short history of previous patch features and a potential action. It plans well on tasks like Push-T, but its state is just a short window of observations, meaning there is no persistent memory of anything outside that window, and every planning step has to push hundreds of patch tokens through the predictor (14×14 = 196 patches per frame, or 588 tokens across a 3-frame window on Push-T).

KWM is my attempt at keeping the benefits of latent prediction while giving the model an actual state: a compact belief about the world that persists over time and is updated as new observations come in, much like the state estimate in a classical filter.

### Knowledge World Model (KWM)

There are two main ideas that make KWM distinct from many other JEPA-like world models. The first idea is to give the world model a persistent state $$\mathbf{K}$$ which holds the current knowledge or belief about the world: things like robot pose, object poses/velocities, what the agent should currently be observing, etc. Ideally, this will allow for short-term memory and object permanence, not seen in world models whose state is composed of a short history of observations. The other main idea is to embed the world model into a Predict-Correct loop, similar to a Bayes or Kalman filter. This is what allows the knowledge state $$\mathbf{K}$$ to persist for long periods of time, with the Correct stage updating it with new observations.

Note: please see [here](#time-notation) for an explanation of the time notation.

#### The Predict-Correct Loop

As the method follows a Predict-Correct filter structure, it is composed of two core models: the predictor $$\mathcal{P}$$ and the corrector $$\mathcal{C}$$. The predictor predicts the next knowledge state from the current knowledge state and a potential action with

$$
\hat{\mathbf{K}}_{t+1} = \mathcal{P}\left(\mathbf{K}_t , \mathbf{a}_t\right).
$$

The corrector corrects the predicted knowledge state with the observation $$\mathbf{O}_{t+1}$$—representing all sensor observations available at step $$t+1$$ across any modality (vision, proprioception, tactile, etc.; frozen DINOv2 visual patches and robot proprioception on Push-T)—as

$$
\mathbf{K}_{t+1} = \mathcal{C}\left(\hat{\mathbf{K}}_{t+1} , \mathbf{O}_{t+1}\right).
$$

Below is a figure demonstrating one step of the filter loop, though it should be noted that there is no hard constraint on the number of predictions or corrections in a single pass. One could imagine multiple predictions in a row during rollout if observations are not available.

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/filter_loop.png" url="https://andrewmasker.com/technical-media/kwm/website/filter_loop.png" avoid_scaling=true zoomable=true title="KWM predict-correct loop" alt="Diagram of one KWM predict-correct filter step showing predictor P and corrector C" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    One step of the KWM filter. The predictor imagines the next knowledge state from the current one and an action, then the corrector fixes that prediction using the observation that actually followed.
</div>

Action sequences can then be planned with open-loop rollouts of the predictor and accurate control can be achieved in an MPC loop using the corrector to update the knowledge state after each action step.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/planning_rollout.png" url="https://andrewmasker.com/technical-media/kwm/website/planning_rollout.png" avoid_scaling=true zoomable=true title="KWM planning rollout" alt="Diagram of open-loop planning rollout applying predictor P repeatedly for H steps to compute goal cost" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Planning with KWM. Starting from the current knowledge state, the predictor is applied to its own output once per candidate action, with no observations, and the final imagined state is scored against the goal.
</div>

The important thing here is that the predictor never sees an observation. Everything it needs to imagine the future has to already be in $$\mathbf{K}$$, otherwise it cannot predict what happens next.

#### The Knowledge State

The knowledge state $$\mathbf{K}_t$$ is an unordered set of $$n_K$$ continuous tokens,

$$
\mathbf{K}_t = \left\{\mathbf{k}_t^{1}, \dots, \mathbf{k}_t^{n_K}\right\}, \qquad \mathbf{k}_t^{i} \in \mathbb{R}^{d_K}.
$$

Being a set means the index of a token carries no meaning on its own; the content of the token says what it holds. While this may seem like an inconsequential choice, it will eventually allow for more knowledge tokens to be added at inference time if the current set saturates. Both the predictor and corrector are built from attention without any positional embeddings on $$\mathbf{K}$$, so they treat the tokens symmetrically. Each token still keeps its identity over time though, since both models update every token in place: token $$i$$ of the prediction $$\hat{\mathbf{K}}_{t+1}$$ is the same token as token $$i$$ of the corrected state $$\mathbf{K}_{t+1}$$. This makes comparing the two trivial, with no matching step needed.

After every update, each token is passed through a parameter-free normalization (RMSNorm by default), which keeps repeated application of the predictor from drifting $$\mathbf{K}$$ off to regions it was never trained on and puts distances between states on a fixed scale.

To start an episode, $$\mathbf{K}_0$$ is initialized as random noise (projected onto the normalized manifold) and refined by applying the corrector a few times to the first observation $$\mathbf{O}_0$$. The random start breaks the symmetry between tokens, so they can specialize to different content, and since nothing is tied to a specific token index the number of tokens could be changed without retraining. This is one aspect of the current architecture that may need to be revisited to ensure that the tokens are capable of specializing when starting from random noise, as current results do not show specialization of knowledge tokens (which is likely due to the simple nature of the task, but that needs to be verified).

#### Prediction Model

The predictor rolls the knowledge state forward given a potential action, with no observation. The action chunk is embedded into a handful of action tokens, concatenated with the knowledge tokens along the set dimension, and the whole set is passed through a self-attention transformer. The knowledge rows of the output are projected through a zero-initialized linear layer to give a residual update, which is added to $$\mathbf{K}_t$$ and normalized:

$$
\hat{\mathbf{K}}_{t+1} = \mathrm{norm}\left(\mathbf{K}_t + \mathcal{P}_{\Delta}\left(\mathbf{K}_t, \mathbf{a}_t\right)\right).
$$

Because the output projection starts at exactly zero and the normalization is idempotent, the predictor starts out as the identity: "nothing changes" is the default, and the model learns what actions actually do from there.

#### Correction Model

The corrector takes the predicted state for the action that was actually taken and corrects it with the observation that followed. Rather than rebuilding the state from scratch, it outputs a residual correction $$\mathbf{\Delta}^\mathcal{C}_{t+1}=\mathcal{C}_{\Delta}\left(\hat{\mathbf{K}}_{t+1}, \mathbf{O}_{t+1}\right)$$ which is added to the prediction to yield the corrected state:

$$
\mathbf{K}_{t+1} = \mathrm{norm}\left(\hat{\mathbf{K}}_{t+1} + \mathcal{C}_{\Delta}\left(\hat{\mathbf{K}}_{t+1}, \mathbf{O}_{t+1}\right)\right).
$$

This is the same role the innovation plays in a Kalman filter. When the predictor got things right, the correction should be zero, and the size of the correction is a direct measure of how surprised the model was.

Inside the corrector, a perception readout $$\mathcal{R}$$ serves to distill information from observations to reduce the number of tokens going into computationally expensive steps. It takes each modality inside $$\mathbf{O}_{t+1}$$ (such as frozen DINOv2 visual patches and robot proprioception on Push-T) and embeds them into a shared token space from which they can be queried. Predicted knowledge tokens, along with a small set of learned global queries $$\mathbf{Q}^{\mathrm{glob}}$$, query the embedded observation tokens through a single cross-attention layer. The predicted knowledge tokens should then be "looking" for information pertaining to themselves while the global queries provide information even if the knowledge tokens weren't "looking" where they should be. The outputs of this cross-attention step are perception tokens associated with the knowledge tokens $$\mathbf{Z}_{t+1}^{\mathrm{obs}}$$ and the global perception tokens $$\mathbf{Z}_{t+1}^{\mathrm{glob}}$$ associated with the global queries. After the readout head, each knowledge token is concatenated along the feature dimension (`||` in the diagram below) with its perception token and linearly projected from $$2d_K$$ back to $$d_K$$, while the global perception tokens receive learned role embeddings $$\mathbf{E}^{\mathrm{glob}}$$. The combined knowledge/perception tokens and global perception tokens are then processed together by a transformer, and a zero-initialized head produces the correction $$\mathbf{\Delta}^\mathcal{C}_{t+1}$$ for the $$n_K$$ knowledge rows.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/correct_step.png" url="https://andrewmasker.com/technical-media/kwm/website/correct_step.png" avoid_scaling=true zoomable=true title="KWM correction model" alt="Architecture diagram of the KWM correction model C including perception readout R, feature concatenation, transformer, and residual normalization" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The correction model. The perception readout \(\mathcal{R}\) reads the observation using the predicted knowledge tokens and learned global queries \(\mathbf{Q}^{\mathrm{glob}}\), concatenates (\(\|\)) each knowledge token with its readout \(\mathbf{Z}_{t+1}^{\mathrm{obs}}\), adds role embeddings \(\mathbf{E}^{\mathrm{glob}}\) to \(\mathbf{Z}_{t+1}^{\mathrm{glob}}\), mixes all tokens in a transformer, and writes a zero-initialized residual correction onto the prediction. Click to zoom.
</div>

One subtle issue with penalizing a continuous residual using an $$L_2$$ distance is that, in a noiseless continuous space, $$L_2$$ distance has no intrinsic correlation with the amount of information between two vectors. Because neural networks can amplify arbitrarily small perturbations, arbitrarily large amounts of information can be condensed into tiny $$L_2$$ distances between tokens. This means that our token-based losses like $$\mathcal{L}_\mathrm{dyn}$$ and $$\mathcal{L}_\mathrm{rep}$$ (seen below) would target something other than the actual information difference between two tokens if no modifications were made. To resolve this issue and price information directly, Gaussian noise is added to the corrected state during training. Adding fixed-scale Gaussian noise means that information encoded below the noise scale gets washed out, so conveying more information requires larger moves in $$L_2$$. This is done after normalization so that the corrector can't scale $$\mathbf{\Delta}^\mathcal{C}_{t+1}$$ normal to the manifold to drown out noise; it is renormalized after noise is added. With fixed noise, the squared size of the correction residual behaves like a KL divergence, which bounds how much information a single step can bring in.

#### Training the Filter

There is no ground truth knowledge state, so the predictor is trained to anticipate whatever the corrector produces. The distance between the two is the mean squared difference between paired tokens,

$$
d\left(\hat{\mathbf{K}}, \mathbf{K}\right) = \frac{1}{n_K\, d_K} \sum_{i=1}^{n_K} \left\lVert \hat{\mathbf{k}}^{i} - \mathbf{k}^{i} \right\rVert^2,
$$

and it is used twice, with the stop-gradient $$\mathrm{sg}(\cdot)$$ on opposite sides and asymmetric weights ($$\mathcal{L}_{\mathrm{dyn}}$$ weighted 5× higher than $$\mathcal{L}_{\mathrm{rep}}$$ by default, similar to KL balancing in Dreamer):

$$
\mathcal{L}_{\mathrm{dyn}} = \max\left(\tau,\; d\left(\hat{\mathbf{K}}_{t+1}, \mathrm{sg}\left(\mathbf{K}_{t+1}\right)\right)\right), \qquad
\mathcal{L}_{\mathrm{rep}} = \max\left(\tau,\; d\left(\mathrm{sg}\left(\hat{\mathbf{K}}_{t+1}\right), \mathbf{K}_{t+1}\right)\right).
$$

The dynamics loss $$\mathcal{L}_{\mathrm{dyn}}$$ trains the predictor to anticipate the corrector, and the lighter representation loss $$\mathcal{L}_{\mathrm{rep}}$$ keeps the corrector's corrections small, so it only writes in what the predictor could not have known without forcing the corrector to ignore observations just to make prediction easier. The floor $$\tau$$ (a "free distance") stops the representation loss from pushing the corrections all the way to zero, at which point the corrector would stop using observations at all.

Training runs on short windows of an episode. The first step is a closed-loop rollout; the filter steps through the window with the executed actions and real observations, from which $$\mathcal{L}_{\mathrm{dyn}}$$ and $$\mathcal{L}_{\mathrm{rep}}$$ are calculated. Then, from states along that closed-loop trajectory, the predictor is rolled out open-loop for several steps with no corrections, and a loss $$\mathcal{L}_\mathrm{match}$$ between the imagined states and the closed-loop states is taken. This latent overshooting is what keeps multi-step rollouts accurate, since planning only ever uses the predictor on its own output.

There is also a variance loss $$\mathcal{L}_\mathrm{var}$$ taken over the batch to promote diversity of both the knowledge and perception tokens.

None of these filter losses tie $$\mathbf{K}$$ to observations on their own: the dynamics and representation losses only ask the predictor and corrector to agree, and the variance term alone can be satisfied by arbitrary noise. A constant or ungrounded $$\mathbf{K}$$ still satisfies the filter objective, which brings us to the next section.

### Preventing Collapse

The filter losses above only ask the predictor and corrector to agree with each other. Without anything else, the perception readout can map every observation to the same thing and the predictor and corrector happily agree on a constant knowledge state. Something has to tie $$\mathbf{K}$$ to what the agent actually observes and knows.

While KWM's predict-correct filter is consistent, two different JEPA grounding strategies are proposed to prevent collapse. They can be compared cleanly with everything else held fixed (same predictor, corrector, variance loss, filter losses, frozen DINOv2 features, and optimizer).

#### Frozen-Target Grounding: Multimodal Observation Decoding

The first approach (`kwm_patch` in the code) grounds $$\mathbf{K}$$ by decoding fixed targets for every modality in $$\mathbf{O}_t$$—making it a frozen-target JEPA in the same family as DINO-WM. Mirroring how the perception readout $$\mathcal{R}$$ reads all modalities of $$\mathbf{O}_t$$, a multimodal observation decoder $$\mathcal{D}$$ predicts all modalities of $$\mathbf{O}_t$$ from $$\mathbf{K}_t$$ via modality-specific heads: on Push-T, a visual patch head $$\mathcal{D}_{\mathrm{vis}}$$ predicts the frozen DINOv2 patch features, and a proprioception head $$\mathcal{D}_{\mathrm{prop}}$$ predicts the robot's measured state $$\mathbf{o}_t^{\mathrm{prop}}$$ (position and velocity). Because the model predicts latent patch embeddings rather than pixels, it is not generative; instead, it relies on the fact that the DINOv2 encoder is frozen and proprioception comes directly from sensors, so the targets cannot move and a collapsed $$\mathbf{K}$$ simply fails to predict them.

For the visual modality, $$\mathcal{D}_{\mathrm{vis}}$$ builds one query per patch from that patch's fixed 2D position embedding, and these queries cross-attend into the knowledge tokens through a small transformer before a linear head maps them to DINOv2's feature width. There is no self-attention between patch queries, so each patch is decoded independently. This means the cost is linear in the number of patches, and decoding a random subset of patches gives exactly the same result for those patches as decoding them all. During training, only a random subset of patches (64 of the 14×14 = 196 patches by default) is decoded per state:

$$
\mathcal{L}_{\mathrm{rec,vis}} = \frac{1}{M} \sum_{j \in \mathcal{M}} \left\lVert \mathcal{D}_{\mathrm{vis}}\left(\mathbf{K}_t, j\right) - \mathrm{LN}\left(\mathbf{o}_t^{\mathrm{vis},\, j}\right) \right\rVert^2,
$$

where $$\mathcal{M}$$ is the random set of $$M$$ patch indices, $$\mathbf{o}_t^{\mathrm{vis},\, j}$$ is the frozen visual feature of patch $$j$$ from the visual component of $$\mathbf{O}_t$$, and $$\mathrm{LN}$$ is a parameter-free layer norm on the target so the loss starts on a sensible scale. For proprioception, $$\mathcal{D}_{\mathrm{prop}}$$ uses a learned content query that cross-attends into $$\mathbf{K}_t$$, with a matching loss $$\mathcal{L}_{\mathrm{rec,prop}} = \lVert \mathcal{D}_{\mathrm{prop}}(\mathbf{K}_t) - \mathbf{o}_t^{\mathrm{prop}} \rVert^2$$. Both terms are applied to the closed-loop states and to the open-loop imagined states against the corresponding real future observation components, which grounds the predictor's rollouts as well.

<div class="fig-todo">
  <strong>Figure placeholder:</strong> the multimodal observation decoder \(\mathcal{D}\). Visual patch position queries (\(\mathcal{D}_{\mathrm{vis}}\)) and the proprioception content query (\(\mathcal{D}_{\mathrm{prop}}\)) cross-attending into \(\mathbf{K}\) to predict the frozen DINOv2 visual targets (with the random training subset highlighted) and \(\mathbf{o}_t^{\mathrm{prop}}\).
</div>

For planning, the final imagined state is decoded by $$\mathcal{D}$$—every visual patch via $$\mathcal{D}_{\mathrm{vis}}$$, plus an optional proprioception term via $$\mathcal{D}_{\mathrm{prop}}$$—and compared against the corresponding components of the goal observation $$\mathbf{O}_g$$, which is the same kind of cost DINO-WM uses. This makes for an apples-to-apples comparison on Push-T.

The trade-off is that because the visual targets are a fixed spatial grid of pretrained features, the knowledge state has to carry enough information to predict every patch—including ones that do not matter or cannot be predicted. On Push-T, with its clean fixed background, that is cheap. In a cluttered or changing scene, it means spending capacity on things the planner does not care about.

<div class="fig-todo">
  <strong>Figure placeholder:</strong> what the knowledge state sees. Decoded patch features (e.g. a PCA of the decoded and target features to RGB) next to the real frames, for a closed-loop step and for a few open-loop rollout steps.
</div>

#### Learned-Target Grounding: RDMReg Collapse Prevention

The second approach (`kwm_lp`, currently in progress) drops the multimodal observation decoder $$\mathcal{D}$$ entirely (both $$\mathcal{D}_{\mathrm{vis}}$$ and $$\mathcal{D}_{\mathrm{prop}}$$) and replaces it with a jointly learned target representation. It follows the recent <a href="https://arxiv.org/abs/2608.22764">LpWM</a> and <a href="https://arxiv.org/abs/2603.19312">LeWorldModel</a> line of work, where collapse is prevented by forcing the distribution of learned embeddings to match a fixed target distribution, rather than relying on frozen spatial features.

A tempting shortcut would be to put that distribution matching directly on $$\mathbf{K}$$. That does not work in a filter. Because $$\mathbf{K}_{t+1}$$ has a path from $$\mathbf{K}_t$$ and $$\mathbf{a}_t$$ through the predictor, the predictor could produce a well-distributed but entirely made-up trajectory while the corrector ignores the observation and outputs zero correction. Every loss would be satisfied and nothing would be grounded. The fix is a separate, stateless target encoder $$\mathcal{E}$$ that sees only a single multimodal observation $$\mathbf{O}_{t+1}$$ (all available modalities—frozen DINOv2 visual patches and robot proprioception on Push-T),

$$
\mathbf{e}_{t+1} = \mathcal{E}\left(\mathbf{O}_{t+1}\right),
$$

and a small head $$\mathcal{H}$$ that reads a prediction of that embedding out of the predicted knowledge state, $$\hat{\mathbf{e}}_{t+1} = \mathcal{H}(\hat{\mathbf{K}}_{t+1})$$. The grounding loss is then just the distance between the two, applied to both the one-step predictions and the open-loop rollouts. Since $$\mathcal{E}$$ is trained jointly with the world model, it is free to drop observation details that are unpredictable or irrelevant—the main advantage of learned-target JEPAs over frozen-target ones. And since it never sees $$\mathbf{K}$$ or the action, the shortcut above is closed.

What stops $$\mathcal{E}$$ from collapsing is RDMReg (Rectified Distribution-Matching Regularization). The embeddings are made non-negative with a ReLU-like output layer, and their distribution across a batch is pushed toward a fixed Rectified Laplace distribution (the $$p = 1$$ case of the Rectified Generalized Gaussian family in LpWM): samples of a zero-mean Laplace distribution with every negative value clipped to zero. About half of each coordinate's mass sits exactly at zero, so the embeddings are sparse, and the heavy exponential tail lets a few coordinates fire strongly when something salient happens, like the pusher making contact with the T. The parameters of the target distribution are fixed, not learned, otherwise it could just shrink to a point at zero.

<div class="fig-todo">
  <strong>Figure placeholder:</strong> the target distribution. A Laplace density next to its rectified version (a point mass of 0.5 at zero plus the positive tail), possibly with the Gaussian and rectified Gaussian alongside for comparison.
</div>

Matching distributions in high dimensions directly is hard, so RDMReg uses random one-dimensional projections. By the Cramér-Wold theorem, two distributions are the same if and only if all of their one-dimensional projections are the same. A fresh batch $$\mathbf{Y}$$ of samples is drawn from the target distribution each step, both it and the batch of embeddings $$\mathbf{E} = [\mathbf{e}_1, \dots, \mathbf{e}_B]^\top$$ are projected onto $$S$$ random unit directions $$\mathbf{c}_s$$, and each projected column is sorted. In one dimension, sorting gives the optimal matching, so the mean squared difference between the sorted values is the exact 1D squared 2-Wasserstein distance; averaging across random directions yields a Monte Carlo estimate of the sliced squared 2-Wasserstein loss:

$$
\mathcal{L}_{\mathrm{RDMReg}} = \frac{1}{BS} \sum_{s=1}^{S} \sum_{i=1}^{B} \left( \mathrm{sort}\left(\mathbf{E}\mathbf{c}_s\right)_i - \mathrm{sort}\left(\mathbf{Y}\mathbf{c}_s\right)_i \right)^2.
$$

<div class="fig-todo">
  <strong>Figure placeholder:</strong> the \(L_p\) grounding path. \(\mathbf{O}_{t+1}\) into the stateless encoder \(\mathcal{E}\) giving \(\mathbf{e}_{t+1}\) (with RDMReg on the batch), and \(\hat{\mathbf{K}}_{t+1}\) into the head \(\mathcal{H}\) giving \(\hat{\mathbf{e}}_{t+1}\), with the grounding loss between them. Could also be added as a second panel to the filter loop figure.
</div>

Planning becomes cheaper too: the full goal observation $$\mathbf{O}_g$$ (all modalities—image and proprioception on Push-T) is encoded once into $$\mathbf{e}_g = \mathcal{E}(\mathbf{O}_g)$$, and each imagined final state is scored with $$\lVert \mathcal{H}(\hat{\mathbf{K}}_{t+H}) - \mathbf{e}_g \rVert$$, with no decoder $$\mathcal{D}$$ in the planning loop.

To keep the comparison against frozen-target grounding clean, the first `kwm_lp` experiments keep the filter and observation inputs identical, feeding the exact same multimodal $$\mathbf{O}_{t+1}$$ (frozen DINOv2 visual patches and robot proprioception) into $$\mathcal{E}$$. Bigger changes, like learning the visual encoder end-to-end from pixels or making $$\mathbf{K}$$ itself sparse, will come as separate experiments.

### Results

The first benchmark is fully observed Push-T, compared against DINO-WM. Both models use the same frozen DINOv2 ViT-S/14 features, the same data, the same frameskip of 5, and the same CEM/MPC planner with DINO-WM's search budget (300 samples, 30 elites, 30 iterations, a horizon of 5 model steps), on 50 goals from the validation set that are reachable in 25 environment steps. An episode counts as a success when the T and the pusher both end up close enough to the goal pose. On this task DINO-WM is already near its ceiling, so the interesting question here is whether KWM can match it with a much smaller state, before moving on to a partially observed version of Push-T where a persistent belief should actually matter.

[RESULTS: planning success, and anything else you want to report so far.]

<div class="fig-todo">
  <strong>Table/figure placeholder:</strong> planning success on fully observed Push-T for DINO-WM (released checkpoint and/or retrained) and KWM (patch grounding), with state size and planning time per step.
</div>

<div class="fig-todo">
  <strong>Figure placeholder:</strong> open-loop rollout error against horizon (visual and proprioception) for KWM and DINO-WM.
</div>

<div class="fig-todo">
  <strong>Figure placeholder:</strong> example planning episodes (side-by-side videos or GIFs of DINO-WM and KWM reaching the same goal).
</div>

<div class="fig-todo">
  <strong>Figure placeholder (optional):</strong> diagnostics, e.g. correction size over an episode (large at the first step, small during smooth motion, spiking at contacts) and linear probes of T and pusher pose from \(\mathbf{K}\).
</div>

### Time Notation

At a given time step we have three main variables: the observation $$\mathbf{O}_t$$ (the collection of all sensor observations across every available modality—vision, proprioception, etc.), the knowledge $$\mathbf{K}_t$$, and the action $$\mathbf{a}_t$$. The observation $$\mathbf{O}_t$$ precedes the knowledge $$\mathbf{K}_t$$, and the action $$\mathbf{a}_t$$ is taken after forming $$\mathbf{K}_t$$. As such, $$\mathbf{O}_{t+1}$$ is the observation following action $$\mathbf{a}_t$$, and $$\mathbf{K}_{t+1}$$ is the knowledge updated with $$\mathbf{O}_{t+1}$$. This matches the usual reinforcement learning convention and the Push-T data, where the action stored with a frame is the one taken after seeing it (robotics filtering texts often index the action by the step it leads into instead; the events are the same, only the action labels shift by one).

<div class="fig-todo">
  <strong>Figure placeholder:</strong> time notation. A timeline \(\mathbf{O}_0 \; \mathbf{K}_0 \; \mathbf{a}_0 \mid \mathbf{O}_1 \; \mathbf{K}_1 \; \mathbf{a}_1 \mid \dots\) with one filter step (\(\mathcal{P}\) then \(\mathcal{C}\)) bracketed as it crosses the boundary between steps.
</div>

### Implementation

This project was implemented in <a href="https://pytorch.org/">PyTorch</a>, with <a href="https://hydra.cc/">Hydra</a> configs for models, data, planners, and evaluation suites. The predict-correct filter is shared code, with each grounding variant as a small package on top of it, so swapping how $$\mathbf{K}$$ is grounded does not touch anything else. DINO-WM was ported from its released code as a baseline (it loads the released Push-T checkpoint), and both models plan through the same CEM/MPC planner and run on the same cached DINOv2 features, so differences in results come from the models and not the pipeline. The code is on <a href="https://github.com/AndrewMasker/K-WM">GitHub</a>.
