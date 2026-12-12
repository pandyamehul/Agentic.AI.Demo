# Agentic AI Engineering

This repository showcases hands-on exploration of single-agent and multi-agent patterns using Agentic AI Engineering concepts. The examples are Jupyter notebooks, ranging from basic agent calls to research and creative workflows.

## Key technology stack

- **Python and Jupyter notebooks** for interactive experiments. ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
- **OpenAI Agents SDK** (`openai-agents`, predominantly pinned to `0.2.2`) and the OpenAI API for creating and running agents. ![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
- **Pydantic** and Python type hints for structured agent outputs and tool inputs. ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?logo=pydantic&logoColor=white)
- **SQLite sessions** (`SQLiteSession`) for conversational context across agent runs. ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
- **Tavily Search API** via custom function tools for web research; OpenAI's **Code Interpreter** is used for analysis.
- **python-dotenv** for loading API keys, and **IPython** for Markdown display.

The current notebooks use OpenAI models; Gemini and Claude integrations are not shown in the examples so far.

## Agentic patterns

- **Single agent:** focused agents for fact-checking, short-form content, research, and travel planning.
- **Session memory:** reuse a session across runs so an agent can use earlier conversation context.
- **Tool use:** give an agent access to a custom Tavily search function or a built-in code interpreter.
- **Sequential orchestration:** a Python manager passes results between specialist agents, such as researcher -> analyst -> writer or creative director -> strategist -> copywriter.
- **Agent as a tool:** a writer invokes specialist search, fundamentals, or sentiment agents as tools.
- **Handoffs:** a planner transfers control and structured context to a writer.
- **Input guardrails:** classifier agents check for political or defense-related topics and can trigger a tripwire.
- **Structured outputs and tracing:** Pydantic schemas define outputs between steps; OpenAI traces help inspect agent and tool execution.

## Notebook guide

| Notebook | Focus |
| --- | --- |
| [Simple agent](01.Simple-Agent/1.0_AI-Agent.Simple.ipynb) | Fact-checking without memory or tools |
| [Tweet bot](01.Simple-Agent/1.1_AI-Agent.TweetBot.ipynb) | Generating short-form content |
| [Agent with memory](01.Simple-Agent/1.2_AI-Agent.withMemory.ipynb) | Comparing runs with and without session memory |
| [Travel planner](01.Simple-Agent/1.3_AI-Agent.TravelPlanner.ipynb) | Using session memory in a travel assistant |
| [Agent with tools](01.Simple-Agent/1.4_AI-Agent.wTools.ipynb) | Tavily search and code interpreter |
| [Research workflow](02.Multi-Agent/2.1_MultiAI-Agent.Wf.ipynb) | Researcher, analyst, and writer pipeline |
| [Creative workflow](02.Multi-Agent/2.2_MultiAI-Agent.Wf2.ipynb) | Creative director, strategist, and copywriter pipeline |
| [Research agent](02.Multi-Agent/2.3_Research-Agent.ipynb) | Planning, guardrails, agents as tools, and handoffs |
| [Sentiment agent](02.Multi-Agent/2.4_Sentiment-Agent.ipynb) | Company sentiment analysis as a writer's tool |

Additional course notes are in [Learning.Notes.md](Learning.Notes.md).

## Getting started

1. Open a notebook in Jupyter or VS Code with a Python notebook kernel.
2. Follow the notebook's setup cells to install its dependencies. Check the cells before running them: some uninstall or upgrade packages in the active environment.
3. Configure `OPENAI_API_KEY` and, for examples using Tavily, `TAVILY_API_KEY` as environment variables or in a local `.env` file. Several notebooks also prompt for missing keys. Do not commit credentials.
4. Run the cells in order. These are learning examples; model names, access, dependencies, and individual cells may need adjustment for your environment. API and tool calls may incur charges.
