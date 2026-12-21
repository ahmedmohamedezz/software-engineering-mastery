# Query Optimization

## Cost Model and Statistics

- the DB uses a **cost model** to determine which plan is the best in **cost based optimization**

- for example, assume that:
  - table scan costs `X/page`
  - index scan costs `Y/page`
  - the same for sort, hash join, and so on

- so, the missing part is to know approx. how many pages/records/unique values are in the table (or a certain column). and this when **db statisics** comes in

- every db store stat./meta-data about the data as part of the **DB Catalog**

- with the help of cost model & statistics, the DB makes **cardinality estimation** to determine which plan to use

> if the statistics aren't accurate, the optimizer may choose a plan that is not the best

![query lifecycle](./query-lifecycle.png)

## Questions

- when does a full-table scan is better than an index scan?
  - when the query retrieves most the table rows, and the index isn't clustered
  - using the index will access all of the pages in random order, which may cause reading the same page multiple times, can cause many cache misses
