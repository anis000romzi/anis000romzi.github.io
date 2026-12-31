---
layout: case-study.html
title: TixFly
description: Tixfly case study.
company: PT. Mari Works Solution
role: Full Stack Developer
startYear: 2024
endYear: 2026
tech: [NestJS, Vue.js, PostgreSQL, Redis, RabbitMQ]
liveUrl: https://tixfly.id/
---

## Overview

TixFly is a software-as-a-service (SaaS) app for ticketing and event management. It was my main project at Mari Works. I worked mostly on the booking and payment side, which handled up to thousands of requests a day.

## The problem

The hard part was "ticket wars": when a popular event opens sales, lots of people try to buy at the same moment, and without safeguards two of them could both end up buying the last ticket.

## What I did

I used RabbitMQ to queue those purchases so they're processed in order, and also to let the app's services talk to each other. I added Redis caching to keep frequently read data fast.

<figure class="diagram">

<pre role="img" aria-label="Diagram: buyers A, B, and C all click buy at once. Their purchases go into a queue and are processed one by one, so only buyer A gets the last ticket.">
buyer A ─┐
buyer B ─┼─► [ queue ] ─► A, then B, then C ─► last ticket → A only
buyer C ─┘</pre>

<figcaption><small>Everyone clicks "buy" at once; the queue takes them one by one.</small></figcaption>
</figure>

I also worked on the admin dashboard, where event organizers can see reports on ticket sales, revenue, and attendance.

## What I learned

None of this was rocket science, just well-known patterns, but it was my first time applying them to a real system with real traffic, and it taught me a lot about concurrency.
