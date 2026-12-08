---
layout: default
ref: about
title: About
description: "The Centre's mission, its four research axes, its partner institutions, and the history from the SEMTL meetings to the SERIQ centre."
permalink: /en/about/
---

<div class="hero">
  <div class="wrap">
    <h1>About</h1>
    <p class="lede">
      SERIQ is an inter-university research centre in software engineering,
      supported by four partner institutions in Québec. It continues a
      series of software engineering research meetings held in Montréal since 2007.
    </p>
  </div>
</div>

<section class="band band--paper">
  <div class="wrap">
    <h2>Mission</h2>
    <p>
      The Centre develops software engineering research that supports the digital
      transformation of science and society. That research is organised around four
      complementary axes: cyber-physical systems, ecosystem and infrastructure,
      architecture and design, and human aspects. Four cross-cutting axes run across
      them: AI, application domains, concerns and qualities, and knowledge transfer.
      The Centre brings together four partner institutions, and the inter-university
      agreement is open to other universities.
    </p>
    <ul class="partner-logos">
      {%- for inst in site.data.institutions %}
      <li>
        <a href="{{ inst.url[page.lang] }}">
          <img class="partner-logo" src="{{ '/assets/img/institutions/' | append: inst.logo | relative_url }}"
               alt="{{ site.data.i18n[page.lang].institutions[inst.key] }}"
               width="{{ inst.width }}" height="{{ inst.height }}"
               style="--logo-h: {{ inst.height | divided_by: 16.0 }}rem"
               loading="lazy" decoding="async">
        </a>
        {%- if inst.faculties %}
        <p class="partner-faculty">
          {%- for f in inst.faculties %}
          <span>{{ site.data.i18n[page.lang].faculties[f] }}</span>
          {%- endfor %}
        </p>
        {%- endif %}
      </li>
      {%- endfor %}
    </ul>
    <p>The Centre's mission also covers the following:</p>
    <ul>
      <li>
        integrating the training of students and postdoctoral fellows into its
        scientific activities, and developing career prospects for early-career
        scientists;
      </li>
      <li>
        exchanging, collaborating and building lasting partnerships with the business
        community and the public sector;
      </li>
      <li>
        cooperating with other organisations working in human-centred
        interdisciplinary software research, in Canada and worldwide.
      </li>
    </ul>
  </div>
</section>

<section class="band band--paper">
  <div class="wrap">
    {%- include executive.html -%}
    {%- include regular-members.html -%}
  </div>
</section>

<section class="band band--surface">
  <div class="wrap">
    <h2>Research axes</h2>
    <p>
      The four axes share a common foundation: software engineering — requirements,
      modelling, testing, integration, security.
    </p>
    <ol class="axes">
      <li data-label="Axis">
        <h3>{{ site.data.i18n[page.lang].axes.cps }}</h3>
        <p>
          Software is no longer confined to purely digital systems; it is embedded in
          physical, biological and social contexts. Digital twins, the internet of
          things, operating systems.
        </p>
      </li>
      <li data-label="Axis">
        <h3>{{ site.data.i18n[page.lang].axes.ecosystems }}</h3>
        <p>
          Software infrastructure now rests on shared platforms and heterogeneous
          supply chains. Software supply chain, cloud and high-performance computing,
          product lines.
        </p>
      </li>
      <li data-label="Axis">
        <h3>{{ site.data.i18n[page.lang].axes.design }}</h3>
        <p>
          Designing a system does not rest on computing expertise alone; it also
          involves domain specialists. Low-code, domain-specific modelling,
          requirements engineering.
        </p>
      </li>
      <li data-label="Axis">
        <h3>{{ site.data.i18n[page.lang].axes.human }}</h3>
        <p>
          People remain at the centre of software systems, as users, operators and
          designers. Accessibility, human-computer interaction, documentation.
        </p>
      </li>
    </ol>

    <h2>Cross-cutting axes</h2>
    <p>
      Four concerns run across the four axes rather than belonging to any one of
      them.
    </p>
    <ul class="cross-axes">
      <li>
        <h3>AI</h3>
        <ul>
          <li>AI for software engineering</li>
          <li>Software engineering for AI</li>
        </ul>
      </li>
      <li>
        <h3>Application domains</h3>
        <ul>
          <li>Science</li>
          <li>Finance</li>
          <li>Transport</li>
          <li>Infrastructure</li>
          <li>Civil society</li>
          <li>Culture</li>
          <li>Industry</li>
          <li>Health</li>
          <li>Aerospace</li>
        </ul>
      </li>
      <li>
        <h3>Concerns and qualities</h3>
        <ul>
          <li>Security</li>
          <li>Reliability</li>
          <li>Adaptability</li>
          <li>Performance</li>
          <li>Sovereignty</li>
          <li>Transparency</li>
        </ul>
      </li>
      <li>
        <h3>Knowledge transfer</h3>
        <ul>
          <li>Scientific audiences</li>
          <li>Industrial audiences</li>
          <li>Governments</li>
          <li>General public</li>
        </ul>
      </li>
    </ul>
  </div>
</section>

<section class="band band--paper">
  <div class="wrap">
    <h2>From SEMTL meetings to the SERIQ centre</h2>
    <p>
      SERIQ builds on 19 years of meetings in Montréal's software engineering
      research community. The MoSART meetings began in 2007 and were held twice a
      year. MOSSER (Montreal Symposium on Software Engineering Research) followed in
      2017, and became SE@MTL, now written SEMTL (Software Engineering at Montreal),
      in 2019. SEMTL held 32 meetings from May 2019 to June 2026, with a pause
      between early 2020 and August 2022 because of the pandemic.
    </p>
    <p>
      Meetings resumed in August 2022, organised by
      Bentley Oakes, roughly every two months. The six Montréal
      universities have hosted and supported them in turn, and some have been held
      alongside conferences such as
      <a href="{{ '/semtl/2025-04-27-icse/' | relative_url }}">ICSE</a> and
      <a href="{{ '/semtl/2026-06-03-polytechnique/' | relative_url }}">SEMLA</a>.
    </p>
    <p>
      Group discussions among SEMTL members also produced a vision paper, presented
      in the main track at
      <a href="{{ '/semtl/2024-09-27-models/' | relative_url }}">MODELS 2024</a>.
    </p>
    <p>
      In October 2026, SEMTL became SERIQ. The meeting series continues. The centre
      extends across Québec and organises its research around the four axes above.
    </p>
  </div>
</section>

<section class="band band--surface">
  <div class="wrap">
    <h2>Press kit</h2>
    <p>Material for presentations, posters and articles about the Centre.</p>
    <h3>Name</h3>
    <p>
      Centre interuniversitaire de recherche en génie logiciel pour la société
      numérique (SERIQ). The French name is the official one and is also used in
      English.
    </p>
    <h3>Description</h3>
    <p>
      SERIQ is an inter-university software engineering research centre in Québec,
      supported by Université de Montréal, Polytechnique Montréal, McGill
      University and École de technologie supérieure.
    </p>
    <h3>Logo</h3>
    <ul class="press-logos">
      <li class="press-logo press-logo--light">
        <img src="{{ '/assets/img/press/seriq-logo-light.svg' | relative_url }}" alt=""
             width="3707" height="2374" loading="lazy" decoding="async">
        <p>
          For light backgrounds:
          <a href="{{ '/assets/img/press/seriq-logo-light.svg' | relative_url }}" download>SVG</a> ·
          <a href="{{ '/assets/img/press/seriq-logo-light.png' | relative_url }}" download>PNG</a> ·
          <a href="{{ '/assets/img/press/seriq-logo-light-ground.png' | relative_url }}" download>PNG with background</a>
        </p>
      </li>
      <li class="press-logo press-logo--dark">
        <img src="{{ '/assets/img/press/seriq-logo-dark.svg' | relative_url }}" alt=""
             width="3707" height="2374" loading="lazy" decoding="async">
        <p>
          For dark backgrounds:
          <a href="{{ '/assets/img/press/seriq-logo-dark.svg' | relative_url }}" download>SVG</a> ·
          <a href="{{ '/assets/img/press/seriq-logo-dark.png' | relative_url }}" download>PNG</a> ·
          <a href="{{ '/assets/img/press/seriq-logo-dark-ground.png' | relative_url }}" download>PNG with background</a>
        </p>
      </li>
    </ul>
    <h3>Contact</h3>
    <p>For press enquiries, write to <a href="mailto:contact@seriq.ca">contact@seriq.ca</a>.</p>
  </div>
</section>
