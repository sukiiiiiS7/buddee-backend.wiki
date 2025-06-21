<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Leaf Classifier &amp; Health Score Subsystem</h1>
<p>This page documents the architecture, training process, deployment, and scoring logic of the <strong>Grow AI – Leaf Health Classifier</strong>. This system goes beyond binary classification and returns structured scoring, environment analysis, and care recommendations.</p>
<hr>
<h2>Model Summary</h2>

Field | Value
-- | --
Architecture | ResNet18 (pretrained on ImageNet)
Input | RGB image (224×224)
Output | Binary classification: healthy or wilted
Loss Function | CrossEntropyLoss
Optimizer | Adam (lr=0.0005)
Epochs | 15
Batch Size | 32
Framework | PyTorch 2.0


<hr>
<h3>3. Final Score Calculation</h3>
<p>Final Score = Image Score + Environment Bonus (range: -10 to +10)</p>
<hr>
<h2>Output Schema</h2>
<pre><code class="language-json">{
  "label": "Mild Wilt",
  "health_score": 71,
  "components": {
    "image_score": 61,
    "env_bonus": 10
  },
  "explanation": [
    "Light level is optimal.",
    "Soil moisture is ideal."
  ],
  "recommendations": [
    "Too much light. Consider moving to a shaded area.",
    "Soil is too dry. Watering is recommended."
  ]
}
</code></pre>
<hr>
<h2>Planned Extensions</h2>
<ul>
<li>
<p>Grad-CAM for visual explanation</p>
</li>
<li>
<p>Class-specific augmentation</p>
</li>
<li>
<p>External integration with leaf disease datasets</p>
</li>
</ul>
<hr>
<h2>References</h2>
<ol>
<li>
<p>Shuncy. <em>What should soil moisture content be for house plants?</em><br>
<a href="https://shuncy.com/article/what-should-soil-moisture-contenet-be-for-house-plants">https://shuncy.com/article/what-should-soil-moisture-contenet-be-for-house-plants</a></p>
</li>
<li>
<p>Wikipedia contributors. <em>Houseplant</em>.<br>
<a href="https://en.wikipedia.org/wiki/Houseplant">https://en.wikipedia.org/wiki/Houseplant</a></p>
</li>
</ol></body></html><!--EndFragment-->
</body>
</html># Leaf Classifier & Health Score Subsystem

This page documents the architecture, training process, deployment, and scoring logic of the **Grow AI – Leaf Health Classifier**. This system goes beyond binary classification and returns structured scoring, environment analysis, and care recommendations.

---

## Model Summary

| Field             | Value                                        |
| ----------------- | -------------------------------------------- |
| **Architecture**  | ResNet18 (pretrained on ImageNet)            |
| **Input**         | RGB image (224×224)                          |
| **Output**        | Binary classification: `healthy` or `wilted` |
| **Loss Function** | CrossEntropyLoss                             |
| **Optimizer**     | Adam (lr=0.0005)                             |
| **Epochs**        | 15                                           |
| **Batch Size**    | 32                                           |
| **Framework**     | PyTorch 2.0                                  |
---

## Training Dataset

1. **Public Dataset**

   * [[Kaggle Houseplant Images](https://www.kaggle.com/datasets/russellchan/healthy-and-wilted-houseplant-images)](https://www.kaggle.com/datasets/russellchan/healthy-and-wilted-houseplant-images)
   * Indoor plants labeled as `healthy` or `wilted`

2. **Reddit Pseudo-Labeled Images**

   * Scraped from `r/plantclinic` via `reddit_leaf_selenium_scraper.py`
   * Labeled using previous model (confidence ≥ 0.95)
   * Manual screening confirmed top 16 samples for final training

---

## Training Script

> File: `train_leaf_classifier_final_augmented.py`

* Combines Kaggle + pseudo-labeled Reddit data
* 80/20 train-validation split
* Prints training/validation accuracy per epoch

---

## Model Performance

| Metric                     | Score    |
| -------------------------- | -------- |
| Train Accuracy             | \~99.4%  |
| Validation Accuracy        | \~88.56% |
| F1-Score (Reddit test set) | \~0.70   |


---

## Real-World Usage via `/leaf/scan` API

The model is deployed via FastAPI under:
```http
POST /leaf/scan
```

This returns a structured JSON including:
- Leaf condition (`healthy` / `wilted`)
- Image-based score + environment bonus
- Smart care recommendation (including watering interval)
- Optional delay due to local rain forecast (Open-Meteo API)
### Example Request

```json
{
  "image": "<base64 string>",
  "light": 73.5,
  "moisture": 0.61
}
```

### Example Response

```json
{
  "label": "Mild Wilt",
  "health_score": 71,
  "components": {
    "image_score": 61,
    "env_bonus": 10
  },
  "explanation": [
    "Light level is optimal.",
    "Soil moisture is ideal."
  ],
  "recommendations": "Visual signs of mild stress detected. Most of your plants prefer sparse watering, so the interval was extended. Rain is expected soon. Watering has been delayed by one day. Considering current environmental conditions (light: 50.0, moisture: 50.0), we recommend watering approximately every 5 day(s)."
}

```

---

## Health Score Subsystem Overview

This scoring system integrates **image features** and **environmental data**:

### 1. Image-Based Feature Deductions

Score starts at 100. Deductions based on detected visual traits:

| Leaf Feature           | Deduction | Explanation                           |
| ---------------------- | --------- | ------------------------------------- |
| Yellowing on Leaves    | -0.35     | Chlorosis from stress/light imbalance |
| Brown Patches or Edges | -0.25     | Burn or nutrient deficiency           |
| Dark or Black Spots    | -0.20     | Possible rot or fungus                |
| Leaf Shape Deformity   | -0.15     | Irregular growth or mechanical stress |
| Visible Holes in Leaf  | -0.10     | Physical pest or damage traces        |



---

### 2. Environment Bonus Logic

Two factors contribute ±5 points each:

| Factor        | Contribution | Explanation                           |
| ------------- | ------------ | ------------------------------------- |
| Light Level   | ±5           | Too bright or too dim penalized       |
| Soil Moisture | ±5           | Overwatered or underwatered penalized |



---

### 3. Final Score Calculation

Final Score = Image Score + Environment Bonus (range: -10 to +10)

---

## Output Schema

```json
{
  "label": "Mild Wilt",
  "health_score": 71,
  "components": {
    "image_score": 61,
    "env_bonus": 10
  },
  "explanation": [
    "Light level is optimal.",
    "Soil moisture is ideal."
  ],
  "recommendations": [
    "Too much light. Consider moving to a shaded area.",
    "Soil is too dry. Watering is recommended."
  ]
}
```

---

## Planned Extensions

* Grad-CAM for visual explanation
* Class-specific augmentation
* External integration with leaf disease datasets

---
### Lightweight Prediction API

```http
GET /leaf/next_watering/{user_id}
```
Returns a lightweight prediction of the next recommended watering day. Used for frontend dashboard summary.

Example Response:
```json
{
  "user_id": "S7test",
  "predicted_next_watering_date": "2025-06-17",
  "days_until_next_watering": 4
}
```
---

## References

1. Shuncy. *What should soil moisture content be for house plants?*
   [https://shuncy.com/article/what-should-soil-moisture-contenet-be-for-house-plants](https://shuncy.com/article/what-should-soil-moisture-contenet-be-for-house-plants)

2. Wikipedia contributors. *Houseplant*.
   [https://en.wikipedia.org/wiki/Houseplant](https://en.wikipedia.org/wiki/Houseplant)