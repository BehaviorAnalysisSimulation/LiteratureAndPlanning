# README

This is the **"README first" page:** Top level intro Markdown formatted page as expected within GitHub and GitLab repositories and subdirectories. Displayed by GitHub/GitLab when viewing repositories and their subdirectories via a browser.
# Project Purpose

As far back as [Skinner, B.F. (1938)](./References.md#skinner-1938) (page 454 in PDF, page 422 in hardcover?), Skinner noted **(emphasis mine)**:

 >"What is generally not understood by those interested in establishing neurological bases is that a ***rigorous description at the level of behavior is necessary*** for the demonstration of a neurological correlate. 
 
This goes the reverse direction as well: in order to simulate behavior with the same flexibility shown by live organisms across environments, we need both the "rigorous description at the level of behavior" and a significant level of understanding of the underlying neuroscience.
 
We have a massive body of "rigorous description" available in [Skinner's work](https://www.bfskinner.org/bookstore/), [JEAB](https://onlinelibrary.wiley.com/journal/19383711), JABA, JVB, JOBM, etc. Neuroscience has progressed enormously since 1938. We have relatively inexpensive highly capable hardware that we can sit on our desktops, systems which once would have required their own buildings. This seems to be a good time to tackle simulation of behavioral processes. 

Not least of all, it combines multiple passions of my own. As [Julie Smith](https://business.wvu.edu/alumni/business-hall-of-fame/inductees/julie-m-smith) said to me when I retired in June 2026, "Enjoy your twilight years!"

### Audience

Okay, the real audience is myself. Especially at this early stage.

##### This project might be of interest to you if you wish to:

- Play with a virtual insilico-organism" that behaves in accord with the observations of behavior analysis as documented in Skinner's work, JEAB, JABA, JVB, JOBM, etc.
- Use the equivalent of a "behavior analysis spreadsheet" that you can edit to create models and test hypotheses, such as the effects of schedules of reinforcement with various organisms (e.g., rats, pigeons, undergrads).
- To create training scenarios for learning/training as a precursor to working with live organisms. 
- Run multi-organism experiments without need for live organisms, e.g., social behavior experiments.
- Run large numbers of multi-session experiments in a fraction of the time an actual live-organism experiment would take.
- Watch and control such experiments in a virtual environment, either on screen or via Apple Vision Pro (or maybe some other AR/VR headgear) in real time.
- Take part in multi-organism experiments as one of the organisms.
- *etc. I'll add more as I think of them ...*

##### This project might be of interest if:

- **You are a behavior analyst**, especially someone in, or interested in, EAB.
- **You are a software developer** with an interest in bio-plausible artificial neural networks and organisms *(when there is something releasable it will be open source MVC libraries)*.
- **You have an interest in behavioral neuroscience, or traditional neuroscience**, and want to look at the relationship among simulated neural systems and behavior (though the neuroscience simulations will be rather crude).

### Status

Just getting back to this project after a seven year hiatus. I expect progress will be glacial: I'm old.

This will be an open source project. Currently no code. Currently this is a one man band. But in the future?

Oh yeh, who am I? I'm an old software developer with a long-ago background in the experimental analysis of behavior. 

See:
1. "Experience" on my [LinkedIn](https://www.linkedin.com/in/tom-donaldson-a3879b87/) profile and,
2. JEAB article: [Hake, Donaldson, & Hyten](./References.md#hake-donaldson-hyten-1983).
3. [Donaldson & Hyten, photo circa 1980](./Resources/ToydAndClom.jpg)

# Tags

Just for convenience I use (or am trying to use) a consistent set of tags to help keep track of problems, stuff yet to be done, etc.

### De facto software engineering standard

***`TODO:`, `FIXME:`, `HACK:`, `NOTE:`*** formatted with a trailing colon.

Because this convention is shared across [Xcode](https://developer.apple.com/xcode/), [JetBrains IDEs](https://www.jetbrains.com/ides/) and command-line linters, it works seamlessly across Swift files, Bash scripts, Markdown docs, and configuration files—making it effortless to search with `grep` or `ripgrep` (`rg`).

The Core Standard Tag Set

|Tag|Purpose|Example|
|---|---|---|
|**`TODO:`**|Tasks, features, or improvements yet to be done.|`# TODO: Add Git LFS size check before archiving`|
|**`FIXME:`**|Known bugs, broken logic, or edge cases that must be fixed.|`// FIXME: Crashes if repo name contains spaces`|
|**`HACK:`**|Temporary workarounds or fragile code that needs refactoring.|`# HACK: Sleep 2s to avoid GitHub API rate limit`|
|**`NOTE:`**|Important context, non-obvious behavior, or design decisions.|`// NOTE: Bare clones require --all for git bundle`|
|**`XXX:`**|Critical warnings or severe architectural bottlenecks (less common, high visibility).|`# XXX: Do not run concurrently with backup_github.sh`|

### Best Practices for `grep` & Cross-Tool Compatibility

- **Always include the colon (`:`):** Writing `TODO:` instead of just `TODO` prevents false positives when searching (for example, matching the English word "todo" in documentation or variable names like `todoList`).
- **Keep it uppercase:** Standardizing on all-caps lets you run case-sensitive searches (`rg "TODO:|FIXME:"`) with zero noise.
- **Include ownership or ticket context (Optional):** If working with a team or tracking issues, put metadata in parentheses before the colon: `TODO(username):` or `TODO(#14):`. Xcode and most modern editors still parse this cleanly.
- **Works in any comment syntax:** Whether you use `//` (Swift, JS, C), `#` (Bash, Python, YAML), or `<!-- -->` (Markdown/HTML), searching for the tag + colon finds them all in one pass. For example in terminal the bash/zsh command line:
    
    bash
    
    ```
    grep -rnE '[[:<:]](TODO|FIXME|HACK|XXX):' .
    ```
# Documentation
### Navigation

- For a sequenced "story", use the "**Next**" link at the bottom of pages that are part of the structured sequence.
- For random access, use the GitHub navigation panel.

### Technical Documentation Tool

The documents are in a common technical writing format frequently used in software development: [Markdown](https://en.wikipedia.org/wiki/Markdown). Code version control systems such as GitLab and GitHub do a pretty good job of displaying Markdown ".md" files to provide easy to use documentation within code repositories online. The intention is to make the document set publicly available in [GitHub](https://github.com/), which is an online Git server (one of many).

The specific writing tool I use is [Obsidan](https://obsidian.md), which has a concept of a "vault" used to interrelated documents in the set. The "vault" and all its documents are stored in [Git](https://git-scm.com). Git is a coding version control system. It is the most popular version control system among software developers these days, though there are many many others.

Here is the GitHub url for *this* README.md file:
- [BehaviorAnalysisSimulation/LiteratureAndPlanning/README.md](https://github.com/BehaviorAnalysisSimulation/LiteratureAndPlanning/blob/main/README.md)

### LLM Usage

I find the current crop of "AI" tools very useful, but very error prone. AI chat tools are very much like interacting with a very junior staffer who believes they know everything about everything (or like interacting with me on my bad days). It is important to remember that LLMs are [intraverbal](https://alldayaba.org/blog/f/understanding-verbal-operants-in-aba-verbal-behavior-definitions) machines. Some LLMs have scaffolding around them that attempts to ground them in external reality, but some of them (depending on configuration) simply generate stream of consciousness detached from reality ("hallucinations").

I assume an error rate of 10-30% for each query, depending upon domain. LLMs are generally  suited for coding tasks: here I find that the code it generates is about 90% useful. For general behavior analysis information that relies upon older books and articles, LLMs also seem to generate something useful about 90% of the time. It does start falling off on more philosophical topics such as comparisons of radical behaviorism and interbehaviorism, probably because of highly opinionated and biased materials on the Internet. But my philosophy is to avoid philosophy.

Thus, with regard to LLMs I do:
- Use LLMs
- Primarily use them as search facilities that generate pretty good summaries and often references that are actually relevant.
- Occassionally use them as copy editors to help me filter instances of Appalachian dialect in my writing, as well as catching stupid grammar errors, etc. Should probably do this more often than I actually do.
- Sometimes quote LLM output, but ***ALWAYS*** tag the text with a warning that it was generated by an LLM, and requires fact checking. These LLM quotes will generally be tagged as "TODO" items.

So: take everything I say with a grain of salt, but take my LLM quotes with a stiff drink.

# License

The non-code version of a liberal "open source". See [LICENSE](./LICENSE.md).

---
---
# Also see
- [Neural Architecture Reference Diagram](./Diagrams/NeuralArchitecture/neural_architecture_reference.md)
- [References](./References.md)
---
---
# Navigation
- **NEXT:** [Overview: 00 - About](./00%20-%20Overview/00%20-%20About.md)
---
---
