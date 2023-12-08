# 1. Introduction  
# 2. Overall Description
## 2.1 User Classes and Characteristics
*  **Customer:** Users who will buy products from website .
*  **Registered User:**  Users who will create account and login to website. 
*  **Normal User:**  Users who will not create account.
*  **Admin:**  Who will monitor all user related content like add product ,remove product etc.
*  **Developer:** Users who will maintain and will develop the e-commerce website. 

## 2.2 User Needs
* **Efficient Shopping Experience:** Sometimes many people do not have enough time to go for shopping. Through this system, they can have a convenient and time-efficient shopping experience; they can easily find and purchase their desired products from the comfort of their homes.

* **Product Requests and Customization:** Users can request specific products that may not be available in the system. This feature enhances user satisfaction by providing a personalized shopping experience.

* **Transparent Pricing and Policies:** Users will get clear and transparent pricing, along with detailed product information. The system will also have return and refund policies.

* **Secure Transactions:** Secure payment gateways will be integrated to protect users' financial information during transactions.

* **Customer Support:** User will get a responsive customer support system. Multiple communication channels such as chat, email, and phone support will be available to ensure that users receive timely assistance.



## 2.3 Operating Environment
* Node.js and Express.js will run on JavaScript runtime environment and Node Package Manager (npm)
* At first, it will operate on Google Chrome and Microsoft Edge.
* For the client-side, the operating system of end-user devices (Windows, Android, macOS, Linux).
* We also use windows for server-site but it’s good to use Linux for server-site.
* Need CORS configurations to handle requests from different ports.
* We will use MongoDB as a database for storing data in our project.
* We will use GitHub for Distributing the data.

## 2.4 Constraints
* **Technology Constraints:** Use latest version of node.js, react and the npm packages we will install into our system.
* **Database Constraints:** Use MongoDB atlas database because of it is “no sql” and it’s a online version so that different collaborator can access this database easily. 
* **Internet Constraints:** Internet connection is always required while working on the system. One of the main reasons of it as we use online MongoDB database. 
* **Developer Constraints:** Developer should need proper knowledge about React,Node.js.
* **Security Constraints:** Secure our API so that other person use the API and can’t get essential data from our system, also secure our router so that unauthorized user can’t see web pages. When a user register account then his password can’t directly write into database use npm package called “bycript” for hashing password.  

## 2.5 Assumptions
**Provider’s Perspective:**
 * We have assumed that our site will be running on a properly working web server and database system with an Internet connection that allows this system to perform all communications with clients.
* We have assumed that regular backups of the database are performed to prevent data loss in the event of system failures or other unexpected circumstances.
	
**Client’s Perspective:**
*  Users are expected to have a stable internet connection for optimal site performance.
*  We have assumed that all of our clients have at least one smart phone to browse this site. 
*  The users are capable of register and login in their own accounts in this online platform.
*  Users are assumed to have access to email or phone number for order updates, promotions, and important announcements.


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

### CRUD Operation:
As a seller I want to see available products, add new products, update existing product and delete a product from the database easily, quickly and effortlessly.
#### Success:
1. Can see products in stock.
2. New arrival products can be added.
3. Can update the details of a product.
4. A specific product can be deleted.

#### Failure:
1. Showing the message “Please fill out all the required fields information.”
2. No database connection.
3. Showing the confirmation message “Delete this product.”

### Dashboard:
As a seller I want to see the visual representation of daily, monthly selling rates of each products. Strategic data and about the most popular items in each category.
#### Success:
1. Can see the most popular product list.
2. Selling rates with time will be displayed.
3. Most selling price rate will be displayed.
4. Reviews and ratings of brand will be displayed.
#### Failure:
1. No database connection.
2. Please connect to the internet.

### Product Status:
As user I want to see the product status whether it is available or not in stock.
#### Success:
1. Available products will be displayed as “In Stock”.
2. Product Quantity will be displayed.
3. Number of sells on a particular product will be displayed.
#### Failure:
1. Please connect to the internet.
2. Unavailable products will be displayed as “Out of Stock”.

### Ongoing Offer:
As a user, I want to see the ongoing offers easily so that I will be benefited.
#### Success:
1. You can check the ongoing offer.
2. You can recommend any offer on specific product.
3. You can get notifications on new offers.
#### Failure:
1. Please connect to the internet.
2. Please login to see ongoing offers.
3. Not available any offer on this product.


### Chatbot Method:
As a customer, I want to easily communicate with the product owner through a chatbot so that I can gather additional information about the products I am interested in.
#### Success:
1. Users can ask specific questions about a product, such as its feature specifications and availability.
2. User Can directly speak with product owner about the product.
3. User will get accurate and relevant information about the products.

#### Failure:
1. Please connect to the internet
2. Please log in first to chat with the product owner.
3. Something went wrong please try again later.
### Rating Method:
As a customer, I want to be able to easily provide feedback by rating a product so that I can share my experience with other potential buyers.
#### Success:
1. User can give a rating for our product.
2. User can select a star rating from 1 to 5 (1 being the lowest and 5 being the highest).
3. The overall product rating will be updated to reflect the new rating given to the product. Other users will be able to view and consider this updated rating when evaluating the product.
#### Failure:
1. Please connect to the internet.
2. Please log in first to add a rating.
3. Something went wrong please try again later.




## 3.2 Nonfunctional Requirements
#### Performance Requirements:
1. For signing up in the website user need get a confirmation link in their mail within 30 sec.
2. For signing in process, it need to be done within 30-40 sec.
3. Pages need to be loaded within 3 sec.
4. Optimize product images and descriptions for faster loading times.
5. Ensure search results are relevant to user queries and display accurate product information.
6. Credit card / Bkash account validation must be done within 5-10 sec.
7. User get a confirmation message within 1 min for each purchase.
8. Support 200 customer logged at the same time.
9. Ensuring website is responsive and optimized for mobile devices.
10. Using a high performance hosting service with enough resources.

#### Safety Requirements:
1. Regularly backup data and have a disaster recovery plan as database may get corrupted due to virus or crash of operating system.
2. Implement a web application firewall (WAF) to filter and block malicious traffic and prevent common web attacks.
3. Regularly scanning the website to find out the vulnerabilities and find out the remedy.


#### Security Requirements:
1. Prioritizing data security and protect sensitive user information including financial details and personal data.
2. Implementing multi-factor authentication for additional security.
3. User can only update or change their personal information but can’t have the access to the main database.
4. Using strong password policies and restrictive access.
5. Website should be secure from cyber-attacks and data breaches.

#### Quality Requirements:
1. The system need to be easy to use.
2. Easy to operate.
3. Use mobile-friendly design elements and layouts and implement fast loading times for mobile user.
4. The system provide multi language support.
5. The system provide high quality and clear images and videos to represent products.
6. Information about shipping, returns, and customer service should be readily available.
7. Provide responsive and helpful customer support and resolve customer inquiries and issues promptly and efficiently.
8. Analyze website data and user feedback to identify areas for improvement.
#### Accessibility Requirements:
1. User with disability can easily access to the website without any hassle.
2. Provide assistive technology alternative text for images using semantic HTML markup without using any CAPCHAs for the users who are disable or old.
#### Maintainability Requirements:
1. Website needs to be designed for easy update and maintenance.
2. Having well-structured code & clear documentation.



#    Appendices
 
