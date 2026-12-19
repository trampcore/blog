
---
layout: default
---

# my corner

on the web.

{% for post in site.posts %}
<article class="post-card">

  <h2>
    <a href="{{ post.url }}">{{ post.title }}</a>
  </h2>

  <small>{{ post.date | date: "%B %d, %Y" }}</small>

  {{ post.excerpt }}

  <a href="{{ post.url }}">tell me more →</a>

</article>
{% endfor %}
---
layout: default
---

# my corner

on the web.

{% raw %}{% for post in site.posts %}
<article class="post-card">

  <h2>
    <a href="{{ post.url }}">{{ post.title }}</a>
  </h2>

  <small>{{ post.date | date: "%B %d, %Y" }}</small>

  {{ post.excerpt }}

  <a href="{{ post.url }}">tell me more →</a>

</article>
{% endfor %}{% endraw %}
