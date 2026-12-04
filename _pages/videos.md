---
layout: page
permalink: /videos/
title: videos
description: Recorded talks.
nav: true
nav_order: 4
---

<style>
  /* every thumbnail gets the same 16:9 frame; the figure is fitted inside without cropping */
  .video-thumb {
    position: relative; display: block; width: 100%; max-width: 640px; aspect-ratio: 16 / 9;
    padding: 0; background: white; border: 1px solid var(--global-divider-color); border-radius: 4px; overflow: hidden;
  }
  .video-thumb img { width: 100%; height: 100%; object-fit: contain; }
  /* play button in the top-left corner, where title slides are empty; sized to the frame so it stays clear of the text on phones */
  .video-thumb .play {
    position: absolute; top: 2.5%; left: 2.5%;
    width: min(56px, 9%); aspect-ratio: 1; border-radius: 50%; background: rgba(0, 0, 0, 0.6);
    display: flex; align-items: center; justify-content: center; transition: background 0.2s;
  }
  .video-thumb .play::after {
    content: ""; width: 38%; aspect-ratio: 0.87; margin-left: 8%;
    background: white; clip-path: polygon(0 0, 100% 50%, 0 100%);
  }
  .video-thumb:hover .play { background: var(--global-theme-color); }
</style>

{% for v in site.data.videos %}

{% if v.slideslive %}
  {% capture watch_url %}https://slideslive.com/{{ v.slideslive }}{% endcapture %}
  {% assign watch_label = "watch on SlidesLive" %}
{% else %}
  {% assign watch_url = v.link %}
  {% assign watch_label = v.link_label | default: "watch" %}
{% endif %}

<div class="video-entry mb-5">
  <h4 class="mb-1">{{ v.title }}</h4>
  <p class="text-muted mb-2">
    {{ v.event }}{% if v.paper %} · <a href="{{ v.paper }}">paper</a>{% endif %}{% if watch_url != "" and watch_url %} · <a href="{{ watch_url }}">{{ watch_label }}</a>{% endif %}
  </p>
  {% if watch_url != "" and watch_url and v.thumbnail %}
  <a class="video-thumb" href="{{ watch_url }}" aria-label="{{ watch_label | capitalize }}: {{ v.title }}">
    <img src="{{ v.thumbnail | relative_url }}" alt="{{ v.title }}" loading="lazy">
    <span class="play"></span>
  </a>
  {% elsif v.youtube %}
  <div class="embed-responsive embed-responsive-16by9">
    <iframe class="embed-responsive-item" src="https://www.youtube-nocookie.com/embed/{{ v.youtube }}" title="{{ v.title }}" allowfullscreen loading="lazy"></iframe>
  </div>
  {% endif %}
</div>
{% endfor %}
