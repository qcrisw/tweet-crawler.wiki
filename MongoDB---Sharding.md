Sharding is a method for distributing data across multiple machines.

MongoDB uses sharding to support deployments with **very large data sets** and/or **high throughput operations**.

Sharding is one of the main ways in which MongoDB supports "horizontal scaling".

# Vertical vs. Horizontal Scaling

## Vertical Scaling
* Using a *single* machine with very high compute & storage capacity
* Pros
  * Simple to manage and administrate
  * All data co-located on a single machine
* Cons
  * May not operate efficiently under high load
  * Practical upper limit on CPU & storage capacity of single machine

## Horizontal Scaling
* Using *many* machines with average compute & storage capacity
* Pros
  * Enables parallel handling of incoming queries
  * Additional capacity can be dynamically managed (by adding/removing cluster nodes)
  * Overall cost of many commodity machines can be _less than_ single high-powered machine
* Cons
  * May be challenging to manage & administrate
  * Increased complexity of system infrastructure

# Sharded Cluster - Architecture

[Architecture Diagram](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=MongoDB%20-%20Sharded%20Cluster#R1Zrfd5sgFMf%2FmjwuRwVN%2BthlW%2FewX%2BfkYdujVWI4JeKQNOn%2B%2BkEEFTCNszZJ%2B5DqRRE%2F98vlXpIJWGz2dywu1l9pisgk8NL9BHyYBMHcC8WnNDxVBghgZcgYTiuT3xiW%2BC9SRk9ZtzhFpXEhp5RwXJjGhOY5SrhhixmjO%2FOyFSXmU4s4Q45hmcTEtf7EKV%2Br1wq9xv4Z4Wytn%2Bx7quU%2BTh4yRre5et4kAKvDX9W8iXVf6vpyHad01zKBjxOwYJTy6mizXyAi0Wps1X2fjrTW42Yo531uCKobHmOyVa%2B%2BIFjeG3i3RUFwEnNMczVW%2FqT5HN4QyT78CXi%2FW2OOlkWcyNadEISwrfmGqGZ3TGqYj4hxtG%2BZ1BjvEN0gzp7EJaoVQMVL6Uk7Ytc4x9dI1y3HRMoWKz1kdc8NE3GgsHQjAg6iDc0zWl4dFD86I5XQoeLwEDeI%2BYpOs4jLoprEK7yX%2FMaAE84tOKADjt8Bpza%2BhE50mo6Y%2BYU8TJ4IFrJhpzHdV%2Fr6cl8b6mDzfctFL2g8bUW%2BhQ%2FeOPhAB71wBHizNw8vsOCF54M3f%2FPwgB3Vzgfvxl0Nab7CmbAtERPv4AZ98VbchFVyRh%2FQghIqyH7IqYTzfoUJsUwxwVku3SBYHZwgGYkFl9yqhg1OU3IsfDaLjTcSd282DQ3yXatsFLrkgxHI63Dz7HqSp7cyt5PMSFyWODHBoz3mvySQqVidqtPfuikX42m3yfPfp%2BCVdMsSZCRKPGYZ4kZigFIjl3QBt%2FCFzwiXISKSrUczA%2B1iqp7wg%2BJDnqb8F8yseTO33FK9jbqrnRJaHUHPDv1WRxUDp6ODi%2BvX7ud1rdKXeL1x7cxwrSmJWVsSvb0OXK8H1%2BX1G8tZNwO97iSTr%2Bh1t%2BgYPNf9tldbc%2FuX8nIz0adQn%2F5ADIvhypj7IiWEV6UEaCkhsPPYvkoIj5UVr6AEt7YaPv990931hK%2BlUMskmgfqfJAUwmtfCsLIkoLejvnvoGBryo4uI0oBOlJYrmOWCpN2wYsqbScR6nDz8WLSxFDHynMU2r5baWsw7mQ5N5jAuyQZt8rWZL69u7xo4BxaCfV56bhldE3n4mwiAC5Ixi3z%2Bq06pQh3vG8y%2Bkwu2p2KWovHyWVIR0xnHbpYLmoHA29gBmLHW6e2H2%2FZ0Rp761o4lpNcSgt25gCGZqPQykadCDCiFobWJVemhejKtADt9MneMOpdmVgBpt7yeAUtDK1MhmvBO6oFf7AWOqrWKi%2B4lBZ8a2sc2i7sqwXf2u6CtqhG1ELXd10Rkdu%2BK3oYUyOK6M%2BW6oZ35eF77VuZqcNi3zSKo0z%2Bn06nuiMxhqqvqsXR2rkTNAB9c86eM0Hr8%2FXZGwjERzcKLrYoz0cKxBC8ViAWp82PH6rLmx%2BYgI%2F%2FAA%3D%3D)

A MongoDB sharded cluster consists of the following components:

1. Shard
    * Each shard (single `mongod` instance or replica set) contains a subset of the sharded data
2. `mongos`
    * The `mongos` service routes queries from client applications to the sharded cluster
3. Config servers
    * Config servers store cluster-wide metadata and configuration settings
    * i.e. mapping between each chunk and the appropriate shard server
    * **Note**: In MongoDB 3.4+, config servers must be deployed as a replica set

**Note**: MongoDB shards data at the collection level, distributing the individual BSON documents across the cluster

# Shard Keys

To distribute the documents in a collection across the cluster, MongoDB uses a special immutable field (or fields) called the "shard key", which must exist in every document in the collection. You must choose the shard key prior to sharding the MongoDB collection.

## Choosing the Shard Key

* The shard key is an admin-defined immutable field (or fields) to use when sharding the collection
* The choice of shard key **cannot** be changed after the sharding process
* A sharded collection can have only **one** shard key
* The underlying collection must have an index that starts with the shard key
* The choice of shard key significantly affects the performance, scalability, and efficiency of the cluster

## Data Partitioning

Using the selected shard key, MongoDB partitions the sharded collection into "chunks", which consist of a contiguous range of shard key values (and associated documents) stored as a single unit within a given shard.

![](https://docs.mongodb.com/manual/_images/sharding-range-based.bakedsvg.svg)

If a single chunk grows too large, MongoDB will split this chunk into multiple smaller chunks. Furthermore, if a particular shard hosts too many chunks, MongoDB will migrate these chunks across the sharded cluster to "achieve an even balance of chunks across all shards in the cluster".

# Advantages of Sharding

* Distributed reads & writes
* Reduced per-machine storage costs
* High availability
  * Some read/write operations can still succeed in partially failed cluster
  * Starting from MongoDB 3.4, config servers must be deployed as replica sets
  * In production, shards should be deployed as replica sets

# Disadvantages of Sharding

* Increased infrastructure requirements
* Greater management complexity in sharded cluster
* Cluster performance & efficiency highly dependent on choice of shard key 
* Shard key **cannot** be changed after sharding process
* Sharded collection **cannot** be unsharded
* If client query does not include the shard key, `mongos` will perform expensive scatter/gather operations
* Maintaining unique indexes on fields _other_ than the shard key involves extra work
* Certain operations are [restricted](https://docs.mongodb.com/manual/core/sharded-cluster-requirements/#sharding-operational-restrictions) within a sharded MongoDB deployment

# Connecting to a Sharded Cluster

Since sharding is performed on a per-collection basis, a database can have a mixture of sharded and non-sharded collections.

The sharded collections are distributed across the shards in the cluster, while the non-sharded collections are stored on a single, primary shard.

To access _any_ collection stored on a sharded cluster, the client application must interact with the `mongos` service to perform read/write operations on the underlying data set.

![](https://docs.mongodb.com/manual/_images/sharded-cluster-mixed.bakedsvg.svg)

Blue = read/write operations on the sharded collection

Red  = read/write operations on the non-sharded collection

See also: [MongoDB - Sharding Strategies](https://github.com/qcrisw/tweet-crawler/wiki/MongoDB---Sharding-Strategies)