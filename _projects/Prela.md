---
layout: page
title: Prela
description: Relational Programming Lab @ UCLA
img: "assets/img/cs121/coverImg.png"
importance: 1
category: project
---

## A picture says a thousand words... how much for a query? 

I've been working with Professor Remy Wang on a Rust-embedded query language called Prela. Among a number of cool things about Prela, is that Prela doesn't have a query optimizer -- rather than being a declarative query language like SQL, Prela radically exposes composition of its query plan to the user -- a Prela query's AST is exactly the corresponding query plan!

But Prela 

But all this control only goes up to after the moment the data is fully loaded into memory in its entirely -- which is a little bit inefficient. What I've been working on is therefore to actually squeeze out from (or sneak into) a little bit more information from a Prela query in a way that also lets us be efficient at loading time (per query). 

I argue that a query tells us a lot about what data it needs, and it's more than just "this table, and that one,..". For example, consider the example of the following Prela query

movie.with(company.select(country).eq(“US”)).select(title)

we can first load the Company table, filter rows by their country, and use the set of surviving primary keys to filter the rows in the Movie table by their company foreign key. 


This whole insight is what I've been working on capturing, and in a way that not only works as just an optimization but in a way that the user can guide them. For example, it's not always obvious what to reduce with respect to -- if there's very few US companies but very many movies, then we won't need to load very many columns at all. On the otehr hand, if the company table is huge and many US companies but for some reason our movie universe is actually quite small then maybe it makes sense to only load in the companies which are referenced n the movies and so on. 

The goal is to get this to be expressed directly with Prela's original syntax in a way that, just like an AST defines its execution plan, we want the same sort of fully specified scheme of how when to load, and how to transfer. This is what I achieved in terms of conceptualising as:

- how do you transfer information -- this will be as key sets/ bloom fliters that tells us what we picked up 

- how does each syntax? for example, a select clause can either transfer from right or left (indeed)

- interestingly, a with Clause doesn't actually need to load -- that's interesting because now you're not sure whetehr to apply in load time or execution time, and suddenly you see that a query loading and execution plan can diverge and there's trade-offs, abut suddenly there exists a really interesting space of what an optimal Load + Execute time can be. 

- I therefore created and endowed with tehse finer controls and then tols claude to go nice and wild on it and try to optimize. And it found better ways!

- so the takeaway is 1. how cool syntax is and how u bake tehse ideas into the language 
- interaction with LLMs declarative paradigm 