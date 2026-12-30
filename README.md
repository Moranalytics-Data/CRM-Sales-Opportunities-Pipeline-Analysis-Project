# CRM Sales Opportunities Pipeline Analysis Project

## Overview
This project employs a prepared dataset from Maven Analytics with approximately 14 months of records from a computer hardware company. I have attempted to:
- Determine performance levels by region, region/office, sales agent, product, and sector.
- Seek insight into causes of performance disparities.
- Investigate deal-stage timelines to determine relative health of various stages of opportunities.
- Chart historical performance to look for any relevant patterns.

## Tools Used
Microsoft Excel

## Dataset
This “CRM Sales Opportunities” dataset was taken from Maven Analytics’ “data playground.”

It is described as “B2B sales pipeline data from a fictitious company that sells computer hardware, including information on accounts, products, sales teams, and sales opportunities.” It has 8,800 records.

## Data Preparation
- Standard cleaning practices were applied; duplicates checked for.
- All text fields were TRIMmed and CLEANed; capitalization standardized.
- Text fields checked for hidden characters.
- Correct formatting confirmed for all date & numerical fields.
- Numerical fields checked for impossible/implausible values.
- Date fields checked for impossibilities (e.g., no close_dates before engage_dates).
- New fields created – such as combined “Region/Manager” category – for more precise analyses.

## Findings

Click links for further analysis.

- [Certain Sales Agents are not appearing in the Sales Pipeline history. This suggests a possible data recording issue, a marked falloff in these agents’ performance, or perhaps a need for some sort of reclassification – whatever the case may be to explain these absences.](#sales-agents)

- [Monthly pipeline, after initial, largely steady growth, saw a steep dropoff in the final third of the recording period. Barring some benign existing explanation for this performance, it clearly demands investigation.](#pipeline)

- [Revenues – in terms, at least, of `Close_Value` totals – behaved in a conspicuously up-and-down fashion during the 14 months measured here. This pattern’s distinctiveness invites speculation that some clearly cyclical factor must be contributing to it. (Comparison of monthly pipeline and revenues over time did not show any clear causal relationship between the two.)](#close_values)

- [A notable disparity within the Central region – one of its offices was the company’s best performer; the other, the worst – was a case study in the importance of which products occupy a sales team’s focus.](#product-focus)

- [Most opportunities whose `Deal_Stage` is classified as “Engaging” are less than fresh: It should be noted that this classification is potentially  closer to “Lost” than “Won.”](#engaging-status)

- [There is one conspicuous aberration in the data: Approximately 15% of its entries do not have an `Account` listed. Why this was, I could not determine.](#blank-account-fields)

---

### Sales Agents

**Top- and bottom-performing offices, sales agents, and products** were determined (see screenshots below for an example of sales agent data). It was noted that  also five sales agents on the **Sales_Team** list do not appear in the **Sales_Pipeline** records.

<p align="center">
  <img src="Images/Top_Bottom 5 Sales Agents _ all tables.png" width="1000">
</p>

---

### Pipeline

Regarding overall pipeline performance: Opportunitity `Deal_Stages` were classified as either “Engaging,” “Prospecting,” “Won,” or “Lost.” (Because all “Prospecting” entries were undated, they do not figure in any time-oriented analysis.)

Excepting a slight sag in the Spring, cumulative **monthly pipeline** showed healthy growth throughout the data sampling period from its start in November 2016 up until July 2017 – after which it saw a sharp dropoff, followed by a brief plateau, and then an even more precipitous fall as the sampling period drew to a close at the end of 2017.

<p align="center">
  <img src="Images/Deal Stages_Pipeline by Month_Year _ all tables.png" width="1000">
</p>

---

### Close_Values

**`Close_Value` totals** have been – see screenshot below – not unlike a roller coaster. 

Although the only `Close_Value` data available have been for the months of March to December 2017 (no deals closed before March), a pattern can be seen nonetheless: two months ascendant followed by a month in sharp decline, followed then by two more months ascendant, a month in decline, and so forth. (Presumably the sample size here is too limited to justify any prediction that this will be a continuing pattern, but it is nonetheless noticeable.)

Note also that this pattern is consistent across the regions, Central, East & West.

<p align="center">
  <img src="Images/Close_Value Totals by Month_Year _ all tables2.png" width="1000">
</p>

Overlaying the month-to-month performance of `Close_Value` totals with the historical pipeline does not suggest any obvious connection between the two, even allowing for the delay one would necessarily expect before engaged opportunities blossomed into won opportunities.

<p align="center">
  <img src="Images/Opportunities by Month _ overlay.png" width="600">
</p>

---

### Product Focus

<details>
<summary>Click here for full revenue breakdown by regional office</summary>

<p align="center">
  <img src="Images/Revenues by Regions.jpg" width="700">
</p>

</details>

After it was noted that the Central region’s two offices were, respectively, the **top and bottom earners** in terms of `Close_Value` totals (see expanded section, above), a breakdown of their respective product lineups was generated. As can be seen below, the chief differentiator between the two is product focus: Over 60% of the lowest-earning office’s successful opportunities were for the company’s two lowest-priced items.

<p align="center">
  <img src="Images/Central Region comparison.png" width="700">
</p>

---

### “Engaging” status

It was determined that – for opportunities whose `Deal_Stage` **status was “Engaging” – a significant majority of those opportunities were over 140 days old**.

(For the sake of this project, the inference was made – based on the latest dates that appeared within the dataset – that the sampling occurred on **12/31/17**. Which is to say, the opportunities being described above had `Engagment_Dates` that pre-dated mid-August of 2017.)

<p align="center">
  <img src="Images/Engaging _ age ranges.png" width="700">
</p>

This was significant in that it was also determined that – of those opportunities that *had* been closed (i.e., had a `Deal_Stage` status of either “Won” or “Lost”) – each closing came within 140 days of the opportunity’s `Engagement_Date`.

<p align="center">
  <img src="Images/Engagement lengths _ Won_Lost.png" width="800">
</p>

*Interesting to note that, following a steep dropoff after two weeks, closings would see a later slight rise before an eventual fadeout.*

Thus – considering that almost 80% of “Engaging” opportunities are more than 140 days old – it is not unreasonable to assume that their likelihood of a successful close is very much dwindling. **This necessitates viewing these opportunities – and their counts as they appear in the report – in a qualified fashion: positive in the short term but, with time, as a potentially negative indicator.**

(A curious, semi-related note: All 500 instances in which an opportunity’s `Deal_Stage` is classified as “Prospecting” are from Central region representatives.)

---

### Blank `Account` fields

Also investigated was the question of **blank `Account` fields**: The **Sales_Pipeline** table has over 1,400 blanks in the `Account` field (out of 8,800 total rows).

Of course, in a real-world scenario, one’s first stop would be to inquire within the company for an explanation as to its standard procedures in such situations.
In lieu of this avenue, however, an analysis was done to determine if any patterns could be discerned to explain the phenomenon:
-	All such listings are either classified as “Engaging” (1088) or “Prospecting” (337) in the  `Deal_Stage` category.
-	The blank account fields do not seem specific to any product(s), sales agent(s), or region(s).
-	The blank account fields seem consistent through the timeline of the data sampling period.

No definitive patterns could be determined to explain any logic behind the blank `Account` fields. With no real-world company policies to consult, one is left to assume simply that – within the reality of this scenario – some opportunities are indiscriminately logged into the system before any specific account is assigned to them.

(*Nota bene*: Although all blank `Account` items are either “Engaging” or “Prospecting,” the opposite is not necessarily true – there are numerous instances of the “Engaging” or “Prospecting” status attached to named accounts.)

## Limitations / Next Steps

One significant limitation is that this fictitious scenario lacks basic context – the likes of which would be easily enough obtained in a real-world situation – that could potentially offer very simple explanations for some of the issues that this analysis has turned up. In such a real-world scenario, of course, the next steps would be to incorporate said context into these observations. 

Chief examples of these issues are the `Sales_Agents` who appear in the **Sales_Team** table but not In the **Sales_Pipeline** table, and the significant number of `Account` fields in the **Sales_Pipeline** table that are blank.

Likewise, such real-world context could likely explain the rationale behind all opportunities with a `Deal_Stage` status of “Prospecting” being listed without any accompanying date. (It is understandable that assigning such listings an `Engagement_Date` might be seen as potentially muddying the water – i.e., since “Prospecting” is presumably distinct from “Engaging” – but having no date at all precludes inclusion of these “Prospecting” opportunities in any time-based analysis and robs us of the opportunity to measure their freshness.)

Similarly – whereas I have imposed a “freshness standard” of 140 days on those opportunities whose `Deal_Stage` is classified as “Engaging” – in a real-world scenario, the company would presumably have existing criteria for the health of its deals-in-progress.

## What I’ve Learned

At first blush, I had assumed that any `Deal_Stage` that *wasn’t* “Lost” was positive by default. It was only as I began some time-based analyses – specifically, looking at the `Engagement_Date` on those opportunities classified as “Engaging” – that I began to recognize that not only were some of them less than “fresh,” as it were – that it was in fact the case that *most* of them were well past their proverbial born-on date.

Subsequent analysis of the engagement lengths of those opportunities that *had* been closed – both “Won” and “Lost” – would furthermore indicate that, in actuality, the preponderance of “Engaging” opportunities were, as of the time of the data’s sampling, older than the oldest closed opportunity.

This realization – that these moldy opportunities were likely far closer to shuttered storefronts than newly in-play prospects – was a valuable reminder that initial impressions can be more than just misleading: they can, potentially, be the diametrical opposite to the ultimate facts of the matter.


