MongoDB supports two sharding strategies for distributing data across a sharded cluster: **hashed sharding** and **ranged sharding**.

Roughly speaking, MongoDB can either make direct use of the shard key values (ranged sharding) _or_ it can first hash the shard key values (hashed sharding). 

# Hashed Sharding

[Hashed Sharding - Official Docs](https://docs.mongodb.com/manual/core/hashed-sharding/)

In hashed sharding, MongoDB computes the _hash_ of each shard key's value and maps this hashed value to the appropriate chunk.

![](https://docs.mongodb.com/manual/_images/sharding-hash-based.bakedsvg.svg)

## Use hashed sharding if...

* Shard key can take on a _large_ number of distinct values
* Shard key values change _monotonically_ over time (i.e. ObjectId, timestamp, etc.)

## Advantages

* More even data distribution across sharded cluster
* Write operations are distributed across the cluster

## Disadvantages

* Range-based queries (on the shard key) are more likely to trigger cluster-wide broadcast operations

# Ranged Sharding

[Ranged Sharding - Official Docs](https://docs.mongodb.com/manual/core/ranged-sharding/)

In ranged sharding, MongoDB splits the underlying data into continuous ranges based on the _raw_ shard key value. Each of these individual ranges is considered an independent chunk in the sharded cluster.

**Note**: Ranged sharding is the default sharding strategy used by MongoDB

![](https://docs.mongodb.com/manual/_images/sharding-range-based.bakedsvg.svg)

## Use ranged sharding if...

* Shard key can take on a _large_ number of distinct values
* Shard key values change _non-monotonically_ over time
* Each shard key value only repeats a small number of times (low shard key frequency)

## Advantages

* Range-based queries (on the shard key) are more likely to make use of efficient targeted operations

## Disadvantages

* Poor choice of shard key may result in uneven distribution of sharded data
