# Invoice List

* has ability to filter invoices by client, product and date range
* Exports links for cvs, quickbooks, and pdf are available. 
* Packing slips pdf, Invoice pdf, and Quickbook iff are available per invoice through the action links. 

# Invoice Creation and Editing

Invoices lead to autogeneration of production run items. The items are generated for a particular run by taking into consideration their lead time. Hence if you add an item after it would normally have been added to a production run you will need to add it manually through the production run page and call the warehouse to inform them of any changes.

Furthermore any item that is already in production cannot be edited or deleted from the invoice. If additions or subtractions need to be made, instead you should the product again with the additional items. If it is a subtraction simply add the product with a negative number of units but a positive number for the dollar amount. The invoice/production run will calculate the correct amount from these additions and subtractions.  