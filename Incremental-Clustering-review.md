# Incremental clustering on linked data (2018)

## Description

> clustering should not only be scalable to large volumes, but dynamic enough to deal with changing sources and incorporate new sources
- existing approaches are mostly static
- proposes new scalable approaches
- implementation based on Apache Flink

- Reject the approach of initial set, and separate approach to keep clusters up to date
- no need for expensive computation of large similarity graphs

Instead, entity either creates new cluster, or is added to existing.  This is done in blocks of entities so they are considered together for optimum assignment.

Run algo on datasets from 3 domains for quality and efficiency.
Determine cluster representative, fused from all entitites in cluster
Data source ordering is important.  Probably not an issue for us as we'll do an initial computation before adding new links.

## Reflection

This is about mapping entities from multiple sources into clusters, similar to our problem.  However, their problem assumes that every entity from a particular sources should be assigned to a different cluster (a source-consistent and disjoint entitity assumption).

Their set-up is sensitive to the initial formation of the clusters.  We will not have the same problem as we simply add entities to clusters after the initial clustering step.


# Clustering Large Attributed Graphs: An Efficient Incremental Approach (2010)

## Description

> Existing graph clustering methods mainly focus on the topological structures, but ignore the vertex properties which are often heterogeneous

- New graph clustering algo, SA-Cluster -> unified distance measure
 which augments the graph with extra edges where vertex properties are similar.
Incremental implementation of SA-Cluster,

SA Cluster -> Structure + Attribute; augmentation - shared attribute values are converted into a common edge

## Reflection

Is the "graph" nature of this clustering irrelevant to us?  We don't currently use the edges when doing the type inference.  But shouldn't we take it into account?

# Incremental Clustering and Dynamic Information Retrieval (2004)

## Description

Done in the context of document retrieval, so similarity metric may be close to ours.
Do not concern themselves with the similarity metric, only note these are distance measures in high-dimensional space.

### Hierarchical Agglomerative clustering
Computes treees of clusters; desirable to compute clusters in close to linear time
- Assign the n input points to n distinct clusters
- repeatedly merge pairs of clusters until number is sufficiently small

### Incremental clustering problem
For each new point, either:
- assign it to one of the current $k$ clusters; or
- start a new cluster and merge two existing ones

Greedy algorithms perform poorly
They propose the "Doubling Algo" to achieve amortised O(klogk) per update

## Reflection
Silent on distance metric;

Are we simply adding entities, or changing some more fundamental nature of the vertices?
