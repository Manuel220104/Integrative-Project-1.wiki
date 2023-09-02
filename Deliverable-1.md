# 1. Introduction 

## 1.1 Purpose 

The EAFIT university has a wonderful Library available to the community called Acentos, whose main function is to sell books and other materials with good discounts for the Eafitense community, . Still, the library does not have a system or application on the web or mobile, that allows interested users to consult the catalog of books and products that are available, much less can be purchased online and receive it once purchased in preferred address. To solve this problem, we seek to develop a web application that allows registered or anonymous users to check the availability of books or other products from the Acentos Bookstore, and it will also provide the possibility of purchasing products online through different means.

## 1.2 Scope

AcentosPage is a web application for the clients of the Acentos bookstore and all the people who are interested in a book. This system will enable users to view and consult about the catalog of the bookstore, it will also allow the purchase of books online, where the user can select the form of delivery, if it is in the physical store or receive preferred address. Our system will help customers save time and effort when they are looking for or buying a book, as well as attract new customers.
The web application will also enable the user to view the description, author, publisher, language and price of each book. In addition to this, the user will have the option of adding the products for which he is interested to a shopping cart, to later enter it, see the books that he selected and decide if he wishes to continue with the purchase. It is essential to mention that the accents bookstore not only sells books but this will be the first objective for development.

## 1.3 Product Overview 
### 1.3.1 Product perspective

The product perspective of the "AcentosPage" web application revolves around its function as an expanded digital representation of the Acentos bookstore. This application serves as a virtual platform, offering users the opportunity to interact with the array of offerings available at the bookstore. Functioning autonomously from the existing inventory management software, its focus is on facilitating users' seamless exploration and engagement with the diverse range of products present within the physical store.

Users, including those who choose to register within the system, can engage with the application in a manner reminiscent of navigating a traditional online bookstore. Upon entering the application, users encounter an intuitive interface designed to enable easy browsing through various book categories. These categories span a broad spectrum, encompassing subjects like music, art, technology, physics, mathematics, history, and more.

### 1.3.2 Product functions

The "AcentosPage" web application serves roles by catering to the needs of both customers and administrators

**Functions for Customers:**
- Account Creation and Management: Customers can create personal accounts on the platform, enabling them to save preferences.
- Intuitive Catalog Exploration: Customers can seamlessly explore the extensive catalog of the Acentos bookstore.
- Advanced Search Options: Customers can search for specific books using filters like title, author, category, etc.
- Comprehensive Book Details: Users can access detailed information about each book, including descriptions, authors, publishers, languages, and prices.
- Personalized Recommendations: The application offers book recommendations based on customers reading preferences and previous purchases.
- Virtual Shopping Cart: Customers can add selected items to their virtual shopping cart and review their choices before purchasing.
- Choice of Delivery Method: Customers can choose whether to have their purchases delivered to their preferred address or collected in-store.
- Effortless Purchasing: Customers can easily purchase books and other products online using various payment methods.

**Functions for Administrators:**
- Product Management: Administrators can add new products to the catalog, keeping it updated with the latest offerings. They can modify existing product listings to ensure accuracy and relevance. Items that are no longer available can be removed from the catalog.
- Administrative User Creation: Administrators can create and manage other administrative accounts, ensuring smooth application operation
- Order Management: Administrators can oversee and manage customer orders, ensuring a streamlined process from purchase to delivery

### 1.3.3 User characteristics

The users of the "AcentosPage" web application encompass a diverse range of individuals. They include students, professors, university staff, and anyone know Acentos library. Additionally, the application targets individuals who are book enthusiasts and have an interest in diverse topics such as music, art, technology, physics, mathematics, history, and more. The user base is not restricted by age, as people of all ages who enjoy reading are welcome. The application caters to who seek convenient access to a wide array of reading materials and other product that contain the library.

### 1.3.4 Limitations

The "AcentosPage" web application is designed with certain limitations in mind. One limitation involves the integration with the existing inventory management software used by the bookstore. While the application aims to provide users with real-time catalog information, it cannot directly sync with the current inventory system, thus requiring manual updates. Additionally, add payment methods might not be fully supported due to technical constraints or legal considerations. The scope of the project prioritizes the user experience of browsing and exploring the current catalog, potentially leading to some features, like advanced payment options, being addressed in future iterations.

## 1.4 Definitions  
- LIBRARY: a building, room, or organization that has a collection of books, documents, music, and sometimes things such as tools or artwork, for people to borrow, usually without payment
- BOOK: a written text that can be published in printed or electronic form
- CATALOGUE: a book with a list of all the goods that you can buy from a shop
- WEB PAGE: a page of information on the internet about a particular subject, that forms (a part of) a website
- E-COMMERCE: the business of buying and selling goods and services on the internet. E-commerce is short for electronic commerce
- DATABASE: a large amount of information stored in a computer system in such a way that it can be easily looked at or changed
- USER: someone who uses a product, machine, or service
- ADMINISTER: to control the operation or arrangement of something
- USER INTERFACE UI: the way in which the information on a computer, phone, etc. and instructions on how to use it are arranged on the screen and shown to the user
- USER EXPERIENCE UE: the experience of someone using a product, system, or service, for example whether he or she finds it enjoyable and easy to use
- RESPONSIVE WEB DESIGN RWD: is a design approach that addresses the range of devices and device sizes, enabling automatic adaption to the screen, whether the content is viewed on a tablet, phone, television, or watch
- SEARCH ENGINE OPTIMIZATION SEO: methods of making sure that the address of a website is shown near the top of the list of results of an internet search

### 2. References
> * LIBRARY - BOOK - CATALOGUE - WEB PAGE - E-COMMERCE - DATABASE - USER - ADMINISTER - USER INTERFACE UI - USER EXPERIENCE UE - SEARCH ENGINE OPTIMIZATION SEO| definition in the Cambridge English Dictionary. (n.d.). https://dictionary.cambridge.org/us/dictionary/english/library 

> * RESPONSIVE WEB DESIGN - MozDevNet. (n.d.). - Learn Web Development: MDN. Learn web development | MDN. https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design 

# 3. Specific requirements
## 3.1 External interfaces
Doesn't apply to our project

## 3.2 functions

* RF1: The system shall provide the users with the ability to create an Acentos account entering the name, surname, email, and password, you can also select if you belong to the EAFIT university, verifying that the email does exist, the password must have more than eight characters and if they selected that belong to the university of EAFIT, it will be verified that it belongs to the EAFIT community .

* RF2: After the user has created an account the system shall provide the users with the ability to log into the system using their email and password, which must match the information with which the user registered.

* RF3: The system shall provide the users with the ability to search products by their name, category, author, and ISBN verifying that it is well written and that it matches the name, the category, the author, or the ISBN.

* RF4: After the user has selected a product the system shall provide the user with the ability to visualize the information of each product like the name, description, author, publisher, language and price, verifying that the user has selected a product to be able to show all the information about it

* RF5: The system shall provide the users with the ability to check the availability of products which are in the catalog, as long as the product exist in the catalog.

* RF6: The system shall provide the users with the ability to select if they like a product or not by means of a button adding it to the products that the user likes, verifying that the button is on or off.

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

* RF26: The system shall provide the userwith the ability to visualize new products and promotions, through a carousel in which you could move through it, as long as the user is in the home page in the news and promotions section.


## 3.3 Usability Requirements

* UR1: The system should provide users with the ability to intuitively search for books by title, author, and category and find relevant results in no more than 10 seconds. 

* UR2: The ststem shall have the search bar located in a visible and accessible place on all pages to facilitate continuous search while browsing.

* UR3: The system should provide users with the ability to register a new account with an email and password, a process that should not take the user more than 5 minutes.

* UR4: The system should provide the users  with the ability to acces detailed information for each book, including images, descriptions, prices, and reviews, on a page that is easy to read and understand.

* UR5: The system should make users feel that the navigation and structure of the website are intuitive and easy to understand.

## 3.4 Performance requirements

* PR1: The system shall be able to simultaneously handle at least 1000 book searches, in a 1 minute period without significant degradation in response speed.

* PR2: The system shall have an average response time for searching for a book, which should be less than 2 seconds, even at times of high demand.

* PR3: The system shall be able to handle at least 300 concurrent users browsing and viewing products without experiencing noticeable page load delays.

* PR4: The system have an average time for a registered user to log into your account, which should not exceed 2 seconds.

* PR5: The system shall authenticate new users and display the custom home page, within 3 seconds of account creation.

## 3.5 Logical database requirements

* LDR1: The database shall store up-to-date information on the books available in inventory, including details such as title, author, category, description, price, and quantity in stock.

* LDR2: The database shall store the information of registered users, including names, email addresses, encrypted passwords and contact details.

* LDR3: The database shall temporarily hold each user's shopping cart information, including selected books and quantities, while the user navigates and makes changes to their selection.

* LDR4: The database shall store information about authors, categories and names of books to facilitate navigation and search for users by literary gender.

* LDR5: The database shall store book cover images and other multimedia content related to the products to display visually appealing in the application.

## 3.6 Design constraints

* DC1: The system design shall allow for scalability to handle an increase in the number of users and transactions as the user base grows.

* DC2: The system shall properly handle errors and exceptions, providing clear messages and guidance to users in case of problems.

* DC3: The system branding and visual design shall follow consistent design guidelines across all pages and elements, while maintaining a cohesive, professional appearance.

# 4. Video
> * INTRODUCTORY VIDEO ABOUT OUR PROJECT https://www.youtube.com/watch?v=C_35y6PD3-k&ab_channel=nicolastovar


# 5. Project management

> * OUR BACKLOG https://github.com/users/Manuel220104/projects/4
