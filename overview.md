---
layout: home
title: Overview
nav_order: 1
permalink: /:path/
---

<h1>ECE 531/COS 531: Robot Planning Meets Machine Learning</h1>
<h3 style="margin-top: 1em">Princeton University, Spring 2027</h3>
<hr style="margin: 1em 0">
<p><b>Instructor:</b> <a href="https://tomsilver.github.io">Tom Silver</a></p>

<p><b>Time:</b> Tuesday, Thursday 10:40 AM-12:00 PM</p>
<p><b>Location:</b> To be announced</p>

<p><b>Previous offerings:</b> <a href="/fall2025/">Fall 2025</a></p>

<hr>

<p><b>Course description:</b> Planning and learning are essential for intelligent robots. In this graduate course, we consider how planning and learning can be combined to accomplish difficult tasks over long time horizons with sparse feedback, complicated constraints, and multiple forms of uncertainty. The course combines lectures and student-led paper sessions in three parts.</p>
<ol>
<li><b>Discrete Planning.</b> We study how robots search for sequences of actions that achieve a goal.</li>
<li><b>Planning under Uncertainty.</b> We consider how robots choose actions when they have incomplete information about the current state or the outcomes of their actions.</li>
<li><b>Continuous Planning.</b> We study how robots find collision-free paths and optimize trajectories subject to dynamics.</li>
</ol>
<p>We conclude with <b>Task and Motion Planning</b>, where robots must decide both which actions to take and how to carry them out.</p>

<p><b>Key questions:</b> Throughout the course, we revisit the following questions:
<ol>
<li>What learning and planning should happen in the factory vs. the wild?</li>
<li>Where on the learning-planning spectrum should robots be?</li>
<li>What planning models should be learned?</li>
<li>How should we taxonomize learning-for-planning methods?</li>
<li>What objectives should we use to train and evaluate these methods?</li>
<li>To what extent are learning and planning necessary for general-purpose robots?</li>
</ol>
</p>

<p><b>Prerequisites:</b> This course is designed for graduate students and advanced undergraduates. Students should be very comfortable with Python. Machine learning experience at the level of ECE 364 or COS 324 ("Introduction to Machine Learning") is expected. The following prerequisites are recommended but not required: ECE 346 / COS 348 / MAE 346 ("Intelligent Robotic Systems") and MAE 345 / ECE 345 / COS 346 / MAE 549 ("Introduction to Robotics").</p>

<div class="enrollment-notice">
<p><b>Enrollment:</b> Undergraduate enrollment for Spring 2027 is full. Graduate students may still enroll.</p>
{% if site.waitlist_form_url and site.waitlist_form_url != '' %}
<p>Undergraduates who would like to be considered if a spot opens should fill out the <a href="{{ site.waitlist_form_url }}">waitlist form</a>. There is no need to email the instructor separately; everyone on the waitlist will be contacted if space becomes available.</p>
{% else %}
<p>A waitlist form for undergraduates will be posted here shortly.</p>
{% endif %}
</div>

<p><b>Course structure:</b>
<ul>
<li><b>Lectures.</b> The instructor lectures on a planning problem and its standard algorithms.</li>
<li><b>Paper sessions.</b> Each session is organized around one anchor paper. A team of students leads the session, and each team member takes a different role, such as a historian who places the paper in the context of earlier work or an investor who assesses whether the approach can scale. Each student presents multiple papers in different roles during the semester; the number depends on course enrollment.</li>
<li><b>Problem sets.</b> Three problem sets, primarily coding-based (Python), cover the planning material from lectures.</li>
<li><b>Final project.</b> Students work in teams on a research project at the intersection of planning and learning. Teams submit a proposal, two written updates, and a final report, and they present in class during the last week.</li>
</ul>
</p>
