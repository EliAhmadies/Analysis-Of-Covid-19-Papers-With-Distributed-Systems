
# Analysis Of Covid-19 Papers With Distributed Systems

## 🚀 Project Overview
This project focuses on leveraging **Dask** for **distributed computing** to perform an in-depth analysis of a corpus of COVID-19 research papers. The primary objective was to **optimize computational resource allocation** to achieve the best performance by systematically tuning Dask parameters.

---

## ✨ Key Features & Analysis
The analysis explored several dimensions of the COVID-19 literature, utilizing distributed techniques for efficiency:

* **Frequent Term Analysis:** Explored the most frequent words present in the papers.
* **Geographical & Institutional Contributions:** Identified the countries and institutions making significant contributions to the field.
* **Sentiment Analysis:** Conducted a sentiment analysis to gauge the overall tone of the papers.
* **Semantic Similarity:** Used a pre-trained **NLP model** and two distinct methods to calculate the **cosine similarity** between paper titles to find related research.

---

## ⚙️ Performance Optimization
To ensure optimal resource utilization, a systematic **grid search** was performed by varying the following Dask parameters to find the most effective combination for each task:

1.  **Number of Workers**
2.  **Number of Partitions**

The efficiency results, typically the execution time, were visualized using a **heatmap**.

---

## 🛠️ Technology Stack
This project is built using Python with a focus on large-scale data processing:

* **Distributed Computing:** **Dask** (`Client`, `LocalCluster`, `dask.bag`).
* **NLP & Embeddings:** **Gensim** (`KeyedVectors`).
* **Data Science:** **NumPy**.
* **Visualization:** **Seaborn** and **Matplotlib**.

---

## 💡 Future Work & Suggestions
Suggestions for continued development and improvement:

* Utilize a **better machine for the scheduler** to improve performance.
* Refine the similarity calculation by addressing the problematic **`for` loop in Method 1** or finding a way to execute another task in the gap created by it.
* Re-evaluate the use of the **median** in word similarity calculations between titles.

---

## 👥 Group Members
* Asal Rangraziasl
* Elaheh Ahmadieslamloo
* Melika Keshavarzmirzamohammadi