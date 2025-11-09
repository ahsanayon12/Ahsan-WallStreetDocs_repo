# Shard `sanfrancisco.company_name` by _id (hashed) — step-by-step

# 0) Pre-reqs
# - You have two replica sets: replicaset_1 and replicaset_2.
# - A mongos router is running (or you start one) and you connect to it with the mongo shell.
# - Each replica set has proper keyFile/auth enabled as needed.

# 1) Add shards to the cluster (from mongos):
sh.addShard("replicaset_1/host1a:27017,host1b:27017,host1c:27017")
sh.addShard("replicaset_2/host2a:27017,host2b:27017,host2c:27017")

# 2) Enable sharding for the database
sh.enableSharding("sanfrancisco")

# 3) Ensure index that matches the shard key exists (for _id it's implicit)
#    For hashed sharding:
db.getSiblingDB("sanfrancisco").company_name.createIndex({ _id: "hashed" })

# 4) Shard the collection
sh.shardCollection("sanfrancisco.company_name", { _id: "hashed" })

# 5) (Optional) Pre-split and balance (Mongo will auto-chunk existing data)
#    You can monitor chunk distribution:
sh.status()

# 6) Verify placement and balancing
use sanfrancisco
db.company_name.getShardDistribution()

# Notes:
# - Hashed _id provides even distribution with minimal app changes.
# - If you need range-based queries, choose a monotonic/range key and consider a compound key with cardinality.
# - For existing jumbo documents/large chunks, consider manual splits/moves.
