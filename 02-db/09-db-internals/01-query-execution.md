# Query Execution

- when we send the query to DB as a `String`, the db must execute a pipeline of operations to process it:
  - tokenization
  - syntax validity
  - parse tree
  - semantic checks
  - initial plan
  - query optimizer

- the units a DB understans are **tokens**, so it must tokenize the query string first

- tokens can be:
  - keywords: `SELECT`
  - operators: `>=`
  - constants: `16`, `'value'`
  - symbols: `.`
  - identifiers: anything else

- if the enging found a non-closed quote, or a missing required keyword. it signals a syntax error

- if no errors, found, we can build a `parse tree`

- then, we need to verify the semantics ? table/column names, functions exist, check data types, ambiguous columns, ...
  - it uses the `db catalog` (db meta-data)

- when we reach this point, we know that the query is valid (syntax & semantics). now we can start making an initial plan to execute the query

- the initial plan is sent to the **optimizer**, to see what are the possible executions, and which one is better
  - any index info. is looked up at the catalog

- the output of the query optimizer is the final execution plan, which is sent to the **execution enging**

![query execution](./query-execution.png)

## Readings

- postgresql common catalog tables
