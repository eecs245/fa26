---
layout: page
title: "Lab 1: Math Foundations and Environment Setup"
description: "Lab 1: Math Foundations and Environment Setup activities."
nav_exclude: true
hide_footer_hr: true
---

{% raw %}

<script>
window.MathJax = {
  tex: {inlineMath: [['$', '$'], ['\\(', '\\)']]}
};
</script>
<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js" async></script>

<style>
.main-content p {
  margin-bottom: 1.15em;
}
.assignment-pdf-button {
  font-size: 0.95rem;
  padding: 0.35rem 0.65rem;
}
.assignment-actions {
  align-items: center;
  display: flex;
  flex-wrap: wrap;
  gap: 0.55rem;
  margin: 0 0 1rem;
}
.math-display,
mjx-container[jax="CHTML"][display="true"] {
  max-width: 100%;
  overflow-x: auto;
  overflow-y: hidden;
}
.math-display {
  padding-bottom: 0.2rem;
}
.math-display mjx-container[jax="CHTML"][display="true"] {
  padding-bottom: 0.2rem;
}
.answer-blank {
  border-bottom: 1px solid currentColor;
  display: inline-block;
  min-width: 8rem;
  height: 1em;
  vertical-align: baseline;
}
.assignment-parts {
  margin: 1rem 0;
}
.assignment-part {
  column-gap: 0.55rem;
  display: grid;
  grid-template-columns: 1.4rem minmax(0, 1fr);
  margin-bottom: 1.05rem;
}
.assignment-part-label {
  font-weight: 600;
  text-align: right;
}
.assignment-part-content > :first-child {
  margin-top: 0;
}
.mc-options {
  display: flex;
  flex-wrap: wrap;
  gap: 0.9rem 1.6rem;
  margin: 0.9rem 0 1.1rem;
}
.mc-option {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  white-space: nowrap;
}
.mc-bubble,
.mc-square {
  display: inline-block;
  flex: 0 0 auto;
  height: 0.95em;
  width: 0.95em;
  vertical-align: -0.12em;
}
.mc-bubble {
  border: 1.5px solid currentColor;
  border-radius: 50%;
}
.mc-square {
  border: 1.5px solid currentColor;
}
.mc-correct {
  background: currentColor;
}
.main-content table {
  font-size: 0.9rem;
  width: auto;
  max-width: 100%;
}
.main-content table th,
.main-content table td {
  padding: 0.35rem 0.5rem;
  white-space: nowrap;
}
.crossnumber-grid {
  display: grid;
  grid-template-columns: repeat(3, 2.4rem);
  grid-template-rows: repeat(3, 2.4rem);
  margin: 1rem auto;
  width: max-content;
}
.crossnumber-cell {
  align-items: center;
  border: 1.5px solid currentColor;
  display: flex;
  font-size: 1.1rem;
  justify-content: center;
  position: relative;
}
.crossnumber-label {
  font-size: 0.55rem;
  left: 0.15rem;
  line-height: 1;
  position: absolute;
  top: 0.15rem;
}
.crossnumber-missing {
  border: 0;
}
</style>

# Lab 1: Math Foundations and Environment Setup

**due** by the end of your lab section on Wednesday, September 2nd, 2026

<div class="assignment-actions">
<a class="btn btn-info assignment-pdf-button" href="/fa26/resources/labs/lab01/lab01.pdf" target="_blank">View as PDF ✏️</a>
</div>

{: .yellow }
<div markdown="1">
Welcome to the first lab of EECS 245!

Each lab worksheet will contain several activities, some of which will involve writing code and others that will involve writing math on paper. To receive credit for a lab, you must complete all activities and show your lab TA by the end of the lab section.

While you must get checked off by your lab TA **individually**, we encourage you to form groups with 1-2 other students to complete the activities together.
</div>

---

## Activities

- [Activity 1: Icebreaker: Cross-Number](#activity-1-icebreaker-cross-number)
- [Activity 2: Environment Setup and Python Basics](#activity-2-environment-setup-and-python-basics)
- [Activity 3: Running Mean](#activity-3-running-mean)
- [Activity 4: A New Meaning](#activity-4-a-new-meaning)
- [Activity 5: The Meaning of Calculus](#activity-5-the-meaning-of-calculus)
- [Activity 6: Basics of Summation Notation](#activity-6-basics-of-summation-notation)
- [Activity 7: The Meaning of Calculus, Continued](#activity-7-the-meaning-of-calculus-continued)
- [Activity 8: Summation Notation Properties](#activity-8-summation-notation-properties)
- [Activity 9: Manipulating Sums](#activity-9-manipulating-sums)

---

## Activity 1: Icebreaker: Cross-Number

Take a moment to introduce yourself to the person sitting next to you and exchange contact information. Then, together, solve the following cross-number puzzle. Each spot in the grid should be filled with a digit from 0 to 9, using the clues below. Digits may be repeated.

<div style="text-align: center;">
<img src="imgs/grid.png" alt="image" style="width: 25%; max-width: 100%;">
</div>

<table>
<tbody>
<tr>
<td style="text-align: left;">A Across:</td>
<td style="text-align: left;">A number with only even digits, in strictly descending order (3)</td>
</tr>
<tr>
<td style="text-align: left;">D Across:</td>
<td style="text-align: left;">A number not divisible by 9 (3)</td>
</tr>
<tr>
<td style="text-align: left;">E Across:</td>
<td style="text-align: left;">A number divisible by 11 (2)</td>
</tr>
<tr>
<td style="text-align: left;">A Down:</td>
<td style="text-align: left;">A number with consecutive digits, in ascending order (3)</td>
</tr>
<tr>
<td style="text-align: left;">B Down:</td>
<td style="text-align: left;">A number where the product of the lesser-valued two digits</td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;">is equal to the largest digit (3)</td>
</tr>
<tr>
<td style="text-align: left;">C Down:</td>
<td style="text-align: left;">A prime number greater than 10 (2)</td>
</tr>
</tbody>
</table>



---

## Activity 2: Environment Setup and Python Basics

Labs and homeworks will both involve writing some Python code in a Jupyter Notebook.

There are two ways to access the supplemental Jupyter Notebook:

-   **Option 1 (preferred)**: Set up a Jupyter Notebook environment locally, use `git` to clone our [course repository](https://github.com/eecs245/fa26-code/tree/main), and open `labs/lab01/lab01.ipynb`. For instructions on how to do this, see the [Environment Setup](https://eecs245.org/fa26/env-setup) page of the course website.

-   **Option 2**: Click [here](https://datahub.eecs245.org/hub/user-redirect/git-pull?repo=https%3A%2F%2Fgithub.com%2Feecs245%2Ffa26-code&urlpath=tree%2Ffa26-code%2Flabs%2Flab01%2Flab01.ipynb&branch=main) to open `lab01.ipynb` on DataHub. Before doing so, read the instructions on the [Environment Setup](https://eecs245.org/fa26/env-setup/#option-2-using-the-eecs-245-datahub) page on how to use the DataHub.

Read the Environment Setup section of the course website, [eecs245.org/fa26/env-setup](https://eecs245.org/fa26/env-setup/), for detailed steps on setting up a local environment on your machine. Take the time to follow the steps under **Option 1: Local Setup**, and let us know if you have any questions.

Then, open the notebook `labs/lab01/lab01.ipynb`, read it, and complete the tasks inside. Once you're done, let your TA know that you're ready to be checked off.

**Optionally**, you can submit your completed notebook itself to the Lab 1 Notebook (for practice) assignment on Pensive; this is not required for credit, but it's a good way to practice submitting code to Pensive, which you'll need to do for some homeworks.

---

## Activity 3: Running Mean

Over the break, you ran a hot chocolate stand. On days 1 through 5 (inclusive), you averaged 50 dollars per day in sales. On days 6 and 7, you averaged 22 dollars per day in sales. What were your average daily sales from days 1 through 7?



---

## Activity 4: A New Meaning

Over the break, in addition to running your hot chocolate stand, you took a road trip to Chicago, 240 miles away.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
For the first 120 miles, you averaged 80 miles per hour (mph). For the second 120 miles, you averaged 50 mph. What was your average speed throughout the entire journey? Leave your answer unsimplified in terms of fractions, but plug it into a calculator to get an approximation.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Suppose, instead, you drove 3 segments of 80 miles each, in which you averaged 80 mph, 80 mph, and 50 mph. What was your average speed throughout the entire journey?



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
In general, suppose you drove <span class="math-inline">\\(n\\)</span> segments of equal length, and averaged <span class="math-inline">\\(x&#95;i\\)</span> mph in segment <span class="math-inline">\\(i\\)</span> (<span class="math-inline">\\(i = 1, 2, ..., n\\)</span>). What was your average speed throughout the entire journey? Give your answer using **summation notation**. Your answer is the formula for the **harmonic mean** of the numbers <span class="math-inline">\\(x&#95;1, x&#95;2, ..., x&#95;n\\)</span>.



</div>
</div>

</div>

---

## Activity 5: The Meaning of Calculus

Here, we'll review key ideas from Calculus 1. If you'd like a refresher, see [Appendix 2](https://notes.eecs245.org/math-foundations/derivatives/) of the course notes, [notes.eecs245.org](https://notes.eecs245.org).

Consider the function:

<div class="math-display">
$$
f(x) = (x-3)^2 + (x-4)^2 + (x-5)^2 + (x - 16)^2
$$
</div>

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
What is the shape of <span class="math-inline">\\(f(x)\\)</span>? Your answer should be a single word.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Find <span class="math-inline">\\(\frac{\text{d}f}{\text{d}x}\\)</span>, the derivative of <span class="math-inline">\\(f(x)\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
Find <span class="math-inline">\\(x^{\ast}\\)</span>, the value of <span class="math-inline">\\(x\\)</span> that minimizes <span class="math-inline">\\(f(x)\\)</span>, and prove that it is indeed a minimum, rather than a maximum.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">d)</div>
<div class="assignment-part-content" markdown="1">
What does the value of <span class="math-inline">\\(x^{\ast}\\)</span> have to do with the numbers 3, 4, 5, and 16?



</div>
</div>

</div>

---

## Activity 6: Basics of Summation Notation

Here, we'll review the basics of summation notation. If you'd like a refresher, see [Appendix 1](https://notes.eecs245.org/math-foundations/summation/) of the course notes, [notes.eecs245.org](https://notes.eecs245.org).

Consider the following formula involving the first <span class="math-inline">\\(n\\)</span> natural numbers, <span class="math-inline">\\(1,2,\dots, n\\)</span>.

<div class="math-display">
$$
1 + 2 + 3 + \ldots + n = \sum_{i=1}^n i = \frac{n(n+1)}{2}
$$
</div>

 **Using the fact above**, find <span class="math-inline">\\(\displaystyle \sum&#95;{k = 4}^{12} (k+2)\\)</span>. Verify your answer by calculating the sum directly.



---

{: .yellow }
> **The rest of this worksheet is extra practice. Don't feel pressured to answer all of these problems in lab, but make sure to attempt them at some point.**

## Activity 7: The Meaning of Calculus, Continued

<div class="math-display">
$$
f(x) = (x-3)^2 + (x-4)^2 + (x-5)^2 + (x - 16)^2
$$
</div>

For each of the following functions <span class="math-inline">\\(g(x)\\)</span>, identify all extrema (that is, maximums and/or minimums). You don't need to take the derivative in each case, but explain your reasoning.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(g(x) = \frac{1}{4} f(x)\\)</span>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(g(x) = -f(2x)\\)</span>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(g(x) = \sqrt{f(x)}\\)</span>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">d)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(g(x) = f(x) + cx^2\\)</span>, where <span class="math-inline">\\(c \in \mathbb{R}\\)</span> (Hint: This may take more effort than the previous 4 did.)



</div>
</div>

</div>

---

## Activity 8: Summation Notation Properties

Suppose <span class="math-inline">\\(x&#95;1, x&#95;2, \dots, x&#95;n\\)</span> and <span class="math-inline">\\(y&#95;1, y&#95;2, \dots, y&#95;n\\)</span> are both lists of numbers. Determine whether each of the following expressions is true or false.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(\displaystyle \sum&#95;{i=1}^n (a x&#95;i + b) = a \sum&#95;{i=1}^n x&#95;i + bn\\)</span>, where <span class="math-inline">\\(a\\)</span> and <span class="math-inline">\\(b\\)</span> are constants.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(\displaystyle \sum&#95;{i=1}^n (x&#95;i + y&#95;i)^2=\sum&#95;{i=1}^n x&#95;i^2 + \sum&#95;{i=1}^n y&#95;i^2\\)</span>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(\displaystyle \sum&#95;{i=2}^n x&#95;i=\sum&#95;{i=2}^k x&#95;i + \sum&#95;{i=k}^n x&#95;i\\)</span>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">d)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(\displaystyle \sum&#95;{i=1}^n (x&#95;i - \bar{x})=\sum&#95;{i=1}^n x&#95;i - n\bar x\\)</span>, where <span class="math-inline">\\(\displaystyle \bar{x}=\frac{1}{n}\sum&#95;{i=1}^{n}x&#95;i\\)</span>



</div>
</div>

</div>

---

## Activity 9: Manipulating Sums

Consider the following summations involving the first <span class="math-inline">\\(n\\)</span> natural numbers, <span class="math-inline">\\(1, 2, 3, ..., n\\)</span>.

<div class="math-display">
$$
\begin{align*}
1 + 2 + 3 + \ldots + n &= \sum_{i=1}^n i = \frac{n(n+1)}{2} \\\\
1^2 + 2^2 + 3^2 + \ldots + n^2 &= \sum_{i=1}^n i^2 = \frac{n(n+1)(2n+1)}{6}
\end{align*}
$$
</div>

Using the formulas above, determine the values of each of the following sums.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(\displaystyle \sum&#95;{i = 5}^{15} i^2\\)</span>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(\displaystyle \sum&#95;{i = 4}^{9} 3\\)</span>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(\displaystyle \sum&#95;{j = 1}^{20} (1 - 3j)^2\\)</span>


</div>
</div>

</div>

{% endraw %}
