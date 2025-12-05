# 🧪 AI Test Generator Agent (Python + AST + Pytest)

This project implements a simple **AI Test Generator Agent** that:
- extracts functions automatically from a Python module using the `ast` library
- generates corresponding pytest test cases
- runs the generated tests in a sandbox
- measures code coverage using `coverage.py`

This forms the foundation for an AI-driven test generation system and can be extended to use
LLMs (Gemini / GPT) for advanced test synthesis.

---

## 🚀 Features

✔ Extracts all function names from a Python file  
✔ Automatically generates pytest test functions  
✔ Runs tests via sandboxed subprocess  
✔ Provides coverage report via `coverage.py`  
✔ Fully extendable for LLM-based test generation  

---

## 📁 Project Structure

ai-test-generator-agent/
│
├── agent.py # Main agent script
├── dummy_module.py # Sample Python file under test (auto-created)
└── test_generated.py # Auto-generated pytest file

yaml
Copy code

---

## ▶️ How It Works

### 1️⃣ Create or load a Python module  
The agent starts by generating or reading a Python file (`dummy_module.py`) that contains functions.

### 2️⃣ Extract functions  
Using Python’s built-in `ast` module, all top-level function names are detected.

### 3️⃣ Generate tests  
For each function, a simple pytest test is auto-generated.

### 4️⃣ Run the tests  
The agent invokes pytest in a sandboxed subprocess.

### 5️⃣ Measure coverage  
Coverage is recorded using `coverage.py`.

---

## 🧑‍💻 Running the Project

### 1. Install dependencies
pip install pytest coverage

shell
Copy code

### 2. Run the agent
python agent.py

shell
Copy code

### 3. View coverage
After running the agent:

coverage report -m

yaml
Copy code

---

## 🧠 Example Output

Functions found: ['add', 'subtract', 'divide']
Generated test_generated.py

3 passed in 0.01s
Name Stmts Miss Cover
dummy_module.py 10 0 100%

yaml
Copy code

---

## 🔮 Next Steps (Future Work)

This project can be extended to:

- Generate tests using **Large Language Models (LLMs)**  
- Perform **mutation testing**  
- Detect **flaky tests**  
- Integrate with CI/CD pipelines  
- Support multiple modules at once  

---

## 📌 About

This project is part of a broader exploration of **AI-driven code and test generation** and supports thesis work on evaluating AI-generated test quality.

---
