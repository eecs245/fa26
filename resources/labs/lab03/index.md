---
layout: page
title: "Lab 3: Introduction to Vectors"
description: "Lab 3: Introduction to Vectors activities."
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

# Lab 3: Introduction to Vectors

**due** by the end of your lab section on Wednesday, September 16th, 2026

<div class="assignment-actions">
<a class="btn btn-info assignment-pdf-button" href="/fa26/resources/labs/lab03/lab03.pdf" target="_blank">View as PDF ✏️</a>
</div>

{: .yellow }
<div markdown="1">
Each lab worksheet will contain several activities, some of which will involve writing code and others that will involve writing math on paper. To receive credit for a lab, you must complete all activities and show your lab TA by the end of the lab section.

While you must get checked off by your lab TA **individually**, we encourage you to form groups with 1-2 other students to complete the activities together.
</div>

---

## Activities

- [Activity 1: Transformed Data](#activity-1-transformed-data)
- [Activity 2: Triangle Inequality](#activity-2-triangle-inequality)
- [Activity 3: Linear Combinations](#activity-3-linear-combinations)
- [Activity 4: Arrays in NumPy](#activity-4-arrays-in-numpy)
- [Activity 5: The Dot Product](#activity-5-the-dot-product)
- [Activity 6: Angles and Orthogonality](#activity-6-angles-and-orthogonality)

---

In each category, select the option that best describes your (honest) thoughts towards this class so far.

**i. Difficulty**

<span class="mc-bubble" aria-hidden="true"></span> Way harder than I expected

<span class="mc-bubble" aria-hidden="true"></span> Harder than I expected

<span class="mc-bubble" aria-hidden="true"></span> About as hard as I expected

<span class="mc-bubble" aria-hidden="true"></span> Easier than I expected

<span class="mc-bubble" aria-hidden="true"></span> Way easier than I expected

**ii. Interest**

<span class="mc-bubble" aria-hidden="true"></span> Way more interesting than I expected

<span class="mc-bubble" aria-hidden="true"></span> More interesting than I expected

<span class="mc-bubble" aria-hidden="true"></span> About as interesting as I expected

<span class="mc-bubble" aria-hidden="true"></span> Less interesting than I expected

<span class="mc-bubble" aria-hidden="true"></span> Way less interesting than I expected

Any immediate action items we can take to make your experience better?

---

## Activity 1: Transformed Data

Let's begin by reviewing how transforming a dataset affects a fitted simple linear model.

Suppose we're given a dataset of <span class="math-inline">\\(n\\)</span> points, <span class="math-inline">\\((x&#95;1, y&#95;1), (x&#95;2, y&#95;2), \dots, (x&#95;n, y&#95;n)\\)</span>, where <span class="math-inline">\\(\bar{x}\\)</span> is the mean of <span class="math-inline">\\(x&#95;1, x&#95;2, \dots, x&#95;n\\)</span> and <span class="math-inline">\\(\bar{y}\\)</span> is the mean of <span class="math-inline">\\(y&#95;1, y&#95;2, \dots, y&#95;n\\)</span>.

Using this dataset, we create a *transformed* dataset of <span class="math-inline">\\(n\\)</span> points, <span class="math-inline">\\((x&#95;1', y&#95;1'), (x&#95;2', y&#95;2'), \dots, (x&#95;n', y&#95;n')\\)</span>, where:

<div class="math-display">
$$
x_i' = 4x_i - 3 \qquad y_i' = y_i + 24
$$
</div>

So the transformed dataset is of the form

<div class="math-display">
$$
(4x_1-3, y_1+24), (4x_2-3, y_2+24), \dots, (4x_n-3, y_n+24)
$$
</div>

We decide to fit a simple linear model <span class="math-inline">\\(h(x&#95;i') = w&#95;0 + w&#95;1 x&#95;i'\\)</span> on the transformed dataset using squared loss. We find that <span class="math-inline">\\(w&#95;0^{\ast} = 7\\)</span> and <span class="math-inline">\\(w&#95;1^{\ast} = 2\\)</span>, so <span class="math-inline">\\(h^{\ast}(x&#95;i') = 7 + 2x&#95;i'\\)</span>.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Suppose we were to fit a simple linear model through the original dataset, again using squared loss. What would the optimal slope on the original dataset be?



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Recall, the model <span class="math-inline">\\(h^{\ast}(x&#95;i') = w&#95;0 + w&#95;1 x&#95;i'\\)</span> was fit on the transformed dataset, introduced above. <span class="math-inline">\\(h^{\ast}(x&#95;i')\\)</span> happens to pass through the point <span class="math-inline">\\((\bar{x}, \bar{y})\\)</span>. What is the value of <span class="math-inline">\\(\bar{x}\\)</span>? Give your answer as an integer with no variables. <em>Hint: What else does <span class="math-inline">\\(h^{\ast}(x&#95;i')\\)</span> pass through?</em>



</div>
</div>

</div>

---

## Recap: Vectors

Now that we've reviewed simple linear regression, let's turn to vectors. The next three activities explore vector lengths, linear combinations, and their implementation in NumPy.

<ul class="assignment-list" markdown="1" data-item-count="2">
<li markdown="1">

([Chapters 3.1](https://notes.eecs245.org/vectors/vectors-and-linear-combinations/) and [3.2](https://notes.eecs245.org/vectors/norms/)) The **norm** of a vector <span class="math-inline">\\(\vec v \in \mathbb{R}^n\\)</span> measures its length:

<div class="math-display">
$$
\lVert \vec v \rVert = \sqrt{v_1^2 + v_2^2 + \dots + v_n^2}
$$
</div>

 This is the default norm for vectors in <span class="math-inline">\\(\mathbb{R}^n\\)</span>, but other norms exist.

</li>
<li markdown="1">

([3.1](https://notes.eecs245.org/vectors/vectors-and-linear-combinations/)) A **linear combination** of the vectors <span class="math-inline">\\(\vec v&#95;1,\vec v&#95;2, \dots,\vec v&#95;d\\)</span> is any vector that can be written as

<div class="math-display">
$$
a_1\vec v_1 + a_2\vec v_2+\dots+a_d\vec v_d
$$
</div>

 where <span class="math-inline">\\(a&#95;1, a&#95;2, \dots, a&#95;d\\)</span> are scalars. We can think of this as taking bits of each vector and adding them together. The <span class="math-inline">\\(a&#95;i\\)</span>'s are called the **coefficients** of the linear combination.

</li>
</ul>

---

## Activity 2: Triangle Inequality

We first use norms to compare the length of a sum with the lengths of the original vectors. The triangle inequality states that for any two vectors <span class="math-inline">\\(\vec u, \vec v \in \mathbb{R}^n:\\)</span>

<div class="math-display">
$$
\lVert \vec u + \vec v \rVert \leq \lVert \vec u \rVert + \lVert \vec v \rVert
$$
</div>

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
**For the vectors <span class="math-inline">\\(\vec u = \begin{bmatrix} 4 \\\\ 3 \end{bmatrix}\\)</span> and <span class="math-inline">\\(\vec v = \begin{bmatrix} -1 \\\\ -3 \end{bmatrix}\\)</span>**, verify that the triangle inequality holds. That is, show that the left-hand side is less than or equal to the right-hand side.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Find two **different** vectors <span class="math-inline">\\(\vec x, \vec y \in \mathbb{R}^2\\)</span> such that the triangle inequality achieves **equality**, i.e. where

<div class="math-display">
$$
\lVert \vec x + \vec y \rVert = \lVert \vec x \rVert + \lVert \vec y \rVert
$$
</div>

What is the relationship between the <span class="math-inline">\\(\vec x\\)</span> and <span class="math-inline">\\(\vec y\\)</span> you found?



</div>
</div>

</div>

---

## Activity 3: Linear Combinations

Next, we'll look at which vectors we can form by scaling and adding other vectors.

Let <span class="math-inline">\\(\vec u = \begin{bmatrix} 4 \\\\ 3 \end{bmatrix}\\)</span>, <span class="math-inline">\\(\vec v = \begin{bmatrix} -1 \\\\ -3 \end{bmatrix}\\)</span>, and <span class="math-inline">\\(\vec w = \begin{bmatrix} -6 \\\\ 9 \end{bmatrix}\\)</span>.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Find values of <span class="math-inline">\\(a\\)</span> and <span class="math-inline">\\(b\\)</span> such that <span class="math-inline">\\(a \vec u + b \vec v = \vec w\\)</span>. By finding <span class="math-inline">\\(a\\)</span> and <span class="math-inline">\\(b\\)</span>, you have written <span class="math-inline">\\(\vec w\\)</span> as a **linear combination** of <span class="math-inline">\\(\vec u\\)</span> and <span class="math-inline">\\(\vec v\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Now, try and write <span class="math-inline">\\(\vec w\\)</span> as a linear combination of <span class="math-inline">\\(\vec u\\)</span>, <span class="math-inline">\\(\vec v\\)</span>, and <span class="math-inline">\\(\begin{bmatrix} 2 \\\\ 1 \end{bmatrix}\\)</span>. In other words, try and find values of <span class="math-inline">\\(a\\)</span>, <span class="math-inline">\\(b\\)</span>, and <span class="math-inline">\\(c\\)</span> such that

<div class="math-display">
$$
a \begin{bmatrix} 4 \\\\ 3 \end{bmatrix} + b \begin{bmatrix} -1 \\\\ -3 \end{bmatrix} + c \begin{bmatrix} 2 \\\\ 1 \end{bmatrix} = \vec w
$$
</div>

What happens? Why?



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
Now, try and write <span class="math-inline">\\(\vec w\\)</span> as a linear combination of <span class="math-inline">\\(\begin{bmatrix} 2 \\\\ 1 \end{bmatrix}\\)</span> and <span class="math-inline">\\(\begin{bmatrix} -4 \\\\ -2 \end{bmatrix}\\)</span>. What happens? Why?



</div>
</div>

</div>

---

## Activity 4: Arrays in NumPy

Now, put vector operations into practice using NumPy arrays. Instead of writing code in a separate Jupyter Notebook for this lab, you will interact with the code cells that exist in the course notes.

In particular, go to [Chapter 3.2](https://notes.eecs245.org/vectors/norms/) of the course notes, scroll all the way to the bottom, and complete **Activity 5** there. To get checked off, show your lab TA that you've completed the activity --- there's no need to submit your code anywhere.

**Introduction: The Dot Product**

So far, we've measured vector lengths and formed linear combinations. The dot product gives us a way to compare the directions of two vectors. We will study this in tomorrow's lecture; use the definitions below to explore it in the next two activities.

<ul class="assignment-list" markdown="1" data-item-count="3">
<li markdown="1">

([3.3](https://notes.eecs245.org/vectors/dot-product/)) The **dot product** of two vectors <span class="math-inline">\\(\vec u, \vec v \in \mathbb{R}^n\\)</span> is defined as:

<div class="math-display">
$$
\vec u \cdot \vec v = \begin{bmatrix}u_1 \\\\ u_2 \\\\ \dots \\\\ u_n\end{bmatrix} \cdot \begin{bmatrix}v_1 \\\\ v_2 \\\\ \dots \\\\ v_n\end{bmatrix} = u_1v_1 + u_2v_2 + \dots + u_nv_n
$$
</div>

 The result is a **scalar**, not another vector.

</li>
<li markdown="1">

([3.3](https://notes.eecs245.org/vectors/dot-product/)) The dot product also has a geometric definition, involving the norms (lengths) of two nonzero vectors and the angle between them:

<div class="math-display">
$$
\vec u \cdot \vec v = ||\vec u|| ||\vec v|| \text{cos}\theta
$$
</div>

</li>
<li markdown="1">

([3.3](https://notes.eecs245.org/vectors/dot-product/)) The key takeaway from the dot product is that it tells us how similar the directions of two vectors are. When two vectors have a dot product of 0, they are **orthogonal**. For two nonzero vectors, this means that the angle between them is <span class="math-inline">\\(90^\circ\\)</span>.

</li>
</ul>

---

## Activity 5: The Dot Product

For each pair of vectors below, (1) draw them on the grid to the right and (2) compute their dot product using the component-wise definition.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(\begin{bmatrix} 8 \\\\ 6 \end{bmatrix} \text { and } \begin{bmatrix} 1 \\\\ 0 \end{bmatrix}\\)</span>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(\begin{bmatrix} 8 \\\\ 6 \end{bmatrix} \text { and } \begin{bmatrix} -2 \\\\ 0 \end{bmatrix}\\)</span>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(\begin{bmatrix} 8 \\\\ 6 \end{bmatrix} \text { and } \begin{bmatrix} 6 \\\\ 8 \end{bmatrix}\\)</span>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">d)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(\begin{bmatrix} 8 \\\\ 6 \end{bmatrix} \text { and } \begin{bmatrix} 8 \\\\ 6 \end{bmatrix}\\)</span>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">e)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(\begin{bmatrix} 8 \\\\ 6 \end{bmatrix} \text { and } \begin{bmatrix} -3 \\\\ 4 \end{bmatrix}\\)</span>



<img src="imgs/activity-2-blank-grid.png" alt="image" style="width: 100%; max-width: 100%;">



</div>
</div>

</div>

---

## Activity 6: Angles and Orthogonality

In the previous activity, we computed dot products using vector components. Now, we will connect those calculations to angles using the geometric definition of the dot product.

<div class="math-display">
$$
\vec u \cdot \vec v = \begin{bmatrix}u_1 \\\\ u_2 \\\\ \dots \\\\ u_n\end{bmatrix} \cdot \begin{bmatrix}v_1 \\\\ v_2 \\\\ \dots \\\\ v_n\end{bmatrix} = u_1v_1 + u_2v_2 + \dots + u_nv_n
$$
</div>



<div class="math-display">
$$
\vec u \cdot \vec v = ||\vec u|| ||\vec v|| \text{cos}\theta
$$
</div>

 Let <span class="math-inline">\\(\vec w=\begin{bmatrix}5\\\\0\\\\-4\\\\1\end{bmatrix}\\)</span> and <span class="math-inline">\\(\vec x=\begin{bmatrix}9\\\\1\\\\2\\\\3\end{bmatrix}\\)</span>.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Find <span class="math-inline">\\(\vec w \cdot \vec x\\)</span>, <span class="math-inline">\\(\lVert \vec w \rVert\\)</span>, and <span class="math-inline">\\(\lVert \vec x \rVert\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Using the results of part **a)**, find the angle between <span class="math-inline">\\(\vec w\\)</span> and <span class="math-inline">\\(\vec x\\)</span>. Leave your answer in the form <span class="math-inline">\\(\cos^{-1}(\cdot)\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
What is <span class="math-inline">\\(\cos(90^\circ)\\)</span>? What does this have to do with orthogonality?


</div>
</div>

</div>

{% endraw %}
