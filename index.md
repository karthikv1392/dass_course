---
layout: default
title: Home
eyebrow: Course website
---

<div class="hero">
  <div>
    <h1>{{ site.data.course.title }}</h1>
    <p class="lede">A central place for the course plan, lectures, assignments, project information, policies, schedule, and resources.</p>
  </div>
  <div class="hero-note">
    <strong>{{ site.data.course.term }}</strong>
    <p>{{ site.data.course.institution }} · Course materials will be published here as the course progresses.</p>
  </div>
</div>

## Start here

<div class="card-grid">
  <a class="card" href="{{ '/plan/' | relative_url }}">
    <h3>Course plan</h3>
    <p>Topics, learning outcomes, and the overall course structure.</p>
  </a>
  <a class="card" href="{{ '/lectures/' | relative_url }}">
    <h3>Lectures</h3>
    <p>Notes, slides, recordings, and class materials.</p>
  </a>
  <a class="card" href="{{ '/calendar/' | relative_url }}">
    <h3>Calendar</h3>
    <p>Important dates, deadlines, and course milestones.</p>
  </a>
</div>

## Course updates

<div class="notice">
  <p>Announcements and updates will appear here as the course content is finalized.</p>
</div>

