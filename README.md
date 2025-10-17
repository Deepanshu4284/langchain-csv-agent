# LangChain CSV Data Analyst Agent 🤖

This project features an autonomous AI agent built with LangChain that can perform data analysis on CSV files. Powered by a local Ollama LLM, this agent interprets natural language questions, writes Python code, executes it, and returns the answer.


## ✨ Features

-   **Natural Language Queries**: Ask questions about your data in plain English.
-   **Code Generation & Execution**: The agent uses a Python REPL to dynamically write and run code (primarily with Pandas) to find answers.
-   **Local First**: Runs entirely on your machine using Ollama, ensuring data privacy and no API costs.
-   **Extensible**: Easily add new tools (like the included QR code generator) to expand the agent's capabilities.

## 🛠️ Technology Stack

-   **Framework**: LangChain
-   **LLM**: Ollama (e.g., Llama 3, Mistral)
-   **Core Libraries**: `langchain-experimental`, `pandas`, `python-dotenv`

## ⚙️ Setup and Installation

Follow these steps to get the project running on your local machine.

### 1. Prerequisites

-   **Python 3.8+**: Make sure you have a modern version of Python installed.
-   **Ollama**: You must have [Ollama](https://ollama.com/) installed and running.

### 2. Clone the Repository

```bash
git clone [https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git)
cd YOUR_REPOSITORY_NAME
```

### 3. Set Up a Virtual Environment

It's highly recommended to use a virtual environment.

```bash
# Create the virtual environment
python -m venv venv

# Activate it
# On macOS/Linux:
source venv/bin/activate
# On Windows:
.\venv\Scripts\activate
```

### 4. Install Dependencies

Install all the required Python packages.

```bash
pip install -r requirements.txt
```

### 5. Configure Ollama Model

Pull a model for the agent to use. We recommend Llama 3.

```bash
ollama pull llama3
```

### 6. Set Up Environment Variables

Create a `.env` file in the root of the project directory by copying the example file.

```bash
cp .env.example .env
```

Now, open the `.env` file and specify the model you pulled.

```env
# .env
OLLAMA_MODEL=llama3
```

## ▶️ How to Run

To start the agent, simply run the `main.py` script:

```bash
python main.py
```

The script will start, and the agent will begin processing the query defined within `main.py`. You can modify the `input` variable in the script to ask your own questions about the `episode_info.csv` data.

## 示例 Example Interaction

Here's an example of a query and the agent's response:

**Query:**
> "Count the number of episodes for each season and tell me which season has the most."

**Agent's Final Answer:**
> "The season with the most episodes is Season 1."