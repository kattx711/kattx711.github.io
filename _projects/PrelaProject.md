---
layout: page
title: Prela
description: Relational Programming Lab @ UCLA
img: "assets/img/Prela/coverImagePrela.JPG"
importance: 1
category: project
---


## A picture says a thousand words... how many's a query?

I've been working with [Professor Remy Wang](https://remy.wang/) on a Rust-embedded query language called [Prela](https://prela-lang.org/). Among the many cool things[^1] about Prela is that it doesn't have a query optimizer. Unlike traditionally declarative query languages like SQL, Prela radically exposes control to its user, including the composition of its query execution plan — a Prela query's AST is its query plan!

But until now, Prela's been loading all the tables in a dataset in their entirety into memory, which is inefficient in the context of an individual query. In fact, I argue that a query tells us quite a bit about what data it needs — certainly a lot more than just “load all the tables I reference”. For instance, consider the following Prela query:

```rust
movie.with(company.select(country).eq("US")).select(title);
```

We can first load the Company table, filter rows by their *country*, and use the set of surviving primary keys to filter the rows in the Movie table by their *company* foreign key. We still have to do the same amount of work at load time because we still have to read all the records but we save a lot of future costs because we'll be lugging around a potentially much smaller amount of data in memory. All our join intermediates and other in-memory manipulations will then be performed on much smaller relations, which can save us a lot of execution time!

This insight is called predicate transfer, and I've been trying to get Prela to use it. So now that we've established that a query carries a lot of information, I can say more about how I (with the help of Professor Wang) have been trying to extract and encode it within Prela's own semantics. 

This effort has led to a solution I personally find very elegant -- Prela's syntax now carries a double meaning: a single Prela query specifies both its in-memory execution plan and the full set of instructions for efficiently loading the data it needs. Moreover, this aligns with Prela's philosophy of exposing user control: now users are composing an execution plans and a “loading plans” just by the way they write their query. This can be really powerful because users (which could also be agents!) might know more about the specifics of the dataset and the selectivity of the query than a query optimizer relying on internally collected statistics. It's not always obvious which loading order could be most efficient.[^2]

The mechanics of implementing this double meaning involves essentially creating a second interpreter for Prela's syntax where each piece of syntax is now interpreted as an instuction for how to load its children and pass around information about surviving keys using Bloom filters/bitsets. More explanations and code can be found at my [branch](https://github.com/remysucre/prela/blob/storage_engine/rust/examples/LoaderREADME.md).

What we gain from this, though, is some interesting implications for the space of query plans for load + execution, along with the question of how these two stages get separated, or blurred!

An example of (slightly simplified) Prela's syntax in action is:
```rust
let output = db.movie.with(company.select_right(country.eq("US"))).select_left(title).load().drive()
```

Here, `.load()` and `.drive()` signal that we want to load and then execute the query to return the relation. And this is already nice: we have a self-contained query that takes care of both efficient I/O and execution, with control over the loading order using the `select_right` vs `select_left` syntax which specifies which side of the AST to load/traverse first.

We could do a lot better still — the restrictions and predicates, `.with()` and `.eq()`, are currently being applied twice: once at load time and again (redundantly[^3]) in memory. This is where we see some stepping on toes between loading and execution responsibilities. I thus went on to support a mutable design in which the column interfaces (like the `company`, `country`, `title` objects in the query above) become materialised into in-memory relations which store in the loaded data into memory. This allows us to literally separate the loading and execution plans:

```rust
db.movie.with(company.select(country.eq("US"))).select(title).load();
mem_db = db.to_memory(); // the step of converting the interfaces into materialized relations
let output = mem_db.movie.select(title).drive()
```
Where in this case, we just moved all the predicate checks to load time. But the possibilities become more nuanced when considering more expensive predicate checks like regular expressions on strings which may not be very selective. Decoding and applying the predicate onto all those strings in the table would be a lot longer than if we'd applied the predicate in memory after filtering with more selective, cheaper predicates/ predicate transfer.

With this much flexibility, this really expands what our space of query plans can look like! To get a sense for this, I prompted Claude to explore the Join Order Benchmark (JOB) dataset and see whether it could come up with more efficient plans for 51 "idiomatic" JOB queries. The table shows some comparison results between the idiomatic queries, the claude-optimised ones, and the nominal approach of just loading the full dataset and running the query,

#### Comparisons for median query execution and loading times over 51 JOB queries

| Comparison | Load | Exec | Cold end-to-end (load + exec) |
| --- | ---: | ---: | ---: |
| Idiomatic vs nominal | 2.5× | 10× | 2.6× |
| Claude-optimised vs idiomatic | 1.85× | 3.6× | 1.9× |
| Claude-optimised vs nominal | 3.75× | 26× | 3.9× |
{: .table .table-sm .table-hover}

which gives quite promising improvements, especially in terms of the in-memory execution time as expected!


I'm still continuing to work on this project as I am exploring some further optimisations to this approach and also trying to make Prela work with a very flexible in-memory schema abstractions for a dataset, even when the underlying data can be scattered across many files.

Overall, I think this work has been really cool to traverse these layers of a database system through this idea of directly connecting these high-level semantics and programmer-facing designs to Prela's low-level interaction with physical memory. 


[^1]: Some of my favourites are those that follow from Prela's foundation in Tarski's relation algebra rather than relational algebra. Because every relation is actually just a pair of columns, you can “jump” from one table to another as long as they have this FK–PK match. A cool thing that follows from this is that you can technically `group_by` attributes that aren't in your table... trippy!

[^2]: Although it's reasonable to proceed with the plan suggested above, it could also be the case that our universe of movies is actually quite small and references only a handful of production companies, while the Company table could contain the entire dataset of registered companies in the US. Starting with loading and filtering Company would then leave us with a lot more work, trying to lug around that huge relation in memory. The possibilities become even more numerous when we consider the interactions between restrictions from loading more than two files and propagating those restrictions between them. There are cases where joining two tables could produce a very large intermediate, but after joining with a third table, we'd find that the end output is actually much smaller — and so, if we'd had a bit of foresight, we wouldn't have had to do all that work joining those big relations in memory.

[^3]: This would be redundant in the case when we're passing around exact bitsets of surviving keys, rather than the false-positive-prone Bloom filters. For now, we take advantage of exact bitsets.

