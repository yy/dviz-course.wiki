# General remarks on the project reports

The project reports are not just about the final results, but more about the paths you took to arrive at the point. For instance, if you use a visualization technique X, then it is very important that you can explain why you chose X over Y. 

To show this, you want to:

1. Provide thoughts and discussion about the types of data you have. For instance, what are the relevant columns and what types of data they are? Is it ordinal or nominal? Is it ratio of some kinds? Then what are the important factors to consider in visualizing it?

2. Identify potential visualization techniques. You can also discuss in the context of existing work. Given the data types and the information you want to show, what can be candidate visualizations? What did others do for similar datasets?

3. Discuss pros and cons of the techniques. For instance, you can show some data about portions of categories using a pie chart, stacked bar chart, etc. Given the characteristics of data you have, which ones are good and which ones are bad? For instance, if you have 30 categories, is the pie chart a option? Say, you want to use one of the cartogram techniques. What kinds of properties does each technique preserve and ignore? 

4. Try out some candidates and document the process. Try them out, compare, and provide discussions. Document your failures and why they fail. Use fake data, small subsets, mock ups, and sketches to explore visualization techniques. 

# Proposal (by 9/19)

An one or two page document (it can be a Jupyter notebook) that contains:

- **Project title**
- **Team members**
- **Abstract**: a brief summary of what your project is about
- **Introduction**: why your project is important or interesting? why should we care?
- **Background and related work**: existing work that uses similar or relevant datasets or techniques that you envision to use.  
- **Research questions and working hypotheses**: what do you want to know about the topic? What do you expect to see?

# Mid-term presentation (10/17)

We will follow the [Ignite format](https://en.wikipedia.org/wiki/Ignite_(event)). You should have 20 slides that [auto-advance every 15 seconds](https://support.office.com/en-us/article/Set-the-timing-and-speed-of-a-transition-c3c3c66f-4cca-4821-b8b9-7de0f3f6ead1). You should submit the slides the day before the class. It should address

- Motivation (why is it interesting? why should we care?)
- Relevant existing work and visualization techniques.
- Hypothesis and research questions: what do you want to know about the topic? What do you expect to see?
- Results
- Insights: insights that you got from the visualizations
- Future work: what would be interesting as the next step?

# Mid-term report (10/23)

A document that contains

- Motivation (why is it interesting? why should we care?)
- Relevant existing work and visualization techniques.
- Hypothesis, research questions, candidate methods: what do you want to know about the topic? What do you expect to see?
- Process (failed experiments, why certain method did not work and others did, and so on)
- Results: various exploratory visualizations
- Insights and Discussion: insights that you got from the visualizations
- Conclusion and Future work
- References

Several Jupyter notebook can accompany the report. They should **not** be a list of code blocks and results, it is supposed to be a full report that contains detailed introduction, explanation, and discussion (see the examples).

# Final project proposal or progress report (10/31)

If you choose to pursue a different project from mid-term, submit a similar proposal. If you continue to work on the same topic, submit a progress report, which is just a draft of
final report (same format as the mid-term report).

Depending on the type of your project, you may want to have different sections:

- If you want to develop a visualization tool: describe data, explain why it is worthwhile to create a visualization tool for the data, show preliminary designs (e.g. sketches), and show preliminary analysis or visualizations.
- If you want to create an article powered by visualizations: summarize the main message, outline the document, show preliminary visualizations you have already created, and show some sketches of visualizations that you want to create.
- If you want to write a research article: write down research questions and hypotheses and show preliminary analyses.

Also don't be limited by these requirements. Add sections as necessary.

# SoIC Research symposium ()

> The School of Informatics and Computing will host the Fall Projects Symposium and Research Fair on Friday, December 4 from 10a-12p in the Informatics East lobby (students will set up and be judged by industry and alumni reps starting at 9a).
>
> During the symposium, SOIC undergraduate and graduate students present their work in a poster format and demo their projects - which can be anything from a novel wearable to a mobile application to an interactive environment or visualization.  The public are invited to vote for a People's Choice Award acknowledging the best student team. The symposium culminates with an award ceremony where the best project from each class is recognized (as voted on by industry judges) and the overall People's Choice winners (as voted on by the public).
>
> The aims of the symposium are to:
>
> - Provide student participants with the opportunity to practice professional networking and presenting their work to professional and lay audiences.
> - Show IU, Bloomington, prospective students, and area companies how creative, talented, and capable SOIC students are.
> - Help the public understand how SOIC students, faculty, and staff contribute to the world.
>
> Research Fair
> We will hold the 1st SOIC Research Fair concurrently with the Fall Symposium. During the research fair, research > groups will have the opportunity to present a poster by a  faculty/research assistant to discuss their research with interested undergraduate and graduate students. We will also (attempt) to get research opportunities in advance so students can get a handout about research experiences available in Spring 2016 and Summer 2016 (or even Fall 2016).

# Final presentation (12/5, 7)

Same format, but 10 minutes per team.

# Final report (12/12)

Prepare two documents/notebook/webpage. One is the **final product**, such as your visualization tool, IPython notebooks, and your data-driven research article with visualizations. The other is **'process book'**, which shows how you have reached the final product by showing sketches, rationales about choosing a particular visualization technique over other alternatives, and failed attempts in the process.