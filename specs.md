# GenAI Tower Web App Requirements and Research-Backed Timeline

## Product vision and learning goals

This application is a scroll-driven, single-page React web app that teaches the history and “stack” of modern Generative AI through a single metaphor: a **100‑storey building** (“GenAI Tower”). The audience is curious builders and engineers who understand basic programming but may not know the historical sequence or how the modern GenAI toolchain fits together.

The core idea is that **each conceptual breakthrough becomes a physical part of the tower**:

- **Foundations** represent the earliest neural ideas and the mathematics/data assumptions they rely on.
- **Columns and load-bearing beams** represent training algorithms and optimisation breakthroughs that made depth practical.
- **Bricks and rooms** represent representation learning (embeddings) and modular components (retrievers, indexes, vector stores).
- **Elevators and corridors** represent sequence modelling and attention—how information moves through a model.
- **Interior design and building services** represent alignment, safety, and productisation.
- **Rooftop and helipad** represent agents and tool-using systems: models that can “leave the building” and interact with the world via tools and workflows (function calling/tool calling, retrieval, web search, etc.). citeturn8view3turn8view2

A **single mascot** (a friendly “site engineer/explorer”) guides the user, physically travelling through the building as the user scrolls. The mascot acts as a narrative anchor: it “points” at objects, opens doors, rides elevators, and explains each concept in plain language with optional deep dives.

The app must meet two parallel goals:

- **Historical accuracy**: every major step shown in the tower must match the accepted research timeline and cite primary sources.
- **Intuition-first visuals**: each step must provide a clear mental model—what changed, why it mattered, what it enabled next.

## Research-backed chronological storyline and concept map

The tower’s storyline should be chronological in “breakthrough order” while still teaching the dependency graph (later pieces require earlier ones). The milestones below are presented as the canonical narrative path; the UI can optionally branch into “side rooms” (vision GenAI, multimodal GenAI) without breaking the main climb.

### Foundational era: the first artificial neurons and learnable weights

A starting point for “a single neuron” in the modern sense is the early formalisation of neurons as simple thresholded units that can be wired into networks—an influential framing by entity["people","Warren McCulloch","neural nets pioneer"] and entity["people","Walter Pitts","logician neuro model"] in 1943. This milestone should be visualised as the **first poured foundation slab**: a tiny circuit-like “neuron tile” with inputs, a weighted sum, and an on/off output. citeturn3search12

The next leap is the perceptron: a learnable linear classifier that adjusts weights from examples—associated with entity["people","Frank Rosenblatt","perceptron inventor"] (late 1950s). In the building, this becomes the **first set of bricks** laid with a “learning wrench” that tightens/loosens weights. citeturn3search9turn3search17

### Making depth practical: backpropagation and training multi-layer networks

Deep networks are not just “more neurons”; they require a viable training method. A historically important thread is reverse-mode differentiation/backpropagation appearing in early form in entity["people","Paul Werbos","backprop thesis author"]’s 1974 work, and then becoming widely influential in the 1986 backprop procedure popularised by entity["people","David Rumelhart","backprop researcher"], entity["people","Geoffrey Hinton","deep learning pioneer"], and entity["people","Ronald Williams","backprop coauthor"]. For the tower metaphor, backprop should be a **central load-bearing column** that appears and locks into place, enabling the building to rise beyond a few layers. citeturn13search5turn3search2

### From single neurons to character recognition: convolution and practical pattern recognition

For “a complex character recognition machine learning model,” the most teachable canonical example is convolutional neural networks for handwritten digit/document recognition. entity["people","Yann LeCun","cnn pioneer"] and coauthors describe CNN-based document recognition systems and show CNN performance on standard handwriting tasks (LeNet family). In the tower, this becomes a **factory floor** where the mascot watches “filters” (convolution kernels) slide over an image like stencils, gradually assembling a recognition result. citeturn3search3turn3search19

A later inflection point for “deep learning goes mainstream” is the 2012 ImageNet deep CNN result (often referred to as AlexNet), showing large-scale training and improved image classification accuracy; this is a natural place to introduce “compute as scaffolding” (GPUs, data scale) as temporary cranes around the tower. citeturn9search0

### The meaning layer: embeddings, vector space models, and semantic similarity

To reach semantic search and vector databases, the story should explicitly connect **older IR vector-space ideas** to **neural embeddings**.

In information retrieval, vector-space modelling of documents and queries is a classic formal approach (mid-1970s), which makes it natural to teach “similarity as geometry” (distance/angle in a space). In the building, this is a **geometry-themed lobby**: documents are points on a map. citeturn6search2

Traditional sparse retrieval signals like TF‑IDF and related term-weighting methods are a useful stepping stone because they are interpretable “hand-built vectors” before learned dense embeddings. The tower should represent this as an early **mailroom filing system**: documents are labelled by keywords. citeturn10search3turn10search15

Neural embeddings then become the “stronger bricks.” Word embedding models such as word2vec (2013) and GloVe (2014) are primary references for the idea that semantics can be captured in dense vectors learned from large text corpora. In the tower, each word becomes a **brick with coordinates**, and similar bricks naturally “stack near each other.” citeturn4search1turn10search2

At the sentence level, approaches like Sentence‑BERT explicitly motivate why naïve BERT representations are not directly suitable for efficient semantic similarity search, and introduce sentence embeddings that can be compared with cosine similarity. This is the right moment to teach “semantic search ≠ keyword search.” In the building, this becomes a **library room** where the mascot asks a question and a “meaning compass” retrieves conceptually similar books even with different wording. citeturn10search8turn10search0

Dense retrieval for open-domain QA (dual-encoder retrievers) provides the historical bridge into modern retrieval stacks: it formalises building an index over dense vectors and retrieving relevant passages at runtime, outperforming strong sparse baselines in reported settings. In the tower, this becomes the **first real elevator system**: you can jump quickly to the most relevant floors instead of walking every hallway. citeturn10search5turn10search1

### Sequence modelling to transformers: attention becomes the express lift

Before transformers, sequence-to-sequence learning with recurrent networks (including LSTMs) establishes the “encode → decode” frame for translation and other sequence tasks. This is where you introduce memory, vanishing gradients, and why LSTMs mattered. In visuals: a **long corridor** where the mascot tries to carry a message from one end to the other; LSTM appears as a **memory vault door** that preserves the message. citeturn4search8turn14search0

Attention then resolves a central bottleneck of compressing an entire input sequence into a single fixed vector by letting the decoder focus on different parts of the source when generating each output token. In the building, attention is a **spotlight system** that moves across the source sentence blueprint. citeturn4search2turn14search1

Transformers (2017) replace recurrence with attention-only architectures and enable far greater parallelism in training. In the tower metaphor, this is when the building installs a **panoramic, all-to-all intercom**: every token can “talk” to every other token (via self-attention), and construction speeds up. citeturn4search3turn4search7

### Large language models and alignment: pretraining, scaling, instruction following

The modern LLM era is best explained as: **(1) transformer backbone + (2) large-scale pretraining + (3) scaling + (4) alignment/instruction tuning**.

BERT is a key milestone for bidirectional transformer pretraining for language understanding tasks (masked LM and related objectives), while early GPT-style work demonstrates generative pretraining followed by task adaptation. In the tower, this is a **massive interior fit-out**: the building learns general structure before being customised for specific rooms. citeturn5search4turn5search1

A widely cited scaling milestone is GPT‑3, which emphasises that scaling up autoregressive language models can unlock strong few-shot behaviours via prompting. In the tower, this becomes a **construction crane multiplying**: more floors and more materials produce emergent capability improvements. citeturn5search2turn5search14

Survey work on pre-trained models frames the broader consensus shift: large-scale pretraining becomes a dominant backbone approach for downstream tasks, driven by data and compute availability. That perspective should be a dedicated “overview landing” in the middle floors. citeturn16view0

For instruction following and reduced harmful/toxic outputs, InstructGPT-style RLHF (2022) provides a primary narrative: supervised fine-tuning on demonstrations followed by preference modelling and reinforcement learning improves alignment to user intent (as reported in the paper). In the tower, this becomes an **interior designer stage**: the mascot works with human feedback “blueprints” to make the building more usable and safer for visitors. citeturn5search3turn5search15

### Retrieval-augmented generation and vector databases: grounding the tower with a library annex

RAG (as formalised in the 2020 “Retrieval‑Augmented Generation” work) is the cornerstone for explaining why retrieval matters even when “knowledge is in parameters”: retrieval adds access to an external, updateable store and allows provenance-like behaviour (by showing retrieved passages). The tower visual should depict this as a **library annex** attached to the building, with a conveyor belt feeding retrieved pages into the generator room. citeturn6search0turn6search8

Vector databases must be explained as: **storage + indexing + similarity search**, usually using approximate nearest neighbour (ANN) methods because brute-force distance to every vector doesn’t scale.

- FAISS (2017) is a canonical reference for billion-scale similarity search design and GPU acceleration for similarity search workloads. In the tower, this is a **high-speed freight elevator system** built to move huge “vector crates.” citeturn6search1turn6search9  
- HNSW explains a high-performing graph-based ANN structure: a layered proximity graph where upper layers provide long-range “shortcuts” and lower layers refine neighbourhood search. Visually, this is a **multi-level skybridge network** between floors: you start at a high skybridge (coarse search) and descend to local walkways (fine search). citeturn17search0turn17search5  
- A practical explanation from vector search vendors notes that production vector search typically uses ANN indexing to achieve millisecond retrieval at scale; this can be used as a “product reality” reference alongside the research papers. citeturn0search23

If you choose to reference “vector stores” in OpenAI platform terms (optional feature inside the app), OpenAI’s documentation describes a vector store as a collection of processed files used for file search, and notes that file search requires a knowledge base in a vector store. That provides an authoritative grounding for “RAG in practice” through hosted vector-store tooling. citeturn15search0turn15search1

### Agents, agentic workflows, and agentic collaboration: the helipad and helicopter

Agents are best taught as: **LLM + tools + control flow + memory/knowledge**, where tool calling/function calling is the interface between model reasoning and external actions. OpenAI’s function calling documentation is a direct reference for the tool-call flow concept. citeturn8view3

A research-grounded behavioural pattern is ReAct (“reasoning + acting” interleaving), which demonstrates combining reasoning traces with tool actions to improve task success and interpretability in reported benchmarks. Visually, this is where the mascot begins to **press buttons and operate machinery**, not just read plaques. citeturn6search3turn6search7

For modern “agentic workflows” as deployed systems, OpenAI’s agent documentation frames agents as systems that can accomplish tasks from simple to open-ended, and highlights a toolkit approach (models, tools, knowledge/vector stores, control-flow logic). This supports the tower’s rooftop narrative: the building becomes an **operational headquarters**, not just a museum. citeturn8view1turn8view0turn8view2

For “agentic collaboration,” multi-agent frameworks (for example AutoGen) explicitly focus on composing multiple conversable agents that cooperate to accomplish tasks, and provide an implementation reference for multi-agent conversation patterns. In the metaphor, this is the **helipad fleet**: multiple helicopters coordinate from the same roof, each specialising in a job. citeturn7search6turn7search2

To distinguish “workflows” from “agents” in an implementation-oriented way, LangGraph documentation explicitly contrasts predetermined workflow paths versus dynamic agent behaviour/tool usage. This difference should become a dedicated “control room” floor where the mascot chooses between a fixed checklist and an adaptive plan. citeturn7search3

## Visual system and interaction design

The application must implement a “scrollytelling” experience: the user scrolls down the page, but the camera metaphorically moves **up** the building. Objects appear, animate, and disappear as milestones change.

image_group{"layout":"carousel","aspect_ratio":"16:9","query":["skyscraper cutaway illustration museum floors","neural network perceptron diagram illustration","transformer attention architecture diagram","HNSW graph approximate nearest neighbor illustration"],"num_per_query":1}

### Required visual primitives

The app must be built from reusable primitives so new floors/chapters can be added without rewriting animation logic.

**Building primitives**

- `Foundation` (basement + slab): shows neuron, perceptron, backprop column anchors.
- `Floor` (one storey): contains `Room`s; each room hosts one concept.
- `VerticalTransport` (elevator/stairs/skybridges): used to teach sequence, attention, ANN shortcut search.
- `Roof + Helipad`: used to teach agent tool use + multi-agent collaboration.
- `Sky`: used for “future/next decade” hints without making speculative claims.

**Concept objects (examples tied to the required curriculum)**

- Neuron: input arrows, weights, summation node, threshold gate.
- CNN filter stencil: sliding window over pixels; feature maps stacking.
- Vector points: document dots that cluster; query dot; nearest-neighbour circle.
- ANN index: multi-layer HNSW-like bridges (coarse→fine travel).
- Transformer: token blocks connected by attention lines; “all-to-all” moment.
- RAG pipeline: retriever pulling pages from library annex → generator producing answer with citations.
- Agent: tool belt icons (search, files, calculator), plus a visible control-flow “graph” room.

### Mascot behaviour requirements

The mascot is a persistent character with:

- A **position** in building coordinates (x, y, floor index).
- A **pose/state machine** (idle, walking, pointing, reading plaque, operating tool, riding elevator, waving at helipad).
- A **speech bubble** system with 2 layers:
  - “Core explanation” (short, always visible)
  - “Deep dive” (expandable; includes math/diagrams and references)

Narratively, the mascot must shift tone across floors:

- Early floors: “Why this matters” and simple mechanics.
- Middle floors: “How representation becomes geometry.”
- Upper floors: “How systems are composed (retrieval + generation + tools).”

### Scroll and animation rules

The scroll system must satisfy:

- **Scene pinning**: the building stays visually stable in the viewport while the scroll progress advances the narrative.
- **Deterministic transitions**: each milestone has `enter`, `active`, and `exit` phases.
- **Appear/disappear rules**: objects must fade/slide/scale in; and fade/slide out; no abrupt pop.
- **Progress-driven micro-animations**: within a floor, the animation should be tied to scroll progress (e.g., attention lines intensify, nearest neighbours highlight).
- **Reduced motion**: respect `prefers-reduced-motion` by replacing large animations with simple fades and direct state changes.

### Information layout

On desktop:

- Left (or centre): building visual canvas.
- Right: narrative panel (title, year range, 1–2 paragraph explanation, “deep dive”, “sources” accordion, glossary links).

On mobile:

- Top: simplified building slice (or a “mini-map” with the current floor highlighted).
- Bottom: narrative panel with swipeable cards.

### Accuracy and citations in the UI

Each milestone must have a “Sources” section that lists primary sources (papers, official docs) and, where used, secondary explanatory sources. The UI must make it clear **what a source supports** (for example: “Introduced transformer architecture,” “Defines RAG formulation,” “Describes tool calling flow”). This is essential for “accurately depict history” and mirrors how RAG-style systems emphasise provenance. citeturn6search0turn8view3

## Functional requirements

### Core user experience

The MVP must support:

- Continuous scroll narrative from the foundation to the helipad.
- A visible “floor indicator” (e.g., Floor 01 … Floor 100) plus “era labels” (Foundations, Representation, Transformers, LLMs, Retrieval, Agents).
- A table-of-contents overlay to jump to any milestone (jumping animates the camera to the destination).
- A glossary drawer for key terms: neuron, weights, gradient, convolution, embedding, cosine similarity, ANN, transformer, pretraining, RLHF, RAG, tool calling, workflow, multi-agent.

### Curriculum coverage

The implemented path must include, at minimum, these conceptual floors/rooms in order:

- Single neuron model and networks (thresholded neuron foundations). citeturn3search12
- Perceptron and learnable weights. citeturn3search9
- Backpropagation and why it enables depth. citeturn3search2turn13search5
- CNNs for character recognition/document recognition. citeturn3search3
- “Compute + data scale” inflection (deep CNN era). citeturn9search0
- Vector-space view of retrieval (sparse vectors) and TF‑IDF as bridge. citeturn6search2turn10search3
- Embeddings as dense vectors (word2vec/GloVe). citeturn4search1turn10search2
- Sentence embeddings and semantic similarity retrieval intuition. citeturn10search8
- Dense retrieval and indexing over embeddings. citeturn10search5
- Attention and the bottleneck it fixes. citeturn4search2
- Transformers and why they changed scaling/training parallelism. citeturn4search3
- Pretraining as the backbone paradigm (BERT/GPT and survey framing). citeturn5search4turn16view0
- Scaling and few-shot prompting (GPT‑3). citeturn5search2
- Instruction following + RLHF (InstructGPT). citeturn5search3
- RAG: retrieval + generation with a dense index and produced outputs grounded in retrieved passages. citeturn6search0
- Vector database internals: ANN idea, FAISS-style similarity search practicality, and HNSW-style “shortcut layers.” citeturn6search1turn17search0turn0search23
- Agents: tool calling flow and why “actions” are different from pure generation. citeturn8view3turn8view2
- Agentic workflows vs agents (deterministic control flow vs adaptive tool use). citeturn7search3turn8view1
- Agentic collaboration (multi-agent conversation frameworks). citeturn7search6

### Optional interactive “labs” as stretch goals

If implemented, these labs must use small, deterministic datasets to remain fast and debuggable:

- **Semantic Search Lab**: user searches a small set of documents; UI shows similarity ranking and highlights “semantic neighbours.”
- **Vector DB Lab**: shows a 2D projection of embeddings and illustrates ANN shortcuts (graph edges).
- **RAG Lab**: shows retrieval step + answer composition step; uses prewritten passages and produces a templated “answer with citations” (no live LLM required for MVP).
- **Agent Lab**: shows a toy tool-calling flow (a stepper that visually demonstrates: prompt → tool call → tool output → final response), modelled after the documented tool calling flow. citeturn8view3

## Technical requirements and architecture for a single-page React build

### Stack and constraints

- Single-page React app (SPA), built with TypeScript.
- Must be deployable as static assets (no required backend for MVP).
- All narrative content must live in a structured data file (JSON or TS module) so the building can be extended without refactoring.
- Animation must be GPU-friendly (transform/opacity-based), avoiding layout thrash.

### Suggested high-level architecture

**Rendering layers**

- `StoryStage`: the pinned visual stage (SVG or Canvas).
- `NarrationPanel`: the text panel and citations.
- `ScrollController`: computes scroll progress and current milestone, broadcasts via context/store.

**State model**

- Global state: `currentMilestoneId`, `scrollProgress`, `reducedMotion`, `uiState` (toc open, glossary open).
- Derived state: `currentFloor`, `era`, `activeObjects[]`.

**Data-driven milestone schema**

Each milestone must include narrative, visuals, and citations. Example schema (illustrative):

```ts
type Citation = {
  label: string;          // e.g., "McCulloch & Pitts (1943)"
  kind: "paper" | "doc" | "blog";
  year: number;
  whyItMatters: string;   // 1 sentence
  url: string;            // stored for the app, not printed by the assistant
};

type VisualObject = {
  id: string;
  sprite: string;         // asset key
  layer: "background" | "mid" | "foreground" | "ui";
  initial: { x: number; y: number; scale: number; opacity: number; rotation?: number };
  enter: { type: "fade" | "slide" | "scale" | "path"; durationMs: number };
  exit: { type: "fade" | "slide" | "scale"; durationMs: number };
  onProgress?: { from: number; to: number; effect: "highlight" | "connect" | "pulse" | "move" };
  ariaLabel?: string;
};

type Milestone = {
  id: string;
  floorStart: number;     // 1..100
  floorEnd: number;       // >= floorStart
  yearLabel: string;      // e.g., "1943", "2017", "2020–2022"
  title: string;
  summary: string;        // short
  explanation: string;    // 1–2 paragraphs
  deepDive?: string;      // optional longer text
  buildingMetaphor: string; // e.g., "load-bearing column", "skybridge shortcuts"
  mascotScript: { cue: string; text: string }[];
  visuals: VisualObject[];
  citations: Citation[];
  glossaryTerms: string[];
};
```

### Scroll engine requirements

The scroll engine must provide:

- A single source of truth for progress (0..1 per milestone, plus overall).
- Pinning for the stage and smooth seeking when jumping to a milestone.
- Stable frame rate on mid-range mobile devices (target 50–60fps for normal mode; reduced motion mode can be lower).

### Accessibility and quality gates

- Keyboard navigation for TOC and glossary.
- Screen-reader readable narrative (don’t bury all meaning in visuals).
- `prefers-reduced-motion` support.
- Performance budget: lazy load non-critical assets; preload only the next milestone’s assets.

### Testing and maintainability

- Unit tests for: milestone data validity; scroll-to-milestone mapping; glossary link integrity.
- Visual regression testing is optional but recommended.
- Linting and formatting must be included (TypeScript strict mode recommended).

## Codex-ready build brief using OpenAI Cookbook practices

This section is written so it can be pasted into a coding agent workflow with minimal translation, and it aligns with OpenAI guidance that Codex outputs improve when it can validate its work and when tasks are broken into smaller steps with reproducible checks. citeturn1view1turn1view0

### Repository-level agent instructions

Codex supports repository guidance files like `AGENTS.md`, which are explicitly called out as a way to tell Codex how to navigate a codebase and run tests. citeturn11view0turn12search0

Include an `AGENTS.md` at the repo root with:

- Project overview (GenAI Tower SPA; scroll-driven scrollytelling).
- Build commands (dev, build, test, lint).
- Definition of done (below).
- Rules: keep it static-hostable; content data-driven; reduced motion support; accessibility checks.

### Definition of done

The build is complete when:

- The app renders a 100-floor building mini-map and a pinned stage.
- At least 16 milestones (covering the required curriculum list) are implemented end-to-end with:
  - visuals that appear/disappear via scroll
  - mascot movement cues
  - narrative panel
  - citations list per milestone
- A TOC jump works for all implemented milestones.
- Reduced motion mode works and is visually stable.
- Tests and lint pass locally.

### Codex task prompt template

Below is a single prompt you can give Codex. It follows the documented “include validation steps” advice and encourages iterative verification. citeturn1view1turn1view0

```text
Build a single-page React + TypeScript scrollytelling app called "GenAI Tower".
Core concept: a pinned visual stage shows a 100-storey building; scrolling progresses through milestones of GenAI history; objects appear/disappear; a mascot moves and explains each milestone.

Hard requirements:
- Static-hostable SPA (no backend required).
- Data-driven milestones (JSON/TS module): each milestone includes floor range, title, year label, explanation, visuals list, mascot script, and citations list.
- Pinned stage + scroll-driven transitions: each milestone has enter/active/exit states.
- TOC overlay to jump to milestones.
- Glossary drawer.
- prefers-reduced-motion support.
- Accessibility: keyboard navigable TOC + glossary; aria labels for key visuals.

Milestones to implement initially (minimum set):
- 1943 neuron model foundations
- 1958 perceptron
- 1974/1986 backprop
- 1998 CNN document/character recognition
- 2012 deep CNN at scale
- 1975 vector space model + 1988 tf-idf bridge
- 2013 word embeddings
- 2019 sentence embeddings for semantic similarity
- 2020 dense retrieval index concept
- 2014 seq2seq + attention idea
- 2017 transformer
- 2018+ pretraining (BERT/GPT)
- 2020 scaling (few-shot)
- 2022 instruction tuning / RLHF
- 2020 RAG
- 2017+ vector similarity search + HNSW shortcuts
- 2022+ agents/tool calling
- 2024+ multi-agent collaboration

Implementation notes:
- Use an SVG-based stage for the building and animated objects.
- Use a scroll controller to map viewport scroll to milestone progress.
- Keep animations transform/opacity-based for performance.
- Include basic unit tests for milestone schema validation and scroll mapping.
- Include npm scripts: dev, build, test, lint.

Validation steps:
- Run dev server and confirm milestone transitions.
- Run tests and lint; fix failures.
- Confirm reduced motion behaviour by forcing the setting.
```

### Optional “GenAI inside the tower” extension

If you later want the mascot to demonstrate *live* agent/tool behaviour, OpenAI provides a documented tool calling flow and agent/agent SDK tooling; this can become an advanced rooftop “control room” feature after the MVP works. citeturn8view3turn8view2turn8view0turn8view1