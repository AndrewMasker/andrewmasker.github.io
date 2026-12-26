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
  .setup-table {
    width: 100%;
  }
  .setup-table th, .setup-table td {
    text-align: left;
    vertical-align: top;
  }
  .setup-table td:first-child {
    font-weight: 600;
    white-space: nowrap;
  }
  .table-caption {
    margin-top: 1.5rem;
    margin-bottom: 0.5rem;
  }
  .wm-table-wrap {
    overflow-x: auto;
    margin-bottom: 1.5rem;
  }
  .pusht-teaser-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 0.4rem 0.75rem;
    align-items: center;
    margin-top: 1rem;
  }
  .pusht-teaser-grid figure {
    margin: 0;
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
    line-height: 1.25;
  }
  .pusht-grid-sub {
    display: block;
    font-size: 0.8rem;
    font-weight: 400;
    color: var(--global-text-color-light);
  }
  .pusht-grid-label {
    text-align: right;
    font-weight: 700;
    white-space: nowrap;
  }
  .pusht-grid figure {
    margin: 0;
  }
  .kwm-toc {
    display: flex;
    flex-wrap: wrap;
    gap: 0.35rem 0.65rem;
    align-items: center;
    font-size: 0.9rem;
    padding: 0.55rem 0.85rem;
    margin: 0 0 1.75rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.25rem;
    color: var(--global-text-color-light);
  }
  .kwm-toc-label {
    font-weight: 600;
    color: var(--global-text-color);
    margin-right: 0.15rem;
  }
  .kwm-toc a {
    white-space: nowrap;
  }
  @media (max-width: 576px) {
    .pusht-teaser-grid {
      gap: 0.3rem 0.4rem;
    }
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
<p><strong>What it is:</strong> An action-conditioned world model for robot planning that uses a Bayes/Kalman filter architecture to propagate a compact, persistent latent belief ("knowledge") set.</p>
<div class="pusht-teaser-grid">
  <div class="pusht-grid-header">DINO-WM<span class="pusht-grid-sub">49.8 s / plan</span></div>
  <div class="pusht-grid-header"><code>kwm_patch</code><span class="pusht-grid-sub">1.8 s / plan</span></div>
  <div class="pusht-grid-header">Goal<span class="pusht-grid-sub">target state</span></div>
  <div>{% include video.liquid path="assets/img/projects/personal/knowledge_world_model/dino_wm/goal07_open_loop.mp4" class="img-fluid rounded" autoplay=true loop=true muted=true %}</div>
  <div>{% include video.liquid path="assets/img/projects/personal/knowledge_world_model/kwm_patch/goal07_open_loop.mp4" class="img-fluid rounded" autoplay=true loop=true muted=true %}</div>
  <div>{% include figure.liquid path="assets/img/projects/personal/knowledge_world_model/kwm_patch/goal07_goal.png" alt="Push-T Goal 07 target state" class="img-fluid rounded" %}</div>
</div>
<div class="caption">
    Open-loop Push-T comparison between DINO-WM (left), <code>kwm_patch</code> (middle), and the target goal state (right). Both reach the goal while <code>kwm_patch</code> plans ~28× faster on an RTX 3060.
</div>
<p><strong>What I did:</strong> I designed the method, composed of a prediction model and a correction model that work together to roll forward a set of knowledge tokens for planning. I built it in PyTorch, taking frozen DINOv2 visual features and robot proprioception as observations. I also ported DINO-WM from its released code as a baseline and evaluated both models with a shared cross-entropy method (CEM) and model-predictive control (MPC) planner under identical search settings on Push-T. Trained on a single NVIDIA RTX 3060, <code>kwm_patch</code> performs on par with DINO-WM on fully observed Push-T. With 32 state tokens instead of 588, it reaches 84% open-loop and 86% MPC success, against 84% and 88% for DINO-WM. At the same time, it plans ~28× faster (1.77 s vs. 49.84 s per plan). In the same single-seed evaluation, a single-token ablation (<code>n_K = 1</code>) scores the same as DINO-WM at 84% and 88% while planning ~50× faster (0.99 s per plan). Next, I am testing a learned-target grounding loss (<code>kwm_lp</code>) and occluded Push-T, where persistent memory should matter most.</p>
<p><strong>Links:</strong> <a href="https://github.com/AndrewMasker/K-WM">Code (GitHub)</a></p>
</div>

Note: This project is still in progress. The first half of this page covers the implemented model (`kwm_patch`) and current Push-T results; the planned learned-target variant (`kwm_lp`) and follow-up experiments are separated under [Future Work](#future-work).

<nav class="kwm-toc" aria-label="Page sections">
  <span class="kwm-toc-label">Jump to:</span>
  <a href="#introduction">Introduction</a> ·
  <a href="#knowledge-world-model-kwm">Method</a> ·
  <a href="#results">Results</a> ·
  <a href="#token-redundancy-and-effective-latent-size">Token Redundancy</a> ·
  <a href="#learned-target-grounding-rdmreg-collapse-prevention">Planned: <code>kwm_lp</code></a> ·
  <a href="#future-work">Future Work</a> ·
  <a href="#model-and-training-setup">Setup &amp; Implementation</a>
</nav>

### Introduction

Learned policies—including vision-language-action (VLA) models—are well suited to reactive, closed-loop skills, but they do not expose an explicit internal state or forward dynamics model that can be searched at test time. When an agent faces a novel spatial arrangement, an unfamiliar constraint, or a multi-step goal, being able to roll candidate action sequences forward and compare their consequences before acting provides a direct path to generalization. World models make this explicit by pairing a state representation with an action-conditioned transition model so standard planning methods can optimize over imagined futures.

Modern world models largely split along two axes. Generative pixel- and video-space models predict future observations directly: because training targets are raw observations, representation collapse is avoided and predictions are directly inspectable, but capacity and planning compute are spent modeling task-irrelevant detail across high-dimensional frames. Latent world models—such as Joint Embedding Predictive Architectures (<a href="https://openreview.net/forum?id=BZ5a1r-kVsf">JEPA</a>)—instead predict in a learned or pretrained feature space, which keeps rollouts cheaper at the cost of needing an explicit mechanism to prevent representation collapse. For example, <a href="https://arxiv.org/abs/2411.04983">DINO-WM</a> sidesteps collapse with a frozen DINOv2 encoder and predicts future patch features from a short sliding window of past frames, planning well on Push-T; however, its state is just a 3-frame observation window (3 × 196 = 588 patch tokens), leaving no persistent memory beyond that window and imposing heavy per-step attention cost during search.

**Knowledge World Model (KWM)** aims to combine compact latent prediction with a persistent belief state updated through a learned predict-correct filter, similar to a Bayes or Kalman filter. Unlike recurrent state-space models such as Dreamer's RSSM—which compress history through a GRU paired with a pixel-reconstruction VAE—KWM represents the belief as an unordered set of normalized transformer tokens updated by a zero-initialized residual correction (innovation) from a cross-attention perception readout, and grounds that belief with swappable JEPA objectives rather than pixel reconstruction.

### Knowledge World Model (KWM)

There are two main ideas that make KWM distinct from sliding-window JEPA world models. First, the model maintains a persistent state $$\mathbf{K}_t$$ that holds the current belief about the world (robot pose, object poses/velocities, and what the agent should currently observe), enabling short-term memory and object permanence beyond a short frame window. Second, the model is structured as a Predict-Correct loop: a predictor rolls $$\mathbf{K}_t$$ forward from actions alone during imagination and planning, while a corrector updates the prediction incrementally as new observations arrive.

Note: see [Time Notation](#time-notation) for the indexing convention across observations, beliefs, and actions.

#### The Predict-Correct Loop

Following a filter structure, KWM is composed of two core models: the predictor $$\mathcal{P}$$ and the corrector $$\mathcal{C}$$. The predictor predicts the next knowledge state from the current knowledge state and a candidate action with

$$
\hat{\mathbf{K}}_{t+1} = \mathcal{P}\left(\mathbf{K}_t , \mathbf{a}_t\right).
$$

The corrector updates the predicted knowledge state with the observation $$\mathbf{O}_{t+1}$$, which represents all sensor observations available at step $$t+1$$ across any modality (vision, proprioception, tactile, etc.; frozen DINOv2 visual patches and robot proprioception on Push-T). Mathematically, the correct step is

$$
\mathbf{K}_{t+1} = \mathcal{C}\left(\hat{\mathbf{K}}_{t+1} , \mathbf{O}_{t+1}\right).
$$

Fig. 1 shows one step of the filter loop, though there is no hard constraint on alternating one prediction with one correction: during imagined rollouts or missing observations, the predictor can be applied repeatedly without corrections.

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/filter_loop.png" url="https://andrewmasker.com/technical-media/kwm/website/filter_loop.png" avoid_scaling=true zoomable=true title="KWM predict-correct loop" alt="Diagram of one KWM predict-correct filter step showing predictor P and corrector C" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 1. One step of the KWM filter. The predictor imagines the next knowledge state from the current one and an action, then the corrector fixes that prediction using the observation that actually followed. (Click any diagram on this page to zoom.)
</div>

Action sequences are planned with open-loop rollouts of the predictor (Fig. 2), and closed-loop control runs in an MPC loop using the corrector to update the knowledge state after each executed step.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/planning_rollout.png" url="https://andrewmasker.com/technical-media/kwm/website/planning_rollout.png" avoid_scaling=true zoomable=true title="KWM planning rollout" alt="Diagram of open-loop planning rollout applying predictor P repeatedly for H steps to compute goal cost" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 2. Planning with KWM. Starting from the current knowledge state, the predictor is applied to its own output once per candidate action, with no observations, and the final imagined state is scored against the goal.
</div>

Crucially, the predictor never sees an observation. Everything it needs to imagine the future has to already live in $$\mathbf{K}_t$$, otherwise it cannot predict what happens next.

#### The Knowledge State

The knowledge state $$\mathbf{K}_t$$ is an unordered set of $$n_K$$ continuous tokens,

$$
\mathbf{K}_t = \left\{\mathbf{k}_t^{1}, \dots, \mathbf{k}_t^{n_K}\right\}, \qquad \mathbf{k}_t^{i} \in \mathbb{R}^{d_K}.
$$

Being a set means the index of a token carries no meaning on its own; its content says what it holds, which in principle allows changing the number of knowledge tokens at inference time without retraining. Both the predictor and corrector are built from attention without positional embeddings on $$\mathbf{K}$$, so they are permutation-equivariant over $$\mathbf{K}$$. Each token still keeps its identity across steps because both models update every token in place: token $$i$$ of $$\hat{\mathbf{K}}_{t+1}$$ corresponds directly to token $$i$$ of $$\mathbf{K}_{t+1}$$, so comparing prediction and correction requires no bipartite matching.

After every update, each token passes through an idempotent, parameter-free normalization (RMSNorm by default), which keeps repeated predictor rollouts on a fixed manifold and measures distances between states on a consistent scale.

To start an episode, $$\mathbf{K}_0$$ is initialized as random Gaussian noise (projected onto the normalized manifold) and refined by applying the corrector iteratively (`init_belief_steps = 3` by default) to the first observation $$\mathbf{O}_0$$. Starting from random noise breaks symmetry without tying tokens to fixed indices, though as shown in [Token Redundancy and Effective Latent Size](#token-redundancy-and-effective-latent-size) below, our current Push-T model does not exhibit token specialization—whether due to Push-T's low intrinsic dimensionality or permutation-equivariant attraction remains to be isolated.

#### Prediction Model

The predictor rolls the knowledge state forward given a candidate action chunk, with no observation (Fig. 3). The action chunk is projected into $$n_A$$ action tokens with learned role embeddings, concatenated with the knowledge tokens along the set dimension, and passed through a pre-norm self-attention transformer. The $$n_K$$ knowledge rows of the output pass through a zero-initialized linear layer to form the residual update $$\mathbf{\Delta}^\mathcal{P}_{t+1} = \mathcal{P}_{\Delta}\left(\mathbf{K}_t, \mathbf{a}_t\right)$$, which is added to $$\mathbf{K}_t$$ and normalized:

$$
\hat{\mathbf{K}}_{t+1} = \mathrm{norm}\left(\mathbf{K}_t + \mathcal{P}_{\Delta}\left(\mathbf{K}_t, \mathbf{a}_t\right)\right).
$$

Because the output projection starts at exact zero and the normalization is idempotent, the predictor initializes as the exact identity: "nothing changes" is the default, and the model learns action effects as residuals from there.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/predict_step.png" url="https://andrewmasker.com/technical-media/kwm/website/predict_step.png" avoid_scaling=true zoomable=true title="KWM prediction model" alt="Architecture diagram of the KWM prediction model P" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 3. The prediction model. The action vector \(\mathbf{a}_t\) is projected to \(n_A\) action tokens and summed with learned role embeddings \(\mathbf{E}^{\mathrm{act}}\). The action tokens and knowledge tokens \(\mathbf{K}_t\) are processed by a self-attention transformer, and the \(n_K\) knowledge rows pass through a zero-initialized linear layer to form the residual update \(\mathbf{\Delta}^\mathcal{P}_{t+1}\). Adding this residual to \(\mathbf{K}_t\) and normalizing yields the predicted knowledge state \(\hat{\mathbf{K}}_{t+1}\).
</div>

#### Correction Model

The corrector takes the predicted state for the action actually executed and corrects it using the observation that followed. Rather than rebuilding the state from scratch, it outputs a residual correction $$\mathbf{\Delta}^\mathcal{C}_{t+1}=\mathcal{C}_{\Delta}\left(\hat{\mathbf{K}}_{t+1}, \mathbf{O}_{t+1}\right)$$ added to the prediction:

$$
\mathbf{K}_{t+1} = \mathrm{norm}\left(\hat{\mathbf{K}}_{t+1} + \mathcal{C}_{\Delta}\left(\hat{\mathbf{K}}_{t+1}, \mathbf{O}_{t+1}\right)\right).
$$

This plays the same role as the innovation in a Kalman filter: when the predictor is right, the correction should be zero, and the size of $$\mathbf{\Delta}^\mathcal{C}_{t+1}$$ measures how surprised the model was.

Inside the corrector, a perception readout $$\mathcal{R}$$ distills the observation before the heavier transformer layers. It embeds each modality in $$\mathbf{O}_{t+1}$$ (frozen DINOv2 visual patches with 2D sin-cos position codes, plus robot proprioception tokens on Push-T) into a shared observation token space. Predicted knowledge tokens $$\hat{\mathbf{K}}_{t+1}$$, alongside $$n_{\mathrm{glob}}$$ learned global queries $$\mathbf{Q}^{\mathrm{glob}}$$, query the embedded observation tokens through a single cross-attention layer—letting each knowledge token "look" for information relevant to itself while global queries pick up anything no knowledge token asked for. Each knowledge token is concatenated along the feature dimension ($$\|$$ in Fig. 4) with its perception readout $$\mathbf{Z}_{t+1}^{\mathrm{obs}}$$ and projected from $$2d_K$$ back to $$d_K$$, while the global readouts $$\mathbf{Z}_{t+1}^{\mathrm{glob}}$$ receive learned role embeddings $$\mathbf{E}^{\mathrm{glob}}$$. The combined tokens pass through a self-attention transformer, and a zero-initialized linear head outputs $$\mathbf{\Delta}^\mathcal{C}_{t+1}$$ for the $$n_K$$ knowledge rows.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/correct_step.png" url="https://andrewmasker.com/technical-media/kwm/website/correct_step.png" avoid_scaling=true zoomable=true title="KWM correction model" alt="Architecture diagram of the KWM correction model C including perception readout R, feature concatenation, transformer, and residual normalization" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 4. The correction model. The perception readout \(\mathcal{R}\) reads the observation using the predicted knowledge tokens and learned global queries \(\mathbf{Q}^{\mathrm{glob}}\), concatenates (\(\|\)) each knowledge token with its readout \(\mathbf{Z}_{t+1}^{\mathrm{obs}}\), adds role embeddings \(\mathbf{E}^{\mathrm{glob}}\) to \(\mathbf{Z}_{t+1}^{\mathrm{glob}}\), mixes all tokens in a transformer, and writes a zero-initialized residual correction onto the prediction.
</div>

One subtle issue with penalizing a continuous residual using an $$L_2$$ distance is that, in a noiseless continuous space, $$L_2$$ distance has no intrinsic correlation with the amount of information between two vectors: neural networks can amplify arbitrarily small perturbations, smuggling large amounts of information in tiny $$L_2$$ steps while paying almost zero representation loss. To price information directly, Gaussian noise is added to the corrected state during training ($$\sigma_C = 0.05$$ per dimension by default, alongside a smaller $$\sigma_P = 0.02$$ on the predictor for rollout robustness). Adding fixed-scale Gaussian noise washes out signal below the noise floor, so conveying more information requires larger moves in $$L_2$$. Crucially, noise is added *after* normalization (and the noisy state is renormalized before flowing onward), preventing the corrector from inflating $$\mathbf{\Delta}^\mathcal{C}_{t+1}$$ radially along $$\hat{\mathbf{K}}_{t+1}$$ to shrink the effective noise scale. With fixed noise, the squared correction residual acts like a Gaussian KL divergence, bounding how many bits a single step can inject.

#### Training the Filter

Because there is no ground-truth knowledge state, the predictor is trained to anticipate whatever the corrector produces. The distance between the two is the mean squared difference between paired tokens,

$$
d\left(\hat{\mathbf{K}}, \mathbf{K}\right) = \frac{1}{n_K\, d_K} \sum_{i=1}^{n_K} \left\lVert \hat{\mathbf{k}}^{i} - \mathbf{k}^{i} \right\rVert_2^2,
$$

computed twice against the noiseless corrected mean $$\mathbf{K}_{t+1}^{\mathrm{mean}} = \mathrm{norm}(\hat{\mathbf{K}}_{t+1} + \mathbf{\Delta}^\mathcal{C}_{t+1})$$ with stop-gradients $$\mathrm{sg}(\cdot)$$ on opposite sides and asymmetric weights ($$\mathcal{L}_{\mathrm{dyn}}$$ weighted 5× higher than $$\mathcal{L}_{\mathrm{rep}}$$ by default, analogous to Dreamer's KL balancing):

$$
\mathcal{L}_{\mathrm{dyn}} = \max\left(\tau,\; d\left(\hat{\mathbf{K}}_{t+1}, \mathrm{sg}\left(\mathbf{K}_{t+1}^{\mathrm{mean}}\right)\right)\right), \qquad
\mathcal{L}_{\mathrm{rep}} = \max\left(\tau,\; d\left(\mathrm{sg}\left(\hat{\mathbf{K}}_{t+1}\right), \mathrm{norm}\left(\mathrm{sg}\left(\hat{\mathbf{K}}_{t+1}\right) + \mathbf{\Delta}^\mathcal{C}_{t+1}\right)\right)\right).
$$

Detaching $$\hat{\mathbf{K}}_{t+1}$$ inside the corrector's residual skip in $$\mathcal{L}_{\mathrm{rep}}$$ keeps the exact same distance value while preventing the skip connection from sending an opposing gradient back into the predictor. The dynamics loss $$\mathcal{L}_{\mathrm{dyn}}$$ trains the predictor to anticipate the corrector, while the lighter representation loss $$\mathcal{L}_{\mathrm{rep}}$$ keeps corrections small so $$\mathcal{C}$$ writes in only what $$\mathcal{P}$$ could not predict. The per-step free-distance floor $$\tau$$ keeps $$\mathcal{L}_{\mathrm{rep}}$$ from driving corrections all the way to zero.

Training runs on short episode windows (`window_len = 11` model steps). First, a closed-loop pass steps through the window with executed actions and real observations to compute $$\mathcal{L}_{\mathrm{dyn}}$$ and $$\mathcal{L}_{\mathrm{rep}}$$. Next, from detached states along that trajectory, the predictor rolls out open-loop for $$W = 5$$ steps with no corrections to produce multi-step imagined states $$\hat{\mathbf{K}}_{t+k}$$ ($$k \in \{1 \dots W\}$$), and a latent overshooting loss $$\mathcal{L}_{\mathrm{match}}$$ matches them against the corresponding noiseless closed-loop means. Using noiseless means in the distance losses while propagating noised states forward gives the information-bottleneck benefit without biasing distance gradients. A batch-level variance floor $$\mathcal{L}_{\mathrm{var}}$$ on $$\mathbf{K}$$ and $$\mathbf{Z}^{\mathrm{obs}}$$ acts as a gentle diversity backstop.

#### Preventing Collapse: Frozen-Target Grounding (`kwm_patch`)

None of the filter losses tie $$\mathbf{K}$$ to real observations on their own: without observation grounding, the perception readout can map every observation to a constant and let $$\mathcal{P}$$ and $$\mathcal{C}$$ trivially agree. KWM separates the shared predict-correct filter from its observation-grounding objective so different JEPA grounding strategies can be compared with the filter held fixed.

The implemented model (`kwm_patch`) grounds $$\mathbf{K}$$ by decoding fixed targets for every modality in $$\mathbf{O}_t$$, placing it in the same frozen-target JEPA family as DINO-WM. Mirroring how $$\mathcal{R}$$ reads every modality of $$\mathbf{O}_t$$, a multimodal observation decoder $$\mathcal{D}$$ maps any knowledge state $$\mathbf{K}$$ to predicted observation components $$\hat{\mathbf{O}} = \mathcal{D}(\mathbf{K})$$: on Push-T, a visual patch head $$\mathcal{D}_{\mathrm{vis}}$$ predicts frozen DINOv2 patch features $$\hat{\mathbf{O}}^{\mathrm{vis}}$$ and a proprioception head $$\mathcal{D}_{\mathrm{prop}}$$ predicts robot proprioception $$\hat{\mathbf{O}}^{\mathrm{prop}}$$ (position and velocity). Because DINOv2 is frozen and proprioception comes directly from sensors, the targets cannot move and a collapsed $$\mathbf{K}$$ fails to predict them (Fig. 5).

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/filter_loop_decode.png" url="https://andrewmasker.com/technical-media/kwm/website/filter_loop_decode.png" avoid_scaling=true zoomable=true title="KWM decode model" alt="Architecture diagram of the KWM filter loop with the decode model" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 5. The closed-loop filter model with the multimodal decoder \(\mathcal{D}\) for collapse prevention (<code>kwm_patch</code>).
</div>

For vision, $$\mathcal{D}_{\mathrm{vis}}$$ forms one query per patch from fixed 2D position embeddings and cross-attends into $$\mathbf{K}$$ through a 2-layer transformer (with no self-attention between patch queries, so each patch decodes independently) before projecting to DINOv2's 384-dim feature width. During training, a random subset of $$M = 64$$ patches (of 196) is decoded per state:

$$
\mathcal{L}_{\mathrm{rec,vis}} = \frac{1}{M\, d_{\mathrm{vis}}} \sum_{j \in \mathcal{M}} \left\lVert \mathcal{D}_{\mathrm{vis}}\left(\mathbf{K}_t, j\right) - \mathrm{LN}\left(\mathbf{O}_t^{\mathrm{vis},\, j}\right) \right\rVert_2^2,
$$

where $$\mathrm{LN}$$ is a parameter-free per-token LayerNorm so initial MSE starts near 1. For proprioception, $$\mathcal{D}_{\mathrm{prop}}$$ uses a learned content query that cross-attends into $$\mathbf{K}_t$$ with MSE loss $$\mathcal{L}_{\mathrm{rec,prop}} = \frac{1}{d_{\mathrm{prop}}} \lVert \mathcal{D}_{\mathrm{prop}}(\mathbf{K}_t) - \mathbf{O}_t^{\mathrm{prop}} \rVert_2^2$$. Together, these form $$\mathcal{L}_{\mathrm{rec}}$$, evaluated on both closed-loop states $$\mathbf{K}_t$$ and open-loop rollouts $$\hat{\mathbf{K}}_{t+k}$$.

During planning (Fig. 6), only the terminal imagined state $$\hat{\mathbf{K}}_{t+H}$$ is decoded by $$\mathcal{D}$$ (scoring all 196 patches plus proprioception at weight $$\alpha = 1.0$$) and compared against the goal observation $$\mathbf{O}_\mathrm{g}$$—matching DINO-WM's goal cost for a clean like-to-like comparison.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/planning_rollout_decode.png" url="https://andrewmasker.com/technical-media/kwm/website/planning_rollout_decode.png" avoid_scaling=true zoomable=true title="KWM planning rollout decode" alt="Planning diagram of KWM with the decode model" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 6. Planning rollout in <code>kwm_patch</code>: only the terminal imagined state \(\hat{\mathbf{K}}_{t+H}\) is passed through the multimodal decoder \(\mathcal{D}\) to score distance to the goal observation \(\mathbf{O}_\mathrm{g}\).
</div>

The main trade-off of this design is that the visual targets are a fixed spatial grid of pretrained features, so $$\mathbf{K}$$ must retain enough information to predict every patch, including task-irrelevant clutter and detail that is inherently unpredictable. That is the main motivation for the planned learned-target variant (`kwm_lp`) under [Future Work](#future-work), whose targets should be able to leave that content out. The same change makes planning cheaper: `kwm_patch` must decode the terminal state of every candidate plan back into all 196 patches to score it, while `kwm_lp` would only compare one predicted embedding with the goal embedding.

### Results

The first benchmark is fully observed Push-T, compared against DINO-WM's released checkpoint. Both models use the exact same frozen DINOv2 ViT-S/14 features, the same dataset (`pusht_noise`), the same frameskip of 5, and the same CEM/MPC search budget of 300 candidates, 30 elites, and 30 iterations (9,000 imagined 5-step rollouts per plan). Both are evaluated on the same 50 validation goals reachable in 25 environment steps (5 model steps). An episode succeeds when the joint 4D Euclidean position error across the pusher and T-block is below 20 px (on the 512×512 board) and the T-block orientation error is below 20° ($$\pi/9$$). Because DINO-WM is already near its ceiling on fully observed Push-T, the goal of this parity check is to verify whether KWM matches its planning accuracy with a much smaller state before moving to occluded scenes where persistent memory should separate the two.

Table 1 compares the default 32-token `kwm_patch` model, a single-token ablation ($$n_K = 1$$, motivated by the [token redundancy analysis below](#token-redundancy-and-effective-latent-size)), and DINO-WM's released checkpoint (`model_latest.pth`). Each trained `kwm_patch` run is evaluated at the checkpoint with the lowest offline validation loss (`best.pt`); planning success plays no part in choosing it. Two protocols are reported: open-loop planning executes one plan of 5 model steps (25 environment steps) from the start state, while receding-horizon MPC runs up to 4 planning cycles, counting the first plan, for at most 100 environment steps. All models use the same CEM/MPC planner: after each executed model step, KWM updates its persistent belief with a predict-correct step, while DINO-WM updates its sliding 3-frame window. These DINO-WM scores also match a reproduction using its original planner.

<div class="caption table-caption">
    Table 1. Planning success on 50 fully observed Push-T validation goals (single training seed) under open-loop execution and receding-horizon MPC. Trained <code>kwm_patch</code> models use the lowest-validation-loss checkpoint (<code>best.pt</code>); DINO-WM uses its released checkpoint.
</div>
<div class="wm-table-wrap">
<table class="wm-table">
  <thead>
    <tr>
      <th rowspan="2" class="method">Method</th>
      <th colspan="2" class="group-start">Open-loop</th>
      <th colspan="2" class="group-start">MPC (≤ 4 plans)</th>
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
      <td class="method"><code>kwm_patch</code> (\(n_K = 32\))</td>
      <td class="group-start">42</td><td>84%</td>
      <td class="group-start">43</td><td>86%</td>
    </tr>
    <tr>
      <td class="method"><code>kwm_patch</code> (\(n_K = 1\))</td>
      <td class="group-start">42</td><td>84%</td>
      <td class="group-start">44</td><td>88%</td>
    </tr>
    <tr>
      <td class="method">DINO-WM</td>
      <td class="group-start">42</td><td>84%</td>
      <td class="group-start">44</td><td>88%</td>
    </tr>
  </tbody>
</table>
</div>

In open-loop planning, all three models solve 42/50 goals (84%). In MPC, the 32-token model solves 43/50 (86%), while the single-token ablation and DINO-WM both solve 44/50 (88%). The three models therefore perform the same on this single-seed evaluation to within one episode. A 50-goal sample is too small to resolve a gap that size: at 88% success, one standard error is about ±4.6%, or roughly 2.3 episodes. Future work will repeat the comparison over more seeds and add continuous state-error breakdowns. The single-token result also suggests that one 256-dimensional token is enough to hold the spatial and contact information needed for Push-T planning. This indicates that KWM may provide an avenue for compact-state world modeling on more complex tasks, which remains to be tested.

Where the compact belief pays off immediately is planning efficiency. Table 2 compares planning runtime, state size, and trainable parameter count on a single consumer **NVIDIA RTX 3060** using the repository's default performance settings. Both models run with `bfloat16` autocast, `torch.compile`, batched candidate rollouts (`rollout_batch_size=150`), and vectorized cross-goal CEM batching; `kwm_patch` uses fused SDPA, while DINO-WM adds block-sparse FlexAttention, prefix KV caching, and final-layer query trimming over its 3-frame history window.

<div class="caption table-caption">
    Table 2. Planning runtime, prediction state size, and trainable parameters on a single NVIDIA RTX 3060 under default performance settings (9,000 imagined 5-step rollouts per plan).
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
      <td class="method"><code>kwm_patch</code> (\(n_K = 32\))</td>
      <td class="group-start">1.77</td><td>0.197</td><td>32</td><td>12.2M</td>
    </tr>
    <tr>
      <td class="method"><code>kwm_patch</code> (\(n_K = 1\))</td>
      <td class="group-start">0.99</td><td>0.110</td><td>1</td><td>12.2M</td>
    </tr>
    <tr>
      <td class="method">DINO-WM</td>
      <td class="group-start">49.84</td><td>5.537</td><td>588</td><td>20.1M</td>
    </tr>
  </tbody>
</table>
</div>

Even with DINO-WM heavily optimized, default `kwm_patch` ($$n_K = 32$$) plans **~28× faster** (1.77 s vs. 49.84 s per plan) with **~39% fewer trainable parameters** (12.2M vs. 20.1M). Two design differences contribute to the speedup:

- **Fewer tokens.** `kwm_patch` rolls forward 32 knowledge tokens, while DINO-WM's 3-frame window holds 588 patch tokens, ~18.4× as many. Because per-token projections and MLPs scale linearly with token count while self-attention scales quadratically, cutting the sequence length by ~18.4× provides a considerable speedup.
- **Narrower tokens.** Knowledge tokens are 256-dimensional with a 1,024-wide MLP. DINO-WM's tokens are 404-dimensional (384 visual features plus proprioception and action embeddings), with 1,024-wide attention and a 2,048-wide MLP. Both predictors have 6 layers, so each DINO-WM token takes roughly 4× as many operations per layer, before counting attention between tokens.

As the planning cost is only computed at the terminal state, full observation features are only required at the final time step. DINO-WM is forced to predict a full grid of 196 patch tokens at every imagined step, because those observation features are its state. In contrast, `kwm_patch` rolls out its compact belief and runs $$\mathcal{D}$$ once per rollout, on the terminal state $$\hat{\mathbf{K}}_{t+H}$$, to score it against the goal.

Dropping to $$n_K = 1$$ brings planning time down to **0.99 s per plan**, **~50× faster** than DINO-WM and **~1.8× faster** than $$n_K = 32$$. The parameter count stays at 12.2M because no weights are tied to the number of knowledge tokens. The gain from 32 tokens to 1 is sublinear because the decoder becomes the bottleneck: $$\mathcal{D}$$ still queries all 196 visual patches along with proprioception, accounting for roughly 80% of the remaining model operations, while the 6-layer predictor processes the single knowledge token alongside its $$n_A = 2$$ action tokens. The decoder-free `kwm_lp` would remove the fixed decoding cost.

Because Push-T runs at 10 Hz, a 25-step plan takes 2.5 s to execute. Cutting a 9,000-rollout CEM plan from nearly 50 s down to 1.77 s or 0.99 s on a mid-range GPU makes real-time pipelined replanning feasible when executing 5 model steps per replan. Replanning after every 0.5 s model step should also be reachable with a smaller CEM budget, faster hardware, or `kwm_lp`.

Fig. 7 shows four representative open-loop Push-T trajectories comparing DINO-WM and default `kwm_patch` ($$n_K = 32$$) side by side against the target goal state. MPC trajectories are omitted here because replanning does not change the outcome on any of these four examples.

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
    Fig. 7. Open-loop Push-T planning trajectories for DINO-WM (left) and <code>kwm_patch</code> (middle) alongside the target goal state (right). The fixed light-green T on the board is a static landmark from the original Push-T environment; the actual goal is the pose of the grey T and blue pusher shown in the right column. The bottom-left <code>dist</code> readout shows the 7D state distance to the goal (including pusher velocity) and turns from red to green once the position and angle success threshold is met. From top to bottom: a goal where both succeed (Goal 07), only <code>kwm_patch</code> succeeds (Goal 47), only DINO-WM succeeds (Goal 12), and both fail (Goal 49).
</div>

Goal 47 highlights a DINO-WM failure next to a `kwm_patch` success: DINO-WM struggles to route around the T to push from below, while `kwm_patch` threads the narrow passage between the T and the edge of the board, suggesting stronger generalization to peripheral board regions. Conversely, on Goal 12, `kwm_patch` attempts the right upward push at the end but appears to misjudge the exact contact extent of the T or pusher, nudging the T sideways rather than upward. On Goal 49, DINO-WM again struggles near the edge of the board while `kwm_patch` gets close to the goal before running out of steps.

Notably, in none of the failure cases shown did MPC replanning rescue the episode—even for `kwm_patch` on Goal 49, which ended close to success. This points to a shared planning failure mode once a trajectory lands in an unfavorable configuration: likely contributors include the myopic, terminal-only feature-space MSE cost (which penalizes temporarily moving away from the goal image to reposition the pusher around the T), local minima in CEM, and committing to all 5 model steps between replans.

#### Token Redundancy and Effective Latent Size

Diagnostic analysis of the trained `kwm_patch` model turns up a surprising finding: at any given timestep across held-out validation trajectories, the mean off-diagonal pairwise cosine similarity among the 32 knowledge tokens in $$\mathbf{K}_t$$ is approximately $$0.9999$$. In other words, the tokens do not specialize into distinct object or spatial slots; they stay nearly collinear throughout every episode.

Under unit-RMS normalization (RMSNorm, $$d_K = 256$$), every knowledge token $$\mathbf{k}_t^i \in \mathbf{K}_t$$ lies on a sphere of radius $$\lVert \mathbf{k}_t^i \rVert_2 = \sqrt{d_K} = 16$$, so $$\langle \mathbf{k}_t^i, \mathbf{k}_t^j \rangle = d_K \cos\theta$$. By the law of cosines, the pairwise $$L_2$$ distance between two tokens is

$$
\left\lVert \mathbf{k}_t^i - \mathbf{k}_t^j \right\rVert_2 = \sqrt{\left\lVert \mathbf{k}_t^i \right\rVert_2^2 + \left\lVert \mathbf{k}_t^j \right\rVert_2^2 - 2\left\langle \mathbf{k}_t^i, \mathbf{k}_t^j \right\rangle} = \sqrt{2 d_K \left(1 - \cos\theta\right)}.
$$

Plugging in $$d_K = 256$$ and $$\cos\theta \approx 0.9999$$ yields an RMS pairwise $$L_2$$ distance of roughly $$0.226$$ (which, by Jensen's inequality, is also an upper bound on the mean $$L_2$$ distance between tokens). By contrast, with the corrector's per-dimension training noise $$\boldsymbol{\epsilon} \sim \mathcal{N}(\mathbf{0}, \sigma_C^2 \mathbf{I})$$ at $$\sigma_C = 0.05$$, the RMS $$L_2$$ norm of the noise added to each token during training is

$$
\sqrt{\mathbb{E}\left[\left\lVert \boldsymbol{\epsilon} \right\rVert_2^2\right]} = \sqrt{d_K}\,\sigma_C = 0.8
$$

(and two independently perturbed tokens differ by $$\sqrt{2} \times 0.8 \approx 1.13$$). Because any signal below the training noise floor gets washed out during training, a validation-time separation of $$0.226 < 0.8$$ shows that `kwm_patch` is effectively compressing the entire Push-T state into the equivalent of a **single 256-dimensional vector** rather than 32 distinct tokens, while still matching DINO-WM's 588-token planning accuracy.

There are two competing (and potentially complementary) explanations:

1. **Task simplicity.** Fully observed Push-T has only ~7 true state degrees of freedom (pusher position/velocity and T-block pose), which fit easily inside one 256-dimensional vector. The $$n_K = 1$$ ablation supports this: one token scores the same as DINO-WM in both planning modes (Table 1).
2. **No pressure toward distinct tokens.** Every token in $$\mathbf{K}_0$$ is drawn from the same random distribution, and both $$\mathcal{P}$$ and $$\mathcal{C}$$ are permutation-equivariant, so nothing in the architecture assigns tokens different roles. Nothing in the loss does either: $$\mathcal{L}_{\mathrm{var}}$$ only enforces variance across the batch, not across tokens within one state. If one token is enough to satisfy the loss, the others have no incentive to hold anything different, and repeated attention updates can pull them all toward a shared attractor.

The ablation suggests that one token is enough for Push-T, but it does not fully explain why the 32 tokens collapse together. The two explanations may well act together, and separating them will take learned slot embeddings, which give each token its own identity, and tasks that one vector cannot hold ([see Future Work below](#latent-compactness-token-specialization-and-planning)).

There is also a small hint that extra tokens may help during training. The 32-token model plans equally well from its best and final checkpoints (`best.pt` and `last.pt`), while the single-token model drops from 44/50 to 42/50 in MPC. A single token may be slightly easier to overfit once training passes its validation minimum, though a two-episode gap on 50 goals could also be evaluation noise.

### Future Work

Several extensions build directly on the shared predict-correct filter and the Push-T findings above.

#### Learned-Target Grounding: RDMReg Collapse Prevention

The immediate next experiment (`kwm_lp`) aims to free $$\mathbf{K}$$ from predicting clutter and unpredictable detail. It drops the multimodal observation decoder $$\mathcal{D}$$ entirely (both $$\mathcal{D}_{\mathrm{vis}}$$ and $$\mathcal{D}_{\mathrm{prop}}$$) and replaces it with a jointly learned target representation, following the <a href="https://arxiv.org/abs/2608.22764">LpWM</a> and <a href="https://arxiv.org/abs/2603.19312">LeWorldModel</a> line of work where collapse is prevented by matching the batch distribution of learned embeddings to a fixed prior rather than relying on frozen targets.

A tempting shortcut would be to apply distribution matching directly to $$\mathbf{K}$$, but that fails in a filter: because $$\mathbf{K}_{t+1}$$ has a path from $$\mathbf{K}_t$$ and $$\mathbf{a}_t$$ through the predictor, $$\mathcal{P}$$ could generate a well-distributed but fabricated trajectory while $$\mathcal{C}$$ ignores observations and outputs zero correction. Instead, the target representation is produced by a stateless target encoder $$\mathcal{E}$$ that sees only a single multimodal observation $$\mathbf{O}_{t+1}$$ (frozen DINOv2 visual patches and robot proprioception on Push-T),

$$
\mathbf{e}_{t+1} = \mathcal{E}\left(\mathbf{O}_{t+1}\right),
$$

paired with a lightweight content-query head $$\mathcal{H}$$ predicting that embedding from a predicted knowledge state, $$\hat{\mathbf{e}}_{t+1} = \mathcal{H}(\hat{\mathbf{K}}_{t+1})$$. The grounding loss is then

$$
\mathcal{L}_\mathrm{emb} = \left\lVert \hat{\mathbf{e}}_{t+1} - \mathbf{e}_{t+1} \right\rVert_2^2,
$$

applied to both one-step closed-loop predictions $$\hat{\mathbf{K}}_{t+1}$$ and multi-step open-loop predictions $$\hat{\mathbf{K}}_{t+k}$$ (against $$\mathbf{e}_{t+k}$$).

Unlike $$\mathcal{L}_{\mathrm{rec}}$$ in `kwm_patch`, $$\mathcal{L}_{\mathrm{emb}}$$ is **not** applied directly to the corrected state $$\mathbf{K}_{t+1}$$ in the closed-loop rollout. Because $$\mathbf{K}_{t+1} = \mathcal{C}(\hat{\mathbf{K}}_{t+1}, \mathbf{O}_{t+1})$$ has already seen $$\mathbf{O}_{t+1}$$, comparing $$\mathcal{H}(\mathbf{K}_{t+1})$$ against $$\mathcal{E}(\mathbf{O}_{t+1})$$ turns $$\mathbf{O}_{t+1} \to \mathcal{C} \to \mathbf{K}_{t+1} \to \mathcal{H}$$ into a same-frame autoencoder:

$$
\mathbf{O}_{t+1} \to \mathcal{C} \to \mathbf{K}_{t+1} \to \mathcal{H} \to \boxed{\hat{\mathbf{e}}_{t+1} \quad \mathrm{loss} \quad \mathbf{e}_{t+1}} \gets \mathcal{E} \gets \mathbf{O}_{t+1},
$$

which would let $$\mathcal{C}$$ and $$\mathcal{E}$$ collude to encode unpredictable high-entropy clutter from $$\mathbf{O}_{t+1}$$ to satisfy distribution matching cheaply. Evaluating $$\mathcal{L}_{\mathrm{emb}}$$ only on predicted states $$\hat{\mathbf{K}}_{t+1}$$ closes that loophole using the time step itself: $$\hat{\mathbf{K}}_{t+1}$$ has never seen $$\mathbf{O}_{t+1}$$, and stateless $$\mathcal{E}(\mathbf{O}_{t+1})$$ has never seen $$\mathbf{O}_{\le t}$$, so they can only agree on predictable state. Crucially, $$\mathcal{C}$$ still receives gradients at every non-terminal step $$t$$ because $$\mathbf{K}_t = \mathcal{C}(\hat{\mathbf{K}}_t, \mathbf{O}_t)$$ feeds directly into $$\hat{\mathbf{K}}_{t+1} = \mathcal{P}(\mathbf{K}_t, \mathbf{a}_t)$$ (Fig. 8).

`kwm_patch` currently has a milder version of this loophole. Its $$\mathcal{L}_{\mathrm{rec}}$$ also scores corrected states $$\mathbf{K}_t$$, which have already seen $$\mathbf{O}_t$$, so part of the objective acts as a same-frame autoencoder rather than a strictly predictive loss. The frozen targets still prevent collapse, but $$\mathcal{C}$$ is rewarded for copying the current frame into $$\mathbf{K}$$, clutter included. As the method is formalized, this loophole will be removed by grounding $$\mathbf{K}$$ only through predicted states. A predicted-only ablation of `kwm_patch` will test this first, separating the effect of same-frame reconstruction from the effect of frozen vs. learned targets.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/filter_loop_encode.png" url="https://andrewmasker.com/technical-media/kwm/website/filter_loop_encode.png" avoid_scaling=true zoomable=true title="KWM encode loss model" alt="Architecture diagram of the KWM filter loop with the encode model" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 8. Planned closed-loop filter with the learned target encoder \(\mathcal{E}\) and prediction head \(\mathcal{H}\) (<code>kwm_lp</code>), illustrating how gradients reach \(\mathcal{C}\) through \(\mathcal{P}\) even though \(\mathcal{L}_{\mathrm{emb}}\) is not applied directly to \(\mathbf{K}\).
</div>

To prevent collapse of $$\mathcal{E}$$, RDMReg (Rectified Distribution-Matching Regularization) pushes the batch distribution of non-negative embeddings toward a fixed Rectified Laplace prior—a zero-mean Laplace distribution with negative mass collapsed to a point mass at zero (Fig. 9), yielding sparse codes with heavy positive tails.

<div class="row justify-content-sm-center">
    <div class="col-sm-10 mt-3 mt-md-0">
        {% include video.liquid path="https://andrewmasker.com/technical-media/kwm/website/rectified_laplace.mp4" poster="https://andrewmasker.com/technical-media/kwm/website/rectified_laplace.png" title="Rectified Laplace" class="img-fluid rounded z-depth-1" autoplay=true muted=true loop=true %}
    </div>
</div>
<div class="caption">
    Fig. 9. Animation of a standard zero-mean Laplace distribution collapsing into a Rectified Laplace distribution, piling the negative half of the probability mass into a point mass of \(\frac{1}{2}\delta(x)\) at zero while leaving the positive exponential tail unchanged.
</div>

Using the Cramér-Wold theorem, RDMReg matches the high-dimensional embedding batch $$\mathbf{E} = [\mathbf{e}_1, \dots, \mathbf{e}_B]^\top$$ to fresh target samples $$\mathbf{Y}$$ along $$S$$ random unit directions $$\mathbf{u}_s$$ via the exact 1D squared 2-Wasserstein distance (sorting each projection):

$$
\mathcal{L}_{\mathrm{RDMReg}} = \frac{1}{BS} \sum_{s=1}^{S} \sum_{i=1}^{B} \left( \mathrm{sort}\left(\mathbf{E}\mathbf{u}_s\right)_i - \mathrm{sort}\left(\mathbf{Y}\mathbf{u}_s\right)_i \right)^2.
$$

Planning becomes cheaper too (Fig. 10): the goal observation $$\mathbf{O}_\mathrm{g}$$ is encoded once into $$\mathbf{e}_\mathrm{g} = \mathcal{E}(\mathbf{O}_\mathrm{g})$$, and each imagined terminal state is scored with $$\lVert \mathcal{H}(\hat{\mathbf{K}}_{t+H}) - \mathbf{e}_\mathrm{g} \rVert_2$$, removing the patch decoder $$\mathcal{D}$$ from the planning loop. To isolate observation grounding cleanly against `kwm_patch`, the first `kwm_lp` runs keep the filter, frozen DINOv2 + proprioception inputs, and optimizer identical; end-to-end pixel encoders or sparse $$\mathbf{K}$$ will follow as separate experiments.

<div class="row justify-content-sm-center">
    <div class="col-sm-12 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/planning_rollout_encode.png" url="https://andrewmasker.com/technical-media/kwm/website/planning_rollout_encode.png" avoid_scaling=true zoomable=true title="KWM planning with the encoder for collapse prevention" alt="Planning diagram of KWM with the encode model" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 10. Planned planning rollout for <code>kwm_lp</code> using the learned target encoder \(\mathcal{E}\) (computed once per goal) and lightweight head \(\mathcal{H}\), eliminating the observation decoder \(\mathcal{D}\) from CEM.
</div>

#### Partially Observed and Distractor Benchmarks

Fully observed Push-T is a clean parity check, not a test of memory or clutter rejection. Moving to **occluded Push-T** (masking parts of the board over stretches of an episode) will directly test the persistent belief advantage of $$\mathbf{K}_t$$ over sliding-window models like DINO-WM, while adding unpredictable visual distractors will test where learned-target grounding (`kwm_lp`) pulls ahead of frozen patch decoding (`kwm_patch`).

#### Stochastic Transitions and Multi-World Planning

Right now, $$\mathbf{K}_t$$ is a single deterministic state. When dynamics are genuinely uncertain—such as borderline contact angles where a block could rotate either way or unseen objects behind an occluder—a deterministic predictor trained with $$L_2$$ loss is forced to average over distinct outcomes. A planned stochastic extension separates **continuous memory** ($$\mathbf{K}_t$$) from **discrete branching**: at each step, the predictor forms unordered sample slots $$\mathbf{Q}_{t+1}$$ from $$\hat{\mathbf{K}}_{t+1}$$ (via Slot Attention) and outputs prior categorical distributions $$\hat{\boldsymbol{\pi}}_{t+1}$$, while the corrector outputs matching posterior distributions $$\boldsymbol{\pi}_{t+1}$$ conditioned on $$\mathbf{O}_{t+1}$$. Discrete categorical sample tokens $$\mathbf{S}_{t+1}$$ are drawn from $$\boldsymbol{\pi}_{t+1}$$ in the real loop (or $$\hat{\boldsymbol{\pi}}_{t+1}$$ during imagination) and written into $$\hat{\mathbf{K}}_{t+1}$$ by a shared fold model $$\mathcal{F}$$ that never sees the observation. Pricing every bit via KL balancing between $$\boldsymbol{\pi}_{t+1}$$ and $$\hat{\boldsymbol{\pi}}_{t+1}$$ preserves the information bottleneck while enabling multi-world rollouts during planning, where each candidate action is scored across several coherent sampled futures rather than a single averaged trajectory.

#### A Dedicated World-Behavior State for Online System Identification

Currently, slow or episode-constant properties that govern *how the world behaves*—such as surface friction, object mass, joint damping, actuator gains, or camera calibration—have no dedicated home. Either they are baked into the network weights and fail whenever physics varies across episodes, or they live inside $$\mathbf{K}_t$$, where nothing structurally stops $$\mathcal{P}$$ from drifting or overwriting them mid-rollout. A promising extension splits the belief into the dynamic scene state $$\mathbf{K}_t$$ ("where things are right now") and a separate **world-behavior state** $$\mathbf{W}_t$$ ("how this environment behaves") that is read-only to $$\mathcal{P}$$ and updated only by $$\mathcal{C}$$ (or a dedicated slow inference module reading prediction residuals over real transitions). Structurally preventing $$\mathcal{P}$$ from mutating $$\mathbf{W}_t$$ guarantees that inferred physical parameters stay constant throughout imagined rollouts while letting the filter identify hidden dynamics online, analogous to dual state-and-parameter estimation in adaptive filtering.

#### Latent Compactness, Token Specialization, and Planning

Finally, three targeted follow-ups come straight out of the Push-T diagnostics:

- **Compactness vs. specialization:** Multi-seed runs across token counts will test whether the single-token result holds and whether extra tokens make training more stable. Multi-object scenes will then show whether tokens specialize on their own once one vector saturates, or need explicit symmetry breaking such as an intra-state variance penalty or competitive slot attention.
- **Learned slot embeddings:** $$\mathbf{K}$$ is currently an unordered set that starts from random noise, so nothing tells one token apart from another. I plan to test treating the knowledge tokens as an indexed set, each with its own learned slot embedding, to see whether a persistent identity affects token collapse. The embeddings could be added at every update or only used as a learned initial state $$\mathbf{K}_0$$. The trade-off is that tokens would be tied to fixed slots, so $$n_K$$ could no longer change at inference time without retraining, and adding the embeddings at every update would also give up permutation equivariance.
- **MPC recovery and goal costs:** To understand why MPC did not rescue the failure cases in Fig. 7, I plan to compare per-chunk replanning against 5-chunk execution blocks and test replacing myopic terminal feature-space MSE with a learned distance-to-goal/value head that can guide the planner through temporary detours around obstacles.

### Time Notation

At a given time step we have three main variables: the observation $$\mathbf{O}_t$$ (all sensor modalities at step $$t$$, such as vision and proprioception), the knowledge state $$\mathbf{K}_t$$, and the action $$\mathbf{a}_t$$. The observation $$\mathbf{O}_t$$ precedes $$\mathbf{K}_t$$, and the action $$\mathbf{a}_t$$ is taken after forming $$\mathbf{K}_t$$ (Fig. 11). Thus $$\mathbf{O}_{t+1}$$ is the observation following action $$\mathbf{a}_t$$, and $$\mathbf{K}_{t+1}$$ is the belief updated with $$\mathbf{O}_{t+1}$$. This matches standard reinforcement learning notation and the Push-T dataset, where the action stored with frame $$t$$ is the one executed after observing it (robotics filtering texts often index the action by the step it leads into instead; the events are identical, only the action labels shift by one).

<div class="row justify-content-sm-center">
    <div class="col-sm-9 mt-3 mt-md-0">
        {% include figure.liquid path="https://andrewmasker.com/technical-media/kwm/website/time_notation.png" url="https://andrewmasker.com/technical-media/kwm/website/time_notation.png" avoid_scaling=true zoomable=true title="KWM time notation" alt="Timeline diagram showing observations O_t, knowledge states K_t, and actions a_t across time steps t-1, t, and t+1" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Fig. 11. Time notation diagram showing observations \(\mathbf{O}_t\), knowledge states \(\mathbf{K}_t\), and actions \(\mathbf{a}_t\) across consecutive time steps.
</div>

### Model and Training Setup

Table 3 summarizes the exact default architecture, training, and planning hyperparameters used for the `kwm_patch` Push-T results above (matching the defaults in the <a href="https://github.com/AndrewMasker/K-WM">K-WM repository</a>, except that evaluation uses `checkpoint=best.pt` instead of the default `last.pt`).

<div class="caption table-caption">
    Table 3. Default <code>kwm_patch</code> architecture, training, and planning settings on Push-T.
</div>
<div class="wm-table-wrap">
<table class="wm-table setup-table">
  <thead>
    <tr>
      <th>Component</th>
      <th>Default settings</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Belief state \(\mathbf{K}_t\)</td>
      <td>\(n_K = 32\) tokens (with an \(n_K = 1\) ablation in Tables 1–2), \(d_K = 256\), parameter-free RMSNorm, per-head QK-Norm, <code>init_belief_steps = 3</code> on \(\mathbf{O}_0\)</td>
    </tr>
    <tr>
      <td>Observation &amp; actions</td>
      <td>Frozen DINOv2 ViT-S/14 (\(14 \times 14 = 196\) patches, 384-dim, 224 → 196 px resize) + 4D proprioception; frameskip 5 (10-dim action chunk)</td>
    </tr>
    <tr>
      <td>Perception readout \(\mathcal{R}\)</td>
      <td>1 cross-attention layer (<code>d_obs = 384</code>, 8 heads), \(n_{\mathrm{glob}} = 8\) global queries, \(n_{\mathrm{proprio}} = 4\) proprio tokens, 64-dim 2D sin-cos position code</td>
    </tr>
    <tr>
      <td>Predictor \(\mathcal{P}\)</td>
      <td>6-layer pre-norm Transformer (\(d_K = 256\), 8 heads, 4× MLP, dropout 0.1), \(n_A = 2\) action tokens, train-time noise \(\sigma_P = 0.02\)</td>
    </tr>
    <tr>
      <td>Corrector \(\mathcal{C}\)</td>
      <td>6-layer pre-norm Transformer (\(d_K = 256\), 8 heads, 4× MLP, dropout 0.1), train-time noise \(\sigma_C = 0.05\)</td>
    </tr>
    <tr>
      <td>Multimodal decoder \(\mathcal{D}\)</td>
      <td>\(\mathcal{D}_{\mathrm{vis}}\): 2-layer cross-attention Transformer (<code>d_dec = 256</code>, 8 heads, 64 random patches/state in training, all 196 in planning, LN targets); \(\mathcal{D}_{\mathrm{prop}}\): 1-layer cross-attention (<code>d_prop = 128</code>, 4 heads)</td>
    </tr>
    <tr>
      <td>Windows &amp; rollouts</td>
      <td><code>pusht_noise</code> (18,500 training trajectories), <code>window_len = 11</code> model steps (55 env steps), open-loop horizon \(W = 5\) steps (<code>rollout_stride = 1</code>)</td>
    </tr>
    <tr>
      <td>Loss weights &amp; floors</td>
      <td>\(\lambda_{\mathrm{rec,vis}} = 1.0\), \(\lambda_{\mathrm{roll,rec,vis}} = 0.5\), \(\lambda_{\mathrm{dyn}} = 0.5\), \(\lambda_{\mathrm{rep}} = 0.1\), \(\lambda_{\mathrm{roll,match}} = 0.5\), \(\lambda_{\mathrm{var}} = 0.1\) (\(\gamma_{\mathrm{var}} = 0.5\)), \(\lambda_{\mathrm{prop}} = 0.1\), \(\lambda_{\mathrm{roll,prop}} = 0.05\), \(\tau = 10^{-3}\)</td>
    </tr>
    <tr>
      <td>Optimization &amp; hardware</td>
      <td>AdamW (<code>lr = 1e-4</code>, weight decay <code>1e-2</code>, grad-norm clip 1.0), 1,000-step linear warmup + cosine decay, batch size 32, 100 epochs, <code>bfloat16</code> + <code>torch.compile</code> on a single NVIDIA RTX 3060</td>
    </tr>
    <tr>
      <td>Shared CEM / MPC planner</td>
      <td>300 candidates, 30 elites, 30 iterations, horizon 5 model steps (25 env steps), proprio weight \(\alpha = 1.0\), up to 4 planning cycles in MPC (counting the first plan)</td>
    </tr>
  </tbody>
</table>
</div>

### Implementation

This project is implemented in <a href="https://pytorch.org/">PyTorch</a> with <a href="https://hydra.cc/">Hydra</a> structured configs for models, data, planners, and evaluation suites. The predict-correct filter (`kwm_core`) is shared code, with each grounding variant built as a small package on top of it so swapping how $$\mathbf{K}$$ is grounded does not touch the filter or planner. DINO-WM was ported from its released code as a baseline using the released Push-T checkpoint. Both models are evaluated through the same CEM/MPC planner with the same frozen DINOv2 encoder computed on the fly, and DINO-WM's scores were also verified against its ported original planner so differences come from the models rather than the evaluation pipeline. The code is available on <a href="https://github.com/AndrewMasker/K-WM">GitHub</a>.
