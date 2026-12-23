---
layout: about
permalink: /
published: true
home: true
---

<header class="catalogue-identity">
  <div class="catalogue-intro">
    <h1>Danniell   Hu<span class="catalogue-nickname"> (Danni)</span></h1>
    <p class="catalogue-about">I&rsquo;m a PhD candidate in <a href="https://cse.engin.umich.edu/">Computer Science and Engineering</a> at the <strong>University of Michigan</strong>, advised by <a href="https://sites.google.com/view/elizabethbondi">Elizabeth Bondi-Kelly</a> in the <a href="https://sites.google.com/view/realize-lab">Realize Lab</a> and <a href="https://web.eecs.umich.edu/~weimerw/">Westley Weimer</a> in the Weimer Research Group.</p>
  </div>
</header>

<section class="home-intro" aria-labelledby="intro-title">
  <div class="home-intro-copy">
    <h2 id="intro-title" class="home-research-lead">How do we build AI that fits the people it&rsquo;s meant to serve?</h2>
    <p>I study how developers identify people&rsquo;s needs and turn them into AI designs, and develop frameworks and algorithms for designing with affected communities. Then, I apply what we&rsquo;ve found to the real world: in healthcare, I&rsquo;m building a <strong>prenatal care planning</strong> tool and an <strong>AI scribe for physical therapy</strong>.</p>
    <div class="home-methods">
      <ul>
        <li>Multi-agent systems</li>
        <li>Human-AI interaction</li>
        <li>User studies</li>
      </ul>
    </div>
  </div>
  <div class="home-intro-profile">
    <img class="profile" src="{{ '/assets/images/danni_profile.jpg' | relative_url }}" alt="Danniell Hu">
    <a class="profile-email" href="mailto:{{ site.email | encode_email }}">{{ site.email | replace: "@", " [at] " | replace: ".", " [dot] " }}</a>
    <ul class="profile-links" aria-label="Profiles">
      <li><a href="{{ '/CV/' | relative_url }}">CV</a></li>
      <li><a href="https://scholar.google.com/citations?user={{ site.scholar }}">Scholar</a></li>
      <li><a href="https://www.linkedin.com/in/{{ site.linkedin }}">LinkedIn</a></li>
    </ul>
  </div>
</section>

{% assign featured_pubs = site.publications | where: "featured", true | sort: "year" | reverse %}
{% if featured_pubs.size > 0 %}
<section class="home-section" id="selected-publications" aria-labelledby="publications-title">
<h2 class="section-title" id="publications-title">Selected publications</h2>
<div class="home-section-content">

<ul class="home-pub-list">
  {% for pub in featured_pubs %}
    <li class="home-pub">
      <div class="home-pub-meta">
        {% assign venue = pub.venue_short | default: pub.journal %}
        <span class="venue-mark">{{ venue }}</span>
        <span class="home-pub-year">{{ pub.year }}</span>
      </div>
      <div class="home-pub-body">
        <h3 class="home-pub-title">
          {% if pub.external_url %}<a href="{{ pub.external_url }}" target="_blank" rel="noopener">{{ pub.title }}</a>{% else %}{{ pub.title }}{% endif %}
        </h3>
        <span class="home-pub-authors">{{ pub.authors }}</span>
        {% if pub.takeaway %}<p class="home-pub-takeaway">{{ pub.takeaway }}</p>{% endif %}
      </div>
    </li>
  {% endfor %}
</ul>

<p class="see-all">
  <a href="{{ '/publications/' | relative_url }}">All publications →</a>
</p>

</div>
</section>
{% endif %}

<section class="home-section home-news" aria-labelledby="news-title">
<h2 class="section-title" id="news-title">News</h2>
<div class="home-section-content">

{% include home-news.html limit=5 %}

<p class="see-all">
  <a href="{{ '/news/' | relative_url }}">See all news →</a>
</p>

</div>
</section>

<section class="home-section home-beyond" aria-labelledby="beyond-title">
  <h2 class="section-title" id="beyond-title">Beyond the research</h2>
  <div class="home-section-content">
  <p>Before my PhD, I was an R&amp;D Embedded Software Engineer at <a href="https://www.stryker.com/us/en/index.html">Stryker</a>, primarily in the medical division, developing PCBs and software for hospital bed ecosystems and medical monitoring technologies.</p>
  <p>Outside of research, music is a huge part of my life. I've played violin for 18 years (and counting!) and continue to play in the University of Michigan's <a href="https://sites.google.com/a/umich.edu/campus-orchestras/">Campus Symphony Orchestra</a>. I also love sewing, crocheting, cooking, and playing multiplayer competitive video games.</p>
  <div class="catalogue-photo-pair">
    <figure>
      <a href="{{ '/gallery/#orchestra' | relative_url }}"><img src="{{ '/assets/images/Orchestra/CSO in Hill Auditorium (2022).jpg' | relative_url }}" alt="Campus Symphony Orchestra performing at Hill Auditorium" width="1266" height="585" loading="lazy"></a>
      <figcaption>Campus Symphony Orchestra · Hill Auditorium, 2022</figcaption>
    </figure>
    <figure>
      <a href="{{ '/gallery/' | relative_url }}"><img src="{{ '/assets/images/Travel&Nature/Sweden & Denmark/IMG_9677.jpg' | relative_url }}" alt="Colorful plum and ochre building facades from my Sweden and Denmark travels" width="2880" height="2160" loading="lazy"></a>
      <figcaption>From my travels · Sweden &amp; Denmark</figcaption>
    </figure>
  </div>
  <a class="home-gallery-link" href="{{ '/gallery/' | relative_url }}">More music, places, and everyday life in my gallery →</a>
  </div>
</section>
