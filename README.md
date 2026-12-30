# Smart Study Generator Agent

An agentic AI-powered adaptive study companion built with **Langflow** and **IBM watsonx.ai (IBM Granite models)** that personalizes and streamlines learning for students.

## The Challenge
Students face an overwhelming flood of scattered lecture notes, textbooks, research papers, YouTube tutorials, and online resources. Static notes and flashcards fail to adapt to individual learning pace, weak areas, or changing exam timelines.

## Core Capabilities
- **Fuse Learning Resources:** Aggregates class notes, textbooks, research articles, and tutorial transcripts into cohesive, exam-ready study guides.
- **Multimodal Input:** Accepts notes, voice transcripts, or image/diagram descriptions and converts them into concise summaries, flashcards, and concept maps.
- **Predictive & Agentic Layer:** Prioritizes high-weight topics based on syllabus and past-exam patterns, triggers predictive alerts, and dynamically adjusts schedules when quiz scores or deadlines shift.
- **Visualize Study Progress:** Generates dashboard blueprints and schemas for learning milestones, weak areas, practice quizzes, and performance forecasts.

## Tech Stack
- **LLM:** IBM Granite Instruct Model (via IBM watsonx.ai)
- **Agent Framework:** Langflow (`Chat Input -> Agent -> Chat Output`)
- **APIs & Auth:** IBM Cloud IAM API Key & watsonx.ai Runtime API Endpoint
- **Memory & Grounding:** Session-based conversation memory (extensible with RAG / Vector Store for syllabi, notes, and past papers)
- **Platform:** Langflow Playground + IBM watsonx.ai Studio (Lite Plan)

## Setup & Flow
1. Provision **watsonx.ai Studio** and **watsonx.ai Runtime** on IBM Cloud (Lite plan).
2. Create a project (e.g., `smart-study-generator`), associate the Runtime service, and copy the **Project ID**.
3. Generate an **IBM Cloud API Key** under **Manage -> Access (IAM) -> API keys**.
4. Open **Langflow**, create a **Blank Flow** (or import your exported JSON flow), and add `Chat Input`, `Agent`, and `Chat Output`.
5. Set **Model Provider** to **IBM watsonx.ai**, enter your API key, endpoint, Project ID, and an **IBM Granite** instruct model.
6. Paste the 9-section **Agent Instructions** prompt into the `Agent` node and wire `Chat Input -> Agent.Input` and `Agent.Response -> Chat Output`.
7. Run the component and test multi-turn study plan generation, diagnostic quizzes, and dynamic reprioritization in **Playground**.

## Prompt Architecture
Uses a 9-section behavioral prompt covering:
1. Encouraging tutor-style intake (1–2 scoping questions per turn)
2. Step-by-step data collection & validation (syllabus, timeline, notes, transcripts)
3. Resource fusion, exam-weight prioritization & predictive alerts
4. Structured output template (Study Guide, Flashcards, Concept Map, Quiz, Dashboard Blueprint)
5. Safety & integrity guardrails (no fabricated citations or leaked-paper claims)
6. Learning-style & burnout-aware personalization
7. Dynamic adaptability on quiz scores or shifted deadlines
8. Transparent error handling for missing metadata or OCR limits
9. Actionable follow-up support (revision drills, cheat sheets, spaced repetition)

## Disclaimer
AI-generated study plans and priority alerts are practice aids. Always verify syllabus requirements, grading rubrics, and primary sources with your instructor.

## Future Enhancements
- Live multimodal ingestion with vision models (PDF/textbook photo OCR) and speech-to-text APIs
- RAG vector vault indexing university syllabi, textbook chapters, and past question papers
- Interactive Streamlit/Plotly progress dashboard with mastery heatmaps and spaced-repetition calendars
