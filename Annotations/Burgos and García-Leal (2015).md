# Burgos and García-Leal (2015)

[Citation](../References.md#burgos-garcia-leal-2015)

---

# TODO:

### Subjects

The experiment simulated in this article used pigeons: [**Picker, M. and Poling, A. (1982)**](../References.md#picker-poling-1982). Thus, the subject organisms were naturally evolved, pre-existed the experiment, and existed outside the experiment. The [SelNet](../SelNet.md) simulations use artificially constructed "subjects" implemented in software. Ideally, for any software we would have the following:
- Requirements (and how to know they have been achieved)
- Architecture documentation
- Implementation documentation
- Operational documentation
	- Configuration(s) for the experiment
	- Data collection
	- xxx

In natural systems such as the pigeons, evolution and breeding created the subjects, and the life of the subjects up to the point of the experiment (i.e., reinforcement history) to a large degree determine how the subjects will interact with the experimental environment. For the artificial systems, that is not necessarily true.
- Were subjects previously used, and structure/values carried over to the current experiment?
- If subjects are naive, what configuration was created and why?

Note that the configuration may determine structure, parameters, etc.

### Procedure

xxx

---

# Experiment

Experimental demonstration of autoshaping using a very simple version of the SelNet neural network. Based on what the article calls the first report of "autoshaped choice":

- [**Picker, M. and Poling, A. (1982)**](../References.md#picker-poling-1982) Choice as a dependent measure in autoshaping: sensitivity to frequency and duration of food presentation.

For more information on the neural net itself, see:
- [SelNet](../SelNet.md)

Both the original pigeon experiment and the [SelNet](../SelNet.md) experiment used the same procedure. From the intro to Burgos and García-Leal (emphasis mine).

>In their ***basic*** procedure, they used an autoshaping arrangement for baseline training, where pigeons received randomly intermixed trials of two keylight colors X and Y (e.g., red and yellow), separately paired with food (grain access) in a forward-delay manner, independently of responding. Fifty-percent of X trials and 100% of Y trials was paired with food. Then, pigeons received choice tests where X and Y were presented concurrently and unreinforced. Pigeons tended to choose Y more frequently.

As noted in Burgos and García-Leal (pp 65-66), the procedure used in the simulation is a simplified version, and the SelNet model is simplified in its capabilities. In email exchanges with José Burgos he stated that his goal was to produce the simplest hand-crafted network that demonstrated the phenomenon of interest. Thus, the "subjects" in such experiments should be thought of as primitive disembodied digital brains. This will by typical of all initial simulations in this current project, especially those that attempt to replicate the SelNet work. 

# Visualization

Several years ago (2017?), as my first attempt at coding a SelNet experiment, I implemented [BLG2015 Visualizer](https://basimulation.org/bgl2015-visualizer/) based on this article by Burgos and García-Leal. The videos on the "visualizer" page illustrate the internal workings of SelNet.  I apologize for the lack of audio: I always meant to go back and re-do them with audio, but never did.

---
---
# Also see
- [SelNet](../SelNet.md)
- [Neural Architecture Reference Diagram](../Diagrams/NeuralArchitecture/neural_architecture_reference.md)
- [References](../References.md)
---
---
