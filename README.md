This code is building a **very simple AI agent**. Instead of just talking to an LLM, it gives the LLM a **tool** (web search) and lets the LLM decide when to use it.

Think of it like this:

```text
                User
                  │
                  ▼
             LangGraph
                  │
                  ▼
                Gemini
                  │
      "Do I need to search?"
          │              │
         No             Yes
          │              │
          ▼              ▼
      Answer         Tavily Search
                         │
                         ▼
                    Search Results
                         │
                         ▼
                       Gemini
                         │
                         ▼
                    Final Answer
```

Let's go through it piece by piece.

---

# 1. Imports

```python
from dotenv import load_dotenv
```

Loads your `.env` file.

For example

```env
OPENAI_API_KEY=...
TAVILY_API_KEY=...
OPENAI_BASE_URL=...
```

Instead of hardcoding keys in your code, they're stored safely in `.env`.

Then

```python
load_dotenv()
```

reads them into Python.

---

## Gemini

```python
from langchain_openai import ChatOpenAI
```

Even though you're using Gemini...

```python
model="gemini-2.5-flash"
```

...you're using the **OpenAI-compatible API**, so LangChain still uses `ChatOpenAI`.

---

## Search Tool

```python
from langchain_tavily import TavilySearch
```

This is your search engine.

Without it,

```
LLM
```

can only answer from what it already knows.

With it,

```
LLM
↓

Internet
```

it can search the web.

---

## LangGraph

```python
from langgraph.graph import StateGraph, START, END
```

A graph is just a flowchart.

Example

```
START

↓

Chatbot

↓

END
```

or

```
START

↓

Chatbot

↓

Search

↓

Chatbot

↓

END
```

---

## MessagesState

```python
from langgraph.graph.message import MessagesState
```

This stores the conversation.

Imagine

```python
state = {
    "messages": [
        HumanMessage(...),
        AIMessage(...),
        ToolMessage(...)
    ]
}
```

Everything the AI knows lives here.

---

## ToolNode

```python
from langgraph.prebuilt import ToolNode
```

This is a helper.

Without it you'd have to write

```python
if tool_called:
    search_tool.invoke(...)
```

yourself.

ToolNode does it automatically.

---

## tools_condition

```python
tools_condition
```

This checks

> Did the AI request a tool?

If yes

```
Go to Search
```

If no

```
Stop
```

---

# 2. Create the LLM

```python
llm = ChatOpenAI(
    model="gemini-2.5-flash",
    temperature=0
)
```

You're creating Gemini.

Think of it as

```
Gemini Brain
```

Temperature controls creativity.

```
0

↓

Very factual
```

```
1

↓

Creative
```

---

# 3. Create Search Tool

```python
search_tool = TavilySearch(max_results=3)
```

You're making a search engine.

When called

```
Search

↓

Top 3 results
```

---

# 4. Give Gemini the Tool

```python
llm_with_tools = llm.bind_tools([search_tool])
```

This is one of the most important lines.

Before

```
Gemini

↓

Can only answer
```

After

```
Gemini

↓

Can answer

OR

Use Search
```

Now Gemini knows

> "If I need current information, I can use Tavily."

---

# 5. Chatbot Function

```python
def chatbot(state: MessagesState):
```

Whenever LangGraph reaches the chatbot node...

...this function runs.

The state looks something like

```python
{
    "messages": [
        HumanMessage("Latest AI news")
    ]
}
```

Then

```python
response = llm_with_tools.invoke(state["messages"])
```

Gemini reads all messages.

It decides

```
Answer directly

or

Call search
```

Finally

```python
return {
    "messages": [response]
}
```

The response gets added back into the conversation.

---

# 6. Tool Node

```python
tool_node = ToolNode([search_tool])
```

Imagine Gemini says

```
Search:
Latest AI news
```

ToolNode automatically does

```
search_tool.invoke(...)
```

and stores the results.

You never write that code yourself.

---

# 7. Build the Graph

```python
graph = StateGraph(MessagesState)
```

Creates an empty graph.

Initially

```
START
```

---

## Add chatbot

```python
graph.add_node("chatbot", chatbot)
```

Now

```
START

↓

Chatbot
```

---

## Add search node

```python
graph.add_node("tools", tool_node)
```

Now

```
Chatbot

↓

Tools
```

exists.

---

## Start Edge

```python
graph.add_edge(START, "chatbot")
```

Whenever someone asks something

```
START

↓

Chatbot
```

---

## Conditional Edge

```python
graph.add_conditional_edges(
    "chatbot",
    tools_condition,
    {
        "tools": "tools",
        END: END,
    },
)
```

This is the "decision point."

```
Chatbot

↓

Need Search?

├── Yes

│

▼

Tools

└── No

↓

END
```

---

## Return from Tools

```python
graph.add_edge("tools", "chatbot")
```

After searching

```
Search

↓

Chatbot
```

Why?

Because Gemini now needs to read the search results and write the final answer.

---

# 8. Compile

```python
app = graph.compile()
```

This turns your graph into something runnable.

Think of it like compiling a game map before you can play it.

---

# 9. User Input

```python
prompt = input("User: ")
```

Gets the user's question.

Example

```
Latest Tesla news
```

---

# 10. Invoke

```python
response = app.invoke(...)
```

This starts the graph.

Internally, it follows this sequence:

```
User

↓

Chatbot

↓

Gemini
```

Gemini has two choices.

### Case 1: No search needed

User

```
What is Python?
```

Flow

```
Gemini

↓

Answer

↓

END
```

### Case 2: Search needed

User

```
Latest AI news
```

Flow

```
Gemini

↓

Tool Call

↓

Tavily

↓

Search Results

↓

Gemini

↓

Answer

↓

END
```

---

# 11. Print

```python
print(response["messages"][-1].content)
```

The state contains every message:

```python
[
    HumanMessage,
    AIMessage(tool call),
    ToolMessage(search results),
    AIMessage(final answer)
]
```

`[-1]` means "the last message," which is the final answer you want to display.

---

## The complete journey

```text
             User types a question
                      │
                      ▼
          Stored in MessagesState
                      │
                      ▼
                 Chatbot node
                      │
                      ▼
                    Gemini
                      │
         ┌────────────┴────────────┐
         │                         │
         ▼                         ▼
  Knows the answer           Needs fresh info
         │                         │
         ▼                         ▼
        END                  Tavily Search
                                   │
                                   ▼
                             Search results
                                   │
                                   ▼
                                 Gemini
                                   │
                                   ▼
                                  END
                                   │
                                   ▼
                         Print final response
```

The key idea is that **LangGraph isn't doing the searching or the AI reasoning itself**. It is coordinating the workflow. The LLM decides *whether* a tool is needed, `ToolNode` executes that tool, the results are added back into the conversation state, and the LLM uses those results to produce the final answer. That's the core pattern behind many modern AI agents.
