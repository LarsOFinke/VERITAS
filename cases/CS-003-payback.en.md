# CS-003 – How seven years become 22

[Deutsch](CS-003-payback.md) · [Index](README.en.md) · [VERITAS](../README.en.md)

*Retrospective teaching case adapted from project conversations. Anonymised, condensed and rewritten. No controlled evaluation.*

**Observation.** A solar project reported 6.8, 16, 19 and 22 years to payback. A two-person result was later attributed to a single resident. The figures below reconstruct the video scenario. They are model outputs.

## Try it first

The system costs €1,399 and the model predicts €205.91 off the first annual bill. Which period follows from these two numbers alone? What else would you need before quoting the others?

<details>
<summary><strong>Show walkthrough and limits</strong></summary>


| Figure | Scope and calculation |
|---|---|
| 6.8 years | One person. €1,399 divided by €205.91 per year, assuming constant savings and no further costs. |
| Year 16 | Same scenario with annual payments. The cumulative balance drops from about +€294 in year 11 to −€189 after a planned battery replacement in year 12. It stays positive from year 16 through 25. |
| Year 22 | Same scenario with €60 of initial time, €20 annually and a 3% real discount rate. |
| Year 19 | Earlier two-person model with different battery assumptions. Attributing it to one person was wrong. |

**Check by hand.** Year one contributes (205.91 − 20 operating costs − 20 time) / 1.03 ≈ €161.08 in present value. The balance rises from −€1,459 to about −€1,298. Divide each year's net benefit by 1.03 raised to the year number. Find the last negative year-end. If year 25 is negative, lasting payback remains unresolved within the horizon.

**Change one input.** Remove only the four assumed €125 inspections in years 5, 10, 15 and 20. Their combined present value is €350.28. Net present value rises from €119.15 to €469.43. Whether those costs apply is a separate question. This test gives no grounds for skipping safety measures.

**Limit.** The full annual series is absent. Only the shortcut, first-year contribution and cost difference can be verified from this page. A later model using synthetic 15-minute intervals also reported year 16, this time **including** time and discounting. Identical numbers can describe different calculations.

**Public correction.** “I assigned the 19 years to the wrong household. I withdraw my general claim. For one person, our result depends in part on future expenses and how we value personal time.”

</details>

[User guide](../guide/README.en.md) · [D-008](../project/development/decisions/D-008-practice.en.md)

[All cases](README.en.md) · [Results](../results/README.en.md)
