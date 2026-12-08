# Codebase-AST-Repo-Assistant-core-
an AST-aware code intelligence engine that runs on a RAG pipeline as its core. It parses a repository into functions and classes, maps how they call and import each other, and lets you ask where logic lives or how modules connect, with answers cited to exact files and lines.


**The problem**
Understanding an unfamiliar codebase is slow. Logic is spread across many files, the connections between modules are rarely documented, and keyword search or grep only finds text, not meaning or structure. Most "chat with your repo" tools make this worse: they cut files into fixed-size text blocks, splitting functions in half and losing the context that explains what the code does.

**How Syntrace works**
Syntrace reads code the way a compiler does. It parses each file into a syntax tree and splits it along real boundaries (functions, methods, classes) so every piece of code stays whole and meaningful. Each piece is enriched with its name, signature, docstring, imports, and the functions it calls. READMEs and docs are split by heading and linked to the code they describe.

Everything is stored in two complementary indexes: a vector index that finds code by meaning ("where is password reset handled?"), and a code graph that records structure (who calls what, who imports what). At query time, Syntrace combines both: it retrieves the most relevant code, expands outward along the graph to pull in related pieces, and gives that grounded context to an LLM to compose the answer.

**What you get**
Answers that point to the exact file and line range, explanations of how modules connect from real call and import relationships, and impact analysis ("what breaks if I change this?"), without reading the whole repo yourself. It ships as a Python library with a CLI, API, and MCP server so it fits into your existing workflow and tools.
