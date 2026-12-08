
# 🤖 Autonomous Data Science Co-Pilot

An AI-powered data analysis system designed to automate the end-to-end data science workflow using multiple specialized agents. The application helps users analyze datasets, identify data quality issues, generate visualizations, and obtain meaningful insights through natural language interactions.

Built using Python, Streamlit, LangChain, and Groq LLM, the system aims to simplify exploratory data analysis and reduce manual effort through an agent-based architecture.

## ✨ Key Features

- **Automated Data Loading:** Upload datasets and process structured data files.
- **Data Profiling:** Analyze dataset structure, data types, missing values, and statistical summaries.
- **Data Cleaning:** Identify and handle missing values, duplicate records, and data inconsistencies.
- **Automated Visualization:** Generate meaningful charts and graphical representations of data.
- **AI-Powered Analysis:** Use LLMs to interpret datasets and generate insights in natural language.
- **Code Generation:** Generate Python code for data analysis and visualization tasks.
- **Code Execution:** Execute generated code to perform analysis.
- **Error Handling:** Identify execution errors and attempt automated corrections.

## 🧠 Multi-Agent Architecture

The project follows a modular multi-agent architecture in which each agent performs a specialized task.

| Agent | Responsibility |
|---|---|
| FileReaderAgent | Reads and loads uploaded datasets. |
| DataProfiler | Examines dataset structure and statistical properties. |
| DataCleaner | Handles missing values, duplicates, and data inconsistencies. |
| VisualizationAgent | Creates charts and visual representations. |
| LLMAnalysisAgent | Generates AI-powered insights and interpretations. |
| CodeGeneratorAgent | Generates Python code for analytical tasks. |
| CodeExecutorAgent | Executes generated Python code. |
| ErrorFixAgent | Detects errors and assists in correcting generated code. |

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web interface |
| Pandas | Data manipulation and processing |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Data visualization |
| LangChain | LLM application orchestration |
| Groq API | Access to large language models |
| Llama 3.3 70B | AI-powered analysis and insights |

## ⚙️ Workflow

1. **Upload Dataset:** The user uploads a dataset through the Streamlit interface.
2. **Data Profiling:** The DataProfiler examines the dataset and generates an overview.
3. **Data Cleaning:** The DataCleaner processes missing values, duplicates, and inconsistencies.
4. **Visualization:** The VisualizationAgent generates relevant charts and graphs.
5. **AI Analysis:** The LLMAnalysisAgent interprets the data and provides meaningful insights.
6. **Code Generation:** The CodeGeneratorAgent generates Python code based on analytical requirements.
7. **Code Execution:** The CodeExecutorAgent executes the generated code.
8. **Error Correction:** The ErrorFixAgent assists in identifying and correcting execution errors.

## 🏗️ System Architecture

```text
              User
                |
                v
       Streamlit Interface
                |
                v
         FileReaderAgent
                |
                v
         DataProfiler
                |
                v
          DataCleaner
                |
                v
       VisualizationAgent
                |
                v
        LLMAnalysisAgent
                |
                v
       CodeGeneratorAgent
                |
                v
        CodeExecutorAgent
                |
                v
           ErrorFixAgent
                |
                v
       Analysis & Insights
```

## 📂 Project Structure

```text
Autonomous-Data-Science-CoPilot/
│
├── agents/
│   ├── file_reader.py
│   ├── data_profiler.py
│   ├── data_cleaner.py
│   ├── visualization_agent.py
│   ├── llm_analysis_agent.py
│   ├── code_generator_agent.py
│   ├── code_executor_agent.py
│   └── error_fix_agent.py
│
├── app.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```

*Note: Update the folder structure according to your actual implementation.*

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Autonomous-Data-Science-CoPilot
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

```env
GROQ_API_KEY=your_groq_api_key
```

Never commit your API keys or other sensitive credentials to GitHub.

### 5. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## 🎯 Project Objectives

- Automate repetitive data science tasks.
- Simplify exploratory data analysis.
- Generate meaningful insights using Large Language Models.
- Reduce manual coding through AI-powered code generation.
- Improve productivity through specialized AI agents.
- Provide an interactive platform for data analysis.

## 🔮 Future Enhancements

- Support for larger and more diverse datasets.
- Advanced machine learning model integration.
- Interactive natural language querying.
- Automated predictive analytics.
- Improved data visualization and reporting.
- Enhanced code execution security and error recovery.
