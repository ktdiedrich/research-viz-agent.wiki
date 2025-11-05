# Research-viz-agent


## Usage 

* Query MCP sites for references

  `uv run python -m research_viz_agent.cli "lung cancer detection"`

  `uv run python -m research_viz_agent.cli "lung nodule detection"`

  `uv run python -m research_viz_agent.cli "lung nodule measurement"`

* Look at queries embedded in the RAG-store
  `uv run python scripts/visualize_rag_tracking.py --html rag_chart.html`

[rag_chart.html](https://github.com/user-attachments/files/23377489/rag_chart.html)
<img width="1219" height="659" alt="Screenshot 2025-11-05 152040" src="https://github.com/user-attachments/assets/db742224-09f2-4983-9fb0-6a04c185da85" />
