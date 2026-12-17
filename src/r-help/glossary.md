---
layout: base.njk
title: Glossary of Key Statistical Terms
heading: Glossary of Key Terms
description: Plain-language definitions of the terms used in an introductory statistics course, from variables and regression to p-values and confidence intervals.
permalink: /teaching/pol40950/r-help/glossary/
---

<div class="section"><div class="container narrow prose">

<p class="lede">Plain-language definitions of the terms used in an introductory statistics course. These are working definitions to help you follow along, not exam wording. Terms are grouped by theme, roughly in the order you meet them.</p>

<h2 class="no-caps">Data and variables</h2>
<dl>
  <dt>Observation (case, unit)</dt>
  <dd>One row in your data, the thing you measured. In a dataset of countries, each country is an observation.</dd>
  <dt>Variable</dt>
  <dd>One column. A characteristic that varies across observations, such as income, region, or vote share.</dd>
  <dt>Continuous (numeric) variable</dt>
  <dd>A number that can take many values, such as age, GDP, or temperature.</dd>
  <dt>Categorical variable</dt>
  <dd>A variable made of groups or labels, such as region or party. Its groups are called <em>levels</em>.</dd>
  <dt>Binary variable</dt>
  <dd>A categorical variable with exactly two categories, such as yes/no or pass/fail.</dd>
  <dt>Levels of measurement</dt>
  <dd>How much information a variable carries. Nominal variables are unordered labels, ordinal variables are ordered categories, and interval or ratio variables are numbers you can do arithmetic on.</dd>
  <dt>Missing value (<code>NA</code>)</dt>
  <dd>A cell with no recorded value. R marks these as <code>NA</code>, and they need handling before some calculations will work.</dd>
</dl>

<h2 class="no-caps">Describing data</h2>
<dl>
  <dt>Distribution</dt>
  <dd>The pattern of values a variable takes. Where they cluster, how spread out they are, and whether they lean one way.</dd>
  <dt>Mean</dt>
  <dd>The average. Add the values and divide by how many there are. Sensitive to extreme values.</dd>
  <dt>Median</dt>
  <dd>The middle value when the data are sorted. Less affected by extreme values than the mean.</dd>
  <dt>Mode</dt>
  <dd>The most common value.</dd>
  <dt>Standard deviation</dt>
  <dd>A measure of spread, roughly how far the values sit from the mean on average. Bigger means more spread out.</dd>
  <dt>Histogram</dt>
  <dd>A chart that shows the distribution of one numeric variable by grouping values into bars.</dd>
  <dt>Outlier</dt>
  <dd>A value far from the rest of the data. Worth investigating, since it can be an extreme case or a data-entry mistake.</dd>
</dl>

<h2 class="no-caps">Relationships and regression</h2>
<dl>
  <dt>Correlation</dt>
  <dd>How strongly two numeric variables move together, from &minus;1 (perfect opposite) through 0 (no linear relationship) to +1 (perfect together). Correlation is not causation.</dd>
  <dt>Regression</dt>
  <dd>A method for describing how an outcome changes as one or more predictors change, by fitting a line (or model) through the data.</dd>
  <dt>Outcome (dependent variable, <em>y</em>)</dt>
  <dd>The thing you are trying to explain or predict.</dd>
  <dt>Predictor (independent variable, <em>x</em>, covariate)</dt>
  <dd>A variable you use to explain or predict the outcome.</dd>
  <dt>Intercept</dt>
  <dd>The predicted value of the outcome when all predictors are zero, which is where the line starts.</dd>
  <dt>Slope (coefficient)</dt>
  <dd>How much the outcome is predicted to change for a one-unit increase in a predictor. The heart of interpreting a regression.</dd>
  <dt>Fitted (predicted) value</dt>
  <dd>The value the model predicts for a given observation.</dd>
  <dt>Residual</dt>
  <dd>The gap between what actually happened and what the model predicted (actual minus fitted). Small residuals mean the model fits well.</dd>
  <dt>R-squared</dt>
  <dd>The share of the variation in the outcome that the model explains, from 0 to 1. Higher means the predictors account for more of what is going on, but a high value is not proof of causation.</dd>
  <dt>Multiple regression</dt>
  <dd>Regression with more than one predictor, which lets you look at one relationship while holding others constant.</dd>
  <dt>Dummy variable</dt>
  <dd>A 0/1 variable that puts a categorical group into a regression (for example 1 if coastal, 0 if not).</dd>
  <dt>Interaction</dt>
  <dd>When the effect of one predictor depends on the value of another (for example, education matters more in some regions than others).</dd>
  <dt>Prediction vs causation</dt>
  <dd>A model can predict an outcome from patterns without those predictors <em>causing</em> it. Establishing cause needs more than a good fit.</dd>
</dl>

<h2 class="no-caps">Uncertainty and inference</h2>
<dl>
  <dt>Population</dt>
  <dd>The whole group you care about (for example, all voters), usually too big to measure fully.</dd>
  <dt>Sample</dt>
  <dd>The smaller set you actually observe and analyse, used to learn about the population.</dd>
  <dt>Sampling distribution</dt>
  <dd>The range of results you would get if you drew many samples and calculated the same statistic each time. It is why estimates come with uncertainty.</dd>
  <dt>Central Limit Theorem (CLT)</dt>
  <dd>The result that, with a large enough sample, the distribution of the sample mean is roughly bell-shaped, even when the underlying data are not. It is what makes much of inference work.</dd>
  <dt>Standard error</dt>
  <dd>How much an estimate (like a mean or a slope) would wobble from sample to sample. Smaller means a more precise estimate.</dd>
  <dt>Confidence interval</dt>
  <dd>A range that, given the data, is a plausible home for the true value (for example, "a 95% CI of 2 to 6"). Wider means more uncertainty. It is a statement about the estimate, not about any single case.</dd>
  <dt>Null hypothesis</dt>
  <dd>The default "nothing going on" claim you test against, usually "no effect" or "no difference."</dd>
  <dt>p-value</dt>
  <dd>How surprising your data would be if the null hypothesis were true. Small p-values suggest the data are hard to square with "no effect." It is <em>not</em> the probability that your hypothesis is true, and it says nothing about how big or important an effect is.</dd>
  <dt>Statistical significance</dt>
  <dd>A convention for when a result is unlikely enough under the null to take seriously (often p &lt; 0.05). Significant is not the same as large or important.</dd>
</dl>

<h2 class="no-caps">A first look ahead</h2>
<dl>
  <dt>Logistic regression</dt>
  <dd>A regression for a binary outcome (yes/no, 1/0). Instead of a straight line, it models the probability of the outcome.</dd>
  <dt>Odds and odds ratio</dt>
  <dd>Odds compare the chance of something happening to the chance of it not happening. An odds ratio compares odds across groups, and is how logistic regression results are often reported.</dd>
</dl>

{% include "r-help-nav.njk" %}

</div></div>
