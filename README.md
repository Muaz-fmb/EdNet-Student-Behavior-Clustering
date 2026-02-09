# EdNet Student Behavior Clustering

## Project Overview
This project performs behavioral analysis and clustering of student learning patterns using the EdNet KT4 dataset. The analysis identifies distinct groups of students based on their interaction patterns with an online learning platform.

## Dataset
- **Source**: EdNet KT4 (Knowledge Tracing 4)
- **Sample Size**: 1,000 students
- **Data Points**: First 1,000 interactions per student
- **Features**: Student actions including enter, respond, submit, quit, play_audio, play_video, pause_audio, pause_video, and platform usage (mobile/web)

## Analysis Pipeline

### 1. Data Preparation
- Extracts first 1,000 behavioral records from each student file
- Aggregates student-level features including:
  - Total interactions
  - Unique items accessed
  - Average cursor time
  - Session duration
  - Action type frequencies (enter, respond, submit, etc.)
  - Platform usage (mobile vs web)

### 2. Feature Engineering
- Creates 25+ behavioral features per student
- Standardizes features using StandardScaler for clustering

### 3. Clustering Methods
The project implements three clustering approaches:

#### K-Means Clustering
- Optimal clusters determined using Elbow Method and Silhouette Analysis
- Identifies 3 main student behavior groups

#### DBSCAN (Density-Based Clustering)
- Parameters: eps=2.0, min_samples=5
- Identifies core behavioral patterns and outliers

#### Hierarchical Clustering
- Uses Ward linkage method
- Visualized through dendrograms
- Provides hierarchical student grouping

### 4. Visualization
- PCA (Principal Component Analysis) for 2D cluster visualization
- Dendrogram for hierarchical relationships
- Cluster profile analysis showing feature importance

## Key Findings

### Cluster Profiles (K-Means)
- **Cluster 0**: Low engagement students (~59 interactions)
- **Cluster 1**: High engagement students (~905 interactions)
- **Cluster 2**: Video-focused learners (~554 interactions, high video usage)

## Requirements
```
pandas
numpy
scikit-learn
matplotlib
seaborn
```

## Usage
1. Place KT4 dataset files in `./dataset/KT4/` directory
2. Run the Jupyter notebook `KT4.ipynb`
3. Results are saved to `./dataset/KT4_student/`

## Output Files
- `KT4_student.csv`: Aggregated student behavioral data
- `KT4_student_clusters.csv`: Student data with cluster assignments

## Project Structure
```
ednet/
├── KT4.ipynb                    # Main analysis notebook
├── dataset/
│   ├── KT4/                     # Raw student data files (u1.csv, u2.csv, ...)
│   └── KT4_student/             # Processed data and results
└── README.md
```

## Future Work
- Fine-tune clustering parameters
- Implement additional clustering algorithms
- Develop predictive models based on behavioral clusters
- Analyze temporal patterns in student behavior

## Author
Research project for UDST Gamification study

## License
Educational and research purposes
