# Vipin Mishra

**Enterprise architect building production AI: retrieval, agents, and the guardrails around them.**

19+ years designing enterprise platforms. These days: RAG systems, agentic workflows, vector-index behavior under change, and runtime policy enforcement for LLMs, on AWS (Bedrock), Adobe Experience Platform, and AEM.

[Website](https://vipinmishra.org) · [LinkedIn](https://www.linkedin.com/in/mishravipin/) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=7YW_gcIAAAAJ) · [ORCID](https://orcid.org/0009-0000-3996-2571) · [openscour.com](https://openscour.com) · [intelligentsearchplatform.com](https://www.intelligentsearchplatform.com/)

---

## Featured work

| Project | What it is |
|---|---|
| [**OpenScour**](https://github.com/ivipinmishra/openscour) | Self-hosted web search API for LLMs and agents. Searches, reads pages, returns answer-ranked passages. HTTP API, Python client, MCP server. MIT. |
| [**Intelligent Search Platform (ISP)**](https://www.intelligentsearchplatform.com/) | Self-hosted AI search and RAG chat for stores and content: hybrid keyword and semantic search, with connectors for Shopify, REST APIs, websites and Google Sheets. Co-owner. Apache 2.0. [Code](https://github.com/shekharmaheshwari/intelligent-search-platform) |
| [**Index Mutation Debt**](https://github.com/ivipinmishra/index-mutation-debt) | Benchmark measuring how incrementally maintained HNSW indexes drift from clean rebuilds. Code behind my FICN 2026 paper. |
| [**RAGCemetery**](https://github.com/ivipinmishra/RAGCemetery) | Prototype for RAG observability and remediation: find where retrieval fails, and fix it. |
| [**Decision Models Showdown**](https://github.com/ivipinmishra/decision-models-showdown) | Decision models vs. plain code, as runnable demo apps. |

## Open source contributions

| Project | Contribution |
|---|---|
| [**microsoft/PyRIT**](https://github.com/microsoft/PyRIT/pull/5404) | Added the target, objective, outcome and converters to conversation exports in the GUI of Microsoft's AI red-teaming tool. |
| [**opensearch-project/ml-commons**](https://github.com/opensearch-project/ml-commons/pull/5458) | Added integration tests for the get message traces API in OpenSearch's machine learning plugin. |
| [**dexidp/dex**](https://github.com/dexidp/dex/pull/5366) | Made more SQL storage updates retry after serialization failures, and made the passkey (WebAuthn) counter check safe to retry, in this OpenID Connect identity provider. |

**Also helped with:** [modelcontextprotocol/go-sdk](https://github.com/modelcontextprotocol/go-sdk/pull/1659): reproduced a keepalive bug, flagged a side effect in one of the proposed fixes, and tested the fix before it was merged.

[All merged pull requests](https://github.com/search?q=author%3Aivipinmishra+-user%3Aivipinmishra+is%3Apr+is%3Amerged&type=pullrequests) · [Currently in review](https://github.com/search?q=author%3Aivipinmishra+-user%3Aivipinmishra+is%3Apr+is%3Aopen&type=pullrequests)

## Publications

- **Advanced Generative AI: A Multi-modal Approach Through Conversational Chatbot and Intelligent Question Answering for Enhanced Customer Experience and Assistance in Air Travel Domain** — Machine Learning and Soft Computing (ICMLSC), Springer CCIS vol. 2487, pp. 344–361 (with V. Duvvuri, R. Chintalapati) · [paper](https://doi.org/10.1007/978-981-96-6400-9_26)
- **Lease-Based Authorization and Secure Delegation in Distributed Multi-Agent AI Systems** — 5th International Conference on Intelligent Computing and Next Generation Networks (ICNGN) · [paper](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=7YW_gcIAAAAJ&citation_for_view=7YW_gcIAAAAJ:zYLM7Y9cAGgC)
- **Quantifying Retrieval Degradation in Dynamic HNSW Indexes: A Counterfactual Evaluation Framework** — International Conference on Future and Intelligent Communication and Networking (FICN) · [paper](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=7YW_gcIAAAAJ&citation_for_view=7YW_gcIAAAAJ:IjCSPb-OGe4C) · [code](https://github.com/ivipinmishra/index-mutation-debt)
- **Fail-Closed by Design: A Runtime Policy Enforcement Architecture for Enterprise Retrieval-Augmented Generation** — IEEE International Conference on Computer and Applications (IEEE-ICCA) (with S. Maheshwari)
- **TELCO-ECRA: Reducing LLM Hallucinations in Telecom Support with Rule-Derived Programs** — 8th IEEE International Conference on Computer and Applications (IEEE-ICCA) (with S. Maheshwari)

Peer reviewer: Pattern Recognition (Elsevier), IEEE BigData (MLBD Workshop), IEEE ISCAS, IEEE SoutheastCon, IEEE CCWC, IEEE ISORC, and others.

## What I work on

- **Retrieval & RAG** — hybrid search, vector-index maintenance, retrieval evaluation, observability
- **Agentic AI** — MCP servers, tool-using agents, LangGraph, Claude / Amazon Bedrock
- **AI guardrails** — fail-closed policy enforcement, multi-agent security
- **Enterprise platforms** — AWS, Adobe Experience Platform / AEM / AJO, DevSecOps, SRE

Python · FastAPI · LangChain / LangGraph · hnswlib / FAISS · AWS · Docker · Terraform
