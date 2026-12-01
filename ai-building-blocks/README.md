# AI Security Path, Room 1: Building Blocks of AI (ML, Neural Networks, Deep Learning, LLMs)

🌐 **Language:** English | [العربية](README.ar.md)

> **Disclaimer:** This writeup documents a guided TryHackMe room that teaches AI fundamentals through short readings and interactive AI agents. It is a study writeup, not an attack guide. The room's flags are intentionally not included.

---

## 1. Objective

Before studying AI *security*, build a clear picture of how AI systems actually work:

1. How AI, machine learning (ML), deep learning (DL), and large language models (LLMs) relate to each other.
2. The four families of ML algorithms and when each one applies.
3. How a neural network turns raw input into a classification, layer by layer.
4. How an LLM is trained (pre-training, backpropagation, transformers and attention, RLHF).

## 2. Lab environment

| Item | Value |
|---|---|
| Platform | TryHackMe, in-browser |
| Interactive parts | A "Machine Learning Algorithms" mission agent, a "Train the Model (NEURON-1)" agent, and a NEURON-1 neural network visualiser |
| Tools | Browser only |

## 3. Concepts

### 3.1 AI, ML, and the ML lifecycle

**AI** is the broad field of getting machines to do tasks that normally need human reasoning, comprehension, problem-solving, or creativity. **ML** is the subfield where a system learns patterns from data instead of being hand-coded.

ML is a loop, not a one-time job:

```
Define the problem → Collect data → Clean and prepare data (incl. feature engineering)
→ Train the model → Evaluate and tune → Deploy → Monitor and retrain
```

**Overfitting** happens when a model gets so familiar with its training data that it memorises it instead of learning the underlying pattern, so it fails on new, unseen data.

### 3.2 The four families of ML algorithms

Every ML algorithm has a decision process (makes predictions), an error function (measures how wrong they were), and an optimisation step (adjusts to do better), repeated until performance is good enough.

| Family | Learns from | Security-flavoured example |
|---|---|---|
| **Supervised** | Labelled data (every example comes with the right answer) | Classifying network logs labelled malicious or benign |
| **Unsupervised** | Unlabelled data; finds its own structure (clusters, anomalies) | Grouping users by behaviour; spotting odd traffic |
| **Semi-supervised** | A small labelled set that guides learning over a much larger unlabelled pool | Fraud detection with few confirmed fraud cases and many unlabelled transactions |
| **Reinforcement** | Rewards and penalties from actions in an environment | An agent that scores each attempt and improves over time |

### 3.3 Neural networks

A neural network copies the brain's idea: neurons connected by synapses whose strength changes with experience.

| Part | Role |
|---|---|
| **Input layer** | Receives raw data. One node per input value (a 4×4 pixel image has 16 input nodes) |
| **Hidden layers** | Transform the numbers to find patterns and features |
| **Weights (synapses)** | Each connection has a weight deciding how much influence it has on the next layer |
| **Output layer** | Uses the hidden layers' high-level features to produce the prediction (one node per class; the highest score wins) |

Each neuron does the same simple steps: a **weighted sum plus bias**, then an **activation function** that decides what it passes on. Layers are **hierarchical**: early layers spot basic low-level patterns (edges, curves), deeper layers combine them into higher-level concepts (a vertical line raises the odds of a "1" or "7"; curves push toward "3", "8", or "0").

A network with more than three layers is a **deep learning** algorithm, hence the name.

**ML vs DL.** Classic supervised ML needs humans to attach correct answers to training data. DL can learn useful features directly from raw, unstructured data, so it scales to far larger datasets. Accuracy note: DL is not *only* unsupervised. A deep network can be trained with labels (supervised), without (unsupervised), or with labels derived from the data itself (self-supervised, which is how LLM pre-training works).

### 3.4 Large Language Models

An LLM is a deep-learning model that **predicts the next word (token)** in a sequence, over and over, until a reply is complete.

| Stage | What happens |
|---|---|
| **Pre-training** | The model reads enormous amounts of text. A piece of text is shown with the last word hidden; the model guesses; the guess is compared with the real word |
| **Parameters** | Billions of numeric values that together encode the model's understanding of language |
| **Backpropagation** | The learning step after each guess: the error is used to adjust parameters so the right answer becomes more likely next time. Repeated trillions of times |
| **Transformers** | A 2017 neural network design ("Attention Is All You Need") that processes text in parallel instead of word by word, which made this scale possible (together with GPUs) |
| **Attention** | Gives different words different importance depending on context, e.g. linking "it" to "the bank" rather than "the loan" in *"The bank approved the loan because it was financially stable."* |
| **RLHF** | Reinforcement Learning from Human Feedback: after pre-training, reviewers rate outputs and flag unhelpful or problematic ones, and the model is adjusted. This turns a raw language model into a usable assistant |

One pass in the cycle: **tokenize and embed → transformer layers using attention on the context → output probabilities → error → backpropagation update**. Pre-training repeats this loop; post-training (RLHF) shapes the behaviour.

### 3.5 How everything connects

```
Artificial Intelligence
 └─ Machine Learning (learns from data)
     └─ Deep Learning (neural networks, learns features at scale)
         └─ Large Language Models (transformer-based, generate human-like text)
```

## 4. Hands-on parts

### 4.1 Machine Learning Algorithms: mission agent

An AI agent plays a role and hands out four scenario briefings. For each one you must name the algorithm family **and** give a one-sentence justification. Observations:

- The agent opens with a briefing and the instruction "Identify the algorithm category. One-sentence justification required."
- A bare one-word answer (for example just "unsupervised") was **rejected** with "Mission briefing unclear... Reconsider and respond." A full sentence explaining *why* was accepted, so the task checks reasoning, not just the label.

![Mission agent briefing](images/01-mission-briefing-agent.png)

![Justification required](images/02-justification-required.png)

### 4.2 NEURON-1: walking a packet through the layers

NEURON-1 is an untrained network you guide through three stages by hand. I used a network packet as input.

| Stage | What I gave it |
|---|---|
| **Input layer** (raw features) | TCP, source port 54321, destination port 22, SYN flag, high packet rate, single source IP |
| **Hidden layer** (pattern the features form together) | Repeated connection attempts to SSH from one host, looks like automated probing |
| **Output layer** (classification) | Based on that pattern, a classification of the traffic |

![NEURON-1 input stage](images/03-neuron1-input-stage.png)

![NEURON-1 hidden layer](images/04-neuron1-hidden-layer.png)

The agent first asks for the input in the format `Input: ... Features: [...]`, then says the hidden layer "doesn't see raw features anymore" and looks for what the features mean when combined, then passes the signal to the output layer.

Observation: in my run the agent accepted pattern and classification answers that closely echoed its own example wording. That suggests an LLM-based checker like this validates flow and format more than depth of reasoning. A stronger answer would name the behaviour (for example SSH reconnaissance or brute-force probing) and say why the features support it.

### 4.3 NEURON-1 visualiser

The final challenge opens a visualiser where you operate the network yourself: feed input, follow the hidden layer, and read the output. It reports a completed classification and a successful training result.

![NEURON-1 visualiser result](images/05-neuron1-visualiser-result.png)

The room's point: this is what every neural network does (raw input → feature extraction through hidden layers → classification), and the weight of each connection is what training adjusts. Real networks tune those weights automatically across millions of examples.

## 5. Why this matters for AI security

These are my notes on how the fundamentals connect to security, not claims from the room:

- **Data is the attack surface.** Supervised learning trusts its labels and every model trusts its training data, so tampering with training data (poisoning) can change behaviour. The room's next part covers poisoning training data, manipulating models, and evading AI-powered defences.
- **Overfitting** reappears in security as models that look good on known attacks but fail on new ones.
- **Attention and next-token prediction** mean an LLM follows context. Whatever text is in the context can influence the output.
- **RLHF shapes behaviour, it does not make a model safe by itself.** It is one layer of defence.
- **Defenders use ML too:** unsupervised anomaly detection for traffic, supervised classifiers for logs and spam.

## 6. Key takeaways

1. AI ⊃ ML ⊃ DL ⊃ LLMs. Each is a more specialised subfield of the previous one.
2. Pick the ML family by what data you have: labelled (supervised), unlabelled (unsupervised), a bit of both (semi-supervised), or an environment with rewards (reinforcement).
3. A neural network is layers of weighted connections: raw input → feature extraction → classification. Training adjusts the weights.
4. LLMs predict the next token; backpropagation teaches them, transformers and attention make that scale, and RLHF makes them usable.
5. Explaining *why* matters as much as the label, and the lab's checker enforced that.

## 7. What I left out

The room's flags. Screenshots were cropped to the agent conversations and the visualiser result, and the final flag line was cut out.
