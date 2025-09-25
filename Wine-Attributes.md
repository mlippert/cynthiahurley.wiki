Info on Wine Attributes
=======================

## Identifiers

### WineId
A unique Id assigned by the database when the wine is added to the Wine table. It is an incremented
integer number starting at 1001. Used as the primary key for the Wine Table

### AccountingItemNo
The unique Id assigned in the accounting package (currently Account Edge) for the wine.

## Calculated Ids

### NYPPItemNo
Should be the `AccountingItemNo` with a prefix of 'CY'

### WesternItemNo
Should be the `AccountingItemNo`

## Other Wine Attributes

### FOBPrice
#### Calculating FOB

From [WineAustralia](https://www.wineaustralia.com/market-insights/fob-to-retail-calculator)

Free on board (FOB) is the wine price that includes all costs up to being lifted onto a ship. To calculate FOB: add the ex-winery price, the delivery-to-port and ready-for-export costs such as documentation and the consolidated loading and transport costs from winery to port. The ex-winery price must be sufficient to deliver the desired profitability. Included in the costs should be some allowance for risks (i.e. exchange rates etc).