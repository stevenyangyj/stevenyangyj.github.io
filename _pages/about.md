---
layout: home
permalink: /
title: "Research"
excerpt: "Yijun Yang, postdoctoral researcher at Tsinghua University’s KEG and researcher at Z.ai, working on GLM post-training and multimodal agents."
redirect_from:
  - /about/
  - /about.html
---

I’m a postdoctoral researcher at [Tsinghua University’s KEG](https://keg.cs.tsinghua.edu.cn/) and a researcher at [Z.ai (智谱)](https://z.ai/company){:.affiliation}. I’ve contributed to post-training for the GLM series, from [GLM-5.2](https://z.ai/blog/glm-5.2) to [5.4](https://z.ai/blog/glm-5.4), and to the [slime](https://github.com/THUDM/slime) training infrastructure.

I study how multimodal agents use reinforcement and imitation learning to act in complex environments.

{% include contact.html %}

<details open markdown="1">
<summary>Background and experience</summary>

I earned my Ph.D. in [Computer Science](https://www.uts.edu.au/about/faculty-engineering-and-information-technology/computer-science) from the [University of Technology Sydney (UTS)](https://www.uts.edu.au/), where I was a member of [Prof. Chengqi Zhang](https://profiles.uts.edu.au/Chengqi.Zhang)’s research group. I’ve also worked closely with [Prof. Tianyi Zhou](https://tianyizhou.github.io/). I was a research intern at JD Explore Academy. As a researcher at [Tencent Hunyuan](https://hunyuan.tencent.com/), I helped develop multimodal models.

</details>

{% include research.html %}

<section>
<h2 id="news">News</h2>
<div class="news-scroll" role="region" aria-labelledby="news" tabindex="0">
  <ul>
    {% assign recent_news = site.data.news | sort: 'month' | reverse %}
    {% for item in recent_news limit:10 %}
    <li><time datetime="{{ item.month }}">{{ item.month }}</time> <span>{{ item.text }}</span></li>
    {% endfor %}
  </ul>
</div>
</section>
