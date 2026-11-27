---
layout: page
title: Task-Oriented Active Learning for MPPI
description: Task-oriented information acquisition for online residual dynamics learning.
importance: 1
category: research
related_publications: false
---

**Task-Oriented Active Learning of Residual Dynamics for Model Predictive Path Integral Control**  
Nobuaki Aoki, Hojin Lee, Stefan Sosnowski, and Sandra Hirche (2026)

[Paper on arXiv](https://arxiv.org/abs/2609.19378) · [ToIA project website](https://nobunoby.github.io/toia-mppi/)

The work studies **task-oriented information acquisition (ToIA)** in model predictive path integral control (MPPI) with online Gaussian-process residual dynamics learning. Rather than exploring solely to reduce model uncertainty, the method scores possible learning opportunities by their estimated relevance to later states on sampled control rollouts and to the control task.

The approach is evaluated in simulated off-road navigation with heterogeneous terrain. See the [paper](https://arxiv.org/abs/2609.19378) for the formulation, experiments, and comparisons.

### Method and results

<figure>
  <img src="{{ '/assets/img/projects/toia/method.png' | relative_url }}" class="img-fluid rounded" loading="lazy" alt="Control scheme with sampled rollouts, predictive variance reduction, task relevance and MPPI reweighting.">
  <figcaption>Control scheme: sampled rollouts are scored for predictive variance reduction and task relevance before MPPI reweighting.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/toia/trajectories.png' | relative_url }}" class="img-fluid rounded" loading="lazy" alt="Example vehicle trajectories on terrain slope and terrain-class maps.">
  <figcaption>Example closed-loop trajectories on a held-out task with heterogeneous terrain; the dashed circle marks the goal region.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/toia/mechanism.png' | relative_url }}" class="img-fluid rounded" loading="lazy" alt="Coverage of later oracle trajectory states and lateral residual prediction error in a dense-learning case.">
  <figcaption>Coverage of later oracle trajectory states and lateral residual prediction error in a dense-learning case.</figcaption>
</figure>

See the [ToIA project website](https://nobunoby.github.io/toia-mppi/) for the full method, experiments, and supplementary material.
