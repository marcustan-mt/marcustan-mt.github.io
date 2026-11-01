---
title: "Efficient Querying - Distribution Keys, Sort Keys, Explain and Analyze Queries"
subtitle: "Redshift optimization techniques for BI engineers managing billions of rows"
category: "Data & Analytics"
tags: [sql, redshift, aws, performance, optimization]
order: 3
---

<div class="callout" markdown="1">

<span class="callout-icon">💡</span> Summary: Redshift presents many functionalities that render it useful for users. Functions such as Distribution Keys, Sort Keys make optimizing queries extremely easy. Nevertheless, Redshift still have room for improvement, for example, there could be clearer insights into performance for better optimization and smoother workflows.

</div>

#### <mark class="hl-green" markdown="span">Data is currency, but is it really the more the merrier?</mark>

In today's digital world, data is like the new cool currency. But you know what? More isn't always merrier. Sure, having lots of data sounds great, but it's like having a room full of stuff—you spend ages finding what you need! The more data you have, the more storage space it takes up, and the tougher it gets to find that needle in the haystack when you're hunting for specifics. So, while data's awesome, having a ton of it means you've got to be clever about how you handle and use it.

#### <mark class="hl-orange" markdown="span">AWS - Redshift</mark>

As a BI engineer navigating the intricate world of data, Redshift has been the de-facto data warehousing tool that my company uses (given that we’re part of Amazon). In this time, I've come to realize the immense importance of optimizing queries, particularly when you're swimming in a sea of billions of rows of data. Efficient querying isn't just about finding what you need; it's about finding it fast. It's become a crucial part of my role to fine-tune these queries, ensuring they sift through vast datasets swiftly, extracting the necessary insights without making us wait around forever.

Note: This article discusses structured dataset. If you are looking for unstructured data query, feel free to refer to Amazon’s official [documentation ](https://docs.aws.amazon.com/redshift/latest/dg/super-overview.html)!

#### <mark class="hl-blue" markdown="span">Optimization of Redshift Queries</mark>

Optimizing queries is like finding the perfect balance in a dance; it's about knowing when to step forward, backward, or spin gracefully. In my journey, I've discovered some nifty tricks that not only fine-tune query storage but also ensure peak performance. But before we look at them, here are [some reasons](https://docs.aws.amazon.com/redshift/latest/dg/queries-troubleshooting.html) why your queries are not running fast enough!

*When* [*creating tables*](https://docs.aws.amazon.com/redshift/latest/dg/r_CREATE_TABLE_NEW.html) *on Redshift…*

1. **Distribution and Sorting:** These are extremely important skills to optimize your queries. When creating temporary tables, Distribution and Sort Keys ensure that your data is split correctly across different nodes in the cluster and arranged in the appropriate manner. Ensuring that keys are correctly distributed ensures that your JOINs are conducted in the most efficient manner. Besides choosing the best key to sort/distribute, one could also [read more](https://docs.aws.amazon.com/redshift/latest/dg/c_designing-tables-best-practices.html) about compression encodings, correct data type, auto redistribution of data etc.!
2. **Views vs Tables:** Knowing when to create a [view ](https://aws.amazon.com/blogs/aws/materialize-your-amazon-redshift-views-to-speed-up-query-execution/#:~:text=A%20materialized%20view%20is%20like,just%20like%20regular%20table%20data.)vs a table could be extremely useful in ensuring queries run efficiently on Redshift. A materialized view is like a cache for your view. Instead of building and computing the data set at run-time, the materialized view pre-computes, stores and optimizes data access at the time you create it. Data are ready and available to your queries just like regular table data. Some additional documentation on materialized views are available [here](https://aws.amazon.com/what-is/materialized-view/).
3. **Vacuuming Tables:** To ensure top performance in the Redshift cluster, redshift can also automatically sort data in the background to maintain table data in the order of its sort key. Typically the administrator should run Vacuum functions during time periods when you expect minimal activity on the cluster, so that this would not impact query performance during working hours. <u markdown="span">Fun activity:</u> One can also look at how much benefit it’ll take to vacuum their tables using this simple command (read more [here](https://docs.aws.amazon.com/redshift/latest/dg/t_Reclaiming_storage_space202.html)):

```sql
select "table", unsorted,vacuum_sort_benefit from svv_table_info order by 1;
```

{: start="4"}
1. **Datashare**: If you are working with other teams and need to read their tables, it’s not necessary to create a new table on your cluster and load them in anymore! You can simply rely on datashare capabilities in Redshift to read the data! Read more [here](https://docs.aws.amazon.com/redshift/latest/dg/datashare-overview.html).

*When extracting data from Redshift… (read more:* [*what are the steps that redshift takes in executing a query?*](https://docs.aws.amazon.com/redshift/latest/dg/c-query-planning.html)*)*

1. **Conducting JOINs:** Typically, the most expensive part of a query involves the JOINs (for example, left join/ right join/ inner joins. If you are familiar with excel, think of JOINs as the vlookups or index-match functions. <u markdown="span">Pro Tip</u>: If you are able to create a primary key and conduct JOINs on one primary key instead of 2 attributes, that would speed up the query! For example, if you are intending to join 2 large tables with customer ID and month, it would be best to create a primary key of the table that concatenates both columns together before joining it with the other table.
2. **Explain Queries:** The key to analyzing whether your query is optimized is by using [EXPLAIN ](https://docs.aws.amazon.com/redshift/latest/dg/r_EXPLAIN.html)statements to validate that the JOINs you are conducting is efficient. You will notice that EXPLAIN operators will help you figure out how expensive your joins are, and whether you should optimizing that part of the query! Read here on typical [inefficient queries root causes!](https://docs.aws.amazon.com/redshift/latest/dg/query-performance-improvement-opportunities.html)
   1. If you are a database administrator, you can also rely on Amazon’s [pre-defined SQL queries](https://docs.aws.amazon.com/redshift/latest/dg/diagnostic-queries-for-query-tuning.html) that will help you enhance the performance of your cluster!

**Note: It’s not always about optimizing queries!** As much as you’d want to optimize query, you might also want to consider the storage component it takes in order to optimize the query. For example, if you are working with large datasets and need to create a copy of the dataset to set the right keys, you might want to reconsider that just so that you can conduct the joins more efficiently!

**Side Note: Workload Management** If you are are data engineer, you might also want to consider setting up [Workload Management Functions](https://docs.aws.amazon.com/redshift/latest/dg/automatic-wlm.html). These built-in tools orchestrates how much runtime and memory your query consumes, and kill queries that take up unnecessary amount of space/time.

#### <mark class="hl-gray" markdown="span">BigQuery vs Redshift </mark>

* * *

I have also often read about many articles regarding BigQuery vs Redshift. While I’ve not used BigQuery, I’ve read articles and summarize the differences below:

- **Performance Optimization; Distribution and Sort Keys:** BigQuery is not located on Virtual Machines (VMs or otherwise nodes), but rather on highly performant storage system known as Colossus. This ensures that BigQuery does not need any distribution/sort keys.
- **Serverless vs Managed Service:** BigQuery is fully serverless, while Redshift requires more management in terms of provisioning and scaling, providing more control but needing more administration.

#### <mark class="hl-brown" markdown="span">My Wishlist for Redshift</mark>

**\[1\]** Redshift, while powerful, isn't immune to challenges. One common frustration is the lack of visibility into query performance. As a user, I often find myself wondering why a particular query is running sluggishly. Is it due to heavy cluster usage by other users, or is it a result of inefficiencies within my query itself? It would be immensely beneficial to have access to a generated table or diagnostic tool that provides insights into cluster activity, query efficiency, and possible bottlenecks. This feature could significantly aid in identifying the root causes behind slow-running queries, enabling users to optimize their workflows and enhance overall cluster performance.

**\[2\]** Another on my wish list is to combine the capabilities of leader nodes vs worker nodes. Because of how Redshift is fundamentally built on nodes, this also means that the functions differs between leaders vs worker nodes. An illustration of how this breakdown of nodes becomes a problem is in 2 separate ways: (1) leader nodes will contain data such as the DDL, that will be unavailable to worker nodes, and (2) leader nodes have certain SQL function that is unavailable to them. Examples include listagg/window functions that are not available on them. It will be amazing to have this associated with Redshift leader nodes.

Thanks for reading,

😊 Marcus
