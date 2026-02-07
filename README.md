# Airline Cancellation Analytics & GenAI Assistant

## Overview
This project analyzes flight cancellation patterns and provides AI-generated business explanations using Snowflake Cortex.

## Tech Stack
- Snowflake (Bronze / Silver / Gold)
- Snowflake Cortex (GenAI)
- Snowflake-native Streamlit
- SQL, Snowpark

## What This Project Solves
- Identifies cancellation hotspots by airport and route
- Aggregates cancellations into business KPIs
- Uses GenAI to explain disruption impact
- Demonstrates enterprise-safe GenAI design

## Architecture
Bronze → Silver → Gold → GenAI (Cortex) → Streamlit

## Key Features
- Clean data modeling with layered architecture
- KPI-driven analytics
- Grounded GenAI explanations (no hallucination)
- Cost-safe AI inference pattern

## Notes
- No raw data is stored in the repo
- GenAI outputs are materialized in Snowflake
