---
layout: default
title: "Research Areas"
permalink: /research/
share-description: "Our research focuses on developing fundamental algorithms that enable large teams of autonomous agents to accomplish collaborative tasks intelligently in dynamic environments."

# Each entry renders as one card. `url` is the area's overview page; the card's
# title and media link there, and its `updated:` date is shown on the card.
# `video` (optional .mp4) is shown instead of `image` when present. `links`
# (optional) lists extra links; external ones can set `updated:` here.
# `thumb` is a small still image used for the
# home-page tiles (falls back to `image`). `pub_tags` is a comma-separated list of
# publication tags (from _data/pubs) whose papers are listed under the card.
areas:
  - id: mapf
    url: /mapf/
    short: MAPF
    title: "Multi-Agent Path Finding (MAPF)"
    image: /files/jiaoyangli/images/mapf-demo.gif
    video: /files/jiaoyangli/images/mapf-demo.mp4
    thumb: /assets/img/research/mapf-demo.jpg
    alt: MAPF demo
    description: >-
      We aim to develop principled algorithms to solve challenging MAPF instances
      via a variety of AI and optimization technologies, such as
      constraint reasoning, heuristic search, stochastic local search, and machine learning.
    pub_tags: mapf

  - id: warehouse
    url: /warehouse/
    short: Warehouses
    title: "Coordination of Large Robot Teams in Automated Warehouses"
    image: /assets/img/research/warehouse-10kagents.jpg
    video: /files/jiaoyangli/images/warehouse-10kagents-web.mp4
    thumb: /assets/img/research/warehouse-10kagents.jpg
    alt: Thousands of robots moving in an automated warehouse
    description: >-
      We aim to combine task planning, path planning, and execution
      to coordinate thousands of mobile robots to fulfill delivery tasks in automated warehouses.
    pub_tags: warehouse

  - id: hetero
    url: /mamp/
    short: Heterogeneous Teams
    title: "Planning for Heterogeneous Robot Teams in Complex Tasks"
    image: /assets/img/research/gco-slalom.jpg
    video: /files/yoraishaoul/gco-slalom.mp4
    thumb: /assets/img/research/gco-slalom.jpg
    alt: Robots pushing objects through a cluttered warehouse
    description: >-
      Real robot teams mix robots with different shapes, dynamics, and capabilities,
      and their tasks go beyond moving to goal locations.
      We aim to extend MAPF to heterogeneous robot teams that coordinate their motions
      to accomplish complex tasks together, such as collaborative manipulation in clutter.
    pub_tags: mamp

  - id: arm
    url: /arm/
    short: Multi-Arm
    title: "Multi-Robotic-Arm Cooperative Manipulation"
    image: /files/jiaoyangli/images/bar.gif
    video: /files/jiaoyangli/images/bar.mp4
    thumb: /assets/img/research/bar.jpg
    alt: Multi-robotic-arm manipulation
    description: >-
      We aim to develop combined task planning, motion planning, and execution frameworks
      to jointly plan safe, low-cost plans
      for a team of robotic arms to perform cooperative manipulation and assembly.
    pub_tags: arm

  - id: envopt
    url: /envopt/
    short: Environment Optimization
    title: "Environment Optimization for Fostering Agent Collaboration"
    image: /files/jiaoyangli/images/envopt-overview.gif
    video: /files/jiaoyangli/images/envopt-overview.mp4
    thumb: /assets/img/research/envopt-overview.jpg
    alt: Environment optimization overview
    description: >-
      While traditional research in multi-agent systems focuses on improving agents' algorithms under fixed environmental settings,
      our team takes a complementary perspective: We aim to optimize the environment itself to enhance multi-agent performance.
    pub_tags: envopt-physical,envopt-virtual

  - id: execution
    url: /execution/
    short: Execution
    title: "From Plan to Reality: Robust Execution for Multi-Robot Systems"
    image: /files/jiaoyangli/images/sync-vs-async.gif
    video: /files/jiaoyangli/images/sync-vs-async.mp4
    thumb: /assets/img/research/sync-vs-async.jpg
    alt: Execution overview
    description: >-
      While state-of-the-art MAPF planners can generate collision-free paths for hundreds or even thousands of agents within seconds,
      they often overlook critical real-world factors, such as robot dynamics, timing constraints, and execution uncertainty.
      We aim to bridge this gap by developing a robust and safe multi-robot planning and execution framework
      that can reliably execute MAPF-generated plans, even when those plans are imperfect or subject to real-world disturbances.
    pub_tags: execution

  - id: traffic
    url: /traffic/
    short: Traffic Management
    title: "Intelligent Traffic Management"
    image: /files/jiaoyangli/images/PSL-crosswalk-loop.gif
    video: /files/jiaoyangli/images/PSL-crosswalk-loop.mp4
    thumb: /assets/img/research/PSL-crosswalk-loop.jpg
    alt: Autonomous vehicles crossing an intersection
    description: >-
      We aim to develop intelligent planning systems to coordinate
      trains, airplanes, autonomous vehicle, etc. on complex road networks under uncertainty.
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
      {% assign area_page = site.pages | where: "url", area.url | first %}
      <a class="research-area-media" href="{{ area.url }}" tabindex="-1" aria-hidden="true">
        {% if area.video %}
          <video data-src="{{ area.video }}" poster="{{ area.thumb }}" muted loop playsinline preload="none"
                 aria-label="{{ area.alt }}"></video>
        {% else %}
          <img src="{{ area.image }}" alt="{{ area.alt }}" loading="lazy" />
        {% endif %}
      </a>
      <div class="research-area-content">
        <p class="research-area-index">{% if forloop.index < 10 %}0{% endif %}{{ forloop.index }}{% if area_page.updated %}<span class="research-area-updated">Updated {{ area_page.updated }}</span>{% endif %}</p>
        <h2><a href="{{ area.url }}">{{ area.title }}</a></h2>
        <p>{{ area.description }}</p>
        {% if area.links %}
        <ul class="research-links">
          {% for link in area.links %}
          <li>
            <a href="{{ link.url }}">{{ link.label }}<i class="fa-solid fa-arrow-right" aria-hidden="true"></i></a>
            {% assign link_page_url = link.url | append: "/" %}
            {% assign link_page = site.pages | where: "url", link_page_url | first %}
            {% assign link_date = link_page.updated | default: link.updated %}
            {% if link_date %}<span class="research-link-date">Updated {{ link_date }}</span>{% endif %}
          </li>
          {% endfor %}
        </ul>
        {% endif %}
        {% include research-pubs.html tags=area.pub_tags %}
      </div>
    </section>
    {% endfor %}
  </div>
</div>

<script>
(function () {
  // Start each research video only when it scrolls near the screen.
  var videos = document.querySelectorAll('.research-area-media video[data-src]');
  function start(v) {
    v.src = v.getAttribute('data-src');
    v.removeAttribute('data-src');
    var p = v.play();
    if (p && p.catch) p.catch(function () {});
  }
  if (!('IntersectionObserver' in window)) { videos.forEach(start); return; }
  var io = new IntersectionObserver(function (entries) {
    entries.forEach(function (e) {
      if (e.isIntersecting) { io.unobserve(e.target); start(e.target); }
    });
  }, { rootMargin: '200px' });
  videos.forEach(function (v) { io.observe(v); });
})();
</script>
