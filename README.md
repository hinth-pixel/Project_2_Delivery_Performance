# Delivery Performance and Freight Cost by Shipment Mode (USAID SCMS data)

Which shipment mode delivers on time, what does it cost per kg, and where do severe delays concentrate? An exploratory analysis of real shipment records from a USAID health-commodity supply chain program, done in Excel with Power Query.

## Data

- **Source:** USAID Supply Chain Management System (SCMS) delivery history: 10,324 shipment lines, 33 columns, deliveries from 2006 to 2015, mostly antiretroviral drugs and HIV rapid test kits plus a few malaria products, shipped to 43 countries.
  - Original page: https://data.usaid.gov/d/a3rc-nmf6
  - Copy I downloaded: https://www.kaggle.com/datasets/princehobby/supply-chain-shipment-dataset
- **The data is not included in this repository.** Please download it from the source and check its license terms there.

## Questions

1. How often is a shipment delivered on time, by shipment mode and by country?
2. What is the median freight cost per kg, by shipment mode?
3. Is there a cost vs service trade-off, and where do the worst delays happen?

## Method

1. **Import** the CSV with Power Query (UTF-8, data type detection off), promote headers, and convert the delivery date columns to dates (English US locale).
2. **Clean** in a copy of the table and add helper columns (names are Vietnamese abbreviations: `Cuoc` = freight, `Tre_ngay` = days late, `DungHan` = on time, `Dung_duoc_cuoc` = usable for cost):

| Column | Formula (simplified) | Meaning |
|---|---|---|
| `Cuoc_USD` | `=IFERROR(VALUE([@[freight cost (usd)]]),"")` | freight cost as a number; text such as "Freight Included in Commodity Cost" becomes blank |
| `Kg` | `=IFERROR(VALUE([@[weight (kilograms)]]),"")` | weight as a number |
| `Tre_ngay` | delivered date minus scheduled date | days late (positive) or early (negative) |
| `DungHan` | `=IF(Tre_ngay<=0,1,0)` | 1 = on time or early, 0 = late |
| `Cuoc_per_kg` | cost / weight when both are numbers and weight > 0 | freight cost per kg |
| `Dung_duoc_cuoc` | 1 if the shipment mode is valid and `Cuoc_per_kg` exists | rows usable for the cost question |

3. **Analyse:**
   - On-time rate = average of `DungHan`, by mode and by country (countries with more than 100 shipments).
   - Median cost per kg by mode: `=MEDIAN(IF((mode=A2)*(Dung_duoc_cuoc=1),Cuoc_per_kg))` (array formula).
   - Count of shipments delivered more than 30 days late.

Sanity checks used during cleaning: 10,324 rows; 6,198 rows with numeric freight; 6,372 with numeric weight; 5,963 rows usable for cost per kg; 360 rows without a shipment mode excluded.

## Results

| Mode | Shipments | On time | Median freight (USD/kg) | Delayed > 30 days |
|---|---|---|---|---|
| Air | 6,113 | 90.4% | 10.02 | 116 (1.9%) |
| Air Charter | 650 | 88.5% | 4.32 | 5 (0.8%) |
| Truck | 2,830 | 83.9% | 2.50 | 72 (2.5%) |
| Ocean | 371 | 82.5% | 1.68 | 36 (9.7%) |

Overall on-time rate is 88.1% across 9,964 shipments with a valid mode.

Key findings:

- **Cheaper modes are less reliable.** Ocean has the lowest median cost (1.68 USD/kg) and the lowest on-time rate (82.5%); Air costs about six times more per kg and has the highest on-time rate (90.4%).
- **Severe delays concentrate in Ocean:** about 9.7% of Ocean shipments arrive more than 30 days late, versus 1.9% for Air.
- **Country differences are large.** Among countries with more than 100 shipments, on-time rates range from 75.1% (Congo, DRC) to 99.1% (Vietnam).
- 230 shipments in total were delivered more than 30 days late, by 66 days on average.

![Cost vs service](cost_vs_service.png)

## Limitations

- Freight cost is a number for only about 60% of shipments, so cost per kg rests on 5,963 shipments. The others record cost as "included in commodity cost" or "invoiced separately" and may differ systematically.
- "On time" means delivered no later than the scheduled date, so early deliveries count as on time. The vertical axis of the chart starts at 82%, which exaggerates visual gaps.
- Medians are used for cost because a few extreme shipments distort means.
- The data covers one health-aid program (2006-2015), not general freight. Results describe patterns in this data and do not show that a mode causes delays: destinations and products differ across modes.
- Air Charter has only 650 shipments (5 delayed more than 30 days) and Ocean only 371, so their figures are less certain than Air's.

## Files

| File | Content |
|---|---|
| `P2_final.xlsx` | Result tables and chart as values only (raw data removed). Sheets: `Pivot_mode` (on-time by mode), `Pivot_country` (on-time by country), `Cuoc_kg` (median cost per kg), `Tong_hop` (summary, conclusions). Notes inside the workbook are in Vietnamese. |
| `cost_vs_service.png` | Cost vs on-time scatter chart |

## How to reproduce

Download the CSV from the source above, then follow the Method section. The sanity-check counts there let you confirm each cleaning step.
