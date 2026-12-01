# Horizon Daily - 2026-12-01

> From 10 items, 6 important content pieces were selected

---

**Technology News**
1. [Initial Assessment of Anthropic's Findings on Lattice Cryptography](#item-tech-news-1) ⭐️ 8.0/10
2. [Discussion Emerges on Pacing Strategies for Frontier Artificial Intelligence Development](#item-tech-news-2) ⭐️ 8.0/10
3. [Galactic Quasi-Polynomial Quantum Algorithms for Integral and Module Lattices Released](#item-tech-news-3) ⭐️ 8.0/10
4. [Usb2shell Exploits Linux SCSI Driver for Root Access via USB Plug-In](#item-tech-news-4) ⭐️ 7.0/10
5. [DoorDash Reduces LLM Search Infrastructure Costs by 98% Using Optimization Strategies](#item-tech-news-5) ⭐️ 7.0/10
6. [Developer Builds Experimental Large Language Model with Gemini-Authored Initial Weights as Code](#item-tech-news-6) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/?dedupe) ⭐️ 8.0/10

An initial assessment evaluates Anthropic's findings on lattice cryptography, concluding that theoretical quantum attacks apply only to specific algorithms and require unbuilt quantum hardware. Mainstream post-quantum cryptography algorithms such as ML-KEM and ML-DSA face no classical attack improvements, and unaffected alternatives remain viable.

hackernews · nwcs · Nov 30, 22:55 · [Discussion](https://news.ycombinator.com/item?id=50707834)

**「Background」** The Cryptography Incident Review Group assessed Anthropic's findings regarding potential quantum computing threats to post-quantum cryptography algorithms based on lattice cryptography.

**「Impact」** Organizations and developers can continue relying on mainstream post-quantum cryptography alternatives while standards bodies consider prioritizing a broader range of diverse public-key cryptosystem designs.

**「Community Discussion」** Community members noted that the theoretical quantum attack requires a hypothetical and much larger version of preferred post-quantum algorithms running on unbuilt quantum hardware. Commenters also highlighted that the findings strengthen the theoretical foundation for unstructured lattices and suggest standardizing additional diverse designs.

**Tags**: `#cryptography`, `#quantum computing`, `#post-quantum cryptography`, `#security`

---

<a id="item-tech-news-2"></a>
### [Discussion Emerges on Pacing Strategies for Frontier Artificial Intelligence Development](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 8.0/10

An analysis discussing pacing strategies for frontier artificial intelligence development has sparked debate among industry observers regarding safety and regulatory controls. Commenters questioned the feasibility of voluntary slowdowns in a competitive market and debated whether smaller startups would be disproportionately affected.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**「Background」** The discussion follows previous public discourse concerning the regulation, development pace, and existential risks associated with frontier artificial intelligence models.

**「Impact」** AI startups training custom models could face significant operational disadvantages if frontier pacing measures or regulatory constraints are implemented.

**「Community Discussion」** Community members expressed skepticism about whether labs would voluntarily slow down given intense industry competition, with some arguing that competition from non-US entities remains important and others questioning who would ultimately dictate the pacing of the industry.

**Tags**: `#artificial intelligence`, `#ai safety`, `#industry trends`, `#frontier models`

---

<a id="item-tech-news-3"></a>
### [Galactic Quasi-Polynomial Quantum Algorithms for Integral and Module Lattices Released](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 8.0/10

Anthropic released a research paper detailing galactic quasi-polynomial quantum algorithms for integral and module lattices, accompanied by a formal mathematics repository containing Lean 4 formalizations. Community members noted that the asymptotic running time bounds make the algorithms impractical for current parameter sets of ML-KEM and ML-DSA. The release forms part of a broader formal mathematics drop involving four papers on lattices.

hackernews · Skrillor · Nov 30, 23:00 · [Discussion](https://news.ycombinator.com/item?id=50707904)

**「Background」** Integral and module lattices are fundamental mathematical structures used in lattice-based cryptography, which underpins post-quantum cryptographic standards such as ML-KEM and ML-DSA.

**「Impact」** Researchers and cryptographers examining the release note that while the theoretical quantum algorithms offer quasi-polynomial bounds, their current asymptotic complexity renders them impractical against existing lattice-based cryptographic parameters.

**「Community Discussion」** Commenters reflected on the evolution of machine learning capabilities from generating near-compiling text in 2015 to producing extensive mathematical proofs, while discussing related threads concerning the lattice cryptography findings.

**Tags**: `#quantum algorithms`, `#lattice cryptography`, `#formal verification`, `#mathematics`

---

<a id="item-tech-news-4"></a>
### [Usb2shell Exploits Linux SCSI Driver for Root Access via USB Plug-In](https://usb2shell.com/) ⭐️ 7.0/10

Usb2shell is a physical attack vector that exploits the Linux SCSI driver using a crafted USB device to grant unauthenticated root access on locked systems. The vulnerability allows physical access to bypass authentication screens within minutes. However, the underlying issue was addressed in kernel version 7.2.8 released on September 25, meaning actively maintained distributions running newer kernel versions are protected.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**「Background」** Linux systems have traditionally operated on the assumption that connected local storage devices and filesystems are trusted, leaving them vulnerable to crafted malicious hardware interactions when physical access is available.

**「Impact」** Organizations and individual users relying on physical security controls or lock screens on unpatched Linux machines face a risk of silent root compromise if an attacker gains brief physical access to a USB port.

**「Community Discussion」** Commenters noted that unlike traditional Rubber Ducky attacks that emulate human interface devices like keyboards or mice, Usb2shell performs a deep exploit of the SCSI driver. Community members pointed out that systems running maintained distributions with kernels updated past version 7.2.8 are already protected against this vector.

**Tags**: `#cybersecurity`, `#linux kernel`, `#hardware security`, `#vulnerability`

---

<a id="item-tech-news-5"></a>
### [DoorDash Reduces LLM Search Infrastructure Costs by 98% Using Optimization Strategies](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/) ⭐️ 7.0/10

DoorDash engineering published details on how the company reduced its large language model \(LLM\) search infrastructure costs by 98% without degrading accuracy. The cost reduction was achieved through optimized caching and retrieval strategies applied to their search systems.

hackernews · ersinesen · Nov 30, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50703563)

**「Background」** DoorDash utilizes large language models and search infrastructure to handle queries on its platform, presenting technical challenges related to high API and compute costs at production scale.

**「Community Discussion」** Community members debated the specific technical mechanisms behind the cost reduction, with one commenter suggesting the savings stem from caching web search API results rather than raw model inference costs, while others discussed the trade-offs between retrieval accuracy and wrong answers.

**Tags**: `#Large Language Models`, `#Cost Optimization`, `#Search Systems`, `#Machine Learning Engineering`

---

<a id="item-tech-news-6"></a>
### [Developer Builds Experimental Large Language Model with Gemini-Authored Initial Weights as Code](https://weights-as-code.pages.dev/) ⭐️ 7.0/10

A developer has created an experimental large language model where an AI model wrote the initial neural network weights directly as code. The approach explores unconventional weight generation and training-free knowledge updates, though it currently exhibits limitations such as triggering only on verbatim subject matches.

hackernews · umjunsik132 · Nov 30, 13:00 · [Discussion](https://news.ycombinator.com/item?id=50699217)

**「Background」** Alternative neural network architectures and weight generation techniques explore methods to alter model behavior or initialize parameters outside of traditional gradient descent training.

**「Impact」** The experiment demonstrates a creative method for knowledge injection without retraining, but the resulting models face practical constraints including sensitivity issues and a limitation to verbatim phrase matching.

**「Community Discussion」** Hacker News commenters debated the classification and utility of the project, comparing it to concepts like Gödel machines and hypernetworks. Participants also noted technical caveats regarding parameter efficiency, sensitivity to gradient-based fine-tuning, and performance gains relative to model size.

**Tags**: `#Large Language Models`, `#Neural Networks`, `#Machine Learning`

---

