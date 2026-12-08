# Customer Support Knowledge Base Preparation for a RAG Chatbot

## Project Overview

This project focuses on preparing a customer support FAQ dataset for a future Retrieval-Augmented Generation (RAG) chatbot.

The main goal was to explore, clean, and organize FAQ data using Python and Pandas. I also performed basic keyword-based retrieval testing to understand how a system can find relevant information from a knowledge base.

This project covers the data preparation and basic retrieval stage of a potential RAG application. It does not include embeddings, vector databases, or LLM integration.

## Project Objectives

- Explore and understand the FAQ dataset.
- Identify missing values and duplicate records.
- Clean and standardize text data.
- Create useful features from FAQ questions and answers.
- Prepare a structured knowledge base.
- Test basic keyword-based retrieval.
- Identify limitations of keyword-based searching.

## Tools and Technologies

- Python
- Pandas
- Jupyter Notebook
- CSV

## Dataset

The project uses a synthetic customer support FAQ dataset for a fictional online clothing store.

The original dataset contains 20 FAQ records with the following columns:

- `faq_id`: Unique FAQ identifier.
- `category`: FAQ category.
- `question`: Customer's frequently asked question.
- `answer`: Corresponding answer.

The dataset includes examples of missing answers, duplicate questions, inconsistent category names, and unnecessary whitespace.

## Project Workflow

### 1. Data Exploration
- Inspected the dataset structure.
- Checked rows, columns, data types, and missing values.
- Explored duplicate records and unique categories.

### 2. Data Cleaning
- Removed duplicate questions.
- Removed unnecessary leading and trailing spaces.
- Standardized category capitalization.
- Corrected inconsistent category names.
- Preserved the original dataset while working on a separate copy.

### 3. Feature Engineering
Created three additional columns:

- `answer_length`: Counts the words in each answer.
- `answer_type`: Categorizes answers as short, medium, or long.
- `search_text`: Combines the question and answer to support keyword-based searching.

### 4. Knowledge Base Preparation
- Selected the required columns.
- Excluded the FAQ record with a missing answer from the final knowledge base.
- Exported the cleaned knowledge base as a CSV file.

### 5. Basic Retrieval Testing
- Created sample customer queries.
- Tested keyword-based searching.
- Retrieved matching FAQ records.
- Evaluated whether the retrieved results were relevant to the customer query.

### 6. Conclusion
Evaluated the results and identified limitations of basic keyword-based retrieval.

## Key Learnings

- Data exploration and cleaning using Pandas.
- Handling missing values and duplicate records.
- Text standardization.
- Feature engineering.
- Preparing structured data for AI applications.
- Understanding basic keyword-based retrieval.
- Identifying the difference between keyword matching and semantic relevance.

## Limitations

This project uses basic keyword-based retrieval. It may fail to find relevant information when a customer's query uses different words from those available in the knowledge base.

A keyword match also does not necessarily mean that the retrieved FAQ is relevant to the customer's actual question.

## Future Improvements

- Add more verified customer support FAQs.
- Implement semantic search using text embeddings.
- Explore vector databases for efficient similarity search.
- Integrate a Large Language Model (LLM).
- Develop a complete RAG chatbot with instructions to avoid unsupported answers.

## Project Files

- `mini_rag_faq.csv` – Original FAQ dataset.
- `knowledge_base.csv` – Cleaned and prepared knowledge base.
- `customer_support_rag_preparation.ipynb` – Jupyter Notebook containing the project workflow.

## Author

**Areej Zahra**

GitHub: [areejzahra-ai](https://github.com/areejzahra-ai)# customer-support-rag-knowledge-base
A Pandas project focused on preparing a customer support FAQ knowledge base and testing basic keyword-based retrieval for a future RAG chatbot.
