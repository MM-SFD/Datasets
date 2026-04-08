# MM-SFD: Towards Narrative-Aware Recommendation

[![Project Page](https://img.shields.io/badge/Project-Page-blue)](https://MM-SFD.github.io)
[![Dataset](https://img.shields.io/badge/Dataset-Google_Drive-green)](https://drive.google.com/drive/folders/1BUIbhNLgEfImNf2yBd8PRDaqkjqC9OgG) 

This repository contains the **Multimodal Dataset for Short-Form Dramas (MM-SFD)**, introduced in our ACM MM 2026 paper: *"Towards Narrative-Aware Recommendation: A Multimodal Dataset for Short-Form Dramas"*. 

Recent recommender systems are largely built upon user interaction data, focusing on personalized preference modeling over independent items. However, such paradigms are not well-suited for short-form dramas, where the goal is to seamlessly continue narrative-driven content rather than optimize for user-specific choices. This calls for a shift from user-centric recommendation to narrative-aware content continuation, enabling users to be directly presented with the next coherent episode without manual search. To support this emerging direction, we provide a user-agnostic dataset that explicitly models storyline transitions rather than relying on conventional user interaction logs.

## Key Features

* **Authentic Multimodal Source**: Sourced from WeChat Channels—one of the world's largest short-form video platforms with hundreds of millions of active users—the dataset captures an authentic and massive repository of episodic content.
* **User-Agnostic Design**: Unlike existing datasets, our dataset is user-agnostic and models intrinsic narrative coherence by capturing structured relationships between consecutive clips.
* **Rich Narrative Signals**: Constructed through a comprehensive pipeline including key frame selection, automatic speech recognition (ASR) for text extracting, and multi-agent narrative distillation. 
* **High-Quality Annotations**: Each sample is paired with a ground-truth next-episode segment derived from the original narrative flow, enabling precise modeling and evaluation of seamless continuation in realistic scenarios.

## Dataset Statistics

Our dataset comprises over 250,000 video pairs across five splits: Train, Eval, and three diverse test sets designed to evaluate narrative generalization: User-Generated Content (UGC), Professional Generated Content (PGC), and Out-of-Distribution (OOD).

| Split | Pairs | Texts | Duration (s) | Segments | Continuations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Train** | 241,545 | 268 | 474 | 8.7 | 2.2 |
| **Eval** | 14,231 | 247 | 431 | 8.1 | 2.1 |
| **UGC** | 11,175 | 294 | 533 | 9.6 | 2.4 |
| **PGC** | 1,613 | 76 | 58 | 2.6 | 1 |
| **OOD** | 1,443 | 78 | 60 | 2.7 | 1 |

*Table 1: The overall statistics of our dataset.*

## Data Format

The dataset is formatted in JSON. Each record captures the multimodal context necessary for a model to predict or retrieve the most semantically coherent entry segment in a target video. 

Here is an example of the data structure:

```json
{
  "text": "用户当前观看的剧情是：\"母亲逼嫁，苏清颜反抗并威胁报复。\"", 
  "docids": [
    "524255_6", 
    "184549_7", 
    "482600_1", 
    "342714_1"
  ], 
  "pre_docid": "489605_12", 
  "frames": [
    "vision_data_show/0/0.jpg", 
    "vision_data_show/0/1.jpg", 
    "vision_data_show/0/2.jpg"
  ]
}
```

## Attribute Descriptions

| Attribute | Type | Description |
| :--- | :--- | :--- |
| **`text`** | `String` | The extracted and distilled narrative summary or dialogue context of the preceding content. |
| **`pre_docid`** | `String` | The unique document identifier for the source video context/clip. |
| **`docids`** | `List[String]` | A list of candidate document identifiers for the target continuation segment. |
| **`frames`** | `List[String]` | File paths to the compact visual summary keyframes extracted using Laplacian Variance (sharpness) and Shannon entropy (color distribution) metrics. |

## Download

The complete dataset (including JSON annotations and extracted visual frames) is hosted on Google Drive. 

**[🔗 Click Here to Download MM-SFD Dataset](https://drive.google.com/drive/folders/1BUIbhNLgEfImNf2yBd8PRDaqkjqC9OgG)**

> **Note:** Please ensure you have sufficient storage space before downloading the visual frame directories, as multimodal datasets can be quite large.
