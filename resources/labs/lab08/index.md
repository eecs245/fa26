---
layout: page
title: "Lab 8: Linear Transformations, Inverses, and Projections"
description: "Lab 8: Linear Transformations, Inverses, and Projections activities."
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
.main-content .assignment-list > li {
  display: list-item;
}
.main-content .assignment-list > li::before {
  content: none;
}
.main-content ul.assignment-list {
  list-style-type: disc;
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
/* Answer-choice matrices should size to their labels, not theme column minima. */
.main-content table.answer-choice-table th,
.main-content table.answer-choice-table td {
  min-width: 0;
  padding: 0.35rem 0.4rem;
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

# Lab 8: Linear Transformations, Inverses, and Projections

**due** by the end of your lab section on Wednesday, October 28th, 2026

<div class="assignment-actions">
<a class="btn btn-info assignment-pdf-button" href="/fa26/resources/labs/lab08/lab08.pdf" target="_blank">View as PDF ✏️</a>
</div>

{: .yellow }
<div markdown="1">
Each lab worksheet will contain several activities, some of which will involve writing code and others that will involve writing math on paper. To receive credit for a lab, you must complete all activities and show your lab TA by the end of the lab section.

While you must get checked off by your lab TA **individually**, we encourage you to form groups with 1-2 other students to complete the activities together.
</div>

---

## Activities

- [Activity 1: PrairieLearn Practice Problems](#activity-1-prairielearn-practice-problems)
- [Activity 2: Symbolic Inverses](#activity-2-symbolic-inverses)
- [Activity 3: Can $A$ Be Invertible?](#activity-3-can-a-be-invertible)
- [Activity 4: Linear Transformations](#activity-4-linear-transformations)
- [Activity 5: Projecting onto the Column Space](#activity-5-projecting-onto-the-column-space)

---

## Recap: Linear Transformations ([Chapter 6.1](https://notes.eecs245.org/linear-transformations-and-projections/linear-transformations/)) and Inverses ([Chapter 6.2](https://notes.eecs245.org/linear-transformations-and-projections/inverses/))

<ul class="assignment-list" markdown="1" data-item-count="4">
<li markdown="1">

A linear transformation is a function <span class="math-inline">\\(\mathbb{R}^d \to \mathbb{R}^n\\)</span> such that

<div class="math-display">
$$
f(\vec x + \vec y) = f(\vec x) + f(\vec y), \qquad f(c \vec x) = c f(\vec x)
$$
</div>

<ul class="assignment-list" markdown="1" data-item-count="2">
<li markdown="1">

Every linear transformation has a corresponding <span class="math-inline">\\(n \times d\\)</span> matrix <span class="math-inline">\\(A\\)</span> where <span class="math-inline">\\(f(\vec x) = A \vec x\\)</span>.

</li>
<li markdown="1">

If <span class="math-inline">\\(A\\)</span> is square, then <span class="math-inline">\\(f(\vec x) = A \vec x\\)</span> is a function from <span class="math-inline">\\(\mathbb{R}^n\\)</span> to <span class="math-inline">\\(\mathbb{R}^n\\)</span>, and <span class="math-inline">\\(A\\)</span> is invertible if and only if the function <span class="math-inline">\\(f\\)</span> is invertible.

</li>
</ul>
</li>
<li markdown="1">

An <span class="math-inline">\\(n \times n\\)</span> square matrix <span class="math-inline">\\(A\\)</span> is **invertible** if and only if <span class="math-inline">\\(\text{rank}(A) = n\\)</span>, which also means that <span class="math-inline">\\(A\\)</span>'s columns are linearly independent (along with several other equivalent conditions).

</li>
<li markdown="1">

If <span class="math-inline">\\(A\\)</span> is invertible, then its **inverse** <span class="math-inline">\\(A^{-1}\\)</span> is the **unique** <span class="math-inline">\\(n \times n\\)</span> matrix such that <span class="math-inline">\\(AA^{-1}=I=A^{-1}A\\)</span>.

</li>
<li markdown="1">

The **determinant** of an <span class="math-inline">\\(n \times n\\)</span> square matrix <span class="math-inline">\\(A\\)</span>, denoted <span class="math-inline">\\(\text{det}(A)\\)</span>, is defined so that <span class="math-inline">\\(|\text{det}(A)|\\)</span> is the <span class="math-inline">\\(n\\)</span>-dimensional volume of the parallelepiped spanned by the columns of <span class="math-inline">\\(A\\)</span>.

<ul class="assignment-list" markdown="1" data-item-count="3">
<li markdown="1">

If <span class="math-inline">\\(\text{det}(A) = 0\\)</span>, then <span class="math-inline">\\(A\\)</span> is not invertible.

</li>
<li markdown="1">

If <span class="math-inline">\\(A = \begin{bmatrix} a &amp; b \\\\ c &amp; d \end{bmatrix}\\)</span>, then <span class="math-inline">\\(\text{det}(A) = ad - bc\\)</span> and <span class="math-inline">\\(A^{-1} = \frac{1}{ad - bc} \begin{bmatrix} d &amp; -b \\\\ -c &amp; a \end{bmatrix}\\)</span>.

</li>
<li markdown="1">

The determinant satisfies several properties, including that <span class="math-inline">\\(\text{det}(AB) = \text{det}(A) \text{det}(B)\\)</span> and <span class="math-inline">\\(\text{det}(A^T) = \text{det}(A)\\)</span>.

</li>
</ul>
</li>
</ul>

---

## Activity 1: PrairieLearn Practice Problems

We're testing out a new website for practicing linear algebra problems: PrairieLearn.

On the course website, under Lab 8, click the "PrairieLearn" link to access the relevant problems for this activity. It consists of 6 problems, each worth 1 point. The numbers in the problems are randomized; everyone will receive slightly different problems.

You can also [**access the problems here**](https://us.prairielearn.com/pl/course_instance/236398/assessment/2742917) when reviewing.

To get credit for Activity 1, you must **eventually** correctly answer all 6 problems, earning a score of 6/6. If you answer a problem incorrectly, click "New Variant" to generate a new version and then try again. There is no penalty for answering a problem incorrectly, as long as you eventually get it correct.

To get checked off for Activity 1, show your lab TA that you have earned a score of 6/6 on PrairieLearn.

If you can't access PrairieLearn, post on Ed or email Suraj.

---

## Activity 2: Symbolic Inverses

Given that <span class="math-inline">\\(A\\)</span> is an invertible <span class="math-inline">\\(n \times n\\)</span> matrix that satisfies <span class="math-inline">\\(A^4 - 3A^2 + 2A - 4I = 0\\)</span>, find an expression for <span class="math-inline">\\(A^{-1}\\)</span> in terms of <span class="math-inline">\\(A\\)</span>.



---

## Activity 3: Can <span class="math-inline">\\(A\\)</span> Be Invertible?

Suppose <span class="math-inline">\\(A\\)</span> is a <span class="math-inline">\\(3\times3\\)</span> matrix such that

<div class="math-display">
$$
A\begin{bmatrix}5\\\\-1\\\\2\end{bmatrix}
=A\begin{bmatrix}1\\\\3\\\\2\end{bmatrix}
$$
</div>

 Is <span class="math-inline">\\(A\\)</span> invertible? Why or why not?



---

## Activity 4: Linear Transformations

[**Watch the TA walkthrough for Activity 4.**](https://youtu.be/r5N26V-WEaA)

<center><iframe width="560" height="315" src="https://www.youtube.com/embed/r5N26V-WEaA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></center>

Suppose <span class="math-inline">\\(f: \mathbb{R}^3 \to \mathbb{R}^3\\)</span> is a linear transformation represented by the matrix <span class="math-inline">\\(A\\)</span>.

Furthermore, suppose that <span class="math-inline">\\(f\left(\begin{bmatrix} 1 \\\\ 0 \\\\ 0 \end{bmatrix}\right) = \begin{bmatrix} 0 \\\\ 3 \\\\ 4 \end{bmatrix}\\)</span>, <span class="math-inline">\\(f\left(\begin{bmatrix} 0 \\\\ 10 \\\\ 0 \end{bmatrix}\right) = \begin{bmatrix} 0 \\\\ 4 \\\\ -3 \end{bmatrix}\\)</span>, and <span class="math-inline">\\(f\left(\begin{bmatrix} 0 \\\\ 0 \\\\ 1 \end{bmatrix}\right) = \begin{bmatrix} 1 \\\\ 0 \\\\ 0 \end{bmatrix}\\)</span>.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Find <span class="math-inline">\\(f\left(\begin{bmatrix} 2 \\\\ 1 \\\\ 2 \end{bmatrix}\right)\\)</span>. **After that**, find the matrix <span class="math-inline">\\(A\\)</span> corresponding to <span class="math-inline">\\(f\\)</span>, i.e. where <span class="math-inline">\\(f(\vec x) = A \vec x\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Find a **diagonal** matrix <span class="math-inline">\\(D\\)</span> and an **orthogonal** matrix <span class="math-inline">\\(Q\\)</span> such that <span class="math-inline">\\(A = QD\\)</span>. (Not every matrix can be written in this form, but this particular <span class="math-inline">\\(A\\)</span> can.) Then, describe **in English** how <span class="math-inline">\\(f\\)</span> transforms a vector <span class="math-inline">\\(\vec x\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
Using your <span class="math-inline">\\(A = QD\\)</span> decomposition from part **b)**, find <span class="math-inline">\\(A^{-1}\\)</span>.

<em>Hint: Recall that for orthogonal matrices, <span class="math-inline">\\(QQ^T = Q^TQ = I\\)</span>. And, for any invertible matrices <span class="math-inline">\\(A\\)</span> and <span class="math-inline">\\(B\\)</span>, <span class="math-inline">\\((AB)^{-1} = B^{-1}A^{-1}\\)</span>.</em>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">d)</div>
<div class="assignment-part-content" markdown="1">
Using the scaling factors from part **b)**, find <span class="math-inline">\\(|\text{det}(A)|\\)</span>. (You can verify your work using the formula in [Chapter 6.1](https://notes.eecs245.org/linear-transformations-and-projections/linear-transformations/#the-determinant).)



</div>
</div>

</div>

---

## Activity 5: Projecting onto the Column Space

The next big idea in the course is finding the projection of a vector <span class="math-inline">\\(\vec y\in\mathbb R^n\\)</span> onto the column space of an <span class="math-inline">\\(n\times d\\)</span> matrix <span class="math-inline">\\(X\\)</span>.

Let

<div class="math-display">
$$
X=\begin{bmatrix}2&1\\\\0&-3\\\\0&0\end{bmatrix},\qquad
\vec y=\begin{bmatrix}2\\\\3\\\\4\end{bmatrix}
$$
</div>

<img src="imgs/tikz-1d585341dbc8.png" alt="Figure from the assignment PDF" style="display: block; margin-left: auto; margin-right: auto; width: 60%; max-width: 100%;">

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Fill in the blank: <span class="math-inline">\\(\text{colsp}(X)\\)</span> is a \_\_\_\_ in <span class="math-inline">\\(\mathbb R^3\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Which vector in <span class="math-inline">\\(\text{colsp}(X)\\)</span> is closest to <span class="math-inline">\\(\vec y\\)</span>? Normally, this would require more calculation, but it is possible to see the answer here without much work. Explain your thought process.



We'll call the vector you found <span class="math-inline">\\(\vec p\\)</span>.

</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
Find the error vector <span class="math-inline">\\(\vec e=\vec y-\vec p\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">d)</div>
<div class="assignment-part-content" markdown="1">
Verify that <span class="math-inline">\\(\vec e\\)</span> is orthogonal to each column of <span class="math-inline">\\(X\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">e)</div>
<div class="assignment-part-content" markdown="1">
Find <span class="math-inline">\\(\vec w^{\ast}\in\mathbb R^2\\)</span> such that <span class="math-inline">\\(X\vec w^{\ast}=\vec p\\)</span>.



We were able to find <span class="math-inline">\\(\vec p\\)</span> without much calculation because of the particular <span class="math-inline">\\(X\\)</span> and <span class="math-inline">\\(\vec y\\)</span> we chose. But we need a **more general-purpose solution**, one that works for any <span class="math-inline">\\(n\times d\\)</span> matrix <span class="math-inline">\\(X\\)</span> and any <span class="math-inline">\\(\vec y\in\mathbb R^n\\)</span>. We can't rely on being able to see the answer, especially when <span class="math-inline">\\(n&gt;3\\)</span>!

**Important: Every vector in <span class="math-inline">\\(\text{colsp}(X)\\)</span> can be written as <span class="math-inline">\\(X\vec w\\)</span> for some <span class="math-inline">\\(\vec w\in\mathbb R^d\\)</span>.**

Our goal is to find <span class="math-inline">\\(\vec w\\)</span> so that the error <span class="math-inline">\\(\vec e=\vec y-X\vec w\\)</span> is orthogonal to every column of <span class="math-inline">\\(X\\)</span>. Let <span class="math-inline">\\(\vec x^{(1)},\ldots,\vec x^{(d)}\\)</span> be the columns of <span class="math-inline">\\(X\\)</span>.

</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">f)</div>
<div class="assignment-part-content" markdown="1">
Fill in the blank: For <span class="math-inline">\\(\vec e\\)</span> to be orthogonal to every column of <span class="math-inline">\\(X\\)</span>, we need

<div class="math-display">
$$
\vec x^{(1)}\cdot\vec e=0,\quad\ldots,\quad\vec x^{(d)}\cdot\vec e=0,
$$
</div>

 which we can write as a single matrix-vector product:

<div class="math-display">
$$
\_\_\_\_\;\vec e=\vec0
$$
</div>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">g)</div>
<div class="assignment-part-content" markdown="1">
Substitute <span class="math-inline">\\(\vec e=\vec y-X\vec w\\)</span> into your equation and rearrange it to fill in the blanks below. This is called the **normal equation**.

<div class="math-display">
$$
\underbrace{\_\_\_\_}_{d\times d}\,\vec w
=\underbrace{\_\_\_\_}_{d\times1}
$$
</div>



The normal equation describes the condition we want for any <span class="math-inline">\\(n\times d\\)</span> matrix <span class="math-inline">\\(X\\)</span>. To solve it using an inverse, we'll now assume that <span class="math-inline">\\(X\\)</span>'s columns are linearly independent.

</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">h)</div>
<div class="assignment-part-content" markdown="1">
Explain why <span class="math-inline">\\(X^TX\\)</span> is invertible under this assumption. <em>Hint: Recall that <span class="math-inline">\\(\text{rank}(X^TX)=\text{rank}(X)\\)</span>, as explained in <a href="https://www.youtube.com/watch?v=hOyaHqGmO1I">this video</a>.</em>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">i)</div>
<div class="assignment-part-content" markdown="1">
Solve the normal equation for <span class="math-inline">\\(\vec w\\)</span> by multiplying both sides by an appropriate inverse. Call your solution <span class="math-inline">\\(\vec w^{\ast}\\)</span>.



The closest vector in <span class="math-inline">\\(\text{colsp}(X)\\)</span> to <span class="math-inline">\\(\vec y\\)</span> is <span class="math-inline">\\(\vec p=X\vec w^{\ast}\\)</span>. We call <span class="math-inline">\\(\vec p\\)</span> the **projection** of <span class="math-inline">\\(\vec y\\)</span> onto <span class="math-inline">\\(\text{colsp}(X)\\)</span>.

Now, let's try our method with a different <span class="math-inline">\\(X\\)</span>:

<div class="math-display">
$$
X=\begin{bmatrix}1&1\\\\1&-1\\\\1&0\end{bmatrix},\qquad
\vec y=\begin{bmatrix}2\\\\3\\\\4\end{bmatrix}
$$
</div>

</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">j)</div>
<div class="assignment-part-content" markdown="1">
Use the normal equation to find <span class="math-inline">\\(\vec w^{\ast}\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">k)</div>
<div class="assignment-part-content" markdown="1">
Find the projection <span class="math-inline">\\(\vec p\\)</span> of <span class="math-inline">\\(\vec y\\)</span> onto <span class="math-inline">\\(\text{colsp}(X)\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">l)</div>
<div class="assignment-part-content" markdown="1">
Find the error vector <span class="math-inline">\\(\vec e=\vec y-\vec p\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">m)</div>
<div class="assignment-part-content" markdown="1">
Why do the components of <span class="math-inline">\\(\vec e\\)</span> sum to 0 in this example, but not in the first example in this activity?


</div>
</div>

</div>

{% endraw %}
