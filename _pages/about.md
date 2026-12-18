---
layout: about
title: about
permalink: /
subtitle: <a class=extra_space href='https://www.linkedin.com/in/joseph-junzhe-zhu-38023113b/'>Linkedin</a> <a class=extra_space href='https://x.com/josephzhu2000'>Twitter</a> <a class=extra_space href='https://scholar.google.com/citations?user=ss3SR9YAAAAJ&hl=en'>Google Scholar</a> <a class=extra_space href='https://github.com/JunzheJosephZhu'>Github</a> <a class=extra_space href='mailto:junzhe.joseph.zhu@gmail.com'>Email</a> <a href=# class="collapsible extra_space">Wechat</a> <a class="content">josephz2000</a> 

lazy_math: true  # MathJax only loads when a demo tab with math is opened
profile:
  align: right
  image: profile_small.jpg
  image_circular: false # crops the image to make it circular
  address: >

work: false  # "Places I worked at" (hidden)
news: false  # includes a list of news items
selected_papers: true # includes a list of papers marked as "selected={true}"
previous: false # "Previous Life" section (hidden)
social: true  # includes social icons at the bottom of the page
---
I am a roboticist/AI researcher focused on both building physical robots and training AI agents with RL. I started training neural networks in 2019, beginning with an LSTM that generated Shakespeare-style sonnets one character at a time. Since then, my research has spanned robotics, 3D vision, and reinforcement learning for large language models.

I went to Stanford CS. I published some research papers under the supervision of Jiajun Wu in <a href="https://svl.stanford.edu/">Stanford Vision and Learning Lab</a>(directed by Fei-Fei Li), and with Sanmi Koyejo in <a href="https://ilwiki.stanford.edu/doku.php?id=snap-servers:snap-servers">SNAP</a>. I later dropped out and founded a startup to build robot chefs for 3+ years. Recently, I've been building AI agents at Jump Trading.

Previously, I graduated from UIUC in Electrical Engineering in 2.5 years with a top GPA and published a few papers, advised by <a href="http://www.ifp.illinois.edu/~hasegawa/">Prof. Mark Hasegawa-Johnson</a>.

#### Project demos
{::nomarkdown}
{% include demos.html %}
{:/nomarkdown}

#### The 2 problems I care about the most

1. **How to efficiently bridge robot-use LLMs with low-level control?** Robot-use LLMs can reason, but they don't natively work in the action space (i.e. have the muscle memory) of specific embodiments. How do we develop a protocol (e.g. a 3D spline, affordances, or something more implicit?) that universally translates a robot-use LLM into low-level control commands, at low latency and high throughput?
2. **How to simulate the physical world accurately?** We don't yet have accurate physics models for a ton of things (meat being cooked, paper folding, yarns in ropes, etc). AI is clearly making scientific breakthroughs in easily provable things (math, coding), while physics is a state machine only partially observable through sensor signals like video and force. Can AI reverse engineer the physical world through these signals and give us an accurate copy of the real world?

<div style="margin-bottom: 2.5rem"></div>
