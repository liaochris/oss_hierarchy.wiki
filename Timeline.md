Revisions to https://github.com/liaochris/oss_hierarchy/issues/2#issuecomment-2586042566

## Timeline
January 16th
**Goals**
- Define what type of paper I'm going to write
   - **Deliverable:** Introduction, Methods section for causal forest

January 23rd
**Goals**
- Heterogeneous treatment effects 
   - **Deliverable:** Causal Forest prelim results (some relevant papers [here](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3376992), potentially [here](https://web-p-ebscohost-com.ezp-prod1.hul.harvard.edu/ehost/pdfviewer/pdfviewer?vid=0&sid=c0577c4e-a76a-4919-bf19-3ed154754799%40redis) and [here](https://web-s-ebscohost-com.ezp-prod1.hul.harvard.edu/ehost/pdfviewer/pdfviewer?vid=0&sid=f4a96e3a-e402-452a-9712-12cec24629f3%40redis))
   - Prereqs: 
       - list of 1) hierarchy covariates 2) general covariates 
       - Data for all hierarchical features

January 30th
**Goals**
- Heterogeneous treatment effects 
  -  **Deliverable:** Answers to causal forest follow-ups based on results from January 23rd deliverable

February 6th
**Goals**
- Heterogeneous treatment effects 
  -  **Deliverable:** Understanding which organizational features (or groups of organizational features) affect departure positively/negatively
- Validating causality with causal forest using micro-data
  -  **Deliverable:** Plan for how I'm going to use the micro-data to validate results from above deliverable


February 20th (2w)
**Goals**
- Validating causality with causal forest using micro-data
- Use results from initial splits to explore further details/interesting mechanisms. See details in [20](https://github.com/liaochris/oss_hierarchy/issues/20)
- Engineer heterogeneous causal forests to "discover" further trends
  - **Deliverable:** Initial results

March 6th (2w)
**Goals**
- Validating causality with causal forest using micro-data
  - **Deliverable:** "Final" results
- Revised theory of hierarchy
  - **Deliverable:** Plan for key elements of model

March 20th (2w)
**Goals**
- Revised theory of hierarchy
  - **Deliverable:** Model draft, idea of key results

April 3rd (2w)
**Goals**
- Revised theory of hierarchy
  - **Deliverable:** Model second draft, some of the key results
- Paper 
  - **Deliverable:** Paper outline (with all subsections) + list of work to be done after May 1st draft

April 17th (2w)
**Goals**
- Revised theory of hierarchy
  - **Deliverable:** Finished model + results
- Paper 
  - **Deliverable:** Significant progress on paper writing

May 1st (2w) 
**Goals**
- Paper 
  - **Deliverable:** Completed draft + completed list of work to be done


## Outline
Subpoints are not necessarily subsections, just important aspects to remember

- Introduction
- Data
- Motivating Facts (why do we think departure matters, etc)
- Methods
    - Identifying departure
    - Defending endogeneity of departure
    - Applying causal forest to event studies
        - Matching to control
        - Obtaining heterogeneous treatment effects
- Results
    - Causal forest initial results (Can try [Revisiting Event-Study Designs: Robust and Efficient Estimation](https://academic.oup.com/restud/article/91/6/3253/7601390#492465541) as well, [R library](https://github.com/kylebutts/didimputation) in addition to `eventstudyr`)
        - Causal forest characteristics split
    - Heterogeneous treatment effects
    - Validating heterogeneous treatment effects
    - Linking causal forest results to broader outcomes
- Model
    - Connecting heterogeneous treatment effects to economic theory
    - Emphasizing what else we can learn about organizations
- Robustness checks
- Conclusion
