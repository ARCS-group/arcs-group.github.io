---
layout: research-area
title: "Multi-Robot Plan Execution"
heading: "From Plan to Reality: Robust Execution for Multi-Robot Systems"
permalink: /execution/
updated: May 2025
share-description: "We aim to bridge the gap between MAPF plans and real robots by developing a robust and safe multi-robot planning and execution framework."
---


<video data-src="/files/jiaoyangli/images/sync-vs-async.mp4" muted loop playsinline aria-label="overview" style="float:right;width:300pt;padding-left:10px;"></video>

Coordinating a large team of robots for navigation tasks in a congested environment, such as automated warehouses, 
poses a critical challenge. While current [Multi-Agent Path Finding (MAPF)](/mapf) solvers show promises 
by generating paths in seconds for hundreds of agents (simplified versions of robots) and providing
important theoretical guarantees such as soundness, completeness, and even optimality, they
overlook real-world constraints like robot dynamics and execution uncertainties. 
So naively executing them synchronously can be very inefficient (see the figure on the right).

Our goal is to **bridge this gap by developing a safe and effective multi-robot path planning and execution
framework**. This framework aims to enable thousands of heterogeneous robots to navigate in
the presence of complex obstacles, non-holonomic dynamics, actuation limits, and disturbances
while minimizing travel times and communication efforts. We are currently exploring two research
lines to achieve this goal: Generating MAPF plans that account for only important robot
dynamics and uncertainties and developing execution frameworks to safely execute potentially
imperfect MAPF plans. 

---------------------

## MAPF Planning with Robot Dynamics

<img src="/files/jiaoyangli/images/mapf-app-framework.png" style="float:right;width:350pt;padding:10px;"  alt="Multi-Robot Coordination Framework"/>

Most MAPF planners can be viewed as hierarchical frameworks, as illustrated in the figure on the right.
This perspective allows us to integrate MAPF algorithms with different single-agent motion planners and collision checkers,
enabling MAPF to address a broader class of Multi-Agent Motion Planning problems that incorporate robot dynamics.
See more details [here](/mamp/).

{% include project-pubs.html tags="mamp" %}

---------------------

## Multi-Robot Execution and Monitoring

<img src="/files/jiaoyangli/images/diff-mapf-models.png" title="overview" style="float:right;width:300pt;padding-left:10px;"  alt="overview"/>

Due to incomplete knowledge of the world and the dynamics of robot interactions, creating perfect MAPF models is impractical. 
Moreover, building more accurate MAPF models will significantly reduce the scalability of the planner, as evidenced by the figure on the right.

Therefore, our philosophy is to model only critical components of the robot dynamics during MAPF planning
and use clever coordination and control strategies during execution to address exact robot dynamics and uncertainty.
This is achieved through the use of **Temporal Plan Graphs (TPGs)**.
Given a MAPF plan, a TPG allows arbitrary modification of robot speeds as long as the order of
visits to locations by different robots remains unchanged. Hence,we can implement a distributed
execution policy: Each robot controls its own speed and can move to its next location only if all
preceding robots have already visited it. This approach ensures robustness to imperfect MAPF
models and accommodates various unexpected events, such as deviations in robot speeds due to
actuator errors and breakdowns.

<div class="research-figure-row is-tiles" style="grid-template-columns: 1fr 1fr 2fr">
  <figure>
    <div class="research-tile"><img src="/files/jiaoyangli/images/stn-intersection-map.png" loading="lazy" alt="MAPF plan where two robots cross an intersection"/></div>
    <figcaption>(a) MAPF plan where two robots cross an intersection.</figcaption>
  </figure>
  <figure>
    <div class="research-tile"><img src="/files/jiaoyangli/images/stn-corridor-map.png" loading="lazy" alt="MAPF plan where two robots cross a corridor"/></div>
    <figcaption>(b) MAPF plan where two robots cross a corridor.</figcaption>
  </figure>
  <figure>
    <div class="research-tile" style="aspect-ratio: 8 / 3"><img src="/files/jiaoyangli/images/stn.png" loading="lazy" alt="Temporal plan graphs for plans (a) and (b)"/></div>
    <figcaption>(c) Corresponding TPGs. In (a), robot 1 visits cell C before robot 2, so we add to the TPG a type-2 edge from vertex C of robot 1 to that of robot 2. The TPG for (b) is constructed similarly.</figcaption>
  </figure>
</div>
<div style="clear:both;"></div>

<figure style="text-align: center;">
  <img src="/files/jiaoyangli/images/lego-tpg.png" alt="TPG execution for LEGO assembly" style="width: 500pt; height: auto;">
  <figcaption>Example TPG execution for coordinating robot arms.</figcaption>
</figure>

A TPG has two important properties:
1. Its execution ensures collision-free movement if passing orders are specified at all potential colliding locations; and
2. its execution ensures deadlock-free movement if the TPG graph is cycle-free. 

Consequently, constructing and optimizing TPGs can be effectively abstracted as some graph problems.
For example, we can dynamically re-optimize the passing order at every location based on the current robot
progress by searching for acyclic TPGs that lead to better execution time. 
We can also preprocess the TPG graph by identifying noncritical passing orders, 
whose modification will not lead to deadlocks. 
Moreover, this execution framework can be applied to various robotic systems, 
such as mobile robots as well as robotic arms.

{% include project-pubs.html tags="execution" %}

[//]: # (## Scalable Physical-Based Testbed for Evaluating MAPF Plans)
