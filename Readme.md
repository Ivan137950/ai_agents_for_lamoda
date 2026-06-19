# TASK

1. **Parser for the public Lamoda Seller Academy**  
   https://academy.lamoda.ru/  
   Save articles in markdown format (text only).

2. **Implement a retriever (sparse + dense) on top of the collected articles.**  
   All implementation should be within the notebook, without external vector databases or services — the index lives in Python memory.

3. **Build a ReAct agent loop** that uses your retrieval as a `search_knowledge_base(query)` tool.  
   Use the provider's pure SDK (no frameworks like LangGraph / Google ADK).  
   LLM of your choice — you can use free credits from: OpenRouter, Google AI Studio, GigaChat, YandexGPT.  
   Alternatively, use local models (run via llama.cpp or other engines).

4. **The final solution should include brief justifications:**  
   - Parsing logic  
   - Retriever architecture (choice of embedding model, method for mixing sparse and dense)  
   - Agent design  
   - Plans for improving the solution  

   For us, the rationale behind decisions is more important than perfect metrics.