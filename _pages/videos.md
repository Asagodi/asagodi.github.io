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
    padding: 12px; background: white; border: 1px solid var(--global-divider-color); border-radius: 4px; overflow: hidden;
  }
  .video-thumb img { width: 100%; height: 100%; object-fit: contain; }
  .video-thumb .play {
    position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
    width: 72px; height: 72px; border-radius: 50%; background: rgba(0, 0, 0, 0.6);
    display: flex; align-items: center; justify-content: center; transition: background 0.2s;
  }
  .video-thumb .play::after {
    content: ""; margin-left: 6px;
    border-style: solid; border-width: 14px 0 14px 24px; border-color: transparent transparent transparent white;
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
