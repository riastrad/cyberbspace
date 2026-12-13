---
layout: post.njk
title: A Repository of Film Reviews
summary: Letterboxd is dead, long live LettERBoxd
date: 2026-12-09 09:05:00-5:00
tags:
  - post
  - film
  - review
permalink: /notes/{{ page.date | dateYear }}/{{ title | slugify }}/index.html
---

The New York Times has reached [an agreement to acquire Letterboxd](https://www.nytimes.com/2026/12/07/business/new-york-times-letterboxd-330-million.html). If you hadn't heard the news, I'm sorry to be the one to break it to you.

Listen, Pony Boy, I know nothing gold can stay. And I sincerely hope that the people who built Letterboxd get their due once all the checks have cleared. It's possible nothing will change, but my enthusiasm for their scrappy little social site is weaker because of this acquisition.

I've always been leery of writing effortful reviews of films only for them to live on a proprietary platform, so my tracking over there til now has mostly been for my own benefit. As a result my "reviews" there have never been more than a few cheeky little thoughts, jotted down as credits rolled. Done entirely for my own edification. I'm recording them here[^1] for posterity, since the future Letterboxd now diverges from the one I understood.


{% for film in films %}
<table width="100%">
    <tr id={{ film.title | slugify }}>
        <td style="width:50%;"><a class="header-anchor" href="#{{ film.title | slugify }}"><strong>{{ film.title }}</strong></a></td>
        <td style="width:35%">{{ film.status }} {{ film.date }}</td>
        <td>{{ film.rating }}</td>
    </tr>
    <tr>
        <td colspan="3">{{ film.review }}</td>
    </tr>
</table>
{% endfor %}

[^1]: Reviews are organized in descending order based on date watched.
