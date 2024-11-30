[[Projects]]

# Overview

- [[Project ideas]]
- [[Types of projects]]

## Deliverables
1. [Project proposal](https://github.com/yy/dviz-course/wiki/Project-deliverables#proposal)
1. [Final presentations](https://github.com/yy/dviz-course/wiki/Project-deliverables#final-presentation)
1. [Final paper](https://github.com/yy/dviz-course/wiki/Project-deliverables#final-report)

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
- Introduction (motivation, background, and objectives): Why your project is important or interesting? Why should we care? Provide convincing motivation. You should also review and discuss relevant existing visualizations, especially your *inspirations* by showing them and providing substantive critiques about them. *You can always, always find a lot of relevant work*. They may be relevant with respect to various aspects, including topics, datasets, messages, techniques, and so on. Since this course is about visualization, the review is meant to be about existing _visualizations_ rather than scientific articles. 
- Questions or objectives: What kinds of visualizations do you want to create? What do you want to see from the data? 
- Datasets and methods: Have you identified the dataset? If you haven't I'd strongly encourage you to reconsider your project. Obtaining and cleaning datasets can take a long time. What does it look like? If it is a tabular dataset what kinds of columns (data types) are there? What kinds of visualization methods do you plan to apply? Why? At the end, by explaining some details about the dataset, you need to convincingly argue that the dataset is adequate for your project and proposed visualizations. 
- References

# Final presentation

(If you are taking the residential course, you can either play a recorded presentation or do a live presentation during the final presentation week. For the video, see below)

Record a 10-minute (please respect the time!) video and upload on YouTube (you can either publish it or make it unlisted). The format is up to you. Pack it with serious visualizations but also make it interesting and fun!! It will be judged based on (i) how strong the case it makes, (ii) the quality of the visualizations that it features, and (iii) the production and delivery of the presentation. 

When you're done, feel free to share your presentation on Slack and get some feedbacks from fellow students & instructors! It's great to see what others have done. So I strongly encourage you to share it!

See also [[Recording and sharing your presentation]]. 

# Final report

You will need to submit your code and a report on your work. Ideally, your code will be in well-documented Jupyter notebooks (e.g. see [Peter Norvig's notebooks](http://norvig.com/ipython/) or good Kaggle exploratory data visualization kernels).

The report has no minimum or maximum length, but you need to make sure all the topics are thoroughly addressed in clear writing. The format and ingredients for the final report will depend on the types of projects that you do. For instance, if it is about analyzing an interesting dataset, the report should contain:

- Project title
- Team members
- Abstract: a brief summary of what your project is about. 
- Introduction (motivation, background, and objectives)
  - why your project is important or interesting? why should we care? 
  - Show existing work that uses similar or relevant datasets or techniques that you envision using. Provide critiques on existing visualizations. 
  - What did you want to investigate? What did you expect to see? What are the objectives?
- Process: analysis of data, candidate visualization methods, failed experiments, why certain methods did not work while others did, and so on
- Results and insights: your visualizations, interpretations, and insights you got. 
- Discussion, Conclusion, and Future work: what have you learned? what could be the next project?
- References

If the project is more about creating a software package or a website, then the report may focus more on the technical aspects of the project. 