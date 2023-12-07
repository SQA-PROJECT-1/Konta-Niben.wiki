# 1. Introduction  
# 2. Overall Description
# 3. Requirements
## 3.1 Functional Requirements
### Searching/ Sorting Products:
As a customer, I want to search product so that I can find my required product easily.
#### Success:
1. User can search his/her product by product name.
2. User can search his/her product by category name.
3. User can search his/her product by brand name.
4. User can filter his/her products by 
   * Price Range.
   * Categories
   * Skin Type
   * Best Selling
   * Rating
#### Failure:
1. If user search for a product that does not exist in the catalog, he/she receive a clear message indicating, “No products found”.
2. If user encounter any technical issues during the search or filtering process, user receive an appropriate error message.
3. If user have a poor internet connection, user receive a notification suggesting, “Please check your internet connection”.

### Products Description:
As a customer, I want to see the description about products to make purchase decision.
#### Success:
1. User can see the detailed product descriptions that provide a clear understanding of the product.
2. User can see the ingredients and materials of that product. 
3. User can see the using procedure of that product.
4. For skin and hair care products, user can see the specific skin or hair types for which the product is suitable.
5. Video description will also be added.

### Failure:
1. If user have a poor internet connection, user receive a notification suggesting, “Please check your internet connection”.
2. If a product description is unavailable, user should see a clear message indicating that information is currently not available and provide an option to be notified when it becomes available.


### Product Recommendation:
As a Customer, I want to see recommended products so that I can choose the best option easily.

#### Success:
1. User can see the recommended products according to his/her skin type.
2. User can see the recommended products according to his/her age.
3. User can see the recommended products according to his/her skin and hair concerns.
#### Failure:
1. If there are no suitable product recommendations available for the user's skin type, user receive a message “No Product found” and offer alternative suggestions, such as browsing products by category.
2. If there are technical issues preventing the generation of product recommendations, user should receive an error message and instructions for troubleshooting or contacting customer support.
3. If user have a poor internet connection, user receive a notification suggesting, “Please check your internet connection”.



### Order Method:
As a customer I want to quickly and effortlessly place an order for the selected products so that I can complete the purchase easily, quickly and effortlessly. 
#### Success:
1. Multiple products can be selected.
2. Number of each product can be selected.
3. Products can be added to the shopping cart.
4. Can do pre-order for a product.

#### Failure:
1. The product is stock out.
2. No internet connection.
3. This page can’t be load.
	
### Payment Method:
As a customer I want to have a secure and smooth payment method for my orders so that I can complete the transaction effectively without any hassle.

#### Success:
    
1. Credit Card can be used for payment.
2. Bkash account can be used for payment.
3. Cash on delivery is allowed.
4. A confirmation massage will be sent to the customer.
5. An e-receipt will be sent to the customer via mail.
       
#### Failure:
1. Showing the message -“Enter valid mobile no or Mail address”
2. Showing the message -“The selected District/ City/ Area/ Postal Code is not valid”
3. Showing the message -“The applied coupon is not valid”
4. Card is declined
5. There is no Bkash account for this number or don’t have sufficient balance
6. No internet connection
7. This page can’t be load
   

### Purchase History:
As a registered customer I want to easily view and track my purchase history So that I can see past orders.


#### Success:
1. All the purchase history will be shown with respective time.  
    
#### Failure:
1.  No internet connection
2.  This page can’t be load

### Add to cart:
When a user/buyer wants to buy something from our website then he/she add this product to the card by clicking the “Add to cart” button. After clicking the “Add to cart” button number over the cart icon that is in the navbar increases. While clicking this cart icon user can see all the products that are added to him. A cart is like a bucket. You can assume selected products are added to the bucket and finally the items in the bucket are ready for payment. 

#### Success:
1.	Product are added to the cart .
2.	List of product are shown into the cart if user added more than one product.
3.	Total price of the products are shown below .
4.	There is a button named checkout is shown . Checkout is used for payment .


#### Failure:
1.	No internet connection
2.	Product stock out

### Remove From Cart :
If some product are added with unconscious mind  then user can remove product from cart . For this there is a remove button for removing product form add to cart. 

#### Success: 
1.	Product removed from cart successfully.
2.	Total amount is decreased.
3.	Total number of items are decreased.

#### Failure: 
1.	Can’t remove product because of failure of internet connection
2.	Can’t remove product from cart because of some coding issue may happened.


### Add product to wish list:   
User can save their interested product to the whish list this  signifying interest without immediate intent to purchase . They can see their interested product later by checking wish list and also purchase product further from wish list. 

#### Success:
1.	Add product to whish list successfully.
2.	See all items added to the whish list.

#### Failure : 
1.	Poor internet connection .
  

## 3.2 Nonfunctional Requirements



#    Appendices
 
