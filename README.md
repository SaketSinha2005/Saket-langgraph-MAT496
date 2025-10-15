# 🧩 Lang-graph Tutorial
---

- Author name: Saket Kumar Sinha
- Credits: LangChain Community for providing the original GitHub repository.
- Repository link: [Repository_link](https://github.com/langchain-ai/langchain-academy.git)
---

## Module 1, lesson 1: Simple graph
---
### 🚀 What I learnt
---
- Learned how to define and pass structured state between nodes using TypedDict.
- Learned to create nodes that modify state and implement conditional branching with decision logic.
- Learned to build and visualize a state graph using LangGraph, making workflows modular and easy to understand.
- Learned how to execute the graph dynamically, with state flowing through nodes based on conditions.
---
### 🗂️ Changes I made
---
- Learned how to modify node functions to create a context-specific workflow (e.g., a weather bot) that appends messages to the state.
- Learned to implement random conditional branching using a decision function to choose between multiple outcomes (sunny or rainy).
- Learned how to build and connect nodes in a graph using StateGraph and add_conditional_edges for dynamic flow.
- Learned how to visualize and execute the graph, observing how state flows and changes through each node.
---

### 💡 Example
---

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
