---
layout: page
title: "Lab 12: SVD and PCA"
description: "Lab 12: SVD and PCA activities."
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
.lab12-first { color: #0000a6; }
.lab12-second { color: #005959; }
.main-content img {
  display: block;
  margin-left: auto;
  margin-right: auto;
}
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

# Lab 12: SVD and PCA

**due** by the end of your lab section on Wednesday, December 9th, 2026

<div class="assignment-actions">
<a class="btn btn-info assignment-pdf-button" href="/fa26/resources/labs/lab12/lab12.pdf" target="_blank">View as PDF ✏️</a>
</div>

{: .yellow }
<div markdown="1">
Each lab worksheet will contain several activities, some of which will involve writing code and others that will involve writing math on paper. To receive credit for a lab, you must complete all activities and show your lab TA by the end of the lab section.

While you must get checked off by your lab TA **individually**, we encourage you to form groups with 1-2 other students to complete the activities together.
</div>

---

## Activities

- [Activity 1: Outer Products](#activity-1-outer-products)
- [Activity 2: Rotating and Stretching](#activity-2-rotating-and-stretching)
- [Activity 3: PCA Practice](#activity-3-pca-practice)
- [Activity 4: Adjacency Matrices, Revisited](#activity-4-adjacency-matrices-revisited)

---

## Activity 1: Outer Products

Consider the rank-<span class="math-inline">\\(2\\)</span> matrix <span class="math-inline">\\(X=\begin{bmatrix}1 &amp; 1 &amp; 1 \\\\ 1 &amp; -1 &amp; -1\end{bmatrix}\\)</span>.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Write <span class="math-inline">\\(X\\)</span> as a sum of two rank-1 outer products, e.g. <span class="math-inline">\\(X=\vec x&#95;1 \vec y&#95;1^T + \vec x&#95;2 \vec y&#95;2^T\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Find <span class="math-inline">\\(XX^T\\)</span> and <span class="math-inline">\\(X^TX\\)</span>, and the trace and determinant of each. Use part (a) to find the singular values of <span class="math-inline">\\(X\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
If <span class="math-inline">\\(X\\)</span> is any <span class="math-inline">\\(n \times d\\)</span> matrix, which of the following are guaranteed to be true, and why? <em>Hint: How does the trace of a matrix relate to its eigenvalues? How are the eigenvalues of <span class="math-inline">\\(XX^T\\)</span> and <span class="math-inline">\\(X^TX\\)</span> related?</em>

<div class="math-display">
$$
\begin{align*}
\text{trace}(XX^T)&=\text{trace}(X^TX)
\\\text{det}(XX^T)&=\text{det}(X^TX)
\end{align*}
$$
</div>



</div>
</div>

</div>

---

## Activity 2: Rotating and Stretching

Suppose <span class="math-inline">\\(X\\)</span> is a <span class="math-inline">\\(5 \times 2\\)</span> matrix with singular value decomposition <span class="math-inline">\\(X=U \Sigma V^T\\)</span>, and that <span class="math-inline">\\(\vec v&#95;1\\)</span> and <span class="math-inline">\\(\vec v&#95;2\\)</span> are the first and second columns of <span class="math-inline">\\(V\\)</span>, respectively. Furthermore, suppose <span class="math-inline">\\(\vec w \in \mathbb{R}^2\\)</span> is a vector such that

<div class="math-display">
$$
\vec w = 3\vec v_1 - \vec v_2
$$
</div>

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Find <span class="math-inline">\\(V^T\vec w\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Suppose <span class="math-inline">\\(X\\)</span>'s two singular values are <span class="math-inline">\\(\sigma&#95;1 = 10\\)</span> and <span class="math-inline">\\(\sigma&#95;2 = 3\\)</span>. Find <span class="math-inline">\\(\Sigma V^T\vec w\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
Let <span class="math-inline">\\(\vec z = \Sigma V^T\vec w\\)</span>. Think of <span class="math-inline">\\(\vec w\\)</span> as 3 steps along <span class="math-inline">\\(\vec v&#95;1\\)</span> and 1 step backwards along <span class="math-inline">\\(\vec v&#95;2\\)</span>. How does <span class="math-inline">\\(X\\)</span> stretch each of those steps? Use the entries of <span class="math-inline">\\(\vec z\\)</span> to explain.



</div>
</div>

</div>

---

## Recap: Principal Component Analysis ([Chapters 10.3](https://notes.eecs245.org/singular-value-decomposition/best-direction/) and [10.4](https://notes.eecs245.org/singular-value-decomposition/principal-components-analysis/))

<ul class="assignment-list" markdown="1" data-item-count="3">
<li markdown="1">

The goal of **principal component analysis (PCA)** is reducing the dimensionality of a dataset by constructing new features --- called **principal components**.

</li>
<li markdown="1">

These new features are linear combinations of the existing features in the data, and are constructed to **minimize the mean squared orthogonal error** of the data when projected onto the new features.

</li>
<li markdown="1">

As we see in Chapter 10.3, this is equivalent to finding the **directions along which the data is most spread out**.

<div style="text-align: center;">
<img src="imgs/pca_notes_plot2.png" alt="The data in the original coordinates and in principal component coordinates" style="width: 78%; max-width: 100%;">
</div>

The plot on the left shows the direction vectors <span class="math-inline">\\(\vec v&#95;1\\)</span> and <span class="math-inline">\\(\vec v&#95;2\\)</span> which define the first and second principal components, respectively. <span class="math-inline">\\(\vec v&#95;1\\)</span> is the direction that captures the most variability, followed by <span class="math-inline">\\(\vec v&#95;2\\)</span>. Note that <span class="math-inline">\\(\vec v&#95;1\\)</span> and <span class="math-inline">\\(\vec v&#95;2\\)</span> are **orthogonal**, which results in the principal components (new features) being **uncorrelated**, as we see in the plot on the right.

</li>
</ul>

**The "PCA recipe" is as follows:**

<ol class="assignment-list" markdown="1" data-item-count="5" start="1" style="list-style-type: decimal;">
<li markdown="1" value="1">

Starting with an <span class="math-inline">\\(n \times d\\)</span> matrix <span class="math-inline">\\(X\\)</span> of <span class="math-inline">\\(n\\)</span> data points in <span class="math-inline">\\(d\\)</span> dimensions and **mean-center** the data by subtracting the mean of each column from itself. The new matrix is <span class="math-inline">\\(\tilde X\\)</span>.

</li>
<li markdown="1" value="2">

Compute the singular value decomposition of <span class="math-inline">\\(\tilde X\\)</span>: <span class="math-inline">\\(\tilde X = U \Sigma V^T\\)</span>.

</li>
<li markdown="1" value="3">

**The columns of <span class="math-inline">\\(V\\)</span> (rows of <span class="math-inline">\\(V^T\\)</span>) describe the directions of maximal variance in the data!** For instance, the single "best direction" is the eigenvector of <span class="math-inline">\\(\tilde X^T \tilde X\\)</span> with the largest eigenvalue, i.e. <span class="math-inline">\\(\vec v&#95;1\\)</span> in <span class="math-inline">\\(\tilde X = U \Sigma V^T\\)</span>.

</li>
<li markdown="1" value="4">

Principal component (new feature) <span class="math-inline">\\(j\\)</span> comes from multiplying <span class="math-inline">\\(\tilde X\\)</span> by the <span class="math-inline">\\(j\\)</span>-th column of <span class="math-inline">\\(V\\)</span>.

<div class="math-display">
$$
\text{PC}_j = \tilde X \vec v_j = \sigma_j \vec u_j
$$
</div>

</li>
<li markdown="1" value="5">

The variance of the new feature is

<div class="math-display">
$$
\text{Var}(\text{PC}_j) = \frac{\sigma_j^2}{n}
$$
</div>

 The proportion of total variance in <span class="math-inline">\\(\tilde X\\)</span> that is explained by <span class="math-inline">\\(\text{PC}&#95;j\\)</span> is

<div class="math-display">
$$
\text{proportion of variance explained by PC } j = \frac{\sigma_j^2}{\sum_{k=1}^r \sigma_k^2}
$$
</div>

</li>
</ol>

---

## Activity 3: PCA Practice

Suppose <span class="math-inline">\\(A\\)</span>, <span class="math-inline">\\(B\\)</span>, and <span class="math-inline">\\(C\\)</span> are each <span class="math-inline">\\(100 \times 2\\)</span> matrices, representing <span class="math-inline">\\(n=100\\)</span> points in <span class="math-inline">\\(\mathbb{R}^2\\)</span>. The three datasets are shown in the scatter plots below. (Matrix <span class="math-inline">\\(A\\)</span> is in Plot A, matrix <span class="math-inline">\\(B\\)</span> is in Plot B, and matrix <span class="math-inline">\\(C\\)</span> is in Plot C.)

<div style="text-align: center;">
<img src="imgs/pc-3-plots.png" alt="Scatter plots of datasets A, B, and C" style="width: 88%; max-width: 100%;">
</div>

Assume that <span class="math-inline">\\(A\\)</span>, <span class="math-inline">\\(B\\)</span>, and <span class="math-inline">\\(C\\)</span> are each already mean-centered.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
If we applied PCA to each of the above datasets, and created just one principal component in each case, for which dataset would the first principal component have the smallest mean squared orthogonal error --- <span class="math-inline">\\(A\\)</span>, <span class="math-inline">\\(B\\)</span>, or <span class="math-inline">\\(C\\)</span>?



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Suppose <span class="math-inline">\\(\tilde{X}=U \Sigma V^T\\)</span> is the singular value decomposition of <span class="math-inline">\\(\tilde{X}\\)</span>, and that

<div class="math-display">
$$
\Sigma = \begin{bmatrix}16 & 0 \\ 0 & 4 \\ 0 & 0 \\ \vdots & \vdots \\ 0 & 0 \end{bmatrix}, \quad \underbrace{V = \begin{bmatrix} 2/\sqrt{5} & 1/\sqrt{5} \\ -1/\sqrt{5} & 2/\sqrt{5}\end{bmatrix}}_{\textbf{not } V^T}
$$
</div>

Which dataset is most likely to be <span class="math-inline">\\(\tilde{X}\\)</span> --- <span class="math-inline">\\(A\\)</span>, <span class="math-inline">\\(B\\)</span>, or <span class="math-inline">\\(C\\)</span>?



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
Again, suppose <span class="math-inline">\\(\tilde{X}=U \Sigma V^T\\)</span> is the singular value decomposition of <span class="math-inline">\\(\tilde{X}\\)</span>, and that

<div class="math-display">
$$
\Sigma = \begin{bmatrix}16 & 0 \\ 0 & 4 \\ 0 & 0 \\ \vdots & \vdots \\ 0 & 0 \end{bmatrix}, \quad \underbrace{V = \begin{bmatrix} 2/\sqrt{5} & 1/\sqrt{5} \\ -1/\sqrt{5} & 2/\sqrt{5}\end{bmatrix}}_{\textbf{not } V^T}
$$
</div>

What is the proportion of the total variance in <span class="math-inline">\\(\tilde{X}\\)</span> that is accounted for by the first principal component?



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">d)</div>
<div class="assignment-part-content" markdown="1">
Suppose that in the graph of principal component 2 vs. principal component 1 (i.e. with PC 1 on the <span class="math-inline">\\(x\\)</span>-axis and PC 2 on the <span class="math-inline">\\(y\\)</span>-axis), a particular data point is plotted at <span class="math-inline">\\((4, 2)\\)</span>. What is the corresponding point in the original (mean-centered) dataset? Your answer should be a tuple of two numbers, <span class="math-inline">\\((x, y)\\)</span> (or equivalently, a vector in <span class="math-inline">\\(\mathbb{R}^2\\)</span>). <em>Hint: Start by understanding the plot in the PCA recap.</em>



</div>
</div>

</div>

---

## Activity 4: Adjacency Matrices, Revisited

In [Chapter 9.3](https://notes.eecs245.org/eigenvalues-and-eigenvectors/markov-chains-adjacency-matrices/), we found the long-run distribution of a Markov chain by solving <span class="math-inline">\\(A\vec x=\vec x\\)</span> and scaling the eigenvector so its components sum to 1. In this activity, we'll explore a Markov chain that has a long-run behavior that is different from what you'd first expect.

Each night, a Wolverine at the Diag or the Big House walks to Zingerman's. From Zingerman's, it chooses the Diag or the Big House with equal probability. In the order Diag, Big House, Zingerman's, the adjacency matrix is

<div class="math-display">
$$
A=\begin{bmatrix}0&0&1/2\\0&0&1/2\\1&1&0\end{bmatrix}.
$$
</div>

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
First, try the familiar approach. Find <span class="math-inline">\\(\vec x^\ast\\)</span> such that <span class="math-inline">\\(A\vec x^\ast=\vec x^\ast\\)</span> and the components of <span class="math-inline">\\(\vec x^\ast\\)</span> sum to 1. Using that distribution, what would you predict for the probability that the Wolverine is at Zingerman's on night 100?



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Now check your prediction. Suppose the Wolverine starts at Zingerman's on night 0. Where can it be on night 1? What about night 2? Use that pattern to write down <span class="math-inline">\\(A^{100}\vec x&#95;0\\)</span> and <span class="math-inline">\\(A^{101}\vec x&#95;0\\)</span>. What happens to <span class="math-inline">\\(A^k\vec x&#95;0\\)</span> as <span class="math-inline">\\(k\\)</span> grows?



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
What happened to the convergence argument from [Chapter 9.3](https://notes.eecs245.org/eigenvalues-and-eigenvectors/markov-chains-adjacency-matrices/#the-dominant-eigenvalue)? Find all eigenvalues of <span class="math-inline">\\(A\\)</span>, and explain the behavior you're seeing.


</div>
</div>

</div>

{% endraw %}
