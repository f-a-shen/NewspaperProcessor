# Newspaper Processor
**[by FAS](https://francisalbertshen.com)**

## Project Overall

The Newspaper Processor is an experimental pipeline for turning historical newspapers into structured, searchable, and inspectable digital objects without collapsing the original page into plain OCR text too early. The project treats a newspaper simultaneously as text, spatial layout, and visual evidence: OCR handles transcription, layout models preserve physical blocks and coordinates, vision-language retrieval models such as ColPali preserve visual-semantic information, and an LLM reconstructs the higher-level logic of articles, continuations, mastheads, and other relationships.

<img src=".resource/page_001.png" alt="seattle ps layout detection" width="400">

The long-term goal is to build a system in which every reconstructed article remains traceable to the exact regions of the original scanned page. In this way, the project can support users and developers who value both "[close reading](https://guides.library.harvard.edu/literature/closereading#:~:text=Quantitative%20Social%20Science-,Close%20Reading,-About%20Close%20Reading)" through the digital exhibition of historical artifacts—-the print quality, material form, and textuality of newspapers-—and "[distant reading](https://guides.library.harvard.edu/literature/closereading#:~:text=Reading%2C%20Close%20Reading-,Distant%20Reading,-About%20Distant%20Reading)" through the convenience of a well-structured database. In the feature, projects of this kind can support work across the humanities, data science, and [knowledge-commons initiatives](https://hls.harvard.edu/library/about-the-library/library-staff/institutional-data-initiative/) by preserving the richness of historical documents while making them computationally more accessible.

## Progress

The project began as a basic OCR pipeline processing newspaper issues page-by-page and producing structured JSON. Early work established page metadata, article extraction, masthead detection, confidence scores, uncertainty flags, etc.

The pipeline then moved toward layout-aware processing. Instead of treating each page as one block, the system began treating pages as physical blocks with bounding text boxes, image boxes and page coordinates. DocLayout-YOLO and other layout detectors were explored.

The next step is to add LLM-based logical stitching on top of these physical blocks, without yet introducing the complexity of visual-language models. The main question is computational: if a 10-page newspaper contains roughly 15 blocks per page, the system may need to consider relationships among around 150 blocks, making naive pair or combinatorial stitching expensive. 

The immediate goal is therefore to test the LLM's ability at a small scope and determine whether this is possible with reasonable accuracy, and later develop pruning criteria in prompting, such as reading order, textual similarity, and continuation-page markers, that could likely reduce the number of combinations from tens of thousands to a few hundred plausible relationships. However, the LLM's non-deterministic nature and the human factors involved in prompt writing might make this step vary in accuracy.

The final step is to introduce a vision language retrieval model such as ColPali as an additional tool for logical stitching, using visual-semantic similarity scores to rank candidate relationships between blocks, article fragments, or images. This could potentially reduce the number of combinations and improve stitching efficiency, although the exact integration with the existing OCR, layout, and LLM parts of the pipeline has yet to be decided.

## To-do list

