# Agentic AI Meeting Preparation Assistant

## Overview

The **Agentic AI Meeting Preparation Assistant** is an AI-powered system that helps users prepare for upcoming client meetings.

Instead of manually searching through client documents, previous meeting notes, and stored client information, the agent retrieves relevant information from multiple sources and generates a concise meeting preparation brief.

The system demonstrates:

* Retrieval-Augmented Generation (RAG)
* Vector search using FAISS
* Short-term conversational memory
* Long-term client memory
* Agentic workflow with tool calling
* Multi-source information retrieval
* AI-generated meeting preparation briefs

---

## Problem Statement

Before an important client meeting, a manager may need to review:

* Client information
* Project status
* Risks and blockers
* Previous meeting discussions
* Action items
* Client priorities
* Recurring concerns

Manually collecting this information can be time-consuming.

This project uses an agentic AI workflow to retrieve the relevant information automatically and prepare a meeting brief.

---

## Example Scenario

A manager asks:

> Prepare me for my meeting with Acme Corp.

The agent determines what information is required and uses the available tools to retrieve it.

The agent can:

1. Search client documents
2. Search previous meeting notes
3. Retrieve persistent client memory
4. Synthesize the retrieved information
5. Generate a concise meeting preparation brief

---

## System Architecture

```text
                    User Query

                        |
                        v

              +-------------------+
              |    AI Agent       |
              | Gemini Interactions|
              +-------------------+
                        |
             Decides which tools
                are required
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
   Client Document   Meeting Notes   Client Memory
      Search           Search        Retrieval
          |             |             |
          v             v             v
        FAISS         FAISS       Persistent
        Vector        Vector        Memory
        Search        Search        Retrieval
          |             |             |
          +-------------+-------------+
                        |
                        v
              Retrieved Information
                        |
                        v
                Gemini Synthesis
                        |
                        v
              Meeting Preparation
                     Brief
```

---

## Key Components

### 1. Retrieval-Augmented Generation (RAG)

The system uses **FAISS** as a vector database for semantic retrieval.

Client documents and previous meeting information are converted into embeddings and stored in FAISS.

When the agent needs information, it performs semantic similarity search to retrieve relevant content.

The retrieved information is then provided to Gemini for generating the final response.

### 2. Short-Term Memory

Short-term memory maintains the current conversation context.

The system stores user and assistant messages in `conversation_history`.

This allows the agent to use previous conversation context when processing subsequent requests.

### 3. Long-Term Memory

Persistent client information is stored separately from the current conversation.

The project includes client memory data containing information such as:

* Client preferences
* Executive priorities
* Recurring concerns
* Communication preferences

The `retrieve_client_memory` tool retrieves relevant information for a specific client.

---

## Agent Tools

The agent uses three tools.

### `search_client_documents`

Searches client documents for:

* Company information
* Project status
* Risks
* Priorities
* Stakeholders
* Blockers
* Milestones
* Contracts

### `search_meeting_notes`

Searches previous meeting notes for:

* Discussions
* Decisions
* Action items
* Concerns
* Risks
* Project updates

### `retrieve_client_memory`

Retrieves persistent information about a client, including:

* Communication preferences
* Executive priorities
* Recurring concerns

---

## Agentic Workflow

The system is not implemented as a simple question-answering chatbot.

The agent determines which tools are relevant to the user's request.

For example, for a meeting preparation request, the agent may perform:

```text
User Request
     |
     v
Gemini Agent
     |
     +----> search_meeting_notes
     |
     +----> retrieve_client_memory
     |
     +----> search_client_documents
     |
     v
Retrieved Context
     |
     v
Gemini
     |
     v
Final Meeting Brief
```

The number and order of tool calls can vary depending on the user's request.

---

## Example Output

For an Acme Corp meeting preparation request, the system can identify topics such as:

* Production timeline risks
* API integration testing delays
* Dashboard performance concerns
* Operational disruption during rollout
* Previous action items
* Stakeholder priorities
* Recommended discussion topics

The final response is presented as a concise professional meeting brief.

---

## Project Structure

```text
agentic_meeting_assistant/
│
├── agentic_meeting_assistant.ipynb
│
├── data/
│   ├── client_documents/
│   │   ├── acme_company_profile.txt
│   │   ├── acme_project_status.txt
│   │   └── acme_contract_summary.txt
│   │
│   ├── meeting_notes/
│   │   ├── meeting_2026_07_15.txt
│   │   ├── meeting_2026_08_01.txt
│   │   └── meeting_2026_08_20.txt
│   │
│   └── client_memory.json
│
├── screenshots/
│   ├── 01_gemini_api_configuration.png
│   ├── 02_knowledge_base_verification.png
│   ├── 03a_chunking_and_embeddings.png
│   ├── 03b_faiss_index.png
│   ├── 04_memory.png
│   └── 05_agentic_workflow_final_brief.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

The `.env` file contains the Gemini API key and must not be committed to GitHub.

---

## Technologies Used

* Python
* Google Gemini API
* Gemini Interactions API
* FAISS
* Sentence Transformers
* NumPy
* Jupyter Notebook

---

## Installation

Clone the repository and create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment.

### Linux / macOS

```bash
source .venv/bin/activate
```

### Windows

```bash
.venv/Scripts/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## API Key Configuration

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_api_key_here
```

Do not commit the `.env` file to GitHub.

The `.gitignore` file excludes environment variables and virtual environments from version control.

---

## Running the Project

Open the notebook:

```text
agentic_meeting_assistant.ipynb
```

Run the notebook cells in order.

Then provide a meeting preparation query such as:

```python
query = "Prepare me for my meeting with Acme Corp."
```

The agent retrieves the relevant information and generates the meeting preparation brief.

---

## Example Agent Execution

For a meeting preparation request, the agent can dynamically select the
tools required to gather relevant information.

Example execution:

```text
ACME CORP — MEETING PREPARATION BRIEF

--- Agent iteration 1 ---

Agent requested tool: search_meeting_notes
Arguments: {'query': 'risks concerns'}

--- Agent iteration 2 ---

Agent requested tool: retrieve_client_memory
Arguments: {'client': 'Acme Corp'}

--- Agent iteration 3 ---

FINAL MEETING BRIEF
```

The generated meeting brief can summarize:

* Deployment timeline risks
* Integration testing delays
* Dashboard performance concerns
* API integration issues
* Data quality concerns
* Stakeholder priorities
* Outstanding action items
* Recommended discussion points

The exact number and order of tool calls may vary depending on the user's
request and the information required.

The implementation also handles Gemini API rate limits and free-tier quota
exhaustion without performing automatic retries.

---

## Requirements

The project demonstrates the following assignment requirements:

| Requirement       | Implementation                      |
| ----------------- | ----------------------------------- |
| RAG               | FAISS vector search + embeddings    |
| Vector Database   | FAISS                               |
| Short-Term Memory | Conversation history                |
| Long-Term Memory  | Persistent client memory            |
| Agentic Workflow  | Gemini tool selection and execution |
| Tool 1            | Client document search              |
| Tool 2            | Meeting notes search                |
| Tool 3            | Client memory retrieval             |
| Final Output      | Meeting preparation brief           |

---

## Limitations

The system depends on the availability and quota limits of the Gemini API.

The application also depends on the quality and coverage of the documents, meeting notes, and stored client memory available to the retrieval system.

---

## Future Improvements

Possible future improvements include:

* Adding a web search tool
* Adding calendar integration
* Adding email retrieval
* Adding automatic action-item tracking
* Adding a user interface
* Adding more persistent memory
* Adding evaluation metrics for retrieval quality
