# Roadmap

## Trace Event Support

### Chrome

Take out part of the [Overlooker project](https://github.com/overlookerjs/overlooker/blob/master/src/stats/index.js#L164) and implement full processing of trace events.

#### Improvements

* Add screenshots plugin
* More information in tooltip
* Add resources metrics (total downloaded size, etc)
* Source maps support - for function names and call stacks

### Android

Need to research.

### Linux

Need to research.

## Global

### Tooltip

* Links support
* Images support
* Tables
* Markdown support (?)

### User menu

* Engine for menu creating
* appearance settings
* * manual settings
* * themes
* loading another data
* save current data in file
* help
* contacts (link to github)
* API for creating menu 

## Plugins

### Common

* saving interface appearance in localstorage or another place
* plugin moving between each other
* dynamic grid
* * plugin can be placed anywhere but should stick to another plugin or side (left, right, top, bottom)
* * plugin resizing
* * dynamic toggle plugin creating

### Timeframe selector

* add support for waterfall plugin - each span in waterfall data should increment line for 1 digit in each time (like a for flame chart)
* chart based on nodes type - each type in flame chart data or waterfall data should be represented by another line in chart

### Flame Chart

* nodes appearance
* * span with stripes
* * line span
* composite spans with intervals (like a waterfall spans)

### Waterfall 

* nodes appearance
* * span with stripes

### New plugins

#### Call stack

* while selecting node show sequence of calls
* self time and total time in each call in stack
* sorting

#### Analytics

* statistic by node type - pie chart or vertical bar chart
* statistic by node name - list with sorting and search
* line chart (x - time, y - count of calls) 

#### Search plugin

* possibility to search in flame chart or waterfall data
* nodes highlighting

## DX

### Eslint & Prettier

### Typescript

### Build

* dist with clear js files with typings

### CI

* Builded and available version of flame-chart-js on each branch

## Users DX

### Fast changes in flame-chart tree

Remove objects recreating in tree-clusters. It give us possibility for changing nodes by links with fast render after it, without any expensive processing.
Scenarios: 
* implementation of fast highlighting on flame-chart - change color for some nodes
* easy nodes comparing by links - can be usable in event callbacks



# Road map

## Trace event support

### Chrome

Take part of the [Overlooker project](https://github.com/overlookerjs/overlooker/blob/master/src/stats/index.js#L164) and implement full trace event handling.

#### Improvements

* Add screenshot plugin
* Additional information in tooltip
* Add resource metrics (total downloaded size, etc.)
* Support for source maps - for function names and call stacks

### Android

Need to explore.

### Linux

Need to explore.

## Global

### Prompt

* Link support
* Image support
* Tables
* Markdown support (?)

### User's menu

* Menu engine
* appearance settings
* * manual settings
* * themes
* loading other data
* save current data to file
* help
* contacts (github link)
* API for menu creation

## Plugins

### General

* saving the appearance of the interface in localstorage or elsewhere
* plugins can move between each other
* dynamic grid
* * the plugin can be placed anywhere, but it must be attached to another plugin or side (left, right, top, bottom)
** plugin resizing
** dynamic creation of switching plugin

### Timeframe selection

* added support for the waterfall plugin - each range in the waterfall data should increase the line by 1 digit each time (same as for the flame chart)
* chart based on node type - each type in flame chart data or waterfall data must be represented by a different line in the chart
* visual configuration - users must choose what data they want to see

### Flame diagram

* appearance of spans
** span with stripes
** span with line
* compound spans with intervals (like waterfall spans)

### Waterfall

* appearance of spans
** span with stripes

### New plugins

#### Call stack

* show call stack when span is selected
* self time and total time in each call on the stack
* table view and call tree explorer
* sorting

#### Analytics

* statistics by node type - pie chart or vertical bar chart
* statistics by node name - list with sorting and search
* line chart (x - time, y - number of calls)

#### Search plugin

* ability to search in flame diagram or waterfall data
* Highlight nodes

## DX

### Eslint and prettier

### Typescript

### Build

* dist with clear typed js files

### CI

* Embedded and available version of flame-chart-js in every branch

## DX Users

### Quick changes in the flame chart tree

Remove re-creation of objects in tree clusters. This gives us the ability to change nodes by reference, followed by fast rendering without any expensive processing.
Scenarios:
* fast highlighting on the flame diagram - changing the color of some nodes
* simple comparison of nodes by reference - can be used in event callbacks