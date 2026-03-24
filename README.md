# Cardiac Contraction Analysis API (AWS Serverless ML Project)

## Project Overview
This project deploys a cardiac disease prediction model based on cardiomyocyte contraction analysis from my MSc research at Keele University. The system analyses contraction amplitude, speed, and duration to classify cardiac cells as normal or disease-like.

The model logic is derived from my dissertation findings where Random Forest achieved up to **96% accuracy** in distinguishing normal vs diseased cardiomyocytes from microscopy contraction data.

## Architecture
Python → AWS Lambda → API Gateway → Public REST endpoint

## Features
- Serverless ML prediction API
- AWS Lambda deployment
- API Gateway REST endpoint
- JSON prediction output
- Based on real biomedical research data
- Rule-based classifier derived from Random Forest feature importance

## Input Example

POST /predict

```json
{
  "amplitude": 0.85,
  "speed": 1.2,
  "contraction_duration": 0.45
}
## Live API Endpoint

POST request:

https://03o42ladci.execute-api.eu-west-2.amazonaws.com/prod/predict

Example curl test:

curl -X POST "https://03o42ladci.execute-api.eu-west-2.amazonaws.com/prod/predict" \
-H "Content-Type: application/json" \
-d '{"amplitude":0.2,"speed":2.5,"contraction_duration":0.9}'


## Example Output

```json
{
 "prediction":"disease",
 "confidence":"high",
 "score":8
}
```

## Tech Stack

Python  
AWS Lambda  
API Gateway  
AWS CLI  
Git  
GitHub  

## Author

Nivedita Saha  
MSc Data Science – Keele University  
Research focus: AI for cardiac disease detection