# Research-viz-agent


`Research-viz-agent` is a medical AI Research RAG Store vector database that converts medical computer vision research papers and AI models into semantic embeddings for intelligent retrieval, enabling meaning-based search that finds conceptually related documents and provides evidence-based context to augment AI-generated summaries. 

`Research-viz-agent` lets the user make one query such as `"lung cancer detection"` that searches three collections of Artificial Intelligence (AI) research at once and save the results in a RAG-store where the combined results can be queried for AI generated summaries saving time and effort in collecting research.



Research-viz-agent also runs as a [service with an API](https://github.com/ktdiedrich/research-viz-agent/wiki/Service-Agent).

## Workflow 

Research-viz-agent follows the agent pattern: Perception (MCP tools) → Reasoning (LLM) → Action (generating summaries, storing results) → Memory (RAG store in vector database).

```
User Query
    ↓
MedicalCVResearchAgent (Main Coordinator)
    ↓
LangGraph Workflow (State Machine)
    ↓
MCP Tools (Data Retrieval)
    ↓
LangChain (AI Summarization)
```

## Data sources
  * http://arxiv.org
  * https://pubmed.ncbi.nlm.nih.gov/
  * https://huggingface.co/

## [Key usages](https://github.com/ktdiedrich/research-viz-agent/wiki/Key%E2%80%90usages)

## [Medical Computer vision use cases](https://github.com/ktdiedrich/research-viz-agent/wiki/Medical-CV-Use-Cases)

## Usage 

* Query MCP sites for references

  `uv run python -m research_viz_agent.cli "lung cancer detection"`

  `uv run python -m research_viz_agent.cli "lung nodule detection"`

  `uv run python -m research_viz_agent.cli "lung nodule measurement"`

### Look at queries embedded in the RAG-store

  `uv run python scripts/visualize_rag_tracking.py --html rag_chart.html`
<img width="1219" height="659" alt="Screenshot 2025-11-05 152040" src="https://github.com/user-attachments/assets/db742224-09f2-4983-9fb0-6a04c185da85" />

### Look at the embedding space. Papers from the two sources cluster separately. 
`uv run python scripts/visualize_rag_embeddings.py --chroma-db chroma_db_github --html report.html`
<img width="1184" height="740" alt="Screenshot 2025-11-05 153229" src="https://github.com/user-attachments/assets/092286ac-7245-4d16-8132-0af2d04b762a" />

### Embedding space clustering can also be viewed in 3 dimensions.
`uv run python scripts/visualize_rag_embeddings.py --chroma-db chroma_db_github --3d  --output embedding-viz3d.png` 
<img width="1200" height="1200" alt="embedding-viz3d" src="https://github.com/user-attachments/assets/ea88c525-62b5-4b24-a778-98f426ca89fe" />

### Query the RAG-store for records
`uv run python -m research_viz_agent.cli --rag-search "deep learning medical imaging" --csv output/deep-learning.csv`

#### Export to spreadhsheet for analysis and viewing

Export the result in to a spreadsheet format for convenient viewing and note taking.
<img width="1778" height="128" alt="Screenshot 2025-11-05 163921" src="https://github.com/user-attachments/assets/7f0fde83-68fc-45a3-980d-8f9f31a292f6" />

[deep-learning.csv](https://github.com/user-attachments/files/23378702/deep-learning.csv)

Records are summarized for an AI researcher specializing in medical computer vision by the selected LLM.