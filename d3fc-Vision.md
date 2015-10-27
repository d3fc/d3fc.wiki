This wiki page gives a brief outline of the d3fc project vision and the direction we see it evolving over the next few months.

## Current status

The project initially started as a financial-focused set of components for D3. Over time we have seen that the techniques that have been developed are equally relevant to non-financial users. This means that over time we have down-played the financial connections, ultimately dropping the acronym D3 Financial Components (D3FC), in favour of the more ambiguous d3fc.

Currently the project feels like it sits on the fence, it is too financial for many potential users, but not financial enough for others.

In the medium-term we would like to split the project into the following:

 * d3fc-core - a core set of charting components that are relevant to a wide audience
 * d3fc-finance - financial specific components and features

We haven't determined whether this means two different websites / repos. 

## Guiding Principles

The whole reason we are doing d3fc is because we believe we have something different to offer, a unique perspective. As a result, we have been careful not to veer off into rolling our the usual patterns and solutions. If we do not have a novel solution for something, the best course of action is not to do it!

## The Journey

Before we make the split we would like to broaden the features of this library in both areas. The following is a brain-dump of features:

### d3fc-core

Quick wins:

 * Support different point shapes #680
 * SVG legend #672 (should consider discrete and continuous / interpolated legends)
 * A more generic tooltip
 * Spline series
 * Step series
 * Inverted colours for band-series
 * Error bars series

More complex:

 * Responsive charts #573
 * Pie / Donut (can we actually add anything here?)
 * Animation support

**NOTE:** At some point we should flip-over to defaulting series to use `x` and `y` properties, rather than `date` and `close`

### d3fc-financial

Quick wins:
 * Indicators! See: http://www.investopedia.com/terms/t/technicalindicator.asp

More complex:
 * A navigator chart
 * Streaming data component (How do we handle merging streamed data with historic?)
 
### website

We have some great detail-level documentation for the components, and a few very complex examples, but little in-between. Most projects have a set of examples which are basically cut'n'paste ready solutions for a wide range of simple chart types:

 * http://nvd3.org/examples/index.html
 * http://c3js.org/examples.html
 * http://www.amcharts.com/demos/

Our examples page could be expanded to illustrate the broad range of charts that you can build with d3fc, as well as show-casing the more complex aexamples.
