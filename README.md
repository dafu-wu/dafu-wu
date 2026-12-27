# Chengyi Wu

**AI Infrastructure Engineer**  

Building **large-scale AI infrastructure** for systems that train, reason, and improve themselves — from GPU clusters and distributed training to post-training and Agentic RL.

[![GitHub](https://img.shields.io/badge/GitHub-dafu--wu-181717?style=flat-square&logo=github)](https://github.com/dafu-wu)
![AI Infrastructure](https://img.shields.io/badge/AI-Infrastructure-blue?style=flat-square)
![Distributed Training](https://img.shields.io/badge/Distributed-Training-orange?style=flat-square)
![Agentic RL](https://img.shields.io/badge/Agentic-RL-purple?style=flat-square)

<img width="38%" align="right" alt="AI Infrastructure" src="https://raw.githubusercontent.com/onimur/.github/master/.resources/git-header.svg" />

I designed a **multi-cluster, multi-tenant scheduler** that lets research teams share five GPU clusters. Now I’m building a **post-training platform** to make training recipes just as easy to share.  [Volcano Reviewer](https://github.com/volcano-sh/volcano/blob/master/pkg/scheduler/plugins/OWNERS)

When designing the Python API, I ask whether another team can adapt a recipe to their own data and GPUs, run the experiment, and evaluate the result without help from the original authors.

<br clear="right"/>

## Agentic RL and distributed training

I build sandboxes for training computer-use agents. My [E2B backend for OSWorld](https://github.com/xlang-ai/OSWorld/pull/564) runs tasks on isolated Ubuntu desktops.

In [verl](https://github.com/verl-project/verl/pull/6456), I fixed an out-of-memory error when switching from vLLM rollouts to FSDP training. In [NeMo RL](https://github.com/NVIDIA-NeMo/RL/pull/3419), I resolved a hang when aggregating MoE metrics across pipeline stages.

## Questions I’m exploring

- How should an RL system split GPU time between rollouts and training as episode lengths vary?
- After a failed evaluation, how can an agent decide which experiment is worth the next GPU-hour?
