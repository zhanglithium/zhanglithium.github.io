---
# HOMEPAGE
layout: page-full-width
title: "EON — Enhanced OMI NO<sub>2</sub>"
permalink: /

# 1. MAIN HOMEPAGE (left text + right picture)
hero:
  label: ""
  name: "EON"
  headline: "Enhanced OMI NO<sub>2</sub>"
  lead: "Sixuan Zhang | PhD researcher at the University of Virginia"
  description: "My research uses satellite remote sensing and machine learning to study air pollution and environmental inequality over time."
  primary_button: "Research"
  secondary_link: "Coursework"

  # RIGHT-SIDE HOMEPAGE PICTURE — CHANGE THESE SETTINGS
  image:
    file: "/assets/img/la_triptych_omi_eon_tropomi.png"
    alt: "Triptych comparing OMI, EON, and TROPOMI NO2 over Los Angeles"
    caption_title: "OMI, EON, and TROPOMI over Los Angeles."
    caption: "This triptych shows how EON reconstructs finer spatial detail between coarse OMI observations and high-resolution TROPOMI observations. July 2, 2025 (local time)."

    column_size: "1.30fr"       # Larger right-side image; 0.95fr = previous size
    width: "100%"              # Picture width INSIDE its box: e.g. 80%, 100%
    height: "auto"             # Picture height: auto, 250px, 350px (keeps box height explicit)
    max_height: "520px"        # Upper limit; actual height also depends on picture width
    frame_height: "auto"       # Exact beige frame height: auto or e.g. 380px
    frame_min_height: "330px"  # Minimum height of beige picture frame
    move_x: "0px"             # Move the entire frame right (+) or left (-)
    move_y: "0px"             # Move the entire frame down (+) or up (-)
    horizontal_align: "center" # left / center / right (picture within frame)
    vertical_align: "center"  # start / center / end
    fit: "contain"            # contain = show whole picture; cover = may crop
    position: "center"        # Only affects an image that is cropped

# 2. ABOUT SECTION
about:
  heading: "About me"
  text: "I am a PhD researcher at the University of Virginia. My research focuses on atmospheric chemistry, satellite remote sensing, machine learning, and environmental inequality."
  link_text: "More about my research"

# 3. RESEARCH SECTION
research:
  heading: "Environmental inequality over time"
  introduction: "My current project uses EON to reconstruct finer-scale NO₂ over Los Angeles and examine how pollution inequality changes across time. The two figures below show relative inequality by poverty, income–race, and race/ethnicity."
  inequality_figures:
    - file: "/assets/img/la_relative_inequality_2004_2025.png"
      alt: "Relative NO2 inequality over Los Angeles from 2004 to 2025 for poverty and income-race inequality"
      title: "Relative NO₂ inequality, 2004–2025."
      caption: "Relative poverty inequality and income-race inequality both increase over time, while annual mean NO₂ declines."
    - file: "/assets/img/la_race_ethnicity_relative_inequality_2004_2025.png"
      alt: "Race and ethnicity relative NO2 inequality over Los Angeles from 2004 to 2025"
      title: "Race and ethnicity relative NO₂ inequality, 2004–2025."
      caption: "Relative inequality remains positive for all four groups compared with non-Hispanic White residents."
  research_cards:
    - heading: "Historical NO₂ Reconstruction"
      text: "EON learns from OMI and TROPOMI to reconstruct finer-scale NO₂ patterns for earlier years when only coarser observations were available."
    - heading: "Urban Air Pollution"
      text: "The Los Angeles case study highlights strong within-city variability, especially in central and eastern parts of the basin."
    - heading: "Environmental Inequality"
      text: "Using fixed 2020 tract boundaries and demographics, I compare long-term NO₂ inequality across poverty, income-race, and race/ethnicity groupings."
  method_note: "Method note: 2004 covers October–December only. The long-term inequality figures use fixed 2020 tract boundaries and demographics. The dashed line in the inequality plots shows annual mean EON NO₂ TVCD, not population-weighted NO₂."

# 4. DIGITAL HUMANITIES SECTION
dh_practice:
  heading: "Digital methods and critical making"
  text: "My digital humanities practice asks not only what a tool can produce, but also how its data, assumptions, and interfaces shape what becomes visible."
  topics:
    - "Digital Mapping"
    - "Text Analysis"
    - "Critical Making"
    - "Data & Archives"
  note: "Selected class exercises and reflections are collected in the coursework section of this site."

# 5. COURSEWORK CARD + FOOTER
coursework:
  label: "DH 8991 · INTRODUCTION TO DIGITAL HUMANITIES"
  heading: "Coursework & reflections"
  text: "Blog posts, critical readings, an annotated bibliography, and practical experiments from the course are collected in a separate space."
  button: "Open coursework"
footer:
  left: "Sixuan Zhang"
  right: "University of Virginia"
---

{% include portfolio/home.html %}
