# Study 1: Initial Experience

Users directly proceeded to testing, engaging with the system by asking their desired questions immediately.

# Study 2: Performance Comparison (Model C1 vs. C0)
* Latency
  * C1 (Reasoning): High
  * C0 (Normal): Low
* Speed
  * C1: Very slow
  * C0: Very fast
* Response Quality
  * C1: Not clear, inaccurate, difficult to understand
  * C0: Clear, accurate, acceptable, easy to understand
* Effectiveness
  * C1: Unusable (See Conclusion)
  * C0: Not highly effective (Limited answer capability)

# Study 3: Usability and Interface
* **Ease of Use**: Acceptable.
* **Information/Response Quality**: Still requires improvement.
* **User Interface (UI)**: The chatbot box/chat response area is too narrow, making it difficult to read. It should be expandable. 

**Conclusion**
1. The Reasoning Model (C1) is considered unusable due to its high latency, slow speed, and poor response quality (unclear and inaccurate answers).
2. While the Normal Model (C0) provides quick responses and understandable output, its overall effectiveness is limited because it fails to answer a significant number of user questions.


***


# Extracted Task

1. Improve the reasoning model
   - System messages
   - Changing the LLM model to a bigger one or FP16
2. Expanding the size of RAG
3. The chatbox interface is too small
    - IDEA 1: Resizeable chatbox
    - IDEA 2: Maximizeable chatbox
    - IDEA 3: Side-by-side chatbox
4. Having a button to pause the response generation
5. Having the ability to edit the history of the user query