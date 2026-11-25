---
layout: research-area
title: "Coordination of Large Robot Teams in Automated Warehouses"
permalink: /warehouse/
updated: November 2026
section-dates: true
pub-numbers: false
share-description: "We aim to combine task planning, path planning, and execution to coordinate thousands of mobile robots to fulfill delivery tasks in automated warehouses."
---


<div class="research-figure-row is-tiles" style="--cols:2">
  <figure>
    <div class="research-tile" style="aspect-ratio: 16 / 9"><video data-src="/files/jiaoyangli/images/Single+_800agents-8x-web.mp4" muted loop playsinline controls aria-label="800 robots coordinated by a traditional single-agent solver"></video></div>
    <figcaption>Traditional single-agent solver for automated warehouses</figcaption>
  </figure>
  <figure>
    <div class="research-tile" style="aspect-ratio: 16 / 9"><video data-src="/files/jiaoyangli/images/PBS_w=10_800agents-8x-web.mp4" muted loop playsinline controls aria-label="800 robots coordinated by our MAPF solver"></video></div>
    <figcaption>Our MAPF solver for automated warehouses</figcaption>
  </figure>
</div>

Today, in automated warehouses, 
mobile robots already autonomously move inventory pods or flat packages from one location to another. 
Finding low-cost paths for the robots in real-time is essential for the effectiveness of such systems. 
Multi-Agent Path Finding (MAPF) technologies
(see more details in our research on <a href="/mapf/">Foundations of MAPF</a>)
provide a promising solution for coordinating these robots.
However, to apply MAPF in this scenario, we need to address four challenges, namely 
how to assign tasks to agents, 
how to decompose the lifelong problem to one-shot MAPF problems and solve it efficiently,
how to handle robot dynamics and uncertainties during execution, and
how to design the warehouse layouts. 


## Combined Task and Path Planning

Automated warehousing systems need to continually assign delivery tasks and collision-free paths to robots 
in an online manner. Traditional task assignment algorithms ignore collisions among agents, 
which can generate task assignments that eventually lead to costly collision-free paths or even no collision-free paths.
We develop a variety of combined task and path planning algorithms with different properties
(e.g., optimal, bounded-suboptimal, complete, or capable of handling time-window constraints) that suit different scenarios.

{% include project-pubs.html keys="TangSoCS24,TangMRS23,HuangICAPS23,XuIROS22,ZhongICRA22,Haghani21,LiuAAMAS19,MaAAMAS17" %}


## Scalability and Solution Quality

<img src="/files/jiaoyangli/images/single-vs-mapf.png" style="float:left;width:250pt;padding:10px;"  alt="Single vs MAPF"/>
The principled way of solving this challenge is to develop more efficient and effective MAPF algorithms. 
More details can be found in our research on [Foundations of MAPF](/mapf/).

Additionally, MAPF is only the “one-shot” variant of the actual problem in the automated warehouses. 
Typically, after an agent reaches its goal location, it does not stop and wait there forever, 
which requires us to call MAPF solvers periodically to plan and replan in an online manner.
This is a challenge but also an important property that we can make use of when we develop MAPF algorithms.

<div class="research-highlight" markdown="1">
**Highlights.** Our [RHCR](/publications/LiAAAI21lifelong) algorithm produces high-quality solutions for **1,000 agents** (= **38.9% of the empty cells** on the map) in simulated warehouses.
The videos at the top of the page compare a traditional single-agent solver with RHCR for 800 agents on the same map,
and the figure on the left summarizes their throughput for different numbers of agents.

Our planner for the [2023 League of Robot Runners](/publications/JiangSoCS24), a competition sponsored by Amazon Robotics, **won first place**
and coordinates up to **10,000 agents with planning times under a second**.
The two videos below show two challenging instances from the competition.
Our follow-up work [SILLM](https://diligentpanda.github.io/SILLM/) further improves on it through imitation learning.
</div>

<div class="research-figure-row is-tiles" style="--cols:2">
  <figure>
    <div class="research-tile"><video data-src="/files/jiaoyangli/images/random-800agents-web.mp4" muted loop playsinline controls aria-label="800 agents on a 32x32 map"></video></div>
    <figcaption>800 agents on a 32x32 map with 819 empty cells</figcaption>
  </figure>
  <figure>
    <div class="research-tile"><video data-src="/files/jiaoyangli/images/warehouse-10kagents-web.mp4" muted loop playsinline controls aria-label="10,000 agents on a warehouse map"></video></div>
    <figcaption>10,000 agents on a 180x320 warehouse map</figcaption>
  </figure>
</div>

{% include project-pubs.html keys="Jiang2026MDPIBT,JiangICRA25,JiangSoCS24,WangICAPS24mapf3d,ChenAAAI24,LiAAAI21lifelong" ongoing=true %}


## Combined Planning and Execution

<video data-src="/files/jiaoyangli/images/warehouse-5x.mp4" muted loop playsinline aria-label="warehouse" style="float:left;width:200pt;padding:10px;"></video>
MAPF algorithms can find high-quality collision-free paths for automated warehousing 
under simplified assumptions about the robot dynamics. 
However, these simplifying assumptions pose challenging implementational issues 
since the robots cannot follow the paths precisely. 
Therefore, some recent research has focused on more complicated MAPF models to close the gap.
However, robot dynamics are complex and almost impossible to model perfectly.
We therefore study how to combine (task and path) planning with execution control from three perspectives,
namely what planning model works best in terms of maximizing final throughput and minimizing planning time,
how we overlap planning and execution to avoid robot idle time during replanning, 
and how we design effective execution policies that are robust to unmodeled robot dynamics and uncertainty.

See our [Multi-Robot Plan Execution](/execution/) page for more details.

{% include project-pubs.html keys="Yan2026WinkTPG,Yan2026SMART,YanICAPS26,SuAAAI26,JiangAAAI25,YanAAAI25,FengICAPS24,SuAAAI24,VaramballySoCS22" ongoing=true %}

## Environment Optimization for Multi-Robot Coordination
The environment that the robots navigate in significantly influences their coordination efficiency and effectiveness.
We study how to design good warehouse layouts to improve coordination efficiency,
and how to optimize virtual environments, such as guidance graphs, to further enhance the robots' performance.
See our [Environment Optimization for Multi-Agent Systems](/envopt/) page for more details.

{% include project-pubs.html keys="Luo2026SRA,Zhang2026MGGO,ZhangMRS25,ZangAAAI25,ZhangIJCAI24,ZhangNeurIPS23,ZhangIJCAI23" ongoing=true %}
