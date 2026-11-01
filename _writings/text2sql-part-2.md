---
title: "Large Language Model Application - Text2SQL (Part 2)"
subtitle: "Technical architecture and design decisions for operationalizing Text2SQL"
category: "Blockers & Solutions"
tags: [llm, text2sql, rag, bedrock, aws, architecture]
order: 12
---

For previous article (part #1), see [here](/writings/text2sql-part-1/). For next article (part #3), see  [here](/writings/text2sql-part-3/).

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: Previously, we discussed about the problems that most data-related team face within the organization. In this article, we will split up the technical design on how to operationalize and make this feasible for our everyday use case!

</div>

## \[1\] Technical Architecture

![](/assets/img/writings/text2sql-part-2/01.png)

The technical infrastructure outlined above is designed to address key engineering and scientific questions, including: **(1) the selection of Agents**, **(2) the decision on Retrieval-Augmented Generation (RAG)**, **(3) prompt engineering**

## \[2\] **Technical Discussion - Engineering & Science**

### #1 Selection of Agents: Which Foundational Model and Agents should we use?

A key consideration in our design decisions revolves around two fundamental questions: (1) Which foundational model should we choose? and (2) Which agent should we use in conjunction with the model? There is a broad range of foundational models and agents available on the market (see foundational models [here](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard); see agents [here](https://developer.nvidia.com/blog/introduction-to-llm-agents/)). For our purposes, we have decided to utilize <u markdown="span">Bedrock Claude Sonnet v3 along with the associated Bedrock agent</u>.

This choice is guided by the following criteria: (1) **Cost** - Using in-house models facilitates seamless integration with our existing tools, such as our in-house vector database service ([AOSS](https://aws.amazon.com/opensearch-service/)); (2) **Security and Data Protection** - In-house solutions offer data encryption both at rest and in transit, reducing the risk of data leaks compared to external agents; and (3) **Simplicity of Infrastructure Management** - Bedrock provides a managed service, simplifying infrastructure management compared to the more complex provisioning required for Langchain.

To do a thorough comparison, here are the pros and cons for each of the Agents:

<div class="table-wrap">
<table>
  <tr><td><strong>LangChain</strong></td><td></td><td><strong>Bedrock/Agents</strong></td><td></td></tr>
  <tr><td><strong><u>Pros</u></strong></td><td><strong><u>Cons</u></strong></td><td><strong><u>Pros</u></strong></td><td><strong><u>Cons</u></strong></td></tr>
  <tr><td><strong>Framework Versatility</strong>: <br> LangChain provides a flexible framework for integrating and building with various language models, not limited to a specific provider. It supports chaining models, integrating with different APIs, and creating complex workflows.</td><td><strong>Learning Curve/ Integration Complexity/ Resource Management:</strong><br> Might have a steeper learning curve for users who are not familiar with building custom integrations or developing workflows. Requires additional setup and configuration for integrating with different models and APIs, which might be complex compared to using a managed service. Users are responsible for managing and scaling the infrastructure, as LangChain does not provide managed services or infrastructure.</td><td><strong>Managed Service &amp; Scalability: </strong><br> Amazon Bedrock provides a fully managed service for accessing and using a variety of foundational models. This includes handling the infrastructure, scaling, and maintenance.</td><td><strong>Limited to AWS:</strong><br> Foundational Models are limited to Titan and Anthropic models. However, newer foundational models are due to be available soon; users are also able to bring their own models in the future</td></tr>
  <tr><td><strong>Customizability: </strong><br> Allows users to define custom prompts, workflows, and integrations, offering significant control over how language models are used in applications.</td><td></td><td><strong>Integration with AWS Ecosystem: </strong><br> Seamlessly integrates with other AWS services, offering a robust and cohesive environment for deploying and managing AI applications.</td><td><strong>Customizability:</strong><br> Less flexibility in customizing the underlying model architecture or workflows compared to building custom solutions with frameworks like LangChain.</td></tr>
  <tr><td><strong>Open Sourced:</strong> <br> LangChain is an open-source project, providing transparency and the ability to customize or extend the framework according to specific needs.</td><td></td><td></td><td></td></tr>
  <tr><td></td><td></td><td></td><td></td></tr>
</table>
</div>

### #2 Decision on Retrieval-Augmented Generation (RAG): To RAG or not to RAG?

All Large Language Models (LLMs) (including Bedrock/GPT) face significant challenges, such as limited access to comprehensive public data, the risk of outdated information, and the inability to provide context-specific responses. The data used to train these models often lacks the depth and diversity needed for specialized applications, leading to knowledge gaps. Additionally, because LLMs are trained on static datasets, their information can quickly become outdated, especially in rapidly evolving fields.

The solution to this inherent issue of foundational model is to create Knowledge Bases (which uses indexing) to help with the retrieval and generation (RAG) of better results. In short, RAG stands for:

- *Retrieval*: Fetch the relevant content from knowledge repository
- *Augment*: Augment the retrieved relevant context to LLM prompt
- *Generation*: Response from LLM based on augmented prompt

(Note: The term "Retrieval-Augmented Generation" (RAG) is often used loosely by many ML practitioners, sometimes referring to the process of creating a knowledge base and other times to the Approximate Nearest Neighbor (ANN) algorithm that is used for searching relevant information. For the purpose of this document, we will use clearer terminology. We will refer to (a) "Knowledge Base" for the repository where we store the training dataset and (b) "ANN" or "search" for the process of searching through our vector database.)

The decision of whether to create knowledge base is guided by the following flow chart:

![Decision flow chart: external or up-to-date information that is relatively static is best served by augmenting with RAG (Bedrock Knowledge Bases); dynamic information calls for agents and tools; consolidated information calls for prompt engineering for simple tasks, or model customization for complex ones.](/assets/img/writings/text2sql-part-2/kb-decision-flowchart.png)

<p class="caption">Source: AWS</p>

Based on the chart above, we made the specific design decision to integrate context-specific knowledge to cater to our needs. Therefore, we've decided to develop our own knowledge base to enable the LLM to understand our data warehouse dataset more effectively. Our knowledge base will include: 1. **DDL Information** – detailing the data type for each column; 2. **Pipeline Details** – outlining the dataset pipeline (sourced from the ETL tool) and column descriptions (pulled from the data catalog); and 3. **Sample Queries** – demonstrating the relationships between tables (sourced from BI/DE/user queries). We will pre-process these knowledge base offline (or during off-peak hours such as weekends), so that this does not affect runtime execution from the users.

After making the decision to have a Knowledge Base, we can now convert this into a series of vectors using embedding models, which will (in layman terms) convert words into numbers. This conversion will preserve the meaning of the words in between them so that words that have closer meanings will be closer in the euclidean space. Vector Embeddings are crucial for the final output because they enhance text retrieval by capturing semantic meaning, which allows for more precise context augmentation from vector stores or knowledge bases. High-quality embeddings improve the context provided to LLMs, leading to more accurate and relevant responses to user queries.

The key design decisions made here are **(1)** to rely on Titan v2 for the embedding models as it is the latest model which allow largest vector transformation (8192 token size) and **(2)** to rely on Amazon OpenSearch Serverless as the Vector DB, due to the easy integration with AWS-based foundational models. The technical design for the knowledge base can be simplified as shown below:

<div class="columns" markdown="1">

<div class="column" markdown="1">

![](/assets/img/writings/text2sql-part-2/02.png)

Fig: Design for knowledge base model

</div>

<div class="column" markdown="1">

![](/assets/img/writings/text2sql-part-2/03.png)

Fig: How does knowledge base embedding work?

</div>

</div>

Once the Knowledge Base has been created, the runtime execution will look as such:

![](/assets/img/writings/text2sql-part-2/04.png)

Fig: Runtime execution with a knowledge base will now look like this

### #3 Prompt Engineering

After integrating the Knowledge Base with the LLM, it's crucial to provide precise prompts to ensure the agent understands its capabilities and limitations. Our design approach involves two key strategies: **(1)** employing a trial-and-error method to refine prompt effectiveness specifically for Text2SQL use cases, and **(2)** examining best practices from agents developed for production-level applications (not elaborated below for obvious privacy reasons).

*#1 Employing a trial-and-error method to refine prompt effectiveness:* In the initial phase of prompt engineering, several issues have emerged: (1) **Database Cluster Identification Issues** - The LLM struggles to accurately identify the data's originating cluster and mistakenly assumes cross-cluster querying is feasible, (2) **Inconsistent Results** - Results vary due to a limited training dataset and insufficient sample queries to guide the model’s expectations, and (3) **Incorrect Joins** - The model frequently performs inner joins instead of LEFT or RIGHT joins, a problem also linked to the small training dataset and lack of sample queries.

Thanks for reading,

😊Marcus

&lt;For previous article (part #1), see [here](/writings/text2sql-part-1/). For next article (part #3), see [here](/writings/text2sql-part-3/).>
