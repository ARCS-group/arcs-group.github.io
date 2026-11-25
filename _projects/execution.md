---
layout: research-area
title: "Multi-Robot Plan Execution"
heading: "From Plan to Reality: Robust Execution for Multi-Robot Systems"
permalink: /execution/
updated: November 2026
section-dates: true
pub-numbers: false
share-description: "We aim to bridge the gap between MAPF plans and real robots by developing a robust and safe multi-robot planning and execution framework."
---


<video data-src="/files/jiaoyangli/images/sync-vs-async.mp4" muted loop playsinline aria-label="overview" style="float:right;width:300pt;padding-left:10px;"></video>

Coordinating a large team of robots for navigation tasks in a congested environment, such as automated warehouses, 
poses a critical challenge. While current [Multi-Agent Path Finding (MAPF)](/mapf/) solvers show promise
by generating paths in seconds for hundreds of agents (simplified versions of robots) and providing
important theoretical guarantees such as soundness, completeness, and even optimality, they
overlook real-world constraints like robot dynamics and execution uncertainties.
Naively executing their plans synchronously can therefore be very inefficient (see the video on the right).

Our goal is to **bridge this gap by developing a safe and effective multi-robot path planning and execution
framework**. This framework aims to enable thousands of heterogeneous robots to navigate in
the presence of complex obstacles, non-holonomic dynamics, actuation limits, and disturbances
while minimizing travel times and communication efforts. We pursue this goal along three research
lines: generating MAPF plans that account for the most important robot dynamics and uncertainties,
developing execution frameworks that safely execute potentially imperfect MAPF plans,
and building realistic testbeds that show how MAPF plans perform once executed.

---------------------

## MAPF Planning with Robot Dynamics

Our planners integrate MAPF algorithms with single-agent motion planners and collision checkers
to produce plans that respect robot dynamics, such as kinodynamic constraints and differential-drive motion.
We also study which MAPF model works best when plans are executed on warehouse robots.
See our [Planning for Heterogeneous Robot Teams](/mamp/) page for more details.

{% include project-pubs.html keys="VeerapaneniICRA26,ShaoulICLR25,WangAAAI25,YanAAAI25,YanRAL24,ShaoulICAPS24,ShaoulSoCS24,LiAAAI23,VaramballySoCS22,ChenAAAI21s2m2" ongoing=true %}

---------------------

## Multi-Robot Execution and Monitoring

<img src="/files/jiaoyangli/images/diff-mapf-models.png" title="overview" style="float:right;width:300pt;padding-left:10px;"  alt="overview"/>

Due to incomplete knowledge of the world and the dynamics of robot interactions, creating perfect MAPF models is impractical. 
Moreover, building more accurate MAPF models will significantly reduce the scalability of the planner, as evidenced by the figure on the right.

Therefore, our philosophy is to model only critical components of the robot dynamics during MAPF planning
and use clever coordination and control strategies during execution to address exact robot dynamics and uncertainty.
This is achieved through the use of **Temporal Plan Graphs (TPGs)**.
Given a MAPF plan, a TPG allows arbitrary modification of robot speeds as long as the order of
visits to locations by different robots remains unchanged. Hence, we can implement a distributed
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
2. its execution ensures deadlock-free movement if the TPG is cycle-free.

Consequently, constructing and optimizing TPGs can be cast as graph problems.
For example, we can dynamically re-optimize the passing order at every location based on the robots' current
progress by searching for acyclic TPGs with shorter execution times, which our [Improved GSES](/publications/JiangAAAI25) speeds up by up to 30 times.
We can also preprocess the TPG to identify noncritical passing orders that can be switched during execution without causing deadlocks,
as in our [Bidirectional TPGs](/publications/SuAAAI24).
Our [WinkTPG](https://jingtianyan.github.io/publication/2026-06-07-winktpg) framework further refines MAPF plans into kinodynamically feasible speed profiles during execution.
This execution framework applies to various robotic systems, including mobile robots and robotic arms, as in [APEX-MR](https://intelligent-control-lab.github.io/APEX-MR/).

{% include project-pubs.html keys="Yan2026WinkTPG,SuAAAI26,JiangAAAI25,HuangRSS25,VeerapaneniICAPS25,FengICAPS24,SuAAAI24,Wu24" ongoing=true %}

---------------------

## Realistic Testbeds for MAPF Execution

<video data-src="/files/jingtianyan/ral26_smart/SMART.mp4" muted loop playsinline aria-label="Robots executing MAPF plans in the SMART testbed" style="float:right;width:300pt;padding-left:10px;"></video>

Researchers rarely have access to hundreds of physical robots, so the real-world performance of MAPF algorithms often remains unclear.
Our [SMART](https://jingtianyan.github.io/smart-docs/) testbed uses a physics-engine-based simulator and an execution monitor based on Action Dependency Graphs
to evaluate any MAPF algorithm under robot kinodynamics and execution uncertainties, and it scales to thousands of robots.
[Lifelong SMART](https://smart-mapf.github.io/lifelong-smart/) extends it to fleet management systems that continually assign new tasks,
where we must decide when to plan, how to plan, and how to recover when planning fails.
With these testbeds, we study how planner design choices affect performance under realistic execution,
and we learn world models, such as [ExecTimeNet](https://jingtianyan.github.io/publication/2026-06-21-exectimenet), that predict how a MAPF plan will unfold on physical robots so that planning can account for it.

{% include project-pubs.html keys="Yan2026ExecTimeNet,YanAndZhang2026LSMART,Yan2026SMART,YanICAPS26" ongoing=true %}
