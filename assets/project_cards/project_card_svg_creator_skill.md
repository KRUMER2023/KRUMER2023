# Project Card Creator 
Your job is to build the given template of an SVG project card with user given details.

project card is already provided to you, you have to just replace the content with the information given by the user. Do not alter anything in the code other than that.

# Project_Card_SVG_CODE:

```

<svg xmlns="http://www.w3.org/2000/svg"
     width="530" height="230" viewBox="-5 -5 530 230">

  <defs>
    <linearGradient id="paper" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#F2DFC3"/>
      <stop offset="100%" stop-color="#EBD2AE"/>
    </linearGradient>

    <linearGradient id="accent" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#E46B25"/>
      <stop offset="100%" stop-color="#C34C12"/>
    </linearGradient>

    <pattern id="texture" width="20" height="20"
             patternUnits="userSpaceOnUse">
      <circle cx="2" cy="2" r="1" fill="#601C01" opacity=".08"/>
    </pattern>
  </defs>

  <!-- Background -->
  <rect x="1" y="1" width="518" height="218" rx="17"
        fill="url(#paper)" stroke="#601C01"
        stroke-opacity=".3" stroke-width="1.5"/>

  <rect x="1" y="1" width="518" height="218" rx="17"
        fill="url(#texture)"/>

  <!-- [A highlighted corner accents] -->

  <!-- Top-left -->
  <!-- <path d="M50 1 H18 Q1 1 1 18 V40"
        fill="none" stroke="#d75e18f7"
        stroke-width="9" stroke-linecap="round"/> -->

  <!-- Top-right -->
  <!-- <path d="M480 1 H502 Q519 1 519 18 V40"
        fill="none" stroke="#d75e18f7"
        stroke-width="9" stroke-linecap="round"/> -->

  <!-- Bottom-left -->
  <!-- <path d="M50 219 H18 Q1 219 1 202 V180"
        fill="none" stroke="#d75e18f7"
        stroke-width="9" stroke-linecap="round"/> -->

  <!-- Bottom-right -->
  <!-- <path d="M480 219 H502 Q519 219 519 202 V180"
        fill="none" stroke="#d75e18f7"
        stroke-width="9" stroke-linecap="round"/> -->

<!-- [Animated orange border accent] -->
<rect
    x="1"
    y="1"
    width="518"
    height="218"
    rx="17"
    fill="none"
    stroke="#E46B25"
    stroke-width="6"
    pathLength="100"
    stroke-dasharray="18 82"
    stroke-linecap="round"
>
    <animate
        attributeName="stroke-dashoffset"
        from="100"
        to="0"
        dur="6s"
        repeatCount="indefinite"
    />
</rect>

  <!-- Project icon container -->
  <rect x="23" y="23" width="54" height="54" rx="12"
        fill="#601C01"/>

  <rect x="28" y="28" width="44" height="44" rx="9"
        fill="none" stroke="#E46B25" opacity=".7"/>

  <!-- Example project icon: code -->
  <!-- <g fill="none" stroke="#F2DFC3"
     stroke-width="2.8" stroke-linecap="round"
     stroke-linejoin="round">
    <path d="M44 37 L33 50 L44 63"/>
    <path d="M56 37 L67 50 L56 63"/>
  </g> -->

 <svg
    x="29"
    y="29"
    width="42"
    height="42"
    viewBox="0 0 1024 1024"
    preserveAspectRatio="xMidYMid meet"
    xmlns="http://www.w3.org/2000/svg"
    xmlns:xlink="http://www.w3.org/1999/xlink"
>
   [outer_logo_svg_code_without_svg_tags]

</svg>
  

  <!-- Project name -->
  <text x="91" y="46"
        font-family="Arial, Helvetica, sans-serif"
        font-size="22" font-weight="800"
        fill="#3C1700">
    [Project_Name]
  </text>

  <!-- Category -->
  <text x="92" y="68"
        font-family="Arial, Helvetica, sans-serif"
        font-size="12" font-weight="600"
        fill="#A34B18">
    [Project_category]
  </text>

  <!-- External link arrow -->
  <g transform="translate(474 28)"
     fill="none" stroke="#601C01"
     stroke-width="2.5" stroke-linecap="round"
     stroke-linejoin="round">
    <path d="M0 17 L17 0"/>
    <path d="M5 0 H17 V12"/>
  </g>

  <!-- Divider -->
  <path d="M23 96 H497"
        stroke="#601C01" stroke-opacity=".2"/>

  <!-- Description -->
  <text x="25" y="124"
        font-family="Arial, Helvetica, sans-serif"
        font-size="14" fill="#601C01">

      [Description]

    <!-- Example how to add description -->
    <!-- <tspan x="25" dy="0">
      A zero-focus floating workspace to capture selected
    </tspan>
    <tspan x="25" dy="22">
      text and transform it into structured documents.
    </tspan> -->
  </text>

  <!-- Technology tags -->
  <g font-family="Arial, Helvetica, sans-serif"
     font-size="12" font-weight="600">

    <rect x="24" y="173" width="66" height="27"
          rx="7" fill="#D9B98F"/>
    <text x="57" y="191" text-anchor="middle"
          fill="#601C01">[tag]</text>

    <rect x="98" y="173" width="75" height="27"
          rx="7" fill="#D9B98F"/>
    <text x="135.5" y="191" text-anchor="middle"
          fill="#601C01">[tag]</text>

    <rect x="181" y="173" width="82" height="27"
          rx="7" fill="#D9B98F"/>
    <text x="222" y="191" text-anchor="middle"
          fill="#601C01">[tag]</text>

    <rect x="271" y="173" width="62" height="27"
          rx="7" fill="#D9B98F"/>
    <text x="302" y="191" text-anchor="middle"
          fill="#601C01">[tag]</text>
  </g>

  <!-- Small orange decorative accent -->
  <circle cx="490" cy="188" r="8" fill="#e45825"/>

</svg>

```

# Insertion_code :

```
<a href="[project-repo-link]">
    <img 
      src="./assets/project_cards/[project-name-lowercase-no-dash].svg" 
      width="49%"
      alt="[Project name] : [desc.-one-line]. Tech Stack : [list [tags]]" 
    />
  </a>
```

# Rules for editing the Project_Card_SVG_CODE:
- Project card bg and all decorative elements should be intact.
- keep the commented or extra code as it is in the output do not remove any code by yourself.
- User will provide : [Project_Name], [Project_category], [Description], list[[Tags]]
- replace then in the content with proper place holder positions above code in code.
- for `[Description]` place holder you have provided a example in code so as per that fit the description.
- if user if explicitely tell to keep the `[A highlighted corner accents]` in particular corner like "Top-left", "Top-right", etc. then comment out the `[Animated orange border accent]` code.
- if user if explicitely tell to reverse the animation direction then just swap the values of `from` and `to` parameter in `<animate>` tag in code.
- tell user to add there own svg code in "[outer_logo_svg_code_without_svg_tags]" placeholder, or if given do the same.
- for `list[[Tags]]` given by user add then on the `[tag]` place holder one by one and if need more tags then add the similar tag element below code but insure fitting.
- if user readme file of project and not given some values then use that readme to add content as per project.

# Rules Insertion_code:
- this code is for readme file to insert the project svg card.
- do not change path in code, just add the project card name in lower in `[project-name-lowercase-no-dash]` placeholder 
- `[project-repo-link]` : insert project repo link
- `[Project name] ` : project name, word case as per readme-file/given-by-user, eg: SpectraNote, InstaTry, etc
- `[desc.-one-line]` : 1-1.5 line description of project.
- `[list [tags]]` : list of tech stack, not necessary same that added in the project card svg, can be more in length

# Output(give output this only):

1. Project Card SVG Code:

2. Readme Insertion Code: