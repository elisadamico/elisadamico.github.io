---
layout: base.njk
title: Writing and Rendering Your Work in Quarto
heading: Writing and Rendering in Quarto
description: How to write text and R code together in a Quarto document, render it to HTML or PDF, and fix a render that fails.
permalink: /teaching/pol40950/r-help/quarto/
---

<div class="section"><div class="container narrow prose">

<p class="lede">Quarto turns your work into a clean, professional document. You write your text and your R code together in one file, then <strong>render</strong> it. R runs your code and drops the results and charts straight into the page, so there is no copying and pasting output, and your work is fully reproducible.</p>

<h2 class="no-caps">You already have it</h2>
<p>Quarto comes built into recent versions of RStudio, so if you have followed the <a href="/teaching/pol40950/r-help/install/">install guide</a> there is nothing extra to download. If you ever need it on its own, it is at <a href="https://quarto.org/docs/get-started/">quarto.org/docs/get-started</a>.</p>
<p>To start a new document in RStudio, choose File, then New File, then Quarto Document. If your course gives you a template, start from that instead of a blank page.</p>

<h2 class="no-caps">The three parts of a Quarto file</h2>

<h3>1. The header</h3>
<p>The block at the very top, between the <code>---</code> lines, sets the title and output format.</p>
<pre><code>---
title: "My Research Paper"
author: "Your Name"
format: html
---</code></pre>
<p>Change <code>html</code> to <code>pdf</code> if you want a PDF (see the note on PDFs below).</p>

<h3>2. Your writing</h3>
<p>Everything outside a code chunk is plain text, so write normally. A few simple marks add formatting.</p>

~~~
# A big heading
## A smaller heading

Plain text for your paragraphs. Put **two stars** around
text to make it bold, and *one star* for italics.
~~~


<h3>3. Code chunks</h3>
<p>Your R code goes in "chunks" that start with <code>```{r}</code> and end with <code>```</code>. When you render, R runs the chunk and puts the result in the document.</p>
<pre><code>```{r}
library(tidyverse)
my_data &lt;- read_csv("world_co2_countries_2019.csv")
mean(my_data$co2_per_capita)
```</code></pre>
<p>In RStudio you can also click the small green &#9654; arrow at the top right of a chunk to run just that chunk while you work. The backtick lines are instructions to Quarto, so do not select the whole file and run it in the Console.</p>

<h2 class="no-caps">Rendering</h2>
<p>When you are ready to produce the finished file, click the <strong>Render</strong> button at the top of the editor (or press Ctrl+Shift+K, or Cmd+Shift+K on a Mac). RStudio runs all your code from top to bottom and saves the HTML or PDF next to your <code>.qmd</code> file.</p>

<div class="tip">
  <p><strong>Render often, not just at the end.</strong> If you render every so often as you go, you catch a broken chunk while you still remember what you changed, instead of meeting ten errors the night before a deadline.</p>
</div>

<h2 class="no-caps">PDF or HTML?</h2>
<p><strong>HTML is the easy default</strong> and looks good, so use it unless you need a PDF. PDF output needs a LaTeX engine. To add one, run this once in the RStudio <strong>Terminal</strong> tab.</p>
<pre><code>quarto install tinytex</code></pre>
<p>If you share an HTML file, add <code>embed-resources: true</code> under <code>html:</code> in the header. That packs the plots into a single self-contained file.</p>

<h2 class="no-caps">When rendering fails</h2>
<p>If Render stops with an error, the problem is almost always in one of your code chunks, and the error names the chunk.</p>
<div class="table-wrap">
<table>
  <tr><th>Problem</th><th>Fix</th></tr>
  <tr><td>Render fails, but your chunks work when you run them by hand</td><td>Render runs in a <em>fresh</em> R session, so it does not see packages or data you loaded earlier by hand. Make sure every <code>library()</code> call and every step that loads your data is written into a chunk in the document.</td></tr>
  <tr><td>"cannot open file ... No such file or directory"</td><td>The data file is not in the same folder as your <code>.qmd</code>. Keep them together (an RStudio Project makes this automatic).</td></tr>
  <tr><td>A specific chunk errors</td><td>Run that chunk on its own with the green arrow to see the message, then check <a href="/teaching/pol40950/r-help/errors/">Common R errors, decoded</a>.</td></tr>
  <tr><td>A package is missing during render</td><td>Install it once in the Console with <code>install.packages()</code>. Never put <code>install.packages()</code> inside the document itself.</td></tr>
</table>
</div>

{% include "r-help-nav.njk" %}

</div></div>
