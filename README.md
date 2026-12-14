# E-Commerce Orders Analysis

**Power BI Case Study \| Question-wise Results**

This Power BI project analyses e-commerce order activity, sales
performance against FY 2023 targets, sales-manager contribution,
customer behaviour, order channels, product categories and geographic
patterns. The report is organised around the 18 numbered requirements in
the supplied case-study solution.

## Repository contents

  -------------------------------------------------------------------------
  File / folder                         Description
  ------------------------------------- -----------------------------------
  `E-Commerce Orders Case Study.pbix`   Original supplied Power BI report,
                                        preserved unchanged

  `E-Commerce-Orders-Case-Study.pdf`    Written report covering all 18
                                        requirements

  `Screenshots/`                        Place for genuine screenshots
                                        exported from Power BI Desktop
  -------------------------------------------------------------------------

## Key findings

-   **Overall target achievement:** 95.83%.
-   **Actual sales:** 12,275,890 (approximately 12.28M).
-   **FY 2023 target:** 12,810,000 (approximately 12.81M).
-   **Variance to target:** -4.17%.
-   **Sales Manager comparison:** Noah Meier achieved approximately 108%
    of target; Benjamin Chen did not meet the target. Both were
    identified among the managers with the highest assigned targets.
-   **Order source data quality:** missing Order Source values were
    assigned to Website, the most frequent source identified in the
    reference solution.

## Results by question

### Q1. Data quality and missing Order Source

The prepared data excludes trailing empty rows. Missing Order Source
values are assigned to Website, identified in the reference solution as
the most frequent channel. This makes the channel field usable for the
report.

### Q2. Sales Manager column

A Sales Manager field is created from the source fields and is used to
analyse performance at manager level.

### Q3. Data model relationships

The model links Orders with Sales Targets using Sales POC and links
Orders with Customers using Sales POC, with the filter directions
described in the reference solution. The supplied PBIX contains five
report pages; review relationship cardinality and filter direction in
Power BI Desktop before making changes.

### Q4. Sales by POC and target buckets

Sales are compared with the FY 2023 target for each Sales POC. The
classification distinguishes Target Not Met, Target Met and Target
Exceeded. The report includes an overall category visual and a Sales
Team comparison.

### Q5. Sales Manager target performance and completion

Benjamin Chen and Noah Meier are identified as having the highest
assigned targets. Benjamin Chen did not meet the target, while Noah
Meier met it. The manager-completion analysis further identifies Noah
Meier as the strongest performer in the displayed comparison, with
actual sales at approximately 108% of target (about 8% above target).

### Q6. Manager-level customer and order contribution

The report adds Sales Manager to Orders for manager-level analysis and
includes a matrix plus a chart comparing distinct Customer ID and Order
ID counts by Sales Manager. Exact per-manager values are available in
the PBIX visuals and are not transcribed in the reference PDF text.

### Q7. Trend analysis

A line chart is used to demonstrate the requested trend. The reference
solution provides the visual but does not state a numeric trend summary
in its accompanying text; interpret the plotted series with the report
filters visible.

### Q8. Geographic order analysis

Map visuals compare the number of orders and average order value by
country. The reference screenshot shows geographic concentration across
Europe, with additional activity in other regions.

### Q9. Customers who did not order

Customers are classified according to whether they have a related order.
The resulting percentage is analysed in a matrix by gender and category.
The reference solution does not provide the exact percentages in
readable text.

### Q10. Orders by country and Order Source

A country-level order-count visual uses Order Source as its legend,
allowing channel mix to be compared across countries.

### Q11. Category-level customer and sales analysis

The report includes customer count by category, average customer age by
category, and total order value by category sorted in ascending order.
Exact category values should be read from the PBIX because they are not
stated in the text.

### Q12. Total Sales versus FY 2023 Target

The KPI shows total sales of approximately 12.28M against a target of
12.81M. The displayed variance is -4.17%, and the detailed caption
reports actual sales of 12,275,890 against a target of 12,810,000,
achieving 95.83% of target. The rounded 12.28M headline is consistent
with the detailed actual-sales figure.

### Q13. Power BI Q&A

A Q&A visual is added and customised so users can explore the model
through natural-language questions.

### Q14. Country sales map and drillthrough

A map presents total order value by country with Sales Manager as the
legend. A separate drillthrough page presents a matrix of total sales by
Sales Manager and country, using Sales Manager as the drillthrough
field.

### Q15. Solution PBIX

The supplied PBIX contains five report pages: Sales Team, Orders, Sales
Targets, Sales in each country, and SM Sales by Country. The original
PBIX is included in this repository unchanged.

### Q16. Team-specific views and bookmarks

The requirement is to create five team-filtered views and a
corresponding bookmark for each view. Confirm the bookmarks in Power BI
Desktop before describing this feature as fully tested.

### Q17. Mobile layout

The case study calls for a mobile layout with fewer, larger visuals on
each page. Review the mobile canvas in Power BI Desktop before
publishing screenshots of the mobile experience.

### Q18. Row-level security

The case study requires roles to be created through Manage Roles and
tested using View as roles. The reference shows the role-management and
testing interface, but does not provide enough readable detail to
document the exact role filters. Validate the role definitions in the
PBIX before deployment.

## Overall conclusion

The report brings together sales-target monitoring, manager performance,
customer and category analysis, channel mix, geographic reporting and
Power BI navigation/security features. The clearest manager-level
finding is that Noah Meier achieved approximately 108% of target, while
Benjamin Chen did not meet the target despite being among the managers
assigned the highest targets. At overall level, the KPI reports 95.83%
achievement against the FY 2023 target.

## Notes on interpretation

-   This repository reports outcomes, not click-by-click Power BI
    instructions.
-   Exact values that are only visible inside charts or screenshots are
    not guessed or recreated as text.
-   Requirements involving bookmarks, mobile layout and row-level
    security should be validated in Power BI Desktop before claiming
    they have been fully tested.
-   The PBIX is included as supplied; it has not been rebuilt or
    modified as part of this documentation package.
-   Add only genuine screenshots from your own Power BI report to
    `Screenshots/`.

## Tools

-   Microsoft Power BI Desktop
-   Power Query
-   DAX
