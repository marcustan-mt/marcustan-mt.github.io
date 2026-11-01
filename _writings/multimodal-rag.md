---
title: "Exploring Multimodal RAG: Unlocking New Frontiers"
subtitle: "How multimodal embeddings enable RAG systems that work across text, images, and video"
category: "Blockers & Solutions"
tags: [llm, rag, multimodal, embeddings, vector-databases]
order: 16
---

(Note: Read [Text2SQL ](/writings/text2sql-part-1/) for background context on the Vanilla LLM/RAG approach)

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Summary**: Multimodal Retrieval-Augmented Generation (RAG) improves large language models (LLMs) by combining text, images, and videos, enabling uses like multilingual scripts, video insights, and visual customer service. It solves challenges of aligning and translating different data types using multimodal embeddings. With vector databases and indexing methods like KNN and HNSW, multimodal RAG allows fast and accurate search and retrieval, unlocking new possibilities.

</div>

Lately, I’ve been diving into some exciting topics and learning new things. One term I keep hearing about is **multimodal Retrieval-Augmented Generation (RAG)**. It seems to be a hot topic in the AI space, so I wanted to join the discussion and share what I’ve learned about how it works and why it’s worth the hype.

### **\[1\] Why Should We Care About Multimodal RAG?**

In one of my earlier posts, I discussed the concept of feeding textual knowledge bases into large language models (LLMs). This approach enhances a model’s ability to search, retrieve, and generate meaningful insights. But now, imagine going beyond just text. What if we could build knowledge bases from other modes, like images, videos, or even presentations? What new possibilities could that open up?

**Real-World Use Cases of Multimodal RAG**

Here are some compelling examples of how multimodal RAG could make a difference:

1. **PowerPoint Slides** Extract knowledge from slides to create scripts tailored to different audiences or translated into various languages.
2. **Video Content** With captions and transcripts, LLMs can retrieve specific information from videos. For example: *"Where did this event happen in the video?"*
3. **Customer Service** Customers can upload pictures—like a product issue—and receive meaningful responses, bridging visual inputs and textual outputs.
4. **Multimodal Agents** An agent could help you make a purchase. For instance, show a picture of a product, and the system identifies it, reasons through the request, and assists in placing an order.

### **\[2\] How Does It Work and What Are the Challenges?**

This all sounds exciting, but how does multimodal RAG actually work? And what challenges need to be overcome?

1. **Representation**
   - Learning how to represent multiple modalities efficiently to exploit complementary information without redundancy.
   - Combining data from heterogeneous sources (e.g., text, images, videos).
2. **Alignment**
   - Integrating information from different modalities by identifying direct relationships.
   - Example: Aligning an image and its caption so both convey the same meaning.
3. **Translation**
   - Mapping one modality to another, like converting an image into a textual description.
   - Relationships between modalities can be subjective or open-ended, requiring contextual understanding.

### \[3\] **The Key: Multimodal Embeddings**

The solution to these challenges lies in **multimodal embeddings**, which convert multimodal data (e.g., images, text) into a unified vector embedding space.

1. **Preserving Semantic Similarities** Semantic similarities between modalities, like an image of a cat and the word “cat,” are maintained in the shared embedding space.
2. **Ensuring Alignment** By mapping different modalities into the same embedding space, embeddings align relationships across modalities seamlessly.
3. **Facilitating Translation** Robust embeddings enable content translation between modalities, such as summarizing a video into text or describing an image with captions.

Embedding models, like **Titan**, further enhance this process by preserving semantic richness, aligning modalities, and enabling translation.

### **\[4\] Operational Framework of Multimodal RAG**

To operationalize a multimodal RAG system, three key components are critical:

1. **LLM Backbone** The LLM, such as **Claude 3** or **GPT Omni**, acts as the reasoning engine, handling understanding and generation tasks.
2. **Encoders** Specialized encoders preprocess and represent data for each modality (e.g., text, image, video).
   - **Image Encoders**:
     1. Split the image into patches.
     2. Process patches using linear projections.
     3. Add positional embeddings to retain spatial context.
3. **Adapter Modules (Projectors)** Adapter modules bridge the gap between modality-specific encoders and the LLM.
   - **Purpose**: Convert embeddings from each modality into the LLM’s text embedding space.
   - **How It Works**: Use the aligned features as prompts alongside text embeddings.
   - **Architecture**: Common designs include **MLPs** (Multi-Layer Perceptrons) or **attention mechanisms** for embedding transformation.

Importantly, there are also many options to select for each of those components!

![](/assets/img/writings/multimodal-rag/03.png)

If you’re looking to implement your own Multimodal RAG-based solution, it’s also important to consider the cost of implementing these 3 components from scratch vs leveraging on existing tools

![](/assets/img/writings/multimodal-rag/04.png)

### \[5\] I’m unfamiliar with adapter modules - how do I train these modules?

Training these modules typically involve you having:

1. **Text-Image Pairs**
   - Curate paired data (e.g., images with descriptions) to teach the adapter to align modalities effectively.
2. **Cosine Similarity and/or Contrastive Loss**
   - Once we have the text to image pair, the results of the adapter and the text embedding will be matched to maximize similarity between matching pairs (e.g., image and caption) while minimizing it for mismatched pairs.
   - Depending on how different the results are, we will feed this back into the model so that the adapter will be able to improve on the similarity with the text embedding on the next iteration.

![](/assets/img/writings/multimodal-rag/05.png)

### \[5\] Search and Retrieval on Multimodal RAG

In a Retrieval-Augmented Generation (RAG) system, retrieving relevant information is crucial, and search mechanisms are at the heart of this process. To efficiently manage multimodal data, search and retrieval are typically powered by vector databases. These databases store embeddings—representations of data in vector form—and enable fast, scalable retrieval.

**How to Search?**

The search process relies on comparing embeddings from various modalities, such as text, images, or videos. The most common methods for searching embeddings are:

1. **Euclidean Distance**  This is used for small-scale searches, measuring the straight-line similarity between vectors.
2. **Vector Databases** These databases allow embedding models to operate at scale, ensuring efficient and quick retrieval of embeddings from large datasets.

**Key Functionalities of Vector Databases**

Vector databases play an important role in operationalizing search and retrieval tasks, providing the following key functionalities:

- **Embedding Model Integration**: Use vector embeddings for real-world applications.
- **Quick Retrieval**: Rapidly retrieve embeddings from large datasets.
- **Indexing**: Organize embeddings to efficiently find similar vectors.

**Common Indexing Methods**

1. **KNN (K-Nearest Neighbors)**: Simple nearest-neighbor searches based on distance metrics.
2. **HNSW (Hierarchical Navigable Small World)**: A graph-based approach for approximate nearest neighbors.
3. **IVF (Inverted File Index)**: Clusters embeddings for quicker retrieval within relevant groups.
4. **ANN (Approximate Nearest Neighbors)**: Balances speed and accuracy for large-scale searches.

### \[6\] Putting it all together

Now that we are familiar with the key elements of a Multimodal RAG, it’s time to see how this looks like in practice! Refer to the diagram below, most parts should seem very intuitive at this stage! 😊

![](/assets/img/writings/multimodal-rag/06.png)

Thanks for reading,

😊Marcus
