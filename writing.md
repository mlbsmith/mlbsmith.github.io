---
layout: page
title: Writing
permalink: /writing/
---

<header class="writing-intro" markdown="1">
# {{ page.title }}

Collection of all my long-form writing. The shorter stuff is on [X](https://www.x.com/{{site.footer-links.x}}).
</header>

<div class="writing-divider" aria-hidden="true">
  {% include inkwell.html %}
</div>

<div class="posts">
  {% for post in site.posts %}
    <article class="post">
      <h2><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
      <time class="date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %-d, %Y" }}</time>
      {{ post.excerpt }}
    </article>
  {% endfor %}
</div>
