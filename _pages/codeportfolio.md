---
layout: archive
title: "Coding"
permalink: /codeportfolio/
author_profile: true
---
{% include base_path %}

## <i>Xenopus</i> microbiome analysis (FEMS Microbiology Ecology)

This study examined the composition and inheritance of microbial communities at different stages of the <i>Xenopus laevis</i> life cycle, using 16S amplicon sequencing. Selected components of the analysis are provided in the below RMD/HTML file. 

[View the analysis and code (HTML report)]({{ base_path }}/files/xenomicro_analysis.html){: .btn .btn--primary target="_blank" rel="noopener"}

Full paper available at [https://academic.oup.com/femsec/article/100/11/fiae131/7774408](https://academic.oup.com/femsec/article/100/11/fiae131/7774408){:target="_blank" rel="noopener"}

{% for post in site.codeportfolio %}
  {% include archive-single.html %}
{% endfor %}
