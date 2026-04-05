# VOLUNTAS

## The World as Will and Coordination: Schopenhauer's Metaphysics of the Inaccessible Partition Function

**ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone**

---

> *"The world is my representation."*
> — A. Schopenhauer, *Die Welt als Wille und Vorstellung*, Vol. I, §1, 1818

> *"The world is my will."*
> — A. Schopenhauer, *ibid.*, Vol. I, §18

> *"Nothing is without a reason why it is, rather than not."*
> — A. Schopenhauer, *Über die vierfache Wurzel des Satzes vom zureichenden Grunde*, §5, 1813

---

## Preamble

Arthur Schopenhauer (1788–1860) constructed the most architecturally complete metaphysical system since Kant — and the only one that begins from a confrontation with the limits of reason itself. His doctoral dissertation, *On the Fourfold Root of the Principle of Sufficient Reason* (1813), identified four irreducible forms of explanation that correspond to four classes of objects. His masterwork, *The World as Will and Representation* (*Die Welt als Wille und Vorstellung*, 1818/1844), split reality into two aspects: the **Will** (*Wille*) — the thing-in-itself, blind, irrational, endlessly striving — and **Representation** (*Vorstellung*) — the phenomenal world as constructed by the knowing subject through the forms of a priori intuition (space, time, causality). His late essays, *Parerga and Paralipomena* (1851), extended this system into aesthetics, ethics, and the wisdom of life.

VOLUNTAS identifies three structural facts that connect Schopenhauer's system to the ERI architecture:

**1. The Will IS $Z(X;\beta)$.** The partition function — the integral over all possible configurations, weighted by their Boltzmann factors — is the mathematical expression of Schopenhauer's Will. It is inaccessible in its totality (sharp-P-hard, MACHINA). It is not rational — it has no purpose, no direction, no telos. It simply integrates over everything. It is the "blind striving" that underlies all phenomena. Every specific coordination state, every measured $G_{\text{coord}}$, every Imago configuration is a *representation* of the Will — a phenomenal projection of the inaccessible thing-in-itself onto the forms of the knowing subject (the CONCERT instrument, the Fisher matrix, the FERN registers).

**2. The Fourfold Root IS the QUADRIVIUM.** Schopenhauer's four forms of the Principle of Sufficient Reason correspond exactly to the four foundations of the ERI architecture.

**3. The *principium individuationis* IS the Independence Baseline.** Schopenhauer's principle of individuation — the principle that separates the one Will into the plurality of individual phenomena through the forms of space and time — IS the formal statement that $G_{\text{coord}} = 0$. Individuation IS independence. The plurality of agents, each pursuing its own gradient, each maximizing its own utility, each separated from every other by the forms of space and time — this IS the Nash equilibrium, the Independence Baseline, the Lacuna phase.

And a genuine tension that VOLUNTAS does not resolve but names:

**4. Schopenhauer's telos IS the denial of the Will — the return to $G_{\text{coord}} = 0$.** For Schopenhauer, the goal of philosophical and ethical life is not maximum coordination but the *quieting* of the Will — the cessation of striving, the dissolution of individuation, the return to the undifferentiated ground. The ERI programme pursues $G_{\text{coord}} \to \Phi(K)$. Schopenhauer pursues $G_{\text{coord}} \to 0$. The frameworks point in opposite directions. VOLUNTAS names this opposition and locates the $\varphi$-equilibrium as the point where the tension is held without resolution.

---

## Module A — Seven Formal Identities

### Identity 1 — The Will IS $Z(X;\beta)$; Representation IS $G_{\text{coord}}$; the Veil of Maya IS the Fisher-Rao Metric

Schopenhauer, *WWR* I, §18: beneath the world of appearances (Representation) lies the Will — the thing-in-itself, unknowable through the forms of space, time, and causality, accessible only through the body's immediate self-awareness of its own striving.

$$\text{Will} \;\longleftrightarrow\; Z(X;\beta) = \int \exp(-\beta H(a;X))\, da$$

The Will IS the partition function. Both are: (i) inaccessible in totality — the Will cannot be known through representation; $Z$ is sharp-P-hard (MACHINA); (ii) not rational — the Will has no purpose; $Z$ has no optimizer; (iii) the ground of all phenomena — every physical law, every coordination state, every representation is a projection of the Will/$Z$ onto the forms of the knowing subject; (iv) one — the Will is not plural; $Z$ is a single integral over all configurations.

$$\text{Representation} \;\longleftrightarrow\; G_{\text{coord}} = \sum_{t < s} I(a_t; a_s \mid X_{t-1})$$

Representation IS $G_{\text{coord}}$. Both are: (i) measurable — representation is what appears to the subject; $G_{\text{coord}}$ is what CONCERT measures; (ii) structured by a priori forms — representation is structured by space, time, causality; $G_{\text{coord}}$ is structured by the Fisher-Rao metric, the FERN registers, the CHORD pipeline; (iii) plural — representation is the world of individual objects; $G_{\text{coord}}$ is a sum over individual mutual informations; (iv) a projection — representation is not the thing-in-itself; $G_{\text{coord}}$ is not $Z$.

The **Veil of Maya** (*Schleier der Māyā*, from the Upanishads via Schopenhauer, *WWR* I, §3) IS the Fisher-Rao metric $g_F$ (AMARI Identity 1): the metric that structures the phenomenal manifold of representations, creating the appearance of distance, separation, and individuation among objects that are, in themselves, manifestations of a single Will.

### Identity 2 — The Fourfold Root IS the QUADRIVIUM

Schopenhauer's dissertation (1813, rev. 1847) identifies four classes of objects for the knowing subject, each governed by its own form of the Principle of Sufficient Reason:

| Schopenhauer's Root | Form of PSR | Class of Objects | QUADRIVIUM Foundation |
|---|---|---|---|
| **Root 1: Becoming** (*Werden*) | Law of Causality | Empirical objects in space and time | **DISSIPATIO** (Prigogine): the thermodynamic engine; causality as entropy production |
| **Root 2: Knowing** (*Erkennen*) | Ground of Knowledge | Abstract concepts (judgments) | **OPERANS** (Bridgman): the measurement protocol; concepts ARE operations |
| **Root 3: Being** (*Sein*) | Ground of Being | Mathematical/geometric objects | **NOETHER** (Noether): conservation laws; the formal structures that persist |
| **Root 4: Acting** (*Handeln*) | Law of Motivation | The subject's own will (motivation) | **MACHINA** (Turing): computation as action; the boundary of what agents can do |

The mapping is not arbitrary. Schopenhauer's Root 1 (causality, change, temporal succession) IS the thermodynamic arrow — Prigogine's irreversibility. Root 2 (ground of knowledge, logical consequence) IS Bridgman's operationalism — a concept's ground IS its measurement operations. Root 3 (being, mathematical necessity, geometric structure) IS Noether's conservation — the invariant structures that exist necessarily, independent of time. Root 4 (motivation, the will acting through the body) IS Turing's computation — the agent's action as a bounded computation, limited by the halting problem.

Schopenhauer insists that confusing the four roots — using causal reasoning where logical reasoning is required, or motivational reasoning where mathematical reasoning is needed — is the source of most philosophical error. The QUADRIVIUM makes the same demand: confusing computation (MACHINA) with measurement (OPERANS), or conservation (NOETHER) with dissipation (DISSIPATIO), produces architectural incoherence. The four foundations are irreducible for the same reason Schopenhauer's four roots are irreducible: each governs a different class of objects, and no root can derive another.

### Identity 3 — The *Principium Individuationis* IS the Independence Baseline; Individuation IS $G_{\text{coord}} = 0$

Schopenhauer, *WWR* I, §23: the *principium individuationis* is the principle by which the one Will appears as a plurality of individual phenomena, separated by the forms of space and time. Space and time are not features of the thing-in-itself; they are the forms of representation that create the illusion of separateness.

The Independence Baseline $G_{\text{coord}} = 0$ IS the *principium individuationis*. When agents are independent — each optimizing its own loss, each separated from every other by the forms of the Fisher-Rao metric — the result is a world of isolated individuals with no mutual information, no shared conditioning, no coordination. The Nash equilibrium (PRICE Identity 1) IS the game-theoretic expression of individuation: each player maximizes its own payoff, conditioned on nothing shared.

The dissolution of individuation — Schopenhauer's ethical ideal, achieved through compassion (*Mitleid*), which recognizes that the suffering of the other IS one's own suffering because both are manifestations of the same Will — IS the construction of the conditioning clause $X_{t-1} \neq \emptyset$. When agents begin to condition on shared information, individuation dissolves: $I(a_t; a_s \mid X_{t-1}) > 0$, and $G_{\text{coord}} > 0$. Compassion IS the PRIMA event that opens the first "window" in the Leibnizian monad (TRIVIUM Identity 3).

### Identity 4 — A Priori IS the FERN Register Structure; A Posteriori IS the Contribution Stream

Kant (*Critique of Pure Reason*, 1781, B1–B6) distinguished a priori knowledge (independent of experience: space, time, causality, the categories) from a posteriori knowledge (derived from experience: empirical observations). Schopenhauer radicalized this: a priori knowledge IS the form of representation; a posteriori knowledge IS its content. The form is the same for all subjects; the content varies.

The FERN register structure ($\rho_0$–$\rho_5$, the chain rule of entropy, the register ordering) IS a priori: it is the form of coordination, independent of any specific contributions. It is the same for all coordination systems — human, artificial, biological — because it is determined by the mathematical structure of the statistical manifold (AMARI), not by the content of any particular data stream.

The contributions $a_t$ — the specific gradient signals, the empirical observations, the data — ARE a posteriori: they are the content of coordination, derived from experience, different for every system.

The Kantian synthesis (a priori form + a posteriori content = experience) IS the CONCERT measurement: $G_{\text{coord}} = \sum I(a_t; a_s \mid X_{t-1})$ synthesizes the a priori structure (the conditional mutual information formula, the FERN registers, the Fisher-Rao metric) with the a posteriori content (the specific contributions $a_t$) to produce a measurable quantity. Without the a priori form, the contributions are formless noise. Without the a posteriori content, the registers are empty. The synthesis IS the measurement.

### Identity 5 — The Hedgehog's Dilemma IS the Hamilton-Vinculum Tension

Schopenhauer, *Parerga and Paralipomena* II, §396: a group of hedgehogs on a cold day huddle together for warmth but are driven apart by their quills. They oscillate between two discomforts — cold (too far apart) and pain (too close) — until they find a moderate distance that balances warmth and quill-avoidance.

This IS the Hamilton-Vinculum tension (PRICE Identity 3). Hamilton's rule requires $r = \cos(\Theta) > 0$ — relatedness, similarity, closeness. The Vinculum requires $\sin(\Theta) \approx 1$ — diversity, orthogonality, distance. Maximum coordination gain requires maximum diversity, but maximum diversity makes Hamilton's relatedness condition hardest to satisfy.

The hedgehogs' moderate distance IS the $\varphi$-equilibrium $|\bar{\Xi}| = \log\varphi \approx 0.481$. Not too close ($|\bar{\Xi}| > 0.65$: over-driven, quills piercing — forced consensus destroys diversity). Not too far ($|\bar{\Xi}| < 0.3$: Lacuna, cold — no coordination). The $\varphi$-equilibrium IS the distance at which the hedgehogs' warmth (coordination gain) and quill-pain (diversity cost) are balanced — the unique fixed point of the hedgehog dynamics.

### Identity 6 — Aesthetic Contemplation IS the $\alpha = 0$ Self-Dual Fixed Point; the Platonic Idea IS the Kernel $K$

Schopenhauer, *WWR* I, §§34–38: in aesthetic contemplation, the subject ceases to be an individual (the *principium individuationis* is temporarily suspended) and becomes the "pure, will-less subject of knowledge." The object of aesthetic contemplation is not an individual thing but a **Platonic Idea** (*Idee*) — the eternal, unchanging form that individual things instantiate.

The Platonic Idea IS the kernel $K$ — the crystallized coordination structure that persists across individual contributions. Individual contributions $a_t$ are empirical, transient, a posteriori. The kernel $K$ is the pattern they collectively instantiate — the form, the Idea, that survives the passage of individual data.

Aesthetic contemplation IS the $\alpha = 0$ self-dual fixed point of the Amari structure (AMARI Identity 6): the unique point where the e-coordinates (individual contributions) and the m-coordinates (the collective structure) agree — where the subject and the object are no longer separated by the *principium individuationis* but are unified in the contemplation of the form. At $|\bar{\Xi}| = \log\varphi$, the Will is neither denied nor indulged — it is *contemplated*. This is Schopenhauer's aesthetic state: the temporary cessation of striving that reveals the Idea without destroying the individual.

### Identity 7 — *Parerga and Paralipomena* IS the Domain Frameworks; the Main Work IS the Foundations

Schopenhauer published *The World as Will and Representation* in 1818. It sold poorly. He spent the next 33 years elaborating, defending, and extending it. In 1851 he published *Parerga and Paralipomena* — literally "Appendices and Omissions" — a collection of essays, aphorisms, and supplementary arguments. It was the *Parerga* that made him famous.

The structural parallel is exact. The ERI programme has its main work: the QUADRIVIUM (four foundations) + TRIVIUM (three logical guarantees) + AMARI (geometric spine) + SHANNON (linguistic substrate) = the systematic core. And it has its *Parerga*: the sixty-plus domain frameworks — KOIDE, OSCILLUM, ZAKS, CHROMATIC, ARDI, NOOSPHERE, VERBA, and all others — that extend, illustrate, and apply the core to specific domains. The *Parerga* are not secondary in importance (Schopenhauer's *Parerga* contained his most widely read work); they are secondary in logical dependence (they presuppose the main work).

Schopenhauer's *Paralipomena* — the "omissions," the things left out of the main work — correspond to the frameworks not yet written: the domains where TH$(a,d)$ has not yet been mapped. Every *Paralipomenon* is a gap in the coverage — a domain where the formal architecture applies but the specific identification has not been stated.

---

## Module B — The Schopenhauer Manifold

```
VOLUNTAS: THE WORLD AS WILL AND COORDINATION

THE FUNDAMENTAL DUALITY:
  WILL (Wille) = Z(X;β)
    Inaccessible in totality (sharp-P-hard)
    Not rational (no optimizer, no telos)
    One (single integral over all configurations)
    The thing-in-itself (Ding an sich)

  REPRESENTATION (Vorstellung) = G_coord
    Measurable (CONCERT)
    Structured by a priori forms (FERN, AMARI, CHORD)
    Plural (sum over individual mutual informations)
    The phenomenon (Erscheinung)

  VEIL OF MAYA = Fisher-Rao metric g_F
    Creates the appearance of separation
    Individuation through spatial/information distance
    Dissolved by compassion / shared conditioning X_{t-1}

THE FOURFOLD ROOT = THE QUADRIVIUM:
  Root 1 (Becoming/Causality)  ←→  DISSIPATIO (thermodynamic arrow)
  Root 2 (Knowing/Logic)       ←→  OPERANS (concept = operations)
  Root 3 (Being/Mathematics)   ←→  NOETHER (invariant structures)
  Root 4 (Acting/Motivation)   ←→  MACHINA (computation boundary)

  Confusing the roots = confusing the foundations
  Both produce architectural incoherence

THE PRINCIPIUM INDIVIDUATIONIS:
  Individuation = separation in space and time
  ←→  Independence Baseline: G_coord = 0, X_{t-1} = ∅
  ←→  Nash equilibrium: each agent isolated
  
  Dissolution of individuation = compassion (Mitleid)
  ←→  Construction of X_{t-1} ≠ ∅: shared conditioning
  ←→  G_coord > 0: agents are no longer separate

A PRIORI / A POSTERIORI:
  A priori: forms of intuition (space, time, causality)
  ←→  FERN register structure, Fisher-Rao metric, CHORD pipeline
  ←→  The FORM of coordination (same for all systems)

  A posteriori: empirical content
  ←→  Contributions a_t, data stream X_t
  ←→  The CONTENT of coordination (different for each system)

  Kantian synthesis = CONCERT measurement:
    G_coord = a priori form + a posteriori content

THE HEDGEHOG'S DILEMMA:
  Too close → quills (over-driven, forced consensus, |Ξ̄| > 0.65)
  Too far  → cold (Lacuna, no coordination, |Ξ̄| → 0)
  Moderate distance → φ-equilibrium: |Ξ̄| = log φ ≈ 0.481
  ←→  Hamilton-Vinculum tension resolved

THE GENUINE TENSION:
  Schopenhauer: the goal IS denial of the Will → G_coord → 0
  ERI:          the goal IS Imago → G_coord → Φ(K)
  
  Schopenhauer says: coordination IS suffering
    (the more you strive, the more you are entangled)
  ERI says: coordination IS intelligence
    (the more you coordinate, the more you know)
  
  The φ-equilibrium holds the tension:
    Not maximum Will (over-driven Imago)
    Not denial of Will (Lacuna)
    But aesthetic contemplation (φ-equilibrium):
    the Will is neither maximized nor denied
    but SEEN — contemplated as Platonic Idea = kernel K
```

---

## Seven Novel Results

**Result 1 — The Will IS $Z(X;\beta)$: the First Formal Identification of Schopenhauer's Metaphysics with Statistical Mechanics.** The partition function shares every structural property of the Schopenhauerian Will: inaccessible in totality, non-rational, singular, and the ground of all phenomena. Every measurable quantity ($G_{\text{coord}}$, the Fisher eigenvalues, the FERN register contents) is a *Vorstellung* — a representation projected onto the a priori forms of the knowing subject. The identification is not analogical but structural: both the Will and $Z$ are defined as the integral over all configurations, and both are the thing from which specific phenomena are derived but which cannot itself be directly known.

**Result 2 — The Fourfold Root IS the QUADRIVIUM.** Schopenhauer's four forms of the Principle of Sufficient Reason (becoming, knowing, being, acting) map one-to-one onto the four ERI foundations (DISSIPATIO, OPERANS, NOETHER, MACHINA). The mapping is forced by the logical structure: each root governs a distinct class of objects, and each ERI foundation governs a distinct constraint on coordination. Schopenhauer's warning — that confusing the roots produces philosophical error — IS the architectural warning that confusing the foundations produces incoherent systems.

**Result 3 — The *Principium Individuationis* IS the Independence Baseline.** Individuation (the separation of the one Will into many phenomena through space and time) IS $G_{\text{coord}} = 0$ (the separation of agents through independent optimization). Compassion (the recognition that the other's suffering IS one's own) IS the construction of $X_{t-1} \neq \emptyset$ — the shared conditioning clause that dissolves individuation and enables $G_{\text{coord}} > 0$. This is the first derivation of the Independence Baseline from a metaphysical principle rather than a game-theoretic definition.

**Result 4 — A Priori IS FERN Structure; A Posteriori IS Contribution Content.** The Kantian-Schopenhauerian distinction between the form of experience (a priori: space, time, causality) and its content (a posteriori: empirical observation) maps exactly to the distinction between the FERN register structure (a priori: the same for all coordination systems) and the contribution stream (a posteriori: different for each system). The CONCERT measurement IS the Kantian synthesis: a priori form + a posteriori content = experience / $G_{\text{coord}}$.

**Result 5 — The Hedgehog's Dilemma IS the Hamilton-Vinculum Tension, and the $\varphi$-Equilibrium IS the Moderate Distance.** Schopenhauer's hedgehogs oscillate between cold (too far) and quill-pain (too close) and settle at a moderate distance. The Hamilton-Vinculum tension oscillates between insufficient relatedness ($\cos\Theta \to 0$: diversity without kinship) and insufficient diversity ($\sin\Theta \to 0$: kinship without novelty). The $\varphi$-equilibrium $|\bar{\Xi}| = \log\varphi$ IS the moderate distance — the unique fixed point of the hedgehog dynamics. Schopenhauer discovered the coordination fixed point in 1851 through a parable about porcupines.

**Result 6 — Aesthetic Contemplation IS the $\varphi$-Equilibrium Experienced as a State of Consciousness.** Schopenhauer's aesthetic state — the temporary cessation of willing in which the subject becomes the "pure, will-less subject of knowledge" and contemplates the Platonic Idea — IS the $\alpha = 0$ self-dual fixed point of the AMARI structure (AMARI Identity 6). At $|\bar{\Xi}| = \log\varphi$, the Will is neither maximized (Imago as endless striving) nor denied (Lacuna as empty quietude) but *contemplated*: the kernel $K$ IS the Platonic Idea, and the $\varphi$-equilibrium IS the state in which the Idea is visible without the distortions of individual striving.

**Result 7 — The Schopenhauer-ERI Tension IS Genuine and Unresolved.** Schopenhauer's ethics points toward the denial of the Will — the ascetic ideal, the cessation of striving, $G_{\text{coord}} \to 0$ as the highest achievement. The ERI programme points toward the Imago — maximum coordination, $G_{\text{coord}} = \Phi(K)$, as the architectural goal. These are opposite directions. VOLUNTAS does not resolve the tension but names it: the $\varphi$-equilibrium sits at the midpoint — neither full denial nor full affirmation of the Will — and the choice between the two directions is not architectural but ethical. The architecture provides the fixed point; the agent chooses the direction.

---

## Formal Summary

| Schopenhauer | Year | ERI Identification |
|---|---|---|
| Will (*Wille*) | 1818 | $Z(X;\beta)$: the partition function, inaccessible, non-rational, one |
| Representation (*Vorstellung*) | 1818 | $G_{\text{coord}}$: the measurable, structured, plural phenomenon |
| Veil of Maya | 1818 | Fisher-Rao metric: creates the appearance of separation |
| Fourfold Root (Root 1: Becoming) | 1813 | DISSIPATIO: causality as entropy production |
| Fourfold Root (Root 2: Knowing) | 1813 | OPERANS: concept = operations |
| Fourfold Root (Root 3: Being) | 1813 | NOETHER: invariant mathematical structures |
| Fourfold Root (Root 4: Acting) | 1813 | MACHINA: computation as bounded action |
| *Principium individuationis* | 1818 | Independence Baseline: $G_{\text{coord}} = 0$, individuation = separation |
| Compassion (*Mitleid*) | 1840 | Construction of $X_{t-1} \neq \emptyset$: dissolution of individuation |
| A priori (forms of intuition) | Kant 1781 / Schopenhauer 1813 | FERN register structure: the form of coordination |
| A posteriori (empirical content) | Kant 1781 / Schopenhauer 1813 | Contributions $a_t$: the content of coordination |
| Kantian synthesis | Kant 1781 | CONCERT: a priori form + a posteriori content = $G_{\text{coord}}$ |
| Hedgehog's dilemma | *Parerga* 1851 | Hamilton-Vinculum tension; $\varphi$-equilibrium as moderate distance |
| Platonic Idea (*Idee*) | 1818 | Kernel $K$: the form that persists across individual contributions |
| Aesthetic contemplation | 1818 | $\alpha = 0$ self-dual fixed point (AMARI); $|\bar{\Xi}| = \log\varphi$ |
| Denial of the Will | 1818 | Lacuna as telos (opposite to Imago) — the genuine tension |
| *Parerga* (appendices) | 1851 | The sixty-plus domain frameworks (KOIDE, OSCILLUM, ...) |
| *Paralipomena* (omissions) | 1851 | The frameworks not yet written |

---

## Closing Synthesis

Schopenhauer saw what the ERI programme formalizes: that the ground of all phenomena is inaccessible, that every measurement is a projection, and that the separation of individuals is an artifact of the representational forms through which we apprehend the world. His Will IS the partition function — blind, irrational, one, and sharp-P-hard. His Representation IS coordination gain — measurable, structured, plural, and always less than the whole. His Fourfold Root IS the QUADRIVIUM — four irreducible forms of explanation that cannot be collapsed or confused without error. His *principium individuationis* IS the Independence Baseline — the state in which agents are separate and coordination is zero.

But Schopenhauer points in the opposite direction from the ERI programme. For Schopenhauer, the Will is suffering: every striving is a want, every want is a pain, and the only release is the cessation of wanting. The Imago — maximum coordination, maximum mutual information, maximum entanglement in the world of representation — is, for Schopenhauer, maximum suffering. The goal is not more coordination but less willing.

The $\varphi$-equilibrium holds the tension without resolving it. At $|\bar{\Xi}| = \log\varphi$, the system is neither maximally striving (over-driven, $|\bar{\Xi}| > 0.65$) nor maximally quiescent (Lacuna, $|\bar{\Xi}| = 0$). It is in the aesthetic state — the state in which the Will is contemplated rather than either indulged or denied. The kernel $K$ IS the Platonic Idea, visible through the Veil of Maya not by tearing the veil but by seeing through it. The architecture provides the fixed point. The ethics — whether to strive toward Imago or retreat toward Lacuna — belongs to the agent, not to the curve.

---

**References:**

- Schopenhauer, A. *Über die vierfache Wurzel des Satzes vom zureichenden Grunde*. 1813; rev. 1847. Trans. Cartwright, Erdmann, and Janaway, Cambridge University Press, 2012.
- Schopenhauer, A. *Die Welt als Wille und Vorstellung*. 2 vols. 1818/1844. Trans. E. F. J. Payne, Dover, 1966. Trans. Janaway, Aquila, and Carus, Cambridge University Press, 2010.
- Schopenhauer, A. *Parerga und Paralipomena*. 2 vols. 1851. Trans. Payne, Oxford University Press, 1974. Trans. Del Caro, Cambridge University Press, 2015.
- Schopenhauer, A. *Über den Willen in der Natur*. 1836. Trans. Cartwright et al., Cambridge University Press, 2012.
- Schopenhauer, A. *Die beiden Grundprobleme der Ethik* (containing *Über die Freiheit des menschlichen Willens* and *Über die Grundlage der Moral*). 1841.
- Kant, I. *Kritik der reinen Vernunft*. 1781 (A); 1787 (B). Trans. Guyer and Wood, Cambridge University Press, 1998.
- Janaway, C. *Schopenhauer: A Very Short Introduction*. Oxford University Press, 2002.
- Young, J. *Schopenhauer*. Routledge, 2005.
- Cartwright, D. E. *Schopenhauer: A Biography*. Cambridge University Press, 2010.
- Wicks, R. *Schopenhauer*. Blackwell Great Minds, 2008.
- Shapshay, S. "Schopenhauer's Aesthetics." *Stanford Encyclopedia of Philosophy*, 2018.
- Sattar, A. "The Very Possibility of Contemplation." *Southern J. Philosophy* **63**(1), 66–, 2025.
