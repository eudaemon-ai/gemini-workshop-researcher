# Gemini CLI Workshop: The AI-Powered Research Assistant

## 1. Workshop Overview

Welcome, researchers and librarians! This workshop demonstrates how to use the Gemini CLI as a powerful AI assistant to manage a digital research project. We'll learn how to organize data, work with Python scripts, and document our findings, all from the command line.

Our analogy for this workshop is a digital research library. The project folder is your "library," files are your "books" and "research notes," and Gemini is your AI "research assistant," capable of reading, writing, and finding information in an instant.

*   **Workshop Title:** Gemini CLI Workshop: The AI-Powered Research Assistant
*   **Target Audience:** Researchers, librarians, and academics with some familiarity with Python, who are new to command-line tools and AI assistants.
*   **Workshop Duration:** Approximately 2 hours 45 minutes.

---

## 2. Learning Objectives

By the end of this workshop, you will be able to:

*   Use the Gemini CLI to navigate and manage a research project structure.
*   Generate, modify, and document Python code snippets and functions with AI assistance.
*   Read, summarize, and analyze data from various file formats.
*   Search through an entire project to quickly locate specific information or code.
*   Understand how to use Git and GitHub to version control and collaborate on research.

---

## 3. Prerequisites ("Preparing Your Research")

Please ensure you have the following set up before we begin:

*   A computer with an internet connection.
*   A [GitHub](https://github.com/) account.
*   The Gemini CLI installed and configured.
*   Python and Jupyter Notebook installed.
*   A text editor (like VS Code) is recommended.

---

## 4. The Scenario: Analyzing Historical Data

We are research librarians analyzing a dataset of historical book publications. Our goal is to use Python to extract insights and document our process in a Jupyter Notebook. Our AI research assistant, Gemini, will help us streamline the entire workflow.

---

## 5. Workshop Modules

### Module 1: Setting Up Your Digital Library (15 mins)

*   **Concept:** Introduction to the tools and project structure.
*   **Analogy:** Organizing your library and meeting your research assistant.
*   **Steps:**
    1.  **CLI & Gemini:** A quick refresher—the CLI is for direct commands, and Gemini is your AI assistant that understands them.
    2.  **GitHub:** Our shared, cloud-based library where all our research is stored.
    3.  **Setup:**
        *   Open your terminal.
        *   Clone the workshop repository: `git clone <repository-url>`
        *   Navigate into the project: `cd gemini-workshop-researcher`
        *   **Explore the structure:** Use `ls -R` and ask Gemini to explain the purpose of the `data/`, `notebooks/`, and `src/` directories.

### Module 2: Data Exploration & Initial Scripting (45 mins)

*   **Concept:** Using AI to understand a dataset and generate foundational code.
*   **Analogy:** Performing a preliminary review of source materials.
*   **Steps:**
    1.  **Examine the dataset:** First, read the raw data.
        *   **Prompt:** `gemini file read data/publications.csv`
    2.  **Summarize the data:** Ask Gemini for a high-level summary.
        *   **Prompt:** `gemini "Summarize this CSV data. What are the columns? What is the range of publication years?" < data/publications.csv`
    3.  **Generate a Python script:** Create a script to parse the data programmatically.
        *   **Prompt:** `gemini "Generate a Python script that reads 'data/publications.csv' using the pandas library and prints the first 5 rows." > src/read_data.py`
    4.  **Run the script:** Execute the code to verify it works.
        *   **Command:** `python src/read_data.py`
    5.  **Iterate on the script:** Ask Gemini to modify the script to add new functionality.
        *   **Prompt:** `gemini "Generate a new version of the python script in 'src/read_data.py' that also prints the total number of books in the dataset." | gemini file replace -f src/read_data.py`
    6.  **Exercise:** Ask Gemini to generate a *new* script, `src/analyze_authors.py`, that reads the CSV and prints a list of unique authors. Run the new script.

### Module 3: Advanced Analysis & Code Refinement (45 mins)

*   **Concept:** Generating more complex logic and using AI as a coding partner.
*   **Analogy:** Developing your core research thesis.
*   **Steps:**
    1.  **Generate a function:** Let's create a reusable piece of code.
        *   **Prompt:** `gemini "Generate a python function that takes a pandas DataFrame and a year as input, and returns a new DataFrame containing only books published after that year. Include comments explaining the code."`
    2.  **Add function to script:** Use the `replace` command to insert the new function into your `read_data.py` script. This is a more complex edit.
    3.  **Ask for improvements:** AI can also help refactor or debug.
        *   **Prompt:** `gemini "I have a python script. How could I make it more efficient or easier to read?" < src/read_data.py`
    4.  **Exercise:** Ask Gemini to generate a new function that finds the book with the earliest publication year in the dataset. Add this function to `src/read_data.py` and modify the script to call it and print the result.

### Module 4: Documenting & Searching (45 mins)

*   **Concept:** Creating final outputs and navigating a growing project.
*   **Analogy:** Publishing your findings and using the library index.
*   **Steps:**
    1.  **Generate Notebook Code:** Let's create a code cell for our Jupyter Notebook to visualize the data.
        *   **Prompt:** `gemini "Generate a python code block for a jupyter notebook that uses pandas and matplotlib to create a bar chart of the number of publications per author."`
    2.  **Generate Notebook Explanation:** Now, create the text to explain the visualization.
        *   **Prompt:** `gemini "Write a markdown explanation for a jupyter notebook. Describe the bar chart that shows the number of publications for each author in the dataset."`
    3.  **(Manual Step):** Open `notebooks/analysis.ipynb` and paste the generated code and markdown into cells.
    4.  **Search the Library:** Find where you used a specific library.
        *   **Prompt:** `gemini find "pandas"`
    5.  **Find specific data:** Where did we mention "Mark Twain"?
        *   **Prompt:** `gemini find "Mark Twain"`
    6.  **Exercise:** Generate a new code cell for the notebook that calculates and prints the average publication year. Add a markdown cell explaining this calculation. Then, search the project for the variable name you used for the average.

### Module 5: Publishing Your Research (15 mins)

*   **Concept:** Version control for collaboration and reproducibility.
*   **Analogy:** Submitting your research for peer review.
*   **Steps:**
    1.  **Review your work:** See what files you've changed or created.
        *   **Command:** `git status`
    2.  **Stage your changes:** `git add .`
    3.  **Describe your contribution:** `git commit -m "Add data analysis script and initial notebook"`
    4.  **Share your findings:** `git push`

---

### Auxiliary Module 6: Synthesizing Your Research with NotebookLM (25 mins)

*   **Concept:** Using a specialized AI tool to understand and synthesize your project's documents.
*   **Analogy:** Consulting an expert librarian who has read all your research and can instantly answer questions about it.
*   **Steps:**
    1.  **What is NotebookLM?** Explain that NotebookLM is a tool designed to be an expert *in your sources*. Unlike a general chatbot, it grounds its answers in the specific documents you provide.
    2.  **Gather Your Sources:** In a new browser tab, navigate to NotebookLM. Create a new notebook and upload your key project files as sources:
        *   `data/publications.csv`
        *   `src/read_data.py`
        *   `notebooks/analysis.ipynb`
        *   Any script outputs you saved in the `outputs/` directory.
    3.  **Ask Insightful Questions:** Now you can ask questions that span across your entire project.
        *   **Summarization:** "Provide a one-paragraph summary of this research project based on all the provided sources."
        *   **Code Explanation:** "According to the `read_data.py` source, what library is used to process the data?"
        *   **Synthesize Findings:** "Using the Python scripts as a guide to methodology and the CSV file for data, what is the relationship between author and publication date?"
    4.  **Generate an Outline:** Use NotebookLM to draft a report.
        *   **Prompt:** "Generate an outline for a short research paper based on the provided sources. Include an introduction, a methodology section explaining the scripts, and a results section."

---

### Auxiliary Module 7: Publishing a Project Homepage (20 mins)

*   **Concept:** Deploying a simple webpage to a public URL to share your work.
*   **Analogy:** Publishing a title page or abstract for your research paper.
*   **Steps:**
    1.  **Review the Homepage:** We have a simple `index.html` file. Ask Gemini to read it so you know what's inside.
        *   **Prompt:** `gemini file read index.html`
    2.  **Install the Vercel CLI:** You'll need to install their command-line tool.
        *   **Command:** `npm install -g vercel`
        *   *(Note: This requires Node.js to be installed. If not available, students can use Vercel's web-based GitHub integration as an alternative.)*
    3.  **Deploy the Project:** Run one simple command from the project's root directory.
        *   **Command:** `vercel --prod`
    4.  **Follow the Prompts:** Vercel will ask you to log in (create a free account), confirm the project name, and set the root directory (accept the default).
    5.  **Visit Your Live Site:** Vercel will give you a public URL. Your research project now has a live homepage!

---

## 6. Wrap-up

*   **Recap:** We've used Gemini for code-level tasks, NotebookLM for high-level synthesis, and Vercel for public presentation. This workflow covers the full lifecycle of a modern research project.
*   **Q&A:** Open floor for questions.
*   **Next Steps:** How could you ask Gemini to add a "Methodology" section to the `index.html` file, summarizing the Python scripts?
