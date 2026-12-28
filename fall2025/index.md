---
layout: home
title: Fall 2025
nav_exclude: true
has_children: true
has_toc: false
permalink: /fall2025/
---

<h1>ECE 531/COS 531: Robot Planning Meets Machine Learning</h1>
<h3 style="margin-top: 1em">Princeton University, Fall 2025</h3>
<hr style="margin: 1em 0">
<p><i>This page is an archive of the Fall 2025 offering of the course. See the <a href="/">current course website</a>.</i></p>
{% assign archive_pages = site.pages | where: "parent", page.title | sort: "nav_order" %}
<nav aria-label="Fall 2025 course pages">
  {% for item in archive_pages %}
    <a href="{{ item.url | relative_url }}">{{ item.title }}</a>{% unless forloop.last %} · {% endunless %}
  {% endfor %}
</nav>

<p><b>Instructor:</b> <a href="https://tomsilver.github.io">Tom Silver</a></p>

<p><b>Time:</b> Tuesday, Thursday 10:40 AM-12:00 PM</p>
<p><b>Location:</b> Friend Center 009</p>

<hr>

<h2>Quick Links</h2>
<ul>
<li>New student registration: <a href="https://docs.google.com/forms/d/e/1FAIpQLScFXiWyp5Rf2jW-e-CuX51656R7vvsjSRX6O5Tp805Pq-viIw/viewform?usp=sharing">Google form</a></li>
<li>Access homework code: <a href="https://github.com/rpmml/rpmml-code/tree/fall2025-hw3/assignments">GitHub</a></li>
<li>Submit problem sets: <a href="https://www.gradescope.com/courses/1025616">Gradescope</a></li>
<li>Ask questions and receive course announcements: <a href="https://edstem.org/us/courses/86658/">Ed</a></li>
<li>Submit anonymous feedback: <a href="https://docs.google.com/forms/d/e/1FAIpQLSfG2BQKfxvfVwHCwSDi-q7wG2gUNWPdGVIFO5VmfVNoz5mwjA/viewform?usp=sharing">Google form</a></li>
</ul>

<hr>

<p><b>Course description:</b> Planning and learning are essential for intelligent robots. In this course, we will consider how planning and learning can be combined to accomplish difficult tasks over long time horizons with sparse feedback, complicated constraints, and multiple forms of uncertainty. The course will be in two parts. In Part 1, the instructor will lecture on planning and students will complete problem sets to establish a common technical foundation. In Part 2, students will present papers on machine learning for planning while working on extended final projects.</p>

<p><b>Key questions:</b> Throughout the course, we will revisit the following questions:
<ol>
<li>What learning and planning should happen in the factory vs. the wild?</li>
<li>Where on the learning-planning spectrum should robots be?</li>
<li>What planning models should be learned?</li>
<li>How should we taxonomize learning-for-planning methods?</li>
<li>What objectives should we use to train and evaluate these methods?</li>
<li>To what extent are learning and planning necessary for general-purpose robotics?</li>
</ol>
</p>

<p><b>Prerequisites:</b> This course is designed for graduate students and advanced undergraduates. Students should be very comfortable with Python and fairly comfortable with machine learning. Familiarity with planning and robots is encouraged but not required.</p>
