---
layout: page
title: "Lab 11: Diagonalization, Spectral Theorem, SVD"
description: "Lab 11: Diagonalization, Spectral Theorem, SVD activities."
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

# Lab 11: Diagonalization, Spectral Theorem, SVD

**due** by the end of your lab section on Wednesday, December 2nd, 2026

<div class="assignment-actions">
<a class="btn btn-info assignment-pdf-button" href="/fa26/resources/labs/lab11/lab11.pdf" target="_blank">View as PDF ✏️</a>
</div>

{: .yellow }
<div markdown="1">
Each lab worksheet will contain several activities, some of which will involve writing code and others that will involve writing math on paper. To receive credit for a lab, you must complete all activities and show your lab TA by the end of the lab section.

While you must get checked off by your lab TA **individually**, we encourage you to form groups with 1-2 other students to complete the activities together.
</div>

---

## Activities

- [Activity 1: Fundamentals](#activity-1-fundamentals)
- [Activity 2: Symmetric Matrices](#activity-2-symmetric-matrices)
- [Activity 3: Quadratic Forms Return](#activity-3-quadratic-forms-return)
- [Activity 4: SVD Fundamentals](#activity-4-svd-fundamentals)

---

## Activity 1: Fundamentals

Let <span class="math-inline">\\(A = \begin{bmatrix} 3 &amp; 2 &amp; 0 \\\\ 2 &amp; 3 &amp; 0 \\\\ 0 &amp; 0 &amp; 5 \end{bmatrix}\\)</span>.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
Find the eigenvalues of <span class="math-inline">\\(A\\)</span> and their algebraic multiplicities. <em>Hint: Be efficient; use the fact that <span class="math-inline">\\(A\\)</span> is block diagonal.</em>





</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Recall that <span class="math-inline">\\(A=\left[\begin{smallmatrix}3&amp;2&amp;0\\\\2&amp;3&amp;0\\\\0&amp;0&amp;5\end{smallmatrix}\right]\\)</span>.

Find a basis for the eigenspace corresponding to each eigenvalue.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
This particular <span class="math-inline">\\(A\\)</span> is diagonalizable. Diagonalize <span class="math-inline">\\(A\\)</span> by finding a matrix <span class="math-inline">\\(V\\)</span> and a diagonal matrix <span class="math-inline">\\(\Lambda\\)</span> such that <span class="math-inline">\\(A = V \Lambda V^{-1}\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">d)</div>
<div class="assignment-part-content" markdown="1">
*Adapted from Fall 2025 Final Exam, Problem 9(c).* Suppose <span class="math-inline">\\(B=\begin{bmatrix}2&amp;1\\\\c&amp;6\end{bmatrix}\\)</span> has real eigenvalues and is **not diagonalizable**. Find <span class="math-inline">\\(c\\)</span> and both eigenvalues of <span class="math-inline">\\(B\\)</span>. Justify your answer.



</div>
</div>

</div>

---

## Activity 2: Symmetric Matrices

Suppose <span class="math-inline">\\(A\\)</span> is a symmetric <span class="math-inline">\\(n \times n\\)</span> matrix, meaning <span class="math-inline">\\(A = A^T\\)</span>. Symmetric matrices have a special property, described by the spectral theorem: **the eigenvectors corresponding to different eigenvalues are orthogonal**. Below, we provide a proof of this fact.

`1.` Let <span class="math-inline">\\(\vec v&#95;i\\)</span> be an eigenvector of <span class="math-inline">\\(A\\)</span> with eigenvalue <span class="math-inline">\\(\lambda&#95;i\\)</span>, so <span class="math-inline">\\(A \vec v&#95;i = \lambda&#95;i \vec v&#95;i\\)</span>.

`2.` Let <span class="math-inline">\\(\vec v&#95;j\\)</span> be an eigenvector of <span class="math-inline">\\(A\\)</span> with eigenvalue <span class="math-inline">\\(\lambda&#95;j\\)</span>, where <span class="math-inline">\\(\lambda&#95;i \neq \lambda&#95;j\\)</span>, so <span class="math-inline">\\(A \vec v&#95;j = \lambda&#95;j \vec v&#95;j\\)</span>.

`3.` The dot product of <span class="math-inline">\\(\vec v&#95;i\\)</span> and <span class="math-inline">\\(A \vec v&#95;j\\)</span> is <span class="math-inline">\\(\vec v&#95;i \cdot (A \vec v&#95;j) = \vec v&#95;i \cdot (\lambda&#95;j \vec v&#95;j) = \lambda&#95;j (\vec v&#95;i \cdot \vec v&#95;j)\\)</span>.

`4.` But also, <span class="math-inline">\\(\vec v&#95;i \cdot (A \vec v&#95;j) = \vec v&#95;i^T A \vec v&#95;j = \vec v&#95;i^T A^T \vec v&#95;j = (A \vec v&#95;i)^T \vec v&#95;j = \lambda&#95;i \vec v&#95;i^T \vec v&#95;j = \lambda&#95;i (\vec v&#95;i \cdot \vec v&#95;j)\\)</span>.

`5.` The final expressions in both cases are equal, so <span class="math-inline">\\(\lambda&#95;j (\vec v&#95;i \cdot \vec v&#95;j) = \lambda&#95;i (\vec v&#95;i \cdot \vec v&#95;j)\\)</span>.

`6.` Equivalently, <span class="math-inline">\\((\lambda&#95;j - \lambda&#95;i) (\vec v&#95;i \cdot \vec v&#95;j) = 0\\)</span>. But since <span class="math-inline">\\(\lambda&#95;i \neq \lambda&#95;j\\)</span>, we must have <span class="math-inline">\\(\vec v&#95;i \cdot \vec v&#95;j = 0\\)</span>.

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
In which line did we use the fact that <span class="math-inline">\\(A\\)</span> is symmetric? Select the line below, and then in that line, circle the specific part of the equation that uses the fact that <span class="math-inline">\\(A = A^T\\)</span>.

<div class="mc-options"><span class="mc-option"><span class="mc-bubble" aria-hidden="true"></span> 1</span><span class="mc-option"><span class="mc-bubble" aria-hidden="true"></span> 2</span><span class="mc-option"><span class="mc-bubble" aria-hidden="true"></span> 3</span><span class="mc-option"><span class="mc-bubble" aria-hidden="true"></span> 4</span><span class="mc-option"><span class="mc-bubble" aria-hidden="true"></span> 5</span><span class="mc-option"><span class="mc-bubble" aria-hidden="true"></span> 6</span></div>



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
The **spectral theorem** states that any symmetric <span class="math-inline">\\(n \times n\\)</span> matrix <span class="math-inline">\\(A\\)</span> can be diagonalized by an orthogonal matrix <span class="math-inline">\\(Q\\)</span> through

<div class="math-display">
$$
A = Q \Lambda Q^T
$$
</div>

Explain how this relates to the "regular" diagonalization <span class="math-inline">\\(A = V \Lambda V^{-1}\\)</span>. Why does the equation above contain <span class="math-inline">\\(Q^T\\)</span> instead of <span class="math-inline">\\(Q^{-1}\\)</span>?



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
Symmetric matrices play a big role in solving optimization problems in machine learning. You'll get a taste of this in Homework 10, Problem 7, which discusses *ridge regression* and *regularization*, ideas that we use to make sure that our models are not overfitting to training data.

Here, we'll prove a related fact: **if <span class="math-inline">\\(A\\)</span> is an <span class="math-inline">\\(n \times n\\)</span> symmetric matrix and all of its eigenvalues are non-negative, then <span class="math-inline">\\(A\\)</span> is positive semidefinite.** A symmetric matrix <span class="math-inline">\\(A\\)</span> is positive semidefinite if and only if <span class="math-inline">\\(\boxed{\vec v^T A \vec v \geq 0}\\)</span> for all <span class="math-inline">\\(\vec v \in \mathbb{R}^n\\)</span>. One interpretation: this means the quadratic form <span class="math-inline">\\(f(\vec v) = \vec v^T A \vec v\\)</span> is always greater than or equal to 0, no matter what <span class="math-inline">\\(\vec v\\)</span> is.

Let's work through the proof step-by-step: we will do some of it for you, and you'll complete the rest. (To be precise, we're only proving one direction of the "if and only if" statement; Homework 10, Problem 7c, proves the related fact that <span class="math-inline">\\(X^TX\\)</span> has non-negative eigenvalues!) First, since <span class="math-inline">\\(A\\)</span> is symmetric, the **spectral theorem** tells us that <span class="math-inline">\\(A\\)</span> can be written as

<div class="math-display">
$$
A = Q \Lambda Q^T
$$
</div>

 where <span class="math-inline">\\(Q\\)</span> is an orthogonal matrix and <span class="math-inline">\\(\Lambda\\)</span> is a diagonal matrix with the eigenvalues of <span class="math-inline">\\(A\\)</span> on the diagonal. This is the eigenvector decomposition of <span class="math-inline">\\(A\\)</span>.

On top of that, suppose that all of <span class="math-inline">\\(A\\)</span>'s eigenvalues, <span class="math-inline">\\(\lambda&#95;1, \lambda&#95;2, \ldots, \lambda&#95;n\\)</span>, are non-negative.

Now, let <span class="math-inline">\\(\vec v\\)</span> be some arbitrary vector (not necessarily an eigenvector of <span class="math-inline">\\(A\\)</span>) in <span class="math-inline">\\(\mathbb{R}^n\\)</span>. Then, eventually we need to show that <span class="math-inline">\\(\vec v^T A \vec v \geq 0\\)</span>, regardless of what <span class="math-inline">\\(\vec v\\)</span> is. Let's start by expanding <span class="math-inline">\\(\vec v^T A \vec v\\)</span> using the fact that <span class="math-inline">\\(A = Q \Lambda Q^T\\)</span>.

<div class="math-display">
$$
\vec v^T A \vec v = \vec v^T (Q \Lambda Q^T) \vec v = (\vec v^T Q) \Lambda (Q^T \vec v)
$$
</div>

Suppose that <span class="math-inline">\\(\vec y = Q^T \vec v\\)</span>. Then, <span class="math-inline">\\(\vec y^T = (Q^T \vec v)^T = \vec v^T Q\\)</span>. This seems like an arbitrary maneuver, but it will be useful in a moment.

<div class="math-display">
$$
\begin{align*}
\vec v^T A \vec v &= \vec y^T \Lambda \vec y =\begin{bmatrix} y_1 & y_2 & \ldots & y_n \end{bmatrix}
\begin{bmatrix}
\lambda_1 & 0 & \ldots & 0 \\\\
0 & \lambda_2 & \ldots & 0 \\\\
\vdots & \vdots & \ddots & \vdots \\\\
0 & 0 & \ldots & \lambda_n
\end{bmatrix}
\begin{bmatrix}
y_1 \\\\ y_2 \\\\ \vdots \\\\ y_n
\end{bmatrix}
\end{align*}
$$
</div>

**Your job** is to complete the rest of the proof. Show that if <span class="math-inline">\\(A\\)</span> is an <span class="math-inline">\\(n \times n\\)</span> symmetric matrix and all of its eigenvalues are non-negative, then <span class="math-inline">\\(\vec v^T A \vec v \geq 0\\)</span> for all <span class="math-inline">\\(\vec v \in \mathbb{R}^n\\)</span>.



</div>
</div>

</div>

---

## Activity 3: Quadratic Forms Return

Open Desmos in 3D mode at [desmos.com/3d](https://www.desmos.com/3d) and write <span class="math-inline">\\(z = x^{2}+2bxy+16y^{2}\\)</span>. This should show you a 3D surface along with a slider for <span class="math-inline">\\(b\\)</span>. Drag the slider to see how the shape of the surface changes for different <span class="math-inline">\\(b\\)</span>'s. You should notice that depending on the value of <span class="math-inline">\\(b\\)</span>, the surface may or may not have a global minimum. Let's explore!

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
<span class="math-inline">\\(z\\)</span> is a quadratic form, <span class="math-inline">\\(f(\vec x) = \vec x^T A \vec x\\)</span>, where <span class="math-inline">\\(\vec x = \begin{bmatrix} x \\\\ y \end{bmatrix}\\)</span> and <span class="math-inline">\\(A\\)</span> is a symmetric matrix. Find <span class="math-inline">\\(A\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
For a vector-to-scalar function <span class="math-inline">\\(f: \mathbb{R}^n \to \mathbb{R}\\)</span>, the **Hessian** of <span class="math-inline">\\(f\\)</span>, denoted <span class="math-inline">\\(\nabla^2 f\\)</span>, is the <span class="math-inline">\\(n \times n\\)</span> matrix of second partial derivatives of <span class="math-inline">\\(f\\)</span>. Find <span class="math-inline">\\(\nabla^2 f\\)</span> for <span class="math-inline">\\(f(\vec x) = \vec x^T A \vec x\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
A symmetric matrix <span class="math-inline">\\(A\\)</span> is **positive semidefinite** (PSD) if <span class="math-inline">\\(\vec v^T A \vec v \geq 0\\)</span> for all <span class="math-inline">\\(\vec v \in \mathbb{R}^n\\)</span>. In English, this says that <span class="math-inline">\\(A\\)</span> is positive semidefinite if the quadratic form <span class="math-inline">\\(f(\vec v) = \vec v^T A \vec v\\)</span> is always non-negative for all <span class="math-inline">\\(\vec v \in \mathbb{R}^n\\)</span>. Two relevant facts:

<ul class="assignment-list" markdown="1" data-item-count="2">
<li markdown="1">

A twice continuously differentiable vector-to-scalar function <span class="math-inline">\\(f\\)</span> is **convex** if its Hessian is PSD.

</li>
<li markdown="1">

A symmetric matrix <span class="math-inline">\\(A\\)</span> is PSD if and only if all of its eigenvalues are non-negative.

</li>
</ul>

Using the facts above, find the range of values <span class="math-inline">\\(b\\)</span> for which <span class="math-inline">\\(f\\)</span> is convex, and verify your answer by dragging the slider on Desmos.



</div>
</div>

</div>

---

### Introduction: Singular Value Decomposition

([Chapters 10.1](https://notes.eecs245.org/singular-value-decomposition/computing-svd/) and [10.2](https://notes.eecs245.org/singular-value-decomposition/low-rank-approximation/))

Suppose <span class="math-inline">\\(X\\)</span> is any <span class="math-inline">\\(n \times d\\)</span> matrix. Then, there exists a **singular value decomposition (SVD)** of <span class="math-inline">\\(X\\)</span> of the form

<div class="math-display">
$$
X = U \Sigma V^T
$$
</div>

 where:

<table>
<thead>
<tr>
<th style="text-align: left;"><strong>Matrix</strong></th>
<th style="text-align: center;"><strong>Shape</strong></th>
<th style="text-align: left;"><strong>Values Come From</strong></th>
<th style="text-align: left;"><strong>Properties</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;"><span class="math-inline">\(U\)</span></td>
<td style="text-align: center;"><span class="math-inline">\(n \times n\)</span></td>
<td style="text-align: left;">Columns are eigenvectors of <span class="math-inline">\(XX^T\)</span>, called the <strong>left singular vectors</strong> of <span class="math-inline">\(X\)</span></td>
<td style="text-align: left;">Orthogonal, <span class="math-inline">\(U^TU = UU^T = I&#95;{n \times n}\)</span></td>
</tr>
<tr>
<td style="text-align: left;"><span class="math-inline">\(\Sigma\)</span></td>
<td style="text-align: center;"><span class="math-inline">\(n \times d\)</span></td>
<td style="text-align: left;">Each <strong>singular value</strong> <span class="math-inline">\(\sigma&#95;i\)</span> is the square root of the <span class="math-inline">\(i\)</span>-th largest eigenvalue of <span class="math-inline">\(X^TX\)</span> (or <span class="math-inline">\(XX^T\)</span>)</td>
<td style="text-align: left;">Diagonal, with value in position <span class="math-inline">\((i, i)\)</span> equal to <span class="math-inline">\(\sigma&#95;i\)</span> for <span class="math-inline">\(i=1,2,\dots,r = \text{rank}(X)\)</span></td>
</tr>
<tr>
<td style="text-align: left;"><span class="math-inline">\(V\)</span></td>
<td style="text-align: center;"><span class="math-inline">\(d \times d\)</span></td>
<td style="text-align: left;">Columns are eigenvectors of <span class="math-inline">\(X^TX\)</span>, called the <strong>right singular vectors</strong> of <span class="math-inline">\(X\)</span></td>
<td style="text-align: left;">Orthogonal, <span class="math-inline">\(V^TV = VV^T = I&#95;{d \times d}\)</span></td>
</tr>
</tbody>
</table>

If <span class="math-inline">\\(\vec u&#95;i\\)</span> and <span class="math-inline">\\(\vec v&#95;i\\)</span> are the <span class="math-inline">\\(i\\)</span>-th left and right singular vectors of <span class="math-inline">\\(X\\)</span>, respectively, then

<div class="math-display">
$$
\boxed{X\vec v_i = \sigma_i\vec u_i}
$$
</div>

 In matrix form, this is <span class="math-inline">\\(XV = U\Sigma\\)</span>, or equivalently, <span class="math-inline">\\(X = U\Sigma V^T\\)</span>.

Where do the definitions in the table come from? If <span class="math-inline">\\(X\\)</span> is <span class="math-inline">\\(n \times d\\)</span>, then <span class="math-inline">\\(X^TX\\)</span> is <span class="math-inline">\\(d \times d\\)</span> and <span class="math-inline">\\(XX^T\\)</span> is <span class="math-inline">\\(n \times n\\)</span>. Both are square and symmetric. Substituting <span class="math-inline">\\(X=U\Sigma V^T\\)</span> and using <span class="math-inline">\\(U^TU=I\\)</span> and <span class="math-inline">\\(V^TV=I\\)</span> gives

<div class="math-display">
$$
\begin{align*}
X^TX &= (V\Sigma^T U^T)(U\Sigma V^T) = V(\Sigma^T\Sigma)V^T \\\\
XX^T &= (U\Sigma V^T)(V\Sigma^T U^T) = U(\Sigma\Sigma^T)U^T
\end{align*}
$$
</div>

These are the decompositions from the spectral theorem applied to <span class="math-inline">\\(X^TX\\)</span> and <span class="math-inline">\\(XX^T\\)</span>. In the first equation, the columns of <span class="math-inline">\\(V\\)</span> are orthonormal eigenvectors of <span class="math-inline">\\(X^TX\\)</span>, and their eigenvalues are the diagonal entries of <span class="math-inline">\\(\Sigma^T\Sigma\\)</span>. In the second, the columns of <span class="math-inline">\\(U\\)</span> are orthonormal eigenvectors of <span class="math-inline">\\(XX^T\\)</span>, and their eigenvalues are the diagonal entries of <span class="math-inline">\\(\Sigma\Sigma^T\\)</span>. Both diagonal matrices have the same nonzero entries <span class="math-inline">\\(\sigma&#95;1^2,\ldots,\sigma&#95;r^2\\)</span>, where <span class="math-inline">\\(r=\operatorname{rank}(X)\\)</span>.


---

## Activity 4: SVD Fundamentals

Suppose the matrix <span class="math-inline">\\(X\\)</span> has the singular value decomposition <span class="math-inline">\\(X=U\Sigma V^T\\)</span> where

<div class="math-display">
$$
U = \begin{bmatrix}0 & 1 \\\\ 1 & 0\end{bmatrix}, \quad \Sigma = \begin{bmatrix}\sigma_1 & 0 & 0 \\\\ 0 & 2 & 0 \end{bmatrix}, \quad V = \begin{bmatrix}1/\sqrt{2} & | & 0 \\\\ 0 & \vec v_2 & 1 \\\\ 1/\sqrt{2} & | & 0 \end{bmatrix}
$$
</div>

<div class="assignment-parts" markdown="1">
<div class="assignment-part" markdown="1">
<div class="assignment-part-label">a)</div>
<div class="assignment-part-content" markdown="1">
How many rows and columns does <span class="math-inline">\\(X\\)</span> have? What is <span class="math-inline">\\(\text{rank}(X)\\)</span>?



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">b)</div>
<div class="assignment-part-content" markdown="1">
Find <span class="math-inline">\\(\vec v&#95;2\\)</span>.



</div>
</div>

<div class="assignment-part" markdown="1">
<div class="assignment-part-label">c)</div>
<div class="assignment-part-content" markdown="1">
Given that the first column of <span class="math-inline">\\(X\\)</span> and third column of <span class="math-inline">\\(X\\)</span> sum to <span class="math-inline">\\(\begin{bmatrix}0 \\\\ 5\end{bmatrix}\\)</span>, find <span class="math-inline">\\(\sigma&#95;1\\)</span>.


</div>
</div>

</div>

{% endraw %}
