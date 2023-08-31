# About Acentos
In its showcases you can see national and international titles. This is the EAFIT Bookstore, the space where you can find a wide variety of titles from the Editorial Fund and the most important national and international publishers. Its mission is to support the intellectual and cultural development of the university community and the community in general, through an excellent and varied offer of books in different academic and literary areas, published by the EAFIT Editorial Fund and the most important national and international publishers.
# Idea Acentos Bookshop
Acentos is a bookstore located at EAFIT University, whose main function is to sell books and other materials. In this project we seek to develop a web application that will allow you to register or enter as an anonymous user, to check the availability of books or other products from the Acentos bookstore. Once the products have been consulted and located, they can be added to the shopping cart where there will be the possibility of reserving the book to pick it up in the store or buying directly through the web and selecting that it be sent to your location, through payments like PSE, Wompi, among others. others. In addition to this, the user can select whether to receive notification.


# Product Vision Board

![ProductVisionBoard](https://github.com/Manuel220104/Integrative-Project-1/assets/140736786/5f21c4b0-4f46-4022-9f14-cc19f2ef3503)



# Sprint Planning

# Requirements

* RF1: The system shall provide the users with the ability to create an Acentos account entering the name, surname, email, and password, you can also select if you belong to the EAFIT university, verifying that the email does exist, the password must have more than 8 characters and if they selected that belong to the university of EAFIT, it will be verified that it belongs to the EAFIT community .

* RF2: After the user has created an account the system shall provide the users with the ability to log into the system using their email and password, which must match the information with which the user registered.

* RF3: The system shall provide the users with the ability to search products by their name, category, author, and ISBN verifying that it is well written and that it matches the name, the category, the author, or the ISBN.

* RF4: After the user has selected a product the system shall provide the user with the ability to visualize the information of each product like the name, description, author, publisher, language and price, verifying that the user has selected a product to be able to show all the information about it

* RF5: The system shall provide the users with the ability to check the availability of products which are in the catalog, as long as the product exist in the catalog.

* RF6: The system shall provide the users with the ability to select if they like a product or not by means of a button adding it to the products that the u6ser likes, verifying that the button is on or off.

* RF7: After the user has selected a product they like, the system should provide the user  with the ability to  visualize, all the product that the users selected that he likes, verifying that the button is on or off.

* RF8: After the user has selected a product the system shall provide the users with the ability to select the amount you want to add to the shopping cart of the selected product, as long as the amount exist in the inventory.

* RF9: After the user has added all the products they want to the shopping cart and selected the shopping cart the system shall provide the users with the ability to see the information of all the products that have been added such as the name, the amount, the book cover, its price and the subtotal to pay,	as long as the user has added products to the shopping cart.

* RF10: After the user has selected the shopping cart the system shall provide the users with the ability to modify the number of products as long as the quantity is greater than one.

* RF11: After the users has selected the shopping cart the system could provide the user with the ability to select to continue with the purchase of the products, If the client is already registered in the system, they will be allowed to continue, otherwise they must create an account to continue with the payment process.

* RF12: After the user has selected to continue with the purchase of the products the system could provide the users with the ability to enter the personal information like the name, surname, email, phone number, document type and the document number, which must match the information with which user registered and that the document has more than 10 digits.

* RF13: After the user has selected to continue with the purchase of the products the system could provide the users with the ability to select the delivery type that would be, pick up at the store or have it sent, it will be verified that have selected some of the options to be able to continue with the purchase process.

* RF14: If the user selects the delivery type of have it sent the system could provide the users with the ability to enter the location entering the municipality, the city and the address where the order should be delivered, verifying that the municipality and the city coincide.

* RF15: After the user has selected to continue with the purchase of the products, entered the personal data and the delivery type, the system could provide the users with the ability to select the payment method, like PSE or Wompi, verifying that the user has selected a payment gateway.

* RF16: The system shall show all the recommended products by collecting the information about the most searched and best-selling products.

* RF17: The system shall show all the discounts available for each product as long as the product exist in the catalog.

* RF18: The system shall show the bestselling products as long as the product exist in the catalog.

* RF19: The system shall be connected with a database to catalog the information of the inventory, the registered users, and the administrators.

* RF20: The system shall have a shopping cart where the selected products will be cataloged as long as the product exist in the catalog.

* RF21: The system shall provide the administrators with the ability to see the most wanted products and best sellers	verifying the search of users and products sold.

* RF22: The system shall provide the administrators with the ability to add a new product into the system,	as long as it is added with its respective description and the available quantity.

* RF23: The system shall provide the administrators with the ability to modify an existing product where they can modify the characteristics of the product such as its name, quantities, book cover, price, author, description and the ISBN.

* RF24: The system shall provide the administrators with the ability to add a new administrator into the system as long as it is added with the assigned username, password, and the type of document and document number.

* RF25: The system could identify if the account created belongs to someone from the EAFIT community to show the different discounts they have as long as they belong to the EAFIT community.

# RF26: The system shall provide the userwith the ability to visualize new products and promotions, through a carousel in which you could move through it, as long as the user is in the home page in the news and promotions section.



# MoSCoW Requirment
### M - Must have

* RF1: The system shall provide the users with the ability to create an Acentos account entering the name, surname, email, and password, you can also select if you belong to the EAFIT university, verifying that the email does exist, the password must have more than 8 characters and if they selected that belong to the university of EAFIT, it will be verified that it belongs to the EAFIT community .

* RF2: After the user has created an account the system shall provide the users with the ability to log into the system using their email and password, which must match the information with which the user registered.

* RF3: The system shall provide the users with the ability to search products by their name, category, author, and ISBN verifying that it is well written and that it matches the name, the category, the author, or the ISBN.

* RF4: After the user has selected a product the system shall provide the user with the ability to visualize the information of each product like the name, description, author, publisher, language and price, verifying that the user has selected a product to be able to show all the information about it

* RF5: The system shall provide the users with the ability to check the availability of products which are in the catalog, as long as the product exist in the catalog.

* RF6: The system shall provide the users with the ability to select if they like a product or not by means of a button adding it to the products that the user likes, verifying that the button is on or off.

* RF17: The system shall show all the discounts available for each product as long as the product exist in the catalog.

* RF19: The system shall be connected with a database to catalog the information of the inventory, the registered users, and the administrators.

* RF22: The system shall provide the administrators with the ability to add a new product into the system,	as long as it is added with its respective description and the available quantity.

* RF23: The system shall provide the administrators with the ability to modify an existing product where they can modify the characteristics of the product such as its name, quantities, book cover, price, author, description and the ISBN.

* RF24: The system shall provide the administrators with the ability to add a new administrator into the system as long as it is added with the assigned username, password, and the type of document and document number.

* RF25: The system could identify if the account created belongs to someone from the EAFIT community to show the different discounts they have as long as they belong to the EAFIT community.

# RF26: The system shall provide the userwith the ability to visualize new products and promotions, through a carousel in which you could move through it, as long as the user is in the home page in the news and promotions section.

### S - Should have 
 
* RF6: After the user has selected a product they like, the system should provide the user  with the ability to  visualize, all the product that the users selected that he likes, verifying that the button is on or off.

* RF9: After the user has selected the shopping cart the system shall provide the user with the ability to modify the number of products as long as the quantity is greater than one.

* RF6: After the user has selected a product the system shall provide the user with the ability to select the amount you want to add to the shopping cart of the selected product, as long as the amount exist in the inventory.

* RF7: After the user has selected a product the system shall provide the user with the ability to select the amount you want to add to the shopping cart of the selected product, as long as the amount exist in the inventory.

* RF8: After the user has added all the products they want to the shopping cart and selected the shopping cart the system shall provide the user with the ability to see the information of all the products that have been added such as the name, the amount, the book cover, its price and the subtotal to pay,	as long as the user has added products to the shopping cart.

* RF9: After the user has selected the shopping cart the system shall provide the user with the ability to modify the number of products as long as the quantity is greater than one.

* RF10: After the user has selected the shopping cart the system could provide the user with the ability to select to continue with the purchase of the products, If the client is already registered in the system, they will be allowed to continue, otherwise they must create an account to continue with the payment process.

* RF11: After the user has selected to continue with the purchase of the products the system could provide the user with the ability to enter the personal information like the name, surname, email, phone number, document type and the document number, which must match the information with which user registered and that the document has more than 10 digits.

* RF12: After the user has selected to continue with the purchase of the products the system could provide the user with the ability to select the delivery type that would be, pick up at the store or have it sent, it will be verified that have selected some of the options to be able to continue with the purchase process.

* RF13: If the user selects the delivery type of have it sent the system could provide the user with the ability to enter the location 	entering the municipality, the city and the address where the order should be delivered, verifying that the municipality and the city coincide.

* RF14: After the user has selected to continue with the purchase of the products, entered the personal data and the delivery type, the system could provide the user with the ability to select the payment method, like PSE or Wompi, verifying that the user has selected a payment gateway.

### C - Could have 

* RF20: The system shall provide the administrator with the ability to see the most wanted products and best sellers	verifying the search of users and products sold.

* RF24: The system could identify if the account created belongs to someone from the EAFIT community to show the different discounts they have as long as they belong to the EAFIT community.

### W - Won't have 
* The system won’t provide the user with the ability to add a new administrator in to the system.


# Domain Model
![modelo dominio drawio](https://github.com/Manuel220104/Integrative-Project-1/assets/140736786/1b080c7f-d4a0-4f4c-a760-156ba41d4b14)

# Entity Relationship Diagram
![Entity Relationship Diagram drawio](https://github.com/Manuel220104/Integrative-Project-1/assets/140736786/ab4d6fb6-a50f-4e1f-9889-c3daf81fb825)



# High Level Model

![Imagen de WhatsApp 2023-08-17 a las 09 14 19](https://github.com/Manuel220104/Integrative-Project-1/assets/140736786/b42abf48-9b32-407e-a500-72ede8213ff5)


# Deployment Diagram

# Component Diagram

# Data Model
![Data model](https://github.com/Manuel220104/Integrative-Project-1/assets/140736786/fad8bd60-82f7-4f7d-a185-4be8cf422ad5)
