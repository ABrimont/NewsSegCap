# NewsSegCap: Efficient Dense Video Captioning for TV News

![NewsSegCap Architecture](assets/architecture.png)

This repository contains the code and resources for the paper **"NewsSegCap: Efficient Dense Video Captioning for TV News"**[cite: 1].

## 📝 Overview
**NewsSegCap** is an efficient two-step approach for automatic dense video captioning of TV news[cite: 1]:
* **NewsSeg**: A segmentation module that leverages presenter speech diarization and a fine-tuned Qwen2.5-7B-Instruct model[cite: 1]. By focusing on the presenter, it reduces the processed speech tokens from roughly 10,000 to 2,600 for a 38-minute program[cite: 1].
* **NewsCap**: A segment-level captioning module based on a fine-tuned Qwen2.5-VL-7B[cite: 1]. It generates context-aware captions by integrating visual features, speech transcripts, and OCR-derived cues[cite: 1].

## 🗄️ Datasets
Our approach is trained and evaluated on two datasets[cite: 1]:

### 1. TV5News (Pre-training)
A weakly supervised dataset containing 489 French news broadcasts diarization, with segmentations distilled from Gemini[cite: 1].
* **Videos**: To respect copyright, videos are not hosted here. We provide scripts and YouTube IDs to download the source videos directly from **YouTube**.

### 2. MediaEval2015-2 (Training & Evaluation)
A refined dataset of 140 French TV news videos with human dense annotations[cite: 1].
* **Access**: This dataset is the property of the Institut National de l'Audiovisuel (INA)[cite: 1]. 
* **Link**: You must register on the [INA Dataset Project page](https://www.ina.fr/institut-national-audiovisuel/equipe-recherche/projet-dataset) to get FTP access to the corpus[cite: 1].
