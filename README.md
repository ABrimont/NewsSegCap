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
- Speech diarization and segmentation labels: there is no single publicly hosted official archive for these labels. Useful pointers and curated lists that reference TV5News and related diarization resources can be found here:
  - Awesome Speaker Diarization (curated list): https://github.com/wq2012/awesome-diarization
  - Voice / speech datasets list: https://github.com/jim-schwoebel/voice_datasets

  Note: Access to the original labels or curated label sets may require contacting dataset authors or following instructions in papers that used TV5News.

### 2. MediaEval2015-2 (Training & Evaluation)
A refined dataset of 140 French TV news videos with dense human annotations.

- Access: This corpus is the property of the Institut National de l'Audiovisuel (INA).
- Link: You must register on the INA dataset project page to obtain FTP access to the corpus: https://www.ina.fr/institut-national-audiovisuel/equipe-recherche/projet-dataset

## ⚙️ Usage
To come.

## 📚 Citation
If this work helps you, please consider citing us:

@inproceedings{brimont2026newssegcap,
  author    = {Brimont, Antoine and Zaharia, Titus and Tapu, Ruxandra},
  title     = {NewsSegCap: Efficient Dense Video Captioning for TV News},
  booktitle = {INTERNATIONAL CONFERENCE ON MULTIMODAL INTERACTION (ICMI '26)},
  year      = {2026},
  month     = {October},
  publisher = {ACM},
  address   = {New York, NY, USA},
  doi       = {10.1145/3776574.3831140},
  url       = {https://doi.org/10.1145/3776574.3831140}
}

## Acknowledgements
We thank the Institut National de l'Audiovisuel (INA) for providing access to the MediaEval2015-2 corpus and for their continued support.

Merci à l'INA pour leur aide et leur collaboration.

We also thank all collaborators and contributors to this project.
