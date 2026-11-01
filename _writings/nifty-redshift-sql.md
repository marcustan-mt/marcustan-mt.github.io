---
title: "Nifty Redshift SQL Techniques"
subtitle: "Lesser-known but useful Redshift SQL functions and techniques"
category: "Data & Analytics"
tags: [sql, redshift, aws, techniques]
order: 4
---

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> I’ve been using Redshift for a few years now and have always wished that there’s a place that consolidates a list of redshift functions that could be useful but are less known to most people.

</div>

#### <mark class="hl-yellow" markdown="span">**Nifty SQL Techniques**</mark>

**\[Querying Techniques:** **[Subqueries/WITH clauses](https://docs.aws.amazon.com/redshift/latest/dg/r_Subquery_examples.html)****\]** Subqueries help to break up larger chunks of code into smaller sections so that multiple small transformations of the dataset can be done before we arrive at the final dataset. While readability can be a problem, these are simple and efficient ways to conduct simple transformations that most data analysts use today!

**\[Querying Techniques:** **[listagg](https://docs.aws.amazon.com/redshift/latest/dg/r_LISTAGG.html)****()\]** For each group in a query, the LISTAGG aggregate function orders the rows for that group according to the ORDER BY expression, then concatenates the values into a single string.

```sql
LISTAGG( [DISTINCT] aggregate_expression [, 'delimiter' ] ) 
[ WITHIN GROUP (ORDER BY order_list) ]   
```

The opposite to listagg() is [split\_to\_array](https://docs.aws.amazon.com/redshift/latest/dg/split_to_array.html)().

**\[Querying Techniques:** **[row\_number](https://docs.aws.amazon.com/redshift/latest/dg/r_WF_ROW_NUMBER.html)****()\]** Assigns an ordinal number of the current row within a group of rows, counting from 1, based on the ORDER BY expression in the OVER clause. If the optional PARTITION BY clause is present, the ordinal numbers are reset for each group of rows. Rows with equal values for the ORDER BY expressions receive the different row numbers nondeterministically.

```sql
SELECT ROW_NUMBER() OVER(
  [ PARTITION BY expr_list ]
  [ ORDER BY order_list ]
) FROM ABC;
```

**\[Querying Techniques:** **[qualify](https://docs.aws.amazon.com/redshift/latest/dg/r_QUALIFY_clause.html)****(),** [**having**](https://docs.aws.amazon.com/redshift/latest/dg/r_HAVING_clause.html)**()\]** The main problem with window functions is that they cannot be applied easily on queries. Typically, users would need to create a separate table in order to apply a filter on a window function. Functions such as QUALIFY clause filters results of a previously computed window function according to user‑specified search conditions. You can use the clause to apply filtering conditions to the result of a window function without using a subquery.

```sql
SELECT *
FROM store_sales ss
QUALIFY last_value(ss_item)
OVER (PARTITION BY ss_sold_date ORDER BY ss_sold_time ASC
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) = ss_item;
```

**\[Data Querying:** **[Connect By](https://docs.aws.amazon.com/redshift/latest/dg/r_CONNECT_BY_clause.html)****\]** For data that has a tree-like structure. Using the CONNECT BY function could be very helpful for users to quickly pull in data that has a X-degrees away from a certain point of interest. (refer to documentation for examples!)

**\[Data Transformation:** **[grouping sets](https://docs.aws.amazon.com/redshift/latest/dg/r_GROUP_BY_aggregation-extensions.html)****\]** A grouping set is the set of a single GROUP BY clause, a set of 0 or more columns by which you can group a query's result set. GROUP BY GROUPING SETS is equivalent to running a UNION ALL query on one result set grouped by different columns. For example, GROUP BY GROUPING SETS((a), (b)) is equivalent to GROUP BY a UNION ALL GROUP BY b.

```
Copy
```

**\[Data Transformation:** [**rollup**](https://docs.aws.amazon.com/redshift/latest/dg/r_GROUP_BY_aggregation-extensions.html) **(partial rollup available)\]** ROLLUP groups data by the provided columns, returning extra subtotal rows representing the totals throughout all levels of grouping columns, in addition to the grouped rows. For example, you can use GROUP BY ROLLUP((a), (b)) to return a result set grouped first by a, then by b while assuming that b is a subsection of a. ROLLUP also returns a row with the whole result set without grouping columns.

```
Copy
```

**\[Data Transformation:** [**Cube**](https://docs.aws.amazon.com/redshift/latest/dg/r_GROUP_BY_aggregation-extensions.html) **(partial cube available)\]** Groups data by the provided columns, returning extra subtotal rows representing the totals throughout all levels of grouping columns, in addition to the grouped rows. CUBE returns the same rows as ROLLUP, while adding additional subtotal rows for every combination of grouping column not covered by ROLLUP.

```
Copy
```

**\[Data Transformation:** **[PIVOTS](https://docs.aws.amazon.com/redshift/latest/dg/r_FROM_clause-pivot-unpivot-examples.html)****\]** Pivots are essentially the transpose function that we use in excel. It’s an easy way to transpose information so that we get a different view of the dataset!

**\[Data Experimentation: mod(**[**checksum**](https://docs.aws.amazon.com/redshift/latest/dg/r_CHECKSUM.html)**))\]** When building pipelines/queries, you often want to ensure that whatever code changes that you are putting into your pipeline does not change the data by too much. To do this experimentation, I have seen people using the following function:

```sql
mod(checksum(customer_id)) = 1000
```

In the example above, the purpose of this is to ensure that you only take out all customers that are 1000th count in the dataset and allow comparison before/after your pipeline change. You can also consider using this method as a stratified sampling capability, when you know how many of the same customer that you want to extract.

**\[Data Experimentation:** [**SHOW**](https://docs.aws.amazon.com/redshift/latest/dg/r_SHOW_COLUMNS.html)**\]** When you’re dealing with large datasets, it can be tedious to count the number of columns. I’ve found this hacky way to be able to get the number of columns in a dataset!

```sql
with temp_col as (SHOW COLUMNS FROM TABLE dev.public.tb)
select count(*) from temp_col;
```

That’s all for now!

Thanks for reading,

Marcus 😊
