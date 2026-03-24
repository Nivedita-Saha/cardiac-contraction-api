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