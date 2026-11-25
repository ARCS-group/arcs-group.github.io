---
layout: default
title: "Research Areas"
permalink: /research/

# Each entry renders as one card. `pub_tags` is a comma-separated list of
# publication tags (from _data/pubs) whose papers are listed under the card.
areas:
  - id: mapf
    short: MAPF
    title: "Multi-Agent Path Finding (MAPF)"
    image: /files/jiaoyangli/images/mapf-demo.gif
    alt: MAPF demo
    description: >-
      We aim to develop principled algorithms to solve challenging MAPF instances
      via a variety of AI and optimization technologies, such as
      constraint reasoning, heuristic search, stochastic local search, and machine learning.
    links:
      - label: Research overview on MAPF algorithms
        url: /mapf
        updated: September 2022
      - label: Research overview on generalizing MAPF for various multi-robot systems
        url: /mamp
        updated: May 2025
    pub_tags: mapf

  - id: warehouse
    short: Warehouses
    title: "Coordination of Large Robot Teams in Automated Warehouses"
    image: /files/jiaoyangli/images/warehouse-5x.gif
    alt: Automated warehouse robots
    description: >-
      We aim to combine task planning, path planning, and execution
      to coordinate thousands of mobile robots to fulfill delivery tasks in automated warehouses.
    links:
      - label: Research overview
        url: /warehouse
        updated: September 2022
    pub_tags: warehouse

  - id: arm
    short: Multi-Arm
    title: "Multi-Robotic-Arm Cooperative Manipulation"
    image: /files/jiaoyangli/images/bar.gif
    alt: Multi-robotic-arm manipulation
    description: >-
      We aim to develop combined task planning, motion planning, and execution frameworks
      to jointly plan safe, low-cost plans
      for a team of robotic arms to perform cooperative manipulation and assembly.
    links:
      - label: Dual-arm lego assembly
        url: https://intelligent-control-lab.github.io/APEX-MR/
        updated: January 2025
      - label: Research overview
        url: /arm
        updated: September 2022
    pub_tags: arm

  - id: envopt
    short: Environment Optimization
    title: "Environment Optimization for Fostering Agent Collaboration"
    image: /files/jiaoyangli/images/envopt-overview.gif
    alt: Environment optimization overview
    description: >-
      While traditional research in multi-agent systems focuses on improving agents' algorithms under fixed environmental settings,
      our team takes a complementary perspective: We aim to optimize the environment itself to enhance multi-agent performance.
    links:
      - label: Research overview
        url: /envopt
        updated: May 2025
    pub_tags: envopt-physical,envopt-virtual

  - id: execution
    short: Execution
    title: "From Plan to Reality: Robust Execution for Multi-Robot Systems"
    image: /files/jiaoyangli/images/sync-vs-async.gif
    alt: Execution overview
    description: >-
      While state-of-the-art MAPF planners can generate collision-free paths for hundreds or even thousands of agents within seconds,
      they often overlook critical real-world factors, such as robot dynamics, timing constraints, and execution uncertainty.
      We aim to bridge this gap by developing a robust and safe multi-robot planning and execution framework
      that can reliably execute MAPF-generated plans, even when those plans are imperfect or subject to real-world disturbances.
    links:
      - label: Research overview
        url: /execution
        updated: May 2025
    pub_tags: execution

  - id: traffic
    short: Traffic Management
    title: "Intelligent Traffic Management"
    image: /files/jiaoyangli/images/flatland.gif
    alt: Traffic management
    description: >-
      We aim to develop intelligent planning systems to coordinate
      trains, airplanes, autonomous vehicle, etc. on complex road networks under uncertainty.
    links:
      - label: Research overview
        url: /traffic
        updated: September 2022
    pub_tags: traffic
---

<!-- TODO: add sections on TPG, env opt, and learning-based MAPF -->

<div class="page-wrapper research-page">
  <header class="research-hero">
    <p class="research-eyebrow">ARCS Lab · Research</p>
    <h1>Research Areas</h1>
    <p class="research-lead">
      Our research focuses on developing fundamental algorithms that enable large teams of autonomous agents
      to accomplish collaborative tasks intelligently in dynamic environments.
    </p>
    <a class="research-poster" href="/files/jiaoyangli/ARCS-2024-Orientation-Poster.pdf">
      <i class="fa-regular fa-file-pdf" aria-hidden="true"></i>
      <span>
        <strong>Research summary poster</strong>
        <small>Updated August 2024</small>
      </span>
      <i class="fa-solid fa-arrow-right research-poster-arrow" aria-hidden="true"></i>
    </a>
  </header>

  <nav class="page-nav research-nav" aria-label="Research areas">
    {% for area in page.areas %}
      <a href="#{{ area.id }}">{{ area.short }}</a>
    {% endfor %}
  </nav>

  <div class="research-areas">
    {% for area in page.areas %}
    <section class="research-area" id="{{ area.id }}">
      <div class="research-area-media">
        <img src="{{ area.image }}" alt="{{ area.alt }}" loading="lazy" />
      </div>
      <div class="research-area-content">
        <p class="research-area-index">{% if forloop.index < 10 %}0{% endif %}{{ forloop.index }}</p>
        <h2>{{ area.title }}</h2>
        <p>{{ area.description }}</p>
        <ul class="research-links">
          {% for link in area.links %}
          <li>
            <a href="{{ link.url }}">{{ link.label }}<i class="fa-solid fa-arrow-right" aria-hidden="true"></i></a>
            <span class="research-link-date">Updated {{ link.updated }}</span>
          </li>
          {% endfor %}
        </ul>
        {% include research-pubs.html tags=area.pub_tags %}
      </div>
    </section>
    {% endfor %}
  </div>
</div>
