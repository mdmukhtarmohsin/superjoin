## Technical Design Document: Semantic Spreadsheet Search

### 1. Executive Summary

This document outlines the design and architecture of the Semantic Spreadsheet Search engine. The project's goal is to bridge the gap between how users think about their data (semantically) and how traditional spreadsheets operate (structurally). The system ingests a Google Sheet, builds a context-aware knowledge base, and allows users to query it using natural language.

The core of the solution is a **dual-model AI architecture**. A powerful Large Language Model (LLM), **GPT-4o-mini**, acts as a "Business Analyst" to interpret the meaning of spreadsheet cells. A fast, private, local embedding model, **`all-MiniLM-L6-v2`**, then converts this understanding into a searchable vector index. This hybrid approach provides deep semantic understanding while ensuring query performance and data privacy for the core content.

### 2. Approach to Semantic Understanding

The fundamental challenge is to teach the machine what a spreadsheet *means*, not just what it contains. A cell with the formula `=B5/B6` is meaningless without context. Our system builds this understanding through a two-step semantic enrichment process:

**Step 1: Contextual Analysis with a Reasoning Model (GPT-4o-mini)**
For each cell containing a formula or significant text, we leverage the advanced reasoning capabilities of a powerful LLM. We generate a detailed prompt that provides the LLM with all available context: the sheet name, cell location, raw value, and the underlying formula. The prompt explicitly asks the model to act as a business analyst and generate a concise (5-10 word) description of the cell's *business concept*.

*   **Example:**
    *   **Input Context:** Sheet: 'Financial Ratios', Cell: B3, Formula: `='P&L Statement'!B7/'P&L Statement'!B5`
    *   **LLM-Generated Description:** `"Gross Profit Margin calculation based on P&L data."`

This generated description is far more semantically valuable than the raw formula or value. It transforms cryptic syntax into a high-level business concept.

**Step 2: Semantic Indexing with a Local Embedding Model**
The human-readable descriptions from Step 1 are then converted into high-dimensional vectors using the `all-MiniLM-L6-v2` sentence-transformer model. This model runs locally, ensuring that the semantic essence of the spreadsheet data is not sent to an external third-party service for embedding. Each vector is a mathematical representation of the description's meaning.

These vectors, along with the original cell metadata (location, formula, etc.), are stored in a FAISS vector index. This index is the core of our semantic search capability.

### 3. Handling Business Domain Knowledge

The system is designed to be domain-agnostic without requiring hard-coded business logic. All business domain knowledge is handled implicitly by the pre-trained LLM (GPT-4o-mini).

*   **Prompt-Driven Knowledge:** We leverage the fact that models like GPT-4o-mini have been trained on vast amounts of text, including financial reports, business plans, and operational dashboards. Our prompt engineering guides the model to tap into this latent knowledge.
*   **Adaptability:** By providing the immediate context of a cell (e.g., headers like "COGS," "YoY Growth," "Marketing Spend"), the LLM can adapt its interpretation. This allows the same system to correctly identify concepts in a financial model, a sales dashboard, or an operations tracker without any code changes. The domain knowledge is applied dynamically at the point of analysis.

### 4. Query Processing and Result Ranking

**Query Processing:**
The query process is designed for speed and relevance, mirroring the indexing process:
1.  The user enters a natural language query (e.g., "find efficiency ratios").
2.  The same local `all-MiniLM-L6-v2` embedding model converts the query text into a vector.
3.  The system performs a vector similarity search (using cosine similarity) within the FAISS index to find the vectors of the spreadsheet cells that are mathematically closest to the query vector.

**Result Ranking:**
The primary ranking factor in the current implementation is **semantic relevance**, as determined by the vector similarity score from FAISS. The results are returned in descending order of this score.

The output is then formatted to provide maximum context to the user, including:
*   **Relevance:** The LLM-generated description, which explains *why* the result is relevant.
*   **Location:** The exact sheet and cell reference.
*   **Content:** The underlying formula or value.

### 5. Technical Architecture and Data Structures

The application follows a linear, three-phase architecture: Ingestion, Indexing, and Querying.

**A. Key Technologies:**
*   **LLM for Analysis:** `langchain-openai` with `gpt-4o-mini`.
*   **Embedding Model:** `langchain-community` with `sentence-transformers` (`all-MiniLM-L6-v2`).
*   **Vector Store:** `faiss-cpu` for in-memory vector indexing.
*   **Spreadsheet Interaction:** `gspread` for Google Sheets API communication.

**B. Data Structures:**
1.  **Raw Cell Data:** Upon ingestion, data is stored in a list of Python dictionaries, providing a simple, structured format.
    ```python
    [{
      "sheet_name": "P&L Statement",
      "location": "'P&L Statement'!B7",
      "value": "150000",
      "formula": "=SUM(B5:B6)"
    }]
    ```
2.  **LangChain Document:** For indexing, each semantically relevant cell is converted into a LangChain `Document` object. This is a critical design choice.
    *   `page_content`: The LLM-generated semantic description. **This is the text that gets embedded and searched.**
    *   `metadata`: The original Python dictionary containing the cell's full context (location, formula, etc.). This data is carried along but not embedded.
    ```python
    Document(
        page_content="Gross Profit calculation from revenue and COGS.",
        metadata={'sheet_name': ..., 'location': ..., ...}
    )
    ```
3.  **FAISS Index:** A highly optimized data structure that stores the vectors and their mapping back to the LangChain Documents.

### 6. Performance Considerations and Trade-offs

*   **Indexing Performance:** The primary performance bottleneck is the semantic analysis step, which makes a separate API call to GPT-4o-mini for each cell being processed. For very large spreadsheets, this could be time-consuming.
    *   *Trade-off:* We prioritize high-quality analysis over indexing speed.
    *   *Potential Improvement:* Batching requests to the OpenAI API could offer a significant speed-up.
*   **Query Performance:** Querying is extremely fast. Both embedding the user's query with the local model and searching the FAISS index are operations that complete in milliseconds.
*   **Model Selection Trade-offs:**
    *   **LLM:** `gpt-4o-mini` was chosen as a balance between high reasoning capability and cost/speed. A larger model like GPT-4 could yield slightly better analysis at a higher cost and latency.
    *   **Embedding Model:** Using a local `sentence-transformer` model was a deliberate choice over an API-based one.
        *   **Pros:** No API keys needed for this step, no rate limiting, enhanced data privacy, and zero cost.
        *   **Cons:** Requires a one-time model download and uses local CPU resources. For this application's scale, the pros heavily outweigh the cons.

### 7. Challenges Faced and Solutions Implemented

1.  **Challenge: Google Sheets API Incompatibility.**
    *   **Problem:** The initial code used a convenient `.get_all_formulas()` method which was not present in the standard Colab `gspread` version, causing an `AttributeError`.
    *   **Solution:** The code was refactored to use a more robust, version-agnostic method. It now fetches all cell values to determine the full range, then makes a second, targeted call for formulas within that specific range using `sheet.get(range, value_render_option='FORMULA')`.

2.  **Challenge: Embedding API Rate Limiting.**
    *   **Problem:** During development, the cloud-based Google Embedding API began throttling requests, making the indexing process unreliable and slow.
    *   **Solution:** We pivoted the architecture to use a local embedding model. By integrating the `sentence-transformers` library, we eliminated the external API dependency for this step entirely. This not only solved the rate-limiting issue but also significantly improved the privacy and robustness of the final application.