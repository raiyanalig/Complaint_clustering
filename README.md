# 🏛️ Public Complaint Clustering & E-Governance Dashboard

An AI-powered analytics platform that transforms thousands of unstructured citizen complaints into meaningful insights for smarter governance. By leveraging Natural Language Processing (NLP) Machine Learning and interactive visualizations the system automatically identifies recurring public issues groups similar complaints and helps authorities make faster data-driven decisions.

---

##  Why This Project?

Government grievance portals receive a massive number of complaints every day. Analyzing these complaints manually is time-consuming expensive and often ineffective.

This project automates the entire process by:

* Understanding complaint text using transformer-based NLP models
* Detecting patterns and grouping similar complaints automatically
* Organizing results in a fast and searchable database
* Providing a powerful dashboard for analysis and decision-making

The result is a scalable solution that helps governments identify major public concerns prioritize issues and improve citizen services.

---

##  Key Features

###  Intelligent Complaint Understanding

Uses transformer based sentence embeddings (MiniLM) to capture the semantic meaning of complaints rather than relying on simple keyword matching.

###  Automatic Complaint Clustering

Groups thousands of similar complaints using MiniBatch K-Means clustering enabling quick identification of recurring issues.

### 📊 Interactive Analytics Dashboard

Explore complaint trends through an intuitive Streamlit dashboard featuring:

* Cluster-wise complaint analysis
* State and keyword-based filtering
* Interactive charts and visualizations
* Paginated complaint browsing

### ⚡ Efficient Data Management

Stores clustered complaints in SQLite for fast querying and seamless dashboard performance.

### Cluster Validation with UMAP

Visualizes complaint clusters in a lower dimensional space to validate clustering quality and discover hidden patterns.

### Export & Reporting

Download filtered datasets for reporting further analysis or administrative decision-making.

---

##  System Workflow

```text
Citizen Complaints
        │
        ▼
Text Preprocessing
        │
        ▼
Sentence Embeddings (MiniLM)
        │
        ▼
MiniBatch K-Means Clustering
        │
        ▼
SQLite Database
        │
        ▼
Interactive Streamlit Dashboard
```

---

## 🛠️ Tech Stack

| Category                 | Technologies               |
| ------------------------ | -------------------------- |
| Programming Language     | Python                     |
| NLP                      | SentenceTransformers, NLTK |
| Machine Learning         | Scikit-Learn               |
| Clustering               | MiniBatch K-Means          |
| Dimensionality Reduction | UMAP                       |
| Database                 | SQLite                     |
| Visualization            | Plotly                     |
| Dashboard                | Streamlit                  |
| Data Processing          | Pandas, NumPy              |

---

## 📂 Project Structure

```bash
├── synthetic_complaints.csv
├── large_pipeline_200k.py
├── import_to_sqlite.py
├── streamlit_sql_app.py
├── output/
│   ├── embeddings_memmap.npy
│   ├── labels_kmeans_k12.npy
│   ├── clustered_complaints_200k.csv
│   ├── complaints.db
│   ├── umap_sample.npy
│   └── kmeans_topics_k12.json
├── requirements.txt
└── README.md
```

---

##  Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/public-complaint-clustering-dashboard.git
cd public-complaint-clustering-dashboard
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the NLP & Clustering Pipeline

```bash
python large_pipeline_200k.py
```

This step:

* Generates semantic embeddings
* Clusters complaints
* Creates UMAP visualizations
* Saves processed outputs

### 4. Import Data into SQLite

```bash
python import_to_sqlite.py
```

### 5. Launch the Dashboard

```bash
streamlit run streamlit_sql_app.py
```

---

## 📈 Dashboard Highlights

* Filter complaints by cluster state or keywords
* Explore complaint distributions through interactive charts
* Visualize clusters using UMAP scatter plots
* Browse large datasets with pagination
* Export filtered complaint data as CSV

---

##  Evaluation Approach

As complaint clustering is an unsupervised learning task traditional accuracy metrics are not applicable.

The system is evaluated using:

* **Silhouette Score** to measure cluster quality
* **Topic Interpretability** through cluster keywords
* **UMAP Visualization** for separation validation
* **Domain Relevance Analysis** based on real world complaint categories

---

##  Real-World Impact

This platform can support:

* Smart Governance Systems
* Citizen Grievance Redressal Platforms
* Complaint Prioritization & Tracking
* Public Policy Planning
* Resource Allocation Decisions
* Large-Scale Public Feedback Analysis

---

##  Future Improvements

* Integration with live government complaint portals
* Multilingual complaint processing
* Sentiment and urgency detection
* Real time complaint ingestion pipelines
* Cloud deployment using AWS or Azure
* LLM-powered complaint summarization and recommendations

---

## Vision

The goal of this project is to bridge the gap between citizens and government institutions by transforming massive volumes of complaint data into actionable intelligence. By combining AI NLP and data visualization the platform enables faster responses better governance and more informed public sector decision making.
