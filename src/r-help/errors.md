---
layout: base.njk
title: Common R Errors, Decoded
heading: Common R Errors, Decoded
description: Plain-English translations of the R error messages beginners see most, with the fix for each.
permalink: /teaching/pol40950/r-help/errors/
---

<div class="section"><div class="container narrow prose">

<p class="lede">R's error messages look intimidating, but almost all of them are one of a small handful you will see again and again. Most are quick fixes, such as a missing comma, a package you forgot to load, or a typo. This page translates the common ones into plain English.</p>

<h2 class="no-caps">Two things that fix half of all problems</h2>
<ul>
  <li><strong>Did you load your packages?</strong> Every session, run your <code>library()</code> lines (for example <code>library(dplyr)</code>) at the top before anything else.</li>
  <li><strong>Restart R and run from the top.</strong> In RStudio, choose Session, then Restart R, and run your script from the first line. A surprising number of "impossible" errors come from something you changed earlier in the session.</li>
</ul>

<h2 class="no-caps">The messages you will actually see</h2>

<div class="table-wrap">
<table>
  <tr><th>The message</th><th>What it means</th><th>How to fix it</th></tr>
  <tr>
    <td><code>could not find function "ggplot"</code></td>
    <td>R does not know that function because the package it lives in is not loaded (or there is a typo).</td>
    <td>Load the package first with <code>library(ggplot2)</code>. Check the spelling. If it has never been installed, run <code>install.packages("ggplot2")</code> once.</td>
  </tr>
  <tr>
    <td><code>object 'my_data' not found</code></td>
    <td>You are using a name that does not exist yet in this session, usually because of a typo or a line you never ran.</td>
    <td>Check the spelling and capitalisation exactly (<code>My_data</code> is not <code>my_data</code>). Make sure you ran the line that creates it. The Environment pane (top right) shows what exists.</td>
  </tr>
  <tr>
    <td><code>there is no package called 'dplyr'</code></td>
    <td>The package is not installed on this computer yet.</td>
    <td>Install it once with <code>install.packages("dplyr")</code>, then load it with <code>library(dplyr)</code>. You install once and load every session.</td>
  </tr>
  <tr>
    <td><code>unexpected symbol</code>, <code>unexpected ')'</code>, or <code>unexpected ','</code></td>
    <td>A syntax slip. There is a missing comma or operator, an extra bracket, or two things side by side that R cannot join.</td>
    <td>Look just <em>before</em> where R points. Common culprits are a missing comma between arguments, a <code>+</code> or <code>%&gt;%</code> left off the end of a line, or an unclosed bracket. Check that every <code>(</code> has a <code>)</code>.</td>
  </tr>
  <tr>
    <td><code>unexpected string constant</code></td>
    <td>Usually two quoted items with no comma between them, or a stray quotation mark.</td>
    <td>Add the missing comma, and check that your quotes come in matched pairs.</td>
  </tr>
  <tr>
    <td><code>could not find function "%&gt;%"</code></td>
    <td>You are using the tidyverse pipe but have not loaded it.</td>
    <td>Run <code>library(dplyr)</code> (or <code>library(tidyverse)</code>) first. Or use R's built-in pipe <code>|&gt;</code>, which needs no package.</td>
  </tr>
  <tr>
    <td><code>cannot open file 'data.csv': No such file or directory</code></td>
    <td>R is looking for the file in a different folder from where it actually is.</td>
    <td>Check your working directory with <code>getwd()</code>. Put the data file in that folder, or give the full path. Better still, use an RStudio <strong>Project</strong> so the folder is set for you.</td>
  </tr>
  <tr>
    <td><code>NAs introduced by coercion</code> <em>(a warning, not an error)</em></td>
    <td>You tried to turn text into numbers and some values were not numbers, so they became <code>NA</code> (missing).</td>
    <td>Look at the column. Stray text, symbols, or "N/A" written out as words will do this. Clean those values, then convert.</td>
  </tr>
  <tr>
    <td><code>non-numeric argument to binary operator</code></td>
    <td>You did arithmetic (<code>+</code>, <code>-</code>, <code>*</code>) on something that is not a number, often text or a factor.</td>
    <td>Check the variable's type with <code>class(my_var)</code>, and convert if needed with <code>as.numeric(my_var)</code>.</td>
  </tr>
  <tr>
    <td><code>missing value where TRUE/FALSE needed</code></td>
    <td>A comparison (in an <code>if</code> or a filter) ran into an <code>NA</code> and did not know what to do.</td>
    <td>Handle the missing values first, for example with <code>filter(!is.na(my_var))</code> before the step that breaks.</td>
  </tr>
  <tr>
    <td><code>argument "x" is missing, with no default</code></td>
    <td>A function needs an input you did not give it.</td>
    <td>Check the function's help page with <code>?function_name</code> to see what it expects, and supply the missing argument.</td>
  </tr>
  <tr>
    <td><code>$ operator is invalid for atomic vectors</code></td>
    <td>You used <code>$</code> on something that is not a data frame or list (often a single column or vector).</td>
    <td>Use <code>$</code> only on a data frame (<code>my_data$my_column</code>). If it is already a vector, drop the <code>$</code>.</td>
  </tr>
  <tr>
    <td><code>subscript out of bounds</code></td>
    <td>You asked for a row or column position that does not exist (for example the fifth column of a four-column table).</td>
    <td>Check the size with <code>dim(my_data)</code>, <code>ncol()</code>, or <code>nrow()</code>, and adjust your index.</td>
  </tr>
</table>
</div>

<div class="tip">
  <p><strong>Warning or error?</strong> A <strong>warning</strong> means R did the thing but wants you to check something. An <strong>error</strong> means it stopped and did nothing. Read warnings, but do not panic at them.</p>
</div>

<h2 class="no-caps">Still stuck?</h2>
<p>Copy the <strong>exact</strong> error message. When you ask for help, whether from a classmate, an instructor, or a forum, include the message, the code that caused it, and what you already tried. Pasting the error into a search engine often turns up the answer too. If you use an AI tool to explain an error, check your course's policy first, and make sure you understand the fix before you use it.</p>

{% include "r-help-nav.njk" %}

</div></div>
