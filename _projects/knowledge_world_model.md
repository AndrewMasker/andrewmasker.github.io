---
layout: page
title: Knowledge World Model
description: a JEPA-like latent belief world model
img: assets/img/projects/academic/neural_optical_flow/nof.png
importance: 2
category: personal
related_publications: true
---

{% include project_summary_style.liquid %}

<div class="project-summary">
<p><strong>What it is:</strong> An action-conditioned world model for robot planning that uses a Bayes/Kalman filter architecture to propagate a latent belief "knowledge" set.</p>
<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/academic/neural_optical_flow/2DHIT.webp" title="2D HIT comparison" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    A comparision between DinoWM (left) and KWM (right) on fully observed PushT.
</div>
<p><strong>What I did:</strong> I designed the method, composed of a prediction and correction model which work together to roll forward a set of knowledge tokens which can be used to plan. I built it in PyTorch with frozen DINOv2 features acting as observations. I also ported DINO-WM from its released code as a baseline and wrote a shared CEM/MPC planner, so both models plan with the same search settings on the Push-T task. [RESULT: e.g. "So far, K-WM reaches X% success against DINO-WM's Y% on fully observed Push-T, with a 64-token state instead of DINO-WM's 588 patch tokens."] Next I'm testing a decoder-free grounding loss, and occluded Push-T, where keeping a belief over time should matter most.</p>
<p><strong>Links:</strong> <a href="https://github.com/AndrewMasker/K-WM">Code (GitHub)</a></p>
</div>

Note: This project is still in progress. This page gives an overview along with the current results. More to come soon!

### Useful Skills Learned/Used

PyTorch, transformer/attention architectures, pretrained vision encoders (DINOv2), self-supervised latent world models (JEPA-style), model-predictive control (CEM), representation collapse prevention

### Background

A big part of making useful and general robotic systems like household assistants, industrial operators, and self driving cars will undoubtedly be planning. Learned policies that cannot plan are certainly useful, especially for low level, intuitive tasks, but they have fundamental limits when it comes to complex objectives that require serious forethought and knowledge of the consequences of actions. They are also potentially dangerous, given that they are not goal driven and there is nothing other than the statistics of the dataset they were trained on to ensure they will take safe actions. 

It is true that approaches such as VLAs must have some internal representation of the world given their ability to interact within it, but the architecture does not expose the representation in a way that is easy to plan with. 

On the contrary, world models are designed explicitly such that planning can be used to choose actions. By having some representation of the state of the world along with a model of how said state will change over time given some potential actions (i.e. the world model), one can plan a sequence of actions from the initial world state to some desired world state using one of many well-principled planning methods.

One large category of world modeling approaches use generative methods. While this is a rather diverse set of techniques, an overarching theme is prediction within the space of observations, requiring a generative architecture to predict pixels, single frames, or video segments. Due to the training targets being actual obervations, training can't easily collapse, no details get thrown away, and results are highly interpretable as you can simply look at the predictions. 

Another category is composed of more JEPA-style, latent world modeling approaches. The

### Knowledge World Model (KWM)

Note: See [here](#time-notation) for an overview of the time notation. 

There are two main ideas that make KWM distinct from many other JEPA-like world models. The first idea is to give the world model a persistant state $$K$$ which holds the current knowledge or belief about the world: things like robot pose, world state, what the agent should currently be seeing, etc. Ideally, this will allow short term memory and object permanance, not seen in world models whose state is composed of a short history of observations. The other main idea is to embed the world model into a Predict-Correct loop, similar to a Bayes or Kalman filter. This is what allows the knowledge state $$K$$ to persist for long periods of time, with the Correct stage updating it with new observations.

As the method follows a Predict-Correct filter structure, it is composed of two core models: the predictor $$\mathcal{P}$$ and the corrector $$\mathcal{C}$$. The predictor predicts the next knowledge state from the current knowledge state and a potential action with

$$
\hat{K}_{t+1} = \mathcal{P}\left(K_t , a_t\right).
$$

The corrector corrects the predicted knowledge state with observations $$O$$ as

$$
K_{t+1} = \mathcal{C}\left(\hat{K}_{t+1} , O_{t+1}\right).
$$

Action sequences can then be planned with open-loop roleouts of the predictor and accurate control can be achieved in an MPC loop using the corrector to update the knowledge state after each action step.

### Time Notation

At a given time step we have three main variables: the observation $$O_t$$, the knowledge $$K_t$$, and the action $$a_t$$. The time convention is as follows. The observation $$O_t$$ is the observation that preceeds the knowledge $$K_t$$. The action $$a_t$$ is the action taken after knowing the knowledge $$K_t$$. As such, $$O_{t+1}$$ is the observation following the taking of action $$a_t$$ and $$K_{t+1}$$ is the knowledge that follows from the observation $$O_{t+1}$$. Below is a figure visualizing the time notation.

### Implementation

This project was implemented in <a href="https://pytorch.org/">PyTorch</a>.
