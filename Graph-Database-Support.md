In a fast connecting and complex world, Graph databases like [Neo4j](http://www.neo4j.org/), [InfiniteGraph](http://www.objectivity.com/products/infinitegraph/) etc are getting popular because they provide lightning-fast access to complex data found in social networks, recommendation engines and networked systems among other similar problems.

Kundera supports Neo4j which is probably the most popular graph database till date. [Our journey](http://architects.dzone.com/articles/marrying-jpa-graph-databases) to making this work has been bumpy because of complex structure of the graph and challenges in fitting things into JPA, specification on which Kundera is based. 

If you are new to Kundera, you can start with [what is Kundera](https://github.com/impetus-opensource/Kundera/wiki/What-is-Kundera) and [Getting started in 5 minutes](https://github.com/impetus-opensource/Kundera/wiki/Getting-Started-in-5-minutes).

## IMDB Example

We'll be using famous IMDB example for our demonstration. Below is graphical representation of data that we would be representing in the form of entities. (Top two circles are **Actor** nodes while bottom 3 nodes are **Movie** nodes. They are connected by edges that represent **Role** relationships)

![IMDB Example](https://docs.google.com/uc?id=0Bw5c4oycbYfdYlFnejZhT3dGcVE)

## Definiing Entities



