# AI Agent Architecture Document

## 1. Core Components
The agent uses a **Planner-Executor** pattern.

* **Component 1: UI (Colab CLI)**
    * A Colab notebook CLI for interaction.

* **Component 2: Agent Brain (Planner)**
    * **Model:** `gemini-2.5-flash`
    * **Function:** The core "reasoning" engine. It takes the user's journal and the tool's analysis to plan a new "micro-goal" and generate feedback.

* **Component 3: Fine-Tuned Tool (Executor)**
    * **Model:** `distilbert-base-uncased` fine-tuned with **LoRA**.
    * **Function:** `analyze_journal_entry()`: Classifies text as "productive" or "unproductive".
    * **Reason for Fine-Tuning:** This is the core requirement. A generic LLM is unreliable for this classification. We fine-tuned a small, fast model to be a 100% reliable specialist tool for the agent's Brain to use.

## 2. Interaction Flow
1.  User enters a journal entry.
2.  The `main()` loop sends the entry to the **Tool** (`analyze_journal_entry()`).
3.  The **Tool** (LoRA model) returns a clean label ("productive" / "unproductive").
4.  The `main()` loop sends the *original entry* AND the *new label* to the **Brain** (`get_coaching_response()`).
5.  The **Brain** (Gemini) reasons, plans, and generates the final two-part response.
6.  The response is printed to the user.