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

## Pricing Attributes
We think of the _FOB price_ as the price a wine importer will sell a case of the wine to a distributor.

A _wholesale price_ would be the price a distributor would sell the wine to a retail store and the _retail
price_ is the price a customer of the retail store pays for the wine.

### FOBPrice

#### Calculating FOB

From [WineAustralia](https://www.wineaustralia.com/market-insights/fob-to-retail-calculator)

Free on board (FOB) is the wine price that includes all costs up to being lifted onto a ship. To calculate FOB: add the ex-winery price, the delivery-to-port and ready-for-export costs such as documentation and the consolidated loading and transport costs from winery to port. The ex-winery price must be sufficient to deliver the desired profitability. Included in the costs should be some allowance for risks (i.e. exchange rates etc).

## Special State or Distributor Pricing Attributes

### FOB_ARB
The price discounted from the standard FOB price negotiated with the distributor _Arborway_.

Some US States require that distributors "Price Post" the wholesale price for all the wines
they sell in the State. In some States Cynthia Hurley does the price posting, **_(I don't know if
the multi-case prices are also posted, or are something else)_**

### NY_PP
The "wholesale" price for the wine sold in the State of New York.

### NY_MultiCasePrice
The discounted price if a minimum number of cases are purchased in a single transaction

### NY_MultiCaseQty
The minimum number of cases that must be purchased to qualify for the `NY_MultiCasePrice`

### NJ_PP
The "wholesale" price for the wine sold in the State of New Jersey.

### NJ_MultiCasePrice
The discounted price if a minimum number of cases are purchased in a single transaction

### NJ_MultiCaseQty
The minimum number of cases that must be purchased to qualify for the `NJ_MultiCasePrice`

## Lookup Tables
Lookup Tables use a TINYINT Primary Key because there should only be a few rows, usually
less than 10, but really maxing out at 100, and new ones are needed very infrequently.

### Wine Types (`LookupWineTypes`)

#### WineTypeId
The Primary Key. A unique TINYINT because there should only be a few, currently 3

#### WineType
Currently there are 3 types:
- Still
- Sparkling
- Fortified

### Case Units (`LookupCaseUnits`)

### CaseUnitId
The Primary Key. A unique TINYINT because there should only be a few

### Name
Composite description of the Unit, e.g. _Bottle 750ml_, _Can 20oz_, _BiB 500ml_
It exists for easy reference, such as in a drop-down list.  
Care must be taken that it accurately represents the other fields, if they are
changed.

### VolumeInMilliliters
The volume of wine contained in this unit in milliliters (mL).

This allows easy calculation of the volume in any number of case units,
i.e. Given a shipping container with various cases containing different
case units, the volume of wine in that shipping container can be calculated
knowing the case unit and number of units in each case.

### UnitType
The name of the format of the unit, i.e. currently one of 3:
- Bottle
- Can
- BiB

### VolumeUnitsOnLabel
The name of the units listed on the label, i.e. `mL`, `L`, ` Liters`, `oz` `gal`

### LabelVolumeConvFactor
Conversion factor to multiply `VolumeInMilliliters` by to get quantity of `UnitsOnLabel`  
This allows the `Name` field to be easily calculated, or just part of the `Name` field
such as `3L`

e.g.  
- Name: Bottle 750mL  
  VolumeInMilliliters: 750  
  UnitType: Bottle  
  VolumeUnitsOnLabel: mL  
  LabelVolumeConvFactor: 1.0  
- Name: BiB 3L  
  VolumeInMilliliters: 3000  
  UnitType: BiB  
  VolumeUnitsOnLabel: L  
  LabelVolumeConvFactor: 0.00033333333  


