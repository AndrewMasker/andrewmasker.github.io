---
layout: page
title: Knowledge World Model
description: a JEPA-like latent belief world model
img: assets/img/projects/personal/knowledge_world_model/kwm_patch/goal07_open_loop.gif
importance: 1
category: research
related_publications: false
---

{% include project_summary_style.liquid %}

<style>
  .wm-table {
    margin: 0 auto;
    border-collapse: collapse;
    border: 1px solid var(--global-divider-color);
  }
  .wm-table th, .wm-table td {
    text-align: center;
    padding: 0.45rem 0.75rem;
    border-bottom: 1px solid var(--global-divider-color);
  }
  .wm-table thead tr:last-child th,
  .wm-table thead th[rowspan] {
    border-bottom: 2px solid var(--global-divider-color);
  }
  .wm-table .method { text-align: left; vertical-align: bottom; }
  .wm-table .group-start { border-left: 1px solid var(--global-divider-color); }
  .table-caption {
    margin-top: 1.5rem;
    margin-bottom: 0.5rem;
  }
  .wm-table-wrap {
    overflow-x: auto;
    margin-bottom: 1.5rem;
  }
  .pusht-grid {
    display: grid;
    grid-template-columns: 4.5rem repeat(3, minmax(0, 1fr));
    gap: 0.5rem 0.75rem;
    align-items: center;
    margin-top: 1.5rem;
  }
  .pusht-grid-header {
    text-align: center;
    font-weight: 700;
  }
  .pusht-grid-label {
    text-align: right;
    font-weight: 700;
    white-space: nowrap;
  }
  .pusht-grid figure {
    margin: 0;
  }
  @media (max-width: 576px) {
    .pusht-grid {
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 0.35rem 0.4rem;
    }
    .pusht-grid-corner {
      display: none;
    }
    .pusht-grid-label {
      grid-column: 1 / -1;
      text-align: left;
      margin-top: 0.5rem;
    }
  }
</style>

<div class="project-summary">
<p><strong>What it is:</strong> An action-conditioned world model for robot planning that uses a Bayes/Kalman filter architecture to propagate a latent belief "knowledge" set.</p>
<div class="pusht-grid">
<div class="pusht-grid-label">Goal 07</div>
  <div>{% include video.liquid path="assets/img/projects/personal/knowledge_world_model/dino_wm/goal07_open_loop.mp4" class="img-fluid rounded" autoplay=true loop=true muted=true %}</div>
  <div>{% include video.liquid path="assets/img/projects/personal/knowledge_world_model/kwm_patch/goal07_open_loop.mp4" class="img-fluid rounded" autoplay=true loop=true muted=true %}</div>
  <div>{% include figure.liquid path="assets/img/projects/personal/knowledge_world_model/kwm_patch/goal07_goal.png" alt="Push-T Goal 07 target state" class="img-fluid rounded" %}</div>
</div>
<div class="caption">
    A comparison between DINO-WM (left), KWM (middle), and the goal image (right) on fully observed Push-T.
</div>
<p><strong>What I did:</strong> I designed the method, composed of a prediction model and a correction model that work together to roll forward a set of knowledge tokens for planning. I built it in PyTorch, taking frozen DINOv2 visual features and robot proprioception as observations. I also ported DINO-WM from its released code as a baseline and wrote a shared cross-entropy method (CEM) / model-predictive control (MPC) planner, so both models plan with the same search settings on the Push-T task. So far, <code>kwm_patch</code> matches DINO-WM's 84% open-loop success rate (42/50) and reaches 86% vs. 88% in MPC (43/50 vs. 44/50) on fully observed Push-T, while planning ~28× faster on an RTX 3060 (1.77 s vs. 49.84 s per plan) with a 32-token state instead of DINO-WM's 588 patch tokens (3 frames of 196 patches). Next I'm testing a learned-target grounding loss, and occluded Push-T, where keeping a belief over time should matter most.</p>
<p><strong>Links:</strong> <a href="https://github.com/AndrewMasker/K-WM">Code (GitHub)</a></p>
</div>

Note: This project is still in progress. This page gives an overview along with the current results. More to come soon!

### Useful Skills Learned/Used

PyTorch, transformer/attention architectures, pretrained vision encoders (DINOv2), self-supervised latent world models (JEPA-style), model-predictive control (CEM/MPC), representation collapse prevention

### Introduction

A big part of making useful and general robotic systems like household assistants, industrial operators, and self-driving cars will undoubtedly be planning. Learned policies that cannot plan are certainly useful, especially for low-level, intuitive tasks, but they have fundamental limits when it comes to complex objectives that require serious forethought and knowledge of the consequences of actions. They are also potentially dangerous, given that they are not goal-driven and there is nothing other than the statistics of the dataset they were trained on to ensure they will take safe actions.

It is true that approaches such as vision-language-action (VLA) models must have some internal representation of the world given their ability to interact with it, but the architecture does not expose the representation in a way that is easy to plan with.

In contrast, world models are designed explicitly such that planning can be used to choose actions. By having some representation of the state of the world along with a model of how said state will change over time given some potential actions (i.e. the world model), one can plan a sequence of actions from the initial world state to some desired world state using one of many well-principled planning methods.

One large category of world modeling approaches uses generative methods. While this is a rather diverse set of techniques, an overarching theme is prediction within the space of observations, requiring a generative architecture to predict pixels, single frames, or video segments. Due to the training targets being actual observations, training can't easily collapse, no details get thrown away, and results are highly interpretable as you can simply look at the predictions. The downside is that a lot of capacity and compute goes into details that do not matter for the task, like the exact texture of a table or the flicker of a light, and planning means generating many imagined futures in a very high-dimensional space.

Another category is composed of more JEPA-style, latent world modeling approaches. The idea, following the Joint Embedding Predictive Architecture (<a href="https://openreview.net/forum?id=BZ5a1r-kVsf">JEPA</a>) proposed by LeCun, is to encode observations into a learned latent space and make predictions there instead of in pixel space. The model is free to throw away whatever it cannot or does not need to predict, which keeps the representation compact and makes long rollouts and planning much cheaper. The catch is collapse: if the model is only asked to make its predicted latent match the encoded latent, the easiest solution is to map everything to a constant, which is perfectly predictable but completely useless. Every latent world model needs some mechanism to prevent this, and much of the design comes down to how that is done (more on this [below](#preventing-collapse)).

<a href="https://arxiv.org/abs/2411.04983">DINO-WM</a> is a good example of the latent approach. It sidesteps collapse by using a frozen, pretrained DINOv2 encoder, so the latent targets are fixed, and trains a transformer to predict the next frame's patch features from a short history of previous patch features and a potential action. It plans well on tasks like Push-T, but its state is just a short window of observations, meaning there is no persistent memory of anything outside that window, and every planning step has to push hundreds of patch tokens through the predictor (14×14 = 196 patches per frame, or 588 tokens across a 3-frame window on Push-T).

KWM is my attempt at keeping the benefits of latent prediction while giving the model an actual state: a compact belief about the world that persists over time and is updated as new observations come in, much like the state estimate in a classical filter.

### Knowledge World Model (KWM)

There are two main ideas that make KWM distinct from many other JEPA-like world models. The first idea is to give the world model a persistent state $$\mathbf{K}$$ which holds the current knowledge or belief about the world: things like robot pose, object poses/velocities, what the agent should currently be observing, etc. Ideally, this will allow for short-term memory and object permanence, both of which are not seen in world models whose state is composed of a short history of observations. The other main idea is to embed the world model into a Predict-Correct loop, similar to a Bayes or Kalman filter. This is what allows the knowledge state $$\mathbf{K}$$ to persist for long periods of time, with the Correct stage updating it with new observations.

Note: please see [here](#time-notation) for an explanation of the time notation.

#### The Predict-Correct Loop

As the method follows a Predict-Correct filter structure, it is composed of two core models: the predictor $$\mathcal{P}$$ and the corrector $$\mathcal{C}$$. The predictor predicts the next knowledge state from the current knowledge state and a potential action with

$$
\hat{\mathbf{K}}_{t+1} = \mathcal{P}\left(\mathbf{K}_t , \mathbf{a}_t\right).
$$

The corrector corrects the predicted knowledge state with the observation $$\mathbf{O}_{t+1}$$, which represents all sensor observations available at step $$t+1$$ across any modality (vision, proprioception, tactile, etc.; frozen DINOv2 visual patches and robot proprioception on Push-T). Mathematically, the correct step is

$$
\mathbf{K}_{t+1} = \mathcal{C}\left(\hat{\mathbf{K}}_{t+1} , \mathbf{O}_{t+1}\right).
$$

Fig. 1 demonstrates one step of the filter loop, though it should be noted that there is no hard constraint on the number of predictions or corrections in a single pass. One could imagine multiple predictions in a row during rollout if observations are not available.

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/filter_loop.png" url="https://andrewmasker.com/technical-media/kwm/website/filter_loop.png" avoid_scaling=true zoomable=true title="KWM predict-correct loop" alt="Diagram of one KWM predict-correct filter step showing predictor P and corrector C" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 1. One step of the KWM filter. The predictor imagines the next knowledge state from the current one and an action, then the corrector fixes that prediction using the observation that actually followed. (Click any diagram on this page to zoom.)
</div>

Action sequences can then be planned with open-loop rollouts of the predictor (Fig. 2), and accurate control can be achieved in an MPC loop using the corrector to update the knowledge state after each action step.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/planning_rollout.png" url="https://andrewmasker.com/technical-media/kwm/website/planning_rollout.png" avoid_scaling=true zoomable=true title="KWM planning rollout" alt="Diagram of open-loop planning rollout applying predictor P repeatedly for H steps to compute goal cost" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 2. Planning with KWM. Starting from the current knowledge state, the predictor is applied to its own output once per candidate action, with no observations, and the final imagined state is scored against the goal.
</div>

The important thing here is that the predictor never sees an observation. Everything it needs to imagine the future has to already be in $$\mathbf{K}$$, otherwise it cannot predict what happens next.

#### The Knowledge State

The knowledge state $$\mathbf{K}_t$$ is an unordered set of $$n_K$$ continuous tokens,

$$
\mathbf{K}_t = \left\{\mathbf{k}_t^{1}, \dots, \mathbf{k}_t^{n_K}\right\}, \qquad \mathbf{k}_t^{i} \in \mathbb{R}^{d_K}.
$$

Being a set means the index of a token carries no meaning on its own; the content of the token says what it holds. While this may seem like an inconsequential choice, it will eventually allow for more knowledge tokens to be added at inference time if the current set saturates. Both the predictor and corrector are built from attention without any positional embeddings on $$\mathbf{K}$$, so they treat the tokens symmetrically. Each token still keeps its identity over time though, since both models update every token in place: token $$i$$ of the prediction $$\hat{\mathbf{K}}_{t+1}$$ is the same token as token $$i$$ of the corrected state $$\mathbf{K}_{t+1}$$. This makes comparing the two trivial, with no matching step needed.

After every update, each token is passed through a parameter-free normalization (RMSNorm by default), which keeps repeated application of the predictor from drifting $$\mathbf{K}$$ off to regions it was never trained on and puts distances between states on a fixed scale.

To start an episode, $$\mathbf{K}_0$$ is initialized as random noise (projected onto the normalized manifold) and refined by applying the corrector a few times to the first observation $$\mathbf{O}_0$$. The random start breaks the symmetry between tokens, so they can specialize to different content, and since nothing is tied to a specific token index the number of tokens could be changed without retraining. This is one aspect of the current architecture that may need to be revisited to ensure that the tokens are capable of specializing when starting from random noise, as current results do not show specialization of knowledge tokens (see [Token Redundancy and Effective Latent Size](#token-redundancy-and-effective-latent-size) below; this may simply reflect the low dimensionality of Push-T, though that needs to be verified).

#### Prediction Model

The predictor rolls the knowledge state forward given a potential action, with no observation (Fig. 3). The action chunk is embedded into a handful of action tokens, concatenated with the knowledge tokens along the set dimension, and the whole set is passed through a self-attention transformer. The knowledge rows of the output are projected through a zero-initialized linear layer to give a residual update $$\mathbf{\Delta}^\mathcal{P}_{t+1} = \mathcal{P}_{\Delta}\left(\mathbf{K}_t, \mathbf{a}_t\right)$$, which is added to $$\mathbf{K}_t$$ and normalized:

$$
\hat{\mathbf{K}}_{t+1} = \mathrm{norm}\left(\mathbf{K}_t + \mathcal{P}_{\Delta}\left(\mathbf{K}_t, \mathbf{a}_t\right)\right).
$$

Because the output projection starts at exactly zero and the normalization is idempotent, the predictor starts out as the identity: "nothing changes" is the default, and the model learns what actions actually do from there.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/predict_step.png" url="https://andrewmasker.com/technical-media/kwm/website/predict_step.png" avoid_scaling=true zoomable=true title="KWM prediction model" alt="Architecture diagram of the KWM prediction model P" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 3. The prediction model. The action vector \(\mathbf{a}_t\) is projected to \(n_A\) action tokens and summed with learned role embeddings \(\mathbf{E}^{\mathrm{act}}\). The action tokens and knowledge tokens \(\mathbf{K}_t\) are processed by a self-attention transformer, and the \(n_K\) knowledge rows pass through a zero-initialized linear layer to form the residual update \(\mathbf{\Delta}^\mathcal{P}_{t+1}\). Adding this residual to \(\mathbf{K}_t\) and normalizing yields the predicted knowledge state \(\hat{\mathbf{K}}_{t+1}\).
</div>

#### Correction Model

The corrector takes the predicted state for the action that was actually taken and corrects it with the observation that followed. Rather than rebuilding the state from scratch, it outputs a residual correction $$\mathbf{\Delta}^\mathcal{C}_{t+1}=\mathcal{C}_{\Delta}\left(\hat{\mathbf{K}}_{t+1}, \mathbf{O}_{t+1}\right)$$ which is added to the prediction to yield the corrected state:

$$
\mathbf{K}_{t+1} = \mathrm{norm}\left(\hat{\mathbf{K}}_{t+1} + \mathcal{C}_{\Delta}\left(\hat{\mathbf{K}}_{t+1}, \mathbf{O}_{t+1}\right)\right).
$$

This is the same role the innovation plays in a Kalman filter. When the predictor got things right, the correction should be zero, and the size of the correction is a direct measure of how surprised the model was.

Inside the corrector, a perception readout $$\mathcal{R}$$ serves to distill information from observations to reduce the number of tokens going into computationally expensive steps. It takes each modality inside $$\mathbf{O}_{t+1}$$ (such as frozen DINOv2 visual patches and robot proprioception on Push-T) and embeds them into a shared token space from which they can be queried. Predicted knowledge tokens, along with a small set of learned global queries $$\mathbf{Q}^{\mathrm{glob}}$$, query the embedded observation tokens through a single cross-attention layer. The predicted knowledge tokens should then be "looking" for information pertaining to themselves while the global queries provide information even if the knowledge tokens weren't "looking" where they should be. The outputs of this cross-attention step are perception tokens associated with the knowledge tokens $$\mathbf{Z}_{t+1}^{\mathrm{obs}}$$ and the global perception tokens $$\mathbf{Z}_{t+1}^{\mathrm{glob}}$$ associated with the global queries. After the readout head, each knowledge token is concatenated along the feature dimension ($$\|$$ in Fig. 4) with its perception token and linearly projected from $$2d_K$$ back to $$d_K$$, while the global perception tokens receive learned role embeddings $$\mathbf{E}^{\mathrm{glob}}$$. The combined knowledge/perception tokens and global perception tokens are then processed together by a transformer, and a zero-initialized head produces the correction $$\mathbf{\Delta}^\mathcal{C}_{t+1}$$ for the $$n_K$$ knowledge rows.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/correct_step.png" url="https://andrewmasker.com/technical-media/kwm/website/correct_step.png" avoid_scaling=true zoomable=true title="KWM correction model" alt="Architecture diagram of the KWM correction model C including perception readout R, feature concatenation, transformer, and residual normalization" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 4. The correction model. The perception readout \(\mathcal{R}\) reads the observation using the predicted knowledge tokens and learned global queries \(\mathbf{Q}^{\mathrm{glob}}\), concatenates (\(\|\)) each knowledge token with its readout \(\mathbf{Z}_{t+1}^{\mathrm{obs}}\), adds role embeddings \(\mathbf{E}^{\mathrm{glob}}\) to \(\mathbf{Z}_{t+1}^{\mathrm{glob}}\), mixes all tokens in a transformer, and writes a zero-initialized residual correction onto the prediction.
</div>

One subtle issue with penalizing a continuous residual using an $$L_2$$ distance is that, in a noiseless continuous space, $$L_2$$ distance has no intrinsic correlation with the amount of information between two vectors. Because neural networks can amplify arbitrarily small perturbations, arbitrarily large amounts of information can be condensed into tiny $$L_2$$ distances between tokens. This means that, if no modifications were made, our token-based losses like $$\mathcal{L}_\mathrm{dyn}$$ and $$\mathcal{L}_\mathrm{rep}$$ (seen below) would target something other than the actual information difference between two tokens. To resolve this issue and price information directly, Gaussian noise is added to the corrected state during training ($$\sigma = 0.05$$ per dimension by default, alongside a smaller $$\sigma = 0.02$$ on the predictor for rollout robustness). Adding fixed-scale Gaussian noise means that information encoded below the noise scale gets washed out, so conveying more information requires larger moves in $$L_2$$. This is done after normalization so that the corrector can't scale $$\mathbf{\Delta}^\mathcal{C}_{t+1}$$ normal to the manifold to drown out noise; the noisy state is then renormalized before flowing into subsequent steps and readouts. With fixed noise, the squared size of the correction residual behaves like a KL divergence, which bounds how much information a single step can bring in.

#### Training the Filter

There is no ground truth knowledge state, so the predictor is trained to anticipate whatever the corrector produces. The distance between the two is the mean squared difference between paired tokens,

$$
d\left(\hat{\mathbf{K}}, \mathbf{K}\right) = \frac{1}{n_K\, d_K} \sum_{i=1}^{n_K} \left\lVert \hat{\mathbf{k}}^{i} - \mathbf{k}^{i} \right\rVert_2^2,
$$

and it is used twice, comparing $$\hat{\mathbf{K}}_{t+1}$$ against the noiseless corrected mean $$\mathbf{K}_{t+1}^{\mathrm{mean}} = \mathrm{norm}(\hat{\mathbf{K}}_{t+1} + \mathbf{\Delta}^\mathcal{C}_{t+1})$$ (before training noise is added) with the stop-gradient $$\mathrm{sg}(\cdot)$$ on opposite sides and asymmetric weights ($$\mathcal{L}_{\mathrm{dyn}}$$ weighted 5× higher than $$\mathcal{L}_{\mathrm{rep}}$$ by default, similar to KL balancing in Dreamer):

$$
\mathcal{L}_{\mathrm{dyn}} = \max\left(\tau,\; d\left(\hat{\mathbf{K}}_{t+1}, \mathrm{sg}\left(\mathbf{K}_{t+1}^{\mathrm{mean}}\right)\right)\right), \qquad
\mathcal{L}_{\mathrm{rep}} = \max\left(\tau,\; d\left(\mathrm{sg}\left(\hat{\mathbf{K}}_{t+1}\right), \mathrm{norm}\left(\mathrm{sg}\left(\hat{\mathbf{K}}_{t+1}\right) + \mathbf{\Delta}^\mathcal{C}_{t+1}\right)\right)\right).
$$

Detaching $$\hat{\mathbf{K}}_{t+1}$$ inside the corrector's residual skip in $$\mathcal{L}_{\mathrm{rep}}$$ preserves the exact same distance value while preventing the skip connection from sending an opposing gradient back into the predictor. The dynamics loss $$\mathcal{L}_{\mathrm{dyn}}$$ trains the predictor to anticipate the corrector, and the lighter representation loss $$\mathcal{L}_{\mathrm{rep}}$$ keeps the corrector's corrections small, so it only writes in what the predictor could not have known without forcing the corrector to ignore observations just to make prediction easier. The floor $$\tau$$ (a "free distance", applied per step before averaging) stops the representation loss from pushing the corrections all the way to zero, at which point the corrector would stop using observations at all.

Training runs on short windows of an episode. The first step is a closed-loop rollout; the filter steps through the window with the executed actions and real observations, from which $$\mathcal{L}_{\mathrm{dyn}}$$ and $$\mathcal{L}_{\mathrm{rep}}$$ are calculated. Then, from detached states along that closed-loop trajectory, the predictor is rolled out open-loop for $$W$$ steps with no corrections to produce multi-step imagined states $$\hat{\mathbf{K}}_{t+k} \ \forall \ k \in \{1...W\}$$, and a matching loss $$\mathcal{L}_\mathrm{match}$$ is taken against the corresponding noiseless closed-loop means. This latent overshooting is what keeps multi-step rollouts accurate, since planning only ever uses the predictor on its own output.

The noiseless corrected state is used for the losses $$\mathcal{L}_\mathrm{dyn}$$ and $$\mathcal{L}_\mathrm{rep}$$, along with the targets of $$\mathcal{L}_\mathrm{match}$$, so the noise does not bias those distance losses. Subsequent steps and readouts receive the noised state, giving the information-bottleneck benefits of a noisy latent space without hurting our gradient stability.

There is also a variance loss $$\mathcal{L}_\mathrm{var}$$ taken over the batch to promote diversity of both the knowledge and perception tokens.

None of these filter losses tie $$\mathbf{K}$$ to observations on their own: the dynamics and representation losses only ask the predictor and corrector to agree, and the variance term alone can be satisfied by arbitrary noise.

### Preventing Collapse

Without an observation-grounding objective, the perception readout can map every observation to the same thing and the predictor and corrector will happily agree on a constant knowledge state. Something has to tie $$\mathbf{K}$$ to what the agent actually observes and knows.

While KWM's predict-correct filter is consistent, two different JEPA grounding strategies are proposed to prevent collapse. They can be compared cleanly with everything else held fixed (same predictor, corrector, variance loss, filter losses, frozen DINOv2 features, and optimizer).

#### Frozen-Target Grounding: Multimodal Observation Decoding

The first approach (`kwm_patch` in the code) grounds $$\mathbf{K}$$ by decoding fixed targets for every modality in $$\mathbf{O}_t$$, making it a frozen-target JEPA in the same family as DINO-WM. Mirroring how the perception readout $$\mathcal{R}$$ reads all modalities of an observation, a multimodal observation decoder $$\mathcal{D}$$ maps any knowledge state $$\mathbf{K}$$ to a predicted observation $$\hat{\mathbf{O}} = \mathcal{D}(\mathbf{K})$$. This is done via modality-specific heads: on Push-T, a visual patch head $$\mathcal{D}_{\mathrm{vis}}$$ predicts the frozen DINOv2 patch features $$\hat{\mathbf{O}}^{\mathrm{vis}}$$, and a proprioception head $$\mathcal{D}_{\mathrm{prop}}$$ predicts the robot's measured state $$\hat{\mathbf{O}}^{\mathrm{prop}}$$ (position and velocity). The main collapse prevention here relies on the fact that the DINOv2 encoder is frozen and proprioception comes directly from sensors, so the targets cannot move and a collapsed $$\mathbf{K}$$ simply fails to predict them. Fig. 5 shows how the closed-loop grounding loss $$\mathcal{L}_\mathrm{rec}$$ is calculated, though the same loss is also applied to open-loop rollouts.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/filter_loop_decode.png" url="https://andrewmasker.com/technical-media/kwm/website/filter_loop_decode.png" avoid_scaling=true zoomable=true title="KWM decode model" alt="Architecture diagram of the KWM filter loop with the decode model" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 5. The closed-loop filter model with the decode module \(\mathcal{D}\) for representation collapse prevention.
</div>

For the visual modality, $$\mathcal{D}_{\mathrm{vis}}$$ builds one query per patch from that patch's fixed 2D position embedding, and these queries cross-attend into the knowledge tokens through a shallow transformer before a linear head maps them to DINOv2's feature width. There is no self-attention between patch queries, so each patch is decoded independently. During training, only a random subset of patches (64 of the 14×14 = 196 patches by default) is decoded per state:

$$
\mathcal{L}_{\mathrm{rec,vis}} = \frac{1}{M\, d_{\mathrm{vis}}} \sum_{j \in \mathcal{M}} \left\lVert \mathcal{D}_{\mathrm{vis}}\left(\mathbf{K}_t, j\right) - \mathrm{LN}\left(\mathbf{O}_t^{\mathrm{vis},\, j}\right) \right\rVert_2^2,
$$

where $$\mathcal{M}$$ is the random set of $$M$$ patch indices, $$d_{\mathrm{vis}}$$ is the visual feature width (384 for DINOv2 ViT-S/14), $$\mathbf{O}_t^{\mathrm{vis},\, j}$$ is the frozen visual feature of patch $$j$$ from the visual component of $$\mathbf{O}_t$$, and $$\mathrm{LN}$$ is a parameter-free layer norm on the target so the loss starts near 1. For proprioception, $$\mathcal{D}_{\mathrm{prop}}$$ uses a learned content query that cross-attends into $$\mathbf{K}_t$$, with a matching MSE loss $$\mathcal{L}_{\mathrm{rec,prop}} = \frac{1}{d_{\mathrm{prop}}} \lVert \mathcal{D}_{\mathrm{prop}}(\mathbf{K}_t) - \mathbf{O}_t^{\mathrm{prop}} \rVert_2^2$$. Together, these form the weighted grounding loss $$\mathcal{L}_{\mathrm{rec}}$$, which is evaluated on both the closed-loop corrected states $$\mathbf{K}_t$$ and the open-loop predicted states $$\hat{\mathbf{K}}_{t+k}$$ against the corresponding real observation components, grounding the corrector as well as the predictor's rollouts.

For planning (Fig. 6), the final imagined state $$\hat{\mathbf{K}}_{t+H}$$ is decoded by $$\mathcal{D}$$ and compared against the corresponding components of the goal observation $$\mathbf{O}_\mathrm{g}$$, which is the same kind of cost DINO-WM uses. This makes for a like-to-like comparison on Push-T.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/planning_rollout_decode.png" url="https://andrewmasker.com/technical-media/kwm/website/planning_rollout_decode.png" avoid_scaling=true zoomable=true title="KWM planning rollout decode" alt="Architecture diagram of the KWM planning loop with the decode model" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 6. Planning rollout using the multimodal observation decoder \(\mathcal{D}\) to compare the terminal imagined state \(\hat{\mathbf{K}}_{t+H}\) against the goal observation \(\mathbf{O}_\mathrm{g}\).
</div>

The trade-off is that because the visual targets are a fixed spatial grid of pretrained features, the knowledge state has to carry enough information to predict every patch, including ones that do not matter or cannot be predicted. On Push-T, with its clean fixed background, that is cheap. In a cluttered or changing scene, it means spending capacity on things the planner does not care about. There is also a second, subtler caveat: because $$\mathcal{L}_\mathrm{rec}$$ is applied to the closed-loop corrected states $$\mathbf{K}_t$$ as well as to predicted states, and $$\mathbf{K}_t$$ has already seen $$\mathbf{O}_t$$, part of the grounding objective acts as a same-frame autoencoder rather than a purely predictive JEPA loss. An ablation that applies $$\mathcal{L}_\mathrm{rec}$$ only to predicted states would make `kwm_patch` a strictly frozen-target JEPA, and would separate the effect of frozen versus learned targets from the effect of same-frame reconstruction when comparing against `kwm_lp` (which omits that term).

#### Learned-Target Grounding: RDMReg Collapse Prevention

The second approach (`kwm_lp`, planned next) drops the multimodal observation decoder $$\mathcal{D}$$ entirely (both $$\mathcal{D}_{\mathrm{vis}}$$ and $$\mathcal{D}_{\mathrm{prop}}$$) and replaces it with a jointly learned target representation. It follows the recent <a href="https://arxiv.org/abs/2608.22764">LpWM</a> and <a href="https://arxiv.org/abs/2603.19312">LeWorldModel</a> line of work, where collapse is prevented by forcing the distribution of learned embeddings to match a fixed target distribution, rather than relying on frozen features.

A tempting shortcut would be to apply distribution matching directly to $$\mathbf{K}$$, but that fails in a filter: because $$\mathbf{K}_{t+1}$$ has a path from $$\mathbf{K}_t$$ and $$\mathbf{a}_t$$ through the predictor, $$\mathcal{P}$$ could generate a well-distributed but completely fabricated trajectory while $$\mathcal{C}$$ ignores observations and outputs zero correction. Instead, the target representation is a learned latent embedding produced by a stateless target encoder $$\mathcal{E}$$ that sees only a single multimodal observation $$\mathbf{O}_{t+1}$$ (all available modalities, i.e., frozen DINOv2 visual patches and robot proprioception on Push-T),

$$
\mathbf{e}_{t+1} = \mathcal{E}\left(\mathbf{O}_{t+1}\right),
$$

and a small head $$\mathcal{H}$$ that predicts that embedding from a predicted knowledge state, $$\hat{\mathbf{e}}_{t+1} = \mathcal{H}(\hat{\mathbf{K}}_{t+1})$$. The grounding loss is then the squared $$L_2$$ distance between the predicted and encoded embeddings,

$$
\mathcal{L}_\mathrm{emb} = \left\lVert \hat{\mathbf{e}}_{t+1} - \mathbf{e}_{t+1} \right\rVert_2^2,
$$

applied to both the one-step closed-loop predictions $$\hat{\mathbf{K}}_{t+1}$$ and the multi-step open-loop predictions $$\hat{\mathbf{K}}_{t+k}$$ (against $$\mathbf{e}_{t+k}$$).

Notice that unlike $$\mathcal{L}_{\mathrm{rec}}$$ in `kwm_patch`, $$\mathcal{L}_{\mathrm{emb}}$$ is **not** applied directly to the corrected state $$\mathbf{K}_{t+1}$$ in the closed-loop rollout. Because $$\mathbf{K}_{t+1} = \mathcal{C}(\hat{\mathbf{K}}_{t+1}, \mathbf{O}_{t+1})$$ has already seen $$\mathbf{O}_{t+1}$$, comparing $$\mathcal{H}(\mathbf{K}_{t+1})$$ against $$\mathcal{E}(\mathbf{O}_{t+1})$$ turns $$\mathbf{O}_{t+1} \to \mathcal{C} \to \mathbf{K}_{t+1} \to \mathcal{H}$$ into a same-frame autoencoder:

$$
\mathbf{O}_{t+1} \to \mathcal{C} \to \mathbf{K}_{t+1} \to \mathcal{H} \to \boxed{\hat{\mathbf{e}}_{t+1} \quad \mathrm{loss} \quad \mathbf{e}_{t+1}} \gets \mathcal{E} \gets \mathbf{O}_{t+1}.
$$

With that, $$\mathcal{C}$$ and $$\mathcal{E}$$ could collude to encode easy, unpredictable high-entropy clutter from $$\mathbf{O}_{t+1}$$ to satisfy distribution matching cheaply, working directly against the JEPA goal of discarding unpredictable detail.

Evaluating $$\mathcal{L}_{\mathrm{emb}}$$ only on predicted states $$\hat{\mathbf{K}}_{t+1}$$ (and open-loop $$\hat{\mathbf{K}}_{t+k}$$) closes that loophole using the time step itself: $$\hat{\mathbf{K}}_{t+1}$$ has never seen $$\mathbf{O}_{t+1}$$, and stateless $$\mathcal{E}(\mathbf{O}_{t+1})$$ has never seen $$\mathbf{O}_{\le t}$$, so they can only agree on information from the past that actually predicts the future, forcing the embedding to discard unpredictable clutter. Crucially, $$\mathcal{C}$$ is still trained at every non-terminal step $$t$$ without any extra stop-gradients, because $$\mathbf{K}_t = \mathcal{C}(\hat{\mathbf{K}}_t, \mathbf{O}_t)$$ feeds directly into the closed-loop prediction $$\hat{\mathbf{K}}_{t+1} = \mathcal{P}(\mathbf{K}_t, \mathbf{a}_t)$$ (while open-loop rollouts start from detached states so they train only $$\mathcal{P}$$, $$\mathcal{H}$$, and $$\mathcal{E}$$). A direct 0-step readout term on $$\mathbf{K}_t$$ could be added as an ablation with the use of $$\mathrm{sg}(\mathbf{e}_t)$$ so $$\mathcal{E}$$ remains shaped strictly by predictability. Since $$\mathcal{E}$$ is trained jointly with the world model through these predictive losses, it is free to drop observation details that are unpredictable or irrelevant, which is the main advantage of learned-target JEPAs over frozen-target ones. Fig. 7 illustrates the embedding loss on the closed-loop filter, though the same loss is also applied to open-loop rollouts.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/filter_loop_encode.png" url="https://andrewmasker.com/technical-media/kwm/website/filter_loop_encode.png" avoid_scaling=true zoomable=true title="KWM encode loss model" alt="Architecture diagram of the KWM filter loop with the encode model" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 7. The closed-loop filter model with the learned target encoder \(\mathcal{E}\) and prediction head \(\mathcal{H}\), illustrating how gradients reach \(\mathcal{C}\) through \(\mathcal{P}\) even though \(\mathcal{L}_{\mathrm{emb}}\) is not applied directly to \(\mathbf{K}\).
</div>

To prevent collapse of $$\mathcal{E}$$, RDMReg (Rectified Distribution-Matching Regularization) is used to force the embeddings to match a target distribution. The embeddings are made non-negative with a ReLU-like output layer, and their distribution across a batch is pushed toward a fixed Rectified Laplace distribution, which is simply a zero-mean Laplace distribution where any negative samples are replaced with zeros. About half of each coordinate's mass sits exactly at zero, so the embeddings are sparse, and the heavy exponential tail lets a few coordinates fire strongly when something important happens, like the pusher making contact with the T. The parameters of the target distribution are fixed, not learned, otherwise it could just shrink to a point at zero. Fig. 8 shows a short animation of a standard zero-mean Laplace distribution collapsing into a Rectified Laplace distribution.

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        {% include video.liquid path="https://andrewmasker.com/technical-media/kwm/website/rectified_laplace.mp4" poster="https://andrewmasker.com/technical-media/kwm/website/rectified_laplace.png" title="Rectified Laplace" class="img-fluid rounded z-depth-1" autoplay=true muted=true loop=true %}
    </div>
</div>
<div class="caption">
    Fig. 8. Animation of a standard zero-mean Laplace distribution collapsing into a Rectified Laplace distribution, piling the negative half of the probability mass into a point mass of \(\frac{1}{2}\delta(x)\) at zero while leaving the positive exponential tail unchanged.
</div>

Matching distributions in high dimensions directly is difficult, so RDMReg uses random one-dimensional projections. By the Cramér-Wold theorem, two distributions are the same if and only if all of their one-dimensional projections are the same. Each step, a fresh batch $$\mathbf{Y}$$ of $$B$$ samples matching the shape of the embedding batch $$\mathbf{E} = [\mathbf{e}_1, \dots, \mathbf{e}_B]^\top$$ is drawn from the target distribution. Both $$\mathbf{E}$$ and $$\mathbf{Y}$$ are projected onto $$S$$ random unit directions $$\mathbf{u}_s$$, and for each direction, both the projected embeddings $$\mathbf{E}\mathbf{u}_s$$ and projected targets $$\mathbf{Y}\mathbf{u}_s$$ are sorted across the batch. In one dimension, sorting gives the optimal matching, so the mean squared difference between the sorted values is the exact 1D squared 2-Wasserstein distance; averaging across random directions yields a Monte Carlo estimate of the sliced squared 2-Wasserstein loss:

$$
\mathcal{L}_{\mathrm{RDMReg}} = \frac{1}{BS} \sum_{s=1}^{S} \sum_{i=1}^{B} \left( \mathrm{sort}\left(\mathbf{E}\mathbf{u}_s\right)_i - \mathrm{sort}\left(\mathbf{Y}\mathbf{u}_s\right)_i \right)^2.
$$

Planning becomes cheaper too (Fig. 9): the full goal observation $$\mathbf{O}_\mathrm{g}$$ (all modalities: frozen DINOv2 visual patches and robot proprioception on Push-T) is encoded once into $$\mathbf{e}_\mathrm{g} = \mathcal{E}(\mathbf{O}_\mathrm{g})$$, and each imagined final state is scored with $$\lVert \mathcal{H}(\hat{\mathbf{K}}_{t+H}) - \mathbf{e}_\mathrm{g} \rVert_2$$, with no decoder $$\mathcal{D}$$ in the planning loop.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/planning_rollout_encode.png" url="https://andrewmasker.com/technical-media/kwm/website/planning_rollout_encode.png" avoid_scaling=true zoomable=true title="KWM planning with the encoder for collapse prevention" alt="Planning diagram of KWM with the encode model" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 9. Planning rollout using the learned target encoder \(\mathcal{E}\) (computed once per goal) and prediction head \(\mathcal{H}\), eliminating the observation decoder \(\mathcal{D}\) from the planning loop.
</div>

To keep the comparison against frozen-target grounding clean, the first `kwm_lp` experiments keep the filter and observation inputs identical, feeding the exact same multimodal $$\mathbf{O}_{t+1}$$ (frozen DINOv2 visual patches and robot proprioception) into $$\mathcal{E}$$. Bigger changes, like learning the visual encoder end-to-end from pixels or making $$\mathbf{K}$$ itself sparse, will come as separate experiments.

### Results

The first benchmark is fully observed Push-T, compared against the released DINO-WM checkpoint. Both models use the same frozen DINOv2 ViT-S/14 features, the same data, the same frameskip of 5, and the same CEM/MPC search budget of 300 candidates, 30 elites, and 30 iterations (9,000 imagined rollouts per plan). Planning is performed over a horizon of 5 model steps, each corresponding to 5 environment steps. Both methods are evaluated on 50 goals from the validation set that are reachable in 25 environment steps. An episode counts as a success when the joint 4D Euclidean position error across the pusher and the T is below 20 px (on the 512×512 board) and the T's orientation error is below 20° ($$\pi/9$$). On this task DINO-WM is already near its ceiling, so the main question here is whether KWM can match its planning accuracy with a much smaller state before moving on to partially observed Push-T, where persistent memory should actually matter. Results below are for `kwm_patch` ([see here](#frozen-target-grounding-multimodal-observation-decoding)), as `kwm_lp` ([see here](#learned-target-grounding-rdmreg-collapse-prevention)) has not yet been implemented.

Table 1 reports planning success under both open-loop execution (planning once from the initial state and executing the full 5 model-step sequence) and receding-horizon MPC (executing each 5 model-step plan over up to 4 planning cycles, or 100 environment steps total, if the goal is not yet reached). Both models run through the shared CEM/MPC planner: after each executed model-step, KWM runs a predict-correct update on its persistent belief, while DINO-WM updates its sliding 3-frame observation window (these DINO-WM results also match our reproduction using its original planner, which restarts each replan from the single latest frame).

<div class="caption table-caption">
    Table 1. Planning success on 50 fully observed Push-T goals under open-loop execution and receding-horizon MPC.
</div>
<div class="wm-table-wrap">
<table class="wm-table">
  <thead>
    <tr>
      <th rowspan="2" class="method">Method</th>
      <th colspan="2" class="group-start">Open-loop</th>
      <th colspan="2" class="group-start">MPC</th>
    </tr>
    <tr>
      <th class="group-start">Success (/50)</th>
      <th>Success rate</th>
      <th class="group-start">Success (/50)</th>
      <th>Success rate</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="method"><code>kwm_patch</code></td>
      <td class="group-start">42</td><td>84%</td>
      <td class="group-start">43</td><td>86%</td>
    </tr>
    <tr>
      <td class="method">DINO-WM</td>
      <td class="group-start">42</td><td>84%</td>
      <td class="group-start">44</td><td>88%</td>
    </tr>
  </tbody>
</table>
</div>

`kwm_patch` matches DINO-WM's open-loop success rate exactly (42/50, 84%) and lands within a single episode in MPC (43/50 vs. 44/50, 86% vs. 88%). That confirms that compressing the scene into an unordered set of 32 knowledge tokens preserves the spatial and contact information needed for accurate multi-step planning on Push-T. Because Push-T is fully observed here, both models already perform close to their MPC accuracy in open loop; occluded or partially observed variants will provide a much sharper test of the filter's persistent belief.

Where the compact belief pays off immediately is planning efficiency. Table 2 compares planning wall-clock time, state size, and trainable parameter count on a single consumer **NVIDIA RTX 3060** using the repository's default performance settings. On an Ampere GPU, these enable the following: `bfloat16` autocast (with TF32 for remaining `fp32` matmuls, while norms, softmax, losses, and CEM statistics stay in `fp32`); `torch.compile` (in `default` mode) on the transformer stacks; batched candidate rollouts (`rollout_batch_size=150` with vectorized cross-goal CEM batching); fused SDPA in `kwm_patch`; and block-sparse FlexAttention plus prefix KV caching and final-layer query trimming across DINO-WM's 3-frame history window.

<div class="caption table-caption">
    Table 2. Planning runtime, prediction state size, and trainable parameters on an NVIDIA RTX 3060 under default performance settings (9,000 imagined 5-step rollouts per plan).
</div>
<div class="wm-table-wrap">
<table class="wm-table">
  <thead>
    <tr>
      <th class="method">Method</th>
      <th class="group-start">s / plan</th>
      <th>ms / imagined rollout</th>
      <th>State tokens</th>
      <th>Trainable parameters</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="method"><code>kwm_patch</code></td>
      <td class="group-start">1.77</td><td>0.197</td><td>32</td><td>12.2M</td>
    </tr>
    <tr>
      <td class="method">DINO-WM</td>
      <td class="group-start">49.84</td><td>5.537</td><td>588</td><td>20.1M</td>
    </tr>
  </tbody>
</table>
</div>

Even with DINO-WM heavily optimized via `bfloat16`, `torch.compile`, block-sparse FlexAttention, prefix KV caching, and final-layer query trimming, `kwm_patch` plans **~28× faster** (1.77 s vs. 49.84 s per plan, or 0.197 ms vs. 5.537 ms per imagined 5 model-step rollout) with **~39% fewer trainable parameters** (12.2M vs. 20.1M). The speedup exceeds the ~18.4× reduction in state tokens (32 knowledge tokens vs. 588 patch tokens across DINO-WM's 3-frame history) because transformer self-attention scales quadratically with token count, and `kwm_patch` rolls only its 32 knowledge tokens through intermediate prediction steps, invoking the multimodal decoder $$\mathcal{D}$$ only once at the terminal horizon step $$\hat{\mathbf{K}}_{t+H}$$.

The Push-T environment runs at 10 Hz, so a 25-step plan spans 2.5 s of execution time. Bringing a full 9,000-rollout CEM plan down from nearly 50 s to 1.77 s on a mid-range consumer GPU means `kwm_patch` is already fast enough for real-time operation with pipelined replanning when executing the full 5 model-step plan per replan. Replanning after every single 0.5 s model-step should also come within reach with a smaller CEM budget, faster hardware, or the decoder-free `kwm_lp` head $$\mathcal{H}$$.

Fig. 10 shows four representative open-loop Push-T trajectories comparing DINO-WM and `kwm_patch` side-by-side against the target goal state. MPC trajectories are omitted here, as replanning does not change the outcome on any of these four examples.

<div class="pusht-grid">
  <div class="pusht-grid-corner"></div>
  <div class="pusht-grid-header">DINO-WM</div>
  <div class="pusht-grid-header"><code>kwm_patch</code></div>
  <div class="pusht-grid-header">Goal</div>

  <div class="pusht-grid-label">Goal 07</div>
  <div>{% include video.liquid path="assets/img/projects/personal/knowledge_world_model/dino_wm/goal07_open_loop.mp4" class="img-fluid rounded" autoplay=true loop=true muted=true %}</div>
  <div>{% include video.liquid path="assets/img/projects/personal/knowledge_world_model/kwm_patch/goal07_open_loop.mp4" class="img-fluid rounded" autoplay=true loop=true muted=true %}</div>
  <div>{% include figure.liquid path="assets/img/projects/personal/knowledge_world_model/kwm_patch/goal07_goal.png" alt="Push-T Goal 07 target state" class="img-fluid rounded" %}</div>

  <div class="pusht-grid-label">Goal 47</div>
  <div>{% include video.liquid path="assets/img/projects/personal/knowledge_world_model/dino_wm/goal47_open_loop.mp4" class="img-fluid rounded" autoplay=true loop=true muted=true %}</div>
  <div>{% include video.liquid path="assets/img/projects/personal/knowledge_world_model/kwm_patch/goal47_open_loop.mp4" class="img-fluid rounded" autoplay=true loop=true muted=true %}</div>
  <div>{% include figure.liquid path="assets/img/projects/personal/knowledge_world_model/kwm_patch/goal47_goal.png" alt="Push-T Goal 47 target state" class="img-fluid rounded" %}</div>

  <div class="pusht-grid-label">Goal 12</div>
  <div>{% include video.liquid path="assets/img/projects/personal/knowledge_world_model/dino_wm/goal12_open_loop.mp4" class="img-fluid rounded" autoplay=true loop=true muted=true %}</div>
  <div>{% include video.liquid path="assets/img/projects/personal/knowledge_world_model/kwm_patch/goal12_open_loop.mp4" class="img-fluid rounded" autoplay=true loop=true muted=true %}</div>
  <div>{% include figure.liquid path="assets/img/projects/personal/knowledge_world_model/kwm_patch/goal12_goal.png" alt="Push-T Goal 12 target state" class="img-fluid rounded" %}</div>

  <div class="pusht-grid-label">Goal 49</div>
  <div>{% include video.liquid path="assets/img/projects/personal/knowledge_world_model/dino_wm/goal49_open_loop.mp4" class="img-fluid rounded" autoplay=true loop=true muted=true %}</div>
  <div>{% include video.liquid path="assets/img/projects/personal/knowledge_world_model/kwm_patch/goal49_open_loop.mp4" class="img-fluid rounded" autoplay=true loop=true muted=true %}</div>
  <div>{% include figure.liquid path="assets/img/projects/personal/knowledge_world_model/kwm_patch/goal49_goal.png" alt="Push-T Goal 49 target state" class="img-fluid rounded" %}</div>
</div>
<div class="caption">
    Fig. 10. Open-loop Push-T planning trajectories for DINO-WM (left) and <code>kwm_patch</code> (middle) alongside the target goal state (right). The fixed light-green T on the board is a static landmark from the original Push-T environment; the actual goal is the pose of the grey T and blue pusher shown in the right column. The bottom-left <code>dist</code> readout shows the 7D state distance to the goal (including pusher velocity) and turns from red to green once the position and angle success threshold is met. From top to bottom: a goal where both succeed (Goal 07), only <code>kwm_patch</code> succeeds (Goal 47), only DINO-WM succeeds (Goal 12), and both fail (Goal 49).
</div>

Goal 47 highlights a DINO-WM failure next to a `kwm_patch` success: DINO-WM struggles to find a route around the T to push from below, while `kwm_patch` threads the narrow passage between the T and the edge of the board. This suggests stronger generalization from the more common, centered trajectories to trajectories occurring in the peripheral regions of the board.

Conversely, Goal 12 is an example where `kwm_patch` fails while DINO-WM succeeds. Interestingly, the pusher does attempt the right upward push at the end, but the world model appears to have misjudged the extent of the T or the size of the pusher, causing it to nudge the T sideways rather than upward.

In Goal 49, DINO-WM again struggles when it needs to operate near the outer regions of the board, while `kwm_patch` gets much closer to the goal state but runs out of time near the end.

Somewhat surprisingly, in none of the failure cases shown did MPC replanning rescue the episode, even for `kwm_patch` on Goal 49, which ended quite close to success. This points to a shared failure mode affecting both approaches once a trajectory lands in an unfavorable configuration. Likely contributors include the myopic, terminal-only feature-space MSE cost (which penalizes temporarily moving away from the goal image to reposition the pusher around the T), local minima in CEM, and committing to all 5 model-steps between replans; isolating the exact cause is left to future work.

#### Token Redundancy and Effective Latent Size

Diagnostic analysis of the trained `kwm_patch` model turns up a surprising finding: at any given timestep across held-out validation trajectories, the mean off-diagonal pairwise cosine similarity among the 32 knowledge tokens in $$\mathbf{K}_t$$ is approximately $$0.9999$$. In other words, the tokens do not specialize into distinct object or spatial slots; they stay nearly collinear throughout every episode.

Under unit-RMS normalization (RMSNorm, $$d_K = 256$$), every knowledge token $$\mathbf{k}_t^i \in \mathbf{K}_t$$ lies on a sphere of radius $$\lVert \mathbf{k}_t^i \rVert_2 = \sqrt{d_K} = 16$$, so $$\langle \mathbf{k}_t^i, \mathbf{k}_t^j \rangle = d_K \cos\theta$$. By the law of cosines, the pairwise $$L_2$$ distance between two tokens is

$$
\left\lVert \mathbf{k}_t^i - \mathbf{k}_t^j \right\rVert_2 = \sqrt{\left\lVert \mathbf{k}_t^i \right\rVert_2^2 + \left\lVert \mathbf{k}_t^j \right\rVert_2^2 - 2\left\langle \mathbf{k}_t^i, \mathbf{k}_t^j \right\rangle} = \sqrt{2 d_K \left(1 - \cos\theta\right)}.
$$

Plugging in $$d_K = 256$$ and the mean cosine similarity $$\cos\theta \approx 0.9999$$ yields an RMS pairwise $$L_2$$ distance of roughly $$0.226$$ (which, by Jensen's inequality, is also an upper bound on the mean $$L_2$$ distance between tokens). By contrast, with the corrector's per-dimension training noise $$\boldsymbol{\epsilon} \sim \mathcal{N}(\mathbf{0}, \sigma^2 \mathbf{I})$$ at $$\sigma = 0.05$$, the RMS $$L_2$$ norm of the noise added to each token during training is

$$
\sqrt{\mathbb{E}\left[\left\lVert \boldsymbol{\epsilon} \right\rVert_2^2\right]} = \sqrt{d_K}\,\sigma = 0.8
$$

(and two independently perturbed tokens differ by $$\sqrt{2} \times 0.8 \approx 1.13$$). Because any signal smaller than the training noise floor gets washed out during training, a validation-time separation of $$0.226 < 0.8$$ shows that `kwm_patch` is effectively compressing the entire Push-T state into the equivalent of a **single 256-dimensional vector** rather than 32 distinct tokens, while still matching DINO-WM's 588-token planning accuracy.

There are two competing (and potentially complementary) explanations:

1. **Task simplicity and latent compactness.** Fully observed Push-T has only ~7 true state degrees of freedom (pusher position/velocity and T-block pose), which easily fit inside one 256-dimensional vector. If the task simply does not saturate a single token, KWM may be able to run with an even smaller latent (e.g., $$n_K \in \{1, 2, 4\}$$) on low-dimensional tasks, pushing planning speed well past the current ~28× speedup.
2. **Permutation-equivariant attraction without intra-state diversity pressure.** Because $$\mathbf{K}_0$$ starts from i.i.d. random noise and both $$\mathcal{P}$$ and $$\mathcal{C}$$ are permutation-equivariant with no per-token repulsion or slot competition ($$\mathcal{L}_{\mathrm{var}}$$ enforces variance across the batch rather than across tokens within a single state), repeated attention updates can pull all tokens toward a shared attractor.

Distinguishing between these two explanations, and testing symmetry-breaking fixes if needed, is an immediate next step ([see Future Work below](#latent-compactness-token-specialization-and-planning)).

### Future Work

Several extensions build directly on the shared predict-correct filter and the Push-T findings above:

#### Learned-Target Grounding (`kwm_lp`) and Harder Benchmarks

The immediate next experiment is implementing and benchmarking `kwm_lp` ([described above](#learned-target-grounding-rdmreg-collapse-prevention)) directly against `kwm_patch` with the shared filter held fixed. Replacing the multimodal observation decoder $$\mathcal{D}$$ with the stateless target encoder $$\mathcal{E}$$ and lightweight head $$\mathcal{H}$$ should cut planning latency further and let the representation discard unpredictable background detail in cluttered or distraction-heavy scenes. In parallel, moving from fully observed Push-T to **partially observed / occluded** tasks (such as occluded Push-T) will directly test the persistent memory advantage of $$\mathbf{K}_t$$ over short observation-window models like DINO-WM.

#### Stochastic Transitions and Multi-World Planning

Right now, $$\mathbf{K}_t$$ is a single deterministic state. When dynamics are genuinely uncertain, such as borderline contact angles where a block could rotate either way or unseen objects behind an occluder, a deterministic predictor trained with an $$L_2$$ objective is forced to blur or average over distinct outcomes. A planned stochastic extension separates **continuous memory** ($$\mathbf{K}_t$$) from **discrete branching**: at each step, the predictor forms unordered sample slots $$\mathbf{Q}_{t+1}$$ from $$\hat{\mathbf{K}}_{t+1}$$ (via Slot Attention) and outputs prior categorical distributions $$\hat{\boldsymbol{\pi}}_{t+1}$$, while the corrector outputs matching posterior distributions $$\boldsymbol{\pi}_{t+1}$$ conditioned on $$\mathbf{O}_{t+1}$$. Discrete categorical sample tokens $$\mathbf{S}_{t+1}$$ are drawn from $$\boldsymbol{\pi}_{t+1}$$ in the real loop (or $$\hat{\boldsymbol{\pi}}_{t+1}$$ during imagination) and written into $$\hat{\mathbf{K}}_{t+1}$$ by a shared fold model $$\mathcal{F}$$ that never sees the observation. Pricing every bit via KL balancing between $$\boldsymbol{\pi}_{t+1}$$ and $$\hat{\boldsymbol{\pi}}_{t+1}$$ (as in Dreamer's RSSM) preserves the information bottleneck while enabling multi-world rollouts during planning, where each candidate action is scored across several coherent sampled futures rather than a single averaged trajectory.

#### A Dedicated World-Behavior State for Online System Identification

Currently, slow or episode-constant properties that govern *how the world behaves*, such as surface friction, object mass, joint damping, actuator gains, or camera calibration, have no dedicated home. Either they are baked into the network weights and fail whenever physics varies across episodes, or they must live inside $$\mathbf{K}_t$$, where nothing structurally stops the predictor $$\mathcal{P}$$ from drifting or overwriting them mid-rollout. A promising extension is to split the belief into the dynamic scene state $$\mathbf{K}_t$$ ("where things are right now") and a separate **world-behavior state** $$\mathbf{W}_t$$ ("how this environment behaves") that is read-only to the predictor $$\mathcal{P}$$ and updated only by the corrector $$\mathcal{C}$$ (or a dedicated slow inference module reading prediction residuals over real transitions). Structurally preventing $$\mathcal{P}$$ from mutating $$\mathbf{W}_t$$ guarantees that inferred physical parameters stay constant throughout imagined planning rollouts, while letting the corrector infer hidden dynamics online whenever observations diverge from predictions, which is analogous to dual state-and-parameter estimation in adaptive filtering. All of this could also be extended to a stochastic variant, allowing planning over many plausible environment dynamics (e.g., uncertain friction or mass).

#### Latent Compactness, Token Specialization, and Planning

Finally, two targeted follow-ups come straight out of the Push-T results:

- **Compactness vs. specialization:** Sweeping $$n_K$$ down toward 1–4 tokens on Push-T will test how compact the belief can get before planning accuracy degrades, while moving to multi-object scenes will clarify whether token specialization emerges automatically once a single vector saturates or whether explicit symmetry breaking is required (such as an intra-state token variance penalty within $$\mathbf{K}_t$$, competitive slot-style attention, or a learned initial state $$\mathbf{K}_0$$, though learned initial tokens could complicate dynamically adding tokens if the current set saturates).
- **MPC recovery and goal costs:** To understand why MPC did not rescue the failure cases in Fig. 10, I plan to compare per-chunk replanning against 5-chunk execution blocks and test replacing myopic terminal feature-space MSE with a learned distance-to-goal/value head that can guide the planner through temporary detours around obstacles.

### Time Notation

At a given time step we have three main variables: the observation $$\mathbf{O}_t$$ (the collection of all sensor observations across every available modality, such as vision and proprioception), the knowledge $$\mathbf{K}_t$$, and the action $$\mathbf{a}_t$$. The observation $$\mathbf{O}_t$$ precedes the knowledge $$\mathbf{K}_t$$, and the action $$\mathbf{a}_t$$ is taken after forming $$\mathbf{K}_t$$, as illustrated in Fig. 11. As such, $$\mathbf{O}_{t+1}$$ is the observation following action $$\mathbf{a}_t$$, and $$\mathbf{K}_{t+1}$$ is the knowledge updated with $$\mathbf{O}_{t+1}$$. This matches the usual reinforcement learning convention and the Push-T data, where the action stored with a frame is the one taken after seeing it (robotics filtering texts often index the action by the step it leads into instead; the events are the same, only the action labels shift by one).

<div class="row justify-content-sm-center">
    <div class="col-sm-9 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/time_notation.png" url="https://andrewmasker.com/technical-media/kwm/website/time_notation.png" avoid_scaling=true zoomable=true title="KWM time notation" alt="Timeline diagram showing observations O_t, knowledge states K_t, and actions a_t across time steps t-1, t, and t+1" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 11. Time notation diagram showing observations \(\mathbf{O}_t\), knowledge states \(\mathbf{K}_t\), and actions \(\mathbf{a}_t\) across consecutive time steps.
</div>

### Implementation

This project was implemented in <a href="https://pytorch.org/">PyTorch</a>, with <a href="https://hydra.cc/">Hydra</a> configs for models, data, planners, and evaluation suites. The predict-correct filter is shared code, with each grounding variant as a small package on top of it, so swapping how $$\mathbf{K}$$ is grounded does not touch anything else. DINO-WM was ported from its released code as a baseline (loading the released Push-T checkpoint), and both models plan through the same CEM/MPC planner and use the same frozen DINOv2 encoder computed on the fly (with DINO-WM's results also verified against its ported original planner), so differences in results come from the models and not the pipeline. The code is on <a href="https://github.com/AndrewMasker/K-WM">GitHub</a>.
