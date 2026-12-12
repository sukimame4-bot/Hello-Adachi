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
docs/                 Project goals, glossary, and safety notes
research/
  literature/         Notes on related work
  notes/              Open questions and research ideas
design/
  mechanisms/         Mechanical concepts and component notes
  system.md           Planned system overview
experiments/          Experiment plans, configurations, and results
src/
  control/            Robot control and locomotion code
  learning/           Imitation- and reinforcement-learning code
tests/                Automated tests
data/                 Dataset documentation (large data is stored separately)
```

The project is exploratory: these directories are starting points, not a
commitment to a particular implementation. See [research goals](docs/research-goals.md)
and [experiment notes](experiments/README.md) to get started.
