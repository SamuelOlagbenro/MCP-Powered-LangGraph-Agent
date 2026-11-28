# MCP-Powered-LangGraph-Agent
<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Asyncio-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
</p>
<p align="left">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=chainlink&logoColor=white" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/FastMCP-00A67E?style=for-the-badge" />
</p>
<p align="left">
  <img src="https://img.shields.io/badge/Model_Context_Protocol-8A2BE2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Context7-2563EB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Met_Museum_MCP-8B4513?style=for-the-badge" />
  <img src="https://img.shields.io/badge/STDIO-555555?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Streamable_HTTP-008080?style=for-the-badge" />
</p>
<p align="left">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
</p>

Building Intelligent AI Agents with Model Context Protocol (MCP), LangGraph, and Python


## Overview

This project explores how to build intelligent AI applications using the Model Context Protocol (MCP) and LangGraph.

It demonstrates how AI agents can connect to external tools and services, retrieve information, access up-to-date documentation, and interact with external data sources through standardized MCP connections.

The project consists of two practical implementations:

* MCP-Powered LangGraph Application: A ReAct-based AI agent that connects to Context7 and The Metropolitan Museum of Art MCP servers, allowing users to interact with library documentation and museum collection information through natural language.
* Running Existing MCP Servers: A practical exploration of how MCP clients communicate with existing servers using STDIO and Streamable HTTP transports through the FastMCP library.

The goal is to understand how MCP, LLMs, and agentic workflows work together to build more capable AI applications.

Key Features

* Multiple MCP Server Integration: Connects an AI application to multiple MCP servers through a single client.
* ReAct Agent Architecture: Uses reasoning and tool-calling capabilities to respond to user requests.
* Context7 Integration: Retrieves up-to-date programming library and framework documentation.
* Met Museum Integration: Accesses information from The Metropolitan Museum of Art collection.
* Multiple Transport Mechanisms: Demonstrates STDIO and Streamable HTTP communication.
* Conversation Memory: Uses LangGraph’s InMemorySaver to maintain conversational context during a session.
* Asynchronous Communication: Uses Python’s asyncio and await for MCP operations.
* Interactive CLI: Provides a continuous command-line interface for interacting with the AI agent.

Technologies Used

Technology	Purpose
Python	Core programming language
Model Context Protocol (MCP)	Standardized communication between AI applications and external tools
LangGraph	Building and orchestrating the ReAct agent
LangChain	LLM and tool integration
LangChain MCP Adapters	Converting MCP tools into LangChain-compatible tools
FastMCP	Creating MCP clients and connecting to existing servers
OpenAI API	Language model and reasoning capabilities
Context7	Accessing up-to-date programming documentation
Met Museum MCP	Accessing museum collection information
Asyncio	Asynchronous operations
Jupyter Notebook	Interactive experimentation and implementation

Architecture

The application follows a multi-server MCP architecture.

                  USER
                    |
                    v
             Python Application
                    |
                    v
             LangGraph ReAct Agent
                    |
                    v
                LLM Model
                    |
                    v
             MCP Tool Integration
                    |
           +--------+--------+
           |                 |
           v                 v
      Context7 MCP       Met Museum MCP
        Server               Server
           |                 |
      HTTP Transport     STDIO Transport
           |                 |
           v                 v
    Library Documentation  Museum Collection
           |                 |
           +--------+--------+
                    |
                    v
              Agent Response
                    |
                    v
                  USER

The agent determines which available tool is appropriate for a request, executes the tool, observes the result, and uses the returned information to generate a response.

Project Implementations

1. MCP-Powered LangGraph Application

This implementation combines LangGraph, LangChain MCP Adapters, and an OpenAI language model to create an AI agent capable of interacting with multiple MCP servers.

MCP Servers Integrated:

* Context7: Connects through Streamable HTTP to retrieve programming documentation.
* Met Museum: Connects through STDIO using Node.js and NPX to access museum collection data.

How it works:

1. The application initializes the MCP client.
2. The client connects to the configured MCP servers.
3. Available tools are retrieved using client.get_tools().
4. LangGraph creates a ReAct agent with access to the retrieved tools.
5. The user submits a natural language question.
6. The agent selects and executes the appropriate tool.
7. The agent uses the tool response to generate an answer.
8. Conversation memory maintains context throughout the session.

2. Running Existing MCP Servers

This implementation explores MCP client-server communication using the FastMCP library.

It demonstrates two major transport mechanisms:

STDIO Transport

Uses standard input and output streams to communicate with a locally executed MCP server.

The implementation launches the Context7 MCP server through NPX:

stdio_transport = StdioTransport(
    command="npx",
    args=["-y", "@upstash/context7-mcp"]
)

Streamable HTTP Transport

Connects to a remotely hosted MCP server through an HTTP endpoint.

http_transport = StreamableHttpTransport(
    url="https://mcp.context7.com/mcp"
)

The notebook demonstrates:

* Creating MCP clients.
* Establishing connections with existing MCP servers.
* Discovering available tools using list_tools().
* Executing MCP tools using call_tool().
* Resolving library identifiers through Context7.
* Retrieving programming documentation using query-docs.
* Comparing local STDIO communication with remote HTTP communication.

Project Structure

MCP-Powered-LangGraph-Agent/
│
├── main.py
│
├── Run Existing MCP Servers.ipynb
│
├── README.md
│
└── requirements.txt

* main.py – Main LangGraph ReAct agent implementation.
* Run Existing MCP Servers.ipynb – Practical implementation of MCP clients and transport mechanisms.
* README.md – Project documentation.
* requirements.txt – Python dependencies.

Installation and Setup

1. Clone the Repository

git clone https://github.com/YOUR_USERNAME/MCP-Powered-LangGraph-Agent.git
cd MCP-Powered-LangGraph-Agent

2. Create a Virtual Environment

python -m venv .venv

Activate it:

Windows

.venv\Scripts\activate

Linux / macOS

source .venv/bin/activate

3. Install Dependencies

pip install langgraph==0.6.6
pip install langchain==0.3.27
pip install langchain-openai==0.3.32
pip install langchain-mcp-adapters==0.1.9
pip install fastmcp

You will also need:

* Python installed on your system.
* Node.js and NPX for the Met Museum and local Context7 MCP server connections.
* An OpenAI API key.

4. Configure Your OpenAI API Key

Set your API key as an environment variable.

Linux / macOS

export OPENAI_API_KEY="your_api_key"

Windows PowerShell

$env:OPENAI_API_KEY="your_api_key"

Never commit your API key or other credentials to GitHub.

5. Run the LangGraph Application

python main.py

Once the application starts, it introduces its capabilities and displays an interactive menu.

Menu:
1. Ask the agent a question
2. Quit
Enter your choice (1 or 2):

Select option 1 to interact with the agent or option 2 to exit.

6. Run the MCP Notebook

Open the notebook:

jupyter notebook

Select Run Existing MCP Servers.ipynb and execute the cells sequentially.

Example Use Cases

Programming Documentation

Ask the agent questions about Python libraries, frameworks, APIs, and implementation patterns using Context7.

Museum Collection Exploration

Ask questions about artworks and collection information available through The Metropolitan Museum of Art MCP server.

MCP Server Communication

Explore how Python applications connect to MCP servers through local STDIO and remote HTTP transports.

Agentic AI Development

Understand how LLMs discover tools, execute actions, observe results, and generate context-aware responses.

Key Concepts Learned

* Model Context Protocol (MCP).
* MCP client-server architecture.
* STDIO and Streamable HTTP transports.
* Multi-server MCP integration.
* LangGraph ReAct agent development.
* Tool discovery and execution.
* LangChain MCP Adapters.
* Asynchronous Python programming.
* Conversation memory and session management.
* Context-aware AI applications.

Future Improvements

Potential extensions include:

* Integrating additional MCP servers.
* Supporting different LLM providers and open-source models.
* Building a web-based chat interface.
* Adding persistent conversation storage.
* Implementing more advanced multi-agent workflows.
* Integrating additional APIs and external data sources.

Learning Resources

* Model Context Protocol
* LangGraph Documentation
* LangChain MCP Adapters
* FastMCP Documentation
* Context7
* The Metropolitan Museum of Art

Acknowledgements

This project was developed as part of my hands-on learning and exploration of MCP, LangGraph, and Agentic AI application development.


Author

Samuel Olagbenro

Data Scientist | AI/ML Engineer | Generative AI & Agentic AI Enthusiast

* GitHub: https://github.com/samueleniola
* LinkedIn: https://www.linkedin.com/in/samuel-olagbenro-b27a433a0/

⸻

⭐ If you find this project useful, feel free to star the repository!
