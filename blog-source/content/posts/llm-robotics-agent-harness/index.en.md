---
title: "LLM4Robotics"
date: 2026-11-15
lastmod: 2026-11-15
draft: false
layout: videomimic
kicker: "BLOG / EMBODIED AI"
subtitle: "Post-Training in Harness"
description: "From LLMs and agent harnesses to robotics harnesses: post-training, agentic RL and efficiency for embodied tasks."
authors: "Shutong Liu"
author: "Shutong Liu"
ShowToc: true
TocOpen: true
---

## From LLM to Agent

Recently, large models such as Astra and Fable5.2 have exhibited fine-grained control over robotic tasks along with strong reasoning and generalization. An LLM is a model that has been scaled up: its zero-shot generalization and in-context learning naturally provide the kind of scaling-driven ICL generalization that today's embodied models do not yet fully possess. Once we treat embodied tasks as a downstream domain of the LLM, much of what was learned in LLM and agentic AI over the past year or two can be reused.

As LLMs have grown increasingly adept at natural language, external tool calling, memory frameworks, and the management of complex context systems have unlocked enormous potential for executing tasks in the real world. They have gradually matured into agents, along with the notion of the agent harness that is now widely discussed. The major foundation-model labs have by and large each released a harness framework for their own coding agent. A coding agent is not limited to coding: with coding as the interface, it can in principle solve any task that takes place on a computer. As the visual capabilities of VLMs keep improving, computer-use agents have been developing, and coding and visual capabilities keep maturing in this setting and reinforcing each other.

An LLM's training has to fit its harness. After pre-training provides the foundational priors, doing RL-based post-training on top of the harness (the LLM's agent harness, that is) in all kinds of environments brings greater gains. Post-training is a resource-consuming business, and in practice it places high demands on time and compute. This has of course given rise to many post-training methods, many of which center on how to be more efficient. My personal feeling is that, compared with RL, the gains from SFT could arguably be handled in pre-training or middle-training instead.

## LLM4Robotics

Treat robotics tasks as a domain of the foundation model. Naturally, the first thing we want is for the model to have a prior understanding of physical space (which may of course come from language, from vision, from latent representations, and so on). Then, a model that can output natural language can naturally also control how a robot's joint angles change and how it moves. This is a natural idea, and there has been work exploring it since early on; the strong performance of recent o/a foundation models on these tasks has brought it more attention.

Following the LLM-to-agent paradigm, we can give the foundation model a robotics environment and tool interfaces and have it carry out tasks. There are many ways to execute, at different granularities and levels: through coding, for example, or by directly calling a VLA policy. The output target can likewise be an EEF position, an action chunk, and so on. The robotics community calls this the robot harness. So there are in fact two notions of harness here. In my view, the latter is mainly about providing external robotics interfaces on top of the agent's original harness. That is to say, when you use Codex to do robotics, what you need are the capabilities Codex brings to the LLM, such as tool calling, long-horizon tasks, memory and context compression, not just a chat model. The robotics harness, on the other hand, is specific to robotics tasks: the environments, interfaces and functions it provides for the LLM agent. For now it is more external, and can be injected directly into the agent's workspace. In the future, the major labs could internalize it and integrate it into their own agent frameworks, just as, by analogy, agents today come with built-in browser-use, computer-use and similar capabilities.

## Post-Training 4 Robotics

An LLM's training has to adapt to the environment it works in. This is what it means for each model to be best suited to its own harness: model A is RL-trained on harness A, so its tool calls may run longer and be better suited to complex tasks; move it to harness B and it may no longer manage as many rounds of tool calls and thinking. This kind of LLM post-training is very mature in industry, and we are especially interested in agentic RL, a class of long-horizon tasks. It is highly relevant and practical, and it involves many problems of sparse reward signals, data sampling and training efficiency.

A natural idea is to post-train the foundation model in embodied simulation environments to improve its performance on robotics tasks. Several works have already done something along these lines: CaP-X, AgenticRoboRL, and, more recently, Training Reasoning Models in Simulation to Natively Use Real Robots from Prof. Song Han's group.

<div class="vm-resource-links" aria-label="Paper links">
  <span class="vm-resource-links-title">Links</span>
  <a href="https://capgym.github.io/" target="_blank" rel="noopener"><span class="vm-resource-link-label">CaP-X</span><span class="vm-resource-link-url">https://capgym.github.io/</span></a>
  <a href="https://xinxinliu-ai.github.io/AgenticRoboRL/" target="_blank" rel="noopener"><span class="vm-resource-link-label">AgenticRoboRL</span><span class="vm-resource-link-url">https://xinxinliu-ai.github.io/AgenticRoboRL/</span></a>
  <a href="https://mit-han-lab.github.io/pear-blog/" target="_blank" rel="noopener"><span class="vm-resource-link-label">PEAR</span><span class="vm-resource-link-url">https://mit-han-lab.github.io/pear-blog/</span></a>
</div>

## Related Work: LLM Post-Training for Robotics

### CaP-X: RL Post-Training for Code-as-Policy

<div class="vm-resource-links" aria-label="CaP-X links">
  <span class="vm-resource-links-title">Links</span>
  <a href="https://capgym.github.io/" target="_blank" rel="noopener"><span class="vm-resource-link-label">Project</span><span class="vm-resource-link-url">https://capgym.github.io/</span></a>
</div>

{{< figure src="https://raw.githubusercontent.com/shutongliu-dev/shutongliu-dev.github.io/main/assets/images/blog/capx-overview.png" alt="CaP-Agent0 overview showing parallel coding agents, generated robot code, visual feedback, and the robot environment" caption="CaP-Agent0 and the code execution loop used by CaP-X." >}}

CaP-X's RL loop is fairly direct: Qwen2.5-Coder-7B generates robot control code, CaP-Gym executes the code and returns an environment reward for whether the task is completed, and CaP-RL then updates the model with GRPO. The action being trained is not a joint angle but an executable Python program, so every rollout involves code generation, execution and environment feedback.

During RL training the authors mainly use a privileged, state-based API. This API supplies the ground-truth position, pose and mask of each object directly from the simulator, so the model does not need to estimate them visually from RGB-D images first. Perception and control errors can therefore be set aside for the time being, which makes the task reward easier to attribute. The privileged information is used only for training; after training, the model is still tested with APIs that carry real perception noise, and on a real robot. The reported results show the average success rate in simulation rising from 20% to 72%, and on a real Franka robot, cube lifting and cube stacking reaching 84% and 76% respectively. This indicates that what RL optimizes is the order of operations, the tool calls and the geometric computation in the code, rather than a single low-level policy.

### AgenticRoboRL: Bringing Coding-Agent Post-Training to the Robotics Harness

<div class="vm-resource-links" aria-label="AgenticRoboRL links">
  <span class="vm-resource-links-title">Links</span>
  <a href="https://xinxinliu-ai.github.io/AgenticRoboRL/" target="_blank" rel="noopener"><span class="vm-resource-link-label">Project</span><span class="vm-resource-link-url">https://xinxinliu-ai.github.io/AgenticRoboRL/</span></a>
  <a href="https://arxiv.org/abs/2610.28589" target="_blank" rel="noopener"><span class="vm-resource-link-label">Paper</span><span class="vm-resource-link-url">https://arxiv.org/abs/2610.28589</span></a>
</div>

{{< figure src="https://raw.githubusercontent.com/shutongliu-dev/shutongliu-dev.github.io/main/assets/images/blog/agenticroborl-overview.png" alt="AgenticRoboRL overview showing a robot planner, robot harness, SFT, planner rollouts, and LIBERO-PRO results" caption="AgenticRoboRL: planner post-training across robot harnesses." >}}

AgenticRoboRL focuses on connecting rollouts from different harnesses to the same RL training pipeline. RPent's planner calls frozen VLA skills through tool calls, while CaP-X's planner generates control code, but during training a proxy in both cases records the prompt, tokens and log-probabilities of every model call, and an adapter then aligns them with the final outcome of the episode.

Training has two steps, SFT and multi-turn RL. SFT first supplies successful trajectories as a cold start; once in RL, the same group uses the same task and initial state, and different samples yield multiple episodes. A terminal success reward is then used to compute a leave-one-out advantage, which updates the selected model responses within each episode. This requires no additional value model and no changes to the VLA, the motion tools or the code executor.

On LIBERO-PRO, the 9B planner improves from 18.1% to 71.0% without using external memory. What is really worth noting here is that the unit of RL training is not some low-level action but a sequence of model calls within a long-horizon episode; the harness only provides the rollout and the outcome, and it is the planner that is being optimized.

### Training Reasoning Models in Simulation to Natively Use Real Robots: Robot-Use RL

<div class="vm-resource-links" aria-label="PEAR links">
  <span class="vm-resource-links-title">Links</span>
  <a href="https://mit-han-lab.github.io/pear-blog/" target="_blank" rel="noopener"><span class="vm-resource-link-label">Project</span><span class="vm-resource-link-url">https://mit-han-lab.github.io/pear-blog/</span></a>
  <a href="https://mit-han-lab.github.io/pear-blog/paper.pdf" target="_blank" rel="noopener"><span class="vm-resource-link-label">Paper</span><span class="vm-resource-link-url">https://mit-han-lab.github.io/pear-blog/paper.pdf</span></a>
  <a href="https://github.com/mit-han-lab/pear" target="_blank" rel="noopener"><span class="vm-resource-link-label">Code</span><span class="vm-resource-link-url">https://github.com/mit-han-lab/pear</span></a>
</div>

{{< figure src="https://raw.githubusercontent.com/shutongliu-dev/shutongliu-dev.github.io/main/assets/images/blog/pear-overview.png" alt="PEAR overview showing robot-use RL in simulation, reward training, and real-world deployment" caption="PEAR: robot-use RL in simulation and transfer to a real robot." >}}

PEAR adopts robot-use RL: the model observes camera images and the robot state and outputs the next end-effector pose; IK and the controller execute the action, and the new observation is added back to the context. Each episode consists of multiple rounds of observe, reason, act and execute, and the final reward is only task success or failure.

It uses no demonstrations: Qwen3.8-27B is trained with GRPO directly in simulation. Rollouts within a group share the task and the initial state, and an episode-level binary reward is used to compute a group-normalized advantage; if every rollout in a group succeeds or every one fails, the group is filtered out and resampled. Since the base model's initial success rate on complex tasks is close to zero, the authors further apply a curriculum, first training on the LIBERO tasks that carry a learning signal before adding LIBERO-Long and RoboDojo.

Success on LIBERO improves from 1.6% to 74.4%, and the model reaches 60% on a real dual-arm robot without any real-robot training data. It must be stressed, however, that these pure-RL results rest on a very high compute cost: the paper reports roughly 50,000 H100-equivalent GPU-hours in total. PEAR also builds long-context rollouts, prefix caching, asynchronous sampling and dynamic sampling into its training system, because what really consumes resources here is not the single-step update but the repeated rollouts of long-horizon episodes. It demonstrates a path to training a reasoning model to do robot-use directly from the final task reward.

## What's Next

Small models, such as the 8–9B Qwen-VL models that are common in university labs, perform very poorly on simulation tasks out of the box and basically cannot complete a single task within a limited time. This is where SFT plays a role in the cold-start stage: it lets the model first learn basic tool calling and the order of operations before moving on to RL exploration. But PEAR also shows that SFT is not an absolute prerequisite: if the model itself has strong enough priors in reasoning, coding and vision, then together with a curriculum, RL can obtain useful signals starting from a near-zero success rate. The latter calls for a larger model, more careful task selection and more compute.

Some questions that remain worth attention:

1. Efficiency. A full robotics-agent episode may contain dozens of rounds of images, reasoning, tool calls and environment execution, so the sampling cost is far higher than in ordinary single-turn RL. Going forward, we need to do task selection, curricula, parallel rollouts, trajectory reuse and long-context caching at the same time. Real scaling is also not just about making the model parameters bigger; it also includes how many environments each model gets to see, how many attempts it makes, and whether those attempts can be reliably turned into training signals. On the other hand, RL training itself may also help the model complete tasks with shorter chains of thought. This can be designed into the reward, and it gives us a route toward lower-latency LLM control of robotics.

2. Reward and credit assignment. The most common set-up in simulation is the RLVR paradigm of a binary reward on final task success, yet a failed trajectory may contain correct visual understanding, correct planning and a single failed control action. If the same advantage is spread evenly over all reasoning tokens, action tokens and interaction rounds, the learning signal becomes very coarse. Finer-grained subtask rewards, process rewards and token-level credit assignment are all worth exploring, and so is separating the responsibility of reasoning tokens from that of action tokens in a failure. A key problem for agentic-RL algorithms is how to route sparse environmental outcomes back to the key decisions in a long-horizon trajectory.

3. Some theoretical questions. What capabilities does a model actually need in order to do robotics? How much of physical understanding and spatial reasoning is already there in the foundation model? Beyond activating abilities that the foundation model already has, what else does RL bring? And how should the mix of post-training be proportioned so as not to damage the foundation model's core abilities?

From an industry standpoint, scaling post-training for robotics tasks is very much worth doing. Simulation naturally provides abundant and suitable environments and rewards, supporting large-scale, parallelizable RL exploration. This post-training is not only about the model itself; it should, I believe, let the model and its harness fit each other closely, with the model continually strengthening itself in the environment. We have done an excellent job of solving coding, mathematical proofs, computer-use and more in the past, and for robotics, I look forward to our past experience combining with new knowledge and new settings to bear fruit as well.

## References

```bibtex
@inproceedings{fu2026capx,
  title     = {CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation},
  author    = {Fu, Letian and Yu, Justin and El-Refai, Karim and Kou, Ethan and Xue, Haoru and Huang, Huang and Xiao, Wenli and Fei-Fei, Li and Shi, Guanya and Wu, Jiajun and Sastry, S. Shankar and Zhu, Yuke and Goldberg, Ken and Fan, Linxi},
  booktitle = {Proceedings of the 43rd International Conference on Machine Learning},
  year      = {2026},
  url       = {https://proceedings.mlr.press/v306/fu26u.html}
}

@article{liu2026agenticroborl,
  title   = {AgenticRoboRL: Bringing Coding-Agent Post-Training to Agentic Robotics},
  author  = {Liu, Xinxin and Xu, Bingxin and Bao, Wenrui and Li, Ming and Bao, Wentao and Chen, Chen and Shang, Yuzhang},
  journal = {arXiv preprint arXiv:2610.28589},
  year    = {2026},
  url     = {https://arxiv.org/abs/2610.28589}
}

@article{tang2026robotuse,
  title   = {Training Reasoning Models in Simulation to Natively Use Real Robots},
  author  = {Tang, Jiaming and Zhang, Zhuoyang and Guo, Junxian and Zhao, Fangzhou and Zhao, Yilong and Li, Zekai and Li, Xingyang and Zhao, Yuyang and Bian, Song and Liu, Zhijian and Han, Song},
  journal = {Preprint},
  year    = {2026},
  url     = {https://mit-han-lab.github.io/pear-blog/}
}
```

## Cite

If this article helps your work, feel free to cite it with the BibTeX below.

{{< cite >}}
```bibtex
@misc{liu2026llm4robotics,
  title        = {{LLM4Robotics}: Post-Training in Harness},
  author       = {Liu, Shutong},
  year         = {2026},
  month        = nov,
  howpublished = {Blog post},
  url          = {https://shutongliu-dev.github.io/blog/posts/llm-robotics-agent-harness/}
}
```
{{< /cite >}}
