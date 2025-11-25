---
title: boring-semantic-layer-v2
content_type: blog
source_url: https://juhache.substack.com/p/boring-semantic-layer-v2
indexed_at: '2025-11-25T13:35:00.528018'
content_hash: c5a317722d7778f6
has_narrative: true
---

[![Ju Data Engineering Newsletter](https://substackcdn.com/image/fetch/$s_!Ev6t!,w_80,h_80,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F62cc8e88-2a37-4b92-8ff9-dae996ed985d_1280x1280.png)](https://juhache.substack.com/)

# [Ju Data Engineering Newsletter](https://juhache.substack.com/)

SubscribeSign in

![User's avatar](https://substackcdn.com/image/fetch/$s_!R18A!,w_64,h_64,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbcd13909-dd93-49c5-97e0-9890b91d2d81_1380x1380.png)

Discover more from Ju Data Engineering Newsletter

Each week, I explore and write about the latest tools and best practices for building data platforms.

Over 6,000 subscribers

Subscribe

By subscribing, I agree to Substack's [Terms of Use](https://substack.com/tos), and acknowledge its [Information Collection Notice](https://substack.com/ccpa#personal-data-collected) and [Privacy Policy](https://substack.com/privacy).

Already have an account? Sign in

# Boring Semantic Layer v2

### Ju Data Engineering Weekly - Ep 90

[![Julien Hurault's avatar](https://substackcdn.com/image/fetch/$s_!R18A!,w_36,h_36,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbcd13909-dd93-49c5-97e0-9890b91d2d81_1380x1380.png)](https://substack.com/@juhache)

[![Hussain Sultan's avatar](https://substackcdn.com/image/fetch/$s_!4mtG!,w_36,h_36,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fbucketeer-e05bbc84-baa3-437e-9518-adb32be77984.s3.amazonaws.com%2Fpublic%2Fimages%2F27728441-eee7-495b-a101-d8ca4f895503_512x512.jpeg)](https://substack.com/@hussainsultan)

[Julien Hurault](https://substack.com/@juhache)

and

[Hussain Sultan](https://substack.com/@hussainsultan)

Nov 05, 2025

15

3

Share

> Bonjour!
>
> I'm Julien, freelance data engineer based in Geneva 🇨🇭.
>
> Every week, I research and share ideas about the data engineering craft.
>
> Not subscribed yet?
>
> `👨🏽‍💻 echo {YOUR_INBOX} >>`
>
> Subscribe

Three months ago, we launched with

[Hussain Sultan](https://open.substack.com/users/14512158-hussain-sultan?utm_source=mentions)

( [xorq](https://www.xorq.dev/)) the **[Boring Semantic Layer (BSL)](https://github.com/boringdata/boring-semantic-layer)**.

Since then, we’ve been lucky to gather tons of feedback from early adopters.

We’re excited to announce the launch of **BSL v2**!

This new version unlocks a set of powerful possibilities, and in this post, we’ll walk you through:

1. What v1 looked like

2. What we learned from its limitations

3. How v2 changes the game


[![](https://substackcdn.com/image/fetch/$s_!5oQ0!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fce260b1c-eabf-4c9e-a7ff-93d1d08eab5c_2132x898.png)](https://substackcdn.com/image/fetch/$s_!5oQ0!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fce260b1c-eabf-4c9e-a7ff-93d1d08eab5c_2132x898.png) [Link](https://boringdata.github.io/boring-semantic-layer/) to our new doc

## 1 - **BSL v1**

The first version of BSL kept things extremely straightforward:

One SemanticModel that takes as input:

- 1 Ibis table

- measures, dimensions, and join definitions (defined as lambda functions)


Example:

[![](https://substackcdn.com/image/fetch/$s_!I2h9!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8fa50094-7187-43bd-9261-9d068a933232_2208x892.png)](https://substackcdn.com/image/fetch/$s_!I2h9!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8fa50094-7187-43bd-9261-9d068a933232_2208x892.png)

Querying was just as simple as selecting dimensions and measures:

[![](https://substackcdn.com/image/fetch/$s_!pL3S!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fdd83387f-fd6b-4347-aa3c-6d0deb2211d5_2080x620.png)](https://substackcdn.com/image/fetch/$s_!pL3S!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fdd83387f-fd6b-4347-aa3c-6d0deb2211d5_2080x620.png)

In that case, the output = a DataFrame with flight counts per origin.

We then extended around this concept with:

- **YAML support** → define semantics in declarative files

- **Chart** → query results as charts, not just DataFrames

- **MCP integration** → expose the `query()` method directly to LLMs


## 2- Limitations

As clean as v1 was, we hit a few walls quickly:

#### Complex aggregation

Things like _percent of total_, _rankings_, or _rolling windows_ often require two steps:

1. Aggregate

2. Post-process


Our simple `query()`interface wasn’t expressive enough for these.

We considered adding a post\_agg attribute, but that approach didn’t feel elegant or scalable.

#### Filters

In v1, filters were limited to dimensions:

[![](https://substackcdn.com/image/fetch/$s_!q9Ut!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F97f7797c-42b7-4f56-b2f6-c71ecd7d7fdd_2080x892.png)](https://substackcdn.com/image/fetch/$s_!q9Ut!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F97f7797c-42b7-4f56-b2f6-c71ecd7d7fdd_2080x892.png)

But users wanted more flexibility:

- Filters _before and after_ aggregation

- Filters on dimensions, measures, or even raw table columns


#### Composability

In v1, the SemanticModel was the end of the road: once defined, you could only query it.

But in practice, teams want to _compose_ models:

- Marketing defines a Users semantic model

- Support defines a SupportCases semantic model

- Together, they want a metric: **support cases per customer category**


With v1, this meant rebuilding from raw tables again.

Not ideal.

## **Enter BSL v2**

For BSL v2, we have decided to change its core and bring it to the next stage.

We’ve almost completely rewritten it, introducing a much deeper integration with Ibis.

To understand what changed in v2, it helps to take a step back and look at how Ibis itself works.

## How Ibis works

At its core, Ibis doesn’t execute queries directly.

Instead, it builds an expression graph:

- Every table, column, dimension, or measure you define is a **node** in the graph.

- Each operation (like group\_by, count, or filter) creates a new edge.


Let’s take the following ibis query:

[![](https://substackcdn.com/image/fetch/$s_!ZOGW!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F69c5eedc-9b5e-4f14-9d47-01a54d642b91_2464x1072.png)](https://substackcdn.com/image/fetch/$s_!ZOGW!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F69c5eedc-9b5e-4f14-9d47-01a54d642b91_2464x1072.png)

When the user defines agg\_expr, no SQL is executed yet — Ibis creates the following expression graph:

[![](https://substackcdn.com/image/fetch/$s_!e3pJ!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc595afd2-f1a6-4679-bfeb-5d4806d94100_1128x1280.png)](https://substackcdn.com/image/fetch/$s_!e3pJ!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc595afd2-f1a6-4679-bfeb-5d4806d94100_1128x1280.png)

Only when you call .`compile()` or `.execute()` does Ibis translate the graph into the native SQL of your backend (DuckDB, BigQuery, Postgres, Snowflake, …):

[![](https://substackcdn.com/image/fetch/$s_!N1Sn!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F707d88c4-3639-4081-8a2d-e9e49ce07321_2080x352.png)](https://substackcdn.com/image/fetch/$s_!N1Sn!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F707d88c4-3639-4081-8a2d-e9e49ce07321_2080x352.png)

[![](https://substackcdn.com/image/fetch/$s_!vLRA!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd2608a7b-8df6-4e5e-8f4b-248cec2afe3e_476x754.png)](https://substackcdn.com/image/fetch/$s_!vLRA!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd2608a7b-8df6-4e5e-8f4b-248cec2afe3e_476x754.png)

In BSL v1, the semantic layer was essentially a query endpoint that sat on top of the Ibis graph without integrating into it.

[![](https://substackcdn.com/image/fetch/$s_!Y8P6!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F889d4787-3625-4548-bb5a-b11c4cdcca68_718x1014.png)](https://substackcdn.com/image/fetch/$s_!Y8P6!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F889d4787-3625-4548-bb5a-b11c4cdcca68_718x1014.png)

This means that dimensions and measures were not part of the expression graph itself, which limited composability and the ability to perform more complex transformations.

## BSL is now part of the Ibis graph

With BSL v2, semantic models are now first-class nodes within the Ibis expression graph.

A semantic model is no longer just a query endpoint — it is a dedicated node in the graph that carries both dimension and measure metadata.

[![](https://substackcdn.com/image/fetch/$s_!ciFj!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F73ef6f67-17b7-4139-ac41-6d35f2afdb6e_514x710.png)](https://substackcdn.com/image/fetch/$s_!ciFj!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F73ef6f67-17b7-4139-ac41-6d35f2afdb6e_514x710.png)

Concretely, this means we have introduced a new kind of Ibis table: **semantic tables**.

These are regular Ibis tables to which you can attach semantic information, such as definitions for dimensions and measures:

[![](https://substackcdn.com/image/fetch/$s_!xRWX!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4b29f244-ef8a-4a06-bea4-19b7c48a354a_2604x1432.png)](https://substackcdn.com/image/fetch/$s_!xRWX!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4b29f244-ef8a-4a06-bea4-19b7c48a354a_2604x1432.png)

This table behaves like a regular Ibis table, but it also provides access to semantic metadata.

- Want to select a **dimension**? → performs an ibis .group\_by()

- Want to select a **measure**? → performs an ibis .aggregate()


Querying your semantic model now feels like a regular Ibis query, but with a semantic layer:

[![](https://substackcdn.com/image/fetch/$s_!9rdI!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcea74057-671f-488c-9f91-94dae8601f6d_2080x620.png)](https://substackcdn.com/image/fetch/$s_!9rdI!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcea74057-671f-488c-9f91-94dae8601f6d_2080x620.png)

This makes queries highly flexible; users can also apply ad-hoc transformations directly on the semantic table:

[![](https://substackcdn.com/image/fetch/$s_!IcLt!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F511328a8-2a7a-4519-80b9-d643e808b1b6_3336x892.png)](https://substackcdn.com/image/fetch/$s_!IcLt!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F511328a8-2a7a-4519-80b9-d643e808b1b6_3336x892.png)

Additionally, this enables the use Ibis’s [mutate()](https://ibis-project.org/reference/expression-tables.html#ibis.expr.types.relations.Table.mutate) method, which allows post-aggregation and unlocks the following use cases:

**Percentage of total:**

[![](https://substackcdn.com/image/fetch/$s_!_0sj!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fdcab80d8-57ce-450d-b315-ce0c6a702b6d_3336x800.png)](https://substackcdn.com/image/fetch/$s_!_0sj!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fdcab80d8-57ce-450d-b315-ce0c6a702b6d_3336x800.png)

**Rolling averages**

[![](https://substackcdn.com/image/fetch/$s_!AoCa!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F440458fe-4d92-4812-88f5-e3118a77e626_3336x1160.png)](https://substackcdn.com/image/fetch/$s_!AoCa!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F440458fe-4d92-4812-88f5-e3118a77e626_3336x1160.png)

# Composability

With v2, semantic tables are first-class nodes in the Ibis graph.

This means you can treat the output of one semantic table as the input to another, just like any other Ibis expression.

For example, imagine:

- The marketing team defines a “User” semantic table.


[![](https://substackcdn.com/image/fetch/$s_!dzZi!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8b65a7f8-eba5-42f4-bcaa-46f4dcaf5ac4_3336x1432.png)](https://substackcdn.com/image/fetch/$s_!dzZi!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8b65a7f8-eba5-42f4-bcaa-46f4dcaf5ac4_3336x1432.png)

- The support team defines a “SupportCases” semantic table.


[![](https://substackcdn.com/image/fetch/$s_!bLNh!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fef323116-7a1e-49a2-9ae2-33657507fc77_3336x1432.png)](https://substackcdn.com/image/fetch/$s_!bLNh!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fef323116-7a1e-49a2-9ae2-33657507fc77_3336x1432.png)

Together, they want a metric like support cases per customer segment, so they create a new semantic model built on top of these two existing models:

[![](https://substackcdn.com/image/fetch/$s_!vzdx!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F58257ae6-2c23-45de-a106-2077b013cbb4_901x316.png)](https://substackcdn.com/image/fetch/$s_!vzdx!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F58257ae6-2c23-45de-a106-2077b013cbb4_901x316.png)

The user (or LLM) can then simply query the measure avg\_case\_value and aggregate it along any available dimension from any model.

All without worrying about where the underlying information comes from:

[![](https://substackcdn.com/image/fetch/$s_!V4OP!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd71e4ff4-415e-4cf6-8969-a57368205d52_3136x1432.png)](https://substackcdn.com/image/fetch/$s_!V4OP!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd71e4ff4-415e-4cf6-8969-a57368205d52_3136x1432.png)

[![](https://substackcdn.com/image/fetch/$s_!33oR!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc72e15dc-1a48-45e5-858d-f30c865614fd_1102x230.png)](https://substackcdn.com/image/fetch/$s_!33oR!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc72e15dc-1a48-45e5-858d-f30c865614fd_1102x230.png)

# BSL v1→v2

Of course, all BSL v1 features remain fully compatible with v2:

- **YAML-based semantic definitions** — you can still define semantic tables declaratively.

- **Charting** — the .chart() method works as before, now directly on SemanticTable queries.

- **MCP integration** — expose your semantic tables to LLMs via MCP just like in v1.


# Next Step

One incredible advantage of BSL sharing the same API as Ibis is that LLMs are already fluent in Ibis :)

Additionally, LLMs can now execute their own Python code in a sandbox [environment](https://platform.openai.com/docs/guides/tools-code-interpreter).

This means that with BSL, giving an LLM access to your semantic model is as easy as handing over a YAML file with your model definition.

No MCP, no server, no hosting, nada… just a boring YAML file.

But… that’s a topic for the next post :)

* * *

We are super excited by this new milestone for BSL.

We’re convinced that BSL is quickly becoming the lightest and most flexible semantic layer on the market.

A big thanks to all contributors who helped improve BSL over this summer.

If you share our enthusiasm:

- Explore the [repo](https://github.com/boringdata/boring-semantic-layer)

- Give it a [⭐](https://github.com/boringdata/boring-semantic-layer)

- And show us what you build with it!


Thanks for reading,

Hussain & Ju

Thanks for reading Ju Data Engineering Newsletter! Subscribe for free to receive new posts and support my work.

Subscribe

[![Rasmus Engelbrecht's avatar](https://substackcdn.com/image/fetch/$s_!lfcX!,w_32,h_32,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7b99a46f-70e3-4013-a54f-147459eabab0_640x638.jpeg)](https://substack.com/profile/88552852-rasmus-engelbrecht)

[![Hussain Sultan's avatar](https://substackcdn.com/image/fetch/$s_!4mtG!,w_32,h_32,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fbucketeer-e05bbc84-baa3-437e-9518-adb32be77984.s3.amazonaws.com%2Fpublic%2Fimages%2F27728441-eee7-495b-a101-d8ca4f895503_512x512.jpeg)](https://substack.com/profile/14512158-hussain-sultan)

[![Andy Malo's avatar](https://substackcdn.com/image/fetch/$s_!-DZr!,w_32,h_32,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1b9ffb59-6d4d-4e1d-acc3-45242053d943_144x144.png)](https://substack.com/profile/214229674-andy-malo)

[![Denis Arnaud's avatar](https://substackcdn.com/image/fetch/$s_!k_El!,w_32,h_32,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3ad21dbb-e345-44b4-a1a8-6d7b5fa7cad6_144x144.png)](https://substack.com/profile/110820216-denis-arnaud)

[![David Jayatillake's avatar](https://substackcdn.com/image/fetch/$s_!fnkm!,w_32,h_32,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fbucketeer-e05bbc84-baa3-437e-9518-adb32be77984.s3.amazonaws.com%2Fpublic%2Fimages%2F1597ff03-37e4-4b78-a9fb-065c868972a0_400x400.jpeg)](https://substack.com/profile/64081583-david-jayatillake)

15 Likes∙

[3 Restacks](https://substack.com/note/p-173436037/restacks?utm_source=substack&utm_content=facepile-restacks)

15

3

Share

Previous

|     |     |
| --- | --- |
| [![Hussain Sultan's avatar](https://substackcdn.com/image/fetch/$s_!4mtG!,w_52,h_52,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fbucketeer-e05bbc84-baa3-437e-9518-adb32be77984.s3.amazonaws.com%2Fpublic%2Fimages%2F27728441-eee7-495b-a101-d8ca4f895503_512x512.jpeg)](https://substack.com/@hussainsultan) | A guest post by

|     |     |
| --- | --- |
| [Hussain Sultan](https://substack.com/@hussainsultan?utm_campaign=guest_post_bio&utm_medium=web)<br>All things #data and distributed systems and open-source enthusiast. Building xorq github:xorq-labs/xorq | [Subscribe to Hussain](https://hussainsultan.substack.com/subscribe?) | |

#### Discussion about this post

CommentsRestacks

![User's avatar](https://substackcdn.com/image/fetch/$s_!TnFC!,w_32,h_32,c_fill,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack.com%2Fimg%2Favatars%2Fdefault-light.png)

TopLatestDiscussions

[From Data Engineer to YAML Engineer](https://juhache.substack.com/p/from-data-engineer-to-yaml-engineer-ed2)

[Ju Data Engineering Weekly - Ep 40](https://juhache.substack.com/p/from-data-engineer-to-yaml-engineer-ed2)

Nov 22, 2023•
[Julien Hurault](https://substack.com/@juhache)
and
[Benoit Pimpaud](https://substack.com/@fromanengineersight)

57

3

6

![](https://substackcdn.com/image/fetch/$s_!60bR!,w_320,h_213,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_center/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0f8485c0-1845-43d4-8394-52965577e47d_1200x627.png)

[From DuckDB to DuckHouse](https://juhache.substack.com/p/from-duckdb-to-duckhouse)

[Ju Data Engineering Weekly - Ep 84](https://juhache.substack.com/p/from-duckdb-to-duckhouse)

May 9•
[Julien Hurault](https://substack.com/@juhache)
and
[Hussain Sultan](https://substack.com/@hussainsultan)

65

4

3

![](https://substackcdn.com/image/fetch/$s_!qSFS!,w_320,h_213,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_center/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff29a2e1f-8352-482f-900d-7bc77ad8932a_1000x700.png)

[Launching: The Boring Semantic Layer](https://juhache.substack.com/p/the-boring-semantic-layer)

[Ju Data Engineering Weekly - Ep 87](https://juhache.substack.com/p/the-boring-semantic-layer)

Jun 24•
[Julien Hurault](https://substack.com/@juhache)

47

5

5

![](https://substackcdn.com/image/fetch/$s_!u9KF!,w_320,h_213,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_center/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F19422915-bd7d-4875-8455-ad63e14576af_1014x1180.png)

See all

Ready for more?

Subscribe