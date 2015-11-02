# Web app should have following sections
## 1. Add manager ##
Where system administrator is able to add new manager to the static data xml. This should contain following items:
 - fund manager name
 - Add button

***

## 2. Add fund
Where system administrator is able to add new fund. Fund should be added to the fund manager so the drop down list of all already added managers is required. Except that user must provide following items:
  - Fund name
  - ISIN
  - frequency drop down [daily, arrears, weekly, monthly, annual]
  - currency

***

## 3. Update prices
Where system administrator is able to update latest prices for each fund.
This should contain:
  - drop-down with all managers
  - drop-down with all funds for selected managers
  - date field
  - Nav price field
  - Bid price field
  - Offer price field
  - Save button
This action should create new node in the pricing data xml with data as a parent and prices as a children of this node

***

## 4. Funds prices
Where users can view list of all managers and display funds for them with latest prices, users should be also able to drill down to the fund details showing its frequency and all historical prices as well.
