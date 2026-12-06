---
layout: default2021
title: PF
full_width: true
pfs:
  - year: 2027
    img: /static/content/pf2027/pf2027_800px.jpg
  - year: 2026
    img: /static/content/pf2026/pf2026_800px.jpg
  - year: 2025
    img: /static/content/pf2025/pf2025_800px.jpg
  - year: 2024
    img: /static/content/pf2024/pf2024_800px.jpg
  - year: 2023
    img: /static/content/pf2023/pf2023_800px.jpg
  - year: 2022
    img: /static/content/pf2022/PF2022_800px.jpg
  - year: 2021
    img: /static/content/pf2021/PF2021_800px.jpg
  - year: 2020
    img: /static/content/pf2020/pf2020_800px.jpg
  - year: 2019
    img: /static/content/pf2019/pf2019_800px.jpg
  - year: 2018
    img: /static/content/pf2018/PF2018_name_800px.jpg
  - year: 2017
    img: /static/content/pf2017/pf2017_small.jpg
  - year: 2016
    img: /static/content/pf2016/pf2016_small.jpg
  - year: 2015
    img: /static/content/pf2015/pf2015_640.png
  - year: 2014
    img: /static/content/pf2014/pf2014single.png
  - year: 2013
    img: /static/content/pf2013/pf2013inverted.png
  - year: 2012
    img: /static/content/pf2012/PF2012.jpg
  - year: 2011
    img: /static/content/pf2011/PF2011_scan_800px.jpg
  - year: 2010
    img: /static/content/pf2010/PF2010_scan_800px.jpg
  - year: 2009
    img: /static/content/pf2009/pf2009.jpg
---

<style>
.pf-intro {
  color: #555;
  margin-top: 0;
}
.pf-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 1em;
  align-items: start;
  margin: 1.5em 0 3em 0;
}
.pf-tile {
  display: flex;
  flex-direction: column;
  text-decoration: none;
  background: white;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}
.pf-tile:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.25);
}
.pf-tile img {
  display: block;
  width: 100%;
  height: auto;
}
</style>

<h1 class="header">Ondrej Sika's PF</h1>

<p class="pf-intro">My New Year's greeting cards since {{ page.pfs.last.year }}.</p>

<div class="pf-grid">
{% for pf in page.pfs %}<a class="pf-tile" href="{{ pf.year }}.html">
  <img src="{{ pf.img }}" alt="PF {{ pf.year }}" loading="lazy">
</a>
{% endfor %}</div>
