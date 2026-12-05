{% comment %}
  News items: one per line, newest first, written in Markdown.
  Only the first `news_limit` items are shown on the homepage.
  Start a line with // to hide that item (it is skipped and doesn't count).
{% endcomment %}
{% capture news_items %}
**[Dec. 2026]** I will give a talk at [ComPer2026](https://people.clas.ufl.edu/yadav-himanshu/comper2026/).
**[Nov. 2026]** I gave a talk at [SIAM MDS26](https://meetings.siam.org/sess/dsp_programsess.cfm?SESSIONCODE=89750).
**[Nov. 2026]** My paper "[Distance Matrices of Ordered Point Clouds and Their Persistent Homology](https://doi.org/10.1007/s41468-026-00261-z)" has been published in the Journal of Applied and Computational Topology.
**[Oct. 2026]** I gave a talk at the [UAlbany ATiA seminar](https://albanymath.github.io/ATiA/).
**[Oct. 2026]** I gave a talk at the [Math and Data Seminar](https://sites.google.com/view/rutgers-math-data-seminar/) at Rutgers.
{% endcapture %}
{% assign news_limit = 4 %}

## News

<ul>
{% assign news_lines = news_items | strip | newline_to_br | split: "<br />" %}
{% assign news_count = 0 %}
{% for line in news_lines %}
{% assign item = line | strip %}
{% assign item_prefix = item | slice: 0, 2 %}
{% if item != "" and item_prefix != "//" and news_count < news_limit %}
  <li>{{ item | markdownify | remove: "<p>" | remove: "</p>" | strip }}</li>
{% assign news_count = news_count | plus: 1 %}
{% endif %}
{% endfor %}
</ul>
