---
# Do not edit the text between these lines!
layout: default
---
# COMP110 Data Analysis Project: Pre-Lecture Videos Analysis

**Author:** Ariana Hernandez

## Idea

The course should offer optional pre-lecture videos that introduce upcoming topics, because it will help students walk into class with quick context and reduce the feeling of being lost during lectures. This change would create the most value for **Students Enrolled** especially those who struggle to keep up with the lecture pace.

## Summary of the Analysis

To explore whether this idea is supported by data from the course wide anonymized survey, I focused on the survey column `pre_lecture_videos`, which directly asks students how strongly they agree that optional pre-lecture videos that prepare students for the content of each lecture would be helpful for their learning (rated on a 1–7 Likert scale). I combined responses across both halves of the survey using my `concat` function, narrowed the data to relevant columns with `select`, and used `count` to get an overview of the rating distribution.

To dig deeper, I wrote a custom helper function called `filter_by_value` that filters the survey data by a column's value. I used it to split students into two groups based on their self-reported `understanding`:

- **Struggling students:** rated their `understanding` 1, 2, or 3 (closer to "Are Lost")
- **Confident students:** rated their `understanding` 5, 6, or 7 (closer to "Understand Everything")

Then I compared how each group rated pre-lecture videos. I also looked at how `prior_exp` (prior programming experience) related to pre-lecture video preference using a box plot.

## Visualizations

### Overall distribution of pre-lecture video ratings

Out of 764 survey responses, 250 students rated this idea a 7 (Strongly Agree), and roughly 74% of students rated it 5 or higher. The distribution is heavily right-skewed in favor of pre-lecture videos.

![Distribution of pre-lecture video ratings](chart1.png)

### Struggling vs. confident students

Struggling students were heavily concentrated at the strongest support (rating 7), while confident students were spread more evenly across ratings 5, 6, and 7. About 65% of struggling students rated this a 6 or 7, compared to about 44% of confident students. The average rating was 5.69 for struggling students and 5.10 for confident students.

![Struggling vs Confident comparison](chart2.png)

### Pre-lecture video preference by prior programming experience

Students with little or no prior programming experience had the highest median rating (6) and the tightest distribution of ratings, while students with over 2 years of experience had a lower median (5) and a much wider spread. Interestingly, the students who would benefit most from preparation and those new to programming are also the ones who want it most!

![Box plot by experience](chart3.png)

## Conclusion

The data clearly supports adding optional pre-lecture videos to COMP110. Students overall favor the idea, and the support is strongest among the students who would benefit the most: those who feel they are struggling and those who have little prior programming experience.

**Costs and trade-offs:** Producing high-quality pre-lecture videos is a significant time investment for instructional staff. There is also a risk that students might use pre-lecture videos as a substitute for attending live lectures rather than as preparation. Experienced students rated this idea less enthusiastically, so there is a risk of redundant content for that subset of the class. And "optional" content can create an equity issue: students who are most overloaded may not have time to watch even if they would benefit most.

**Future extensions and refinements:**

1. **Pre lecture guide instead of pre lecture videos.** Rather than one universal pre-lecture video per lecture, the course could offer a pre lecture guide of the main topic that will be presented during that day and the subtopics that will be covered. More like an outline. Students can then use that guide as an outline for notes and prevent them to not feel loss in class while also making sure they hit the main topic and most important points within that topic. 

2. **Track actual usage data.** Future surveys could ask students who watched the pre-lecture videos how helpful they actually were after the lecture, not just how helpful they expected them to be. This would test whether anticipated benefit translates to real benefit.

3. **Pair pre-lecture videos with topic-specific review guides.** Combining the pre-lecture preparation idea with my second brainstormed idea (review guides) could create a fuller "scaffolded learning" experience for struggling students throughout each topic.

4. **Run an A/B test on a single unit.** Before committing to producing pre-lecture videos for the entire course, the instructional team could pilot pre-lecture videos for one unit and compare quiz performance, lecture engagement, and self-reported confidence between students who watched and students who didn't.