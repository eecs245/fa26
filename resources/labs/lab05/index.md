---
layout: page
title: "Lab 5: Span, Linear Independence, and Subspaces"
description: "Lab 5: Span, Linear Independence, and Subspaces activities."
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

# Lab 5: Span, Linear Independence, and Subspaces

**due** by the end of your lab section on Wednesday, September 30th, 2026

<div class="assignment-actions">
<a class="btn btn-info assignment-pdf-button" href="/fa26/resources/labs/lab05/lab05.pdf" target="_blank">View as PDF ✏️</a>
</div>

{: .yellow }
<div markdown="1">
Each lab worksheet will contain several activities, some of which will involve writing code and others that will involve writing math on paper. To receive credit for a lab, you must complete Activities 1-4 and show your lab TA by the end of the lab section.

While you must get checked off by your lab TA **individually**, we encourage you to form groups with 1-2 other students to complete the activities together.
</div>

---

## Activities

- [Activity 1: Formal Definition of Linear Independence](#activity-1-formal-definition-of-linear-independence)
- [Activity 2: Thinking in Higher Dimensions](#activity-2-thinking-in-higher-dimensions)
- [Activity 3: Finding a Linearly Independent Subset](#activity-3-finding-a-linearly-independent-subset)
- [Activity 4: Finding Bases for Subspaces](#activity-4-finding-bases-for-subspaces)
- [Activity 5: Introduction to Subspaces](#activity-5-introduction-to-subspaces)
- [Activity 6: Finding Non-Examples of Subspaces](#activity-6-finding-non-examples-of-subspaces)

---

## Recap: Span, Linear Independence, Subspaces, Bases, and Dimension

<ul class="assignment-list" markdown="1" data-item-count="6">
<li markdown="1">

([Chapter 4.1](https://notes.eecs245.org/linear-independence/span/)) The **span** of a set of vectors is the set of all possible linear combinations of the vectors in the set.

<div class="math-display">
$$
\text{span}(\{\vec v_1, \vec v_2, \ldots, \vec v_d\}) = \{a_1 \vec v_1 + a_2 \vec v_2 + \cdots + a_d \vec v_d \mid a_1, a_2, \ldots, a_d \in \mathbb{R}\}
$$
</div>

<ul class="assignment-list" markdown="1" data-item-count="4">
<li markdown="1">

The span of one vector in <span class="math-inline">\\(\mathbb{R}^n\\)</span> is a line through the origin.

</li>
<li markdown="1">

The span of two **non-parallel** vectors in <span class="math-inline">\\(\mathbb{R}^n\\)</span> is a plane through the origin; this plane is called a **2-dimensional subspace** of <span class="math-inline">\\(\mathbb{R}^n\\)</span>.

</li>
<li markdown="1">

In general, the span of <span class="math-inline">\\(d\\)</span> vectors in <span class="math-inline">\\(\mathbb{R}^n\\)</span> is a subspace of <span class="math-inline">\\(\mathbb{R}^n\\)</span> of dimension <span class="math-inline">\\(0\\)</span> to <span class="math-inline">\\(d\\)</span>, depending on the vectors and their relationships.

</li>
<li markdown="1">

Think of a <span class="math-inline">\\(d\\)</span>-dimensional subspace of <span class="math-inline">\\(\mathbb{R}^n\\)</span> as a "slice" of <span class="math-inline">\\(\mathbb{R}^n\\)</span> that goes through the origin, in which you can move in <span class="math-inline">\\(d\\)</span> directions.

</li>
</ul>
</li>
<li markdown="1">

([Chapter 4.2](https://notes.eecs245.org/linear-independence/linear-independence/)) Intuitively, a set is **linearly independent** if none of the vectors in the set is a redundant building block: you can't create it from the other vectors.

Formally, <span class="math-inline">\\(\vec v&#95;1, \vec v&#95;2, \ldots, \vec v&#95;d\\)</span> are **linearly independent** if the only solution to

<div class="math-display">
$$
a_1 \vec v_1 + a_2 \vec v_2 + \cdots + a_d \vec v_d = \vec 0
$$
</div>

 is <span class="math-inline">\\(a&#95;1 = a&#95;2 = \cdots = a&#95;d = 0\\)</span>. If a set of vectors is not linearly independent, it is **linearly dependent**.

</li>
<li markdown="1">

([Chapter 4.3](https://notes.eecs245.org/linear-independence/vector-spaces-basis-dimension/)) A **subspace** <span class="math-inline">\\(S\\)</span> of a vector space <span class="math-inline">\\(V\\)</span> is a set of vectors where:

<ol class="assignment-list" markdown="1" data-item-count="3" start="1" style="list-style-type: decimal;">
<li markdown="1" value="1">

<span class="math-inline">\\(\vec{0} \in S\\)</span>

</li>
<li markdown="1" value="2">

<span class="math-inline">\\(\vec{u}, \vec{v} \in S \rightarrow \vec{u} + \vec{v} \in S\\)</span>

</li>
<li markdown="1" value="3">

<span class="math-inline">\\(\vec{u} \in S, c \in \mathbb{R} \rightarrow c\vec{u} \in S\\)</span>

</li>
</ol>

If you take any two vectors <span class="math-inline">\\(\vec{u}, \vec{v} \in S\\)</span>, then any linear combination <span class="math-inline">\\(c\vec{u}+d\vec{v}\\)</span> must also be in <span class="math-inline">\\(S\\)</span>.

</li>
<li markdown="1">

As an example, let's consider <span class="math-inline">\\(\mathbb{R}^2\\)</span>, which itself is a vector space.

<div style="text-align: center;">
<img src="imgs/lab06-lines.jpg" alt="image" style="width: 50%; max-width: 100%;">
</div>

<ul class="assignment-list" markdown="1" data-item-count="2">
<li markdown="1">

The line through the origin **is** a subspace of <span class="math-inline">\\(\mathbb{R}^2\\)</span>, with dimension 1. It is the span of the vector <span class="math-inline">\\(\begin{bmatrix}1 \\\\ 1\end{bmatrix}\\)</span>.

</li>
<li markdown="1">

The other line, however, is **not** a subspace of <span class="math-inline">\\(\mathbb{R}^2\\)</span>, since it doesn't pass through the origin.

</li>
</ul>
</li>
<li markdown="1">

A **basis** for a subspace <span class="math-inline">\\(S\\)</span> is a set of vectors that:

<ol class="assignment-list" markdown="1" data-item-count="2" start="1" style="list-style-type: decimal;">
<li markdown="1" value="1">

span all of <span class="math-inline">\\(S\\)</span>

</li>
<li markdown="1" value="2">

are linearly independent

</li>
</ol>

A basis for a subspace is a minimal set of vectors that spans the whole subspace. All subspaces have infinitely many bases. For example, <span class="math-inline">\\(\left \lbrace \begin{bmatrix} 1 \\\\ 0 \end{bmatrix}, \begin{bmatrix} 0 \\\\ 1 \end{bmatrix} \right\rbrace\\)</span> and <span class="math-inline">\\(\left \lbrace \begin{bmatrix} 1 \\\\ 1 \end{bmatrix}, \begin{bmatrix} 2 \\\\ 3 \end{bmatrix} \right\rbrace\\)</span> are both bases for <span class="math-inline">\\(\mathbb{R}^2\\)</span>.

</li>
<li markdown="1">

The **dimension** of a subspace <span class="math-inline">\\(S\\)</span>, denoted <span class="math-inline">\\(\text{dim}(S)\\)</span>, is the number of vectors in any basis for <span class="math-inline">\\(S\\)</span>.

</li>
</ul>

---

## Activity 1: Formal Definition of Linear Independence

Suppose <span class="math-inline">\\(\vec v&#95;1, \vec v&#95;2, \ldots, \vec v&#95;d \in \mathbb{R}^n\\)</span>, and that <span class="math-inline">\\(\vec b \in \text{span}(\lbrace\vec v&#95;1, \vec v&#95;2, \ldots, \vec v&#95;d\rbrace)\\)</span>.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Give a one sentence English explanation of what it means for <span class="math-inline">\\(\vec b \in \text{span}(\lbrace\vec v&#95;1, \vec v&#95;2, \ldots, \vec v&#95;d\rbrace)\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Suppose that <span class="math-inline">\\(a&#95;1 \vec v&#95;1 + a&#95;2 \vec v&#95;2 + \ldots + a&#95;d \vec v&#95;d = \vec b\\)</span> **and** <span class="math-inline">\\(c&#95;1 \vec v&#95;1 + c&#95;2 \vec v&#95;2 + \ldots + c&#95;d \vec v&#95;d = \vec b\\)</span>, where at least one of the <span class="math-inline">\\(a&#95;i\\)</span>'s is different from its corresponding <span class="math-inline">\\(c&#95;i\\)</span>.

Using the formal definition of linear independence from [Chapter 4.2](https://notes.eecs245.org/linear-independence/linear-independence/), determine whether or not <span class="math-inline">\\(\vec v&#95;1, \vec v&#95;2, \ldots, \vec v&#95;d\\)</span> are linearly independent, and prove your answer.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
Find another set of coefficients <span class="math-inline">\\(k&#95;1, k&#95;2, \ldots, k&#95;d\\)</span> such that

<div class="math-display">
$$
k_1 \vec v_1 + k_2 \vec v_2 + \ldots + k_d \vec v_d = \vec b
$$
</div>

and at least one of the <span class="math-inline">\\(k&#95;i\\)</span>'s is different from its corresponding <span class="math-inline">\\(a&#95;i\\)</span> or <span class="math-inline">\\(c&#95;i\\)</span>.

By doing this, you're showing that if there is at least one way to write <span class="math-inline">\\(\vec b\\)</span> as a linear combination of a set of vectors, then there are infinitely many ways to write <span class="math-inline">\\(\vec b\\)</span> as a linear combination of those vectors; there can't just be two or three ways to do it.



</div>
</div>

</div>

---

## Activity 2: Thinking in Higher Dimensions

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Suppose <span class="math-inline">\\(\vec v&#95;1, \vec v&#95;2, \ldots, \vec v&#95;8\\)</span> are 8 vectors in <span class="math-inline">\\(\mathbb{R}^5\\)</span>. Fill in each blank below with one of the provided options, and explain your reasoning.

<ol class="assignment-list" markdown="1" data-item-count="3" start="1" style="list-style-type: decimal;">
<li markdown="1" value="1">

These vectors span all of <span class="math-inline">\\(\mathbb{R}^5\\)</span>.

(options: do, do not, might)

</li>
<li markdown="1" value="2">

These vectors linearly independent.

(options: are, are not, might be)

</li>
<li markdown="1" value="3">

Any 5 of these vectors span all of <span class="math-inline">\\(\mathbb{R}^5\\)</span>.

(options: do, do not, might)

</li>
</ol>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Suppose <span class="math-inline">\\(\vec u&#95;1, \vec u&#95;2, \ldots, \vec u&#95;{10}\\)</span> are 10 non-zero vectors in <span class="math-inline">\\(\mathbb{R}^{11}\\)</span>.

Furthermore, suppose that <span class="math-inline">\\(\text{span}(\lbrace\vec u&#95;1, \vec u&#95;2, \ldots, \vec u&#95;{10}\rbrace)\\)</span> is a 6-dimensional subspace of <span class="math-inline">\\(\mathbb{R}^{11}\\)</span>. This means that there exists a subset of 6 of these vectors that is linearly independent and spans the same 6-dimensional subspace as the original 10 vectors; we just don't know which 6.

<ol class="assignment-list" markdown="1" data-item-count="2" start="1" style="list-style-type: decimal;">
<li markdown="1" value="1">

Let <span class="math-inline">\\(k\\)</span> be the dimension of the subspace spanned by a subset of 4 of these vectors. What are all possible values of <span class="math-inline">\\(k\\)</span>?

</li>
<li markdown="1" value="2">

Let <span class="math-inline">\\(m\\)</span> be the dimension of the subspace spanned by a subset of 7 of these vectors. What are all possible values of <span class="math-inline">\\(m\\)</span>?

</li>
</ol>



</div>
</div>

</div>

---

## Activity 3: Finding a Linearly Independent Subset

Recall from [Chapter 4.2](https://notes.eecs245.org/linear-independence/linear-independence/#finding-linearly-independent-subsets-with-the-same-span) that a set of vectors <span class="math-inline">\\(\vec v&#95;1, \vec v&#95;2, \ldots, \vec v&#95;d\\)</span> is **linearly independent** if either of the following equivalent conditions hold:

<ul class="assignment-list" markdown="1" data-item-count="2">
<li markdown="1">

None of the vectors can be written as a linear combination of the others.

</li>
<li markdown="1">

The only way to create the zero vector as a linear combination of the vectors is if all the coefficients are zero. In other words, the only solution to

<div class="math-display">
$$
a_1 \vec v_1 + a_2 \vec v_2 + \ldots + a_d \vec v_d = \vec 0
$$
</div>

 is <span class="math-inline">\\(a&#95;1 = a&#95;2 = \ldots = a&#95;d = 0\\)</span>.

</li>
</ul>

[Chapter 4.2](https://notes.eecs245.org/linear-independence/linear-independence/#finding-linearly-independent-subsets-with-the-same-span) introduces an algorithm for finding a linearly independent subset of a given set of vectors with the same span as the original set:

    given v_1, v_2, ..., v_d
    initialize linearly independent set S = {v_1}
    for i = 2 to d:
    if v_i is not a linear combination of S:
            add v_i to S

In each of the parts below, find **a linearly independent** set of vectors that spans the same span as the given set of vectors. There are multiple possible answers for each part.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
<div class="math-display">
$$
\vec v_1 = \begin{bmatrix} 1 \\\\ 0 \\\\ 0 \end{bmatrix}, \quad \vec v_2 = \begin{bmatrix} 1 \\\\ 1 \\\\ 0 \end{bmatrix}, \quad \vec v_3 = \begin{bmatrix} 1 \\\\ 1 \\\\ 1 \end{bmatrix}, \quad \vec v_4 = \begin{bmatrix} 2 \\\\ 3 \\\\ 4 \end{bmatrix}
$$
</div>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
<div class="math-display">
$$
\vec v_1 = \begin{bmatrix} 1 \\\\ -1 \\\\ 0 \\\\ 0 \end{bmatrix}, \quad \vec v_2 = \begin{bmatrix} 1 \\\\ 0 \\\\ -1 \\\\ 0 \end{bmatrix}, \quad \vec v_3 = \begin{bmatrix} 1 \\\\ 0 \\\\ 0 \\\\ -1 \end{bmatrix}, \quad \vec v_4 = \begin{bmatrix} 0 \\\\ 1 \\\\ -1 \\\\ 0 \end{bmatrix}, \quad \vec v_5 = \begin{bmatrix} 0 \\\\ 1 \\\\ 0 \\\\ -1 \end{bmatrix}, \quad \vec v_6 = \begin{bmatrix} 0 \\\\ 0 \\\\ 1 \\\\ -1 \end{bmatrix}
$$
</div>

<em>Hint: Use the 0's in the vectors strategically, plus use the fact that you can't have more than 4 linearly independent vectors in <span class="math-inline">\\(\mathbb{R}^4\\)</span>.</em>



</div>
</div>

</div>

---

## Activity 4: Finding Bases for Subspaces

In each part below, find **two different possible bases** for the given subspace, and state the **dimension** of the subspace.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(S = \text{span} \left( \left\lbrace \begin{bmatrix} 1 \\\\ 3 \\\\ 3 \end{bmatrix}, \begin{bmatrix} -3 \\\\ -9 \\\\ -9 \end{bmatrix}, \begin{bmatrix} 1 \\\\ 5 \\\\ -1 \end{bmatrix}, \begin{bmatrix} 2 \\\\ 7 \\\\ 4 \end{bmatrix}, \begin{bmatrix} 1 \\\\ 4 \\\\ 1 \end{bmatrix} \right\rbrace \right)\\)</span>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(S = \left\lbrace \begin{bmatrix} v&#95;1 \\\\ v&#95;2 \end{bmatrix} \mid v&#95;1 = - v&#95;2; v&#95;1, v&#95;2 \in \mathbb{R} \right\rbrace\\)</span>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(S = \left\lbrace \begin{bmatrix} v&#95;1 \\\\ v&#95;2 \\\\ v&#95;3 \\\\ v&#95;4 \end{bmatrix} \mid \ v&#95;4 = 0; v&#95;1, v&#95;2, v&#95;3 \in \mathbb{R} \right\rbrace\\)</span>



</div>
</div>

</div>

---

{: .yellow }
> **The rest of this worksheet is extra practice. Don't feel pressured to answer all of these problems in lab, but make sure to attempt them at some point.**

## Activity 5: Introduction to Subspaces

Only one of the following is a subspace of <span class="math-inline">\\(\mathbb{R}^3\\)</span>. Which one? Explain why the others are not subspaces.

The set of vectors <span class="math-inline">\\(\vec v = \begin{bmatrix} x \\\\ y \\\\ z \end{bmatrix}\\)</span> in <span class="math-inline">\\(\mathbb{R}^3\\)</span> such that

<ol class="assignment-list" markdown="1" data-item-count="5" start="1" style="list-style-type: decimal;">
<li markdown="1" value="1">

<span class="math-inline">\\(x + 2y - 3z = 4\\)</span>

</li>
<li markdown="1" value="2">

<span class="math-inline">\\(\vec v\\)</span> is on the line <span class="math-inline">\\(L = \begin{bmatrix} 1 \\\\ -2 \\\\ 0 \end{bmatrix} + t \begin{bmatrix} 2 \\\\ 3 \\\\ 4 \end{bmatrix}, t \in \mathbb{R}\\)</span>

</li>
<li markdown="1" value="3">

<span class="math-inline">\\(x + y + z = 0\\)</span> and <span class="math-inline">\\(x - y + z = 1\\)</span>

</li>
<li markdown="1" value="4">

<span class="math-inline">\\(x = -z\\)</span> and <span class="math-inline">\\(x = z\\)</span>

</li>
<li markdown="1" value="5">

<span class="math-inline">\\(x^2 + y^2 = z\\)</span>

</li>
</ol>



---

## Activity 6: Finding Non-Examples of Subspaces

In this activity, you'll find sets of vectors in <span class="math-inline">\\(\mathbb{R}^2\\)</span> that satisfy some, but not all, of the requirements for a subspace. Think creatively, and since we're working in <span class="math-inline">\\(\mathbb{R}^2\\)</span>, visualize the vectors!

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Find a set of vectors in <span class="math-inline">\\(\mathbb{R}^2\\)</span> such that the sum of any two vectors <span class="math-inline">\\(\vec u\\)</span> and <span class="math-inline">\\(\vec v\\)</span> in the set is also in the set, but <span class="math-inline">\\(\frac{1}{2} \vec v\\)</span> is possibly not in the set.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Find a set of vectors in <span class="math-inline">\\(\mathbb{R}^2\\)</span> such that <span class="math-inline">\\(c \vec v\\)</span> is in the set for any vector <span class="math-inline">\\(\vec v\\)</span> in the set and any scalar <span class="math-inline">\\(c\\)</span>, but the sum of any two vectors <span class="math-inline">\\(\vec u\\)</span> and <span class="math-inline">\\(\vec v\\)</span> in the set is possibly not in the set.


</div>
</div>

</div>

{% endraw %}
