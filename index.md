---
layout: page
feature_image: "/img/header.jpg"
feature_text: |
  <div class="hero-copy">
    <p class="hero-eyebrow">Cumberland Valley, Pennsylvania</p>
    <h1>Ride together.<br>Race with purpose.</h1>
    <p>A cycling collective for racers, adventurers, and good humans building community across the Cumberland Valley.</p>
    <div class="hero-actions">
      <a class="button button--primary" href="/BTOGS/">Join a community ride</a>
      <a class="button button--ghost" href="/team/">Meet the collective</a>
    </div>
  </div>
---

<section class="home-intro">
  <p class="section-kicker">What we’re about</p>
  <h2>Good bikes. Good people. Positive impact.</h2>
  <p>We’re cyclists, racers, and adventure riders united by the goal to make an impact in every discipline we pursue while supporting causes that make lives better.</p>
</section>

<section class="home-grid">
  <article class="feature-card">
    <img src="/img/body_img.jpeg" alt="CVC cyclists out on a ride">
    <div class="feature-card__copy">
      <p class="section-kicker">Community rides</p>
      <h2>BTOGS</h2>
      <p>Ride with the crew for big miles, varied terrain, honest banter, and a shared commitment to no one getting dropped.</p>
      <a class="text-link" href="/BTOGS/">Ride details <span aria-hidden="true">→</span></a>
    </div>
  </article>

  <article class="feature-card feature-card--events">
    <div class="feature-card__copy">
      <p class="section-kicker">Make a plan</p>
      <h2>Upcoming rides &amp; events</h2>
      <p>Find the next group ride, race, or get-together on the CVC calendar.</p>
      <a class="button button--primary" href="/events/">Explore events</a>
    </div>
  </article>
</section>

{% assign latest_post = site.posts.first %}
{% if latest_post %}
<section class="latest-post">
  <article class="feature-card feature-card--post{% if latest_post.feature_image %} feature-card--with-image{% endif %}">
    {% if latest_post.feature_image %}
    <a class="latest-post__image" href="{{ latest_post.url | relative_url }}" tabindex="-1" aria-hidden="true">
      <img src="{{ latest_post.feature_image | relative_url }}" alt="">
    </a>
    {% endif %}
    <div class="feature-card__copy">
      <p class="section-kicker">From the blog</p>
      <h2><a href="{{ latest_post.url | relative_url }}">{{ latest_post.title }}</a></h2>
      <p class="latest-post__date"><time datetime="{{ latest_post.date | date_to_xmlschema }}">{{ latest_post.date | date: "%B %-d, %Y" }}</time></p>
      <p>{{ latest_post.excerpt | strip_html | normalize_whitespace | truncatewords: 40 }}</p>
      <a class="text-link" href="{{ latest_post.url | relative_url }}">Read the full post <span aria-hidden="true">→</span></a>
      <a class="text-link latest-post__all" href="{{ '/blog/' | relative_url }}">All posts</a>
    </div>
  </article>
</section>
{% endif %}

<section class="partner-panel">
  <div>
    <p class="section-kicker">Partner with CVC</p>
    <h2>Support the collective.</h2>
  </div>
  <p>We’re always looking for businesses that share our mission and want to help cyclists, communities, and causes thrive.</p>
  <a class="button button--primary" href="mailto:Team@CVC.bike">Start a conversation</a>
</section>
