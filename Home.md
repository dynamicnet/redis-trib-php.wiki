# Welcome to redis-trib.php

Some examples

## Remove an active master node from a cluster

Says we want to remove the node _6ed27fb48f82a02da25f6ebc6bc2c340184ef3e3_ from the cluster _127.0.0.1:6381_

First we need to rebalance the cluster in order to dispatch the slots allocated to _6ed27fb48f82a02da25f6ebc6bc2c340184ef3e3_ , because a node containing data can't be removed from a cluster

Rebalance the cluster, forcing the weight of node _6ed27fb48f82a02da25f6ebc6bc2c340184ef3e3_ to 0

`~# ./redis-trib.php rebalance --weight 6ed27fb48f82a02da25f=0 127.0.0.1:6381`

Remove the node form the cluster

`~# ./redis-trib.php del-node 127.0.0.1:6381 6ed27fb48f82a02da25f6ebc6bc2c340184ef3e3`
