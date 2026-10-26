# NewsSegCap: Efficient Dense Video Captioning for TV News

![NewsSegCap Architecture](assets/architecture.jpg)

This repository contains the code and resources for the NewsSegCap project, an efficient two-stage approach for dense video captioning on TV news broadcasts.

## 📝 Overview
NewsSegCap comprises two complementary modules:

- NewsSeg: a segmentation module that leverages presenter-focused speech diarization and a fine-tuned Qwen2.5-7B-Instruct model. By focusing on the presenter's speech, it reduces transcript length and improves segmentation quality.
- NewsCap: a segment-level captioning module based on a fine-tuned Qwen2.5-VL-7B. It generates context-aware captions by combining visual features, speech transcripts, and OCR outputs.

## 🗄️ Datasets
The approach is pre-trained and evaluated using two datasets:

### 1. TV5News (Pre-training)
A weakly supervised dataset containing 489 French news broadcasts with segmentations distilled from an external model.

- Videos: To respect copyright, videos are not hosted in this repository. Scripts and YouTube IDs are provided to download the source videos directly from YouTube.
- Speech diarization and segmentation labels: there is no single publicly hosted official archive for these labels. Useful pointers and curated lists that reference TV5News and related diarization resources can be found [here](./TV5NEWS/)


### 2. MediaEval2015-2 (Training & Evaluation)
A refined dataset of 140 French TV news videos with dense human annotations.

- Access: This corpus is the property of the Institut National de l'Audiovisuel (INA).
- Link: You must register on the INA dataset project page to obtain FTP access to the corpus: https://www.ina.fr/institut-national-audiovisuel/equipe-recherche/projet-dataset

## ⚙️ Usage
To come.

## 📚 Citation
If this work helps you, please consider citing us:

@inproceedings{10.1145/3776574.3831140,
author = {Brimont, Antoine and Zaharia, Titus and Tapu, Ruxandra},
title = {NewsSegCap: Efficient Dense Video Captioning for TV News},
year = {2026},
isbn = {9798400723186},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3776574.3831140},
doi = {10.1145/3776574.3831140},
pages = {299–309},
numpages = {11},
keywords = {video captioning, dense video captioning, speaker diarization, multimodal large language models, TV news, broadcast archiving},
location = {Napoli, Italy},
series = {ICMI '26}
}

## Acknowledgements
We thank the Institut National de l'Audiovisuel (INA) for providing access to the MediaEval2015 corpus.
