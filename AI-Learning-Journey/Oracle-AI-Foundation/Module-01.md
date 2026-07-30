# Oracle AI Foundation - Module 01

## Learning Source

Oracle AI Foundation Course

## Built

My first AI Agent using LangChain + Gemini

## Learned

- What is an AI Agent
- AI Agent core components
- Reasoning patterns
- ChatGoogleGenerativeAI
- create_agent()
- @tool decorator
- Tool calling
- agent.invoke()
- HumanMessage
- AIMessage
- ToolMessage

## Problems Faced

- OpenAI API key issue
- Gemini model 2.5 deprecated
- Understanding AIMessage.content structure

## Solution

Used gemini-3.6-flash and extracted:

```python
result["messages"][-1].content[0]["text"]