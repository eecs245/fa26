---
layout: page
title: "Lab 7: Null Space and the Rank-Nullity Theorem"
description: "Lab 7: Null Space and the Rank-Nullity Theorem activities."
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

# Lab 7: Null Space and the Rank-Nullity Theorem

**due** by the end of your lab section on Wednesday, October 21st, 2026

<div class="assignment-actions">
<a class="btn btn-info assignment-pdf-button" href="/fa26/resources/labs/lab07/lab07.pdf" target="_blank">View as PDF ✏️</a>
</div>

{: .yellow }
<div markdown="1">
Each lab worksheet will contain several activities, some of which will involve writing code and others that will involve writing math on paper. To receive credit for a lab, you must complete all activities and show your lab TA by the end of the lab section.

While you must get checked off by your lab TA **individually**, we encourage you to form groups with 1-2 other students to complete the activities together.
</div>

---

## Activities

- [Activity 1: Null Space of a Matrix with Linearly Independent Columns](#activity-1-null-space-of-a-matrix-with-linearly-independent-columns)
- [Activity 2: Null Space from Column Relationships](#activity-2-null-space-from-column-relationships)
- [Activity 3: Four Spaces Warm-Up](#activity-3-four-spaces-warm-up)
- [Activity 4: Constructing a Matrix](#activity-4-constructing-a-matrix)
- [Activity 5: The Systems of Equations View](#activity-5-the-systems-of-equations-view)
- [Activity 6: Columns in a Null Space](#activity-6-columns-in-a-null-space)
- [Activity 7: Can the Column Space Equal the Null Space?](#activity-7-can-the-column-space-equal-the-null-space)

---

## Recap: Rank, Column Space, and Null Space

<ul class="assignment-list" markdown="1" data-item-count="5">
<li markdown="1">

For an <span class="math-inline">\\(n\times d\\)</span> matrix <span class="math-inline">\\(A\\)</span>, <span class="math-inline">\\(\operatorname{colsp}(A)\\)</span> is a subspace of <span class="math-inline">\\(\mathbb R^n\\)</span>; it is the span of <span class="math-inline">\\(A\\)</span>'s columns.

</li>
<li markdown="1">

<span class="math-inline">\\(\operatorname{rank}(A)=\dim(\operatorname{colsp}(A))\\)</span>.

</li>
<li markdown="1">

<span class="math-inline">\\(\operatorname{nullsp}(A)=\lbrace\vec x\in\mathbb R^d:A\vec x=\vec 0\rbrace\\)</span>.

</li>
<li markdown="1">

The **Rank-Nullity Theorem** states that

<div class="math-display">
$$
\operatorname{rank}(A)+\dim(\operatorname{nullsp}(A))=d
$$
</div>

</li>
<li markdown="1">

<span class="math-inline">\\(\operatorname{rank}(A^T)=\operatorname{rank}(A)\\)</span>.

</li>
</ul>

---

## Activity 1: Null Space of a Matrix with Linearly Independent Columns

Let <span class="math-inline">\\(A = \begin{bmatrix} 3 &amp; 0 \\\\ 0 &amp; 4 \\\\ 1 &amp; 0 \end{bmatrix}\\)</span>. What is <span class="math-inline">\\(\text{nullsp}(A)\\)</span>?



---

## Activity 2: Null Space from Column Relationships

Let <span class="math-inline">\\(X=\begin{bmatrix}1 &amp; 2 &amp; -1 &amp; 3 &amp; 4 &amp; 4 \\\\ 2 &amp; 5 &amp; -2 &amp; 7 &amp; 11 &amp; 10 \\\\ 4 &amp; 8 &amp; -4 &amp; 12 &amp; 16 &amp; 16\end{bmatrix}\\)</span>.

Note that <span class="math-inline">\\(X\\)</span>'s first two columns form a basis for its column space; verify this before proceeding.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Fill in the blanks: <span class="math-inline">\\(\text{nullsp}(X)\\)</span> is a \_\_\_\_-dimensional subspace of \_\_\_\_.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Find a basis for <span class="math-inline">\\(\text{nullsp}(X)\\)</span>. <em>Hint: You should be able to answer this without solving equations.</em>



</div>
</div>

</div>

---

## Activity 3: Four Spaces Warm-Up

Let <span class="math-inline">\\(A\\)</span> be a <span class="math-inline">\\(7 \times 9\\)</span> matrix with rank <span class="math-inline">\\(5\\)</span>. For each space below, state its dimension and the space <span class="math-inline">\\(\mathbb R^k\\)</span> of which it is a subspace.

<table>
<thead>
<tr>
<th style="text-align: left;">Space</th>
<th style="text-align: center;">Dimension</th>
<th style="text-align: center;">Subspace of <span class="math-inline">\(\mathbb R^k\)</span> (state <span class="math-inline">\(k\)</span>)</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span class="math-inline">\(\text{colsp}(A)\)</span></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;"><span class="math-inline">\(\text{colsp}(A^T)\)</span></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;"><span class="math-inline">\(\text{nullsp}(A)\)</span></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
<tr>
<td style="text-align: left;"><span class="math-inline">\(\text{nullsp}(A^T)\)</span></td>
<td style="text-align: center;"></td>
<td style="text-align: center;"></td>
</tr>
</tbody>
</table>



---

## Activity 4: Constructing a Matrix

Find a matrix <span class="math-inline">\\(A\\)</span> such that

<div class="math-display">
$$
\begin{bmatrix}3\\\\1\end{bmatrix}\in\text{colsp}(A)
\qquad\text{and}\qquad
\begin{bmatrix}1\\\\3\end{bmatrix}\in\text{nullsp}(A).
$$
</div>



---

## Activity 5: The Systems of Equations View

Let <span class="math-inline">\\(A\\)</span> be an <span class="math-inline">\\(n \times d\\)</span> matrix of rank <span class="math-inline">\\(r\\)</span>, and suppose there exist vectors <span class="math-inline">\\(\vec b \in \mathbb{R}^n\\)</span> such that

<div class="math-display">
$$
A \vec x = \vec b
$$
</div>

does not have a solution (meaning no <span class="math-inline">\\(\vec x\\)</span> makes <span class="math-inline">\\(A \vec x = \vec b\\)</span>).

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
What are all inequalities (<span class="math-inline">\\(&lt;\\)</span> or <span class="math-inline">\\(\le\\)</span>) that must be true between <span class="math-inline">\\(n\\)</span>, <span class="math-inline">\\(d\\)</span>, and <span class="math-inline">\\(r\\)</span>?



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
How do you know that <span class="math-inline">\\(A^T\vec y= \vec 0\\)</span> has solutions other than <span class="math-inline">\\(\vec y=\vec 0\\)</span>?



</div>
</div>

</div>

---

## Activity 6: Columns in a Null Space

Let <span class="math-inline">\\(A\\)</span> and <span class="math-inline">\\(B\\)</span> be non-zero <span class="math-inline">\\(6 \times 6\\)</span> matrices. Suppose <span class="math-inline">\\(\text{rank}(A)=4\\)</span>, and that every column of <span class="math-inline">\\(B\\)</span> is in <span class="math-inline">\\(\text{nullsp}(A)\\)</span>.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Show that every row of <span class="math-inline">\\(A\\)</span> is orthogonal to every column of <span class="math-inline">\\(B\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Find <span class="math-inline">\\(AB\\)</span> and <span class="math-inline">\\(\text{rank}(AB)\\)</span>. Justify your answers.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
What are the possible values of <span class="math-inline">\\(\text{rank}(B)\\)</span>? Explain why these are the only possibilities, and why each one is possible.



</div>
</div>

</div>

---

## Activity 7: Can the Column Space Equal the Null Space?

In each part, determine whether it's possible to find a matrix whose column space and null space are the same. If it is, give an example and show that it works. If not, explain why not.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Can you find a <span class="math-inline">\\(2 \times 2\\)</span> matrix <span class="math-inline">\\(A\\)</span> such that <span class="math-inline">\\(\text{colsp}(A)=\text{nullsp}(A)\\)</span>?



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Can you find a <span class="math-inline">\\(3 \times 3\\)</span> matrix <span class="math-inline">\\(A\\)</span> such that <span class="math-inline">\\(\text{colsp}(A)=\text{nullsp}(A)\\)</span>?


</div>
</div>

</div>

{% endraw %}
