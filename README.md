
# E-Commerce Analytics & Reporting Tool Powered by LLM

This application utilizes the power of LangChain and Google's Generative AI to produce in-depth business intelligence reports from retail sales data. It allows users to analyze customer profiles and transaction histories through a user-friendly interface built with Streamlit.

![streamlit](https://github.com/user-attachments/assets/e5b669df-ac49-4090-b2fd-8398206cd10a)

## Core Features

### 📊 Customizable Dashboard
**Filtering Capabilities:**
- **Product Categories:** Select specific departments to analyze.
- **Geographical Focus:** Filter transaction data by state.
- **Customer Demographics:** Segment users based on age groups.

### 📝 Report Configuration
**Multilingual Support:**
Generate reports in your preferred language:
- English
- Portuguese
- Spanish
- French
- German

**Analytical Pillars:**
Choose the specific insights you need:
- Departmental sales breakdown.
- Regional revenue distribution.
- Customer demographic shifts.
- Sales channel profitability analysis.
- Strategic insights and actionable recommendations.

### 🤖 AI-Driven Reporting
- **On-Demand Generation:** Leverages Google's Large Language Models to draft comprehensive narratives based on your selected data slices.
- **Instant Visualization:** View the generated insights directly within the application.

### ⚡ System Optimizations
- **Smart Caching:** Reduces load times by caching dataset reads.
- **Response Storage:** Caches LLM outputs to speed up repeated queries.
- **Optimized Data Processing:** Streamlined merging and filtering logic for a responsive experience.

## Prerequisites
- **Python**: Version 3.8 or newer.
- **Anaconda**: Recommended for environment management.

## Getting Started

### 1. Project Setup
Clone the repository to your local machine:
```bash
git clone <repository_url>
cd <repository_name>
```

### 2. Environment Configuration
Create and activate an isolated environment using Conda:
```bash
conda create --name ecommerce_env python=3.9
conda activate ecommerce_env
```

### 3. Install Dependencies
Install the required packages:
```bash
pip install -r requirements.txt
```

### 4. API Key Configuration
Create a secure configuration file named `config.yaml` in the root directory:
```yaml
GOOGLE_API_KEY: 'your_google_api_key_here'
```

### 5. Launch Application
Start the dashboard server:
```bash
streamlit run app.py
```

## File Overview
- **app.py**: The entry point for the Streamlit application.
- **data_base_ecommerce.xlsx**: The source dataset containing e-commerce records.
- **config.yaml**: Stores sensitive credentials (API keys).
- **requirements.txt**: Lists all Python library references needed for execution.
