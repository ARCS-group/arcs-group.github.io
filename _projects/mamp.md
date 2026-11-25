---
layout: research-area
title: "Planning for Complex Robot Teams"
permalink: /mamp/
updated: November 2026
section-dates: true
pub-numbers: false
share-description: "We aim to close the gap between the abstract agent models used by MAPF and the various complex robot models needed in the real world."
---


<div class="text-with-figure">
    <figure class="right-figure">
        <img src="/files/jiaoyangli/images/mixed-robot-team.png" style="width:150pt;"  alt="A team of robots with different shapes and capabilities"/>
    </figure>
    <p>
        Agents in MAPF are unrealistic and homogeneous, 
        in the sense that each agent occupies exactly one vertex at any timestep and 
        traverses exactly one edge or waits at its current vertex from one timestep to the next one. 
        In the real world, however, robots might be of different shapes, 
        have different kinematic constraints, and have different capabilities. 
        We therefore aim to close the gap 
        between the abstract agent models used by MAPF and the various complex robot models needed in the real world.
    </p>
</div>

---------------------

## From 2D Grid World to General Graphs with Different Robot Kinematics
<div class="research-figure-row is-tiles">
  <figure>
    <div class="research-tile"><img src="/files/jiaoyangli/images/arena.gif" loading="lazy" alt="Agents searching in a 2D space"/></div>
    <figcaption>Searching in a 2D space.</figcaption>
  </figure>
  <figure>
    <div class="research-tile"><video data-src="/files/jiaoyangli/images/3Dmaze.mp4" muted loop playsinline aria-label="Drones searching in a 3D maze"></video></div>
    <figcaption>Searching in a 3D space.</figcaption>
  </figure>
  <figure>
    <div class="research-tile"><video data-src="/files/jiaoyangli/images/bar.mp4" muted loop playsinline aria-label="Robotic arms planning in configuration space"></video></div>
    <figcaption>Searching in a high-dimensional space (i.e., configuration space).</figcaption>
  </figure>
</div>

The agents in MAPF navigate on a general graph, which gives us the flexibility of applying MAPF algorithms to robots in 2D, 3D, and even higher-dimensional space, such as mobile robots, drones, and robotic arms. 
The challenge is how to build such graphs and handle agents with different kinematics.

{% include project-pubs.html keys="ChenSoCS22,Chen22,ChenAAAI21robust,LiAAAI19large,ZhangSoCS22mutex" ongoing=true %}

---------------------

## From MAPF to Multi-Robot Motion Planning

<img src="/files/jiaoyangli/images/mapf-app-framework.png" style="float:right;width:350pt;padding:10px;"  alt="Hierarchical MAPF framework with single-agent planners and collision checkers"/>
Beyond directly reasoning over MAPF graphs in different spaces for various applications,
most MAPF planners can be viewed as hierarchical frameworks, as illustrated in the figure.
This perspective allows us to integrate MAPF algorithms with different single-agent motion planners and collision checkers,
enabling MAPF to address a broader class of Multi-Agent Motion Planning (MAMP) problems that incorporate robot dynamics.

We have developed MAPF-based MAMP planners that rely on the following types of single-agent planners:

* Sampling-based
* Optimization-based 
* Diffusion-based
* RL-based (although, technically, this is not necessarily for motion planning)

{% include project-pubs.html keys="VeerapaneniICRA26,ShaoulICLR25,WangAAAI25,YanAAAI25,YanRAL24,ShaoulICAPS24,ShaoulSoCS24,LiAAAI23,ChenAAAI21s2m2" ongoing=true %}

---------------------

## Multi-Robot Manipulation in Cluttered Spaces
<div class="research-figure-row">
  <figure>
    <video data-src="/files/yoraishaoul/gco-slalom.mp4" muted loop playsinline aria-label="Nine robots pushing four objects through a cluttered warehouse"></video>
    <figcaption>GCo: nine robots push four objects through clutter.</figcaption>
  </figure>
  <figure>
    <video data-src="/files/shuaizhou/lamp-teaser.mp4" muted loop playsinline aria-label="Robots moving boxes through a cluttered warehouse"></video>
    <figcaption>LAMP: long-horizon manipulation in dense clutter.</figcaption>
  </figure>
</div>

Multi-robot manipulation requires jointly reasoning about contacts, robot motions under coupled dynamics,
and collision avoidance, and this coupled space grows quickly with more robots, longer tasks, and denser clutter.

Our framework [GCo](https://gco-paper.github.io/) lets teams of robots push multiple objects through clutter:
a flow-matching generative model co-generates where robots make contact and how they move each object,
while a new anonymous multi-robot motion planner moves the robots at scale and assigns objects to target structures.

Our framework [LAMP](https://multi-robot-lamp.github.io/) searches over the full coupled object&ndash;robot space
with the help of a learned generative manipulation model, and a lazy variant enables real-time replanning.
LAMP solves long-horizon manipulation tasks in highly cluttered environments that prior methods cannot handle.

{% include project-pubs.html keys="ZhouIROS26,Shaoul25" ongoing=true %}

---------------------

## Multi-Arm Manipulation and Assembly
<video data-src="/files/jiaoyangli/images/lego-2x.mp4" muted loop playsinline aria-label="Two robot arms assembling a LEGO structure" style="float:right;width:200pt;padding-left:10px;"></video>
Teams of robotic arms can build structures faster and more flexibly than a single arm,
but they must coordinate closely: the arms share a crowded workspace,
parts must be installed in a valid order, and many steps need several arms to cooperate.
We develop task planning, motion planning, and execution methods for multi-arm teams,
from fast multi-arm motion planning to asynchronous planning and execution for cooperative LEGO assembly.
See our [Multi-Arm Assembly and Coordination](/arm/) page for details.

{% include project-pubs.html tags="arm" ongoing=true %}

---------------------

## Moving in Formation
<div class="research-figure-row is-tiles">
  <figure>
    <div class="research-tile"><video data-src="/files/jiaoyangli/images/formation-random-4x.mp4" muted loop playsinline aria-label="Robots moving in a random formation"></video></div>
  </figure>
  <figure>
    <div class="research-tile"><video data-src="/files/jiaoyangli/images/formation-tight-4x.mp4" muted loop playsinline aria-label="Robots moving in a tight formation"></video></div>
  </figure>
  <figure>
    <div class="research-tile"><video data-src="/files/jiaoyangli/images/formation-wide-4x.mp4" muted loop playsinline aria-label="Robots moving in a wide formation"></video></div>
  </figure>
</div>
Robots are sometimes required to move to their goal locations
while maintaining a desired formation (i.e., spatial pattern),
which can reduce the system cost and increase its robustness and efficiency. 

{% include project-pubs.html keys="LiAAMAS20" %}
