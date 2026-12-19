---
layout: about
title: about
permalink: /
subtitle: Department of Computer Science, University of Virginia

# profile:
  # align: right
  # image: prof_pic.jpg
  # image_circular: false # crops the image to make it circular

news: false # includes a list of news items
selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page
---

Hi! I am Haolin Liu, a final-year PhD student at the [University of Virginia](https://www.virginia.edu/), where I am fortunate to be advised by Prof. [Chen-Yu Wei](https://bahh723.github.io/). Prior to this, I received my bachelor’s degree in Computer Science from [ShanghaiTech University](https://www.shanghaitech.edu.cn/eng/), where I studied chemistry for 1.5 years before transitioning to computer science for 2.5 years. 

I am interested in developing principled and practical algorithms for **Reinforcement Learning (RL)**, and understanding their training dynamics. Recently, I mainly focus on agentic RL and RL theory.

- On the theoretical side,  I study unified principles for RL algorithm design and seek to characterize the minimal structure required for sample-efficient learning. My recent works ([ICLR 2026](https://arxiv.org/pdf/2510.08882), [COLT 2025](https://arxiv.org/pdf/2502.05974)) unifiy model-based and model-free RL in both stationary and non-stationary environments, and establishes several new learnability results.
- On the practical side, I aim to build self-improving LLM agents that can continually learn from interactions. Toward this goal, I am building new RL environments and algorithms for scalable long-horizon agent training.

I interned with the [Bytedance Seed Foundation Model](https://seed.bytedance.com/en/) team in San Jose, where I worked on environment development and algorithm design for agentic RL, contributing to [Seed 2.1](https://seed.bytedance.com/en/seed2_1). Previously, I interned at [Tencent Hunyuan](https://hy.tencent.ai/) (formerly Tencent AI Lab) in Seattle. I also have long-term research collaborations with [Google Research](https://research.google/).

<section style="margin: 1.5rem 0" aria-labelledby="research-blog-title">
  <h2 id="research-blog-title">Research Blog</h2>
  <div style="display: flex; flex-wrap: wrap; justify-content: space-between; align-items: baseline; gap: 0.25rem 1rem; margin-bottom: 0.5rem">
    <a
      style="font-weight: 700"
      href="https://app.notion.com/p/Beyond-Score-Centering-Reducing-More-Train-Inference-Mismatch-with-Inference-Features-428499cd97e1805c9bfcc29bad9c06f6?source=copy_link"
      >Beyond Score Centering: More Accurate Policy Gradients with Inference Features</a
    >
    <time style="white-space: nowrap; font-style: italic" datetime="2026-11">11/2026</time>
  </div>
  <p>
    We introduce Feature-SC, an extension of Score Centering (SC) for LLM RL that corrects LM head gradients using inference-time hidden representations.
    Feature-SC provably reduces more gradient bias from training-inference mismatch than SC. Initial experiments also show improved RL performance over SC.
  </p>
</section>
