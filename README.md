# End-to-End MLOps Pipeline

\<p align="center">   \<strong>A reproducible Machine Learning workflow with automated data processing, model training, evaluation, and version control.\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white](https://img.shields.io/badge/Python-3.10-3776AB?logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Machine%20Learning-Scikit--learn-F7931E?logo=scikitlearn&logoColor=white](https://img.shields.io/badge/Machine%20Learning-Scikit--learn-F7931E?logo=scikitlearn\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Pipeline-DVC-945DD6?logo=dvc&logoColor=white](https://img.shields.io/badge/Pipeline-DVC-945DD6?logo=dvc\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Automation-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white](https://img.shields.io/badge/Automation-GitHub%20Actions-2088FF?logo=githubactions\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Status-Development-orange](https://img.shields.io/badge/Status-Development-orange)" /> \</p>

---

## Overview

This project demonstrates the implementation of an end-to-end Machine Learning pipeline following core MLOps principles.

The objective is to organize the machine learning lifecycle into reproducible and automated stages, from raw data processing to model evaluation.

Instead of treating model training as an isolated notebook experiment, this project structures the workflow as a sequence of tracked stages, with explicit dependencies, versioned data artifacts, and automated execution.

The pipeline currently includes:

- **Data preprocessing:** loading raw data and handling missing values.
- **Model training:** training a regression model using Scikit-learn.
- **Model evaluation:** measuring predictive performance using the R² score.
- **Data and pipeline versioning:** tracking datasets and pipeline artifacts with DVC.
- **Continuous integration:** using GitHub Actions to install dependencies, retrieve data, and execute the pipeline.

## Architecture

The project follows a three-stage Machine Learning workflow:

```mermaid
flowchart TD
    A["Raw Dataset"] --> B["Data Preprocessing"]
    B --> C["Clean Dataset"]
    C --> D["Model Training"]
    D --> E["Trained Model"]
    E --> F["Model Evaluation"]
    C --> F
    G["DVC"] -. "Tracks data and artifacts" .-> B
    G -. "Tracks pipeline stages" .-> D
    H["GitHub Actions"] --> I["Automated Pipeline Execution"]
    I --> B
    I --> D
    I --> F
```

### Pipeline stages

| Stage         | Description                                                       | Output                          |
| ------------- | ----------------------------------------------------------------- | ------------------------------- |
| Preprocessing | Loads the raw CSV dataset and removes missing rows.               | `data/clean.csv`                |
| Training      | Trains a Linear Regression model using the `label` target column. | `models/model.pkl`              |
| Evaluation    | Generates predictions and calculates the R² score.                | Evaluation score in the console |

The stages and their dependencies are defined in `dvc.yaml`.

## Technology Stack

| Technology     | Purpose                          |
| -------------- | -------------------------------- |
| Python         | Main programming language        |
| Pandas         | Data loading and preprocessing   |
| Scikit-learn   | Machine Learning model           |
| Joblib         | Model serialization              |
| DVC            | Data and pipeline versioning     |
| Git & GitHub   | Source control and collaboration |
| GitHub Actions | Continuous integration           |
| Matplotlib     | Data visualization dependency    |

## Project Structure

```text
MLOps-Project/
│
├── .github/
│   └── workflows/
│       └── ci.yml              # GitHub Actions workflow
│
├── .dvc/
│   └── config                  # DVC remote configuration
│
├── data/
│   ├── raw.csv.dvc             # DVC-tracked raw dataset
│   └── raw_v2.csv.dvc          # Additional tracked dataset
│
├── models/
│   └── .gitignore
│
├── src/
│   ├── preprocess.py           # Data preprocessing
│   ├── train.py                # Model training
│   └── evaluate.py             # Model evaluation
│
├── dvcstore/                   # Local DVC storage directory
│
├── dvc.yaml                    # Pipeline definition
├── dvc.lock                    # Pipeline execution metadata
├── params.yaml                 # Model parameters
├── requirements.txt            # Python dependencies
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/echchamimaha/MLOps-Project.git
cd MLOps-Project
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows**

```bash
.venv\Scripts\activate
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Retrieve the data with DVC

```bash
dvc pull
```

The tracked dataset files must be available from the configured DVC remote.

### 5. Execute the complete pipeline

```bash
dvc repro
```

DVC executes the stages in dependency order and manages the outputs defined in the pipeline.

### 6. Evaluate the trained model

```bash
python src/evaluate.py data/clean.csv models/model.pkl
```

The evaluation script prints the R² score.

## Machine Learning Workflow

### Data Preprocessing

The preprocessing stage reads the raw CSV dataset and removes rows containing missing values.

```python
df = pd.read_csv(input_path)
df = df.dropna()
df.to_csv(output_path, index=False)
```

This produces a cleaned dataset for model training.

### Model Training

The training stage separates the input features from the target variable (`label`) and trains a Linear Regression model.

```python
X = df.drop("label", axis=1)
y = df["label"]

model = LinearRegression()
model.fit(X, y)
```

The trained model is serialized using Joblib for subsequent evaluation.

### Model Evaluation

The evaluation stage loads the trained model, generates predictions, and calculates the coefficient of determination:

[
R^2 = 1 - \frac{\sum (y_i-\hat{y}\_i)^2}{\sum (y_i-\bar{y})^2}
]

This metric provides an indication of how well the model explains the variance in the target variable.

## Data and Pipeline Versioning with DVC

DVC is used to track data dependencies and define reproducible pipeline stages.

The pipeline is described in `dvc.yaml`, while `dvc.lock` records the corresponding execution metadata and artifact hashes.

This approach helps:

- Track changes in datasets and pipeline dependencies.
- Keep large data artifacts outside normal Git source tracking.
- Define the order of execution between pipeline stages.
- Reproduce a pipeline using its tracked configuration.

## Continuous Integration with GitHub Actions

The repository includes a GitHub Actions workflow triggered by pushes and pull requests.

The workflow is designed to:

1. Check out the repository.
2. Set up Python 3.10.
3. Install project dependencies.
4. Retrieve DVC-tracked data.
5. Execute the pipeline.
6. Run the evaluation script.

Workflow configuration: `.github/workflows/ci.yml`.

## Configuration

Model parameters are centralized in `params.yaml`:

```yaml
train:
  learning_rate: 0.01
  n_estimators: 100
```

The current Linear Regression implementation does not yet consume these parameters. They are included as a starting point for extending the pipeline with configurable model training.

## Current Scope and Future Improvements

This repository establishes the foundations of a reproducible Machine Learning workflow. The following improvements represent the next steps toward a more complete MLOps implementation:

- [ ] Experiment tracking and model comparison with MLflow.
- [ ] Data validation and quality checks.
- [ ] Automated unit and integration tests.
- [ ] Model performance monitoring and drift detection.
- [ ] Model serving through a FastAPI REST API.
- [ ] Containerization with Docker.
- [ ] Automated model deployment.
- [ ] Model registry and lifecycle management.
- [ ] Improved pipeline configuration and parameter management.

## Author

**Maha Echchami**

Data Science & Artificial Intelligence | Machine Learning | MLOps

- GitHub: [@echchamimaha](https://github.com/echchamimaha)
- Repository: [MLOps-Project](https://github.com/echchamimaha/MLOps-Project)

---

\<p align="center">
&#x20; \<strong>Building reproducible, automated, and maintainable Machine Learning workflows.\</strong>
\</p>
