# 1. Project requirements



| Requirement identifier| Requirement | Developed (Yes/No) |
|-----------|-----------|-----------|
| RF1 | The system shall provide the users with the ability to create an Acentos account entering the name, surname, email, and password, you can also select if you belong to the EAFIT university, verifying that the email does exist, the password must have more than eight characters and if they selected that belong to the university of EAFIT, it will be verified that it belongs to the EAFIT community . | Yes |
| RF2 | After the user has created an account the system shall provide the users with the ability to log into the system using their email and password, which must match the information with which the user registered. | Yes |
| RF3 | The system shall provide the users with the ability to search products by their name, category, author, and ISBN verifying that it is well written and that it matches the name, the category, the author, or the ISBN. | Yes |
| RF4 | After the user has selected a product the system shall provide the user with the ability to visualize the information of each product like the name, description, author, publisher, language and price, verifying that the user has selected a product to be able to show all the information about it. | Yes |
| RF5 | The system shall provide the users with the ability to check the availability of products which are in the catalog, as long as the product exist in the catalog. | Yes |
| RF6 | The system shall provide the users with the ability to select if they like a product or not by means of a button adding it to the products that the user likes, verifying that the button is on or off. | Yes |
| RF7 | After the user has selected a product they like, the system should provide the user with the ability to visualize, all the product that the users selected that he likes, verifying that the button is on or off. | Yes |
| RF8 | After the user has selected a product the system shall provide the users with the ability to select the amount you want to add to the shopping cart of the selected product, as long as the amount exist in the inventory. | No |
| RF9 | After the user has added all the products they want to the shopping cart and selected the shopping cart the system shall provide the users with the ability to see the information of all the products that have been added such as the name, the amount, the book cover, its price and the subtotal to pay, as long as the user has added products to the shopping cart. | No |
| RF10 | After the user has selected the shopping cart the system shall provide the users with the ability to modify the number of products as long as the quantity is greater than one. | No |
| RF11 | After the users has selected the shopping cart the system could provide the user with the ability to select to continue with the purchase of the products, If the client is already registered in the system, they will be allowed to continue, otherwise they must create an account to continue with the payment process. | No |
| RF12 | After the user has selected to continue with the purchase of the products the system could provide the users with the ability to enter the personal information like the name, surname, email, phone number, document type and the document number, which must match the information with which user registered and that the document has more than 10 digits. | No |
| RF13 | After the user has selected to continue with the purchase of the products the system could provide the users with the ability to select the delivery type that would be, pick up at the store or have it sent, it will be verified that have selected some of the options to be able to continue with the purchase process. | No |
| RF14 | If the user selects the delivery type of have it sent the system could provide the users with the ability to enter the location entering the municipality, the city and the address where the order should be delivered, verifying that the municipality and the city coincide. | No |
| RF15 | After the user has selected to continue with the purchase of the products, entered the personal data and the delivery type, the system could provide the users with the ability to select the payment method, like PSE or Wompi, verifying that the user has selected a payment gateway. | No |
| RF16 | The system shall show all the recommended products by collecting the information about the most searched and best-selling products. | No |
| RF17 | The system shall show all the discounts available for each product as long as the product exist in the catalog. | Yes |
| RF18 | The system shall show the bestselling products as long as the product exist in the catalog. | No |
| RF19 | The system shall be connected with a database to catalog the information of the inventory, the registered users, and the administrators. | Yes |
| RF20 | The system shall have a shopping cart where the selected products will be cataloged as long as the product exist in the catalog. | No |
| RF21 | The system shall provide the administrators with the ability to see the most wanted products and best sellers verifying the search of users and products sold. | No |
| RF22 | The system shall provide the administrators with the ability to add a new product into the system, as long as it is added with its respective description and the available quantity. | Yes |
| RF23 | The system shall provide the administrators with the ability to modify an existing product where they can modify the characteristics of the product such as its name, quantities, book cover, price, author, description and the ISBN. | Yes |
| RF24 | The system shall provide the administrators with the ability to add a new administrator into the system as long as it is added with the assigned username, password, and the type of document and document number. | Yes |
| RF25 | The system could identify if the account created belongs to someone from the EAFIT community to show the different discounts they have as long as they belong to the EAFIT community. | No |
| RF26 | The system shall provide the user with the ability to visualize new products and promotions, through a carousel in which you could move through it, as long as the user is in the home page in the news and promotions section. | Yes |
| RF27 | The system should provide the user with the ability to visualize all his personal information in a section called my account. | Yes |
| RF28 | The system shall provide the administrators with the ability to delete an existing product into the system as long as the user exists within the database. | Yes |
| RF29 | The system shall provide the administrators with the ability to add or delete a category and a subcategory into the system as long as the category or subcategory is not in the system. | Yes |
| RF30 | The system shall have a section, where it will redirect users to the WhatsApp of the Acentos library as long as the user the user decides to contact the library | Yes |

have a section, where it will redirect users to the WhatsApp of the accents library


# 2. Poster
![Infografia](https://github.com/Manuel220104/Integrative-Project-1/assets/140736786/656ec6bd-d032-4914-a50c-0ba632c531c6)



# 3. System design

## 3.1. Data Model
![Data model](https://github.com/Manuel220104/Integrative-Project-1/assets/140736786/fdf3eed3-bcd6-4e11-a626-f34eaf93ce04)



## 3.2. Implementation View
![Components model drawio](https://github.com/Manuel220104/Integrative-Project-1/assets/140736786/aa1f4c6e-b89a-4b0e-869b-7c299b6fb5ba)



## 3.3. Deployment View
![Deployment model drawio](https://github.com/Manuel220104/Integrative-Project-1/assets/140736786/c42a4bc8-db43-4766-9a2a-86c6afa6b153)



# 4. Usability analysis
Perform a usability analysis of the solution. Capture information of users interacting with the solution
and fill in the following table.


| Comment / Observation| Possible improvement action  | Improvement implementation (Yes/No) |
|-----------|-----------|-----------|
| Increase the size of the news panel on mobile | We can enlarge the height to enhance the visibility of the image, being cautious to avoid distortion and maintain an aesthetic presentation | Yes |
| Complete the "I Love It" page for users |  This function is currently in the implementation phase; users will be able to view products they have marked as favorites | Yes |
| Slow down the news transition speed|  We can extend the transition time between news items to allow users to better visualize them | Yes |
| Hide non-functional buttons |  It's true that some buttons, like the shopping cart, are non-functional. We can either remove or temporarily disable these buttons to improve the user experience | Yes |

# 5.Video
https://youtu.be/iyds_ZVCQVQ
