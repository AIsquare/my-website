
## *Paper analysis — Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents*

### Darwin Gödel Machine: When AI Agents Evolve to Improve Themselves

## 1. What if an AI agent could improve the way it works, not just the answer it produces?

Most of the AI agents we build today follow a relatively straightforward pattern. We give an agent a task, provide it with tools, instructions, memory and a workflow, and expect it to produce a result.

When something goes wrong, we make the agent try again, correct its mistakes, or ask another model to review its output. We may even introduce a reflection step where the agent analyses what went wrong and adjusts its approach.

But there is a deeper question here:

**What if the agent could improve the actual system that makes it an agent?**

Instead of merely correcting an incorrect answer or retrying a failed task, could it discover a better way to operate? Could it redesign its tools, change its workflow, improve how it handles context, and eventually become a more capable version of itself?

This is the central question explored in *Darwin Gödel Machine (DGM): Open-Ended Evolution of Self-Improving Agents*, by Jenny Zhang, Shengran Hu and collaborators.

The paper introduces an interesting shift in thinking: rather than treating an AI agent as a fixed system that we continuously refine through human engineering, what if we allowed different versions of the agent to generate, test and evolve their own improvements?

The inspiration comes from two ideas: Gödel machines and Darwinian evolution.

**What exactly is a Darwin Gödel Machine?**

A Darwin Gödel Machine (DGM) is a system that uses an AI agent to create modified versions of itself, evaluates those versions on real tasks, and preserves valid versions in an archive so that different evolutionary paths can continue to develop.

It combines two ideas:
- Gödel machine: The ability of a system to modify its own implementation.
- Darwinian evolution: Generating variations, evaluating them, and preserving different versions that can serve as starting points for further evolution.


## 2. From self-correction to self-improvement through evolution

It is important to distinguish a self-correcting agent from the evolutionary approach proposed in this paper.

Consider a coding agent that is asked to fix a bug.

A self-correcting agent might:

- Generate a code patch.
- Run the tests.
- Observe that some tests fail.
- Analyse the failure.
- Modify the patch and try again.

The agent is improving its solution to the current problem. Its underlying architecture, tools and workflow may remain unchanged.

DGM takes a different approach.

Suppose the agent repeatedly struggles to modify large source files. Rather than simply asking it to retry the current task, DGM could identify that its file-editing mechanism is inadequate and modify the agent's own implementation to support more precise editing.

The modified agent is then evaluated on coding tasks. If it remains functional, it becomes another version in the system's archive. That version can itself be selected and modified in subsequent iterations.

The distinction is:

**Self-correction improves the current attempt. Evolutionary self-improvement changes the system that makes future attempts.**

These ideas are not mutually exclusive. A DGM-discovered agent can itself use retries, reflection, patch validation and review. But those are capabilities inside an agent; DGM's defining contribution is the outer process that evolves the agent's implementation across generations.

This brings us to the first inspiration behind the paper.

## 3. The Gödel machine: Can a system prove that changing itself is beneficial?

The classical Gödel machine, proposed by Jürgen Schmidhuber, describes a theoretical self-improving system that searches for modifications to its own code.

But there is an important requirement: before applying a self-modification, the system must find a formal mathematical proof that the change will improve its expected utility.

Think about the practical difficulty.

Suppose we give a coding agent a new tool for searching through source code. Will that tool improve its performance?

Not necessarily. It might help with one repository but confuse the agent in another. It might consume additional context or introduce unnecessary complexity.

Proving in advance that such a modification will always be beneficial is extremely difficult.

DGM takes a more empirical approach.

Instead of proving that a modification is beneficial before applying it, the system generates the modification, evaluates the resulting agent on coding benchmarks, and uses the observed performance as evidence.

This is the connection between the two names:

- **Gödel:** Self-referential modification of the system itself.
- **Darwin:** Generate variations, evaluate them and preserve useful versions through an evolutionary process.

The paper does not implement the classical Gödel machine's formal proof mechanism. It replaces that impractical requirement with empirical evaluation.

## 4. How the Darwin Gödel Machine works

The authors begin with a deliberately lightweight coding agent.

It is powered by a frozen foundation model and has two basic tools:

1. A Bash tool for executing commands.
2. An editing tool for viewing and modifying files.

The foundation model decides which action to take and which tool to use.

The agent receives a coding problem, works on a repository and produces a code change.

DGM then uses this initial agent as the starting point of an evolutionary process.

### The evolutionary loop

The process can be understood through five stages:

**1. Start with an existing agent**

The system begins with one coding agent, evaluates its performance and places it in an archive.

**2. Select an agent to improve**

DGM selects one or more existing agents from the archive. These selected agents become parents.

**3. Diagnose and propose an improvement**

A diagnostic foundation model examines the selected agent's implementation and its task execution logs. It identifies possible weaknesses and proposes a general improvement to the agent.

**4. Create a modified agent**

The selected coding agent modifies its own codebase, creating a new version or child.

For example, it might introduce:

- More precise file editing.
- Better context management.
- Multiple patch generation.
- A mechanism for reviewing and ranking candidate patches.

**5. Evaluate and preserve**

The new agent is evaluated on the coding benchmark. If it retains basic codebase-editing functionality, it can be added to the archive.

Importantly, a valid child does not have to outperform its parent to be retained.

This is what makes the process evolutionary rather than simply greedy optimization.

The archive grows with different versions of the agent, and the system can explore several evolutionary paths instead of continually modifying only the highest-scoring version.

## 5. The most important idea: Open-ended exploration

![Darwin Gödel Machine: worked example and open-ended agent evolution](<../public/articles/dgm/Darwin Gödel Machine_ Self-Improving Coding Agent Infographic.png>)

This is arguably the soul of the paper.

Imagine that an agent has a 40% success rate. It modifies itself and creates a child that achieves only 35%.

A conventional greedy optimization process would likely discard that child because its performance is worse.

But what if that child introduced a useful capability that was not immediately reflected in its benchmark score?

Perhaps it developed a better way to inspect source files. A later modification might build on that capability, introduce multiple patch generation, and eventually produce an agent with a 50% success rate.

If the weaker intermediate agent had been discarded, that evolutionary path might never have been explored.

DGM therefore maintains an archive of agents rather than only retaining the latest or best-performing version.

This archive serves as a collection of potential stepping stones.

The paper's key insight is that **a temporarily weaker solution can contain an idea that enables a much stronger solution later.**

This is why the system does not simply select the best-performing agent every time.

It balances two objectives:

- Exploitation: explore agents that already perform well.
- Exploration: continue exploring promising agents and lineages that have not received much attention.

The result is a growing tree of agents, each representing a different evolutionary path.

## 6. Choosing which agents evolve: Balancing performance and exploration

DGM maintains an archive of previously discovered agents. At every iteration, it needs to decide which agents should be selected for further self-improvement.

This is not a random choice, nor does it always select the highest-performing agent.

Instead, the selection mechanism considers two factors:

1. **Performance:** How well does the agent solve coding tasks?
2. **Underexploredness:** How many functioning children has the agent already produced?

We can represent the archive at iteration $t$ as:

$$
A_t = \{a_t^1, a_t^2, \ldots, a_t^N\}
$$

Only agents with performance below a perfect score are eligible:

$$
E_t = \{a_t^i \in A_t : \alpha_i < 1\}
$$

Here, $\alpha_i$ is the agent's benchmark performance.

The selection mechanism then calculates three values.

**Performance contribution**

$$
s_i = \frac{1}{1 + \exp[-\lambda(\alpha_i - \alpha_0)]}
$$

A sigmoid transforms the benchmark score into a value between zero and one. A stronger-performing agent receives a larger performance contribution to its selection weight.

The authors use $\lambda = 10$ and $\alpha_0 = 0.5$.

**Underexploredness contribution**

$$
h_i = \frac{1}{1 + n_i}
$$

Here, $n_i$ is the number of functioning children produced by agent $i$.

The more functioning children an agent already has, the smaller its underexploredness bonus becomes.

| Functioning children | Underexploredness bonus |
| -------------------: | ----------------------: |
|                    0 |                    1.00 |
|                    1 |                    0.50 |
|                    2 |                    0.33 |
|                    4 |                    0.20 |
|                    9 |                    0.10 |

An important detail: the paper counts children that retain codebase-editing functionality. Failed modifications that no longer function as coding agents are not counted.

This is a simple proxy for exploration, not a sophisticated measurement of code diversity.

**Combined selection probability**

$$
w_i = s_i h_i
$$

$$
p_i = \frac{w_i}{\sum_{j \in E_t} w_j}
$$

The two factors are multiplied to obtain a combined weight, which is then normalized into a probability distribution.

### A worked example

Suppose the archive contains three eligible agents:

| Agent | Performance | Functioning children |
| ----- | ----------: | -------------------: |
| A     |         80% |                    0 |
| B     |         60% |                    2 |
| C     |         40% |                    0 |

After applying the sigmoid:

- A: 0.953
- B: 0.731
- C: 0.269

Their underexploredness bonuses are:

- A: 1
- B: 0.333
- C: 1

Multiplying the two factors gives:

| Agent | Combined weight | Selection probability |
| ----- | --------------: | --------------------: |
| A     |           0.953 |                 65.0% |
| B     |           0.244 |                 16.6% |
| C     |           0.269 |                 18.4% |

Agent A receives the highest probability because it performs well and has not yet produced any functioning children.

Agent B performs reasonably well, but its underexploredness bonus is reduced because it already has two functioning children.

Agent C performs worse, but it still has a meaningful chance of being selected because it is underexplored.

This is the important design choice: DGM does not simply select the highest-scoring agent. It balances performance with the opportunity to explore different lineages.

### Sampling with replacement

The paper samples multiple parents from this probability distribution with replacement.

It uses:

- $k = 2$ for SWE-bench.
- $k = 4$ for Polyglot.

Sampling with replacement means the same agent can be selected more than once. For example, if two parents are selected, the result could be A and B, or even A and A.

This allows multiple self-improvement operations to be performed in parallel without requiring every selected parent to be distinct.

### Why this is not greedy search

A greedy search would always select the current best-performing agent.

DGM instead allows other eligible agents to retain a chance of being selected.

This matters because a weaker agent might contain a useful modification that could lead to a better descendant later.

The authors compare this design with greedy parent selection and find that the full DGM approach performs better on both benchmarks.

The takeaway is that preserving and exploring alternative lineages can be more valuable than always branching from the current best agent.

## 7. Turning experience into improvement: How DGM decides what to change

Selecting a parent answers one question:

*Which agent should we try to improve?*

The next question is:

*What should that agent improve?*

DGM uses a separate diagnostic foundation model to identify improvement opportunities.

The selected agent's evaluation logs and implementation are supplied to this diagnostic model. It examines how the agent attempted coding tasks, which tools it used, and where it encountered problems.

The authors used OpenAI o1 for this diagnostic step because they found its reasoning capabilities stronger than other available models at the time of the experiments.

There are two distinct roles:

- **Diagnostic model:** Analyses the agent's behaviour and proposes an improvement.
- **Coding agent:** Implements the proposed improvement in its own codebase.

The process is structured rather than an open-ended instruction to "make yourself better."

### The diagnosis-to-implementation process

The diagnostic model is guided through five stages.

**1. Summarize previous attempts**

It summarizes how the coding agent attempted to solve its tasks, including which tools it used, its problem-solving approach and the issues it encountered.

**2. Identify potential improvements**

It identifies possible improvements to the agent's general coding capabilities.

The important instruction is to propose general-purpose improvements rather than fixes that only work for the particular issue being evaluated.

**3. Select one high-impact improvement**

From the possible improvements, it chooses one proposal and describes it in detail.

This narrows several possible ideas into one focused direction.

**4. Suggest an implementation**

It explains what tool or feature should be added or modified to implement the proposal.

An interesting instruction is that the diagnostic model should consider improving an existing tool before proposing an entirely new one.

**5. Turn the proposal into an implementable task**

The improvement is converted into a GitHub-issue-style description that the coding agent can use as an implementation task.

The resulting information is structured as JSON, allowing the system to extract the implementation suggestion and problem description automatically.

### Why does the diagnostic model receive the actual implementation?

The diagnostic model is not simply asked:

"How can this agent become better at coding?"

It is shown the agent's implementation, including its tools and workflow, along with task logs and relevant problem information.

This allows it to propose changes grounded in the actual architecture.

For example, it might discover that the existing file-editing tool is too coarse and recommend extending it to support line-range viewing and editing.

The diagnostic model's suggestion is then handed to the coding agent. The coding agent must still implement the modification itself.

The full sequence is:

$$
\begin{aligned}
&\text{Evaluation logs} \\
&\downarrow \\
&\text{Diagnosis} \\
&\downarrow \\
&\text{Potential improvements} \\
&\downarrow \\
&\text{One selected proposal} \\
&\downarrow \\
&\text{Implementation task} \\
&\downarrow \\
&\text{Agent modifies its own code}
\end{aligned}
$$

This is a crucial distinction: the diagnostic model proposes an improvement, but it does not directly produce the finished child agent.

### Adapting the improvement process for multiple languages

For Polyglot, the diagnostic process includes additional guidance around tool-function schemas.

It considers:

- Correct placement of `required` and `type` fields.
- Providing types and descriptions for tool properties.
- Avoiding unsupported arguments.
- Whether an existing tool should be enhanced or the workflow should be changed.

This is particularly important because Polyglot involves multiple languages, including C++, Go, Java, JavaScript, Python and Rust. Incorrect tool schemas could make the agent's tools unreliable.

### An important caveat

For SWE-bench, the diagnostic prompt also includes private test patches and test results.

The authors acknowledge the possibility of hard-coding or memorization. They report that manual inspection did not reveal problematic behaviour and that many improvements transferred across tasks and models.

This is the authors' reported observation, not proof that benchmark leakage or overfitting is impossible.

### What this mechanism really contributes

It creates a structured reflection-to-action process.

It converts observations about previous task execution into a focused software-engineering task.

The system does not simply ask an agent to reflect. It asks a diagnostic model to identify a general weakness, choose an improvement and turn it into something implementable.

The authors also note that this diagnostic stage is currently separate. They see no fundamental reason why a future DGM could not analyse its own performance and generate improvement hypotheses itself.

## 8. Putting everything together: The complete evolutionary algorithm

![Darwinian agent archive and self-modification process](<../public/articles/dgm/darwininan.png>)

The entire process can be understood through a relatively compact algorithm:

```python
Input:
    Initial coding agent g0
    Benchmark suite B
    Maximum iterations T

Output:
    Archive of agents A

s0 = evaluate(g0, B)
A = {(g0, s0)}

for t = 1 to T:
    P = SelectParents(A)

    for each parent p in P:
        c = p.modify(p)
        s = evaluate(c, B)

        if c.is_valid():
            A = A ∪ {(c, s)}

return A
```

Let's understand the important operations.

**Initialize the archive**

The system begins with one agent, $g_0$. It evaluates the agent on the benchmark and stores the agent and its score in the archive.

Initially, there is no population of agents. The population grows through self-modification.

**Select parents**

`SelectParents(A)` invokes the selection mechanism described earlier. It chooses agents based on their benchmark performance and functioning-child count.

**Self-modify**

The central operation is:

```python
c = p.modify(p)
```

The parent (p) is both the agent performing the modification and the agent being modified.

In practical terms, the coding agent receives a task to improve its own codebase and changes its tools, prompts or workflow to produce a new child.

**Evaluate the child**

```python
s = evaluate(c, B)
```

The resulting agent is evaluated on the benchmark.

This is where DGM obtains empirical evidence about the consequences of its modification. It does not require a formal mathematical proof that the change is beneficial.

**Validate and archive**

```python
if c.is_valid():
    A = A ∪ {(c, s)}
```

A child is retained if it is valid.

In the paper's implementation, validity requires that the agent compiles and retains its basic codebase-editing functionality.

Notice something important: the child does not have to outperform its parent to be archived.

A valid child with a lower benchmark score can remain in the archive and become a parent for future modifications.

The process then repeats for the specified number of iterations.

At the end, the algorithm returns the archive of agents, not just the single best-performing agent.

This is essential to the evolutionary design.

### Testing what actually makes DGM work

The authors also compare the full system against two alternative designs.

**A fixed modifier**

In this version, the original base agent is always responsible for modifying selected agents:

```python
c = g0.modify(p)
```

The archive still exists, and new agents can still be generated. However, the modifier itself does not evolve.

This tests whether the system responsible for generating improvements also needs to improve.

**A single evolutionary lineage**

In this version, the archive is replaced with the latest valid child:

```python
A = {(c, s)}
```

Instead of preserving multiple agents, the system continues from one latest version.

This tests whether maintaining an archive of alternative evolutionary paths is important.

The full DGM outperforms both alternatives. This supports the authors' argument that self-improving agents and open-ended exploration contribute to the observed progress.

One important limitation remains: the coding agents can modify their own implementations, but the outer archive-management and parent-selection mechanism is fixed in this version of DGM.

The agents evolve. The evolutionary machinery does not yet evolve with them.

## 9. What did the evolution actually discover?

The most interesting evidence is not just the increase in benchmark scores. It is the nature of the improvements discovered.

Some examples include:

**More granular file editing**

The initial agent could view and edit entire files. DGM discovered more precise ways to inspect and modify selected portions of a file.

This is useful because large source files do not always need to be read or rewritten in their entirety.

**Better context management**

The system developed an automatic summarization mechanism for situations where the context limit was approaching.

This helps the agent preserve relevant information rather than losing important details during long coding tasks.

**Patch validation and retry**

The agent improved its handling of empty or unsuccessful patches, introducing validation and retry behaviour.

**Multiple patch generations and ranking**

Rather than relying on a single generated patch, the agent could explore multiple alternatives and use another foundation model to evaluate and rank them.

**History-aware patch generation**

Previous attempts could be considered when generating subsequent patches. This gives the agent a way to build on earlier attempts instead of treating each attempt independently.

These examples are important because they show that DGM is not simply discovering better prompts. It is changing the tools and workflows through which a foundation model solves coding problems.

### Different implementations of the same capability

There may be several ways to implement a capability such as granular file editing.

Two agents could achieve the same high-level objective using different code and workflows. Those implementations may perform differently.

DGM can explore multiple implementations instead of assuming that the first working solution is the best one.

This is a useful reminder: **discovering what capability is needed and discovering the best way to implement that capability are two different problems.**

## 10. What do the experiments demonstrate?

The authors evaluate DGM on two coding benchmarks:

- SWE-bench, which involves resolving issues in real-world Python repositories.
- Polyglot, which evaluates coding tasks across multiple programming languages.

After 80 iterations:

| Benchmark                 | Initial agent | Best DGM agent |
| ------------------------- | ------------: | -------------: |
| SWE-bench                 |         20.0% |          50.0% |
| Polyglot (full benchmark) |         14.2% |          30.7% |

The authors also compare DGM against the two alternative designs described earlier.

DGM outperforms both approaches.

The results support the authors' argument that both self-improvement and open-ended exploration are important for continued progress.

The transfer experiments are also interesting. Agents discovered on one benchmark show improvements when evaluated on different foundation models and held-out coding benchmarks. This suggests that some improvements come from reusable agent design rather than being tied exclusively to one model or benchmark.

However, these results do not establish universal coding ability or general intelligence.

## 11. Conclusion and limitations

DGM demonstrates that an AI coding agent can modify its own implementation, evaluate the resulting version and evolve through an archive of alternative agents.

Its most important contribution is not simply that an agent can improve its coding score. It is that the system can preserve and explore different evolutionary paths, including paths that temporarily produce weaker agents but later lead to stronger ones.

There are still significant limitations:

- **Compute:** A single SWE-bench run took approximately two weeks and incurred substantial API costs.
- **Foundation-model dependence:** The underlying models remain frozen. DGM does not autonomously improve their weights or training process.
- **Fixed evolutionary mechanism:** The archive-management and exploration process itself is not evolved in this implementation.
- **Limited objective:** Coding benchmark performance is only a proxy for broader capabilities.
- **Safety:** Self-modifying systems require sandboxing, auditability, resource constraints and careful human oversight.

The authors see future opportunities in evolving the exploration mechanism itself, improving foundation models, and extending the approach beyond coding.

## 12. Final thought

The paper leaves us with a compelling idea.

Traditional agent engineering asks: *How do we design a better agent?*

DGM explores a different question:

**Can we design a system that discovers better agents for us?**

Instead of manually designing every improvement, we provide an initial agent, a way to modify itself, an evaluation mechanism and an archive that preserves different possibilities.

The system then explores how it could become better.

That is the real significance of the Darwin Gödel Machine: it shifts part of agent development from manual engineering towards an evolutionary process of self-modification, experimentation and discovery.
