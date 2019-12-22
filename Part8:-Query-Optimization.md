### What's the `cost-based query optimization`? 
A query optimization approach that chooses between _query alteratives_ based on the estimated lowest costs. 

Since the query is declarative, doesn't specific execution plan, time for query optimization adds to total execution time. 

**Predominant Cost**: I/O cost. Disk access(The number of pages transfer from disk)

#### Goal
Find the suitable execution plan (idealy best; in practice, avoid the worest)

#### Steps
1. Get logically equivalent expressions by equivalence rules
2. Get alterative query plans.

### Join order, join and index decision
1. Choice smaller table as outer: `nest loop`, `block-nest loop`, `index-nested-loop join`
2. Index on join: `index-nested-loop join`
3. Index on Selection/Filter: `index scan`(e.g. sal <1000)

#### DB statistics
statistics are used to calculated I/O cost and reduction factor, to determine join and index decision

***
## Optimization Heuristics (Basic rules for SQL query)
1. Perform selection (select the rows of table) early 
2. Perform projection (selecting the columns of table) early 
3. Perform the most restrictive selection and join operations before other operations (including `order by`, `limit` ...)
4. Index on join/selection
5. Do sort before join
6. Access path: table scan, index scan + filter, Index only scan (covering index)
7. Hints on appropriate replacement strategy provided by the query optimization