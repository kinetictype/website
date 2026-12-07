---
title: Chart Accessibility for Workday
tagline: Providing accessibility to Workday's charts.
client: Workday
role: UI Designer
timeline: "2018"
goals: Design a pattern library to support people with color blindness.
outcome: >-
  A pattern system built from basic elements, tuned for density in small spaces.
  I met accessibility standards by interpolating colors to reach the right
  contrast.
responsibilities: Visual design, research, exploration, prototyping, and recommendations.
team: A charting developer and the design systems team.
categories:
  - Data Visualization
  - UX/UI Design
  - Design Systems
years: 2018–2019
section: work
start_year: 2018
featured: false
hidden: false
description: >-
  Designing accessible chart fill patterns for Workday, using color
  interpolation to meet contrast standards for people with color blindness.
cover: /images/logos/workdayColor.svg
cover_alt: Workday logo
drawer_image: /images/projects/thumbs/workday-chart-accessibility.webp
drawer_image_alt: Workday bubble chart with accessible dotted fill patterns, shown on a laptop
drawer_whole: true
prototype_size: half
sections:
  - heading: Understanding the Context
    text: >+
      ##### When I began this project, I researched whether the current patterns
      followed any logic. They did not align with the design system colors and
      were hard to read at small sizes; the charting library did not offer any
      guidance. I learned it was a neglected part of the design system, and I
      embraced the challenge.

    images:
      - image: /images/projects/Before_FillPattern_WD.png
        sound: false
        alt: >-
          Legacy Workday fill patterns on a bar chart, with mismatched dot and
          cross patterns
        caption: >-
          I began by researching the legacy fill patterns on the Workday
          platform.
        size: half-text
  - heading: Define Logic to Display the Patterns
    text: >-
      The developer needed guidance on how to implement patterns. He
      experimented with random colors and shapes to test functionality, but the
      result lacked cohesion with the Workday platform.
    images:
      - image: /images/projects/Before_FillPattern_Dev.png
        sound: false
        alt: Before image of Workday chart Patterns that lacked logic.
        caption: >-
          The developer made an attempt to design patterns, and I provided
          guidance on a way to implement them.
        size: text-half
  - heading: Exploring Spatial Density
    text: >+
      ##### After selecting basic elements, I explored options ranging from
      sparse to dense patterns. Once I chose the patterns, I began incorporating
      colors from the design system.

    images:
      - image: /images/projects/FillPattern_processMap-2.png
        sound: false
        alt: Matrix for creating patterns
        caption: >-
          Working with basic elements, I created a matrix to find patterns that
          would contribute to the design system library.
        size: half-text
  - heading: Challenges
    text: >-
      This was new territory, and I developed a process for designing patterns
      on my own and proposing them to my team. I examined the foreground and
      background to determine which contrast would be the most legible.
    images:
      - image: /images/projects/FillPattern_logic.png
        sound: false
        alt: >-
          Diagonal-line fill pattern logic in black and white, one color and two
          colors, each shown normal and reversed with foreground and background
          labels
        caption: >-
          To sort out the contrast levels, I looked at normal and reverse
          pattern structure.
        size: text-half
  - heading: Close Collaboration with Development
    text: >-
      I worked with a CodePen that the developer created to help me formulate
      the color patterns.
    images:
      - image: /images/projects/FP_Interpolation (1).png
        sound: false
        alt: >-
          CodePen comparing color rows interpolated at 0.35 and 0.6, with
          contrast ratios that turn from red to green at 0.6
        caption: >-
          Interpolating the colors to find the right level of contrast for the
          patterns.
        size: half-text
  - heading: Color Interpolation
    text: >+
      ##### Based on legibility standards, I used color interpolation to blend
      the two values. This produced a set of high-contrast color and fill
      pattern pairs. This project created positive business value by
      incorporating accessibility and consistency into Workday's charting
      library. I created logic for how the patterns were displayed and connected
      it to the design system's colors.

    images:
      - image: /images/projects/ShippedPattern-1.png
        sound: false
        alt: >-
          Shipped Workday bubble chart, Profitability by Region and Policy Type,
          with dotted fill patterns on each bubble
        caption: The shipped pattern library.
        size: full
  - heading: Accessible Patterns Shipped in the Workday Platform
    text: >
      ##### The new color schemes and fill patterns significantly improved
      accessibility across the platform, making it easier for a wider range of
      individuals to navigate and interact with charts in the Workday
      enterprise. The patterns shipped, met usability and contrast standards,
      and were incorporated into the design system. The project was well
      received.
---
When I joined the company, Workday Analytics was replacing the current visualization library with one capable of handling larger volumes of data. Over two months, I audited the current framework, conceptualized a pattern-based approach, implemented the designs, and tested the patterns internally. Accessibility is the ethically right thing to do. I was thrilled to have the opportunity to contribute to this feature.