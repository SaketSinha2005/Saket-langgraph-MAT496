# 🧩 Lang-graph Tutorial

- Author name: Saket Kumar Sinha
- Credits: LangChain Community for providing the original GitHub repository.
- Repository link: [Repository_link](https://github.com/langchain-ai/langchain-academy.git)
---

## Module 1, lesson 1: Simple graph
---
### 🚀 What I learnt
- Learned how to define and pass structured state between nodes using TypedDict.
- Learned to create nodes that modify state and implement conditional branching with decision logic.
- Learned to build and visualize a state graph using LangGraph, making workflows modular and easy to understand.
- Learned how to execute the graph dynamically, with state flowing through nodes based on conditions.
---
### 🗂️ Changes I made
- Learned how to modify node functions to create a context-specific workflow (e.g., a weather bot) that appends messages to the state.
- Learned to implement random conditional branching using a decision function to choose between multiple outcomes (sunny or rainy).
- Learned how to build and connect nodes in a graph using StateGraph and add_conditional_edges for dynamic flow.
- Learned how to visualize and execute the graph, observing how state flows and changes through each node.
---

### 💡 Example

```python
def node_1(state):
    print("---Node 1---")
    return {"graph_state": state['graph_state'] + " The weather today is"}

def node_2(state):
    print("---Node 2---")
    return {"graph_state": state['graph_state'] + " sunny and bright!"}

def node_3(state):
    print("---Node 3---")
    return {"graph_state": state['graph_state'] + " rainy and gloomy."}

def decide_weather(state) -> Literal["node_2", "node_3"]:
    if random.random() < 0.5:
        return "node_2"
    return "node_3"

```
---

## Module 1, lesson 2: chain
---

### 🚀 What I learnt
- Learned how to create and manage messages representing different roles (AIMessage and HumanMessage) for use in chat-based models.
- Understood that chat models can process multiple messages as input and generate responses based on the full conversation history.
- Learned how to bind tools to an LLM, allowing the model to execute specific tasks programmatically.
- Explored how to use messages as part of the graph state and integrate MessageState with the graph to enable dynamic, multi-turn conversation flows.
---
### 🗂️ Changes I made
- I learned how messages (AIMessage, HumanMessage) are used to represent conversations and how to modify them to simulate natural dialogues between a user and an AI model.
- I replaced the simple factorial tool with a practical one (calculate_accuracy) — learning how to define functions, bind them to an LLM, and invoke them dynamically through messages.
- I saw how graph.invoke() passes HumanMessage objects into a LangGraph workflow and how different nodes handle logic (e.g., branching, tool calls, message updates).
- I learned to make my AI more contextually aware (changing names, topics, and tone), creating conversations that align with my own projects — like ML, PyTorch, and data analysis.

---
### 💡 Example

```python
from langchain_core.messages import AIMessage, HumanMessage

initial_messages = [
    AIMessage(content="Hey Saket! Working on any new data science projects lately?", name="Model"),
    HumanMessage(content="Yeah, I’ve been learning Python and experimenting with data analysis.", name="Saket")
]

new_message = AIMessage(content="Nice! Are you using any libraries like pandas, NumPy, or matplotlib?", name="Model")

def add_messages(message_list, new_msg):
    message_list.append(new_msg)
    return message_list

updated_messages = add_messages(initial_messages, new_message)

for m in updated_messages:
    m.pretty_print()
```

---

## Module 1, lesson 3: router
---

### 🚀 What I learnt
- Learned how to implement a router in LangGraph to determine how the system should respond to a user.
- The router can either return a direct LLM-generated reply or analyze the model’s output and call an appropriate tool to produce the correct response.
- This approach enables dynamic, context-aware decision-making within the graph.
---
### 🗂️ Changes I made
- Implemented a new tool ```calculate_accuracy(preds: list[int], labels: list[int])``` to compute model accuracy for given predictions and true labels.
- The chat messages now involve me discussing machine learning topics such as model evaluation and data analysis with the model.
- The LangGraph routes messages dynamically — the LLM decides whether to respond directly or call the ```calculate_accuracy tool``` based on the user’s query.
- Bound the accuracy tool to the LLM (```llm_with_tools = llm.bind_tools([calculate_accuracy])```), enabling the model to execute computations programmatically.

---
### 💡 Example

```python
def calculate_accuracy(preds: list[int], labels: list[int]) -> float:
    if len(preds) != len(labels) or not preds:
        raise ValueError("Predictions and labels must have the same non-zero length.")
    correct = sum(p == l for p, l in zip(preds, labels))
    return correct / len(labels)
```
---

## Module 1, lesson 4: Agent
---

### 🚀 What I learnt
- Implemented a LangGraph pipeline equipped with multiple string manipulation tools integrated with an LLM.
- The graph interprets the LLM’s output and dynamically selects the appropriate tool based on the user’s request.
- This setup ensures accurate, context-aware responses by combining the LLM’s reasoning with reliable, deterministic tool execution.
---
### 🗂️ Changes I made
- Implemented three tools for numeric data processing:
    - `normalize_numbers()` – Normalizes a list of numbers between 0 and 1.  
    - `calculate_mean()` – Computes the mean (average) of a numeric list.  
    - `find_max_value()` – Identifies the maximum number in a list.
- Created a `data_assistant` node to manage user interactions via an LLM.  
- Integrated a `ToolNode` for executing the appropriate data tools based on the LLM’s reasoning.  
- Built and compiled the `data_react_graph` to enable dynamic and modular data processing workflows.

---
### 💡 Example

```python
def normalize_numbers(nums: list[float]) -> list[float]:
    if not nums:
        return []
    min_val, max_val = min(nums), max(nums)
    if min_val == max_val:
        return [0.0 for _ in nums]
    return [(n - min_val) / (max_val - min_val) for n in nums]


def calculate_mean(nums: list[float]) -> float:
    if not nums:
        return 0.0
    return sum(nums) / len(nums)


def find_max_value(nums: list[float]) -> float:
    if not nums:
        raise ValueError("List cannot be empty.")
    return max(nums)
```
---

## Module 1, lesson 5: Agent with Memory
---

### 🚀 What I learnt
- Explored ReAct-style architectures in LangGraph for integrating reasoning and tool use.
- Learned how to bind multiple tools to an LLM and dynamically route user inputs based on the model’s output and tool results.
- Implemented memory management to retain past interactions, enabling multi-step reasoning and maintaining conversational context across turns.
---
### 🗂️ Changes I made
- Added numeric computation tools: `square_number`, `cube_number`, and `is_even`.
- Created a new LLM node function named `math_assistant` for handling numeric queries.
- Updated the system message to describe number-based operations.
- Compiled the graph as `math_graph_memory` with memory persistence enabled.
- Configured a thread (`math_thread_1`) to maintain context across multiple interactions.
- Modified interactions to perform sequential numeric tasks such as squaring, cubing, and checking parity.

---
### 💡 Example

```python
def square_number(n: int) -> int:
    """Return the square of a number."""
    return n * n

def cube_number(n: int) -> int:
    """Return the cube of a number."""
    return n ** 3

def is_even(n: int) -> bool:
    """Check if the number is even."""
    return n % 2 == 0

tools = [square_number, cube_number, is_even]

```
---

## Module 2, lesson 1: State Schema
---

### 🚀 What I learnt
- Learned how to create and use custom state classes in LangGraph, including TypedDictState, dataclass-based states, and Pydantic models.
- Understood how these state classes integrate with StateGraph, enabling nodes to exchange and process strongly typed data.
- Gained insight into how typed states enhance clarity and reliability, ensuring each node handles well-defined and validated information.
---
### 🗂️ Changes I made
- Replaced the `EducationState` class with a new `ProgrammingState` model using **Pydantic** for validation.  
- Updated fields from `student_name` and `board` to **`developer_name`** and **`language`**.  
- Modified the validator to accept only `"Python"`, `"C++"`, and `"JavaScript"` as valid options.  
- Added separate nodes (`node_2`, `node_3`, `node_4`) for each programming language path.  
- Renamed the routing function to **`decide_language`** to handle branching logic based on the selected language.  
- Updated printed outputs to reflect **programming specialization** instead of education boards.  
- Standardized the workflow structure and variable naming for better clarity and consistency. 

---
### 💡 Example

```python
def node_1(state: ProgrammingState):
    print(f"Analyzing developer: {state.developer_name}, Language chosen: {state.language}")
    return None

def node_2(state: ProgrammingState):
    print(f"{state.developer_name} specializes in Python — ideal for data science and AI projects.")
    return None

def node_3(state: ProgrammingState):
    print(f"{state.developer_name} specializes in C++ — great for high-performance and system-level applications.")
    return None

def node_4(state: ProgrammingState):
    print(f"{state.developer_name} specializes in JavaScript — perfect for web and front-end development.")
    return None

def decide_language(state: ProgrammingState):
    if state.language == "Python":
        return "node_2"
    elif state.language == "C++":
        return "node_3"
    return "node_4"

builder = StateGraph(ProgrammingState)

builder.add_node("node_1", node_1)
builder.add_node("node_2", node_2)
builder.add_node("node_3", node_3)
builder.add_node("node_4", node_4)

builder.add_edge(START, "node_1")
builder.add_conditional_edges("node_1", decide_language)
builder.add_edge("node_2", END)
builder.add_edge("node_3", END)
builder.add_edge("node_4", END)

```
---

## Module 2, lesson 2: State Reducers
---

### 🚀 What I learnt
- Learned how **branching can cause conflicts** when multiple nodes try to modify the same state simultaneously.  
- Explored the use of **reducers** to safely manage and merge state updates.  
- Implemented **custom reducers** for greater control over state handling.  
- Gained hands-on experience with **advanced message operations**, including:  
  - Adding new messages  
  - Overwriting messages using their IDs  
  - Deleting messages  
- Applied **message reducers** to perform these operations safely within dynamic conversation flows.  

---
### 🗂️ Changes I made
- Created a new example demonstrating **state management using reducers** in LangGraph.  
- Implemented **safe branching logic** to prevent state overwrite issues when multiple nodes update simultaneously.  
- Added **custom reducer functions** to handle state merging with more precision and control.  
- Introduced **advanced message operations**, such as adding, overwriting, and removing messages using unique IDs.  
- Utilized **`message_reducer`** to manage these message operations consistently and safely within the graph.  
- Enhanced overall **conversation flow reliability** by ensuring controlled state transitions and error-free updates.  

---
### 💡 Example

```python
class TaskProgress(TypedDict):
    progress: Annotated[int, combine_progress]

def task_alpha(state):
    print("---Task Alpha Started---")
    return {"progress": 10}

def task_beta(state):
    print("---Task Beta Started---")
    return {"progress": 15}

builder = StateGraph(TaskProgress)
builder.add_node("task_alpha", task_alpha)
builder.add_node("task_beta", task_beta)

builder.add_edge(START, "task_alpha")
builder.add_edge(START, "task_beta")

builder.add_edge("task_alpha", END)
builder.add_edge("task_beta", END)

graph = builder.compile()

mermaid_code = graph.get_graph().draw_mermaid()
display(Markdown(f"```mermaid\n{mermaid_code}\n```"))

result = graph.invoke({"progress": 0})
print("\nFinal Combined Progress:", result)

```
---

## Module 2, lesson 3: Multiple Schemas
---

### 🚀 What I learnt
- Learned the distinction between **private state** and **overall state** within a LangGraph workflow.  
- Understood that **private state** handles intermediate or temporary computations, while **overall state** stores the complete data across the graph.  
- Implemented **explicit input and output schemas** to clearly define the flow of data between nodes.  
- Discovered how separating **states** and **schemas** enhances readability, modularity, and type safety in complex graph designs.  
- Practiced building multi-stage graphs where each node focuses on a specific part of the overall logic.  
- Improved understanding of how structured state management supports cleaner and more maintainable LangGraph pipelines.  

---
### 🗂️ Changes I made
- Transformed the example from a **laptop recommendation system** to a **travel planning assistant**.  
- Replaced `recommendation` and `specs` fields with **`destination`** and **`itinerary`** to match the new context.  
- Updated node names from `analyze_budget` and `final_recommendation` to **`analyze_budget`** and **`finalize_trip`**.  
- Added **conditional logic** inside `analyze_budget` to generate dynamic travel plans based on budget ranges.  
- Implemented **explicit input and output schemas** (`InputState`, `OutputState`, `OverallState`) for better structure.  
- Enhanced printed outputs and flow visualization to reflect the **trip planning process** instead of product recommendations.  

---
### 💡 Example

```python
class GameState(TypedDict):
    score: int

class BonusState(TypedDict):
    bonus_points: int

def earn_points(state: GameState) -> BonusState:
    print("---Earn Points---")
    return {"bonus_points": state['score'] + 10}

def update_score(state: BonusState) -> GameState:
    print("---Update Score---")
    return {"score": state['bonus_points'] + 5}

builder = StateGraph(GameState)
builder.add_node("earn_points", earn_points)
builder.add_node("update_score", update_score)

builder.add_edge(START, "earn_points")
builder.add_edge("earn_points", "update_score")
builder.add_edge("update_score", END)

graph = builder.compile()
mermaid_code = graph.get_graph().draw_mermaid()
display(Markdown(f"```mermaid\n{mermaid_code}\n```"))

```
---

## Module 2, lesson 4: Trim Filter
---

### 🚀 What I learnt
- Learned how to represent **messages as state objects** within a LangGraph workflow.  
- Gained a clearer understanding of how **`message_reducer`** ensures safe and consistent message updates during multi-turn conversations.  
- Explored advanced message-handling techniques such as:  
  - **Filtering messages** to send only relevant context to the model.  
  - **Using `trim_messages()`** to control token usage and maintain efficiency.  
- Understood how these methods help in **optimizing LLM interactions**, maintaining crucial context, and **reducing redundant token consumption**.

---
### 🗂️ Changes I made
- Added a **LangGraph workflow** using `StateGraph` to manage the conversation state.  
- Defined a **node function `chat_model_node()`** that processes conversation messages and interacts with the language model.  
- Integrated **message trimming** with `trim_messages()` to limit token usage and include only recent, relevant messages.  
- Used a **token counter model (`gpt-4o`)** to calculate and manage token length accurately during trimming.  
- Implemented a **visual graph structure** to represent the message flow from start to end nodes using Mermaid diagrams.  
- Printed the **messages passed to the model** to clearly show how state and message reduction happen before generating a response.  
- Displayed the **final AI response** after message processing, demonstrating end-to-end conversation handling with LangGraph.
---
### 💡 Example

```python
def chat_model_node(state: MessagesState):
    messages = trim_messages(
        state["messages"],
        max_tokens=100,
        strategy="last",
        token_counter=token_counter,
        allow_partial=False,
    )

    print(f"Messages passed to model ({len(messages)}):")
    for m in messages:
        print(f"  - {m.type}: {m.content[:50]}")

    response = llm.invoke(messages)
    return {"messages": [response]}

builder = StateGraph(MessagesState)
builder.add_node("chat_model", chat_model_node)
builder.add_edge(START, "chat_model")
builder.add_edge("chat_model", END)
graph = builder.compile()

display(Image(graph.get_graph().draw_mermaid_png()))

messages = [
    AIMessage("Hey! Are you currently learning Machine Learning?"),
    HumanMessage("Yes, I just started a few weeks ago."),
    AIMessage("That’s awesome! How are you organizing your study schedule?"),
    HumanMessage("I study theory in the morning and practice coding in the evening."),
    AIMessage("Great approach! Consistency really matters in ML."),
    HumanMessage("I’m struggling a bit with understanding backpropagation. Any advice?"),
    AIMessage("Try visualizing the computation graph — it helps a lot!"),
    HumanMessage("Got it! Should I master linear algebra first or jump into deep learning?"),
]

result = graph.invoke({"messages": messages})

```
---

## Module 2, lesson 5: Chatbot Summarization
---

### 🚀 What I learnt
- Utilized **messages as the graph state** to enable dynamic and stateful conversations.  
- Implemented **automatic conversation summarization** to maintain context efficiently.  
- Managed **independent memory across threads** for handling multiple parallel sessions.  
- Applied **message operations** such as trimming and deleting older messages to optimize context.  
- Designed **conditional graph flows** to intelligently decide whether to summarize or end a conversation.  
- Understood **state management best practices** to support multi-step reasoning in conversational workflows.


---
### 🗂️ Changes I made
- Added a **LangGraph workflow** with two main nodes:
  - `conversation` → generates model responses.
  - `summarize_conversation` → creates or extends a conversation summary.
- Implemented a **conditional branching function (`should_continue`)** that triggers summarization once the message count exceeds six.
- Added **context handling** by prepending a summary as a `SystemMessage` when available.
- Introduced **message cleanup** using `RemoveMessage` to prevent context overflow.
- Integrated **LangGraph’s MemorySaver** as a checkpoint manager for maintaining graph state across runs.
- Visualized the entire **graph structure** using a Mermaid diagram for clarity.
---
### 💡 Example

```python
def call_model(state: MessagesState):
    summary = state.get("summary", "")

    if summary:
        system_message = f"Summary of conversation so far: {summary}"
        messages = [SystemMessage(content=system_message)] + state["messages"]
    else:
        messages = state["messages"]

    response = model.invoke(messages)
    return {"messages": [response]}

def summarize_conversation(state: MessagesState):
    summary = state.get("summary", "")

    if summary:
        summary_prompt = (
            f"Current summary: {summary}\n\n"
            "Extend the summary based on the new messages above:"
        )
    else:
        summary_prompt = "Create a summary of the conversation above:"

    messages = state["messages"] + [HumanMessage(content=summary_prompt)]
    response = model.invoke(messages)

    delete_messages = [RemoveMessage(id=m.id) for m in state["messages"][:-2]]

    return {"summary": response.content, "messages": delete_messages}

def should_continue(state: MessagesState) -> Literal["summarize_conversation", "__end__"]:
    messages = state["messages"]
    return "summarize_conversation" if len(messages) > 6 else "__end__"

workflow = StateGraph(MessagesState)
workflow.add_node("conversation", call_model)
workflow.add_node("summarize_conversation", summarize_conversation)

workflow.add_edge(START, "conversation")
workflow.add_conditional_edges(
    "conversation",
    should_continue,
    {
        "summarize_conversation": "summarize_conversation",
        "__end__": END
    }
)

```
---

## Module 2, lesson 6: Chatbot External Memory
---

### 🚀 What I learnt
- Ensured **thread-safe state management** across multiple conversation threads.  
- Designed **context-aware decision logic** for handling **dynamic graph flows**.  
- Implemented **advanced message processing**, including **formatting**, **filtering**, and **enrichment** before sending messages to the **LLM or integrated tools**.
---
### 🗂️ Changes I made
- Defines a custom `MovieState` class (inheriting from `MessagesState`) to maintain conversation messages and a running summary across turns.
- - `recommend_movies()` → Uses OpenAI’s model to suggest movies based on the current conversation state.  
  - `summarize_conversation()` → Periodically summarizes the dialogue to keep context compact and relevant.
- Implements `should_continue()` to determine when to trigger summarization (after more than 5 messages) or end the graph flow.
- Uses **LangGraph** to define nodes and edges (`StateGraph`) — connecting `recommend_movies` and `summarize_conversation` — creating a dynamic conversation workflow.
- Integrates `SqliteSaver` to store and restore conversation states (`movies.sqlite`), ensuring thread-safe, resumable dialogue sessions.
---
### 💡 Example

```python
class MovieState(MessagesState):
    messages: list[AnyMessage]
    summary: Annotated[str, "summary of the conversation"] = ""

def recommend_movies(state: MovieState):
    summary = state.get("summary", "")
    
    if summary:
        system_msg = f"Summary of conversation so far: {summary}"
        messages = [SystemMessage(content=system_msg)] + state["messages"]
    else:
        messages = state["messages"]
    
    response = model.invoke(messages)
    return {"messages": [response]}

def summarize_conversation(state: MovieState):
    summary = state.get("summary", "")
    
    if summary:
        prompt = (
            f"Existing summary: {summary}\n"
            "Please extend the summary based on the latest conversation."
        )
    else:
        prompt = "Create a concise summary of the conversation above."
    
    messages = state["messages"] + [HumanMessage(content=prompt)]
    response = model.invoke(messages)
    
    delete_messages = [RemoveMessage(id=m.id) for m in state["messages"][:-2]]
    
    return {"summary": response.content, "messages": delete_messages}

def should_continue(state: MovieState):
    if len(state["messages"]) > 5:
        return "summarize_conversation"
    return END

```
---

## Module 3, lesson 1: Streaming Interruption
---

### 🚀 What I learnt
- **Explored LangGraph Dev** — Gained an understanding of its **purpose in building, monitoring, and visualizing conversational workflows**.  
- **Understood Real-Time Interaction Components** — Learned how **threads, runs, and streaming** work together to enable **live tracking of conversations**.  
- **Studied Event-Based Message Handling** — Discovered how **event-driven architecture** supports the creation of **dynamic and stateful AI behaviors**.
---
### 🗂️ Changes I made
- **Integrated LangGraph Dev** — Used to **monitor and visualize** the workflow execution in real time.  
- **Enabled Live Streaming** — Allows observation of **real-time message updates** during conversation flows.  
- **Implemented Event-Driven Tracking** — Provides **detailed analysis of node behavior** and transitions throughout the conversation.  
- **Added Custom Example** — Included a **self-developed example** to demonstrate and test the workflow’s dynamic interaction and logic handling.
---
### 💡 Example

```python
node_to_stream = 'conversation'
config = {"configurable": {"thread_id": "4"}}
input_message = HumanMessage(content="What is stablediffusion model?")
async for event in graph.astream_events({"messages": [input_message]}, config, version="v2"):
    # Get chat model tokens from a particular node 
    if event["event"] == "on_chat_model_stream" and event['metadata'].get('langgraph_node','') == node_to_stream:
        print(event["data"])

config = {"configurable": {"thread_id": "5"}}
input_message = HumanMessage(content="What is stablediffusion model?")

node_to_stream = "assistant" 

async for event in graph.astream_events({"messages": [input_message]}, config, version="v2"):
    if event["event"] == "on_chat_model_stream" and event['metadata'].get('langgraph_node', '') == node_to_stream:
        data = event["data"]
        print(data["chunk"].content, end="|")

```
---

## Module 3, lesson 2: Breakpoints
---

### 🚀 What I learnt
- Learned how to use breakpoints in LangGraph to pause execution before specific nodes.
- Understood how streaming interruptions allow for human approval or conditional continuation.
- Explored real-time event tracking using the LangGraph SDK’s streaming API.
- Learned how to monitor, inspect, and dynamically resume workflow executions.
- Understood how breakpoints improve debugging and enable controlled workflow execution.

---
### 🗂️ Changes I made
- Replaced math tools with new string-processing tools:
  - `concat_strings`, `reverse_string`, `uppercase_string`, `count_characters`
- Updated the system prompt to define the agent as a text-processing assistant.
- Modified the user input examples to use string manipulation tasks.
- Updated the remote (cloud) execution example to match the new tool functions.
- Ensured all new tools include proper docstrings for LangChain compatibility.
---
### 💡 Example

```python
def concat_strings(a: str, b: str) -> str:
    """Concatenate two strings and return the result."""
    return a + b

def reverse_string(s: str) -> str:
    """Reverse a string and return it."""
    return s[::-1]

def uppercase_string(s: str) -> str:
    """Convert a string to uppercase."""
    return s.upper()

def count_characters(s: str) -> int:
    """Return the number of characters in a string."""
    return len(s)

tools = [concat_strings, reverse_string, uppercase_string, count_characters]


llm = ChatOpenAI(model="gpt-4o")
llm_with_tools = llm.bind_tools(tools)

sys_msg = SystemMessage(content="You are a text-processing assistant. Use tools when needed to manipulate strings.")

def assistant(state: MessagesState):
    return {"messages": [llm_with_tools.invoke([sys_msg] + state["messages"])]}


builder = StateGraph(MessagesState)
builder.add_node("assistant", assistant)
builder.add_node("tools", ToolNode(tools))

builder.add_edge(START, "assistant")
builder.add_conditional_edges("assistant", tools_condition)
builder.add_edge("tools", "assistant")

memory = MemorySaver()
graph = builder.compile(interrupt_before=["tools"], checkpointer=memory)

display(Image(graph.get_graph(xray=True).draw_mermaid_png()))


initial_input = {"messages": HumanMessage(content="Please concatenate 'Hello' and 'Universe'")}
thread = {"configurable": {"thread_id": "text_1"}}

```
---

## Module 3, lesson 3: Streaming Intrruption
---

### 🚀 What I learnt
- Learned how to update state after interruptions using human feedback.
- Understood human-in-the-loop corrections for adaptive AI workflows.
- Created a `human_feedback` node to allow dynamic user-driven updates.
- Used `interrupt_before` and `update_state()` to modify the state mid-execution.
- Learned how checkpointers support resuming execution from paused states.
- Observed increased interactivity and transparency in the AI workflow.

---
### 🗂️ Changes I made
- Introduced a new `WorkoutState` structure with fields for `routine`, `day`, and `log`.
- Added a `human_feedback` node to allow user-driven state updates during execution.
- Implemented an `add_workout_entry` node that automatically logs a workout and updates the day.
- Updated the `assistant` node to summarize the current workout state and latest log entry.
- Replaced example inputs and messages to match the new workout-tracking theme.
- Updated the system message to define the assistant as a workout routine helper.
---
### 💡 Example

```python
class WorkoutState(TypedDict):
    routine: dict
    day: str
    log: list

def human_feedback(state: WorkoutState):
    pass  # User will update routine or provide feedback during execution

# Replaces player_move()
def add_workout_entry(state: WorkoutState):
    """Automatically adds a workout entry based on the current day."""
    entry = f"{state['day']}: 20 push-ups, 30 squats"
    state["log"].append(entry)

    # Rotate workout day
    state["day"] = "Tuesday" if state["day"] == "Monday" else "Monday"

    return {"routine": state["routine"], "day": state["day"], "log": state["log"]}

# Replaces assistant()
def assistant(state: WorkoutState):
    msg = (
        f"Today is {state['day']}. "
        f"Last logged workout: {state['log'][-1] if state['log'] else 'No workouts logged yet.'}"
    )
    return {"messages": [msg]}

```
---     
## Module 3, lesson 4: Dynamic Breakpoints
---

### 🚀 What I learnt
- Learned how to integrate multiple human feedback loops within a single graph for iterative refinement.
- Understood how to manage interruptions across different nodes using checkpoint-based recovery.
- Explored how to synchronize live updates between human inputs and automated decisions in LangGraph.
- Learned to combine event streaming, human feedback, and dynamic state updates for real-time corrections.
- Understood how to build resilient, adaptive, and transparent AI workflows with continuous human-in-the-loop control.

---
### 🗂️ Changes I made
- Replaced the original example with a document-processing workflow.
- Updated the state field from `input` to a more meaningful `text`.
- Renamed the nodes to `validate_document`, `clean_document`, and `format_document`.
- Modified the interruption logic to trigger when the document exceeds a certain length.
- Updated example inputs and messages to reflect the new document-processing theme.
---
### 💡 Example

```python
class State(TypedDict):
    text: str

def validate_document(state: State) -> State:
    print("---Validating Document---")
    return state

def clean_document(state: State) -> State:
    # Interrupt if document length exceeds 50 characters
    if len(state['text']) > 50:
        raise NodeInterrupt(f"Document too long for auto-cleaning: {state['text']}")
    
    print("---Cleaning Document---")
    return state

def format_document(state: State) -> State:
    print("---Formatting Document---")
    return state

builder = StateGraph(State)
builder.add_node("validate_document", validate_document)
builder.add_node("clean_document", clean_document)
builder.add_node("format_document", format_document)
builder.add_edge(START, "validate_document")
builder.add_edge("validate_document", "clean_document")
builder.add_edge("clean_document", "format_document")
builder.add_edge("format_document", END)

```
---

## Module 3, lesson 5: Time travel
---

### 🚀 What I learnt
- Implemented checkpoint replaying to resume graph executions from saved states.
- Added thread forking to dynamically create and test alternative workflow paths.
- Integrated time tracking and execution history inspection through LangGraph Studio.
- Demonstrated replay and fork functionalities using the SDK’s event streaming.
- Enabled experimental workflow branching for analysis and exploration.

---
### 🗂️ Changes I made
- Replaced the original example with a document-processing workflow.
- Updated the state field from `input` to a more meaningful `text`.
- Renamed the nodes to `validate_document`, `clean_document`, and `format_document`.
- Modified the interruption logic to trigger when the document exceeds a certain length.
- Updated example inputs and messages to reflect the new document-processing theme.
---
### 💡 Example

```python
initial_input = {"messages": HumanMessage(content="Multiply 2 and 3")}
thread = await client.threads.create()
async for chunk in client.runs.stream(
    thread["thread_id"],
    assistant_id="agent",
    input=initial_input,
    stream_mode="updates",
):
    if chunk.data:
        assisant_node = chunk.data.get('assistant', {}).get('messages', [])
        tool_node = chunk.data.get('tools', {}).get('messages', [])
        if assisant_node:
            print("-" * 20+"Assistant Node"+"-" * 20)
            print(assisant_node[-1])
        elif tool_node:
            print("-" * 20+"Tools Node"+"-" * 20)
            print(tool_node[-1])
```
---     

## Module 4, lesson 1: Parallelization
---

### 🚀 What I learnt
- Learned the concept of fan-out and fan-in patterns in LangGraph for parallel and convergent execution flows.
- Understood how multiple retrieval nodes (fan-out) can run simultaneously to gather diverse context.
- Learned to merge outputs from parallel branches using reducers (fan-in) to enable unified reasoning.
- Explored how to combine tool-based retrieval with LLM-based synthesis for improved factual accuracy.
- Understood the importance of defining state schemas that support aggregated context from multiple nodes.
- Learned to build complete retrieval-augmented generation (RAG) pipelines using LangGraph.


---
### 🗂️ Changes I made
- Created a restaurant recommendation workflow with nodes for fetching preferences, generating cuisine-based and popular-spot suggestions, merging results, and ranking restaurants.
- Added a reducer-based state merging mechanism for combining node outputs.
- Implemented a research aggregation workflow that collects academic and news sources, merges them, and synthesizes a final report.
- Introduced mock academic and news search functions to simulate multi-source retrieval.
- Added a synthesis step that generates a summarized answer based on aggregated context.
---
### 💡 Example

```python
class State(TypedDict):
    query: str
    result: str
    sources: Annotated[list, operator.add]

def search_academic_articles(state):
    # Replace external loaders with mock data for clarity
    docs = [
        "<Paper title='AI in Healthcare'> Insights about ML adoption...</Paper>",
        "<Paper title='Neural Trends 2025'> Market predictions...</Paper>"
    ]
    return {"sources": ["\n\n---\n\n".join(docs)]}

def search_news_sources(state):
    docs = [
        "<News href='https://example.com/tech'> Rising interest in AI solutions...</News>",
        "<News href='https://example.com/market'> Market analysts predict growth...</News>"
    ]
    return {"sources": ["\n\n---\n\n".join(docs)]}

def synthesize_report(state):
    query = state["query"]
    context = state["sources"]

    # Mock LLM call
    synthesized = f"Summary for '{query}': Based on collected academic and news sources, the field is showing rapid growth."
    
    return {"result": synthesized}
```
---     
## Module 4, lesson 2: Sub-Graph
---

### 🚀 What I learnt
- Learned how to design modular multi-agent workflows using subgraphs.
- Understood how agents communicate through shared or overlapping state keys.
- Observed parallel subgraph execution with reducers used to merge outputs.

---
### 🗂️ Changes I made
- Created a product-review rating analysis workflow that evaluates reviews and generates a rating summary.
- Built a flag-detection workflow that identifies reviews requiring follow-up and produces a flag summary.
- Designed a combined entry graph that processes raw reviews, cleans them, and routes them into parallel analysis pipelines.
- Added reducers to merge processed log entries from multiple workflows into a unified state.
- Implemented modular subgraphs for rating analysis and flag analysis, then integrated them into a larger orchestrated workflow.
---
### 💡 Example

```python
class EntryGraphState(TypedDict):
    raw_reviews: List[ReviewEntry]
    cleaned_reviews: List[ReviewEntry]
    rating_summary: str
    flag_summary: str
    processed_entries: Annotated[List[str], add]

def clean_reviews(state):
    raw = state["raw_reviews"]
    cleaned = raw  # placeholder for cleaning logic
    return {"cleaned_reviews": cleaned}

entry_builder = StateGraph(EntryGraphState)
entry_builder.add_node("clean_reviews", clean_reviews)
entry_builder.add_node("rating_analysis", ra_builder.compile())
entry_builder.add_node("flag_analysis", fs_builder.compile())

entry_builder.add_edge(START, "clean_reviews")
entry_builder.add_edge("clean_reviews", "rating_analysis")
entry_builder.add_edge("clean_reviews", "flag_analysis")
entry_builder.add_edge("rating_analysis", END)
entry_builder.add_edge("flag_analysis", END)

```
--- 
## Module 4, lesson 3: Map Reduce
---

### 🚀 What I learnt
- Learned how to build multi-turn conversational workflows using LangGraph.
- Understood how conversation state persists and maintains memory across interactions.
- Learned how to route user messages to different nodes through intent classification.
- Explored how feedback loops enable refinement or correction of earlier responses.
- Understood how guardrails help prevent incorrect or hallucinated outputs.
- Observed how conversation state evolves step-by-step during graph execution.

---
### 🗂️ Changes I made
- Generated multiple customer personas for a product using an LLM.
- Created a fan-out mechanism to produce multiple product pitches in parallel.
- Implemented reducer-based merging of all generated pitches into a single list.
- Added a selection step that evaluates all pitches and chooses the most persuasive one.
- Built a complete multi-step, multi-agent workflow for automated product pitch generation.
---
### 💡 Example

```python
def generate_personas(state: ProductState):
    prompt = persona_prompt.format(product=state["product"])
    result = model.with_structured_output(Personas).invoke(prompt)
    return {"personas": result.personas}


from langgraph.types import Send

def fan_out_to_pitch_writers(state: ProductState):
    return [
        Send("write_pitch", {"persona": p, "product": state["product"]})
        for p in state["personas"]
    ]


class PitchState(TypedDict):
    persona: str
    product: str

class Pitch(BaseModel):
    pitch: str

def write_pitch(state: PitchState):
    prompt = pitch_prompt.format(product=state["product"], persona=state["persona"])
    result = model.with_structured_output(Pitch).invoke(prompt)
    return {"pitches": [result.pitch]}


def pick_best_pitch(state: ProductState):
    combined = "\n\n".join(state["pitches"])
    prompt = select_best_prompt.format(product=state["product"], pitches=combined)
    result = model.with_structured_output(WinningPitch).invoke(prompt)
    return {"best_pitch": state["pitches"][result.id]}


```
--- 

## Module 4, lesson 4: Research Assistant 
---

### 🚀 What I learnt
- Learned how map-reduce patterns break large research tasks into smaller components and then combine their results.
- Understood how to create multiple specialized agents that work in parallel on different subtopics.
- Explored how to maintain shared state so each agent’s contribution supports a unified research objective.
- Learned to use subgraphs to run repeated conversational workflows such as interview loops.
- Applied reduction logic to merge multiple analyst outputs into a cohesive summary or conclusion.
- Observed how LangGraph enables a coordinated, multi-step research pipeline instead of a single one-shot prompt.

---
### 🗂️ Changes I made
- Built a travel planning workflow that generates expert recommendations for a destination.
- Created a planning step that produces activity suggestions from multiple expert perspectives.
- Added an itinerary summarization step that consolidates all expert-generated plans.
- Implemented a Q&A subgraph that asks multiple destination-related questions and generates answers in sequence.
- Added conditional looping in the Q&A process to continue until all questions are answered.
- Combined all components into a complete end-to-end travel planning pipeline using LangGraph.
---
### 💡 Example

```python
def generate_experts(state: TravelState):
    return {"experts": ["Local Guide", "Food Critic", "Cultural Historian"]}

def create_travel_plans(state: TravelState):
    dest = state["destination"]
    plans = [f"{expert} recommends activities in {dest}" for expert in state["experts"]]
    return {"plans": plans}

def summarize_itinerary(state: TravelState):
    return {"summary": " | ".join(state["plans"])}



def qa_start(state: TravelState):
    return {
        "qa_questions": [
            "What makes this place special?",
            "What should travelers be careful about?",
            "What local experiences are a must-try?"
        ],
        "qa_answers": []
    }

def qa_next(state: TravelState):
    if len(state["qa_questions"]) == 0:
        return state
    q = state["qa_questions"][0]
    a = f"Response for question: {q}"
    return {
        "qa_answers": state["qa_answers"] + [a],
        "qa_questions": state["qa_questions"][1:]
    }

def qa_summarize(state: TravelState):
    answers = " | ".join(state["qa_answers"])
    updated = state["summary"] + " || Q&A Insights: " + answers
    return {"summary": updated}

```
--- 