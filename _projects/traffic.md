---
layout: research-area
title: "Intelligent Traffic Management"
permalink: /traffic/
updated: September 2022
share-description: "We aim to develop intelligent planning systems to coordinate trains, airplanes, autonomous vehicles, etc. on complex road networks under uncertainty."
---


<div id="wrapper" style="float: left; width: 25%; padding: 10px; text-align: center"> 
    <video data-src="/files/jiaoyangli/images/PSL-crosswalk-loop.mp4" muted loop playsinline aria-label="aim" style="max-height:150pt;"></video>
    <figcaption>Autonomous Intersection Management</figcaption>
</div>
<div id="wrapper" style="float: left; width: 34.8%; padding: 10px; text-align: center"> 
    <video data-src="/files/jiaoyangli/images/flatland.mp4" muted loop playsinline aria-label="flatland" style="max-height:150pt;"></video>
    <figcaption>Rail planning and replanning</figcaption>
</div>
<div id="wrapper" style="float: left; width: 40.2%; padding: 10px; text-align: center">
    <video data-src="/files/jiaoyangli/images/airport-2x.mp4" muted loop playsinline aria-label="airport" style="max-height:150pt;"></video>
    <figcaption>Airport surface coordination</figcaption>
</div>
<div style="clear:both;"></div>

MAPF can be used for traffic management for autonomous vehicle, trains, or airplanes. 
This can reduce traffic congestion, energy consumption, and air pollution. 
The main challenges of applying MAPF to traffic management systems are two-fold. 
First, the systems are neither perfect nor deterministic. 
For example, the environment might cause unexpected disturbances, 
the communication network might not be stable, 
the agents might have incomplete knowledge of the environment, 
and the agents might not be able to execute their deterministic MAPF plans perfectly. 
We need to take such uncertainties into account during path planning and generate robust plans. 
Second, the system needs to operate thousands of (or even more) agents in real-time, 
so extremely efficient MAPF algorithms are required.          

Highlights:
The MAPF-based software we developed for the NeurIPS'20 Flatland Challenge in [1] can plan collision-free paths for **more than 3000 agents** within a few minutes and
deliver deadlock-free actions **in real-time** during execution that are robust to unexpected delays. It outperformed all other solutions, including all reinforcement learning solutions, to **win the overall first place** in both rounds. A comparison of our solution with top reinforcement learning solutions can be found in [2].


<iframe style="display: block; max-width: 500px;"
    src="https://www.youtube.com/embed/Pw4GBL1UhPA"
    title="YouTube video player" frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen>
</iframe>

{% include project-pubs.html keys="LiICAPS21,Laurent21,LiAIAA19,LiAAAI23" %}
