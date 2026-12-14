# Agentic RAG with CrewAI

The notebook routes questions to the course PDF (*Attention Is All You Need*), a Tavily web search or direct generation. **Step 8** demonstrates all three paths. **Step 9** displays the decisions, answers and sources for each run.

## Run the notebook

1. Put the supplied PDF at `data/trasformer_research_paper-dataset.pdf` relative to the notebook. Keep the spelling of the original filename.
2. Create a Python 3.12 environment and install the dependencies from the project directory.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install "crewai[tools]==1.15.52" "crewai-tools==1.15.52" "langchain-community==0.3.31" "tavily-python==0.8.5" openai pydantic python-dotenv reportlab pypdf matplotlib seaborn scikit-learn pandas ipykernel jupyterlab
```

3. Create a local `.env` beside the notebook with the settings below. Fill in both keys privately. Keep this file out of Git and LMS submissions.

```dotenv
OPENAI_API_KEY=
TAVILY_API_KEY=
OPENAI_MODEL_NAME=gpt-4o-mini
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
```

4. Run `python -m jupyter lab`, open the notebook and select the project environment. Restart the kernel and run all cells in order. Live requests use OpenAI billing and Tavily credits. Results and timings can vary.

To try another question after Step 8, run `await run_agentic_rag("Why does the Transformer use positional encoding?")` in a new cell. Rerun Step 9 to refresh the table, JSON export and diagrams. Step 8.2 resets the in-memory history. Step 9.2 overwrites `logs/interaction_logs.json` with the current history.

## How the agents collaborate

CrewAI provides role-based agents, task-specific tools and structured outputs. The Router returns a validated source and a short justification. Python waits for this decision before creating the Retriever task. This keeps tool selection explicit and avoids unnecessary searches for creative prompts. The Retriever uses PDFSearchTool for the paper or a CrewAI wrapper around TavilySearchResults for web questions. GENERATE calls the model directly.

The workflow checks the returned route, evidence flag and presence of citations and excerpts. These checks cannot verify every claim. The JSON log records tool assignment. CrewAI's execution messages in Steps 8.4 and 8.5 show the actual calls.

## Results and trade-offs

The Router matched all nine expected labels, three per route. This small test measures routing only. The demonstration runs took 7.07 seconds for PDF, 8.84 for WEB and 3.25 for GENERATE.

- Changing the PDF tool's limit from five to two reduced context from 18,728 to 6,435 characters (65.64%) while retaining the six-layer answer on page 3. Passing the limit to the search call alone had no effect. Some text still repeated, and a smaller result set could miss evidence for broader questions.
- Web sources disagreed about the latest Python version. The Retriever accepted a historical announcement from python.org as current. The final task asks for date checks and abstention when evidence is insufficient. This mitigation has not been verified on the original failed question. The successful RoPE demonstration cited secondary sources.
- Jupyter already runs an event loop. Awaiting CrewAI's asynchronous kickoff resolved the synchronous execution error while preserving the order of the two agents.
