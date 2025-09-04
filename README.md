# Project: Leveraging Graph Neural Networks for Predicting Drug Interactions of Natural Products from African Medicinal Plants 💊🌿

This project proposes using **Graph Neural Networks (GNNs)** to predict potential drug-drug interactions (DDIs) involving natural products from African medicinal plants. The aim is to create an efficient and accurate computational method for DDI screening, which is currently a time-consuming and expensive process. The project will build on existing datasets of natural products and their chemical components, as well as existing DDI datasets, to identify new and possibly adverse interactions. The final deliverable will be a predictive tool to help researchers and healthcare professionals assess the safety and effectiveness of co-administering natural products and conventional drugs.

---

## Executive Summary 📝

There's growing interest in therapies based on natural products, particularly those from Africa's rich medicinal flora. However, integrating these products into modern healthcare is challenging because of the lack of systematic data on their interactions with conventional drugs. Unexpected DDIs can lead to reduced efficacy, increased toxicity, or adverse events. This project addresses this by developing GNNs to predict these interactions, building on existing data to identify new and potentially harmful interactions.

---

## Methodology 🛠️

The project will follow a multi-stage approach:

### 1. Data Collection and Knowledge Graph Construction 📊

* Data will be gathered from various sources, including ethnobotanical databases (e.g., ANPD) and chemical databases (e.g., PubChem, ChEMBL, TDC).
* This data will be organized into a **knowledge graph (KG)**, where nodes represent entities like natural products, drugs, proteins, and diseases, and edges represent their relationships (e.g., "inhibits," "interacts with").

### 2. Graph Neural Network Model Development 🤖

* The project will explore different GNN architectures suitable for link prediction, such as **GraphSAGE**, **GAT**, and **Relational GCNs**.
* These models will learn embeddings for each node in the KG to enable the prediction of new, unobserved interactions.

### 3. Model Training and Validation 🧪

* The GNN models will be trained on a portion of the KG that contains known interactions.
* Performance will be evaluated using metrics like **AUC**, **AUPRC**, and **F1-score** on a held-out test set.
* **Cross-validation techniques** will be used to ensure the evaluation is robust.

### 4. Novel Interaction Prediction and Analysis 🔍

* The trained GNN models will be used to predict new drug-natural product interactions.
* The analysis will focus on identifying high-confidence predictions and prioritizing them for further experimental validation.

---

## Expected Outcomes and Deliverables ✅

* **publicly accessible knowledge graph** of natural products from African medicinal plants and their drug interaction profiles.
* **robust GNN-based computational model** for predicting drug-natural product interactions.
* **list of prioritized novel drug-natural product interaction predictions**.
* **Scientific publications** detailing the methodology, results, and insights gained.
* **user-friendly tool or API** for researchers to query potential interactions.

---

## Project Status 📅

Ongoing
