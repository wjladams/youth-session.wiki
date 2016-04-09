This document contains several ideas, or at least the seeds of ideas, for projects that participants could pursue.

## Idea 1: Use the pairwise process to make a class decision

One of the basic tools of AHP/ANP theory is the process of pairwise comparing a
set of items to understand their overall importance. &nbsp;The idea is you have a
collection of items you wish to rank from best to worst (sports teams, for instance),
with some notion of how much better each one is than the previous one. &nbsp;This task
can be difficult to do directly, and so instead we pairwise compare the items. &nbsp; For instance:

* Say we have teams <b>A, B, C, D</b>&nbsp;that we wish to rank.
* We instead pairwise compare them by answering:
    1. Which is better **A** or **B**, and how much better is it (on a scale of 1-9, 1 meaning equals, 9 meaning much much better)?
    2. Which is better **B** or **C**, and how much?
    3. Which is better **C**or **D**, and how much?
    4. Which is better **A** or **C**, and how much?
    5. Which is better **B** or **D**, and how much?
    6. Which is better **A** or **D**, and how much?
* There is some mathematics done on these numbers, that then would give you scores between 0 and 1 for each of **A, B, C, D** respectively.  These scores then tell us which one is better and by how much.

### Idea 1: Project Possibility:
  A student could choose a question that her whole class needs to answer,
  for instance where the classes next outing should be. &nbsp;The student would
  need to collect the alternatives, and create a questionnaire similar to&nbsp;
  [this questionnaire](https://github.com/wjladams/youth-isahp/blob/master/QuestionnaireSimplified/SampleAHPQuestionnaire.jpg)
and put those answers in an excel file.

That file could then be fed into our application to calculate resulting priorities and visual the results.
The student could then interpret those results (and discover if the boys and girls in the class
differ, and how; or perhaps how the classes opinions differ by age group; or what is the trend as age
goes up on each of the options).

## Idea 2: Write a code to turn pairwise comparisons into priorities

The mathematics involved in taking pairwise comparisons and turning them into
priorities uses the eigenvectors of the pairwise comparison matrix.
In particular the largest eigenvector, i.e. the eigenvector with the largest
eigenvalue.  There are several ways to go about finding the largest eigenvector
of a matrix.  A student could implement such an algorithm in a language of
their choice, and write some samples calculations to verify their algorithm
works.  There are many accessible programming languages a student could choose
to use, e.g. Python, Java, Javascript, C, C++.   Freely available tools, e.g.
sagemath, have the builtin capacity to calculate the all of the eigenvectors
of a given matrix and could be used for verification.

## Idea 3: Create an ANP model with Super Decisions

ANP is more intricate form of AHP, but it can still be accessible for simple problems.
Dr. Adams developed, for the Creative Decisions Foundation, 
a teaching and research application called
[superdecisions.com](http://superdecisions.com)
that can be used to create ANP models for decision making.
Dr. Rokou is continuing Dr. Adams work and working on an updated release of
SuperDecisions to be available shortly.

### Idea 3: Project Idea 1:
 A student could research an interesting decision for
 their class, and model that decision in SuperDecisions.

### Idea 3: Project Idea 2:
Another option is to use SuperDecisions to predict market share.
A market share problem can be something like

* Which restaurant will get the most business?, or
* What percentage of the vote is a presidential candidate likely to get?


