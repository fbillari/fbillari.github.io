---
permalink: /research/
title: "Research"
author_profile: true
---

<style>
  .page__content p { text-align: justify; hyphens: auto; -webkit-hyphens: auto; }
  .paper { margin-bottom: 1.6em; }
  .paper .paper-title { margin-bottom: 0.2em; text-align: left; }
  .paper .paper-links { margin: 0; text-align: left; }
  .paper .paper-links a { margin-right: 0.4em; text-decoration: none; }
  .paper .paper-abstract { margin-top: 0.6em; }
</style>

## Job Market Paper

<div class="paper">
<p class="paper-title"><strong>Don't Try Again: Screening Through Attempt Limits</strong><br>
<em>Job Market Paper</em></p>
<p class="paper-links"><a href="/files/Billari_Dont_Try_Again.pdf" target="_blank">[pdf]</a> <a href="#" class="abstract-toggle" aria-expanded="false" aria-controls="abstract-jmp">[Abstract]</a></p>
<div class="paper-abstract" id="abstract-jmp" hidden>
<p>Licensing and civil-service examinations often cap the number of times a candidate may take them. This paper uses mechanism design theory to model the attempt limit as a tool for screening candidates' skills through the dynamic allocation of testing opportunities. In a two-period model, candidates privately know their skill level, and low-skilled candidates can acquire skills between attempts. An attempt limit grants a single attempt but lets the candidate choose when to use it: high-skilled candidates take the test at once, whereas low-skilled candidates postpone it and acquire skills in the meantime. The limit sorts candidates before testing them, but it is incentive compatible only if the test is not too lenient, and it denies high-skilled candidates a second chance. Whether the limit is optimal depends on which features of the test an institution controls: the paper characterizes the optimal testing policy when leniency and accuracy are given, when leniency is chosen as well, and when costly accuracy is also chosen. When the institution that sets the attempt limit takes the test as given, the model predicts that limits should appear at intermediate leniency, and only there. Consistent with this prediction, attempt limits on the Uniform Bar Examination are tightest at intermediate passing scores and rare where the exam is lenient.</p>
</div>
</div>

## Working Papers

<div class="paper">
<p class="paper-title"><strong>Media Capture in Local News Markets</strong></p>
<p class="paper-links"><a href="/files/Billari_Media_Capture_Local_News.pdf" target="_blank">[pdf]</a> <a href="#" class="abstract-toggle" aria-expanded="false" aria-controls="abstract-media">[Abstract]</a></p>
<div class="paper-abstract" id="abstract-media" hidden>
<p>This paper studies how the revenue structure of local news outlets affects political bias. In a Bayesian persuasion model, a monopolist outlet chooses between advertising and subscription income and may be captured by the incumbent. I show that the relationship between advertising revenues and bias is generally inverted-U shaped: a decline in advertising revenues, as the one caused by the entry of online platforms into advertising markets, raises subscription prices, leads readers to demand more informative coverage, and reduces pro-incumbent bias.</p>
</div>
</div>

## Work in Progress

**Competition among Licensing Authorities**

How competition among jurisdictions for mobile professionals shapes attempt limits, passing standards, and the value of portable test scores.

**Why Do Attempt Limits Raise Passing Rates? A Quantitative Analysis**

A dynamic model of repeated attempts, calibrated to U.S. bar exam data, that decomposes the effect of attempt limits into the exclusion of candidates who exhaust their attempts and candidates' responses to the limit.

**[Visual Media Bias: Evidence from Computer Vision and Machine Learning](/files/Billari_Visual_Media_Bias.pdf)**

Whether newspapers use less flattering photographs of politicians from the opposing party, measured with computer vision and identified from the moment a candidate becomes the presumptive nominee.

<script>
  document.querySelectorAll('.abstract-toggle').forEach(function (link) {
    link.addEventListener('click', function (e) {
      e.preventDefault();
      var box = document.getElementById(link.getAttribute('aria-controls'));
      box.hidden = !box.hidden;
      link.setAttribute('aria-expanded', String(!box.hidden));
    });
  });
</script>
