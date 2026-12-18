# Proposed technical validation

## Decision to make

Determine whether net room floor area can be extracted from one agreed type of architectural plan, with sufficient evidence to locate and correct errors. The project owner chooses the quantity and file family before work begins.

## Inputs and split

A suggested pilot uses two representative development pages and three unopened test pages selected by the client. Include a realistic complication such as a reduced print or a missing scale. Keep revisions and copies of the same floor on one side of the split. Choose a single supported convention for the first evaluation. A tiny batch gives a feasibility signal only.

Use a client-approved environment and data retention plan. Agree who may see the drawings. Record page and file digests, the parser version, settings, dependencies and run date. Have the client retain the reference measurements. Freeze the parser before receiving test pages. Score the untouched output before adjudication or rework.

## Define the expected answer first

- Confirm the measurement unit and reference face. Resolve doorway thresholds, columns, voids, built-ins and unfinished areas with a marked example.
- Agree how to handle duplicate names and missing labels. Match one polygon per reference room using maximum overlap and page coordinates. Use a documented overlap threshold and count unmatched results explicitly.
- Set required detection precision, recall and area tolerance per room and per page. Agree on minimum coverage and rounding. The sample threshold of 1% is specific to generated drawings.
- For a deliberately indeterminate scale, require a reason and an empty quantity. Any invented value on that page fails the safety check.

## Scorecard

| Measure | Calculation |
| --- | --- |
| Precision | Matched detections divided by all returned detections |
| Recall | Matched reference rooms divided by all reference rooms |
| Quantity coverage | Rooms with a released measurement divided by all measurable reference rooms |
| Area error | Absolute difference divided by positive reference area, per room and per page |
| Evidence coverage | Returned quantities with source page, coordinates, units and scale evidence divided by all returned quantities |
| Holds and misses | List separately, including reason and whether a hold was expected |

Report undefined ratios explicitly when a denominator is zero. Keep excluded or failed pages in the register. A correct total can hide offsetting room errors. A perfect accuracy number on a handful of accepted rooms can hide widespread abstention.

## Handoff

Deliver a reproducible extraction command, code and environment information, a CSV schedule, JSON geometry, a marked plan for each page, and a short discrepancy register. Separate automatic output from reviewer corrections. Decide on broader sheet types after the blind run.
