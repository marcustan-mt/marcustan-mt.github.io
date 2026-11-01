---
title: "Improving LLM Accuracy is Hard"
subtitle: "Strategies for enhancing LLM application accuracy, with Text2SQL as a case study"
category: "Blockers & Solutions"
tags: [llm, accuracy, evaluation, rlhf, text2sql, rag]
order: 15
---

(Note: This deep dive explores how to enhance the accuracy of LLM applications, using [Text2SQL](/writings/text2sql-part-1/) as a case study to test and apply research findings.

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: Have you explored building LLM applications and end up scratching your head on how to improve he accuracy of LLM models? In this paper, we aim to do a literature review on the ways that the industry is conducting to improve the accuracy of LLM applications. Some of these includes LLM ensembling/LLM as a judge, Supervised Fine Tuning, RLHF. If these topic interests you, read on more to find out!

</div>

## \[1\] Problem statement - Improving Accuracy Is Hard

The emphasis on accuracy in LLM applications is an issue that is constantly raised by various teams/stakeholders; this prompted the following paper to consider the broader implications of maintaining high accuracy in general LLM applications. Ensuring precision during both the development phase ('training time') and in production ('run-time') is paramount, and is particularly important in scenarios where the target audience lacks specialized knowledge or where the stakes are high, such as in medical diagnoses or legal contexts. Inaccurate or "[hallucinated](https://lilianweng.github.io/posts/2024-07-07-hallucination/)" outputs can significantly undermine stakeholder trust, potentially deterring further use of the tool. To mitigate this, it is important for the LLM application to clearly communicate any limitations regarding accuracy to users, advising them to approach the generated results with caution whenever necessary.

Improving accuracy in LLM applications are challenging for several reasons:

- **Lack of a Unified Approach:** Unlike traditional machine learning, where hyperparameter tuning is a common practice, optimizing LLM’s accuracy is a relatively new and evolving field with no standardized methods. Research is divided on how best to improve accuracy in LLM projects. Some studies advocate tuning deep neural networks through [encoding](https://aclanthology.org/2021.emnlp-main.779.pdf)/[supervised fine tuning](https://toloka.ai/blog/supervised-fine-tuning/) (Scholak et al., 2021), while others suggest focusing on changing parameters to [in-context learning ](https://arxiv.org/pdf/2308.15363)(Gao et al., 2023). The choice of optimization strategy often depends on available resources. In practical scenarios, in-context learning is commonly relied upon, but this also raises questions such as: (1) What metrics should we use to evaluate the results of our model? (2) Where should we optimize on this results? (3) How should we optimize the results?
- **Challenges with In-Context Learning:** In-context learning outputs are fraught with issues that can easily impact accuracy. Here are 2 simple ones that can impact any LLM project (and definitely impact Text2SQL projects):
  - **Impact of Information Retrieval:** Research indicates that information retrieval can significantly affect evaluation results. Factors such as the [position of documents](https://arxiv.org/pdf/2307.03172) within a knowledge base have been shown to influence search and retrieval outcomes, similar to the recency/primacy effect observed in humans. A large number of documents, especially when key information is buried in the middle, can lead to poor performance. A notable example is voice assistants, which are transitioning from rule-based APIs to dynamic APIs powered by LLMs. When the knowledge base/API search space is vast, this can result in performance issues. In the Text2SQL context, this means that we should adequately test our knowledge base to identify if information retrieval is compromised with larger number of DDLs/SQL queries.
  - **Syntactical Sensitivity:** Simple syntactical changes can drastically alter results. As highlighted by [Anthropic](https://www.anthropic.com/news/evaluating-ai-systems), during MMLU evaluations, they discovered that even minor changes in syntax can result in different responses from the LLM, meaning that small adjustments by users can lead to completely different answers from the model. In the Text2SQL context, this also means that simple changes in words from our users can easily impact results from how the model generates outputs.

To address this, this paper will review existing literature and evaluate existing approaches to improve accuracy on LLM applications, and will specifically focus on Text2SQL as a case study to assess these methods.

**How does a typical Text2SQL application look?**

![](/assets/img/writings/improving-llm-accuracy/01.png)

Before reviewing the literature, it’s important to understand the typical architecture of a Text2SQL application to identify where and how fine-tuning can be applied. Most of today’s applications share a similar structure with three key components: **(1)** a user interface for receiving inputs, **(2)** a knowledge base with vector embeddings for search and retrieval, and **(3)** a foundational model that aids in summarization. The architecture below illustrates this common framework.

## \[2\] Literature Review

In this section, we will review literature on existing industry best practices and research papers to explore how we can integrate these insights into our efforts to improve the generic LLM-based applications. We’ll focus on three key areas: **(1)** Metrics: Identifying the available metrics to measure LLM performance and **(2)** Evaluators and Enhancers to LLM Accuracy: Understanding industry best practices aimed at evaluating/enhancing accuracy **(3)** Synthesizing to Text2SQL: Formulating key design changes that we can experiment.

#### \[#1 Metrics\]

In this section, we will discuss metrics from different perspectives—both at **(a.)** the overall LLM level and **(b.)** within the search and retrieval component within the knowledge base—and explore how these metrics are relevant to any RAG-based LLM application such as Text2SQL.

<u markdown="span">1.1 Metrics on an Overall LLM level</u>

From an overall LLM perspective, numerous papers, libraries, and frameworks have been developed to evaluate LLMs, which can sometimes feel overwhelming (54 metrics from Hugging Face; and even more for [task-based metrics](https://huggingface.co/docs/leaderboards/en/open_llm_leaderboard/about).). With so many metrics to choose from, it can be challenging to decide which ones to focus on. Amidst this complexity, I found a particularly useful framework below ([Yan, 2024](https://eugeneyan.com/writing/llm-evaluators/)) that helps in streamlining high-level metrics essential for evaluating almost all LLM applications.

As a summary of the metrics highlighted in the chart above:

<div class="columns" markdown="1">

<div class="column" markdown="1">

[Precision](https://en.wikipedia.org/wiki/Precision_and_recall) =

$$
\frac{\text{True Positives}}{\text{True Positives} + \text{False Positives}}
$$

</div>

<div class="column" markdown="1">

[Recall](https://en.wikipedia.org/wiki/Precision_and_recall)

$$
\frac{\text{True Positives}}{\text{True Positives} + \text{False Negatives}}
$$

</div>

</div>

<div class="columns" markdown="1">

<div class="column" markdown="1">

**Interpretation**: High precision indicates that the model makes few false positive predictions. It's useful when the cost of false positives is high.

</div>

<div class="column" markdown="1">

**Interpretation:** High recall indicates that the model captures most of the actual positive cases.

</div>

</div>

<div class="columns" markdown="1">

<div class="column" markdown="1">

[Spearman Rho](https://en.wikipedia.org/wiki/Spearman%27s_rank_correlation_coefficient):

$$
\rho = 1 - \frac{6 \sum d_i^2}{n(n^2 - 1)}
$$

</div>

<div class="column" markdown="1">

[Cohen’s Kappa](https://en.wikipedia.org/wiki/Cohen%27s_kappa):

$$
\kappa = \frac{P(A) - P(E)}{1 - P(E)}
$$

</div>

</div>

<div class="columns" markdown="1">

<div class="column" markdown="1">

**Definition**: Spearman's rho measures the strength and direction of the monotonic relationship between two variables. It is based on the ranked values of the data rather than the raw data itself.

</div>

<div class="column" markdown="1">

**Definition**: Cohen's Kappa is a metric that measures the agreement between two raters (or between the model and the ground truth) beyond what would be expected by chance.

</div>

</div>

<div class="columns" markdown="1">

<div class="column" markdown="1">

**Interpretation:**

- A rho of +1 indicates a perfect positive rank correlation.
- A rho of -1 indicates a perfect negative rank correlation.
- A rho of 0 indicates no correlation.

</div>

<div class="column" markdown="1">

**Interpretation**: Cohen's Kappa accounts for the agreement that might occur by chance, providing a more nuanced measure of agreement than simple accuracy. A value of 1 indicates perfect agreement, while a value of 0 indicates no more agreement than would be expected by chance. Negative values can occur if there is less agreement than would be expected by chance.

</div>

</div>

[Kendall’s Tau](https://en.wikipedia.org/wiki/Kendall_rank_correlation_coefficient):

$$
\tau = \frac{C - D}{\sqrt{(C + D + T_1)(C + D + T_2)}}
$$

**Definition:** Kendall's Tau is another measure of correlation that assesses the strength and direction of association between two variables, focusing on the concordance and discordance between pairs of ranks.

**Interpretation:**

- A tau of +1 indicates a perfect positive rank correlation.
- A tau of -1 indicates a perfect negative rank correlation.
- A tau of 0 indicates no correlation.

<u markdown="span">1.2 Metrics for a Text2SQL</u>

The metrics highlighted above are broad LLM metrics that are helpful for evaluating the LLM as a whole. Specifically for text-to-SQL tasks, [Xie et al., 2024](https://arxiv.org/html/2402.10671v1#bib.bib8) pointed out that most projects rely on two common evaluation metrics: **(1)** Exact Match Accuracy (EM), which requires the predicted SQL to match the correct SQL exactly, and **(2)** Execution Accuracy (EX), which assesses the correctness of the execution result of the predicted SQL. Since multiple valid SQL queries can exist for the same question, EM may not accurately reflect the effectiveness of the prediction. Therefore, EX should be used as the primary evaluation metric of the final output in a Text2SQL project.

<u markdown="span">1.3 Metrics for a Knowledge Base</u>

RAG (Retrieval-Augmented Generation) systems, such as Text2SQL, is only as effective as the relevance and density of the retrieved documents ([Yan et al., 2024](https://applied-llms.org/)).

**Relevance** measures whether an LLM output is able to address how well a retrieved document or set of documents meets the information need of the user. Detailed explanation on Relevance from the context of information retrieval is available [here](https://en.wikipedia.org/wiki/Relevance_(information_retrieval)#:~:text=In%20information%20science%20and%20information,or%20novelty%20of%20the%20result.). **Information density** is another important consideration. When two documents are equally relevant, the more concise and focused document should be preferred. For example, in the context of movie reviews, although both a movie transcript and user reviews might be broadly relevant, top-rated reviews and editorial reviews typically contain more concentrated information.

Both of these are typically measured using ranking metrics such as [Mean Reciprocal Rank (MRR)](https://en.wikipedia.org/wiki/Mean_reciprocal_rank) and [Normalized Discounted Cumulative Gain (NDCG)](https://en.wikipedia.org/wiki/Discounted_cumulative_gain) \[metric detailed explanation in response [here](https://stackoverflow.com/questions/9468151/how-to-show-that-ndcg-score-is-significant)\]. MRR measures how well the system places the first relevant result in a ranked list, while NDCG evaluates the relevance of all results and their positions. These metrics help determine how effectively the system ranks relevant documents higher and irrelevant documents lower, and are crucial metrics used today in evaluating knowledge bases.

#### \[#2 Evaluators/Enhancers\]

In this section, we will explore the concepts commonly used to evaluate LLM applications and examine how industry research has leveraged them to enhance LLM accuracy. We group these 2 topics together because the methods used to measure accuracy at scale are occasionally a variant of the same techniques employed to improve it. We’ll discuss 3 techniques that are used today: (1) LLM-as-a-Judge/ LLM Ensembles, (2) Workflow-based improvements, (3) RLHF/Supervised Fine Tuning

<u markdown="span">2.1 LLM-as-a-Judge/LLM Ensembles</u>

*<u markdown="span">Evaluators</u>*

LLM-evaluators, also known as “LLM-as-a-Judge,” are large language models (LLMs) used to assess the quality of another LLM’s response to an instruction or query. Their growing adoption is driven by the increasing complexity and open-ended nature of tasks that LLMs can now handle, such as long-form summarization, translation, and multi-turn dialogue ([Zheng et al,. 2023](https://arxiv.org/abs/2306.05685)). Traditional evaluation methods, which rely on n-grams, semantic similarity, or gold references, have become less effective in distinguishing between good and bad responses. While human evaluation or fine-tuned, task-specific evaluators are alternatives, they require substantial effort and high-quality labeled data, making them difficult to scale. This concept of using LLM as an evaluator is not new as evident by the multiple research papers released between a 3-month timeframe from May-July 2024 ([Huang et al., 2024](https://arxiv.org/abs/2403.02839), [Bavaresco et al., 2024](https://arxiv.org/abs/2403.02839), [Thakur et al., 2024](https://doi.org/10.48550/arXiv.2406.12624), Verga et al., 2024 )

In [Zheng et al,. 2023](https://arxiv.org/abs/2306.05685)’s paper, they propose three variations of the LLM-as-a-Judge framework, which can be implemented either independently or in combination:

- **Pairwise Comparison**: The LLM judge is presented with a question and two answers, tasked with determining which one is better or declaring a tie. *Limitation*: pairwise comparison may struggle with scalability as the number of possible pairs increases quadratically with more participants.
- **Single Answer Grading**: Alternatively, the LLM judge assigns a score to a single answer directly. *Limitation*: Single answer grading might fail to capture subtle differences between specific pairs and can produce unstable results, as absolute scores are likely to fluctuate more than relative pairwise evaluations if the judge model changes.
- **Reference-Guided Grading**: In certain cases, it may be beneficial to provide a reference solution.

See appendices for sample examples used during the study.

*<u markdown="span">Enhancers</u>*

Similarly, just as multiple LLMs can be used to evaluate one another, ensemble learning can also be applied by combining multiple LLMs to generate improved responses. In traditional machine learning, techniques like bagging and boosting are used to enhance the performance of decision trees. This approach has proven effective across various deep learning applications as well, from NLP ([Ravaut et al., 2022](https://aclanthology.org/2022.emnlp-main.581/)) to computer vision ([Izacard and Grave, 2021](https://aclanthology.org/2021.eacl-main.74.pdf)), leading to better overall accuracy.

Jiang et al. (2023) was one of the many papers that tried ensembling LLM responses together. They introduced LLM-BLENDER, an ensembling framework designed to leverage the strengths of multiple open-source large language models (LLMs) for consistently superior performance. The framework features two modules: PAIRRANKER and GENFUSER. PAIRRANKER employs a pairwise comparison method with cross-attention encoders to identify and select the better candidate among outputs. GENFUSER then combines the top-ranked candidates to enhance the final output by harnessing their strengths and addressing their weaknesses. LLM-BLENDER demonstrated significant performance improvements over individual LLMs and baseline methods across various metrics (see below).

*<u markdown="span">Pros and Cons of LLM-as-a-Judge/LLM Ensembles</u>*

**\[Advantages of Using LLM-as-a-Judge/LLM Ensembles\]** LLM-as-a-Judge offers two significant advantages: scalability and explainability. It reduces the need for human involvement, enabling scalable benchmarks where trace can be added for explainability.

**\[Limitations of LLM-as-a-Judge/ LLM Ensembles\]** While multiple LLMs can offer many benefits in evaluations and enhancing accuracy, they are also subjected to 3 key problems:

- **LLM Ensembles Limitation: Time Complexity -** Jiang et al. (2023) highlight that managing multiple models presents significant challenges due to time complexity issues, with a complexity of O(n²) that can be computationally burdensome. Although there are methods to improve time complexity, increasing the number of models generally means that achieving higher accuracy will come at the cost of longer processing times.
- **LLM-as-a-Judge: Position Bias/Verbiosity Bias/Self Enhancement Bias**As [Zheng et al,. 2023](https://arxiv.org/abs/2306.05685) has highlighted, leveraging LLM to validate results have been shown to have some issues. For example, LLMs have been shown to have a preference for certain positions over others—a bias that is not unique to our context and has been observed in human decision-making (Table 2 below). Additionally, LLMs as Judge have also been shown to have Verbiosity Bias which refers to their tendency to favor longer, more verbose responses over shorter, clearer ones, even when the longer responses are not of higher quality (Table 3). Lastly, LLM as Judge have also been shown to have Self Enhancement Bias which is used to describe the possibility that LLM judges may favor answers generated by the same model (Table 4).

<u markdown="span">2.2 Improving Accuracy Through Workflow Decomposition and Prompting (Accuracy Enhancers only, no Evaluators)</u>

*<u markdown="span">Enhancers</u>*

Earlier papers suggest that blindly improving LLM through ensembling might not always yield the most optimal approach. There is potential to optimize workflows, particularly for specific tasks like text-to-SQL. A more targeted approach involves breaking down the problem into smaller, manageable components.

**\[Workflow Decomposition Methodology #1: DIN-SQL\]** This strategy is exemplified by DIN-SQL, introduced by [Pourreza and Rafiei (2023)](https://papers.nips.cc/paper_files/paper/2023/file/72223cc66f63ca1aa59edaec1b3670e6-Paper-Conference.pdf), which employs multi-step decomposition and self-correction to enhance the performance of context-based learning methods for text-to-SQL tasks. Specifically, the study addresses this by breaking down the text-to-SQL problem into smaller sub-tasks, including **(1) Schema Linking Module** - Creating a prompt based module that helps with identifying the correct schema based on the user’s questions, **(2) Classification and Decomposition Module** - Breaking down joins into “easy”, “non-nested complex” and “nested complex classes”, as most of Text2SQL projects fail at conducting joins perfectly, **(3) SQL Generation Module** - Depending on the class generated in the earlier module, this module would provide further prompts for the earlier module on how they should conduct their SQL generation, **(4) Self Correction Module** - Generated SQL could sometime miss or have redundant keywords such as DESC, DISTINCT and Aggregation functions, and this module aims to resolve this through providing explicit prompting.

Interestingly, breaking down a larger problem into smaller sub-tasks has been shown to significantly improve performance. By feeding the solutions of these sub-tasks into large language models (LLMs), the study achieved a notable increase in accuracy, surpassing previous state-of-the-art results. Specifically, execution accuracy was raised from 79.9% to 85.3% on the Spider dataset, demonstrating the effectiveness of this approach.

**\[Workflow Decomposition Methodology #2: DEA-SQL\]** In 2024, new methodologies have been developed to advance the workflow decomposition approach. DEA-SQL is one such method, designed to address limitations in the DIN-SQL approach, which lacked targeted steps for specific error types and constrained the expansion of LLMs' problem-solving capabilities. Additionally, DEA-SQL improves upon the fixed few-shot learning mechanism of DIN-SQL, enhancing the adaptability and generalizability of LLMs [(Xie et al., 2024)](https://arxiv.org/html/2402.10671v1#bib.bib18).

The framework is structured into five key sub-modules designed to optimize performance and resource usage. The **Information Determination** module enhances focus by reducing interference through a two-stage process. The **Classification & Hint** module tackles various problems that simple prompts alone cannot address. For SQL generation, the **Few-Shot SQL Generation** module leverages question template retrieval. To refine accuracy, the **Self-Correcting** module summarizes and corrects errors. Lastly, the **Active Learning** module builds on error cases to expand the model’s capabilities. Notably, the framework minimizes the need for few-shot examples, utilizing zero-shot approaches in the field filtering and self-correction steps. The SQL generation module notably surpasses existing few-shot-based methods even in a zero-shot scenario. This new approach is said to outperform the previous DEA-SQL approach by 2-3 percentage points using the [Spider dataset](https://yale-lily.github.io/spider).

*<u markdown="span">Pros and Cons of Workflow Decomposition</u>*

**\[Advantages\]** The decomposition workflow enhances performance by breaking down tasks, which can lead to better results in text-to-SQL generation. Additionally, the method accommodates different problem types and can adapt to various requirements through its modular approach.

**\[Limitations of Workflow Decomposition methods\]**

1. **Cost Issues:** Using LLMs with a decomposition workflow may lead to increased costs and latency compared to zero-shot methods, requiring a balance between performance and expenses.
2. **Instability:** The probabilistic nature of LLMs have been found to cause inconsistencies in results, especially if each foundational model used in each module is different. This inherent instability may affect the reliability of text-to-SQL outputs, suggesting the need for more deterministic generation approaches in future work.

<u markdown="span">2.3 Improving LLM Accuracy Through RLHF/Supervised Fine Tuning (Accuracy Enhancers only, no Evaluators)</u>

**\[RLHF and SFT\]** To broadly enhance the accuracy of LLM applications, one of the most well-known methodologies are Reinforcement Learning from Human Feedback (RLHF) and Supervised Fine-Tuning (SFT). As LLMs are pre-trained on vast, diverse datasets, this leads to issues with dataset quality and a mismatch between the models' primary objective of token prediction and the goal of being helpful and safe for users. As a result, LLMs could produce outputs that were untruthful, toxic, or otherwise misaligned with user intent. To address this, Reinforcement Learning from Human Feedback (RLHF) were initially employed to align LLMs with user intentions by fine-tuning them with human feedback. This technique uses human preferences as a reward signal to fine-tune our models.

OpenAI's InstructGPT was among the pioneering large language models (LLMs) to utilize Reinforcement Learning from Human Feedback (RLHF), enhancing GPT-3 to GPT-4 ([Ouyang et al., 2022](https://arxiv.org/pdf/2203.02155)). The development of InstructGPT began with the creation of human-labelled datasets of written examples of desired responses to various prompts. This dataset was then subsequently used to train the language models through SFT (see picture below for detailed explanation on the datasets used). There were several promising results that we observed from InstructGPT such as **(1) Preferred choice of model with labelers:** Labelers consistently prefer outputs from the 1.3B parameter InstructGPT model over those from the 175B GPT-3, with InstructGPT being favored 85% of the time compared to GPT-3, **(2) Better performance on Truthful Q&A:** InstructGPT also demonstrates better performance on the TruthfulQA benchmark, generating truthful answers about twice as often as GPT-3 and reducing hallucinations in closed-domain tasks by 21% compared to GPT-3's 41% **(3) Low bias with reduced toxic outputs:** InstructGPT shows a 25% reduction in toxic outputs compared to GPT-3, it does not significantly improve bias.

**\[RLAIF and SFT\]** Since then, many other researchers have also conducted their supervised fine tunings through RLHF (such as[ Anthropic](https://arxiv.org/pdf/2204.05862), or variations such as [online RLHF](https://arxiv.org/pdf/2405.07863)). Today, this field has expanded into RLAIF, or otherwise known as Reinforcement Learning from AI Feedback framework, which was introduced to combat the high costs associated with obtaining human preference datasets. LLM capabilities are utilized to collect more AI preference data, thereby improving LLM alignment. Conceptually, this is very similar to our earlier discussion on using LLM-as-a-Judge; the only difference in this case is that instead of simply evaluating the existing model, this is then feedbacked into the LLM which then creates a new model. RLAIF has shown promising results - [Anthropic](https://arxiv.org/pdf/2212.08073) & [Google](https://arxiv.org/pdf/2309.00267) both noted that leveraging RLAIF with the Chain of Thought Framework to identify potential harms resulted in an improvement in harmlessness and helpfulness scores improving. For more details on RLAIF, refer to the comprehensive survey of LLM alignment techniques written by [Wang et al., 2024](https://arxiv.org/pdf/2407.16216).

*<u markdown="span">Pros and Cons of RLHF with Supervised Fine Tuning</u>*

**\[Advantages\]** The combination of supervised fine-tuning with RLHF models has shown great potential, as it directly incorporates feedback from labeled data through RLHF and backpropagates it through the models. This approach has yielded promising results, as demonstrated by InstructGPT and other GPT variants, which have achieved notable success on metrics such as “harmfulness“ and “harmlessness“.

**\[Limitations of RLHF with Supervised Fine Tuning\]**

1. **Scalability and Cost:** Training with RLHF is resource-intensive, requiring large amounts of human-labeled data and computational power. The process of collecting high-quality human feedback and running RL algorithms can be expensive and time-consuming.
2. **Bias in Human Feedback (which could be incorrect):** Human feedback is inherently subjective and can introduce biases into the model. If the feedback is not diverse or representative of a broader population, the model may learn and reinforce biased or skewed behaviors. On the opposite spectrum, the model could also learn incorrect answers and assume that those are correct (such as in the case of non-technical folks using Text2SQL products).
3. **Inapplicability to Constantly Changing Data:** For dataset that is constantly changing, SFT and RLHF will not be the best approach simply because of the time and compute resources it takes to conduct backpropagate through the Deep Learning models powering foundational models.

#### \[#3 Synthesizing\]

In summary, improving LLM applications involves several approaches, including developing effective workflows, employing Supervised Fine-Tuning (SFT) with Reinforcement Learning from Human Feedback (RLHF), and using LLM blending for evaluation. Key metrics, such as nDCG for knowledge base retrieval and EX for accuracy, are essential for further assessment to enhance precision. In the context of Text2SQL, these findings align with recent research surveys ([Shi et al., 2024](https://arxiv.org/pdf/2407.15186)). The table below will consolidate these insights and explore their application through experimentation using Text2SQL as a case study.

<div class="table-wrap">
<table>
  <tr><td><strong>Metrics Used</strong></td><td><strong>Purpose</strong></td><td></td><td><strong>Enhancement Methodology</strong></td><td><strong>Possible Way to Improve Accuracy?</strong></td></tr>
  <tr><td>Execution Accuracy</td><td>Overall Text2SQL accuracy</td><td></td><td>LLM Ensemble</td><td>Yes</td></tr>
  <tr><td>Precision/Recall</td><td>Overall Text2SQL accuracy</td><td></td><td>RLHF</td><td>Yes</td></tr>
  <tr><td>nDCG/MRR</td><td>Knowledge Base Retrieval</td><td></td><td>Workflow Decomposition Methods</td><td>Yes</td></tr>
  <tr><td></td><td></td><td></td><td></td><td></td></tr>
</table>
</div>

Thanks for reading,

😊Marcus

**<u markdown="span">References</u>**

Bavaresco, Anna, et al. *LLMs Instead of Human Judges? A Large Scale Empirical Study across 20 NLP Evaluation Tasks*. arXiv:2406.18403, arXiv, 26 June 2024. *arXiv.org*, [https://doi.org/10.48550/arXiv.2406.18403](https://doi.org/10.48550/arXiv.2406.18403).

Dawei Gao, Haibin Wang, Yaliang Li, Xiuyu Sun, Yichen Qian, Bolin Ding, and Jingren Zhou. 2023. Text-to-sql empowered by large language models: A benchmark evaluation.*arXiv preprint arXiv:2308.15363*.

Gautier Izacard and Edouard Grave. 2021. [Leveraging Passage Retrieval with Generative Models for Open Domain Question Answering](https://aclanthology.org/2021.eacl-main.74). In *Proceedings of the 16th Conference of the European Chapter of the Association for Computational Linguistics: Main Volume*, pages 874–880, Online. Association for Computational Linguistics.

Hanze Dong, Wei Xiong, Bo Pang, Haoxiang Wang, Han Zhao, Yingbo Zhou, Nan Jiang, Doyen Sahoo, Caiming Xiong, and Tong Zhang. Rlhf workflow: From reward modeling to online rlhf, 2024.

Huang, Hui, et al. *On the Limitations of Fine-Tuned Judge Models for LLM Evaluation*. arXiv:2403.02839, arXiv, 17 June 2024. *arXiv.org*, [https://doi.org/10.48550/arXiv.2403.02839](https://doi.org/10.48550/arXiv.2403.02839).

Long Ouyang, Jeff Wu, Xu Jiang, Diogo Almeida, Carroll L. Wainwright, Pamela Mishkin, Chong Zhang, Sandhini Agarwal, Katarina Slama, Alex Ray, John Schulman, Jacob Hilton, Fraser Kelton, Luke E. Miller, Maddie Simens, Amanda Askell, Peter Welinder, Paul Francis Christiano, Jan Leike, and Ryan J. Lowe. 2022. Training language models to follow instructions with human feedback. ArXiv preprint, abs/2203.02155.

Mathieu Ravaut, Shafiq Joty, and Nancy Chen. 2022b. Towards summary candidates fusion. In Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing, pages 8488–8504, Abu Dhabi, United Arab Emirates. Association for Computational Linguistics.

Thakur, Aman Singh, et al. *Judging the Judges: Evaluating Alignment and Vulnerabilities in LLMs-as-Judges*. arXiv:2406.12624, arXiv, 1 July 2024. *arXiv.org*, [https://doi.org/10.48550/arXiv.2406.12624](https://doi.org/10.48550/arXiv.2406.12624).

Torsten Scholak, Nathan Schucher, and Dzmitry Bahdanau. 2021.Picard: Parsing incrementally for constrained auto-regressive decoding from language models.

Verga, Pat, et al. *Replacing Judges with Juries: Evaluating LLM Generations with a Panel of Diverse Models*. arXiv:2404.18796, arXiv, 1 May 2024. *arXiv.org*, [https://doi.org/10.48550/arXiv.2404.18796](https://doi.org/10.48550/arXiv.2404.18796).

Yan, Eugene, Bryan Bischof, Charles Frye, Hamel Husain, Jason Liu, and Shreya Shankar. 2024. ‘Applied LLMs - What We’ve Learned From A Year of Building with LLMs’. Applied LLMs. 8 June 2024. https://applied-llms.org/.

Yan, Ziyou. (Aug 2024). Evaluating the Effectiveness of LLM-Evaluators (aka LLM-as-Judge). eugeneyan.com. [https://eugeneyan.com/writing/llm-evaluators/](https://eugeneyan.com/writing/llm-evaluators/).

Zheng, Lianmin, et al. *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*. arXiv:2306.05685, arXiv, 23 Dec. 2023. *arXiv.org*, [https://doi.org/10.48550/arXiv.2306.05685](https://doi.org/10.48550/arXiv.2306.05685).
