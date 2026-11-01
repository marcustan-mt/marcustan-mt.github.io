---
title: "Large Language Model Application - Text2SQL (Part 3)"
subtitle: "Hyperparameter tuning, knowledge base construction, testing, and deployment"
category: "Blockers & Solutions"
tags: [llm, text2sql, hyperparameters, deployment, aws, bedrock]
order: 11
---

Missed earlier parts of this writeup? Part #1 available [here ](/writings/text2sql-part-1/). Part #2 available  [here](/writings/text2sql-part-2/).

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: Previously, we discussed about the problems that most data-related team face within the organization and also the technical architecture used. We will further elaborate on other aspects of the technical architecture!

</div>

## \[1\] Technical Architecture

![](/assets/img/writings/text2sql-part-3/01.png)

Recall that in the previous article, we briefly looked at the following architecture. The technical infrastructure that we will discuss in this article include: **(1)** the relevance of action groups, **(2)** importance of hyper parameters tuning, **(3)** ensuring consistent training and testing capabilities, and **(4)** latency. Additionally, we will discuss the limitations associated with these technical decisions.

## \[1\] Technical Design - Engineering and Science

### #1 Action groups: Do we need Lambda/micro-services for API triggering?

In the context of large language models (LLMs), action groups refer to a collection of related actions or operations that a model can perform to achieve a specific task, often involving complex or multi-step processes. For example, in the context of e-commerce businesses, after receiving a prompt from a user, the agent might be required to call the action group’s placeOrder API which will then generate a HTTP 200/400 etc. response. Action groups are typically used when tasks require a structured approach to manage and execute multiple actions efficiently. However, they may not be required in scenarios where the task is straightforward, with simple input-output relationships, or when the model’s capabilities are sufficient for single-step or direct responses without the need for structured task management. In the context of Text2SQL, our design decision is to maintain simplicity and avoid unnecessary complexity with Lambda/microservices, focusing on helping users generate functional SQL queries efficiently.

(Note: In the future, we might see this action group being more useful as it could help us invoke a Lambda API that triggers a simple dashboard building via Tableau. While this is useful, this is not a P0 development.)

### #2 Hyper Parameter Tuning - Balancing Creativity vs Accuracy

Like all machine learning models, hyper parameter tuning is essential to ensure our results are accurate. In the context of LLMs, tuning hyper parameters allow the model to explore the element of creativity, which can act as a double-edged sword. For example, allowing for creativity lead the model to find innovative ways to answer questions, but it can also result in hallucinations, where the model generates responses not grounded in its knowledge base. Key hyper parameters we can adjust include top-p, top-k, and temperature. Adjusting these values inherently modifies the final output layer of the deep learning model by altering the results of the logits. Each of these hyper parameters is further explained below:

**\[Top-p sampling\]** Top-p sampling is essentially a decoding strategy used in language models to generate text. It involves selecting the next word from the smallest possible set of words whose cumulative probability exceeds a specified threshold, p. Essentially, Top-p represents the Top P percentage of words that collectively capture the majority of the probability mass, ensuring the generated text is both relevant and diverse.

**\[Top-k sampling\]** Similar to Top-P, Top-K sampling is a decoding strategy used in language models to ensure that we select the K most probable words, where K is a predefined number. By limiting the choice to the top k words, the model avoids low-probability words that could lead to incoherent or irrelevant outputs. The difference between top P and top K hyper parameters are that top P allow for dynamic adjustments of the number of words considered for selection based on the cumulative probability threshold. The general rule of thumb to adjust top P versus top K are:

- **Task Complexity:** Use top-p sampling for complex and creative tasks where you want to ensure diversity and adaptability. Use top-k sampling for tasks requiring high relevance and coherence.
- **Model Confidence:** If your model is well-trained and you trust its probability distribution, top-k can be effective. If the model’s confidence varies significantly, top-p might be more appropriate.
- **Desired Diversity:** For generating diverse and less repetitive text, top-p is often better. For maintaining a narrow focus with less variation, top-k is preferable.

**\[Temperature\]** Logits are the raw scores produced by a neural network before the final layer. In the last layer, the softmax activation function converts these logits into probabilities for each word. The temperature parameter comes into play within the neural network's architecture by scaling the logits before applying the softmax function. This scaling controls the randomness of predictions, allowing the model to either focus on the highest probability words (providing more deterministic responses) or even out the probabilities across different words (yielding more creative responses). In simpler terms, the temperature setting allows for either creative or direct outputs.

Mathematically, the typical soft(arg)max function output in the deep learning model is defined as follows:

> $$\text{softargmax}(x_i) = \frac{e^{x_i}}{\sum_{i}^{j} e^{x_i}}$$

where Xi​ represents the logits of the model. To tune the temperature hyper parameter, we would divide the logits by the temperature value. This process is called temperature scaling and the equation becomes:

> $$\text{softargmax}(x_i) = \frac{e^{x_i/T}}{\sum_{i}^{j} e^{x_i/T}}$$

where T represents the value that we wish to scale the logit. When T > 1, it makes the distribution more uniform (increases randomness). When T &lt; 1, it makes the distribution more peaky (reduces randomness).

**\[Exact Similarity Search vs Approximate Nearest Neighbor (****[Model](https://aws.amazon.com/blogs/database/the-role-of-vector-datastores-in-generative-ai-applications/%20)****)\]** An algorithm worth calling out here is Approximate Nearest Neighbor (ANN) which is primarily used for efficient similarity search and retrieval tasks (especially when interacting with the knowledge base).

The approximate nearest neighbor (ANN) algorithm helps reduce complexity by avoiding the exhaustive search required in exact nearest neighbor methods. Instead of comparing every possible data point in a high-dimensional space, ANN algorithms quickly identify a subset of points that are likely to be the nearest neighbors. This significantly lowers computational costs, especially in large datasets, by trading off a small amount of accuracy for a substantial gain in speed and efficiency. ANN is particularly effective in high-dimensional spaces, where exact searches become computationally expensive and time-consuming. This changes the Big O Notation from O(N) to O(log n). This simplification in search algorithm allows the following “search” to be simplified:

- *Embedding-Based Search*: LLMs often represent text data as high-dimensional embeddings. ANN networks facilitate fast similarity searches within these embeddings, allowing the model to find similar sentences, paragraphs, or documents efficiently. This is crucial for applications like document retrieval, question answering, and recommendation systems.
- *Semantic Search/ Contextual Retrieval:* For tasks requiring semantic understanding, such as finding documents or text passages that are semantically similar to a given query, ANN networks enable efficient and scalable search operations. This is particularly useful in large-scale search engines and databases.

### #3 Training and Testing

To ensure our agent delivers quality responses, it's essential to have the right knowledge base for training and testing. This knowledge base must be up-to-date and regularly refreshed using APIs that exist within your orgnization. Specifically, we need to extract the following information to form our knowledge base: (1) **DDL: column data types and descriptions**, (2) **SQL pipeline details for each table**, and (3) **sample queries**.

**\[DDL: Column Data Type/ Descriptions\]** This approach involves the creation of comprehensive column-level metadata, including data types and detailed descriptions. By providing the language model with this enriched information about the data structure, we can enable it to more accurately interpret and process the query results.

*<u markdown="span">Why do we need this?</u>* My exploration with Bedrock has shown that the language model can occasionally stumble when navigating similar-looking column names, such as "hashed\_customer\_id" versus "customer\_id". To ensure the output queries generated by the LLM are accurate and reliable, we need to be explicit in defining the precise meaning and purpose of each column. Additionally, the data types of the columns are crucial - for instance, the LLM has been observed to add unnecessary "::date" conversions for date-related fields, introducing unnecessary complexity in the generated queries.

Another reason for column description is also to ensure that users do not have to specify the column names, which could be unintuitive for non-technical users. By providing description on each of the column, the LLM could then look for the relevant columns that best apply to the customer’s question.

By providing clear, unambiguous information about the column names, their semantics, and the underlying data types, we can help the LLM produce more accurate and efficient queries that align with the true structure and requirements of our data.

**\[SQL Pipeline of each of the table\]** This involves us pulling the SQL query used in pipelining into each of our respective tables/view on Redshift.

*<u markdown="span">Why do we need this?</u>* Our exploration with Bedrock has revealed that it does not always have complete awareness of the available values within each column, nor the upstream sources that feed into the different tables. Providing detailed pipeline metadata will give the language model a more comprehensive understanding of (1) the permissible values contained in each column, and (2) the origins of the data points from the upstream sources.

For example, when exploring the tables that I have in my knowledge base, I noticed that when asking the LLM to retrieve the number of "Active" customers, it incorrectly assumed this referred to other terms, which is not an accurate definition in the context of the data. However, after providing the language model with the pipeline query details, it was able to properly distinguish that "Active" customers represents a specific segment within the customer table.

**\[Sample Queries\]** This involves us providing the language model with sample queries that incorporate various filters and joins across the relevant tables.

*<u markdown="span">Why do we need this?</u>* By exposing the LLM to these more complex SQL constructs, we can help it better understand the relationships between the different data sources. Additionally, we should include the original question or business objective within the sample queries. This will enable the LLM to learn the associations between the column names, data values, and the intended purpose of the queries, strengthening its ability to generate accurate and meaningful SQL code in the future.

Additionally, the sample queries will be invaluable for future testing and evaluation of the language model's performance. To ensure unbiased and representative results, we should regularly rotate the sample queries used between training and testing purposes (similar to how Cross Validation is being done in ML models). This will allow us to prevent any biases in our testing results.

Once we have consolidated all these 3 types of knowledge base information, it will allow us to decide on our chunking strategy (and vector embedding strategy) for the knowledge base, as shown below:

![Knowledge base ingestion: new data lands in a data source (Amazon S3), is split into document chunks (fixed, none, or the 300-token default), embedded with an embeddings model (Amazon Titan), and stored in a vector store (OpenSearch Serverless, Pinecone or Redis).](/assets/img/writings/text2sql-part-3/chunking-strategy.png)

<p class="caption">Source: AWS</p>

At this stage, a key design decision made is to perform chunking only when the file size exceeds 8,192 tokens (the size limit for Claude Sonnet), which is approximately 30,000 characters. This approach ensures the model can capture the full context of each document or SQL file. If the file size exceeds this limit, we will then split the file into smaller segments, typically using semantic chunking to prevent sentences from being cut off mid-way through the document.

**\[Testing: How do we score our results?\]** There are various approaches to testing the output of our LLM. For instance, we can assess the level of hallucinations using tools like [DeepEval](https://github.com/confident-ai/deepeval), or evaluate response similarity with metrics such as [BLEU and ROUGE scores](https://cloud.google.com/translate/automl/docs/evaluate#:~:text=BLEU%20(BiLingual%20Evaluation%20Understudy)%20is,of%20high%20quality%20reference%20translations.). However, a broad review of literatures suggests that there is no one-size-fits-all solution for testing LLM responses. More importantly, we need a way to test our responses in a scalable manner.

Our design decision for testing the results centers on the primary purpose of this tool: enabling users to generate correct SQL queries that accurately extract the desired results. To achieve this, we’ll write specific questions for the LLM to generate SQL queries. Separately, we’ll create a set of correct SQL queries that the LLM is expected to produce. By getting the output data after inputting the SQL content, we can scalably determine how many of the LLM-generated queries match the correct ones, which will serve as a performance score for the LLM. Additionally, we’ll categorize our questions into three difficulty levels—Easy, Medium, and Hard—allowing us to better predict and analyze the LLM’s performance across different levels of complexity. In the event that our scores have dropped day-on-day, then we would review our list of new sample queries added into the knowledge base that is causing confusion within our LLM.

See below for an example of the workflow for testing our LLM capabilities:

[![Testing workflow: questions from a question bank are sent to Bedrock (Claude Sonnet), the generated SQL is run on Redshift, and the results are compared against the answer queries run on Redshift to generate test scores.](/assets/img/writings/text2sql-part-3/testing-workflow.png)](/assets/img/writings/text2sql-part-3/testing-workflow.png)

### #4 Latency

As with all applications, minimizing latency is a priority. To achieve this, we've made several design decisions in accordance to [AWS best practices](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-optimize-performance.html) to optimize our agent's performance: (1) maintaining a single knowledge base with multiple buckets for chunking/non-chunking purpose, (2) reducing the number of action groups and/or removing it altogether, (3) avoiding unnecessary requests for additional information from the user when data is insufficient, and (4) using the default orchestration template. The agent is currently hosted in a single AWS region, close to where we anticipate the majority of requests to originate. While we’re exploring the option of deploying the agent on a CDN like CloudFront to improve latency for users in other regions, this is not part of our immediate development roadmap.

Additionally, we anticipate that latency will increase slightly as we look at tuning hyper parameters such as top-P and top-K hyper parameters.

### #5 Limitations

**\[Technical Challenges Associated with all Generative AI Apps\]** Like all generative AI applications, this solution also faces challenges related to Large Language Models, including:

1. **Hallucinations**: Generative AI models can produce outputs that are factually incorrect or entirely fabricated, known as hallucinations. While this solution may also generate such hallucinations, we can mitigate them through effective prompt engineering, similar to the methods used by other production LLM applications, to minimize their occurrence.
2. **Interpretability and Explainability:** Generative models are often viewed as black boxes with outputs that are challenging to interpret or explain. In Bedrock, we can set up “traces” to track the steps of our solution, but this approach only supports post-mortem analysis and does not allow for real-time debugging during model execution.
3. **Accessing Multiple Foundational Models At the Same Time:**Accessing various foundational models (such as Titan or Claude) simultaneously can be challenging. For instance, there are valuable features in Claude Haiku that I would like to use with Claude Sonnet, but these features are not yet available in Sonnet.

**\[Limitations Specific to Bedrock Agents\]** Bedrock agents also face their specific limitations including:

1. **Blue green/canary deployment:** Software engineering best practices typically recommend using blue-green or canary deployments before fully launching change to an application. These approaches allow us to release the updated agent to a small subset of users, minimizing the impact if issues arise. However, assuming we make a change in our Bedrock agent, we will not be able to conduct any blue/green deployment and they must be deployed in their entirety to the entire user base in a single version. This is a limitation within Bedrock Agent and does not seem to have a long term solution in sight.
2. **Knowledge Base:** The knowledge base used by Bedrock Agents also only allows a maximum of 2 knowledge base per agent and each of the knowledge base can only have 1M files. It’s unlikely that this will be a major limitation for our use case.
3. **Throttling:** In general, throttling can occur even if the necessary limits have been set in place ([article](https://repost.aws/questions/QUyyY-nHcZSkekV7mmnngdaQ/throttlingexception-on-aws-bedrock-when-using-meta-llama3-70b-instruct-v1-0)). This is because there is a shared capacity pool used by multiple customers. During high demand periods, throttling may still happen despite having adequate limits. Individual accounts can be throttled below expected rates due to this shared capacity.

Thanks for reading,

😊Marcus
