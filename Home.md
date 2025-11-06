# Research-viz-agent

`Research-viz-agent` Lets the use make one query such as `"lung cancer detection"` that searches three collections of Artificial Intelligence (AI) research at once and save the results in a RAG-store where the combined results can be queried for AI generated summaries saving time and effort in collecting research.

A Medical AI Research RAG Store is a vector database that converts medical computer vision research papers and AI models into semantic embeddings for intelligent retrieval, enabling meaning-based search that finds conceptually related documents and provides evidence-based context to augment AI-generated summaries.

## [Key usages](https://github.com/ktdiedrich/research-viz-agent/wiki/Key%E2%80%90usages)

## [Medical Computer vision use cases](https://github.com/ktdiedrich/research-viz-agent/wiki/Medical-CV-Use-Cases)

## Usage 

* Query MCP sites for references

  `uv run python -m research_viz_agent.cli "lung cancer detection"`

  `uv run python -m research_viz_agent.cli "lung nodule detection"`

  `uv run python -m research_viz_agent.cli "lung nodule measurement"`

* Look at queries embedded in the RAG-store

  `uv run python scripts/visualize_rag_tracking.py --html rag_chart.html`
<img width="1219" height="659" alt="Screenshot 2025-11-05 152040" src="https://github.com/user-attachments/assets/db742224-09f2-4983-9fb0-6a04c185da85" />

`uv run python scripts/visualize_rag_embeddings.py --chroma-db chroma_db_github --html report.html`
<img width="1184" height="740" alt="Screenshot 2025-11-05 153229" src="https://github.com/user-attachments/assets/092286ac-7245-4d16-8132-0af2d04b762a" />

`uv run python scripts/visualize_rag_embeddings.py --chroma-db chroma_db_github --3d  --output embedding-viz3d.png` 
<img width="1200" height="1200" alt="embedding-viz3d" src="https://github.com/user-attachments/assets/ea88c525-62b5-4b24-a778-98f426ca89fe" />

* Query the RAG-store for records
`uv run python -m research_viz_agent.cli --rag-search "deep learning medical imaging"`

```
1. Survey on deep learning for pulmonary medical imaging.
   Source: PUBMED
   Type: Paper
   URL: https://pubmed.ncbi.nlm.nih.gov/31840200/
   Preview: Title: Survey on deep learning for pulmonary medical imaging.  Authors: Ma J, Song Y, Tian X, Hua Y, Zhang R, Wu J  Abstract: As a promising method in artificial intelligence, deep learning has been p...

2. Deep Learning Techniques to Diagnose Lung Cancer.
   Source: PUBMED
   Type: Paper
   URL: https://pubmed.ncbi.nlm.nih.gov/36428662/
   Preview: Title: Deep Learning Techniques to Diagnose Lung Cancer.  Authors: Wang L  Abstract: Medical imaging tools are essential in early-stage lung cancer diagnostics and the monitoring of lung cancer during...

3. Diagnostic accuracy of deep learning in medical imaging: a systematic review and meta-analysis.
   Source: PUBMED
   Type: Paper
   URL: https://pubmed.ncbi.nlm.nih.gov/33828217/
   Preview: Title: Diagnostic accuracy of deep learning in medical imaging: a systematic review and meta-analysis.  Authors: Aggarwal R, Sounderajah V, Martin G, Ting DSW, Karthikesalingam A, King D, Ashrafian H,...

4. Application of Deep Learning in Lung Cancer Imaging Diagnosis.
   Source: PUBMED
   Type: Paper
   URL: https://pubmed.ncbi.nlm.nih.gov/35028122/
   Preview: Title: Application of Deep Learning in Lung Cancer Imaging Diagnosis.  Authors: Jiang W, Zeng G, Wang S, Wu X, Xu C  Abstract: Lung cancer is one of the malignant tumors with the highest fatality rate...

5. DeepLesion: Automated Deep Mining, Categorization and Detection of Significant Radiology Image Findings using Large-Scale Clinical Lesion Annotations
   Source: ARXIV
   Type: Paper
   URL: http://arxiv.org/pdf/1710.01766v2
   Preview: Title: DeepLesion: Automated Deep Mining, Categorization and Detection of Significant Radiology Image Findings using Large-Scale Clinical Lesion Annotations  Authors: Ke Yan, Xiaosong Wang, Le Lu, Ron...

6. Abnormality-Driven Representation Learning for Radiology Imaging
   Source: ARXIV
   Type: Paper
   URL: http://arxiv.org/pdf/2411.16803v1
   Preview: Title: Abnormality-Driven Representation Learning for Radiology Imaging  Authors: Marta Ligero, Tim Lenz, Georg Wölflein, Omar S. M. El Nahhas, Daniel Truhn, Jakob Nikolas Kather  Abstract: To date, t...

7. Medical Artificial Intelligence for Early Detection of Lung Cancer: A Survey
   Source: ARXIV
   Type: Paper
   URL: http://arxiv.org/pdf/2410.14769v2
   Preview: Title: Medical Artificial Intelligence for Early Detection of Lung Cancer: A Survey  Authors: Guohui Cai, Ying Cai, Zeyu Zhang, Yuanzhouhan Cao, Lin Wu, Daji Ergu, Zhinbin Liao, Yang Zhao  Abstract: L...

8. Deep Mining Generation of Lung Cancer Malignancy Models from Chest X-ray Images
   Source: ARXIV
   Type: Paper
   URL: http://arxiv.org/pdf/2012.05447v3
   Preview: Title: Deep Mining Generation of Lung Cancer Malignancy Models from Chest X-ray Images  Authors: Michael J. Horry, Subrata Chakraborty, Biswajeet Pradhan, Manoranjan Paul, Douglas P. S. Gomes, Anwaar...

9. Deep learning for chest radiograph diagnosis: A retrospective comparison of the CheXNeXt algorithm to practicing radiologists.
   Source: PUBMED
   Type: Paper
   URL: https://pubmed.ncbi.nlm.nih.gov/30457988/
   Preview: Title: Deep learning for chest radiograph diagnosis: A retrospective comparison of the CheXNeXt algorithm to practicing radiologists.  Authors: Rajpurkar P, Irvin J, Ball RL, Zhu K, Yang B, Mehta H, D...

10. Performance Evaluation of a Deep Learning System for Differential Diagnosis of Lung Cancer With Conventional CT and FDG PET/CT Using Transfer Learning and Metadata.
   Source: PUBMED
   Type: Paper
   URL: https://pubmed.ncbi.nlm.nih.gov/33883488/
   Preview: Title: Performance Evaluation of a Deep Learning System for Differential Diagnosis of Lung Cancer With Conventional CT and FDG PET/CT Using Transfer Learning and Metadata.  Authors: Park YJ, Choi D, C...
```
