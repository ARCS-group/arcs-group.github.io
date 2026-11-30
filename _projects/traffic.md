---
layout: research-area
title: "Intelligent Traffic Management"
permalink: /traffic/
updated: November 2026
pub-numbers: false
share-description: "We aim to develop intelligent planning systems to coordinate trains, airplanes, autonomous vehicles, etc. on complex road networks under uncertainty."
---


<div class="research-figure-row is-tiles">
  <figure>
    <div class="research-tile"><video data-src="/files/jiaoyangli/images/PSL-crosswalk-loop.mp4" muted loop playsinline aria-label="Autonomous vehicles crossing an intersection"></video></div>
    <figcaption>Autonomous Intersection Management</figcaption>
  </figure>
  <figure>
    <div class="research-tile"><video data-src="/files/jiaoyangli/images/flatland.mp4" muted loop playsinline aria-label="Trains moving on a rail network"></video></div>
    <figcaption>Rail planning and replanning</figcaption>
  </figure>
  <figure>
    <div class="research-tile"><video data-src="/files/jiaoyangli/images/airport-2x.mp4" muted loop playsinline aria-label="Airplanes taxiing on an airport surface"></video></div>
    <figcaption>Airport surface coordination</figcaption>
  </figure>
</div>

MAPF can be used for traffic management for autonomous vehicles, trains, and airplanes,
which can reduce traffic congestion, energy consumption, and air pollution.
The main challenges of applying MAPF to traffic management systems are twofold.
First, the systems are neither perfect nor deterministic.
For example, the environment might cause unexpected disturbances, 
the communication network might not be stable, 
the agents might have incomplete knowledge of the environment, 
and the agents might not be able to execute their deterministic MAPF plans perfectly. 
We need to take such uncertainties into account during path planning and generate robust plans. 
Second, the system needs to operate thousands of (or even more) agents in real-time, 
so extremely efficient MAPF algorithms are required.

<div class="research-highlight" markdown="1">
**Highlights.** Our [MAPF-based software](/publications/LiICAPS21) for the NeurIPS 2020 Flatland Challenge plans collision-free paths for **more than 3,000 trains** within a few minutes and
delivers deadlock-free actions **in real time** during execution that are robust to unexpected delays.
It outperformed all other solutions, including all reinforcement learning solutions, to **win first place overall** in both rounds.
The [competition report](/publications/Laurent21) compares our solution with the top reinforcement learning solutions.
</div>


<iframe style="display: block; max-width: 500px;"
    src="https://www.youtube.com/embed/Pw4GBL1UhPA"
    title="YouTube video player" frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen>
</iframe>

{% include project-pubs.html keys="YanRAL24,LiAAAI23,ChenSoCS22,LiICAPS21,Laurent21,LiAIAA19" %}
