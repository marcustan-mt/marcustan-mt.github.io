---
title: "The Early-Career Workforce of the Future: How AI Is Shaping the Way They Think, and How to Tell Who Uses It Well"
subtitle: "What 32 studies say about LLMs and students' critical thinking, memory and confidence, and what it means for how we hire, train and teach"
category: "AI Transformation"
tags: [ai-adoption, future-of-work, education, cognitive-science, llm]
order: 18
---

*Adapted from a literature review I wrote in April 2025 on how large language models shape the cognitive abilities of students: the people who will make up the early-career workforce of the next few years.*

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> **Abstract**: This literature review explores the impact of Large Language Models (LLMs) on key cognitive abilities in educational contexts, with a focus on critical thinking, memory, and cognitive biases. As LLMs become increasingly integrated into student learning, this study investigates whether they support analytical reasoning or contribute to over-reliance on AI-generated content. To conduct this analysis, the Rapid Assessment and Appraisal Methodology (RAAM) was used to systematically synthesize findings from 32 studies, reports and seminal works across multiple disciplines. The review is grounded in cognitive science theories, including Herbert Simon’s concept of bounded rationality (satisficing), the theory of selective perception (biases), Michael Tomasello’s work on learning and bias, and Paul Thagard’s Computational-Representational Understanding of Mind (CRUM) framework. Findings suggest that when LLMs are leveraged to increase rather than reduce cognitive load, they can promote the development of critical thinking and memory. However, users often exhibit a selective bias known as the illusion of perceived knowledge, which can lead to an overestimation of their understanding. These insights carry significant implications for students, educators, policymakers, and organizations as they navigate the effective integration of LLMs into educational and professional settings.

</div>

*Index Terms: cognitive science, large language models, education, CRUM, bounded rationality, critical thinking, bias, memory*

## I. Introduction

The students using large language models today are the early-career workforce of the next few years, and they are adopting these tools faster than anyone: in a survey of over 300 secondary students, 70% reported using LLMs (an even higher rate than among young adults) with consistent use from grades 7 to 12 and across subjects, 57% finding them helpful for writing and 43% using them for math and STEM [[1]](#ref-1) (Figure 1). Research has followed, with over 50 studies on tools like ChatGPT in education in 2023 alone [[8]](#ref-8), raising concerns about misinformation, performance gaps and over-reliance. This review therefore asks how LLMs influence students' critical thinking, memory and cognitive biases such as trust and overconfidence, and how educators, policymakers and employers should respond. It answers through the lens of cognitive science: Cognitive Load Theory [[16]](#ref-16) suggests LLMs can help by removing unnecessary mental strain, while Constructivist Learning Theory [[17]](#ref-17) warns that bypassing analysis and synthesis hinders deep learning; Herbert Simon's bounded rationality [[14]](#ref-14) explains why students may "satisfice" with good-enough AI answers; Michael Tomasello's work on cultural learning [[15]](#ref-15) suggests they may absorb the biases embedded in AI-generated content; and Paul Thagard's Computational-Representational Understanding of Mind (CRUM) [[13]](#ref-13) frames how these tools reshape the way students allocate their limited mental resources.

[![Figure 1: Students usage of LLMs in school](/assets/img/writings/early-career-workforce-ai/fig1.png)](/assets/img/writings/early-career-workforce-ai/fig1.png)

<p class="caption">Fig. 1. Students usage of LLMs in school. <a href="#ref-1">[1]</a></p>

## II. Literature Review Design

This review followed the Rapid Assessment and Appraisal Methodology (RAAM) [[18]](#ref-18), a streamlined approach that prioritizes speed, relevance and a systematic way of gathering evidence. Its scope was the intersection of LLMs and education, focusing on three cognitive abilities: memory, critical thinking and bias. Scholarly articles, books and empirical studies from the past 15 years were included, while papers on improving LLM accuracy or reducing hallucinations, and opinion pieces without empirical or statistical evidence, were excluded. Sources were searched across Google Scholar, arXiv, SSRN, Springer and SAGE Journals (prioritizing arXiv, SSRN and SAGE for their social-science focus) using terms such as "LLMs", "student cognitive abilities" and "critical thinking of students". Abstracts were then screened for relevance, deliberately favouring a diverse mix of contexts (developing vs developed countries, high school vs undergraduates, engineering vs business students), which surfaced four themes: how students and educators use LLMs [[1]](#ref-1) [[6]](#ref-6) [[7]](#ref-7) [[8]](#ref-8) [[11]](#ref-11); cognitive arguments for integrating LLMs into education [[2]](#ref-2) [[6]](#ref-6) [[7]](#ref-7) [[9]](#ref-9) [[10]](#ref-10) [[19]](#ref-19) [[20]](#ref-20) [[21]](#ref-21) [[22]](#ref-22); cognitive arguments against it [[2]](#ref-2) [[4]](#ref-4) [[6]](#ref-6) [[8]](#ref-8) [[10]](#ref-10); and practical strategies for using LLMs to strengthen cognition [[1]](#ref-1) [[2]](#ref-2) [[3]](#ref-3) [[4]](#ref-4) [[5]](#ref-5) [[6]](#ref-6) [[7]](#ref-7) [[8]](#ref-8) [[9]](#ref-9) [[12]](#ref-12). Each shortlisted paper was then reviewed in full, with emphasis on methodological and statistical rigor, and studies were cross-compared, including their stated limitations, to identify inconsistencies and gaps.

## III. Results

The findings from the literature review can be organized into four key themes: (1) how students and educators are using LLMs for teaching and learning, (2) the (positive/negative) impact of LLMs on critical thinking, (3) their (positive/negative) influence on cognitive bias and user confidence, and (4) their (positive/negative) effects on memory and knowledge retention. Each theme will be explored in detail in the following sections.

### A. LLM Usage in Educational Settings: Foundations for Understanding Cognitive Effects

Before delving into the cognitive science dimensions, it is important to first establish how LLMs are currently being used in educational contexts. Understanding the specific use cases provides essential context for assessing their impact on students’ cognitive abilities.

**1) Assignment Answering:** Recent studies have highlighted a range of ways in which students are leveraging LLMs to answer assignment questions. According to Kumar et al. (2024), student interactions with LLMs in assignment scenarios generally fall into four categories: (1) verbatim use of generated answers, (2) rewording of assignment questions, (3) unrelated initial inquiries, and (4) initial conceptual clarification [[6]](#ref-6) (Figure 2). Notably, 42% of students were found to rely on either verbatim responses or reworded questions, suggesting a tendency among a significant portion of students to opt for low cognitive-load strategies to "game the system" rather than engage deeply with the material.

[![Figure 2: LLM Usage in Answering Assignment Questions](/assets/img/writings/early-career-workforce-ai/fig2.png)](/assets/img/writings/early-career-workforce-ai/fig2.png)

<p class="caption">Fig. 2. LLM Usage in Answering Assignment Questions. <a href="#ref-6">[6]</a></p>

**2) Teaching Chatbot:** In addition to using LLMs as tools for answering questions, several studies have explored their application in more interactive and pedagogical roles. For instance, some educators have developed chatbot tutors embedded with course content, enabling students to engage with the material more dynamically [[6]](#ref-6). Others have taken this further by creating personalized chatbot teaching assistants tailored to individual learning paces, allowing students to progress at a speed that suits their needs. A notable innovation in this area is the development of dialogue-based AI tutors, such as Socratic AI, which use argumentative dialogue to pose thought-provoking questions that encourage critical thinking and self-reflection [[3]](#ref-3). Real-world implementations, such as Khan Academy’s Khanmigo [[3]](#ref-3), offer practical examples of how these AI tools are being integrated into learning environments.

**3) Knowledge Consolidation Assistant:** The role of LLMs in supporting knowledge consolidation (e.g. self-reflection, note-taking) is also gaining attention in recent studies. Research highlights that knowledge consolidation (self-reflection, note-taking) is a fundamental cognitive process, crucial for engaging deeper with knowledge content and enhancing learning outcomes [[23]](#ref-23), [[24]](#ref-24), [[32]](#ref-32). Some studies have begun to explore how LLMs can act as tools to facilitate reflection process while other focused on how LLMs can assist note-taking process, potentially deepening student understanding and engagement.

**4) Usage in Alternative Teaching Model:** Beyond traditional classroom-assignment settings, research has begun to explore how LLMs can support alternative teaching models, such as the flipped classroom. This model, which has gained significant traction in recent years, shifts instructional content delivery to outside the classroom—typically via videos or online materials—while reserving class time for interactive discussions and problem-solving activities [[25]](#ref-25). Researchers are also investigating new instructional models where LLMs could play a supportive role. For instance, Teng et al. (2024) examined how LLM chatbots function as teaching assistants in flipped classrooms, helping students outside of class and facilitating discussions during in-class sessions [[7]](#ref-7).

### B. LLM’s Positive Impact On Critical Thinking - Enhancing Critical Thinking Through Appraisal of AI-Generated Content

Critical thinking is the ability to analyze, evaluate, and make reasoned judgments about information to promote deeper understanding and informed decision-making [[26]](#ref-26). Empirical evidence suggests that critical thinking improves when LLMs encourage students to engage deeply with the content, rather than allowing them to satisfice—settling for minimal effort to achieve acceptable grades with low cognitive engagement.

Research shows that LLMs can enhance critical thinking in environments that discourage satisficing behavior among students. Guo and Lee (2023) conducted an experiment with 29 college students who were required to critically appraise a chemistry essay generated by ChatGPT. After completing the task, students showed significant improvements in their ability to ask insightful questions, analyze information, make logical conclusions, and understand complex concepts, with statistically significant changes (p < 0.05) in each area [[27]](#ref-27).

Similarly, de la Puente et al. (2024) studied 95 undergraduate students in an international relations debate class, using ChatGPT to generate diverse perspectives and challenge existing knowledge. The study found significant improvements in students’ understanding of complex concepts, critical thinking, and argumentation skills, as indicated by Analysis of Covariance (ANCOVA) results (p < 0.001) [[2]](#ref-2). This further supports the positive impact of LLMs on critical thinking in educational settings (Figure 3).

[![Figure 3: ANCOVA Scores from using ChatGPT as a debate moderator](/assets/img/writings/early-career-workforce-ai/fig3.png)](/assets/img/writings/early-career-workforce-ai/fig3.png)

<p class="caption">Fig. 3. ANCOVA Scores from using ChatGPT as a debate moderator. <a href="#ref-2">[2]</a></p>

### C. LLM’s Negative Impact On Critical Thinking - Satisficing Behavior: Exploiting LLM For Satisfactory Grades

LLMs do not always enhance critical thinking, especially in cases where students rely on them for satisficing behavior. Students who attempt to game the system may find that their critical thinking skills remain underdeveloped. Jost et al. (2024) explored this issue in the context of coding, conducting a study with 32 second-year students who used LLMs to debug React.js assignments over a nine-week period. Afterward, students were assessed on their ability to write, debug, and explain React code without ChatGPT’s assistance. The results revealed a clear struggle with critical debugging, as shown by negative correlations in the scatter plot [[8]](#ref-8). Notably, there was a significant trend of decreasing final grades with increased average LLM use, with the ability to think critically and debug code showing a strong negative correlation (p < 0.001) (Bottom-left of Figure 4). This example illustrates that, contrary to earlier cases, LLM usage can hinder rather than help the development of critical thinking skills when misused.

[![Figure 4: Results of LLM Usage in Coding](/assets/img/writings/early-career-workforce-ai/fig4.png)](/assets/img/writings/early-career-workforce-ai/fig4.png)

<p class="caption">Fig. 4. Results of LLM Usage in Coding. <a href="#ref-8">[8]</a></p>

### D. LLM’s Positive Impact On Biases - Tempering Confidence Bias: The Temporary Effects of LLM-Assisted Reflection

When LLMs are used as tools for reflection, they appear to positively influence students’ self-confidence in their understanding of the content. Kumar et al. (2024) found that students who engaged with an LLM for reflection showed a significant increase in self-confidence, with average scores rising from 4.18 before the assignment to 4.56 afterward—compared to those who did not use a reflection tool. A paired t-test confirmed the statistical significance of this increase (t = −2.03, df = 65, p = 0.046) [[9]](#ref-9).

Interestingly, research has shown that the confidence boost from using LLMs is often temporary. Kumar et al. (2024) investigated how five different LLM prompting strategies influence participants’ confidence in their understanding of content. Initially, participants used LLMs to answer a series of questions, during which their confidence levels were measured. They were then asked to solve a real-world problem without LLM assistance. Across all prompting strategies, participants exhibited an initial increase in confidence. However, this confidence declined once they encountered difficulties solving the problems independently (Figure 5). This reversion to baseline confidence is notable—it suggests that while LLM guidance can momentarily inflate self-assessed understanding, real-world problem-solving reveals underlying gaps, tempering the inflated confidence [[6]](#ref-6).

[![Figure 5: Temporary Confidence Boost from LLM Use, Followed by Decline Without Assistance](/assets/img/writings/early-career-workforce-ai/fig5.png)](/assets/img/writings/early-career-workforce-ai/fig5.png)

<p class="caption">Fig. 5. Temporary Confidence Boost from LLM Use, Followed by Decline Without Assistance <a href="#ref-6">[6]</a></p>

### E. LLM’s Negative Impact On Biases - The Illusion of Understanding: Cognitive Biases of LLM-Assisted Learning

A key cognitive risk called out by Messeri and Crockett (2024), in using LLMs is the illusion of understanding—where students believe they comprehend material more deeply than they actually do [[28]](#ref-28) (illustration observed in Figure 6). This phenomenon often arises when individuals conflate external sources of knowledge with their own. For instance, studies have shown that people report higher confidence in their understanding of scientific topics simply upon learning that experts understand them—despite lacking personal comprehension themselves. Similarly, when cognitive tasks are offloaded to machines, such as using search engines or LLMs, users tend to overestimate their own knowledge [[29]](#ref-29). In educational settings, manifests in students who use AI tools to answer test questions, subsequently overrating their grasp of the content. The ease of generating convincing responses can mask shallow engagement, creating a false sense of mastery.

[![Figure 6: Illusion of Understanding Caused By LLM Usage](/assets/img/writings/early-career-workforce-ai/fig6.png)](/assets/img/writings/early-career-workforce-ai/fig6.png)

<p class="caption">Fig. 6. Illusion of Understanding Caused By LLM Usage <a href="#ref-28">[28]</a></p>

### F. LLM’s Positive Impact on Memory: Note Taking From LLM Content Enhances Knowledge Retention

LLMs can positively influence memory, particularly when paired with traditional learning strategies. Research indicates that combining LLM-generated content with note-taking enhances engagement and supports the transfer of information from short-term to long-term memory, especially when the material is revisited [[32]](#ref-32). In a randomized controlled trial of 405 students aged 14–15, Kreijkes et al. (2025) found that note-taking—either alone or alongside LLM use—led to significantly better retention than LLM use alone. As shown in the "Literal Retention Score" (Figure 7), students using both strategies achieved a higher mean score (9.68) compared to LLM-only users (8.83), with results reaching statistical significance (p < 0.05). While students valued LLMs for simplifying complex concepts and reducing cognitive load, deeper processing—and ultimately improved memory retention—was more effectively supported through active note-taking.

[![Figure 7: Memory Retention Enhanced When Using LLM with Note Taking vs LLM only](/assets/img/writings/early-career-workforce-ai/fig7.png)](/assets/img/writings/early-career-workforce-ai/fig7.png)

<p class="caption">Fig. 7. Memory Retention Enhanced When Using LLM with Note Taking vs LLM only <a href="#ref-32">[32]</a></p>

### G. LLM’s Negative Impact on Memory: Memory Loss and Retention Issues with Increased LLM Usage

Excessive reliance on ChatGPT for academic tasks has been shown to also impair students’ ability to retain information by weakening the cognitive processes necessary for transferring knowledge from short-term to long-term memory.

Using Structural Equation Modelling and a sample of 165 students from Pakistan, Abbas et al. (2024) discovered that while generative AI provides quick and convenient answers, it can reduce students’ mental effort and discourage the deep processing required for effective learning and memory consolidation. Over time, this passive engagement may lead to superficial understanding, reduced critical thinking, and poor long-term retention [[30]](#ref-30). In contrast, research shows that regular cognitive training and active learning—where students engage meaningfully with content—can enhance memory performance and overall cognitive health [[31]](#ref-31). These highlight the concerning impact of over-reliance of LLMs on memory and knowledge retention.

## IV. Discussion

The results observed demonstrate strong alignment with the theoretical concepts studied in cognitive science. In this section, we aim to explore the broader implications of these findings. Specifically, we will discuss why this review is significant, what our results reveal about key principles in cognitive science, and how these insights can contribute to the field. Additionally, we will consider practical applications of our findings in real-world contexts.

### A. Implication of Results

The results discussed earlier reinforced key theoretical concepts in cognitive science, particularly in the areas of critical thinking, cognitive bias, and memory. The implications of the results with regard to the field of cognitive science are as follows:

- **Having Cognitive Load Is Important For Critical Thinking** - While LLMs can inadvertently promote satisficing behavior—closely aligning with Herbert Simon’s theory of bounded rationality—our findings also indicate that these tools have the potential to enhance critical thinking, particularly when learners are guided to actively evaluate and question AI-generated content.

- **Recognizing Biases Arising From Usage Is Crucial For Self-Assessment** - The use of LLMs in learning can lead to an inflated sense of understanding, where students may feel more confident without actually grasping the material. Over-reliance on LLMs risks reinforcing these biases and distorting perceptions. However, when used as a reflection tool, LLMs can enhance metacognitive awareness and improve self-assessment. This highlights the importance of guiding students to critically engage with AI-generated content, promoting deeper learning while reducing bias.

- **Over-reliance On LLM Leads to Memory Loss** - Excessive use of LLMs in academic tasks can weaken students’ memory retention by reducing cognitive effort, leading to superficial understanding and poor long-term retention. While LLMs provide quick answers, they encourage passive engagement, hindering critical thinking. Active learning, however, enhances memory and cognitive health, highlighting the need to balance AI tools with deeper, more active engagement in learning.

Lastly, the implications extend well beyond the use of LLMs in formal educational settings. These findings are relevant to various scenarios that are at the intersection of technology and education. In the next section, we will illustrate how these findings can be important to different stakeholders and contexts.

### B. Practical Applications

In this section, we will focus on applying this knowledge in the real world through the perspectives of four key audiences:

- **For Business** – The findings have significant implications for businesses, particularly in the context of internal training and employee development. Employers designing training programs should prioritize formats that foster engagement, knowledge retention, and long-term understanding. During onboarding, for example, content should challenge employees cognitively, rather than relying on easily searchable multiple-choice questions, to promote deeper learning. Additionally, businesses must recognize that future employees, who will have grown up using LLMs for learning, may rely heavily on these tools. Employers should prepare to assess candidates’ abilities differently and focus on evaluating critical thinking and problem-solving skills, rather than just factual knowledge [[1]](#ref-1).

- **For Policymakers** – Policymakers need to consider how to regulate and guide the use of LLMs in education. While some fear these tools, research suggests that they should not be banned but rather integrated thoughtfully [[4]](#ref-4). Educators and students need proper guidance on how to use these tools effectively to prevent over-reliance. The implications also highlight the need to adapt testing methods and assignment structures in schools and universities. Policymakers should encourage the development of frameworks that help educators incorporate LLMs in ways that support deeper learning, critical thinking, and long-term knowledge retention.

- **For Students** – For students, it is essential to use LLMs strategically to enhance learning without undermining cognitive development. Students should use these tools sparingly and ensure they first attempt to solve problems on their own before consulting LLMs [[8]](#ref-8). Recognizing the illusion of understanding that LLMs can sometimes create is crucial, as it can lead to overconfidence without true mastery of content. Students should also use LLMs as a "sparring partner" for critical thinking and reflection, asking the tool to challenge their ideas and reasoning. This approach will help maximize the educational benefits of LLMs while avoiding passive learning.

- **For Teachers** – Teachers should embrace LLMs as valuable educational tools, while also adapting their teaching methods to account for their prevalence. Assignments and assessments created in the pre-LLM era may no longer be as effective, as students can quickly retrieve answers from these tools. Teachers must rethink assignments to ensure they promote deep engagement and critical thinking. To encourage meaningful cognitive effort, assignments could require students to critique LLM-generated articles and apply their knowledge in real-world contexts. This approach will ensure that the use of LLMs fosters, rather than diminishes, students’ intellectual growth.

### C. Significance of Review

This paper significantly advances our theoretical understanding by supplementing real-life examples and linking them with cognitive science theories. Here are three reasons why this review is important:

- **Shifting from Performance Metrics to Cognitive Science Perspectives** Most existing studies on LLMs in education focus narrowly on performance outcomes like test scores, overlooking deeper cognitive dimensions. This paper takes a cognitive science approach, examining how LLMs influence learning processes such as bias, critical thinking, and memory. By framing findings through this lens, it offers a fresh and often-missing perspective in the current literature—highlighting how LLMs may either support or hinder these fundamental cognitive functions.

- **Providing Theory-Backed Examples to Support Cognitive Science Concepts** In addition to framing the results within a cognitive science context, this paper offers new examples that support and enrich established cognitive science theories. These examples serve to illustrate the practical applications of these theories in the context of LLMs and open pathways for future research that connects LLM use to cognitive science frameworks.

- **Incorporating Diverse Perspectives** - Unlike many studies that rely on a narrow set of examples, this paper draws from a diverse range of sources, including studies from both developed and developing countries, and a variety of educational contexts such as high school students, undergraduates, and different subject areas (debate vs. coding). This diversity allows for more conclusive and broadly applicable results, enriching the overall understanding of LLMs’ impact on education.

## V. Limitations

While this paper helps advance the study of LLMs and their cognitive impact on education, it is not without limitations. Here are the top three:

- **Newness of the Field** - The field of LLM research is still in its infancy, with most studies conducted in the past 2–3 years. There are no longitudinal studies yet, meaning many of the conclusions drawn are based on relatively short-term data. Furthermore, the behaviors of students relying on LLMs today may differ from those in the future as the tools and the educational landscape evolve.

- **Incomplete Coverage of Research** - Given the strict inclusion and exclusion criteria established during the literature review process, it is possible that not all relevant research has been captured. This limitation could mean that some important findings are not included in the analysis, potentially affecting the comprehensiveness of the review.

- **Rapid Development of LLM Technology** - LLM technology is evolving quickly. While this paper is based on research conducted using specific LLM models at a particular point in time, new and improved models are continually being released. As a result, user interactions with these tools may change significantly over time, potentially altering their cognitive effects. This evolving nature of LLMs means that the findings of this paper may only reflect a snapshot of a rapidly changing field.

## VI. Conclusion

### A. Key Learning

This literature review provides several key learnings regarding the impact of Large Language Models (LLMs) on cognitive abilities within education. First, it highlights that LLMs have the potential to enhance critical thinking, memory, and cognitive processing, particularly when they are used in ways that increase cognitive load rather than reduce it. This approach encourages deeper engagement and fosters the development of essential cognitive skills. However, a significant learning is that LLMs can also contribute to over-reliance on AI-generated content, which may hinder students’ ability to engage critically with information. Another important learning is the selective bias associated with LLM use—students may develop an illusion of knowledge, leading to overconfidence in their understanding. Drawing on cognitive science theories like bounded rationality, selective perception, and the CRUM framework, these learnings underscore the complexity of LLM integration into learning environments.

### B. Future Directions

This paper lays the foundation for several potential areas of future discussion. Three potential topics for upcoming research include:

- **Addressing Cognitive Biases in LLM Users** - One important direction for future research is to address the cognitive biases that LLMs may induce in users, such as the illusion of knowledge and over-reliance on AI-generated content. Future studies could focus on designing interventions and pedagogical strategies to mitigate these biases, ensuring that LLMs remain a useful tool for learning without compromising students’ ability to assess their own knowledge accurately. By addressing these biases, educators can help students develop more accurate self-assessments, ultimately leading to better learning outcomes.

- **Dive Deeper Into Further Cognitive Science Concepts** - In this paper, we explored three key topics in cognitive science: biases, memory, and critical thinking. However, other areas, such as the impact of LLMs on creativity, attention, and social cognition, including empathy, also warrant further investigation to determine how LLMs might influence these cognitive functions in educational settings.

- **Developing Teacher Training Programs for LLM Integration** - Given that several studies suggest teachers need training to effectively use and integrate LLMs into their classrooms, it would be valuable to explore research and develop teacher training programs focused on this area. These programs could help educators incorporate LLMs into their teaching strategies, enhancing classroom discussions, promoting collaborative learning, and supporting differentiated instruction.

## VII. What This Means for the Early-Career Workforce: How to Tell Who Uses AI Well

The students in these studies are the early-career hires of the next few years, and most will arrive having used LLMs throughout their education [[1]](#ref-1). For employers, the question is therefore no longer *whether* a new hire uses AI, but *how*. Pulling the findings above together, five signals separate people who use AI to think better from those who use it to think less:

1. **They can still do the work without it.** The clearest warning sign in this review was strong performance with an LLM that fell away once it was removed: heavier users had lower grades and weaker debugging ability when tested unaided [[8]](#ref-8), and the confidence participants gained with AI help dropped once they had to solve problems on their own [[6]](#ref-6).
2. **They use AI to clarify, not to copy.** In assignment settings, 54% of students opened by asking for conceptual clarification, while 42% pasted or reworded the question to get an answer [[6]](#ref-6). The first pattern builds understanding; the second outsources it.
3. **They use AI to argue with, not just to answer.** The biggest gains in critical thinking came when students critiqued AI-generated work or used it to challenge their own positions [[27]](#ref-27) [[2]](#ref-2).
4. **Their confidence matches their competence.** People who lean on AI tend to overestimate what they know [[28]](#ref-28) [[29]](#ref-29), while those who use it for reflection assess themselves more accurately [[9]](#ref-9).
5. **They still consolidate what they learn.** Pairing AI with active note-taking led to better retention than AI alone [[32]](#ref-32), whereas passive reliance was linked to weaker memory and shallower understanding [[30]](#ref-30).

These signals translate directly into how early-career talent can be assessed and developed:

- **Hiring** – Include at least one task completed without AI, and ask candidates to critique or improve an AI-generated answer rather than only produce one. Have them walk through their reasoning, and compare how confident they say they are with how they actually perform.
- **Onboarding and training** – Replace easily searchable multiple-choice checks with tasks that require explaining, applying and debugging [[1]](#ref-1), and build in short reflection steps where new hires summarize what they learned in their own words.
- **Day to day** – Treat AI as a sparring partner: encourage people to attempt a problem first, then use AI to challenge or extend their work [[8]](#ref-8).

These are my high-level thoughts rather than a fully worked-out playbook, and I'll be the first to admit they only scratch the surface. How organizations hire, onboard and develop people when AI is part of every workflow deserves a much deeper look, and it's something I'll explore in a future article on HR transformation with AI.

## References

<ol class="references">
<li id="ref-1">T. Zhu, K. Zhang, and W. Y. Wang, "Embracing AI in Education: Understanding the Surge in Large Language Model Use by Secondary Students," arXiv preprint arXiv:2411.18708, Dec. 2024. <a href="https://arxiv.org/abs/2411.18708">arxiv.org/abs/2411.18708</a></li>
<li id="ref-2">M. de la Puente, J. Torres, A. L. B. Troncoso, Y. Y. H. Meza, and J. X. M. Carrascal, "Investigating the use of ChatGPT as a tool for enhancing critical thinking and argumentation skills in international relations debates among undergraduate students," <em>Smart Learning Environments</em>, vol. 11, no. 1, p. 7, Feb. 2024. <a href="https://slejournal.springeropen.com/articles/10.1186/s40561-024-00347-0">doi:10.1186/s40561-024-00347-0</a></li>
<li id="ref-3">A. Blasco and V. Charisi, "The Impact of Large Language Models on Students: A Randomised Study of Socratic vs. Non-Socratic AI and the Role of Step-by-Step Reasoning," Joint Research Centre of the European Commission; Harvard University, Institute for Quantitative Social Science; Berkman Klein Center for Internet and Society, Dec. 2024. <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5040921">SSRN 5040921</a></li>
<li id="ref-4">I. M. Putra and F. I. Abdunnafi, "Understanding the Unexpected: The Adverse Influence of Large Language Models on Critical Thinking and Professional Skepticism in Accounting Education," Aug. 2024. <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4914889">SSRN 4914889</a></li>
<li id="ref-5">T. Adewumi, L. Alkhaled, C. Buck, S. Hernandez, S. Brilioth, M. Kekung, Y. Ragimov, and E. Barney, "ProCoT: Stimulating Critical Thinking and Writing of Students through Engagement with Large Language Models (LLMs)," arXiv preprint arXiv:2312.09801, Dec. 2023. <a href="https://arxiv.org/abs/2312.09801">arxiv.org/abs/2312.09801</a></li>
<li id="ref-6">H. Kumar, I. Musabirov, M. Reza, J. Shi, X. Wang, J. J. Williams, A. Kuzminykh, and M. Liut, "Impact of guidance and interaction strategies for LLM use on learner performance and perception," arXiv preprint arXiv:2310.13712, 2024. <a href="https://arxiv.org/abs/2310.13712">arxiv.org/abs/2310.13712</a></li>
<li id="ref-7">D. Teng, X. Wang, Y. Xia, Y. Zhang, L. Tang, Q. Chen, R. Zhang, S. Xie, and W. Yu, "Investigating the utilization and impact of large language models in education," <em>Education and Information Technologies</em>, vol. 29, 2024. <a href="https://link.springer.com/article/10.1007/s10639-024-13264-z">doi:10.1007/s10639-024-13264-z</a></li>
<li id="ref-8">G. Jošt, V. Taneski, and S. Karakatič, "The impact of large language models on programming education and student performance," <em>Applied Sciences</em>, vol. 14, no. 10, p. 4115, 2024. <a href="https://www.mdpi.com/2076-3417/14/10/4115">doi:10.3390/app14104115</a></li>
<li id="ref-9">H. Kumar, R. Xiao, B. Lawson, I. Musabirov, J. Shi, X. Wang, H. Luo, J. J. Williams, A. Rafferty, J. Stamper, and M. Liut, "Supporting self-reflection at scale with large language models: Insights from randomized field experiments in classrooms," arXiv preprint arXiv:2406.07571, 2024. <a href="https://arxiv.org/abs/2406.07571">arxiv.org/abs/2406.07571</a></li>
<li id="ref-10">J. O. Wecks, J. Voshaar, B. J. Plate, and J. Zimmermann, "Generative AI usage and academic performance," arXiv preprint arXiv:2404.19699, 2024. <a href="https://arxiv.org/abs/2404.19699">arxiv.org/abs/2404.19699</a></li>
<li id="ref-11">X. Zhang, X. Zhang, and H. Liu, "Reflections on enhancing higher education classroom effectiveness through large language models," <em>Journal of Modern Educational Research</em>, 2024. <a href="https://article.innovationforever.com/JMER/20240353.html">innovationforever.com/JMER/20240353</a></li>
<li id="ref-12">A. Sohail and L. Zhang, "Using large language models to facilitate academic work in the psychological sciences," <em>Current Psychology</em>, 2025. <a href="https://link.springer.com/article/10.1007/s12144-025-07438-2">doi:10.1007/s12144-025-07438-2</a></li>
<li id="ref-13">P. Thagard, <em>Mind: Introduction to Cognitive Science</em>, 2nd ed. MIT Press, 2005.</li>
<li id="ref-14">H. A. Simon, <em>The Sciences of the Artificial</em>. MIT Press, 1997.</li>
<li id="ref-15">M. Tomasello, "The Human Adaptation for Culture," <em>Annual Review of Anthropology</em>, vol. 28, pp. 509–529, 1999. <a href="https://www.jstor.org/stable/223404">jstor.org/stable/223404</a></li>
<li id="ref-16">J. J. G. van Merriënboer and J. Sweller, "Cognitive Load Theory and Complex Learning: Recent Developments and Future Directions," <em>Educational Psychology Review</em>, vol. 17, no. 2, pp. 147–177, Jun. 2005. <a href="https://link.springer.com/article/10.1007/s10648-005-3951-0">doi:10.1007/s10648-005-3951-0</a></li>
<li id="ref-17">S. O. Bada, "Constructivism Learning Theory: A Paradigm for Teaching and Learning," <em>IOSR Journal of Research &amp; Method in Education</em>, vol. 5, no. 6, pp. 66–70, Nov.–Dec. 2015. <a href="https://vulms.vu.edu.pk/courses/edu201/downloads/edu%20201%20(assignment%202).pdf">vulms.vu.edu.pk</a></li>
<li id="ref-18">M. McNall and P. G. Foster-Fishman, "Methods of Rapid Evaluation, Assessment, and Appraisal," <em>American Journal of Evaluation</em>, vol. 28, no. 2, pp. 151–168, Jun. 2007. <a href="https://journals.sagepub.com/doi/10.1177/1098214007300895">doi:10.1177/1098214007300895</a></li>
<li id="ref-19">M. Möller, G. Nirmal, D. Fabietti, Q. Stierstorfer, M. Zakhvatkin, H. Sommerfeld, and S. Schütt, "Revolutionising Distance Learning: A Comparative Study of Learning Progress with AI-Driven Tutoring," arXiv preprint arXiv:2403.14642, 2024. <a href="https://arxiv.org/abs/2403.14642">arxiv.org/abs/2403.14642</a></li>
<li id="ref-20">M. F. Shahzad, S. Xu, and H. Zahid, "Exploring the impact of generative AI-based technologies on learning performance through self-efficacy, fairness &amp; ethics, creativity, and trust in higher education," <em>Education and Information Technologies</em>, vol. 30, no. 3, pp. 3691–3716, 2025. <a href="https://link.springer.com/article/10.1007/s10639-024-12949-9">doi:10.1007/s10639-024-12949-9</a></li>
<li id="ref-21">D. R. E. Cotton, P. A. Cotton, and J. R. Shipway, "Chatting and Cheating: Ensuring Academic Integrity in the Era of ChatGPT," <em>Innovations in Education and Teaching International</em>, vol. 61, no. 2, pp. 228–239, 2023.</li>
<li id="ref-22">F. Fauzi, L. Tuhuteru, F. Sampe, A. M. A. Ausat, and H. R. Hatta, "Analysing the Role of ChatGPT in Improving Student Productivity in Higher Education," <em>Journal on Education</em>, vol. 5, no. 4, pp. 14886–14891, 2023.</li>
<li id="ref-23">M. Bannert and C. Mengelkamp, "Assessment of metacognitive skills by means of instruction to think aloud and reflect when prompted. Does the verbalisation method affect learning?" <em>Metacognition and Learning</em>, vol. 3, no. 1, pp. 39–58, Apr. 2008. <a href="https://doi.org/10.1007/s11409-007-9009-6">doi:10.1007/s11409-007-9009-6</a></li>
<li id="ref-24">K. Bielaczyc, P. L. Pirolli, and A. L. Brown, "Training in Self-Explanation and Self-Regulation Strategies: Investigating the Effects of Knowledge Acquisition Activities on Problem Solving," <em>Cognition and Instruction</em>, vol. 13, no. 2, pp. 221–252, Jun. 1995. <a href="https://doi.org/10.1207/s1532690xci1302_3">doi:10.1207/s1532690xci1302_3</a></li>
<li id="ref-25">N. T. T. Thai, B. De Wever, and M. Valcke, "The impact of a flipped classroom design on learning performance in higher education: Looking for the best 'blend' of lectures and guiding questions with feedback," <em>Computers &amp; Education</em>, vol. 107, pp. 113–126, 2017. <a href="https://doi.org/10.1016/j.compedu.2017.01.003">doi:10.1016/j.compedu.2017.01.003</a></li>
<li id="ref-26">G. Raslan and S. Forawi, "Examining Critical Thinking Aptitudes of High School Students Using the W-GCTA Test in the Context of UAE," British University in Dubai, Apr. 2025. <a href="https://www.researchgate.net/publication/378995895_Examining_Critical_Thinking_Aptitudes_of_High_School_Students_Using_the_W-GCTA_Test_in_the_Context_of_UAE">researchgate.net</a></li>
<li id="ref-27">Y. Guo and D. Lee, "Leveraging ChatGPT for Enhancing Critical Thinking Skills," <em>Journal of Chemical Education</em>, vol. 100, no. 12, pp. 4876–4883, Dec. 2023. <a href="https://pubs.acs.org/doi/10.1021/acs.jchemed.3c00505">doi:10.1021/acs.jchemed.3c00505</a></li>
<li id="ref-28">L. Messeri and M. J. Crockett, "Artificial intelligence and illusions of understanding in scientific research," <em>Nature</em>, vol. 627, no. 8002, pp. 49–58, 2024. <a href="https://www.nature.com/articles/s41586-024-07146-0">doi:10.1038/s41586-024-07146-0</a></li>
<li id="ref-29">M. Fisher and D. M. Oppenheimer, "Who knows what? Knowledge misattribution in the division of cognitive labor," <em>Journal of Experimental Psychology: Applied</em>, vol. 27, no. 2, pp. 292–306, Jun. 2021. <a href="https://doi.org/10.1037/xap0000310">doi:10.1037/xap0000310</a></li>
<li id="ref-30">M. Abbas, F. A. Jam, and T. I. Khan, "Is it harmful or helpful? Examining the causes and consequences of generative AI usage among university students," <em>International Journal of Educational Technology in Higher Education</em>, vol. 21, art. 10, 2024. <a href="https://educationaltechnologyjournal.springeropen.com/articles/10.1186/s41239-024-00444-7">doi:10.1186/s41239-024-00444-7</a></li>
<li id="ref-31">S. Uchida and R. Kawashima, "Reading and solving arithmetic problems improves cognitive functions of normal aged people: A randomized controlled study," <em>Age</em>, vol. 30, pp. 21–29, Jan. 2008. <a href="https://link.springer.com/article/10.1007/s11357-007-9044-x">doi:10.1007/s11357-007-9044-x</a></li>
<li id="ref-32">P. Kreijkes, V. Kewenig, M. Kuvalja, M. Lee, S. Vitello, J. M. Hofman, A. Sellen, S. Rintel, D. G. Goldstein, D. M. Rothschild, L. Tankelevitch, and T. Oates, "Effects of LLM Use and Note-Taking On Reading Comprehension and Memory: A Randomised Experiment in Secondary Schools," SSRN, Jan. 2025. <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5095149">SSRN 5095149</a></li>
</ol>
