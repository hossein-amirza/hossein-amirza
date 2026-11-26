
---
layout: default
title: داستانک‌ها
description: دفتر روایت‌های کوتاه از خاطره، زندگی، انسان و تاریخ؛ پنجره‌هایی به جهان خاطره و خیال.
permalink: /stories/
---

{%- assign sorted_stories = site.stories | sort: "date" | reverse -%}
{%- assign total_stories = sorted_stories | size -%}

{%- assign story_count = total_stories | prepend: "00" | slice: -2, 2 -%}
{%- assign story_count_fa = story_count
  | replace: "0","۰"
  | replace: "1","۱"
  | replace: "2","۲"
  | replace: "3","۳"
  | replace: "4","۴"
  | replace: "5","۵"
  | replace: "6","۶"
  | replace: "7","۷"
  | replace: "8","۸"
  | replace: "9","۹" -%}

<section class="stories-section" aria-labelledby="stories-page-title">

  <!-- تابلوی ورودی دفتر داستانک‌ها -->
  <header class="stories-hero">
    <div class="stories-hero-pattern" aria-hidden="true"></div>

    <div class="stories-hero-inner">

      <span class="stories-hero-kicker">
        دفتر روایت‌های ماندگار
      </span>

      <h1 id="stories-page-title">
        داستانک‌ها
        <span>پنجره‌هایی به جهان خاطره و خیال</span>
      </h1>

      <div class="stories-ornament" aria-hidden="true">
        <span></span>
        ❦
        <span></span>
      </div>

      <p>
        گاهی یک لحظه، یک نگاه یا یک خاطره،
        تمام قصه زندگی را در خود جای می‌دهد.
        اینجا دفتر روایت‌هایی است که کوتاه‌اند،
        اما ردّشان در ذهن و دل ماندگار می‌شود.
      </p>

      <a href="#stories-collection" class="stories-hero-button">
        ورود به دفتر داستانک‌ها
        <span aria-hidden="true">←</span>
      </a>

      <div class="stories-hero-bottom" aria-hidden="true">
        <span>خاطره</span>
        <i>✦</i>
        <span>زندگی</span>
        <i>✦</i>
        <span>انسان</span>
        <i>✦</i>
        <span>تاریخ</span>
      </div>

      <div class="stories-hero-count">
        <strong>{{ story_count_fa }}</strong>
        <span>داستان منتشرشده</span>
      </div>

    </div>
  </header>

  <div class="container stories-main">

    <!-- معرفی مجموعه -->
    <div class="stories-heading" id="stories-collection">
      <div>
        <span class="section-kicker">از دفتر خاطرات</span>

        <h2>
          روایت‌های کوتاه از
          <em>لحظه‌های ناگفته</em>
        </h2>

        <p>
          هر داستان، دریچه‌ای به بخشی از زندگی است؛
          گاهی شیرین، گاهی تلخ و همیشه شنیدنی.
        </p>
      </div>

      <span class="stories-heading-index" aria-hidden="true">
        ۰۱
      </span>
    </div>

    <blockquote class="stories-intro">
      <span class="stories-quote-mark" aria-hidden="true">❝</span>
      <p>
        بعضی خاطره‌ها با گذشت سال‌ها کهنه نمی‌شوند؛
        فقط آرام‌تر در گوشه‌ای از ذهن می‌نشینند
        تا روزی دوباره روایت شوند.
      </p>
    </blockquote>

    <!-- ویترین داستانک‌ها -->
    {%- if total_stories > 0 -%}

      <div class="stories-grid" role="list">

        {%- for item in sorted_stories -%}

          {%- assign n = forloop.index | prepend: "00" | slice: -2, 2 -%}

          {%- assign n_fa = n
            | replace: "0","۰"
            | replace: "1","۱"
            | replace: "2","۲"
            | replace: "3","۳"
            | replace: "4","۴"
            | replace: "5","۵"
            | replace: "6","۶"
            | replace: "7","۷"
            | replace: "8","۸"
            | replace: "9","۹" -%}

          <article
            class="story-card{% if forloop.first %} story-card-featured{% endif %}"
            role="listitem"
            itemscope
            itemtype="https://schema.org/BlogPosting">

            <a
              href="{{ item.url | relative_url }}"
              class="story-card-link"
              aria-label="خواندن داستان {{ item.title | escape }}"
              itemprop="url">

              <div class="story-card-top">

                <span class="story-card-number" aria-hidden="true">
                  {{ n_fa }}
                </span>

                {%- if forloop.first -%}
                  <span class="story-card-latest">
                    تازه‌ترین روایت
                  </span>
                {%- endif -%}

                {%- if item.category -%}
                  <span class="story-card-category" itemprop="articleSection">
                    {{ item.category | escape }}
                  </span>
                {%- endif -%}

              </div>

              <!-- تصویر داستان -->
              {%- assign poster_path = item.poster | default: "" | strip -%}

              {%- if poster_path != "" -%}

                <div class="story-card-image">

                  {%- assign poster_alt = item.poster_alt | default: item.title -%}

                  <img
                    src="{{ poster_path | relative_url }}"
                    alt="{{ poster_alt | escape }}"
                    width="640"
                    height="400"
                    loading="lazy"
                    decoding="async"
                    itemprop="image">

                  <span
                    class="story-card-image-overlay"
                    aria-hidden="true">
                  </span>

                </div>

              {%- else -%}

                <div
                  class="story-card-image story-card-no-image"
                  aria-hidden="true">

                  <span>❦</span>
                  <small>روایتی از دفتر خاطرات</small>

                </div>

              {%- endif -%}

              <!-- اطلاعات داستان -->
              <div class="story-card-content">

                <h3 itemprop="headline">
                  {{ item.title | escape }}
                </h3>

                {%- if item.subtitle -%}
                  <span class="story-card-subtitle">
                    {{ item.subtitle | escape }}
                  </span>
                {%- endif -%}

                {%- if item.excerpt -%}
                  <p class="story-card-excerpt" itemprop="description">
                    {{ item.excerpt | strip_html | normalize_whitespace | truncatewords: 25 }}
                  </p>
                {%- endif -%}

                <div class="story-card-footer">

                  {%- if item.date -%}
                    <time
                      datetime="{{ item.date | date_to_xmlschema }}"
                      itemprop="datePublished">
                      {{ item.date | date: "%Y/%m/%d" }}
                    </time>
                  {%- endif -%}

                  <strong>
                    خواندن داستان
                    <span aria-hidden="true">←</span>
                  </strong>

                </div>

              </div>

            </a>

            <meta itemprop="mainEntityOfPage" content="{{ item.url | absolute_url }}">

          </article>

        {%- endfor -%}

      </div>

    {%- else -%}

      <div class="stories-empty" role="status">
        <span aria-hidden="true">❦</span>
        <h3>دفتر داستانک‌ها هنوز در انتظار روایت تازه است.</h3>
        <p>به‌زودی داستان‌های تازه در اینجا منتشر خواهند شد.</p>
      </div>

    {%- endif -%}

    <!-- پایان ویترین -->
    <div class="stories-closing">
      <span aria-hidden="true">❦</span>
      <p>
        برای هر خاطره‌ای، فرصتی دوباره برای روایت هست.
      </p>
      <span aria-hidden="true">❦</span>
    </div>

  </div>
</section>
