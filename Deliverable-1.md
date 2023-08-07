# 1. Introduction 

## 1.1 Purpose 

The EAFIT university has a wonderful Library available to the community called Accentos, whose main function is to sell books and other materials with good discounts for the Eafitense community, but the Library does not have a system or application on the web or mobile , that allows interested users to consult the catalog of books and products that are available, much less can be purchased online and receive it once purchased in preferred address. To solve this problem, we seek to develop a web application which allows registered or anonymous users to check the availability of books or other products from the Accentos Bookstore, it will also provide the possibility of purchasing products online through different means.

## 1.2 Scope

AccentosPage is a web application for the clients of the Accentos bookstore and all the people who are interested in a book, this system will allow users to view and consult about the catalog of the bookstore, it will also allow the purchase of books online, where the user can select the form of delivery, if it is in the physical store or receive preferred address. Our system will help customers save time and effort when they are looking for or buying a book, as well as attract new customers.
The web application will also enable the user to view the description, author, publisher, language and price of each book. In addition to this, the user will have the option of adding the products for which he is interested to a shopping cart, to later enter it, see the books that he selected and decide if he wishes to continue with the purchase. It is important to mention that the accents bookstore not only sells books but this will be the first objective for development.

## 1.3 Product Overview 
### 1.3.1 Product perspective

The product perspective of the "AccentosPage" web application revolves around its function as an expanded digital representation of the Accentos bookstore. This application serves as a virtual platform, offering users the opportunity to interact with the array of offerings available at the bookstore. Functioning autonomously from the existing inventory management software, its focus is on facilitating users' seamless exploration and engagement with the diverse range of products present within the physical store.

Users, including those who choose to register within the system, can engage with the application in a manner reminiscent of navigating a traditional online bookstore. Upon entering the application, users encounter an intuitive interface designed to enable easy browsing through various book categories. These categories span a wide spectrum, encompassing subjects like music, art, technology, physics, mathematics, history, and more.

### 1.3.2 Product functions

The "AccentosPage" web application serves roles by catering to the needs of both customers and administrators. For customers, they can create accounts on the platform, facilitating streamlined purchasing, order tracking, and recommendations based on their reading preferences. The application presents an intuitive interface where they can effortlessly explore the extensive catalog of the Accentos bookstore. Users have the ability to search for specific books using criteria such as title, author, and category, facilitating a seamless browsing experience. They can delve into comprehensive book details, encompassing descriptions, authors, publishers, languages, and prices. This empowers users to make informed decisions before proceeding to add chosen items to their virtual shopping cart and proceed with their chosen payment method.

Moreover, the "AccentosPage" platform extends its functionality to administrators, granting them privileged access to oversee and manage the system's operations. Administrators are empowered to perform essential tasks such as adding new products, modifying existing listings, and removing items that are no longer available. This functionality ensures the accuracy and relevance of the catalog. Additionally, administrators possess the capability to create and manage other administrators, ensuring the seamless operation of the application. By providing these administrative controls, the "AccentosPage" web application enhances its usability and maintainability, contributing to a comprehensive and efficient online shopping experience for both customers and the administrative team.

### 1.3.3 User characteristics

### 1.3.4 Limitations
## 1.4 Definitions
# 2. References
# 3. Specific requirements
## 3.1 External interfaces
Does not apply to our project

## 3.2 functions

* RF1: The system shall provide the user with the ability to create an Acentos account entering the name, surname, email, and password, you can also select if you belong to the EAFIT university, verifying that the email does exist, the password must have more than 8 characters and if they selected that belong to the university of EAFIT the mail will be verified.

* RF2: After the user has created an account the system shall provide the user with the ability to log into the system using their email and password, which must match the information with which the user registered.

* RF3: The system shall provide the user with the ability to search products by their name, category, author, and ISBN verifying that it is well written and that it matches the name, the category, the author, or the ISBN.

* RF4: The system shall provide the user with the ability to check the availability of products which are in the catalog, as long as the product exist in the catalog.

* RF5: The system shall provide the user with the ability to qualify a product with a number of stars where the maximum satisfaction is 5 stars and the minimum is 1, as long as they have an account created.

* RF6: After the user has selected a product the system shall provide the user with the ability to select the amount you want to add to the shopping cart of the selected product, as long as the amount exist in the inventory.

* RF7: After the user has selected a product the system shall provide the user with the ability to select the amount you want to add to the shopping cart of the selected product, as long as the amount exist in the inventory.

* RF8: After the user has added all the products they want to the shopping cart and selected the shopping cart the system shall provide the user with the ability to see the information of all the products that have been added such as the name, the amount, the book cover, its price and the subtotal to pay,	as long as the user has added products to the shopping cart.

* RF9: After the user has selected the shopping cart the system shall provide the user with the ability to modify the number of products as long as the quantity is greater than one.

* RF10: After the user has selected the shopping cart the system could provide the user with the ability to select to continue with the purchase of the products, If the client is already registered in the system, they will be allowed to continue, otherwise they must create an account to continue with the payment process.

* RF11: After the user has selected to continue with the purchase of the products the system could provide the user with the ability to enter the personal information like the name, surname, email, phone number, document type and the document number, which must match the information with which user registered and that the document has more than 10 digits.

* RF12: After the user has selected to continue with the purchase of the products the system could provide the user with the ability to select the delivery type that would be, pick up at the store or have it sent, it will be verified that have selected some of the options to be able to continue with the purchase process.

* RF13: If the user selects the delivery type of have it sent the system could provide the user with the ability to enter the location 	entering the municipality, the city and the address where the order should be delivered, verifying that the municipality and the city coincide.

* RF14: After the user has selected to continue with the purchase of the products, entered the personal data and the delivery type, the system could provide the user with the ability to select the payment method, like PSE or Wompi, verifying that the user has selected a payment gateway.

* RF15: The system shall show all the recommended products by collecting the information about the most searched and best-selling products.

* RF16: The system shall show all the discounts available for each product as long as the product exist in the catalog.

* RF17: The system shall show the bestselling products as long as the product exist in the catalog.

* RF18: The system shall be connected with a database to catalog the information of the inventory, the registered users, and the administrators.

* RF19: The system shall have a shopping cart where the selected products will be cataloged as long as the product exist in the catalog.

* RF20: The system shall provide the administrator with the ability to see the most wanted products and best sellers	verifying the search of users and products sold.

* RF21: The system shall provide the administrator with the ability to add a new product into the system,	as long as it is added with its respective description and the available quantity.

* RF22: The system shall provide the administrator with the ability to modify an existing product where they can modify the characteristics of the product such as its name, quantities, book cover, price, author, description and the RSBN.

* RF23: The system shall provide the administrator with the ability to add a new administrator into the system as long as it is added with the assigned username, password, and the type of document and document number.

* RF24: The system could identify if the account created belongs to someone from the EAFIT community to show the different discounts they have as long as they belong to the EAFIT community.


## 3.3 Usability Requirements
## 3.4 Performance requirements

https://eafit-my.sharepoint.com/:x:/g/personal/marangog3_eafit_edu_co/ERdHB16U6gRFjqpL1I1GCTIB7MhaCKDjsgdRqwCQB0OOyg?e=Zmoe7L

## 3.5 Logical database requirements
## 3.6 Design constraints

# 4. Video


# 5. Project management

