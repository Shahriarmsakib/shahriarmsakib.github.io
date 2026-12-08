---
layout: page
title: "Label-efficient visual imitation: learning from imperfect action labels"
description: "Submitted to IEEE RA-L. Can a vision-based robot policy learn from a few action-labelled demonstrations plus many action-free ones, and which label errors break it? Simulation study in ManiSkill 3, core results at three training seeds."
img: assets/img/projects/maniskill_card.jpg
importance: 1
category: ongoing
github: https://github.com/Shahriarmsakib/robot-visual-imitation-maniskill
---

**Paper:** _Beyond Per-Step Accuracy: Diagnosing and Reducing Structured Pseudo-Label Errors in Label-Efficient Robot Visual Imitation_. S. M. Sakib, K. N. Hafiz. Submitted to IEEE Robotics and Automation Letters (RA-L), December 2026; under review · **Preprint:** [arXiv](https://arxiv.org/abs/2612.10473) · **Code and full results:** [GitHub](https://github.com/Shahriarmsakib/robot-visual-imitation-maniskill)

**Status:** simulation only; core results repeated with three training seeds (updated December 2026)

#### Research question

Robot demonstrations with recorded actions are expensive to collect, while video of the same behavior without actions is cheap. I study how a vision-based manipulation policy can learn from **a few action-labelled demonstrations plus many action-free ones**. The usual route is to infer the missing actions and train on them. My main finding so far is that _how_ those inferred labels are wrong matters far more than _how much_.

Simulation is a deliberate choice here. Every frame comes with the true action, object poses and camera calibration, so I can corrupt labels in controlled ways, measure label quality exactly, and see why a policy fails.

{% include figure.liquid loading="eager" path="assets/img/projects/maniskill_rollouts.jpg" title="Policy rollouts" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    Rollouts of an ACT policy trained from RGB images on PickCube (pick up the cube and hold it at the green goal). Top: a successful episode. Bottom: a failure, where the cube is grasped but not brought to the goal.
</div>

#### Setup

- **Task and simulator:** ManiSkill 3, `PickCube-v1`, with end-effector delta-position control.
- **Policy:** ACT (Action Chunking with Transformers) from RGB camera images, starting from the official ManiSkill baseline.
- **Comparison:** 100 action-labelled plus 900 action-free demonstrations. Every condition trains on the same 1,000 demonstrations and images, differs only in the labels of the 900, and is tested on the same 100 scenes in the CPU simulator the demonstrations were recorded in.
- **Evaluation:** a stage-wise failure analysis that reads the simulator state at every step (reached, grasped, lifted, reached goal), with paired statistical tests between conditions. Every core condition is trained with three seeds.
- **Data:** an object-centric pipeline with synchronized RGB-D frames, ground-truth object and gripper geometry, and camera calibration in the policy's action space.

#### Findings so far

1. **Grasping is solved; goal precision is not.** The baseline policy trained on 100 demonstrations grasps the cube in 97% of episodes but brings it within the goal tolerance in only 25%.
2. **Inferred labels can collapse the policy.** An inverse dynamics model (IDM) trained on the 100 labelled demonstrations labels the other 900. With a briefly trained IDM (3,000 steps), the policy succeeds in 0 of 100 scenes at all three seeds, against 95–97 with the true labels on identical images. Rebuilding the dataset with true labels reproduces the upper bound exactly, so the failure comes from the labels, not the pipeline. Training the IDM for 60,000 steps gives labels that look accurate step by step (per-step R² 0.86–0.89), yet the policy reaches only 17–39 of 100 across seeds and IDM training recipes, including a published one (Morin et al., 2026). That is about the same as labels with motion shrunk to 70%. Rescaling the labels to undo the shrinkage made things worse (24 to 10, one seed).
3. **Structure, not size.** In a controlled sweep at three seeds, random label noise as large as the IDM's errors is nearly harmless (93–95 of 100): over a 30-step action chunk it averages out. Systematic errors are not. Motion shrunk to 70% gives 23–26, shrunk to 40% gives 0–1, and the same noise persisting over time gives 47–52. Per-step accuracy ranks these the wrong way round: shrinkage at R² 0.91 costs about 70 episodes, while random noise at R² 0.25 costs 2–3. Across 33 label sets, the error accumulated over ten steps tracks success far better than per-step R² (Spearman ρ = −0.86 versus +0.56).
4. **Anchoring labels to the images recovers most of the gap.** A small CNN estimates the gripper position in each image, and a Kalman (RTS) smoother fuses those positions with the IDM's motion, so motion errors cannot add up to drift. No true action of an action-free demonstration is used. The policy then succeeds in 64, 86 and 78 of 100 scenes (mean 76), against 17, 24 and 31 for the IDM's labels alone (paired p ≤ 2e-11 at each seed) and 95–97 with true labels. A gap of about 20 episodes remains at every seed.
5. **Why three seeds.** With true labels, the training seed moves success by about 2 episodes; with mildly wrong labels it moves it by up to 22. Some earlier single-seed comparisons did not hold up and were withdrawn. The results above are the ones that held at every seed.
6. **Fewer labelled demonstrations.** With only 50 or 25 labelled demonstrations, the image-anchored labels still beat the IDM's own labels: 58 against 10 and 19 against 3 of 100 (means of three seeds), where the labelled demonstrations alone almost never succeed.
7. **How much error a task tolerates depends on the task.** On a second task, PullCube, the IDM's labels already match true labels (mean 80 against 78 of 100), even with far larger accumulated error than PickCube tolerates. StackCube and PushCube did not give a usable true-label policy at this training budget, so they were not used.
8. **Predictions first.** Every experiment had a numerical prediction written before it ran; all 23, including those that did not hold, are reported with their outcomes in the paper.

{% include figure.liquid loading="lazy" path="assets/img/projects/maniskill_label_seeds.jpg" title="Task success by label source, three seeds" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    Task success when the labels of the 900 action-free demonstrations come from different sources, with the same images and the same 100 test scenes. Bars show the mean of three training seeds and lines the range. Random errors barely matter; shrunk or time-correlated errors break the policy, and so do the IDM's learned labels. Fusing image-based gripper positions with the IDM's motion recovers most of the gap to true labels.
</div>

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/maniskill_stage_breakdown.jpg" title="Failure analysis" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/maniskill_object_centric.jpg" title="Object-centric data" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Left: where the 100-demo baseline policy's episodes drop out of the pick-and-place sequence (two checkpoints). Right: RGB and depth frames with simulator ground truth (cube and end-effector) projected through the camera parameters.
</div>

#### Where this is going

- **Video-only action-free demonstrations** with no robot state at all, closer to learning from human video.
- **Longer-horizon tasks**, where accumulated label error should matter most, and uncertainty estimates that flag unreliable labels.
- **Latent action models and object-relative actions**, which may avoid explicit labels or fix the goal-precision bottleneck.

The longer-term aim is learning reliable robot skills from cheap, action-free human video. All results here come from simulation, and nothing claims transfer to a real robot.
