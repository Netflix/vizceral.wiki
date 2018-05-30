![Vizceral Logo](https://github.com/Netflix/vizceral/blob/master/logo.png "Vizceral Logo")

1. [What is Vizceral?](#what-is-vizceral)
1. [Why Vizceral?](#why-vizceral)
1. [How do I use Vizceral?](#how-do-i-use-vizceral)
1. [How does Vizceral work?](#how-does-vizceral-work)
1. [Other Resources](#other-resources)

## What is Vizceral?

Vizceral is a visualization component for displaying flows between nodes in a nested set of graphs. Each graph has a set of nodes and connections to be rendered with flow metrics for each connection. Each node can also have it's own set of nodes and connections, allowing the user to 'drill into' each node to visualize another level deep of traffic information.

Netflix currently uses it with three levels: traffic requests into each AWS region, traffic between individual microservices within those regions, and lastly to specifically focus on traffic flowing into and out of a specific microservice.

## Why Vizceral?

Vizceral arose out of the need to be able to understand the state of Netflix's complex microservice architecture in any given region, at a glance, when performing a [traffic failover](http://techblog.netflix.com/2015/09/chaos-engineering-upgraded.html). After researching all known available visualization techniques for the amount of data we need to keep our eye on, we decided that there was no solution to fit our needs, so we decided to craft our own. For more about the idea of 'feeling' the state of the system, check out the Monitorama PDX 2016 talk, [Intuition Engineering at Netflix](https://vimeo.com/173607639), by @jrsquared.

## How do I use Vizceral?

For a quick setup, check [[Getting Started]].

For detailed setup, check [[Configuration]].

For more advanced usage, check [[How to Use]].

## How does Vizceral work?

Vizceral is effectively just a renderer for a JSON data structure, described in much more detail in [[How to Use]]. It takes this JSON structure, runs a layout algorithm on the nodes and connections, and displays the graph on the screen. All other visual features are related to metadata provided within the JSON structure itself.

As far as the metrics themselves are concerned, since we are dealing with metric values that are too large to visualize 1:1 effectively, there is some level of sampling in the number of dots animated.  When there are so many things to keep track of and watch, exact numbers stop being as important and relative information is much more actionable.

## Other Resources

* [Flux: A New Approach to System Intuition](http://techblog.netflix.com/2015/10/flux-new-approach-to-system-intuition.html)
* [Vizceral Open Source](http://techblog.netflix.com/2016/08/vizceral-open-source.html)
* [Intuition Engineering at Netflix](https://vimeo.com/173607639) - A talk by @jrsquared at Monitorama PDX 2016 about Vizceral
* Other Vizceral Repositories
  * [vizceral-react](https://github.com/netflix/vizceral-react) - A React wrapper around the vizceral component to make integrating into React-based apps easier
  * [vizceral-component](https://github.com/netflix/vizceral-component) - A Web Component wrapper around the vizceral component to make integrating easier
  * [vizceral-vue](https://github.com/manico/vizceral-vue) - A Vue wrapper around the vizceral component to make integrating easier (by @manico)
  * [vizceral-example](https://github.com/netflix/vizceral-example) - An example app using vizceral-react and sample data showcasing some features
