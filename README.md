# GenAI Tower

A scroll-driven, single-page React web app that teaches the history and "stack" of modern Generative AI through a single metaphor: a **100-storey building** ("GenAI Tower"). 

Built for curious builders and engineers, this application provides a historical timeline of generative AI development, from the first artificial neurons in 1943 to modern multi-agent systems.

## 🚀 Product Vision & Learning Goals

The core idea is that **each conceptual breakthrough becomes a physical part of the tower**:
- **Foundations**: The earliest neural ideas and mathematics (Neurons, Perceptrons).
- **Columns & Load-Bearing Beams**: Training algorithms like Backpropagation.
- **Bricks & Rooms**: Representation learning (Embeddings) and architectures (CNNs).
- **Elevators & Corridors**: Sequence modeling and Attention.
- **Interior Design & Services**: Pretraining, Scaling, and Alignment (RLHF).
- **Library Annex**: Retrieval-Augmented Generation (RAG) and Vector Databases.
- **Rooftop & Helipad**: Agents, Tool calling, and Agentic Collaboration.

A friendly **Site Engineer Mascot** guides the user, explaining concepts along the way with intuitive visuals and research-backed citations.

## 📚 Curriculum / Milestones Covered

The application traces a carefully researched, historically accurate timeline:

- **1943:** Neuron model foundations
- **1958:** Perceptron
- **1974/1986:** Backpropagation
- **1998:** CNN document/character recognition
- **2012:** Deep CNN at scale
- **1975/1988:** Vector space model & TF-IDF bridge
- **2013:** Word embeddings
- **2019:** Sentence embeddings for semantic similarity
- **2020:** Dense retrieval index concept
- **2014:** Seq2Seq + attention idea
- **2017:** Transformer
- **2018+:** Pretraining (BERT/GPT)
- **2020:** Scaling (Few-shot prompting)
- **2022:** Instruction tuning & RLHF
- **2020:** Retrieval-Augmented Generation (RAG)
- **2017+:** Vector similarity search + HNSW shortcuts
- **2022+:** Agents and tool calling
- **2024+:** Multi-agent collaboration

## 🛠️ Architecture & Tech Stack

- **Framework**: React.js (Single-Page Application)
- **Language**: TypeScript
- **Graphics/Animation**: SVG/Canvas with GPU-friendly CSS animations (transform/opacity-based)
- **Hosting**: Static-hostable (no backend required for MVP)

### High-level Components
- **StoryStage**: Pinned visual canvas where the 100-floor tower is rendered.
- **NarrationPanel**: Text panel holding explanations, timelines, and citations.
- **ScrollController**: A central scroll engine mapping scroll progress to milestone visibility and animations.

Data for milestones and narrative content is completely separated into a data store (JSON or TS modules) to maintain modularity.

## ⚙️ Getting Started

### Prerequisites
- Node.js (v18+)
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/history-of-gen-ai.git
   cd history-of-gen-ai
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and navigate to `http://localhost:3000` to start exploring the tower.

## 🧪 Testing and Quality
- **Unit Testing**: Tests validating milestone schema integrity and scroll mapping.
- **Accessibility**: Includes keyboard navigation, `prefers-reduced-motion` support, and proper ARIA labels.
- **Performance**: Assets are lazy-loaded, ensuring a stable frame rate without heavy rendering penalties.

## 🧠 Optional Interactive Labs (Stretch Goals)
Future enhancements might include dynamic interactive labs inside the tower using small, deterministic datasets:
- **Semantic Search Lab**: Visualizing similarity ranking.
- **Vector DB Lab**: 2D projection of embeddings + ANN shortcuts.
- **RAG Lab**: Exploring retrieval and answer synthesis.
- **Agent Lab**: Demonstrating toy tool-calling flows visually.

---
*Built to accurately depict history and provide an intuition-first mental model of modern AI.*
