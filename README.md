# Hello-Adachi
**Cute Robot Girl Project**

I'm going to build a cute robot girl.

This repository is where I keep notes, ideas, and experiments related to the mechatronics, control systems, and AI technologies that may be useful for the project.


**What I'm Interested In**

Recently, I've been particularly interested in two topics.

The first is energy-efficient humanoid locomotion. I'm fascinated by the ideas presented in "BirdBot achieves energy-efficient gait with minimal control using avian-inspired leg clutching" and I would like to explore whether similar mechanisms can be applied to humanoid robots. My goal is to create legs that are both energy-efficient and capable of moving as freely and naturally as humans do.

The second is reinforcement learning inspired by the way animals seem to learn through observation and empathy.

One idea I have is a system where Robot B observes Robot A through vision and sound, then tries to reconstruct Robot A's sensory experiences inside its own internal model. By doing so, Robot B may be able to estimate action values similar to those of Robot A and learn skills from observation.

My intuition is that if Robot B understands the relationship between motor commands and sensory feedback, it may eventually learn to walk simply by watching another robot walk, rather than relying entirely on trial-and-error learning.

Of course, this is still just an idea, and there may already be research that addresses similar problems in different ways. I am still learning the fundamentals of robotics and machine learning, so I would be grateful for any feedback, criticism, or references to related work.

I had an AI handle the editing and translation, so it might not come across clearly.
I hope it gets across well…

**Keywords**

Humanoid Robotics • Legged Locomotion • BirdBot • Reinforcement Learning • Imitation Learning • Observational Learning • Embodied Intelligence

## Repository Structure

```text
/
├── README.md
├── docs/
│   ├── research-goals.md      # 目標・未解決の問い
│   ├── glossary.md            # 用語集
│   └── safety.md              # 実機実験の安全方針
├── research/
│   ├── literature/
│   │   ├── locomotion.md      # BirdBot、歩行、受動機構
│   │   └── learning.md        # 模倣学習、強化学習など
│   └── notes/                 # 論文やアイデアのメモ
├── design/
│   ├── mechanisms/            # 脚機構、CAD、部品表
│   └── system.md              # センサー・アクチュエーター構成
├── experiments/
│   └── YYYY-MM-DD-name/
│       ├── README.md          # 仮説、条件、結果
│       └── config.yaml
├── src/
│   ├── control/               # 制御・歩行
│   └── learning/              # 模倣学習・強化学習
├── tests/
└── data/
    └── README.md              # データの入手方法・形式（実データは必要に応じて別管理）
```

`YYYY-MM-DD-name/` is a naming pattern for future experiments, not an experiment
that has already been run. This structure is a starting point, not a commitment
to a particular implementation. See [research goals](docs/research-goals.md) and
[experiment notes](experiments/README.md) to get started.
