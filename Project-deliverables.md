# Overview

1. [Project proposal](https://github.com/yy/dviz-course/wiki/Project-deliverables#proposal)
1. [Final presentations](https://github.com/yy/dviz-course/wiki/Project-deliverables#final-presentation)
1. [Final paper](https://github.com/yy/dviz-course/wiki/Project-deliverables#final-report)

<!--

2. TBD: [Mid-term presentations](https://github.com/yy/dviz-course/wiki/Project-schedule-and-deliverables#mid-term-presentation)
3. TBD: [Mid-term report](https://github.com/yy/dviz-course/wiki/Project-schedule-and-deliverables#mid-term-report) due
1. TBD: [Final project proposal or progress report](https://github.com/yy/dviz-course/wiki/Project-schedule-and-deliverables#final-project-proposal-or-progress-report) due
1. TBD: (due date may change. Check Canvas): [SoIC Research Symposium](https://github.com/yy/dviz-
-->

# General remarks on the project reports

The project reports are not just about the final results, but more about the paths you took to arrive at the point. For instance, if you use a visualization technique X, then it is very important that you can explain why you chose X over Y. 

To show this, you want to:

1. Provide thoughts and discussion about the types of data you have. For instance, what are the relevant columns and what types of data they are? Is it ordinal or nominal? Is it ratio of some kinds? Then what are the important factors to consider in visualizing it?

2. Identify potential visualization techniques. You can also discuss in the context of existing work. Given the data types and the information you want to show, what can be candidate visualizations? What did others do for similar datasets?

3. Discuss pros and cons of the techniques. For instance, you can show some data about portions of categories using a pie chart, stacked bar chart, etc. Given the characteristics of data you have, which ones are good and which ones are bad? For instance, if you have 30 categories, is the pie chart a option? Say, you want to use one of the cartogram techniques. What kinds of properties does each technique preserve and ignore? 

4. Try out some candidates and document the process. Try them out, compare, and provide discussions. Document your failures and why they fail. Use fake data, small subsets, mock ups, and sketches to explore visualization techniques. 

# Proposal

A document that contains:

- Project title
- Team members (1-4 people; keep in mind that a larger team is expected to do much more than a smaller one) 
- Abstract: a brief summary of what your project is about. 
- Introduction (motivation, background, and objectives): Why your project is important or interesting? Why should we care? Provide convincing motivation. You should also review and discuss relevant existing visualizations by showing them and providing substantive critiques about them. *You can always, always find a lot of relevant work*. They may be relevant with respect to various aspects, including topics, datasets, messages, techniques, and so on. Since this course is about visualization, the review is meant to be about existing _visualizations_ rather than scientific articles. 
- Questions or objectives: What kinds of visualizations do you want to create? What do you want to see from the data? 
- Datasets and methods: Have you identified the dataset? If you haven't I'd strongly encourage you to reconsider your project. Obtaining and cleaning datasets can take a long time. What does it look like? If it is a tabular dataset what kinds of columns (data types) are there? What kinds of visualization methods do you plan to apply? Why? At the end, by explaining some details about the dataset, you need to convincingly argue that the dataset is adequate for your project and proposed visualizations. 
- References

<!--
# Mid-term presentation 

We will follow the [Ignite format](https://en.wikipedia.org/wiki/Ignite_(event)). You should have 20 slides that [auto-advance every 15 seconds](https://www.youtube.com/watch?v=pSzm6TLmKew), which means you need to think hard to make it compact and practice a lot. For the residential course, you should submit the slides the day before the class. If you are in online section, take a look at the following page: [[Recording and sharing your presentation]]. 

Your presentation should address the following:

- Motivation: why is it interesting? why should we care?
- Relevant existing work and visualization techniques: what are the relevant existing visualizations?
- Hypothesis, research questions, or objectives: what do you want to know about the topic? What do you expect to see?
- Results: what have you found? how do you visualize your results?
- Insights: what kinds of insights did you get from the visualizations?
- Future work: what would be interesting as the next step?

# Mid-term report 

A document that contains

- Project title
- Team members
- Abstract: a brief summary of what your project is about. 
- Introduction: why your project is important or interesting? why should we care?
- Background and related work: existing work that uses similar or relevant datasets or techniques that you envision to use. Provide critiques on existing visualizations. 
- Research questions, hypothesis, or objectives: what do you want to know about the topic? What do you expect to see?
- Process: analysis of data, candidate visualization methods, failed experiments, why certain method did not work while others did, and so on
- Results and insights: your visualizations, interpretations, and insights you got. 
- Discussion, Conclusion, and Future work: what have you learned? what could be the next project?
- References

The report can be accompanied by Jupyter notebooks that are well-documented (e.g. see [Peter Norvig's notebooks](http://norvig.com/ipython/)).

# Final project proposal or progress report 

If you choose to pursue a different project from mid-term, submit a similar
proposal. If you continue to work on the same topic, submit a progress report,
which is a draft of your final report (same format as the mid-term report).

Depending on the type of your project, you may want to have different sections:

- If you want to develop a visualization tool: describe data, explain why it is worthwhile to create a visualization tool for the data, show preliminary designs (e.g. sketches), and show preliminary analysis or visualizations.
- If you want to create an article powered by visualizations: summarize the main message, outline the document, show preliminary visualizations you have already created, and show some sketches of visualizations that you want to create.
- If you want to write a research article: write down research questions and hypotheses and show preliminary analyses.

Also don't be limited by these requirements. Add sections as necessary.

-->

# Final presentation

(For residential students, this may be replaced by SICE Research Symposium)

Your presentation should follow the [Ignite format](https://en.wikipedia.org/wiki/Ignite_(event)). Create 40 slides that [auto-advance every 15 seconds](https://www.youtube.com/watch?v=pSzm6TLmKew). This means the presentation will be exactly 10 minutes in total. The intention of this framework is to keep slides lightweight and make sure presentations move forward quickly. You will need to tinker carefully and practice your presentation multiple times. 

For the residential course, please submit your slides the day before the class. 

If you are in the online section, take a look at the following page: [[Recording and sharing your presentation]]. 

Your presentation should address the following:

- Motivation: why is it interesting? why should we care?
- Relevant existing work and visualization techniques: what are the relevant existing visualizations on this topic? What are the relevant visualization techniques for your data?
- Research questions or objectives: what do you want to investigate? What do you expect to see? What do you plan to create?
- Results: what have you found? What are your visualization results? What do you see from your visualizations?
- Insights: what kinds of insights did you get from the visualizations?
- Future work: what would be interesting as the next step?

# Final report

You will need to submit your code and a report on your work. Ideally, your code will be in well-documented Jupyter notebooks (e.g. see [Peter Norvig's notebooks](http://norvig.com/ipython/) or good Kaggle exploratory data visualization kernels).

The report has no minimum or maximum length, but you need to make sure all the topics are thoroughly addressed in clear writing. The report should contain:

- Project title
- Team members
- Abstract: a brief summary of what your project is about. 
- Introduction (motivation, background, and objectives)
  - why your project is important or interesting? why should we care? 
  - Show existing work that uses similar or relevant datasets or techniques that you envision to use. Provide critiques on existing visualizations. 
  - What did you want to investigate? What did you expect to see? What are the objectives?
- Process: analysis of data, candidate visualization methods, failed experiments, why certain method did not work while others did, and so on
- Results and insights: your visualizations, interpretations, and insights you got. 
- Discussion, Conclusion, and Future work: what have you learned? what could be the next project?
- References

<!--
The report can be accompanied by Jupyter notebooks that are well-documented (e.g. see [Peter Norvig's notebooks](http://norvig.com/ipython/) or good Kaggle exploratory data visualization kernels).
-->