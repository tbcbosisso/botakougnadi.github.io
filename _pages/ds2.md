---
title: "DS2: Music Through Genre and Generations, Design for Understanding"
permalink: /portfolio/ds2/
layout: single
author_profile: false
toc: true
---

*Group project. [Read the original on Medium](https://medium.com/@memugengano/music-through-genre-and-generations-design-for-understanding-454d66346be9). [← Back to Portfolio]({{ '/portfolio/' | relative_url }})*

**My role:** I worked on the design sheets and on the persuasive visualization.

This project explored how music genres, release years, artist representation, and popularity scores relate to one another. For their second design sprint in a Human-Computer Interaction course, the group created two web-based visualizations using a sample of 10,000 songs from the CORGIS Music dataset, which draws on the Million Song Dataset.

The goal was to build two different experiences using the same data: an analytical dashboard that lets users explore patterns independently and a persuasive visualization that guides users toward a specific takeaway.

## Data and challenges

The dataset included information such as artist names, release years, artist terms, familiarity, and popularity scores. However, the group discovered several limitations:

- Only 4,680 songs had recorded release years.
- Only 3,064 songs had both a release year and a popularity score.
- About 82% of songs with recorded years were from 1990 to 2010, leaving very little data for earlier decades.
- Some values were missing, repeated, or impossible.
- Popularity scores reflected a December 2010 snapshot, not popularity when songs were released or current popularity.

## The two visualizations

The persuasive visualization was designed to guide viewers toward one main takeaway: having more artists represented in a genre does not necessarily mean that genre has higher popularity scores.

Explore the [analytical](https://liam-turner14.github.io/DesignSprint2Analytical/) and [persuasive](https://tbcbosisso.github.io/Music-Visualization-HCI/) visualizations]

{% include figure image_path="/assets/images/ds2-persuasive.png" alt="Persuasive music visualization" caption="The persuasive visualization." %}
<div class="responsive-video-container">
  <iframe src="https://www.youtube.com/embed/N79zL8O7HdM?start=14" title="Demo video" frameborder="0" allowfullscreen></iframe>
</div>

*Analytical & Persuasive demo video.*

## Overall conclusion

The project demonstrated how the same dataset can communicate different things depending on how it is presented. The analytical dashboard prioritizes exploration and user control, while the persuasive visualization prioritizes storytelling and a clear message. Throughout the process, the group learned that design decisions must be supported by the data and that visualizations should communicate limitations honestly.

## Reflection questions

**1. What was the project about?**
The project was about exploring the relationship between music genres, release years, artist representation, and popularity. We used a music dataset to create two web-based visualizations: an analytical dashboard that allows users to explore patterns and a persuasive visualization that guides users toward the idea that having more artists in a genre does not necessarily mean that genre is more popular.

**2. What challenges did you encounter while working with the data?**
One of our biggest challenges was dealing with missing, repeated, and incorrect data. Many songs did not have recorded release years or popularity scores, and some values were impossible or unreliable. We also discovered that most of the songs with recorded years came from 1990 to 2010, making comparisons with earlier decades difficult. Another challenge was grouping hundreds of artist terms into a smaller number of genres without losing too much detail.

**3. What design choices did you make, and why?**
We created two different visualizations because we wanted to show how the same information could serve different purposes. The analytical dashboard uses line charts and bar charts to let users independently compare artist counts and popularity scores. The persuasive visualization uses a sequence of charts, including bars, a quadrant chart, and a heatmap, to guide viewers toward our main takeaway. We also used consistent colors, labels, filters, and interactive features to make the information easier to understand.

**4. How did feedback influence your final designs?**
After presenting our visualizations in class, we used feedback to make the charts easier to use and understand. We added an Explore page to explain how we prepared the data and provide access to it. We also created a Compare page with additional interactive charts so users could investigate relationships between genres and release years. Finally, we improved navigation by adding links that made it easier to move between the different sections.

**5. What did you learn from this project, and what could be improved in the future?**
We learned that presenting data is not just about creating charts but also about making sure the information is accurate and not misleading. We realized that design choices, such as colors, labels, and animation, can influence how people interpret information. We also learned that it is important to acknowledge limitations in a dataset rather than make conclusions that the data cannot support. In the future, we could improve the project by using a larger and more balanced dataset, refining the genre categories, and making the visualizations even more interactive. We could also continue testing the designs with users to make sure the charts communicate the intended information clearly.

**AI Policy**
After drafting text for this page, AI "chatgpt" was used to polish the final text. 
