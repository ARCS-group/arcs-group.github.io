---
layout: research-area
title: "Foundations of Multi-Agent Path Finding"
permalink: /mapf/
updated: November 2026
section-dates: true
pub-numbers: false
share-description: "We aim to develop principled algorithms to solve challenging MAPF instances via a variety of AI and optimization technologies, such as constraint reasoning, heuristic search, stochastic local search, and machine learning."
---

<video data-src="/files/jiaoyangli/images/mapf-demo.mp4" muted loop playsinline aria-label="Agents moving to their goals on a grid map" style="float:right;width:200pt;padding-left:10px;"></video>
Recent advances in robotics have laid the foundation for building large-scale multi-agent systems. 
A great deal of research has focused on coordinating agents to fulfill different types of tasks. 
We focus on one fundamental task&mdash;navigating
teams of agents in a shared environment to their goal locations 
without colliding with obstacles or other agents.

One well-studied abstract model for this problem is known as **Multi-Agent Path Finding (MAPF)**. 
It is defined on a general graph with given start and goal vertices for agents on this graph. 
Each agent is allowed to wait at its current vertex or 
move to an adjacent vertex from one discrete timestep to the next one. 
We are asked to find a path for each agent such that no two agents are at the same vertex or 
cross the same edge at any timestep (because this would result in a collision). 
The objective is to minimize the sum of the arrival times of all agents.

We push the limits of MAPF solving by developing a variety of AI and optimization techniques to 
systematically reason about the **collision-resolution space** of the problem. 
Our optimal, bounded-suboptimal, and suboptimal MAPF algorithms can find solutions for 
a few hundred, a thousand, and a few thousand agents, respectively, within just a minute. 
The diagram below summarizes the empirical performance of some of our MAPF algorithms (solid lines)
in comparison to some baseline MAPF algorithms (dashed lines).
Success rate is the percentage of MAPF instances solved within a runtime limit of one minute.
<figure class="research-figure">
  <img src="/files/jiaoyangli/images/benchmark.png" alt="Success rates of our MAPF algorithms and baselines as the number of agents grows"/>
</figure>
<details>
    <summary>Details of this experiment</summary>
    The experiments were conducted on AWS EC2 instances “m4.large” with a runtime of 1 minute. 
    The MAPF instances are the 25 instances in the &ldquo;random&rdquo; scenario on the map &ldquo;Paris_1_256&rdquo; 
    from <a href="https://movingai.com/benchmarks/mapf/index.html">the MAPF benchmark suite</a>. 
    The details of each MAPF algorithm are as follows.
    <ul>
    <li>
        A* is a vanilla A* algorithm that searches the joint-state space of the agents.
    </li>
    <li>
        CBS is from 
        <a href="https://ojs.aaai.org/index.php/AAAI/article/view/8140">[Sharon et al AAAI'12]</a>.
        Check out the code <a href="https://github.com/Jiaoyang-Li/CBSH2-RTC">here</a>.  
    </li>
    <li>
        ICBS is CBS with the conflict prioritization technique from 
        <a href="https://www.ijcai.org/Abstract/15/110">[Boyarski et al IJCAI'15]</a>.
        Check out the code <a href="https://github.com/Jiaoyang-Li/CBSH2-RTC">here</a>.  
    </li>
    <li>
        CBSH2-RTC is ICBS with 
        the WDG heuristic from <a href="/publications/LiIJCAI19">our IJCAI'19 paper</a>, 
        the RTC symmetry reasoning from <a href="/publications/LiAIJ21">our AIJ'21 paper</a>, and 
        the bypassing technique from <a href="https://www.ijcai.org/Abstract/15/110">[Boyarski et al IJCAI'15]</a>. 
        Check out the code <a href="https://github.com/Jiaoyang-Li/CBSH2-RTC">here</a>.  
    </li>
    <li>
        EECBS is the most advanced version of EECBS from 
        <a href="/publications/LiAAAI21eecbs">our AAAI'21 paper</a> plus SIPPS from 
        <a href="/publications/LiAAAI22">our AAAI'22 paper</a>.
        Check out the code <a href="https://github.com/Jiaoyang-Li/EECBS">here</a>.  
    </li>
    <li>
        PBS is PBS from <a href="/publications/MaAAAI19">our AAAI'19 paper</a> 
        plus SIPPS from <a href="/publications/LiAAAI22"> our AAAI'22 paper</a>.
        Check out the code <a href="https://github.com/Jiaoyang-Li/PBS">here</a>.  
    </li>
    <li>
        MAPF-LNS2 is from <a href="/publications/LiAAAI22"> our AAAI'22 paper</a>. 
        Check out the code <a href="https://github.com/Jiaoyang-Li/MAPF-LNS2">here</a>.  
    </li>
    </ul>
    In terms of solution quality of suboptimal algorithms, PBS finds very close-to-optimal solutions. 
    For instance, for 400 agents, PBS finds solutions 0.17% better than 
        EECBS(1.01) (which finds solutions provably at most 1% worse than optimal) on average. 
    For 800 agents, PBS finds solutions 0.31% better than EECBS(1.02) on average.
    MAPF-LNS2 finds close-to-optimal solutions. 
    For instance, for 2,500 agents, it finds solutions that are 32% worse than optimal on average.
    For 3,800 agents, it solves 2 instances with solutions 44% worse than optimal on average.

</details>

<!-- My research concentrates on developing AI techniques to bridge the gap between MAPF and real-world applications. My main contributions are summarized as follows: 
- Improving the scalability of MAPF algorithms:
  - Developing **symmetry reasoning** techniques to speed up optimal and bounded-suboptimal MAPF algorithms.
  - Introducing **heuristics** to conflict-based search to speed up optimal and bounded-suboptimal MAPF algorithms.
- Applying MAPF to various multi-agent systems:
  - Applying MAPF to **automated warehousing**.
  - Applying MAPF to **traffic management**.
  - Applying MAPF to multi-robot systems with **heterogeneous and nonholonomic robots**. -->

---------------------

## Learning Individual Policies for Agents
<img src="/files/rishiveerapaneni/thumbnails/2024_work_smarter.gif" loading="lazy" style="float:left;width:220pt;padding-right:10px;" alt="Hundreds of agents following learned policies on a city map"/>
Instead of planning all agents' paths with a central search algorithm,
we use machine learning to learn a policy that each agent runs to choose its own next move.
Such learned policies can be decentralized (each agent runs its own policy and communicates only with nearby agents),
fast (each step takes just one neural network inference), and still produce efficient paths.
We combine learned policies with heuristic search to make them more reliable,
scale them to warehouses with thousands of robots,
and train single policies that generalize across different maps and tasks.

<div class="research-highlight" markdown="1">
**Highlights.** Our scalable imitation-learning planner, [SILLM](https://diligentpanda.github.io/SILLM/), coordinates up to **10,000 agents**
and improves average throughput by **137.7%** and **16.0%** over the best learning-based and search-based baselines, respectively.
</div>

{% include project-pubs.html tags="mapf-policy" ongoing=true %}


---------------------

## Real-Time and Windowed MAPF
<img src="/files/rishiveerapaneni/thumbnails/2024_winc_mapf.png" style="float:left;width:280pt;padding-right:10px;" alt="Windowed MAPF with grouped agents and heuristic penalties"/>
Planning complete start-to-goal paths for every agent can take too long in practice.
Many real systems instead plan only a short horizon (a window) and replan as the agents move,
or must return a plan within a fixed time budget.
Such planners are fast and adapt to changes, but they can get stuck in deadlocks or livelocks.
We develop windowed and real-time MAPF methods with completeness guarantees,
as well as fast single-step planners built on PIBT that coordinate hundreds to thousands of agents within a second.

{% include project-pubs.html keys="VeerapaneniAAAI25,ZhangAAAI26,LiangSoCS25,Gandotra25,Jiang2026MDPIBT" ongoing=true %}


---------------------

## Large Neighborhood Search for MAPF
<figure class="research-figure" style="max-width:560px">
  <img src="/files/jiaoyangli/images/lns-framework.png" alt="Large Neighborhood Search framework for MAPF"/>
</figure>

Sometimes, we are interested in a good solution but not necessarily a proof of how good the solution is. 
Since providing optimality proofs is computationally expensive, 
we develop Large Neighborhood Search (LNS) algorithms 
that repeatedly replan paths for subsets of agents via prioritized planning. 
They give up optimality guarantees 
but find near-optimal solutions for thousands of agents in practice, 
solve 80% of the most challenging instances in the MAPF benchmark suite 
(while previously the best suboptimal algorithms solve at most 65%), and 
improve the solution quality by up to 36 times. 

{% include project-pubs.html keys="LiIJCAI21,LiAAAI22,LiICAPS21,HuangAAAI22,XuIROS22,LamICAPS23,TanSoCS25,JiangSoCS24" ongoing=true %}


---------------------

## Learning-Guided Planning
Machine Learning (ML) can complement the search algorithms and boost their performance 
by automatically discovering policies that are better than the hand-crafted ones and tailoring the randomized heuristics to the instances at hand.
Examples include learning priority orderings for prioritized planning,
as well as learning which subsets of agents to replan
and when to stop in LNS. 

{% include project-pubs.html keys="HuangAAAI22,ZhangSoCS22,WangAAAI25,TanSoCS25" ongoing=true %}


---------------------

## Heuristics for MAPF with Conflict-Based Search
<img src="/files/jiaoyangli/images/heuristics.png" title="heuristic graph" style="float:left;width:250pt;padding-right:10px;" alt="Conflict graph used to compute CBS heuristics"/>
Conflict-Based Search (CBS) and its enhancements are among the strongest algorithms for MAPF. 
However, existing variants of CBS do not use any heuristics that estimate future work.
Introducing admissible heuristics to guide the high-level search of CBS can significantly reduce the size of the CBS search tree and its runtime.
Introducing more informed but potentially inadmissible heuristics to guide the high-level search of bounded-suboptimal CBS with Explicit Estimation Search can further reduce the size of its search tree and its runtime.           

<div class="research-highlight" markdown="1">
**Highlights.** The addition of our admissible [WDG heuristics](/publications/LiIJCAI19) can 
reduce the number of expanded nodes and runtime of CBS by up to **a factor of 50** and 
thus can handle up to **3 times more agents** than possible before within one minute.
Our bounded-suboptimal MAPF algorithm [EECBS](/publications/LiAAAI21eecbs) can 
find solutions that are **provably at most 2% worse than optimal** with **1,000 agents** in one minute, 
while, on the same map, state-of-the-art optimal algorithms can handle at most 200 agents.
</div>

{% include project-pubs.html keys="FelnerICAPS18,LiIJCAI19,LiAAAI19large,ChanWoMAPF20,LiAAAI21eecbs,ChanAAAI22,TangIROS25decbs,ChanSoCS25" %}


---------------------

## Symmetry Reasoning for MAPF
<img src="/files/jiaoyangli/images/rectangle.png" title="rectangle symmetry" style="float:left;width:250pt;padding-right:10px;"  alt="Rectangle symmetry between two agents"/>
One reason MAPF problems are so hard to solve is a phenomenon called pairwise path symmetry, which occurs when two agents have many equivalent paths, all of which appear promising, but which are
pairwise incompatible because they result in a collision. 
The symmetry arises commonly in practice and can produce an exponential explosion in the space of possible collision resolutions, leading to unacceptable runtimes for current state-of-the-art MAPF algorithms that employ heuristic search, such as Conflict-Based Search (CBS).
To break symmetries, we propose a variety of constraint-based reasoning techniques to detect the symmetries as they arise and to efficiently eliminate, in a single branching step, all permutations of two currently assigned but pairwise incompatible paths.     
 
<div class="research-highlight" markdown="1">
**Highlights.** The addition of our [pairwise symmetry reasoning](/publications/LiAIJ21) can 
reduce the number of expanded nodes and runtime of the optimal algorithm CBS by up to **4 orders of magnitude** and 
thus can handle up to **30 times more agents** than possible before within one minute.
</div>

{% include project-pubs.html keys="LiAAAI19symmetry,LiICAPS20,LiAIJ21,ZhangICAPS20,SurynekPRIMA20,ZhangAIJ22,ChenAAAI21robust,ChenSoCS22,ZhangAAMAS22,LiAAAI21eecbs,ShenICAPS23" %}


---------------------

## Multi-Objective MAPF
In many applications, agents must trade off several objectives at once, such as travel time, energy, and risk.
Multi-objective MAPF asks for the Pareto frontier: the set of collision-free solutions
in which no objective can be improved without worsening another.
Because this frontier can be very large, we develop more efficient branching and cost-splitting schemes
for multi-objective CBS, as well as approximate algorithms that trade a bounded loss in solution quality
for much faster search.

{% include project-pubs.html keys="RenICAPS23,GeICAPS23,WangICAPS24momapf" %}


---------------------

## Other Directions in MAPF
**Strategic agents.** When agents are self-interested, they may misreport their goals to obtain better paths.
We design [scalable mechanisms](/publications/FriedrichIJCAI24) that keep agents truthful while still using fast approximate MAPF solvers.

**Evaluating MAPF algorithms.** Fixed, human-designed benchmark maps can miss failure cases
and bias comparisons between algorithms.
Our framework [QD-MAPPER](https://airtclick.github.io/qdmapper/) uses quality-diversity search to automatically generate diverse benchmark maps
that evaluate MAPF algorithms more thoroughly.

{% include project-pubs.html keys="QianAAMAS26,FriedrichIJCAI24,AtzmonAIJ23,LeetAAAI22,ZhangHPLAN21,AtzmonIJCAI20,MaIJCAI18" %}

<!-- Other methods: incremental CBS -->
