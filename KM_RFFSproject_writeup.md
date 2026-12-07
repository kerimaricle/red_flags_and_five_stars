```{=html}
<style>
  body { font-family: "Times New Roman", serif; font-size: 12pt; line-height: 2; }
  p { text-indent: 0.5in; margin: 0; }
  .noindent p { text-indent: 0; }
  .references p { padding-left: 0.5in; text-indent: -0.5in; }
</style>
```

# **Red Flags & Five Stars: What Dark Romance Reviews Reveal About Reader Ratings**

## **Keri Maricle, Department of Psychology, Oakland University**

<br>

<h3 style="text-align: center;">

**ABSTRACT**

</h3>

Dark romance books feature aversive themes (e.g., violence, kidnapping), but have become an increasingly popular genre of books for readers. To investigate if what readers say about the dark romance books they read in their reviews is at all associated with how they rate a book, this exploratory study tested if topics that emerge from dark romance book reviews could be used to predict star ratings. A public database of Goodreads book reviews was considered, and unsupervised machine learning via Latent Dirichlet Allocation (LDA) was used to isolate common terms that emerged to subsequently identify major topics. Descriptive statistics and an ordinal logistic regression were used to test if topics could predict star ratings of dark romance books. Findings indicate that a majority of the dark romance book reviews isolated for analysis were highly rated with topics relating to the emotional impact and praise of author's writing and mafia action series being a large share of five star ratings. In contrast, topics including abuse, violence, and non-consent accounted for a lower share of five star reviews and higher share of one to two star reviews. Topics did overlap in content and varied in sample size with some review content focusing more on an evaluation of the book and the author's writing instead of discussing the content that interested the reader. This work helps identify *what* readers discussed in relation to their star ratings, but limits the ability to state *why* readers rated particular dark romance books as they did. Future research could use the results of this exploratory work to design an experimental study that would explore why readers of dark romance initially seek them out.

<h3 style="text-align: center;">

**BACKGROUND**

</h3>

Romance books have more than doubled their sales in the past several years (Circana, 2025) with 82% of romance readers being women (Curcic, 2025). In particular, dark romance has emerged as a popular subcategory with top-selling authors including H.D. Carlton and Rina Kent (D'Amelio, 2024). Dark romance plots are characterized as being violent with aversive themes such as stalking, kidnapping, forced marriages, and captivity (Deane, 2026). Social media platforms, such as #booktok on TikTok, have helped promote dark romance to women audiences (Fathimah, 2025). Although widely popular, little attention has been given to what sorts of content within dark romance books may drive their popularity among readers.

Public databases (e.g., Goodreads) can often be a source for researchers to assess what readers think about the books they read. Book reviews function as a window into how readers actually experience texts, capturing emotional responses, interpretive practices, and social connections (Boot, 2023). Interestingly, some studies indicate that online reviews can carry up to ten times more information about the reviewer than about the book itself (Rosenbusch & Korthals, 2026). In particular, Goodreads reviews are dominated by accounts of the reading experience rather than evaluation of the text with 86.1% describing a reading experience and 68% specifically mentioning an emotional reaction (Driscoll & Sedo, 2018). Although book reviews can provide source of information for researchers, the data patterns are often noisy and cannot often reflect why readers pursued the book or enjoyed it in the first place. Therefore, book reviews provide a good starting point for preliminary research into topics where not much is known.

#### ***Purpose of Study***

The purpose of this study was to explore what topics emerge from dark romance book reviews and how these may be used to predict reader's star ratings. Because there is limited research on why readers seek out dark romance books, this work can serve as an exploratory study to direct future research in the field. Goodreads book reviews were considered and took a machine learning approach to identify common themes that appeared in dark romance book reviews posted publicly by readers alongside their star ratings for the books they read.

<h3 style="text-align: center;">

**METHOD**

</h3>

This study approached the research objective in a two-stage design: (1) unsupervised machine learning (LDA or Latent Dirichlet Allocation) to convert unstructured review text from book reviews into interpretative topics, and (2) statistical modeling (ordinal logistic regression) to test whether those topics relate to star ratings. Python was used for data preparation and topic modeling while R was used for statistical analysis and visualization.

#### ***Data***

The University of California San Diego (UCSD) Goodreads Book Graph database was used to obtain data for this study (Wan & McAuley, 2018; Wan et al., 2019). This is a public database available for academic research. Specifically, the romance subset of the database, consisting of 335,449 books and about 3.6 million book reviews, was used for analysis (see step 1 and 2 of the Python program script). Since "dark romance" is not a book genre in Goodreads, a filter had to be created by the researcher to isolate books that fell within this genre. Books were flagged to be "dark romance" if at least three readers had included it on a dark romance shelf (e.g., "dark-romance", "mafia-romance") in their Goodreads account. Popular dark romance guides (Fanlore, n.d.; Penguin Books UK, n.d.) were used to define what shelf tags constituted "dark romance", but ultimately left up to the discretion of the researcher. The exhaustive list of tags used by the researcher to define "dark romance" is listed in step 3 of the Python program script. This yielded 4,975 books and 174,302 reviews.

#### ***Cleaning***

Prior to topic modeling, data were cleaned (see step 4-7 of the Python program script). This first involved removing unrated reviews of zero stars, reviews under 15 words, and non-English reviews (done via a stopword-ratio pre-filter, then `langdetect`). Upon inspection of the data, no duplicate reviews were found. Reviews were capped at 40 per book so that the few popular series involved in the "dark romance" group would not dominate the topics. This yielded a final analysis set of 71,687 reviews across 4,378 books.

#### ***Topic Modeling: Unsupervised Machine Learning***

Latent Dirichlet Allocation (LDA; Blei et al., 2003) was used in this study as the probabilistic topic model (see step 8 of the Python program script). Specifically, LDA was chosen as it is an increasingly popular machine learning method used in social science research. This type of modeling is unsupervised with no labels provided. Therefore, the model infers latent themes from patterns of word co-occurrence.

Each review received ten topic proportions summing to one, so reviews were treated as blends of themes and not members of a single category. Ten topics were chosen a priori by the researcher. The model included unigrams and bigrams, and kept terms in 50+ reviews and under 30% of reviews. This yielded 9,237 terms to consider for topic modeling. Custom stopwords were built to include auto-detected character names, generic review words, ARC and URL boilerplate language, and filler words. This was in an effort to reduce noise that showed up in the topic modeling based on terms identified in the book reviews.

One revision round was conducted after the first LDA model fit. These revisions included removing boilerplate language and the word "dark" as it appeared in nearly every topic term list. The initial run through of the data surfaced character names, foreign-language text, and generic review vocabulary, which motivated these additional cleaning steps.

It should be noted that evaluation of topics was interpretted by the researcher. This is because unsupervised models have no "correct answer" to score against. Topics were judged by reading top words and example reviews which were then labeled by the researcher based on their own interpretation (see Table 1). All data were exported to CSV files (see step 9 and 10 in Python program script) to be loaded into R for statistical analysis.

#### ***Statistical Analysis***

LDA and dark romance book topic data were loaded into R (see R script for complete workflow). Descriptive statistics were considered including rating distribution, topic prevalence, and star rating by dominant topic. An ordinal logistic regression (`clm`) was used to test if topic shares predicted star rating (1-5). These were rescaled so each odds ratio reflected a 10-point increase. To use this model, the "Family & Backstory Plots" was used as a reference. This was largely because this topic was more plot-descriptive, had a large sample to serve as a baseline, and the mean rating was near the overall mean for the data. This modeling was used for inference (estimating and interpreting relationships) rather than for its prediction accuracy.

<h3 style="text-align: center;">

**RESULTS**

</h3>

#### ***Descriptive Statistics***

A total of 71, 687 reader reviews across 4,378 dark romance books were considered. The median review length was 111 words. Ratings were skewed to be strongly positive (*M* = 4.24, *SD* = 0.99) with 52.1% of reviews being five stars and 81.2% four or five stars (Figure 1). Regarding how often topics appeared in dark romance book reviews, the "Twists & Cliffhangers" topic made up the largest share of review text with 16.2% whereas "Disturbing & Boundary-Pushing Content" made up the smallest share of review text with 5.5% (Figure 2). Mean rating by dominant topic ranged from 3.61 (Abuse, Violence, & Non-Consent; *n* = 1,792 reviews) to 4.70 (Emotional Impact & Writing Praise; *n* = 10,888 reviews). Considering percentage of topics that appeared in five star reviews, "Emotional Impact & Writing Praise" received the largest percentage of 77.5%, and "Sex Scenes vs. Plot Balance" (*n* = 11,356 reviews) received the smallest percentage of 27.6% . Although the data were largely skewed to represent five star ratings, it should be noted that the topics of "Profane Reactions" (17.6%; *n* = 6,059 reviews) and "Abuse, Violence, & Non-Consent" (19.1%) made up the largest percentage of one star reviews.

#### ***Regression Analysis***

An ordinal logistic regression was used to test whether topic shares of dark romance books predicted star ratings (Figure 4). Topic shares were rescaled so that each odds ratio (OR) reflected a 10-percentage-point increase in topic's share of a review, and "Family & Backstory Plots" served as the reference topic. Reviews with a greater share of text about emotional impact and writing praise were associated with higher ratings, *OR* = 1.39, 95% CI [1.37, 1.40], as were reviews emphasizing the mafia action series, *OR* = 1.28, 95% CI [1.26, 1.31], angst and pain, *OR* = 1.16, 95% CI [1.15, 1.18], spice and alpha men, *OR* = 1.10, 95% CI [1.08, 1.11], and disturbing and boundary-pushing content, *OR* = 1.10, 95% CI [1.08, 1.12]. The share of twists and cliffhangers did not differ from the reference topic, *OR* = 1.00, 95% CI [0.99, 1.01]. In contrast, greatest shares of text about abuse, violence and non-consent, *OR* = 0.72, 95% CI [0.70, 0.73], sex scenes versus plot balance, *OR* = 0.76, 95% CI [0.75, 0.77], and profane reactions, *OR* = 0.82, 95% CI [0.81, 0.83] were associated with lower ratings.

<h3 style="text-align: center;">

**CONCLUSIONS**

</h3>

Results of this work indicate that what readers discuss in their reviews does have an influence on how they rate the dark romance books they read. For instance, the odds ratios ranged from 0.72 to 1.39, and the direction of every topic in the regression matched the descriptive statistics. The strongest findings of this study were the contrasts observed within the dark content topics that defined the dark romance genre itself. Reviews that focused on the disturbing, twisted content of a book tended to rate higher (*OR* = 1.10), while reviews raising abuse and consent concerns were rated lower (*OR* = 0.72). Therefore, it appears that readers seemed to rate on whether the dark content worked as the genre intends, not necessarily how dark the book is for readers. Some topics within this study used evaluative language rather than referring to the content of the dark romance book. For instance, the topic of "Emotional Impact & Writing Praise" (*OR* = 1.39) consisted of readers stating they loved the book, so the associations with high ratings likely was a form of bias. The content-oriented topics (e.g., mafia plots, spice, abuse concerns) say more about what drives reader ratings. Separating these categories of topics provides a more meaningful interpretation for the purpose of this study. Polarization within topics is also a notable finding. For example, both topics of "Profane Reactions" and "Sex Scenes vs. Plot Balance" has middling means but a large share of both five star and one to two star ratings. This likely points to individual differences in readers influencing how they rated reviews with these themes.

#### ***Limitations***

There were several limitations in this study. An overarching issue was the negatively skewed data toward high star ratings for the dark romance books considered. Additionally, because the ordinal logistic regression model treats reviews as independent, the confidence intervals were very narrow. A mixed model with random intercept per book could have been considered to address this issue. Furthermore, the proportional odds assumption was not tested and should be considered if this study were to be replicated by future researchers.

This work can only demonstrate associations as topics considered in this study describe *what* reviews discussed rather than *why* readers chose the ratings they did for the book. Some of the LDA topics overlap, which was largely because K = 10. This number was a judgement made by the researcher, so it was not tuned with a metric such as perplexity or coherence. The labels of topics themselves were also created by the researcher following LDA, so they are subjective. On this same note, dark romance was defined in this study based on crowdsourced shelf tags and by the researcher, so it is possible some books were not included due to this filter. Short reviews under 15 words and non-English reviews were excluded from data analysis, but could have potentially provided useful information to this study.

<br>

<h3 style="text-align: center;">

**TABLES**

</h3>

#### **Table 1.**

::: noindent
*Top terms for each LDA topic*
:::

![*Note.* Terms are the ten highest-weighted words or phrases in each topic. Average share is the topic's mean proportion across all reviews (*N* = 71,687 of 4,378 books). Dominant reviews (*n*) is the number of reviews in which the topic had the largest share. Topic labels were assigned by the researcher after reading top terms and example reviews.](output/topic_terms_table.png)

<br>

<h3 style="text-align: center;">

**FIGURES**

</h3>

#### **Figure 1.**

::: noindent
*Share of dark romance book reviews by star rating*
:::

![*Note.* *N* = 71,687 reviews of 4,378 books.](output/rating_distribution.png)

<br>

#### **Figure 2.**

::: noindent
*Average share of book review text that contained dark romance topics*
:::

![*Note.* *N* = 71,687 reviews of 4,378 books.](output/topic_prevalence.png){width="843"}

<br>

#### **Figure 3.**

::: noindent
*Star ratings for each dominant dark romance topic by share of reviews*
:::

![*Note.* *N* = 71,687 reviews of 4,378 books. *n* = the number of reviews assigned to that dark romance topic as their dominant topic. *M* = mean star rating for that topic.](output/rating_by_topic_stacked.png)

<br>

#### **Figure 4.**

::: noindent
*Ordinal logistic regression predicting star ratings from dark romance topic share*
:::

![*Note.* *N* = 71,687 reviews of 4,378 books. Labels show odds ratio [95% CI]. Each odds ratio (OR) reflects a 10-percentage-point increase in topic share. The reference topic was "Family & Backstory Plots".](output/topic_odds_ratios.png)

<br>

<h3 style="text-align: center;">

**REFERENCES**

</h3>

::: references
Allaire, J. J., Teague, C., Scheidegger, C., Xie, Y., & Dervieux, C. (2022). *Quarto* [Computer software]. <https://doi.org/10.5281/zenodo.5960048>

Blei, D. M., Ng, A. Y., & Jordan, M. I. (2003). Latent Dirichlet allocation. *Journal of Machine Learning Research, 3*, 993-1022.

Boot, P. (2023). ‘A pretty sublime mix of WTF and OMG’. Four explorations into the practice of evaluation on online book reviewing platforms. *Journal of Cultural Analytics, 7*. <https://doi.org/10.22148/001c.68086>

Circana. (2025). *Another year of romance with a dark twist: Circana BookScan reports*. <https://www.circana.com/post/another-year-of-romance-with-a-dark-twist-circana-bookscan-reports>

Curcic, D. (2025, July 10). *Romance novel sales statistics.* WordsRated. <https://wordsrated.com/romance-novel-sales-statistics/>

D’Amelio, M. (2024, November 28). *Reading dark romance: The ambiguities of a fascinating genre.* The Conversation. <https://theconversation.com/reading-dark-romance-the-ambiguities-of-a-fascinating-genre-243982>

Deane, K. (2026). Dark romance: An introduction. *Porn Studies*, 1–22. <https://doi.org/10.1080/23268743.2025.2586593>

Driscoll, B., & Sedo, D. R. (2018). Faraway, So Close: Seeing the Intimacy in Goodreads Reviews. *Qualitative Inquiry, 25*, 248-259. <https://doi.org/10.1177/1077800418801375>

Fanlore. (n.d.). *Dark romance (genre)*. Retrieved November 20, 2026, from [https://fanlore.org/wiki/Dark_Romance\_(genre)](https://fanlore.org/wiki/Dark_Romance_(genre)){.uri}

Fathimah, A. N. (2025). Audience encoding-decoding analysis in TikTok’s dark romance content. *ELite Journal: International Journal of Education, Language, and Literature, 5*(4).

Penguin Books UK. (n.d.). *Dark romance guide*. <https://www.penguin.co.uk/discover/articles/dark-romance-guide>

Posit Team. (2026). *RStudio: Integrated development environment for R* [Computer software]. Posit Software, PBC. <https://posit.co/>

Rosenbusch, H., & Korthals, L. (2026). Are Some Books Better Than Others? An Analysis of Reader Responses. *Journal of Computational Literary Studies, 5*. <https://doi.org/10.48694/jcls.4619>

Wan, M., & McAuley, J. (2018). Item recommendation on monotonic behavior chains. In *Proceedings of the 12th ACM Conference on Recommender Systems* (pp. 86-94). ACM. <https://doi.org/10.1145/3240323.3240369>

Wan, M., Misra, R., Nakashole, N., & McAuley, J. (2019). Fine-grained spoiler detection from large-scale review corpora. In *Proceedings of the 57th Annual Meeting of the Association for Computational Linguistics* (pp. 2605-2610). Association for Computational Linguistics. <https://doi.org/10.18653/v1/P19-1248>
:::
