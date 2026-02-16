# Text-to-SQL Conversion
## Technical Architecture & Best Practices Documentation

*A Comprehensive Guide to Building Production-Grade NL-to-SQL Systems*

---

| | |
|---|---|
| **Document Type** | Technical Architecture Guide |
| **Version** | 1.0 |
| **Date** | February 2026 |
| **Audience** | ML Engineers, Data Engineers, Product Teams |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Current Implementation (Baseline)](#2-current-implementation-baseline)
3. [Challenges in Text-to-SQL](#3-challenges-in-text-to-sql)
4. [Recommended Architecture: Enhanced RAG-Based Text-to-SQL](#4-recommended-architecture-enhanced-rag-based-text-to-sql)
5. [Prompt Engineering Guide](#5-prompt-engineering-guide)
6. [Locality Sensitive Hashing (LSH) for Value Retrieval](#6-locality-sensitive-hashing-lsh-for-value-retrieval)
7. [Consistency and Reliability Strategies](#7-consistency-and-reliability-strategies)
8. [In-Context Learning Strategies](#8-in-context-learning-strategies)
9. [Complete Pipeline: Summarized Steps](#9-complete-pipeline-summarized-steps)
10. [Additional Enhancements and Future Improvements](#10-additional-enhancements-and-future-improvements)
11. [Failure Modes and Mitigations](#11-failure-modes-and-mitigations)
12. [Glossary](#12-glossary)

---

## 1. Executive Summary

Text-to-SQL (Text2SQL) is the task of automatically translating natural language questions into executable SQL queries. It bridges the gap between domain experts who think in natural language and databases that require structured query syntax. This document presents a comprehensive, production-ready architecture for a Text-to-SQL system designed to handle real-world databases at scale.

The proposed approach addresses the three fundamental pillars of Text2SQL challenges:

- **Learning perspective:** how to prompt or fine-tune LLMs effectively
- **Task perspective:** what input components are fed into the text-to-SQL pipeline
- **Real-world scaling:** how to handle hundreds of tables and massive schemas without overwhelming LLM context windows

> **💡 Key Innovation:** This architecture introduces a Schema Linking layer with Locality Sensitive Hashing (LSH), cross-LLM consistency voting, and a self-correction module — enabling reliable SQL generation over large, complex enterprise databases where naive prompting fails.

---

## 2. Current Implementation (Baseline)

The baseline approach consists of three sequential steps that work well for small, well-defined schemas but break down at enterprise scale.

### 2.1 Pipeline Steps

1. **Generate SQL:** Pass the user's natural language query together with the full database schema into the LLM context to generate an appropriate SQL query.
2. **Retrieve Metadata:** Execute the generated SQL against the database to fetch the relevant metadata or data rows.
3. **Response Generation:** Feed the original user query, the generated SQL, and the retrieved metadata back into an LLM to produce a human-readable final answer.

### 2.2 Baseline Limitations

While adequate for small databases, the baseline approach has significant limitations in production:

| **Limitation** | **Impact** |
|---|---|
| **Context Overflow** | Large schemas exceed LLM context windows; model loses track of relevant tables |
| **Schema-Linking Errors** | LLM picks wrong columns, tables, or generates extra irrelevant joins |
| **No Error Recovery** | If the generated SQL fails, the pipeline has no fallback or self-correction |
| **Vocabulary Gap** | User terms like 'protagonist' don't map to db column names like 'actor' |
| **No Consistency** | LLM output is non-deterministic; same query can yield different SQL on each run |

---

## 3. Challenges in Text-to-SQL

### 3.1 Natural Language (NL) Challenges

Natural language is inherently ambiguous and context-dependent. The following categories of ambiguity affect SQL generation quality:

- **Lexical Ambiguity:** A single word carries multiple meanings. For example, "Paris" can be a city or a person's name. The system must resolve this using context.

- **Syntactic Ambiguity:** "Find all German movie directors" can mean directors of German films or directors who are German nationals. Sentence structure alone is insufficient for disambiguation.

- **Semantic Ambiguity:** "Are Brad and Angelina married?" could mean married to each other or individually married. Semantic context from the database domain must inform interpretation.

- **Context-Dependent Terms:** Terms like "best" or "top" are directional. For runners, "best time" means minimum; for sales, "best performer" means maximum. Domain knowledge is required.

- **Paraphrasing:** Two semantically identical questions can be expressed very differently. Robust systems must recognize equivalence and map both to the same SQL.

- **Implicit Inference:** "Who was president before Obama?" implicitly asks for US president. Systems must infer missing context. Follow-up questions also require conversation history consolidation.

### 3.2 SQL Generation Challenges

Even a straightforward user question can require a complex SQL query with multiple joins, GROUP BY clauses, subqueries, and nested logic.

- **Vocabulary Gap:** User vocabulary differs from database column names. 'Protagonist' in a query may correspond to the 'actor' column in the schema. Synonym resolution is required.

- **Schema Ambiguity:** "Model" could map to `car.model` or `engine.model` depending on context. The system must disambiguate using question context.

- **Implicit Joins:** Some queries require joining tables that are not explicitly mentioned. Finding allergens in a pizza requires joining the items table with the allergens table, even though the user only asked about pizza.

- **Entity Modeling Variance:** The same conceptual entity may be modeled as separate tables or as rows in a single table across different databases. SQL generation must adapt accordingly.

- **Large-Scale Schema Problems:** Enterprise databases have hundreds of tables. Including the full schema in every LLM prompt leads to context overflow and degraded attention — LLMs cannot reliably leverage long contexts.

---

## 4. Recommended Architecture: Enhanced RAG-Based Text-to-SQL

The recommended approach combines retrieval-augmented generation (RAG) with schema linking, LSH-based value retrieval, cross-LLM consistency voting, and a self-correction loop. This architecture is divided into two phases: Design Time and Runtime.

> **🏗️ Design Principle:** Separate 'preparation' (design time) from 'execution' (runtime). Heavy preprocessing at design time dramatically reduces LLM workload at query time, enabling faster, more accurate SQL generation over large-scale databases.

---

### 4.1 Design Time: Database Preparation

Before any user query is processed, the database must be audited, enriched, and indexed. This phase is performed once (or whenever the schema changes significantly).

#### 4.1.1 Database Design Rules

The database must conform to the following design rules before any enhancements are applied:

| **Rule** | **Requirement** |
|---|---|
| **Normalization** | Database must be normalized to at least Third Normal Form (3NF) to eliminate redundancy and prevent mapping errors. |
| **Naming Conventions** | Tables and columns must use clear, descriptive names. Use `employee_id` instead of `id`; use `order_date` instead of `dt`. |
| **Foreign Keys** | All inter-table relationships must be explicitly declared using foreign keys. This is essential for accurate JOIN generation. |
| **Indexing** | Apply indexes on frequently queried columns, especially those used in WHERE clauses and JOINs. |
| **Column Uniqueness** | No two columns in the same table should store overlapping or duplicate information. Resolve ambiguous column names across tables. |

#### 4.1.2 Design Time Enhancements

Once the database passes design rules, the following enrichments are applied:

- **Schema Annotations:** Augment each column with synonyms and example question patterns. For example, annotate the `gender` column with alternate values like `'female = f'`, `'male = m'` so the system can map natural language values to their database representations.

- **Corpus and LSH Index:** Generate n-grams for all database values and index them using Locality Sensitive Hashing (LSH) and MinHash. This enables sub-linear approximate nearest-neighbor retrieval of matching values at query time — far faster than full edit-distance comparison.

- **Table and Column Descriptions:** For each table and column, generate a natural-language description based on the schema structure and representative data samples. These descriptions are essential for semantic retrieval and improve LLM reasoning quality.

- **Vector Database for Semantic Search:** Embed all table and column descriptions and store them in a vector database (e.g., FAISS, Pinecone, Weaviate). At query time, a semantic similarity search over this vector store retrieves only the most relevant schema fragments — preventing context overflow.

- **Optimized Data Types:** Choose appropriate data types for each column (e.g., `INTEGER` over `STRING` for numeric identifiers) to reduce storage and improve query execution speed.

---

### 4.2 Runtime Pipeline

The runtime pipeline processes each incoming user query through seven stages. Each stage is designed to progressively narrow ambiguity, reduce schema noise, and ensure the final SQL query is correct and consistent.

#### Stage 1: Query Preprocessing

Clean and standardize the incoming natural language query:

- Normalize whitespace, spelling, and unicode characters
- Resolve coreferences and pronoun references from conversation history
- Consolidate follow-up questions with previous context using conversation history
- Apply spell correction using a catalogue dictionary of known domain terms

#### Stage 2: Entity and Context Retrieval

Extract meaningful information from the query and retrieve relevant database context:

- **Keyword Extraction:** Identify keywords, keyphrases, and named entities from the query. These serve as anchors for subsequent schema matching and value lookup.

- **Entity Retrieval via LSH:** For each extracted keyword, query the LSH index (built at design time) to retrieve the most similar database values using MinHash approximate similarity. This handles spelling variation, synonyms, and partial matches efficiently.

- **Context Retrieval via Vector Search:** Query the vector database with extracted keywords to retrieve the top-k most semantically relevant table and column descriptions. Only these are included in the LLM prompt — keeping context within token limits.

#### Stage 3: Schema Linking

Schema linking is the process of mapping parts of the natural language query to specific database elements (tables, columns, values). It is the most critical and challenging step.

##### 3a. Table Recall

Each retrieved table, along with its generated description, is sent to an LLM with the following prompt structure:

```
Given the database schema and question, perform the following actions:
1. Rank all tables based on relevance to the SQL for this question.
2. Confirm you have considered all tables.
3. Output a ranked JSON list: ["table_1", "table_2", ...]
```

To ensure stability, a self-consistency method is applied: generate 10 sets of top-4 table rankings and select the most frequently occurring set as the final result.

##### 3b. Column Recall

Within each candidate table, rank columns by relevance. Use self-consistency: generate 10 sets of column rankings per table, then select the 5 most frequently appearing columns. Output is a JSON dictionary mapping table names to ranked column lists.

##### 3c. Candidate Matching Techniques

Multiple matching strategies are used in combination:

| **Method** | **Description** | **Best Use Case** |
|---|---|---|
| **Exact / Partial Match** | Requires identical or substring match between query term and schema element | Common, obvious column names |
| **Fuzzy Match (Damerau-Levenshtein)** | Handles spelling variation and typos but cannot handle synonyms | Spelling errors in queries |
| **Learned Embeddings** | NER + edit distance + token lemma match combined with word embeddings for flexible similarity | Synonym and vocabulary gap handling |
| **Classifier-Based** | A trained model directly performs schema linking classification | Complex schemas with deep domain specificity |

##### 3d. Bias Calibration

LLMs carry inherent biases (e.g., GPT models tend to overuse `LEFT JOIN` and add extra columns). Mitigate this by injecting LLM-specific correction instructions and historical conversation examples into the prompt. This recalibrates output toward the expected query style for your specific database.

#### Stage 4: Classification and Decomposition

Before SQL generation, classify the query into one of three complexity tiers:

| **Class** | **Characteristics** | **SQL Approach** |
|---|---|---|
| **Easy** | Single table, simple WHERE filters, no joins | Direct SQL generation with schema-linked prompt |
| **Nested Complex** | Subqueries, correlated queries, complex aggregations | Decompose into sub-questions, generate stepwise SQL |
| **Non-Nested Complex** | Multiple joins, GROUP BY, HAVING, multi-table aggregations | Chain-of-Thought reasoning with step-by-step SQL construction |

#### Stage 5: SQL Generation with Cross-Consistency

This is the core generation stage, incorporating three sub-steps:

- **Question De-semanticization:** Transform the natural language query into a more formal, database-aligned representation by replacing ambiguous user terms with schema-linked equivalents. For example, `'best seller'` becomes `'MAX(sales_count)'` in the context of the sales table.

- **Top-K Similar Example Retrieval:** Perform semantic search over a cache of historical (question, SQL) pairs. Retrieve the top-k most similar examples and include them as few-shot demonstrations in the prompt. This significantly improves accuracy by providing contextual SQL templates.

- **Cross-LLM Consistency Voting:** Rather than relying on a single LLM, send the schema-linked prompt to multiple LLMs (or the same LLM with different temperature settings). Execute all generated SQL queries against the database, then apply a majority voting mechanism on the execution results to select the most consistent answer. This approach avoids hallucination artifacts that arise from high-temperature single-model sampling.

Recommended prompt structure for SQL generation:

```sql
### Task: Answer the question by SQLite SQL query only.
### Minimize execution time while ensuring correctness.

### Schema: (filtered schema from schema linking stage)
### Foreign key relations: (from schema annotations)
### Sample data rows: (3-4 rows per relevant table)
### Few-shot examples: (top-k similar historical queries)
### Question: {user_question}
### Hint: {schema_linked_hints}
### SQL:
```

#### Stage 6: Self-Correction Module

After SQL generation, automatically detect and fix errors:

- **Syntax Validation:** Check generated SQL for syntactic correctness before execution
- **Execution Feedback:** If execution fails, capture the error message and re-prompt the LLM with the error context, the original question, and the failed SQL
- **Missing Entity Recovery:** Detect if the query returned zero rows due to value mismatches. Use LSH lookup to find the closest matching values and regenerate with corrected WHERE clauses
- **Query Revision Prompt:** Send the original question, the failed SQL, the execution result, and admin instructions to the LLM and ask for a revised query

Self-correction prompt structure:

```
### Schema: {filtered_schema}
### Admin Instructions: {db_specific_rules}
### Question: {original_question}
### Predicted Query: {failed_sql}
### Query Result / Error: {execution_output}
### Task: Revise the SQL query to fix any issues.
### Output: {"chain_of_thought": "...", "revised_SQL": "..."}
```

#### Stage 7: Response Generation

Once a valid SQL result is obtained, generate a final human-readable response:

- Format the retrieved data rows appropriately (table, list, or prose depending on result type)
- Provide context for the answer (e.g., 'Based on 2024 sales data...')
- Handle edge cases: empty results, ambiguous interpretations, partial data availability

---

## 5. Prompt Engineering Guide

The quality of generated SQL is highly sensitive to prompt structure. The following prompts are recommended for each stage. All prompts should use Chain-of-Thought (CoT) reasoning to improve accuracy on complex queries.

### 5.1 Keyword Extraction Prompt

**Purpose:** Identify and extract all meaningful keywords, keyphrases, and named entities from the user query and any provided hints.

```
Objective: Analyze the given question and hint to extract keywords, keyphrases,
and named entities crucial for database query formulation.

Instructions:
1. Read the question carefully. Identify named entities, technical terms, and key phrases.
2. Analyze the hint to find any additional directional keywords.
3. Combine findings into a single Python list, preserving original phrasing.

{FEWSHOT_EXAMPLES}

Question: {QUESTION}
Hint: {HINT}
Output: Python list only. No explanations.
```

### 5.2 Table Selection Prompt

**Purpose:** Identify which tables are needed to answer the question. Uses chain-of-thought reasoning for explainability.

```
You are an expert data analyst.
Task: Identify which tables are needed to generate a SQL query for this question.

Database Schema: {DATABASE_SCHEMA}
(Column names annotated with '-- examples' show representative values.)

Question: {QUESTION}
Hint: {HINT}

Output JSON:
{
  "chain_of_thought_reasoning": "Logical explanation of table selection.",
  "table_names": ["Table1", "Table2", ...]
}
Only output JSON. No additional text.
```

### 5.3 Column Selection Prompt

**Purpose:** Identify the specific columns required for the SQL query within the selected tables.

```
You are an expert data analyst.
Task: Identify all and only the columns essential for crafting a SQL query to
answer this question.

Database Schema: {DATABASE_SCHEMA}
Question: {QUESTION}
Hint: {HINT}

Tip: If filtering by a value, ensure the column contains that value as an example.

Output JSON:
{
  "chain_of_thought_reasoning": "Brief reasoning for column selection.",
  "table_name1": ["column1", "column2"],
  "table_name2": ["column1", ...]
}
Only output JSON. No additional text.
```

### 5.4 SQL Generation Prompt

**Purpose:** Generate the final SQL query using the filtered schema, hints, and few-shot examples.

```
You are a data science expert.
Task: Read the schema and question, then generate a valid SQLite query.
Think step by step before writing the final SQL.

Database Schema: {DATABASE_SCHEMA}
Admin Instructions: {DATABASE_ADMIN_INSTRUCTIONS}
Question: {QUESTION}
Hint: {HINT}

Output JSON:
{
  "chain_of_thought_reasoning": "Step-by-step reasoning toward the SQL query.",
  "SQL": "Your SQL query as a single string."
}
Priority: Match columns to examples annotated in the schema.
Only output JSON. No additional text.
```

---

## 6. Locality Sensitive Hashing (LSH) for Value Retrieval

Exact-match value retrieval fails when users phrase values differently from how they appear in the database (e.g., `'female'` vs `'f'`, `'United States'` vs `'US'`). LSH solves this efficiently at scale.

### 6.1 How It Works

1. **N-gram Generation:** At design time, generate character-level n-grams for all distinct values in every column of the database.
2. **MinHash Computation:** Compute MinHash signatures for each set of n-grams. MinHash approximates the Jaccard similarity between two sets in a compact representation.
3. **LSH Bucketing:** Group similar MinHash signatures into hash buckets. Values that are likely to be similar are mapped to the same bucket, enabling fast candidate retrieval without exhaustive comparison.
4. **Query-Time Lookup:** At runtime, compute MinHash for each extracted keyword, query the LSH index to find candidates in the same bucket, then rank candidates by edit distance or embedding similarity.

> **⚡ Performance Advantage:** LSH reduces value lookup complexity from O(N) to approximately O(1) per keyword query, making real-time value retrieval feasible for databases with millions of rows. Combined with embedding similarity, it handles both typos and vocabulary variations.

---

## 7. Consistency and Reliability Strategies

### 7.1 Self-Consistency (Single-Model)

Generate multiple SQL candidates from the same LLM with temperature variation. Execute all candidates and apply majority voting on execution results. This reduces the impact of a single hallucination but is limited by single-model diversity.

### 7.2 Cross-Consistency (Multi-Model) — Recommended

The preferred approach for production systems:

- Send the same schema-linked prompt to multiple LLMs (e.g., GPT-4, Claude, Gemini) at low temperature settings
- Execute all returned SQL queries independently against the database
- Collect all non-error results and apply a voting mechanism
- The most frequently occurring execution result is selected as the final answer

Cross-consistency provides greater result diversity than single-model sampling while maintaining accuracy through low-temperature generation — avoiding the hallucination increases associated with high-temperature sampling.

---

## 8. In-Context Learning Strategies

The approach to prompting LLMs for SQL generation has a significant impact on accuracy. The following strategies are ranked from baseline to advanced:

| **Strategy** | **Description** | **When to Use** |
|---|---|---|
| **Zero/Few-Shot (Baseline)** | Minimal context examples, relying on LLM's innate capabilities | Simple queries on small schemas |
| **Decomposition** | Break complex questions into simpler sub-questions before SQL generation | Nested complex queries |
| **Prompt Optimization** | Few-shot sampling, schema augmentation, external knowledge injection | Medium complexity schemas |
| **Chain-of-Thought (CoT)** | Explicit step-by-step reasoning before SQL generation | Complex multi-table queries |
| **Execution Refinement** | Execute SQL, use results/errors to iteratively refine the query | All production deployments |

---

## 9. Complete Pipeline: Summarized Steps

The following is the end-to-end processing flow for a single user query in the production system:

| **#** | **Stage** | **Key Activities** |
|---|---|---|
| **1** | **User Query** | Receive natural language query; consolidate with conversation history if multi-turn |
| **2** | **Preprocessing** | Normalize text, spell-correct against catalogue dictionary, resolve coreferences |
| **3** | **Entity Retrieval** | Extract keywords; retrieve similar DB values via LSH; retrieve schema context via vector search |
| **4** | **Schema Linking** | Table recall with self-consistency; column recall with self-consistency; prompt generation with FK relations and few-shot examples; LLM bias calibration |
| **5** | **Classification** | Classify query as Easy / Nested Complex / Non-Nested Complex; apply appropriate decomposition strategy |
| **6** | **SQL Generation** | De-semanticize query; retrieve top-k similar examples; generate SQL via multiple LLMs; vote on results |
| **7** | **Self-Correction** | Validate SQL syntax; execute and capture errors; revise using error feedback prompt; recover missing entities |
| **8** | **Response Generation** | Format SQL results into a human-readable answer tailored to the user's original question |

---

## 10. Additional Enhancements and Future Improvements

### 10.1 Vector Cache for Query Reuse

Maintain a semantic cache of previously executed (query, SQL) pairs. At query time, search the cache for semantically similar past queries. If a strong match is found, have the LLM evaluate whether the cached SQL schema matches the new query. If it does, rewrite the cached SQL with updated filter criteria rather than regenerating from scratch. This reduces latency and LLM token consumption significantly.

### 10.2 Token-Efficient Schema Representation

Replace verbose JSON or SQL DDL schema representations with compact formats such as PlantUML ERD syntax. This can reduce schema token usage by 40–60%, enabling more schema information to fit within the context window and reducing cost per query.

### 10.3 Multi-Model Review Pipeline

Implement a two-tier generation approach: use a faster, cheaper model (e.g., GPT-3.5 or Claude Haiku) for initial SQL generation, then pass the result to a more capable model (e.g., GPT-4 or Claude Opus) for review and correction. If the reviewing model identifies errors, it provides structured feedback for regeneration. Fall back to full regeneration with the powerful model if errors persist after one revision.

### 10.4 Schema Version Control

For evolving databases, implement schema versioning with automatic re-indexing triggers. When columns are added, renamed, or deprecated, the design-time pipeline should be incrementally re-run for affected tables only — avoiding full reprocessing of the entire database.

---

## 11. Failure Modes and Mitigations

| **Failure Mode** | **Root Cause** | **Mitigation** |
|---|---|---|
| **Wrong table selected** | Weak semantic similarity between query and table description | Improve table descriptions; increase self-consistency sample count; add schema annotations |
| **Incorrect JOIN generated** | Missing or ambiguous foreign key declarations in schema | Enforce FK design rules; include FK hints explicitly in prompt |
| **Zero result returned** | Value mismatch (user says 'female', DB stores 'f') | LSH value retrieval with schema annotations mapping synonyms |
| **SQL syntax error** | LLM hallucination or unsupported SQL dialect feature | Syntax validation + self-correction loop with error feedback |
| **Context overflow** | Schema too large for LLM context window | Table + column recall filtering; vector-based context retrieval |
| **Inconsistent results** | Non-deterministic LLM output across runs | Cross-LLM consistency voting on execution results |

---

## 12. Glossary

| **Term** | **Definition** |
|---|---|
| **Text2SQL / Text-to-SQL** | The task of automatically converting natural language questions into executable SQL queries |
| **RAG** | Retrieval-Augmented Generation: combining information retrieval with LLM generation |
| **Schema Linking** | The process of mapping parts of a natural language query to specific database tables, columns, and values |
| **LSH** | Locality Sensitive Hashing: a technique for approximate nearest-neighbor search that groups similar items into the same hash bucket |
| **MinHash** | A hashing technique that provides a fast approximation of Jaccard similarity between two sets of items |
| **CoT** | Chain-of-Thought: a prompting technique that instructs the LLM to reason step-by-step before producing an output |
| **Self-Consistency** | A strategy of generating multiple outputs and selecting the most frequent result via voting |
| **De-semanticization** | Transforming a query by replacing ambiguous user terms with database-aligned, schema-linked equivalents |
| **3NF** | Third Normal Form: a database normalization standard that eliminates transitive dependencies |
| **FK** | Foreign Key: a column in one table that references the primary key of another, defining a relational link |

---

*End of Document*