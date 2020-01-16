# November
## 18/11
* Search for a project topic
* Group constitution
* Installation of data gathering apps : AppUsage, 3G Watchdog

## 22/11
* Project topic identified and validated by a teacher
* Choice of technical infrastructure : D3, VueJS, Leaflet

## 26/11
* Sketches design
* Choice of visualizations, we will try to produce two of them : a Chord Diagram and a Radial Tree

See our dedicated [wiki on sketches](https://github.com/abardou/viz-habits/wiki/Sketches)

## 27/11
* Technical architecture deployed
* Dataset creation (Python)

| User ID | Timestamp  | App Name | Duration | Lat        | Long      |
|:-------:|:----------:|:--------:|:--------:|:----------:|:---------:|
| 1       | 1575502935 | YouTube  | 300      | 45.7784833 | 4.8733384 |

## 28/11
* Brainstorming about filters
* Development of temporal filter with D3

# December
## 02/12
* Logical representation of Chord Diagram
* Temporal filter fully working with Vue.js

![Temporal Filter](https://github.com/abardou/viz-habits/blob/master/doc/wiki/temporal.png)

## 04/12
* Chord Diagram first preview

![App Chord](https://github.com/abardou/viz-habits/blob/master/doc/wiki/chord_diag.png)

## 05/12
* Brainstorming. Conclusion : we will implement a Force Directed Graph instead of a Chord Diagram
* Force Directed Graph first preview + drag interaction

![App Graph](https://github.com/abardou/viz-habits/blob/master/doc/wiki/first_graph.png)

## 06/12
* App icons scrapping from Google Play (Python)
* App icons preprocessing (Python)
* Graph mouseover interaction
* Graph with icons on nodes

![App Graph](https://github.com/abardou/viz-habits/blob/master/doc/wiki/graph_icons.png)

## 08/12
* Radial Tree first preview ([source](https://blockbuilder.org/mbostock/4063550))

## 09/12
* Beginning of drafting of Document de Cadrage

## 10/12
* Radial tree data modelisation

## 11/12
* Document de Cadrage finalized
* Final dataset available
* Tooltip on app icons : Name of the app
* Tooltip on the edge between 2 apps : Number of sequences through this edge
* Mouse over app icons : Highlight the icons and edges of all sequences containing the app
* Mouse over edges : Highlight the current sequence from the edge source to the children's leaves
* Edge width depending on the number of sequences through this edge
* Radial tree app icons display

![Radial Tree](https://github.com/abardou/viz-habits/blob/master/doc/wiki/rt_icons.png)

## 12/12
* Crash Course about Vue.js by Hugo

## 14/12
* Redesign of the Graph according to final dataset
* RangeSlider filter available

![Range Slider](https://github.com/abardou/viz-habits/blob/master/doc/wiki/range_slider.png)

## 15/12
* Bugfixes on preprocessing
* MapFilter able to display data with colors

![Map Filter](https://github.com/abardou/viz-habits/blob/master/doc/wiki/map_filter.png)

## 21/12
* Starting of development of FilterGroup
* RadialTree under dev

# January
## 04/01
* Final layout for visualization

![Final Layout1](https://github.com/abardou/viz-habits/blob/master/doc/wiki/final_layout1.png)

## 08/01
* Logical interactions between components
* GitHub Pages deployment

## 09/01
* Activation of MapFilter with checkbox
* Scale change for RangeSlider

## 11/01
* Issues 2, 3, 4, 5 done (Map, Graph)
* Dark Mode

![Dark Mode](https://github.com/abardou/viz-habits/blob/master/doc/wiki/dark_mode.png)

## 12/01
* Force design enhanced
* Labels for filter
* Start the design of the demo site

## 13/01
* Tooltip added for filters and visu
* Website design done

## 15/01
* Integration of RadialTree (Dendogram) in bonus

## 16/01
* Better document redaction
* Dendogram to Tidy

![Tidy](https://github.com/abardou/viz-habits/blob/master/doc/wiki/tidy.png)

* Final design

![Final design](https://github.com/abardou/viz-habits/blob/master/doc/wiki/final_layout.png)