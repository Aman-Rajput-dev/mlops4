# MLOps Lab 4 — CI/CD with DVC

This project demonstrates a simple ML pipeline (Linear Regression) with DVC and GitHub Actions CI/CD.

### How to Run Locally

```bash
pip install -r requirements.txt
dvc init
dvc repro
dvc metrics show
