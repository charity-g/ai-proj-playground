# Calhacks 2025 – Query Challenge

A submission to AppLovin's query planner challenge at Cal Hacks 2025. 


# Goal
Optimize a database system to retrieve and process smarter and faster than a provided DuckDB baseline. Your objective isn’t only to be faster – it is to demonstrate how your design choices in storage layout, indexing, query planning lead to better performance. 

You’ll receive a ~20 GB dataset and a set of simple SQL-like queries.

Your solution should run in two phases:
- Prepare phase – You’re given the dataset. You may load, index, transform, or pre-aggregate it in any way to create your optimized data store or indexes. 
- Run phase – Once queries are provided, your solution must execute them and output correct results. No outbound network access should happen during this phase.
