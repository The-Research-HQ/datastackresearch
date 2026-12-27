# What is a data contract?

From Data Stack Research: https://datastackresearch.com/data-observability/data-contracts/
Last updated 2026-12-25. Open the page for the newest version, the sources and the free file.

A developer in the shop team renames a column. The change is tidy and the shop works. The next morning the sales report is empty, and the data team hears about it from the head of sales. A data contract moves that discovery to the moment of the change. How well it does that depends on where you check it, so we tried three places with the same nine changes.

## One contract, line by line

The example is a table with one row for each paid order. The file follows the [Open Data Contract Standard](https://github.com/bitol-io/open-data-contract-standard). These are its most important lines:

```yaml
apiVersion: v3.2.0
kind: DataContract
name: Orders for reporting
version: 1.0.0
team:
  name: shop-backend
schema:
  - name: orders
    properties:
      - name: country
        physicalType: VARCHAR
        required: true
        quality:
          - type: library
            metric: invalidValues
            arguments:
              validValues: [US, CA, GB]
            mustBe: 0
      - name: order_total
        physicalType: DECIMAL(10,2)
        description: Paid amount in US dollars, tax included.
        quality:
          - type: sql
            query: SELECT avg(order_total) FROM orders
            mustBeBetween: [20, 200]
slaProperties:
  - property: freshness
    value: 1
    unit: d
    element: orders.ordered_at
```

| Part | What it promises | Who needs it |
|---|---|---|
| Version and team | Which promise is valid, and who answers for it | Everybody who gets an alert |
| Column and type | The name and form will stay | The SQL behind every report |
| Description | Dollars and not cents, with tax | People who calculate with the figure |
| Allowed values | Only three countries | Maps, filters and lookup tables |
| Range for the average | The amounts are plausible | Finance |
| Freshness | Never older than one day | The morning report |

**[Download the full file](https://datastackresearch.com/downloads/data/orders-data-contract.yaml)** with all four columns. It is 60 lines long and passes the format check of the command line tool.

## Nine changes and what stops them

We applied each change to a fresh copy of the table and ran three checks. The first tests the delivered data against the contract. The second builds a [dbt model with an enforced contract](https://docs.getdbt.com/docs/mesh/govern/model-contracts). The third compares the old contract file with a new one, as a pull request would.

| Change to the orders table | Test of the data | dbt model contract | Comparison of the files |
|---|---|---|---|
| Column renamed | Stopped | Stopped | Stopped |
| Amount stored as text | Stopped | Stopped | Stopped |
| Amounts in cents | Stopped by the range | Passed | Passed, noted as a new description |
| New country, Mexico | Stopped by the list | Passed | Stopped |
| Half the rows missing | Stopped by the row count | Passed | Nothing to compare |
| Load is two days old | Stopped by freshness | Passed | Nothing to compare |
| Order number empty in 10 rows | Stopped | Stopped | Stopped, if the file makes it optional |
| Tax no longer included | **Passed** | **Passed** | Passed, if only the description changes |
| New column added, harmless | Passed | Stopped | Passed |

This is the message from the first change, shortened:

```text
failed  Check that field 'order_total' is present
        Required column 'order_total' is missing
```

Three results are worth remembering.

- **A schema alone finds little.** The checks for names and types stopped the loud changes. Cents, missing rows and an old load have a perfect schema.
- **The tax slipped through everything.** The average fell from $63.88 to $59.14 and stayed inside the range of $20 to $200. A contract can only stop what somebody thought of. To catch this one, compare the daily total with the shop system.
- **Strict can be too strict.** Our dbt model takes all columns of the source, so a harmless new column stopped the build. If you name the columns in the SQL, it doesn't.

The country is the interesting case. Mexico isn't an error, because the shop began to sell there. The contract stopped the load anyway, and that is right: the lookup table for regions has no line for Mexico yet. The shop team changes the list in the file, the data team adds the region and both go live together.

## Where to check it

| Place | When it runs | What it protects | Its limit |
|---|---|---|---|
| Pull request of the producer | Before the change goes live | Everybody downstream | Works only if the producer changes the file too |
| First step after the load | Each delivery | Tables and reports built on it | The bad data has already arrived |
| Build of the dbt model | Each run | The models that follow | Shape only |

Simon Harrer and Arif Wider put the first place at the center: ["Data contracts belong in your CI/CD pipeline, where every commit is checked before it ships."](https://martinfowler.com/articles/data-contracts.html) We would add the second one from the start. In our example it was the only place that noticed missing rows and an old load, since neither begins with a change in code.

Decide what happens on a failure before the first one. For the orders table we would stop the load and keep yesterday's data for a broken column, and only send a message when the average leaves its range. A check that stops the report for every small thing is switched off within a month.

If you use dbt, know [two limits from its manual](https://docs.getdbt.com/docs/mesh/govern/model-contracts). Contracts work for SQL models and not for sources, so the shop's own table is not covered. And most warehouses enforce only the rule against empty values. A primary key is written down there and not checked, so add a test for unique values.

## How to change a contract without a fight

1. The producer opens a pull request with the new file. A comparison marks what breaks.
2. A harmless addition goes in as version 1.1.0. Nobody has to approve it.
3. A breaking change becomes 2.0.0 and needs a yes from each team that uses the table.
4. Old and new column run side by side for an agreed time, for example 30 days.
5. The old column goes when nobody reads it any more. [Data lineage](https://datastackresearch.com/data-catalog/data-lineage/) shows who still does.

Step 3 needs a list of users. If you don't have one, that is the first gain of a contract: somebody has to ask who reads this table.

## Open standard or the format of a tool

The [Open Data Contract Standard](https://github.com/bitol-io/open-data-contract-standard) belongs to the Bitol project of the Linux Foundation, and version 3.2.0 is the current release. It added a list of allowed values for a column and a block with instructions for AI tools. The authors on Martin Fowler's site call the format [the de facto standard](https://martinfowler.com/articles/data-contracts.html).

Tools for data quality have formats of their own. [Soda](https://docs.soda.io/reference/contract-language-reference), for example, writes its checks as contracts that also accept your own SQL. That is comfortable as long as you stay with the tool. Our advice is to keep the promise in the open format and let the tool generate its checks from it, if it can. Which free tools run such checks is on our page about [open source data observability](https://datastackresearch.com/data-observability/open-source/).

## When it is not worth the effort

A contract costs little to write and a lot to keep. Leave it out if one team owns both ends, if the table feeds nothing important or if the source is a product you cannot influence. A software vendor will not sign your YAML file. In that case test the data on arrival and accept that you learn about changes afterwards.

It is worth it where one team shares data with another. [Harrer and Wider](https://martinfowler.com/articles/data-contracts.html) advise the same and suggest starting where it already hurts. Take the table behind your last embarrassing report, write down the four columns that matter and run the test for two weeks without stopping anything. Then agree with the producer on what should stop.

A contract also doesn't replace monitoring. It knows the rules you wrote, while [data observability](https://datastackresearch.com/data-observability/what-is-data-observability/) learns what a normal day looks like and reports the rest. How to set limits that don't ring every day is in our guide to [data quality metrics](https://datastackresearch.com/data-observability/data-quality-metrics/).
