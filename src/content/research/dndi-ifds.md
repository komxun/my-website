---
title: "Multi-Agent Path Planning in Dynamic Environment with Communication Disruptions"
description: "This research proposes a cooperative multi-agent path planning strategy that integrates DNDI-based leader–follower formation control with IFDS-based obstacle avoidance. The approach enables agents to navigate static and dynamic environments while maintaining safe separation, even without inter-agent communication."
area: "Multi-Agent Systems"
date: 2025-07-01
status: "completed"
tags: ["swarm", "multi-agent", "coordination"]
venue: "IEEE, International Conference on Control, Automation and Diagnosis (ICCAD), 2025"
authors: ["K. Tamanakijprasart", "A. Collaborator"]
paperUrl: "https://ieeexplore.ieee.org/document/11099262"
pdf: "/papers/2025_ICCAD_Komsun_Camera_Ready_v99.pdf"
doi: "10.1109/ICCAD64771.2025.11099262"
cover:
  src: "/images/research/dndi.png"
  alt: "Simulated UAV swarm maintaining a formation"
featured: true
order: 2
---

## Overview
<div class="video-embed">
<iframe width="1275" height="717" src="https://www.youtube.com/embed/RZYBFZPbbAY" title="Adaptive UAVs Formation Flying | Collaborative Collision Avoidance &amp; Split–Rejoin" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

This research proposes a cooperative multi-agent path planning strategy that integrates DNDI-based leader–follower formation control with IFDS-based obstacle avoidance. The approach enables agents to navigate static and dynamic environments while maintaining safe separation, even without inter-agent communication.

## Key questions

- How do we guarantee **collision-free** formations as swarm size scales?
- What communication topologies balance robustness against bandwidth?
- Can local rules produce globally optimal coverage?

## Approach

We combine DNDI-based leader–follower formation control with IFDS-based obstacle avoidance to enable agents to navigate static and dynamic environments while maintaining safe separation, even without inter-agent communication.

