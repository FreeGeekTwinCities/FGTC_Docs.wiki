# Sale Entry
# CouchDB



As of 2/15/13 we are using the former CouchDB application for Donations and sales. The front desk laptop has a transactions bookmark in each web browser. Launch it and select new transaction:

The drop down defaults to Donation:

Get a name when possible:

Get a city when possible:

Ask how they were referred (most are other, like Volunteer referral or friend told me about it, else chose one of the other selections)

Enter the items as best you can, quantity first, then a space and the item. Separate items with a comma.

Example 3 Dell CPU Towers, 2 Keyboards, 4 Mice, 2 InkJet Printers, 1 LCD Display

If they donate cash with the items, add that to a line items too (1 Ten Dollar cash donation @10)

and enter the total cash donation into the payments field. If they use square to make the donation, make sure you enter the receipt number in the square payment box, as well as make a note in the donation slip comment field of a square payment.

Date will auto fill, but you can change it if needed.

Select save and print out a copy for their taxes.

# OpenERP

There are two ways to enter sales and generate receipts from [[OpenERP]]: the quicker (but less flexible) [Point-of-Sale screen](#pos), and the more in-depth [Sales Order screen](#sales_order).

## <a name="pos">Point-of-Sale (POS)</a>
Point-of-Sale (POS) is the quicker/simpler way to enter sales; however, it's not as flexible as the [Sales Order method](#sales_order) (e.g. it's not possible to enter customer information with the sale).

### To begin using the POS:

* Log in to OpenERP
* Select Point of Sale
* Select Your Session and click New Session (or Start Selling, if you've already used the POS today)

### To enter a POS sale:

* Click on each item to add it to the order
* When all items have been added, click the payment method (Cash, Credit, etc.) to pay & make change
* Click Validate to finish the sale (and print a receipt, if necessary)

### Other Tips

#### To remove an item:

* Select the item from the left-hand list
* Click the Delete button ![Delete](delete-symbol.png)

#### To change item quantity:

* Click on that item in the left-hand list
* Click the Qty button on the lower-left
* Use the number buttons on the lower-left to enter the new quantity

#### To change an item's price:

* Select the item
* Click the Price button
* Use the on-screen numbers to enter the new price

#### To apply a discount:

* Select the item
* Click the Disc button
* Use the on-screen numbers to enter the discount (in percent) 

![POS discount entry](start_point_of_sale_-_openerp.png)

## <a name="sales_order">Sales Order</a>
To enter a sales order:

* Log in to OpenERP
* Select Sales from the top menu
* Select Sales Orders from the left-hand menu and click Create
* Start entering the customer's name - existing customers (e.g. volunteers) should show up in the list; if it's a new customer, you can choose to create a new “account” for that customer (TIP: use “Create and Edit” to enter info like email or address) 

![Create Customer](openerp-createcustomer.png)

* Click Add an item and enter the item type, quantity, and price (if you get a “Not enough stock” error, just ignore that - it just means we haven't updated our inventory yet!) 

![Add Item](openerp-orderline.png)

* Click Save & New to enter more items, or Save & Close when you've entered the last item
* Click Confirm Sale, then View Invoice and Validate
* Click Register Payment to receive payment for the order - enter the payment details, then click Pay 

![Register Payment](openerp-payinvoice.png)

Here's a brief video outlining the Sales Order entry process:

<iframe width="480" height="360" src="//www.youtube.com/embed/rLayTfhB6uc" frameborder="0" allowfullscreen></iframe>
http://youtu.be/rLayTfhB6uc

(also available on the Internet Archive: https://archive.org/details/OpenerpSaleEntry)