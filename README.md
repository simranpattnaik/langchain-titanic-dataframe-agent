# LangChain Titanic DataFrame Agent

This project is a simple **LangChain DataFrame Agent** built using **Python, Pandas, and Google Gemini**.  
It allows us to interact with a CSV dataset using natural language questions instead of writing manual pandas code every time.

In this project, I used the **Titanic dataset** and created an AI-powered agent that can:
- read the dataset
- answer questions about rows and columns
- compare original and modified dataframes
- perform analysis using natural language prompts

---

## Project Overview

The main goal of this project is to explore how **LangChain agents** can work with **pandas DataFrames**.

Instead of manually writing code like filtering rows, checking missing values, or comparing columns, the agent can do it by understanding text-based questions.

For example:
- How many rows are there?
- How many people have more than 3 siblings?
- Are the number of columns same in all the dataframe?
- How many rows in the age column are different?

This makes data analysis easier and more interactive.

---

## Technologies Used

- **Python**
- **Pandas**
- **LangChain**
- **LangChain Experimental**
- **LangChain Google GenAI**
- **Google Gemini 2.5 Flash**
- **Jupyter Notebook**

---

## Libraries Used

```python
langchain
langchain-experimental
langchain-openai
langchain-google-genai
google-generativeai
pandas
watermark
tabulate

What This Code Does:

This notebook performs multiple steps:

Original DataFrame
Loads the Titanic dataset
Checks shape and preview of data
Agent Querying
Finds total rows
Checks people with more than 3 siblings
Data Cleaning
Fills missing values in Age using mean

conclusion:

This project is a good example of combining AI + Data Analysis.
It shows how we can use LangChain agents with Pandas and Gemini to interact with datasets in a smarter and easier way.
It is beginner-friendly and useful for learning how LLMs can help in real data analysis tasks
