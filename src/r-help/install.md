---
layout: base.njk
title: Installing R and RStudio
heading: Installing R and RStudio
description: A step-by-step guide to installing R, RStudio, and the tidyverse, including older RStudio releases for older Macs.
permalink: /teaching/pol40950/r-help/install/
---

<div class="section"><div class="container narrow prose">

<p class="lede">You need two free programs. <strong>R</strong> is the engine that does the statistics, and <strong>RStudio</strong> is the window you actually work in. Install R first, then RStudio. It takes about ten minutes.</p>

<h2 class="no-caps">Step 1. Install R</h2>
<ol>
  <li>Go to <a href="https://cloud.r-project.org/">cloud.r-project.org</a>.</li>
  <li>Click the download link for your system.
    <ul>
      <li><strong>Windows.</strong> "Download R for Windows", then "base", then "Download R for Windows".</li>
      <li><strong>Mac.</strong> "Download R for macOS", then choose the file that matches your chip (Apple Silicon or Intel). If you are unsure, the Apple Silicon one is right for most recent Macs.</li>
    </ul>
  </li>
  <li>Open the downloaded file and accept all the default options. You do not need to change anything.</li>
</ol>

<h2 class="no-caps">Step 2. Install RStudio</h2>
<ol>
  <li>Go to <a href="https://posit.co/download/rstudio-desktop/">posit.co/download/rstudio-desktop</a>.</li>
  <li>The page detects your system and offers the right free "RStudio Desktop" download. Click it.</li>
  <li>Open the downloaded file and install with the defaults. On a Mac, drag RStudio into your Applications folder.</li>
</ol>

<div class="warn">
  <p><strong>On a Mac running macOS 13 or older?</strong> The current RStudio needs macOS 14 or newer, so it will not run and you need an older release instead. These are full, stable versions, and everything on this site works the same in them.</p>
  <ul>
    <li><strong>macOS 13 (Ventura).</strong> <a href="https://download1.rstudio.org/electron/macos/RStudio-2025.09.1-401.dmg">RStudio 2025.09.1+401</a></li>
    <li><strong>macOS 12 (Monterey).</strong> <a href="https://download1.rstudio.org/electron/macos/RStudio-2024.09.1-394.dmg">RStudio 2024.09.1+394</a></li>
    <li><strong>Anything older.</strong> Check <a href="https://docs.posit.co/supported-versions/rstudio.html">Posit's compatibility table</a>.</li>
  </ul>
  <p>To find your version, open the Apple menu and choose About This Mac. If you install an older release, ignore any prompt to update, since newer builds will not launch on your system.</p>
</div>

<h2 class="no-caps">Step 3. Open RStudio and check it works</h2>
<p>Open <strong>RStudio</strong> (not R itself). You will see several panes. Find the <strong>Console</strong> (the large pane, usually on the left), click into it, type this next to the <code>&gt;</code> prompt, and press Enter.</p>
<pre><code>1 + 1</code></pre>
<p>If R replies <code>[1] 2</code>, everything is working.</p>

<h2 class="no-caps">Step 4. Install the packages</h2>
<p>Packages add extra tools to R. Install the main one by pasting this into the Console and pressing Enter. It may take a few minutes and print a lot of text, which is normal.</p>
<pre><code>install.packages("tidyverse")</code></pre>
<p>You <strong>install</strong> a package once. After that you <strong>load</strong> it each session with <code>library()</code>.</p>
<pre><code>library(tidyverse)</code></pre>

<div class="tip">
  <p><strong>A good habit from day one.</strong> Use RStudio <strong>Projects</strong> (File, then New Project). A project keeps each piece of work in its own folder, so R always knows where your data and files are.</p>
</div>

<h2 class="no-caps">If something goes wrong</h2>
<ul>
  <li><strong>No working laptop, or the install will not cooperate?</strong> You can run everything free in your browser with <a href="https://posit.cloud/">Posit Cloud</a>. Make a free account and there is nothing to install.</li>
  <li><strong>An error message?</strong> Check <a href="/teaching/pol40950/r-help/errors/">Common R errors, decoded</a>.</li>
</ul>

<p>Once you are set up, the next step is learning to write and render your work in <a href="/teaching/pol40950/r-help/quarto/">Quarto</a>.</p>

{% include "r-help-nav.njk" %}

</div></div>
