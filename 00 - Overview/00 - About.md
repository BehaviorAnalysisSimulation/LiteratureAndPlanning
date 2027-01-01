# Overview: 00 - About

# The Project: Behavior Analysis Simulation (BASim)

The purpose of the overall project is to develop virtual [in silico organisms](https://en.wikipedia.org/wiki/In_silico) that behave in accord with the observations of behavior analysis as documented in Skinner's work, **JEAB**, JABA, JVB, JOBM, etc.  

This organism could ultimately be used to test "what if" behavioral scenarios as a cheap, fast, convenient way to test out behavior analytic ideas, procedures, etc. It could also be used in teaching and training. 
### Simulation as Formal Interpretation

[Donahoe and Palmer (1989)](../References.md#donahoe-palmer-1989) distinguish to kinds of (purposes for) computer simulations from a behavior analytic viewpoint:

1. **Formal interpretation:** Simulations that implement experimental behavior analytic principles as a means of interpreting the implications of the principles for complex behavior.
2. **Artificial intelligence (AI):** Programs whose output mimics behavior, but whose code does not implement experimental behavior analytic principles.

This project, **Behavior Analysis Simulation (BASim)**, lands on the formal interpretation side.

| Criteria                   | Behavior Analysis Simulation (BASim)                                                                                                                  | Artificial Intelligence (AI)          |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| What the work is judged by | Agreement with the findings of the experimental analysis of behavior.                                                                                 | Task performance                      |
| What a component must show | Independently established and needed for a behavioral result.                                                                                         | That it improves results task results |
| What success looks like    | An organism whose data match the published literature, and which accurately predicts the behavior of natural organisms in corresponding environments. | A capable product                     |
### The difference

Behavior analysis, and behavior analytic simulations, have taken a different path from AI, even though there is potentially great superficial overlap.

[Turing (1948)](../References.md#turing-1969), [Turing (1950)](../References.md#turing-1950), distinguished **"rules of conduct"** from **"laws of behaviour"**. The laws of behavior were to be discovered by scientific observation of behavior, while the rules of conduct would be enumerated in a process similar to what became known as [Knowledge Engineering](https://en.wikipedia.org/wiki/Knowledge_engineering).  Turing also proposed creating an "unorganized machine" akin to the cerebral cortex of an infant, and educating it in the same way as a one would educate a human baby, via "reward and punishment". Sadly, Turing died in 1954 without ever implementing his ideas.

Artificial intelligence has largely implemented the first (rule governed behavior), or substituted low-level mechanisms chosen for engineering convenience. 

Behavior analysis has spent roughly ninety years (as of 2026) discovering the second (laws of behavior). A simulated organism built from those laws should produce both behavior shaped by contingencies and rule-governed behavior, because in the behavior analytic account rule following is itself contingency shaped.

AI machine learning methods have accumulated empirically: components are retained when they improve task performance, whether or not they correspond to processes found in organisms. The resulting systems perform well within specific domains, but lack a unifying account of how behavior is acquired, controlled, generalized, etc. Selection networks reverse that criterion: a component is retained only if it is independently established and contributes to reproducing the experimental analysis of behavior.

That is, AI generally is trying to get a specific job done. Behavior analysis is generally trying to understand natural behavior at an atomic level in a way that is demonstrably true via prediction and control of behavior ([Skinner (1953), chapter *III: Why Organisms Behave*](../References.md#skinner-1953).

For behavior analysts: "intelligence" is an emergent, in the sense of "it appears as if". Intelligence is a non-technical label for complex, adaptive, patterns of behavior emerging from the ongoing history of interaction with the environment by an organism or organisms. Thus, behavior analysts tend to look at "complex behavior" rather than "intelligence". See [Donahoe and Palmer (1994)](../References.md#donahoe-palmer-1994), which deals with complex behavior in depth without ever appealing to "intelligence" *(as far as I can tell)*.

It can be expected that with a complete and accurate enough behavior analytic simulation "intelligent" behavior would emerge from the simulation. Would that be "artificial intelligence"? Maybe technically, but calling it such would raise marketing issues and create confusion. 

### Phases

There are (more or less) four phases:

1. Informal working literature review: existing [SelNet](../SelNet.md) literature (mostly by [José Burgos](./00%20-%20About.md#jose-burgos)); what's been done/not done; limitations of the purely selectionist simulations; behavioral neuroscience mapping critical "load bearing" neuroscience structure/function to behavior analytic processes, etc. See [Reality Check](./00%20-%20About.md#reality-check) below.
2. Create a software environment for defining organisms, experimental procedures, running experiments, analyzing data. Issues here will be how to simulate the required "load bearing" neural processes efficiently on an affordable computer system (i.e., Apple silicon).
3. Replicate the existing [SelNet](../SelNet.md) experiments by Donahoe, Burgos, and others. These will be in [JEAB (Wiley)](https://onlinelibrary.wiley.com/journal/19383711) and in [Behavioural Processes (Elsevier)](https://www.sciencedirect.com/journal/behavioural-processes).
4. Everything else 😂. This includes evolving the system to replicate all the behaviors that SelNet *apparently* cannot address (see [Reality Check](./00%20-%20About.md#reality-check), below).

# This Document Set

1. **Working notes:** They in some way represent my current and changing knowledge regarding topics related to the project. They will probably often be somewhat incomplete, inconsistent, incorrect, speculative. 
2. **General starting point:** I will try to provide enough information to allow folks from all of the required domains to get a sense of what this project is doing, and to provide them a foothold. See [Interdisciplinary](./00%20-%20About.md#interdisciplinary), below.

<a name="interdisciplinary"></a>
# Interdisciplinary

This project is primarily about behavior analysis, but it is not *just* a behavior analysis project, nor is it just a neuroscience or software development project. 

[Donahoe, Palmer, and Burgos (1993)](../References.md#donahoe-burgos-palmer-1993) refer to this type of analysis/simulation as "biological behaviorism" or "biobehaviorism". This JEAB article is probably the best overview of the nature of the methodology, and where it comes from. Much has changed since its publication.

Domains:
- [Behavior Analysis](./02%20-%20Behavior%20Analysis.md)
- [Behavioral Neuroscience](03%20-%20Behavioral%20Neuroscience.md)
- [Neuroscience](04%20-%20Neuroscience.md)
- [Software Development](05%20-%20Software%20Development.md)

<a name="reality-check"></a>
# Reality Check

The Donahoe, et al., model focussed on the consequence side of the "three term contingency". It worked well, as far as it went, but has limitations.

Additional features of organisms will have to be added, both neurological and otherwise. 

Critically, it is **NOT** possible to build a usable "naive" simulation ([Grimm and Railsback (2005)](../References.md#grimm-railsback-2005)) for at least two reasons:
1. The neuroscience is not there. Neuroscience text books are FULL of comments to the effect that "much is not known yet" and "this is speculative but ...".
2. Affordable hardware to implement a "naive" simulation does not exist.

The simulation architecture will have to be heuristic, and not just heuristic, but heuristic in a principled way, based on (but not replicating), the underlying organismic processes that give rise to the behavioral phenomena of behavior analysis.

**Load bearing:** the simulation will **NOT** simulate neurologic or other organismic biologic functions except as required to suppport the behavior analytic "load". That is: **NO** neuroscience simulation for the sake of neuroscience.

It should be possible to produce a simulated organism that behaves in accordance with behavior analysis using only principled heuristic neuro-simulations that are justified as critical "load bearing" processes. It should be doable on affordable hardware with the proper vendor supplied low-level software facilities, such as the Apple silicon ecosystem using the Swift programming language.

***The real trick is to figure out what those load bearing structures and function are.*** Try the following converstation thread. Note that if you are logged into an AI that you have previously used, your previous conversations with that LLM may affect the responses of these prompts. 

### 1. SelNet as a starting point

For example, try this prompt with your favorite AI:

***`Critique the limitations of the Donahoe SelNet model in simulating the real-world observations of behavior analysis, especially as documented in JEAB and JABA`***

### 2. Better?

Solving these problems will be very difficult. One possibility is to integrate a model ***thalamus*** ([Sherman and Guillery (2000))](../References.md#sherman-guillery-2000), and a ***reticular activating system (RAS)*** ([Garcial-Rill (2015)](../References.md#garcia-rill-2015)), with the Donahoe model. 

Add following prompt to the conversation started above:

***`How might integration of a simulated thalamus, or a simulated reticular activating system (RAS) affect the accuracy and validity of the simulations?`***

### 3. Best?

The system would at this point still have problems. Might ***thousand brains theory (TBT)*** ([Hawkins (2021)](../References.md#hawkins-2021)) help? Try adding this prompt to the conversation:

***`Might thousand brains theory (TBT) somehow be integrated with the combined SelNet, thalamus, and RAS? If so, what would the impact be?`***

### 4. Is it even practical?

But is it even possible on off the shelf, "inexpensive" computer hardware? Add the following prompt to your conversation:

***`Assuming a strictly Apple ecosystem using the Swift language: how practical would a mouse model including TBT be, and what hardware would be required?`***

# Practicality: Design Time vs Release Time

Here is one bit of unattributed advice that has been part of the software development culture at least since I took a job in the DC metro area in 1985, and which experience has shown to be true over and over again:

- Design software for the hardware that will be extant when the software is to be released, not for the hardware that exists at design time.

**This argues for developing scalable, configurable, software.** For example, it could be that when including all of the neural functionality suggested above, I might be able to only fully simulate a mouse on my current hardware, at best. As more capable hardware becomes affordable, I should be able to create configurations that simulate more "capable" organisms, even to the level of language understanding and generation. This might be done by, for example, implementing configurable cortical columns: layers within columns, neurons in layers, number of columns in the "brain", etc.

After hours discussing all of this with multiple AI's it is clearly much more complicated than it sounds, but it is solvable. And as a software developer, it looks like a lovely challenge.

I can get started with my ancient Apple Studio M1 Max with a paltry 64GB of unified memory, 10 CPU cores, 32 GPUs, and 16 neural engines. It will take me a year or two to outgrow it, given my need to do a lit review and build an experimental framework akin to the one shown here: [BASimulation.org: Update: Two Years After](https://basimulation.org/2019/07/10/update-two-years-after/). That's a lot of low-compute-demand work. 

# JEAB as the main Driver

The [Journal of the Experimental Analysis of Behavior (JEAB)](https://onlinelibrary.wiley.com/journal/19383711), is an archival journal for basic-science level behavior analysis. It presents large numbers of experiments and results covering a very large number of behaviors, concepts. As such, it represents in a clear and detailed manner what the insilico organism must do, what tests it must pass. 

In software development there is the practice of "test-first development" in which tests are developed along with the code, or leading code development. *(What we actually called it decades ago was "test driven development", but that name has been co-opted by the "Agile" or "Extreme Programming" folks to means something different with a lot of additional ritual and rigid processes baked in. Agile is generally not very agile)*

JEAB experiments define the final tests for any major development cycle. When the insilico organism can take part in such an experiment and reproduce the results, the development has succeeded for that particular experiment. Of course this is much much more complicated than stated here (e.g., what is meant by "same results", how evaluated?). Each software setup for each experiment is added to the overall suite of tests, and the entire suite must be passed. If modifying the software to get it to pass for one experiment then causes failures in other tests: rinse repeat.

# My Bucket List: One Item

The above illustrates the scale of the project to produce an artificial organism with a clean and principled architecture that can faithfully reproduce behavior analytically valid behavior. Whatever architecture, the final tests are dictated by JEAB, JABA, etc. Neurological fidelity/simulation is only important so far as it is "load bearing" in producing valid behavior.

This is NOT artificial intelligence (AI). This is behavior simulation. Much more in line with Alan Turing's notion of mimicking behavior than it is with the cognitive psychology (computer science) that came after.

Given that I am 76 at the time of writing (Sept 2026), how far can I get before dementia or death ends me?

---

<a name="jose-burgos"></a>
# José Burgos

José is the person who has done the most work in this area.

- [GitHub: jeburgos-selnet](https://github.com/jeburgos-selnet)
- [J. E. Burgos's Lab @ University of Guadalajara](https://www.researchgate.net/lab/J-E-Burgos-Lab)

See references:
- [Burgos, J. E. (1996). *Computational Explorations of the Evolution of Artificial Neural Networks in Pavlovian Environments*](../References.md#burgos-1996)
- [Burgos, J. E. (1997). Evolving artificial neural networks in Pavlovian environments.](../References.md#burgos-1997)
- *many more to come*

***I should add a "people" page ... but not right now.***

---
---
# Also see
- [SelNet](../SelNet.md)
- [Neural Architecture Reference Diagram](../Diagrams/NeuralArchitecture/neural_architecture_reference.md)
- [References](../References.md)
---
---
# Navigation
- *Previous: [TOP: README.md](../README.md)*
- **NEXT:** [01 - Project Background](./01%20-%20Project%20Background.md)
---
---
