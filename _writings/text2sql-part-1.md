---
title: "Large Language Model Application - Text2SQL (Part 1)"
subtitle: "How LLMs and generative AI can address internal data team challenges"
category: "Blockers & Solutions"
tags: [llm, text2sql, generative-ai, agents, rag]
order: 13
---

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: Having been in the data field for several years, I've observed many challenges faced by professionals in this space. I've also noticed that large language models (LLMs) have the potential to simplify much of our work, yet the current focus remains on deploying production-level applications to acquire, win, and delight customers. In this three-part series, I aim to explore how we can leverage production-level techniques to address internal use cases.

</div>

## \[1\] Problem Statement

These are the top 5 problems that anybody working with data would face at work today:

- **Access**: Data governance remains a P0 requirement in any solution pertaining to data-teams. Engineering needs to restrict access to stakeholders while adhering to least privilege requirements. Balancing access with flexibility remains to be a key problem that is faced by most engineering teams today.
- **High Volume of Requests:** The engineers frequently receives data extract, clarification, and deep dive requests, with complex deep dives taking up to three weeks. While increasing headcount could be a solution towards getting more of these requests fulfilled, this is not a long-term/scalable solution to meet an exponential growth in the number of requests, which will likely happen as new data sources get introduced.
- **Dashboard Limitations:** Despite multiple rounds of user feedback, dashboards will never fully address all user queries, as there will always be edge cases that might come up. Occasionally, dashboard limitations also prevent us from pushing out data to our users. Particularly in a  world where data is growing at an exponential rate, we need a scalable way to meet diverse (and evolving) user needs without adding too much overhead to engineering teams.
- **Inefficient Manual Repository Search:** Despite having data that can address many queries, reliance on pre-existing queries and manual search processes is inefficient and time-consuming. Some teams (those that are lucky) have pre-existing queries to rely on, while others needs to spend time creating data from scratch. Results from these queries could also be outdated and hence, time needs to be spent in updating the query logic to ensure adherence to current data pipelines.
- **Time Spent Understanding Unfamiliar Data Sources:** Significant time is spent understanding the structure, relationships, and ingestion methods of data sources that is unfamiliar to the engineer, detracting from data analysis and insight generation. Especially in time-sensitive situation, we would want to minimize the pressure it falls on the engineer to create a code residing on data sources that they are not familiar with.
- **Human Error in Pipeline Building:** The current process of relying on employees to build data pipelines can be slow and error-prone, often taking months to complete. To address this, most teams need a "fail-fast" and robust approach to pipeline building, allowing us to iterate quickly and implement changes more efficiently.

## \[2\] Solution: Generative AI - How does it work?

Generative AI is transforming how we interact with and leverage data by using advanced models (in particular, [transformers](https://arxiv.org/abs/1706.03762)) to understand and respond to natural language requests. These systems, particularly when combined with agents, offer powerful tools for automating complex tasks and delivering precise answers without requiring extensive coding or manual intervention.

#### What Are Agents & Foundational Models?

Foundational models (including GPT, Claude, BERT, and LLaMA) are large-scale machine learning models trained on vast amounts of diverse data, and have been trained to be adaptable for a wide variety of use cases. Depending on the distribution of the training dataset, certain foundational models may perform better in some use cases than others. For instance, Claude Sonnet excels in coding tasks, while Claude Haiku is optimized for conversation-based problems.

(Fun fact: Interested in learning which foundational models work the best? Check out this [leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard)!)

Agents are advanced AI systems designed to automatically determine the best way to answer user questions. Powered by large language models (LLMs), agents act as the "hands and legs" while the foundational Large Language Models (such as Claude/BERT/LLaMA etc.) functions as the "brain." The primary role of agents is to solve tasks by utilizing various tools and APIs, ensuring that the solutions are accurate and efficient. Example of popular agents include Langchain, Llama Index, Bedrock Agents.

#### How do Agents work with Foundational Models?

Agents operate by understanding natural language requests and generating plans through methodologies like [Chain of Thought](https://www.datacamp.com/tutorial/chain-of-thought-prompting) and [ReACT (Reason and ACT)](https://www.promptingguide.ai/techniques/react), and lastly, [Return of Control](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-returncontrol.html) to user. This involves breaking down a problem, identifying the necessary steps, and executing a plan to achieve the task. Here's a detailed look at how agents function:

1. **Understanding the Request**: Agents interpret the user's request in natural language, making it easy for users to communicate their needs without technical jargon.
2. **Generating a Plan**:
   - **Chain of Thought**: The agent identifies and focuses on different parts of the problem sequentially.
   - **ReACT (Reason and ACT)**: The agent reasons through the problem and determines the best actions to take.
3. **Executing the Plan**:
   - **Step-by-Step Execution**: The agent follows a detailed plan to ensure accurate task completion.
   - **Resource Identification**: Agents determine the required resources, such as APIs, data sources, and tools.
   - **API Invocation**: The agent executes the plan by calling the necessary APIs.
   - **Error Handling**: If an obstacle is encountered, the agent attempts to overcome it by retrying or finding alternative solutions.
   - **Completion**: Once the task is completed, the agent returns the result to the user or system, effectively handing back control.

#### How are businesses today using Agents and Generative AI ?

Broadly, businesses today employ Agents in various ways to enhance their operations. Many leverage Agents to enable dynamic user interaction with their APIs, primarily through the creation of action groups that allow agents and LLMs to call pre-existing APIs. A notable example such as those like ecommerce, is transitioning from rule-based APIs to dynamic APIs powered by LLMs. On the backend, ecommerce teams are converting its APIs into a series of micro-services/Lambda functions, enabling the LLMs and their agents to call these functions dynamically.

Note: We are simplifying how businesses integrates LLMs. In reality, when the API search space is vast, additional strategies are required to navigate and manage this complexity effectively.

#### Evaluation of external tools - What is available?

Users can interact with Amazon Q's generative SQL capabilities in the Amazon Redshift Query Editor v2 to help with SQL statement generation based on prompts and database schema. To use this coding assistant effectively, users need to consistently use the defined names of database objects to avoid confusion and cause hallucinations within the LLM. This problem is not uncommon amongst generic AI-driven BI solution. Another BI solution include [Pyramid Analytics](https://www.pyramidanalytics.com/generative-bi/), that also require clear and direct instructions (and column names) to extract data correctly.

**\[Why would these solutions not work for the general data-related team?\]** The current solutions in the market either offer a subpar experience or fail to address our specific use case. Central data platform teams also tend not to prioritise Text-to-SQL use cases that apply across the whole organization. Additionally, to fully democratize the data that we have, users should not need to be overly specific about which table/column names they need (such as in the case of Amazon Q). Instead, users should be able to provide minimal information for the LLM to generate an accurate SQL query.

Thanks for reading,

😊Marcus

***<u markdown="span">Want to continue reading?</u>***

&lt;Part [#2](/writings/text2sql-part-2/) of this article available here and Part [#3](/writings/text2sql-part-3/) is available here.>
