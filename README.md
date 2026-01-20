# my-test-cr-project

This project was generated using a Cookiecutter template for Google Cloud Run Python services.

## Local Development

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the application:
   ```bash
   python main.py
   ```

## Deployment to Cloud Run

Deploy the service to Google Cloud Run using the `gcloud` CLI:

```bash
gcloud run deploy test-cr \
    --source . \
    --region europe-west3 \
    --allow-unauthenticated
```
