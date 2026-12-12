# Electronic component last-time-buy dates

A plain CSV of last-time-buy (LTB) and last-shipment dates for 1,199 electronic components from Infineon, Analog Devices, Renesas, STMicroelectronics, Texas Instruments, Microchip, onsemi, Cirrus Logic and NXP.

Use it to check whether a part on your bill of materials is going away, and how long you have to place a final order.

## File

`last-time-buy-dates.csv` has five columns:

| Column | Meaning |
|---|---|
| `part_number` | Manufacturer part number |
| `manufacturer` | Maker |
| `last_time_buy` | Last date the maker accepts orders (ISO date) |
| `last_shipment` | Last date the maker ships, if the notice gives one (may be blank) |
| `details` | Page with the notice number, replacement options and ordering notes |

As of December 2026, 745 of the parts still have a last-time-buy date ahead of them.

## Where the dates come from

Each date is taken from the manufacturer's product change or discontinuation notice, as listed on the part's page at [componentpartner.com](https://componentpartner.com). Notices can be revised, and some cover only certain ordering codes, so check the notice before you rely on a date.

## Corrections

Open an issue with the part number and a link to the newer notice.

## Need a part after its last-time-buy date?

Send the part number to [componentpartner.com](https://componentpartner.com/find-a-part).
