## For the third Draft (post-applications) 
### Harvard Economics Predec Workshop and HBS Research Associate Workshop
- How does the effect of a departure vary by organization size?
- Can you show that departures aren't endogenous to organizations reaching milestones, and hence no longer needing people?
- Notice periods in Europe can be longer, for example 2 months
- Use levels instead of standardized values? 
- Tell us more about the organizations and what they’re like? Is there a more homoegenous subset of organizations I can focus on, to help everyone better understand the setting?
- Tell us more about the departures and their nature
- Are departures 1 or many people?
- Why do some organizations perform better post-departure?
- Can weight pull requests merged by some sort of metric like quality, size etc?
- Address more what I can and cannot see in the data in writing and the slides
- Can I leverage the data to show that departures are abrupt and ppl don’t know about them in advance?
- Provide more context into these departures
- Better contextualize the extent of the communication between members 
- Find a way to more clearly explain how practices are defined
- More summary statistics for organizations outcomes people sample 
- How many hours a day are people spending on the software? 

#### On the presentation style
- Provide more detail on the organizational practices and what they measure
- Get to exogeneity defense more quickly
- See if I can spend more time on the forest
- Emphasize why my breakdown of the grid is superior to shap values? 

### Tom Sargent

There’s been wide interest in this question. Here's some related work
- Coase: theory of the firm
- Williamson: books about organizations
- Theory of teams: Marschak + radner (https://pubsonline.informs.org/doi/abs/10.1287/mnsc.1.2.127) 
There are also applications in the army.

### Luis Garicano

- Story about why collaboration and coordination are required to ensure resilience makes sense and is clear. 
- Read “Adaptive Organizations” paper (JPE, “Adaptive Organizations,” with Wouter and Tano Santos) and related QJE piece on quantitative + social skills (Deming)
- Simple model: start with two or three people

### Len Wisniewski

#### Big Ideas
- Code modularity is really important for handling the departure of people who are important, but not the "Linus Torvalds" equivalent. If someone leaves, is their effect on the codebase contained?
- When someone is "Linux Torvalds", you really can't do much if they leave unless you have a successor. This might be when organizational practices really matter - training the successor?

#### Other Notes
- Many are paid as part of their OSS work (and sometimes even to do OSS work)
- People **constantly** think about impact of departures and do anticipate when it's a really important individual


### Cashua Wang
- Any way you can leverage deaths from American contributors, using the [deaths master file](https://dmf.ntis.gov/)?
- Can you leverage departures related to mass layoffs? Presumably unrelated to the specific OSS if it's part of a company-wide layoff

## Second Draft 

See [2e333f7](https://github.com/liaochris/oss_hierarchy/commit/ca6cd5ad0077d9a58f405bfc3af4a06c72e333f7)

### Jesse Shapiro
[writing_sample_draft2_JMScomments.pdf](https://github.com/user-attachments/files/23433861/writing_sample_draft2_JMScomments.pdf)

### Jordan Rosenthal-Kay
- See detailed comments here [writing_sample_draft2_JDRK.pdf](https://github.com/user-attachments/files/23223267/writing_sample_draft2_JDRK.pdf)
- **Abstract:** Make it more clear what I **do** as opposed to **how I do it**.  
- **Intro:** The paragraph on what I do has to be moved **way up**  
  - I have cool data  
  - I can look inside the structure of organizations, hence I can  
  - I can ask cool questions and I can answer cool questions  
  - **Challenges:** measurement → data, answer measurement  
- **Results:** Move event studies up, emphasize them more (**THESE ARE NOVEL RESULTS**)  
  - Set up heterogeneous treatment effects more based off event studies  
  - We see organizations are affected – so what can we do about them  
- **Abstract:** What do I do?  
  - Don’t need to say how I do it, say what I do and punch everyone with cool stuff  
- **Literature: production function**  
  - Old school productivity functions: mix labor and capital  
  - People think software production is different because it’s more O-ring, more intellectual  
  - This is evidence that the production function for software  
  - This can be an interesting connection to resilience  
  - Connect this to why I’m conceptualizing resilience this way  


### Noah Sobel-Lewin
- See detailed comments [writing_sample_draft2_NVSL.pdf](https://github.com/user-attachments/files/23223268/writing_sample_draft2_NVSL.pdf)
- **Abstract:**  
  - Make sure it’s causal effect  
  - Surveys: emphasize that it eliminates survey response biases  
- **Methods:**  
  - Endogeneity would be a problem  
- **Figures:**  
  - Figure 1: define what a period is – 6 months  
  - Make the text larger  
  - Make y-axis numbers horizontal  
  - Remove legend  
  - Two per box ?? PRs and Releases  
  - Clarify units are standard deviation in figure notes  
  - **Broad:** Make figures self-contained  
  - **Random Forest:**  
    - Have some story about why it’s positive  
  - **Policy tree:**  
    - Put size of sample below each box  
    - **Show, for all the 2-sample trees, what variables are shared**  
- **Results:**  
  - Discuss what the outcomes tell us: Emphasize that the outcomes are interesting  
- **General:**  
  - Change the forthcoming  
  - Consider showing the difference with figures

### Matthew Lee Chen
- See detailed  comments here: [writing_sample_draft_MLCcomments.pdf](https://github.com/user-attachments/files/23178887/writing_sample_draft_MLCcomments.pdf)
- High level comments: Agree with Jesse's first comment - more clearly relate back to the literature
  - Make it more clear that resilience is a generic **concept**, and departures are **measurement**. Tie literature references back to concept and measurement more clearly. 
  - Think about a separate section where you examine how the literature has done things, and then use my data to deal with that. That suggests methodological flaws or things you can do with more data that they're not doing, which I'm going to do. 
  - In section 4, be very very precise about what exactly you're doing and how it improves on 3
  - Introduction would benefit from more structure - can combine problems-challenges, methods-results, step by step (one paragraph per problem/challenge, one paragraph per method/result)
  - Lean more into how people talk about resilience, so that the concept is clear. Might be good to shift some stuff from the literature review to the motivation. The point is that shocks are very different, conceptualization is very different, can't learn anything systematic from case study to case study, so we can't learn anything. This is where the measurement challenges come in - inherently have to simplify some things in order to get there. 
  - Put one network graph in (looks cool)
  - Conclusion: Give people a sense that there are other dimensions that I could explore (tradeoffs, mechanisms) 
    - have a paragraph in data discussing ways to validate as opposed to conclusion
  - do i include resilience definition in the abstract? abstract should state the concept, get to the steps 
  - Sections need to be more modular - need to be able to read one without reading the other ones. Also introduction and abstract need to be more modular. 
  - Consider having specific mappings/outlines so that each concept is clear and self-contained.
  - Definition of literature review: situate what you've done within economics. Background: clearer review of how the discussion of stuff works. 
  - economics literature on how important the team vs the individual are, does the ceo matters for performance, coach matters, superstar individuals (superstars in teams) [(india)](https://www-nber-org.ezp-prod1.hul.harvard.edu/system/files/working_papers/w16658/w16658.pdf). Maybe something about the literature on estimating importance of individuals. Still two domains: add more detail on org practices one (production functions??), literature on individual importance. 
  - footnote about open source software and economics - thematic literature of relevance.
  - maybe stretching it: network - how things are affected when nodes are removed 
- Additional comments from 11/13 discussion: Is there a way to feed in something "fundamental" to a model and have it learn what makes orgs resilient? 

## Pre-Draft
### Emanuel Schertz
- Advice for how to model: Two-level production function. In the bottom level, individual contributors, depending on organizational structure, combine to create output in different ways depending on organizational structure. This leads to intermediate outputs that we then aggregate? In a simple model we can say that the intermediate outcomes are evolving when departure occurs. 
- It would be good, down the road, to think about 
  - how organizational structure relates to complementarities
  - Whether I can take an even further step and think about interactions between complementarities in organizational structure and tasks

### Ruby Zhang
- Identify company projects, use this subset as a robustness check for departures
- Labor supply shocks to induce departures, such as changes in noncompete laws, COVID/RTO at a company (Noah suggested this)
- Rename organizational structure to more specific words like coordination and communication
- Adoption of org structure is partly endogeneous: Are particular individuals or types of work more conducive to ways of working, and how can I either account for that or use that as a launch pad to explore things further?
- How can I use text data (comment text, commit text)

### Noah Sobel-Lewin
- Someone got promoted because the project's doing well, goes against idea that people are leaving bc projects on a downhill trend
- Experiment with using just THE most important departure
- Use LLMs for issue comment analysis
- Experiment with return to office orders by companies as a negative time shock

### Krishna Dasari
- Unobservables in communication like slack how might they affect things?