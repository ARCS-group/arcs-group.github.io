---
layout: research-area
title: "Multi-Arm Assembly and Coordination"
permalink: /arm/
updated: November 2026
section-dates: true
pub-numbers: false
share-description: "We aim to develop combined task planning, motion planning, and execution frameworks to jointly plan safe, low-cost plans for a team of robotic arms to perform cooperative manipulation and assembly."
---


Multi-robot assembly systems are becoming increasingly appealing in manufacturing
due to their ability to automatically, flexibly, and quickly construct desired structural designs.
However, effectively planning for these systems in a manner
that ensures each robot is simultaneously productive, and not idle, is challenging due to
(1) the close proximity that the robots must operate in to manipulate the structure,
(2) the inherent structural partial orderings on when each part can be installed, and
(3) the various types of tasks that need to be done cooperatively among multiple robots.
We therefore develop motion planning, task planning, and execution methods for teams of robotic arms.

---------------------

## Multi-Arm Motion Planning
<div class="research-figure-row is-tiles">
  <figure>
    <div class="research-tile"><video data-src="/files/yoraishaoul/mramp.mp4" muted loop playsinline aria-label="Several robot arms moving in a shared workspace"></video></div>
    <figcaption>Conflict-based search for multiple arms.</figcaption>
  </figure>
  <figure>
    <div class="research-tile"><video data-src="/files/philiphuang/vamp-mr.mp4" muted loop playsinline aria-label="Robot arms moving with near real-time planned motions"></video></div>
    <figcaption>VAMP-MR: near real-time multi-arm planning.</figcaption>
  </figure>
  <figure>
    <div class="research-tile"><video data-src="/files/philiphuang/cuarms.mp4" muted loop playsinline aria-label="Several robot arms spot welding a frame together"></video></div>
    <figcaption>cuArms: GPU-accelerated multi-arm spot welding.</figcaption>
  </figure>
</div>

Planning collision-free motions for several arms at once is hard:
the composite configuration space is high-dimensional, the arms work close together,
and collision checking dominates the planning time.
We adapt MAPF algorithms such as Conflict-Based Search to robotic arms,
[reusing their repetitive and incremental planning effort](https://x-cbs.github.io/) to make them tractable
and [enabling arbitrary constraints with bounded suboptimality](/publications/ShaoulSoCS24) so that domain knowledge can prune the search.
Our [VAMP-MR](https://vamp-mr.github.io/vamp-mr/) planners use vectorized collision checking
to achieve up to two orders of magnitude speedup and near real-time motion generation.
Our [cuArms](https://cuarms.github.io/) planner co-designs conflict-based search with GPU parallelism,
using reusable roadmaps for individual arms and a lazy search to resolve conflicts and deadlocks,
and works with a high-level scheduler to jointly optimize task assignment, schedules, and motions,
finding real-time initial solutions that improve over time.
We also [benchmark shortcutting techniques](https://philip-huang.github.io/mr-shortcut/) that smooth multi-arm motions,
and [ground learned multi-hand manipulation policies](https://omcbsa.github.io/) onto physical multi-arm robots.

{% include project-pubs.html keys="Huang2026cuArms,HuangIROS26VAMPMR,ShaoulSoCS26,HuangIROS25,ShaoulICAPS24,ShaoulSoCS24" ongoing=true %}

---------------------

## Task Planning and Execution for Cooperative Assembly
<div class="research-figure-row is-tiles">
  <figure>
    <div class="research-tile"><video data-src="/files/philiphuang/apex.mp4" muted loop playsinline aria-label="Robot arms cooperatively assembling a LEGO structure"></video></div>
    <figcaption>APEX-MR: asynchronous cooperative assembly.</figcaption>
  </figure>
  <figure>
    <div class="research-tile"><video data-src="/files/philiphuang/prompt-to-product.mp4" muted loop playsinline aria-label="Two robot arms building a LEGO design generated from a text prompt"></video></div>
    <figcaption>Prompt-to-Product: from a text prompt to a LEGO build.</figcaption>
  </figure>
  <figure>
    <div class="research-tile"><video data-src="/files/jiaoyangli/images/lego-2x.mp4" muted loop playsinline aria-label="Two robot arms assembling LEGO"></video></div>
    <figcaption>Dual-arm LEGO assembly.</figcaption>
  </figure>
</div>

Beyond moving safely, the arms must decide who installs which part and when.
Our [task and motion planning framework](/publications/Chen22) uses Mixed-Integer Linear Programs
to allocate robots to tasks subject to precedence constraints and plans their motions to assemble complex spatial structures with low makespan.
Our [APEX-MR](https://intelligent-control-lab.github.io/APEX-MR/) framework post-processes multi-robot task and motion plans
so that the robots can execute them asynchronously and robustly under uncertainty, for example in cooperative LEGO assembly.
Building on this, [Prompt-to-Product](https://prompt2product.github.io/) turns a natural-language prompt into a physically buildable
LEGO design and constructs it with a bimanual robot system.

{% include project-pubs.html keys="LiuRAM26,HuangRSS25,ZhangAR23,ZhangCASE22,Chen22" ongoing=true %}
