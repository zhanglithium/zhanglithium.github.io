
---
title: "Technical Assignment 1: Creative Mapping with StoryMapJS"
order: 8
part: Assignments
---

I used StoryMapJS to show three industrial facilities in Harris County, Texas. Harris County has the highest NO<sub>2</sub> levels among the counties in my Houston study area. I selected these facilities based on a [news article published by Inside Climate News](https://insideclimatenews.org/news/30072024/three-facilities-contribute-half-of-houston-chemical-air-pollution/). The three facilities account for 60% of the reported chemical releases in Harris County between 2018 and 2022. I collected their coordinates, images, and descriptions and added them to StoryMapJS. The map helps readers explore the locations of these facilities and learn about their industrial activities.

<link rel="stylesheet" href="{{ '/assets/lib/storymapjs/css/storymap.css' | relative_url }}">

<div id="storymap-ta1" style="width: 100%; height: 700px;"></div>

<script src="{{ '/assets/lib/storymapjs/js/storymap-min.js' | relative_url }}"></script>
<script>
  var storymap = new KLStoryMap.StoryMap('storymap-ta1',
    '{{ "/assets/published.json" | relative_url }}', {});

  window.addEventListener('resize', function () {
    storymap.updateDisplay();
  });
</script>

StoryMapJS is easy to learn and use. It connects geographic locations with text and images. I think it is useful for presenting spatial information and sharing research with the public. It can also help humanities researchers connect places, events, and historical records. However, its functions for data analysis and scientific visualization are limited. I also noticed a limitation of hosting StoryMapJS on GitHub. Changes made in the StoryMapJS editor do not automatically appear on my website. I need to download the updated published.json file and upload it to GitHub every time I make changes. This exercise helped me understand that self-hosting gives users more control over their projects but also requires regular maintenance.
