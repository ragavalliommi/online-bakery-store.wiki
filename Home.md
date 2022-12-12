<h1> Final Iteration </h1>

<h3> OBS Requirements </h3>

Users can buy bakery items from the online bakery store. To make a purchase, first time users should be able to sign up and create an account. Once the account is created the user should be allowed to login to the web application. Existing users can directly login with their credentials. 
 
A search option should be available to users, allowing them to look for products. Users must be able to select a product and view detailed information which includes the product type and its price. Users should be able to add/delete one or more products to the cart and perform the checkout process. The final price should be displayed to the user during the checkout process. The users should also be able to select a delivery mode (i.e. Delivery or pickup) during checkout and make the payment. Upon checkout completion, the system must add the order details to the user’s order history. The user should be able to access their order history from their profile.


<h3> System Type and Architectural Design</h3>


<img width="800" alt="Screen Shot 2022-12-02 at 8 47 59 PM" src="https://user-images.githubusercontent.com/17692244/205418914-c886b505-4b22-43c9-937d-5a6f1d14b2f3.png">

<h6> Figure 1: System Type and Architectural Design </h6>


<h3>Design specifications</h3>

<h4>List of Functional Requirements</h4>
10- highest priority  


| R#  | Description                                                                              | Priority# |
| --- | ---------------------------------------------------------------------------------------- | --------- |
| R1  | The Online Bakery Store system (OBS) must allow user to sign up                          | 10        |
| R2  | The OBS system must allow user to login                                                  | 9         |
| R3  | The OBS system shall allow user to search for products using product name (cake, pastry) | 8         |
| R4  | The OBS system shall allow user to remove items from the cart                            | 1         |
| R5  | The OBS system shall allow user to add one or more items to cart                         | 6         |
| R6  | The OBS system shall allow user to view details (photo, price) of a product              | 7         |
| R7  | The OBS system shall allow users to pay by card during checkout                          | 5         |
| R8  | The OBS system shall allow users to select Pickup or Shipping option during checkout     | 2         |
| R9  | The OBS system shall allow users to see past orders                                      | 3         |
| R10 | The OBS system shall allow users to view the cart and checkout                           | 4         |


<h4>List of Non-Functional Requirements </h4>

| NR# | Description                                                                                              | Traceability#                           |
| --- | -------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| NR1 | The OBS system shall display search results within 2 seconds.                                            | R3                                      |
| NR2 | The OBS system shall use encryption to save user’s passwords in Database.                                | R1, R2                                  |
| NR3 | The OBS system shall have a small learning curve for the best possible degree of usability for the user. | R1, R2, R3, R4, R5, R6, R7, R8, R9, R10 |
| NR4 | The OBS system shall respond quickly for the user actions in less than 2 seconds.                        | R1, R2, R3, R4, R5, R6, R7, R8, R9, R10 |
| NR5 | The OBS system shall display a 2D image of the items.                                                    | R3, R6                                  |


<h4>Critical design issues, constraints, limitations</h4>

| C# | Description                                                                                                                         |
| -- | ----------------------------------------------------------------------------------------------------------------------------------- |
| C1 | Time is the major constraint here. Developers may not be able to devote more than 5-6 hours a week due to having a hectic schedule. |
| C2 | The application will not provide recommendation to users based on the browsing history                                              |
| C3 | The application cannot verify user information such as email, credit card details, address                                          |
| C4 | The application cannot be used by a bakery franchise with multiple locations                                                        |                                                       

<h3> Domain Model </h3>

Brainstorming and classification results:

* C - Class
* A - Attribute
* V - Value
* AS - Association

| Brainstorming List       | Classification result |
| ------------------------ | --------------------- |
| User                     | (C)                   |
| Purchase                 | (AS)                  |
| Bakery Item              | (C)                   |
| Sign up                  | (AS)                  |
| Login                    | (AS)                  |
| Search                   | (AS)                  |
| Select                   | (AS)                  |
| Bakery Item Name         | (A)                   |
| Description              | (A)                   |
| Shopping Cart            | (C)                   |
| Checkout                 | (AS)                  |
| Price                    | (A)                   |
| History                  | (C)                   |
| alpha-numeric –length 5  | (V)                   |
| One or more Bakery items | (V)                   |
| Add (user to cart)       | (AS)                  |
| Order                    | (C)                   |
| Payment                  | (C)                   |


<h4>  Domain model Diagram </h4>
<img width="900" alt="Domain model Diagram" src="https://user-images.githubusercontent.com/17692244/205419125-02710d17-5a19-4665-bcaa-6cbb4e4dff43.png">

<h6> Figure 2: Domain model Diagram </h6>

<h3> Usecase Model </h3>

**Abstract usecase with unique id** : **UC1. Registering a user**

**High level usecase:**

* **TUCBW** : TUCBW the user clicking on the create an account button on the Login page.

* **TUCEW** : TUCEW the user sees an "User Successfully registered" message

**Expanded Usecase:**

**UC1. Register user** <br>
**Precondition** : The user must be at the login page and the OBS system must be up and running 
| Actor: User                                                                                          | System: OBS                                                                                |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
|                                                                                                      | 0\.     The system displays the Login page                                                 |
| 1\.     TUCBW User clicks on the create an account button on the Login page.                         | 2\.     The system displays the registration page for the user to enter details            |
| 3\.     The user enters required information in the register page and clicks on the register button. | \*4.    The system will register the user and show a message upon successful registration. |
| 5\.     TUCEW the user sees an “account successfully created” message                                |  |

                                                                                          
**Postcondition:** The user will be able to create an account in OBS system using the create an account link and see a success message

**Non-trivial step(s) of above expanded usecase (UC1. Register user):**

4. The system will register the user and show a message upon successful registration.



<img width="600" alt="Usecase model" src="https://user-images.githubusercontent.com/17692244/205416473-e6da5ce7-703d-4072-9c5f-4443e755598b.png">

<h6> Figure 3: NonTrivial Step for UC1 </h6>

GRASP patterns:

1.  Controller Pattern: RegisterController uses the Controller pattern as it handles the incoming request from UserRegister.jsp and handles it based on the call i.e GET and POST. For GET call it renders the Register page. For POST call it validates and redirects to a confirmation page letting the user know if registration was successful or not.

2.  Indirection Pattern: RegistrationController implies an Indirection pattern, once the registration task is successful, the controller navigates to a different page called LoginGUI.jsp and lets that page handle navigation henceforth and prevents direct connections with the UIs it is associated with like LoginGUI.jsp

3.  Low Coupling and High Cohesion: RegisterController maintains the sole responsibility of handling register operations and decouples other operations resulting in low coupling and high cohesion.

4.  Pure Fabrication: DbManager has the sole responsibility of communicating with the database and does handle any other responsibilities. Hence it provides low coupling and high cohesion.

GOF patterns:

1.  Singleton Pattern: A single instance of DbManagerImpl is created so that multiple db connections are not created.

2.  Mediator Pattern: RegisterController incorporates the Mediator pattern as it serves as a mediator between UserRegister GUI and DbManager.

3.  Handling Failures → Throwing Exceptions: RegisterController handles errors gracefully by logging high exceptions like ServletException, IOException to the user and logging appropriate messages on the console.

4.  Builder Pattern: Creation of User object in the DbManager follows a Builder pattern.

5.  Bridge Pattern: DbManager is implemented using Bridge pattern to enable support for other databases in the future by providing low coupling and high cohesion.
<br><br><br>

**Abstract usecase with unique id** : **UC2. Login**

**High level usecase:**

* **TUCBW** : TUCBW the user enters email and password on the login page.

* **TUCEW** : TUCEW the user seeing the homepage where the list of bakery items

**Expanded Usecase:**

**UC2. Login** <br>
**Precondition** : The user must be a registered user and the user must be at the login page
 
| Actor: User                                                                                                                                                              | System: OBS                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|                                                                                                                                                                          | 0.     The system displays the Login page                                                                                                                                                                       |
| 1\.     TUCBW the user enters email and password on login page and click login button                                                                                    | \*2.     The system authenticates the user, <br>a. If the authentication is successful, the system allows the user to login. <br>b. If the authentication fails, system displays the message that the login is denied |
| 3\.     TUCEW the user sees<br>a. homepage where the list of items is displayed if authentication is successful.<br> b. “Login denied” message if the authentication fails. |                                                                                                                                                                                                                 |
                       
**Postcondition:** The user will be able to login into OBS web portal

**Non-trivial step(s) of above expanded usecase (UC2. Login):**

2. The system authenticates the user <br>
a. if the authentication is successful, the system allows the user to login. <br>
b. If the authentication fails, system displays the message that the login is denied

<img width="600" alt="Usecase model" src="https://user-images.githubusercontent.com/17692244/205416472-3b392d24-0139-4c36-923f-b069b4ef59d9.png">

<h6> Figure 4: NonTrivial Step for UC2 </h6>

GRASP patterns:

1.  Controller Pattern:LoginController uses the Controller pattern as it handles the incoming requests and handles it based on the call i.e GET and POST. For GET call it renders the Login page. For POST call it validates and redirects to a confirmation page letting the user know if login was successful or not.

2.  Low Coupling and High Cohesion:LoginController maintains the sole responsibility of handling login operations and decouples other operations resulting in low coupling and high cohesion.

3.  Expert Pattern:The User model has all the information required to verify user so we place the verify method inside the User model.

4.  Indirection Pattern:LoginController implies an Indirection pattern, once the registration task is successful, the controller navigates to a different page called LoginGUI.jsp and lets that page handle navigation henceforth and prevents direct connections with the UIs it is associated with like UserRegister.jsp and LoginGUI.jsp

5.  Pure Fabrication:DbManager has the sole responsibility of communicating with the database and does handle any other responsibilities. Hence it provides low coupling and high cohesion.

GOF patterns:

1.  Singleton Pattern:A single instance of DbManagerImpl is created so that multiple db connections are not created.

2.  Mediator Pattern:LoginController incorporates the Mediator pattern as it serves as a mediator between Login GUI and DbManager.

3.  Bridge Pattern:DbManager is implemented using Bridge pattern to enable support for other databases in the future by providing low coupling and high cohesion.

4.  Builder Pattern:Creation of User object in the DbManager follows a Builder pattern.

5.  Handling Failures → Throwing Exceptions:LoginController handles errors gracefully by logging high level exceptions like ServletException, IOException to the user and logging appropriate messages on the console.
<br><br><br>

**Abstract usecase with unique id** : **UC3. Search Bakery Items**

**High level usecase:**

* **TUCBW** : TUCBW the user clicks on the search bar on the welcome page.

* **TUCEW** : TUCEW the user sees images of items along with the descriptions or “No matching item available” message


**Expanded Usecase:**

**UC3. Search Bakery Items** <br>
**Precondition** : The user should be logged in to the OBS system
 
| Actor: User                                                                                            | System: OBS                                                                                               |
| ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
|                                                                                                        | 0\.     The system displays the search bar on the home page                                               |
| 1\.     The user enters search query based on the product name in the search box                       | \*2.     The system will perform a query based on the entered information (search string) in its database |
| 3\.     TUCEW the user sees bakery items and the photos of items if there is match in the OBS database or  when the user sees no results if there are no results for the entered search query.              |
                                                                                          
**Postcondition:** The user will be able to see the search results on the homepage

**Non-trivial step(s) of above expanded usecase (UC3. Search Bakery Items):**

2. The system will perform a query based on the entered information (search string) in its database


<img width="600" alt="Usecase model" src="https://user-images.githubusercontent.com/17692244/205416470-96753139-cbbc-4847-924f-207361df8917.png">

<h6> Figure 5: NonTrivial Step for UC3 </h6>

GRASP patterns:

1.  Controller Design pattern:SearchController uses the Controller pattern as it called from the HomePage and handles the incoming POST request. For POST call it validates the search query and user credentials and returns the matched BakeryItems based on the Search Query.

2.  Indirection pattern:SearchController implies an Indirection pattern, once the Search task is successful, the controller navigates to a different page called HomePage.jsp and lets that page handle navigation henceforth.

3.  Information Expert pattern:The Class BakeryItem in the design implements the Information Expert pattern which provides separation of concerns by decoupling the SearchController class and helps the design to achieve high cohesion and low coupling. As the BakeryItem class has all the required information to create a new BakeryItem object, we place create() method inside the BakeryItem class.

4.  Creator pattern:The class SearchController in the design implements the creator pattern which shows the aggregation association with the Product class, i.e. SearchController is the container and the BakeryItem is the contained object. The creator pattern results in low coupling and better software reusability.

5.  Low coupling and High cohesion:The class DbManager in the design implements the low coupling and high cohesion pattern. 

6.  Pure Fabrication:DbManager has the sole responsibility of communicating with the database and does handle any other responsibilities. Hence it provides low coupling and high cohesion.

GOF patterns:

1.  Singleton Pattern: A single instance of DbManagerImpl is created so that multiple DB connections are not created.

2.  Mediator Pattern:SearchController incorporates the Mediator pattern as it serves as a mediator between Login GUI and DbManager.

3.  Bridge Pattern:DbManager is implemented using Bridge pattern to enable support for other databases in the future by providing low coupling and high cohesion.

4.  Facade Pattern:Return bakery items Inside ArrayList(). SearchController just calls search items and all the validation and processing is handled by DbManager and have no association with SearchController.

5.  Handling Failures → Throwing Exceptions:LoginController handles errors gracefully by logging high level exceptions like ServletException, IOException to the user and logging appropriate messages on the console.

<br><br><br>

**Abstract usecase with unique id** : **UC4. View Item details**

**High level usecase:**

* **TUCBW** : TUCBW the user clicks on the name or photo of the item

* **TUCEW** : TUCEW the user sees the short description and other relevant details of the item


**Expanded Usecase:**

**UC4. View item details** <br>
**Precondition** : The user should be logged in to the OBS system
 
| Actor: User                                                                                             | System: OBS                                                                                                   |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
|                                                                                                         | 0.     The system displays the homepage or the search results                                                 |
| 1\.     TUCBW the user clicks on the name or photo of the item from the search results or the home page | \*2.     The system returns the short description of the item and other relevant data such as Price, and size |
| 3\.     TUCEW the user sees the short description and other relevant details of the bakery item         |                                                                                                               |

                                                                                          
**Postcondition:** The user will be able to view the details of the items

**Non-trivial step(s) of above expanded usecase (UC4. View item details):**

2. The system returns the short description of the item and other relevant data such as Price, and size

<img width="600" alt="Usecase model" src="https://user-images.githubusercontent.com/17692244/205416468-23ac4bec-62c8-47bb-ad5f-b1c197fcc402.png">

<h6> Figure 6: NonTrivial Step for UC4 </h6>

GRASP patterns:

1.  Controller Pattern:ViewController uses the Controller pattern as it is called from the HomePage and handles the incoming GET request. It returns the Item details upon opening the item.

2.  Information Expert Pattern:The Class BakeryItem in the design implements the Information Expert pattern which provides separation of concerns by decoupling the ViewController class and helps the design to achieve high cohesion and low coupling. As the BakeryItem class has all the required information to create a new BakeryItem object, we place the create() method inside the BakeryItem class.

3.  Low coupling and High cohesion:The class DbManager in the design implements the low coupling and high cohesion pattern. The DbManager decouples the controller from the database.

4.  Pure Fabrication:DbManager has the sole responsibility of communicating with the database and does handle any other responsibilities. Hence it provides low coupling and high cohesion.

GOF patterns:

1.  Singleton Pattern: A single instance of DbManagerImpl is created so that multiple DB connections are not created.

2.  Mediator Pattern:ViewController incorporates the Mediator pattern as it serves as a mediator between HomePage GUI and DbManager.

3.  Bridge Pattern:DbManager is implemented using Bridge pattern to enable support for other databases in the future by providing low coupling and high cohesion.

4.  Handling Failures → Throwing Exceptions:ViewController handles errors gracefully by logging high level exceptions like ServletException, IOException to the user and logging appropriate messages on the console.

<br><br><br>
**Abstract usecase with unique id** : **UC5. Add to Cart**

**High level usecase:**

* **TUCBW** : TUCBW the user will add one or more items to the shopping cart

* **TUCEW** : TUCEW the user will see the item in the user’s cart


**Expanded Usecase:**

**UC5. Add to Cart** <br>
**Precondition** : The user must have logged in to the OBS system and selected an item to view
 
| Actor: User                                                                 | System: OBS                                                                                                                               |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
|                                                                             | 0.     System displays View item Page                                                                                                     |
| 1\.     TUCBW the user select the quantity and click on add to cart button  | \*2.     The system will add the item to the user’s shopping cart and will display the list of items in the cart and the total cart value |
| 3\. TUEW the user sees the cart page with the item added to the user’s cart |                                                                                                                                           |

                                                                                          
**Postcondition:** The item will be added to the user’s cart

**Non-trivial step(s) of above expanded usecase (UC5. Add to Cart):**

2. The system will add the item to the user’s shopping cart and will display the list of items in the cart and the total cart value.

<img width="600" alt="Usecase model" src="https://user-images.githubusercontent.com/17692244/205416467-2bacf08c-fb59-4bf3-b0cb-b2b4fcb40672.png">

<h6> Figure 7: NonTrivial Step for UC5 </h6>

GRASP patterns:

1.  Controller Pattern:CartController uses the Controller pattern as it is called from the ViewItemDetails page and handles the incoming GET and POST request. It makes POST calls to add item to cart.

2.  Information Expert Pattern: The Classes BakeryItem, CartItem and Cart in the design implements the Information Expert pattern which provides separation of concerns by decoupling the CartController class and helps the design to achieve high cohesion and low coupling. As the BakeryItem, CartItem and Cart classes have all the required information to create new objects, we place create() method inside the respective classes.

3.  Indirection Pattern:CartController implies an Indirection pattern, once the Add to cart task is successful, the controller navigates to a different page Cart.jsp and lets that page handle navigation henceforth.

4.  Pure Fabrication:DbManager has the sole responsibility of communicating with the database and does handle any other responsibilities. Hence it provides low coupling and high cohesion.


GOF patterns:

1.  Singleton Pattern:A single instance of DbManagerImpl is created so that multiple DB connections are not created.

2.  Observer Pattern:Cart Item acts like an observer, so whenever Cart gets updated with a new item, its value is updated.

3.  Bridge Pattern:DbManager is implemented using the Bridge pattern to enable support for other databases in the future by providing low coupling and high cohesion.

4.  Mediator Pattern:CartController incorporates the Mediator pattern as it serves as a mediator between Cart GUI and DbManager.

5.  Handling Failures → Throwing Exceptions: CartController handles errors gracefully by logging high level exceptions like ServletException, IOException to the user and logging appropriate messages on the console.

<br><br><br>
**Abstract usecase with unique id** : **UC6. Remove from Cart**

**High level usecase:**

* **TUCBW** : TUCBW the user will deletes one or more items to the shopping cart

* **TUCEW** : TUCEW the user will see the updated cart


**Expanded Usecase:**

**UC6. Remove from Cart** <br>
**Precondition** : The user must have logged in to the OBS system and have at least one item in the cart
 
| Actor: User                                                                  | System: OBS                                                   |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------- |
|                                                                              | 0.     System displays the cart page                          |
| 1\.     TUCBW the user clicks on the delete button for an item in the cart   | \*2.     The system will remove the item from the user’s cart |
| 3\. TUEW the user sees the updated cart page with the selected item removed. |                                                               |

                                                                                          
**Postcondition:** The item will be removed from the user’s cart

**Non-trivial step(s) of above expanded usecase (UC6. Remove from Cart):**

2. The system will remove the item from the user’s cart


<img width="600" alt="Usecase model" src="https://user-images.githubusercontent.com/17692244/205416466-95c7c2c2-2b58-42f2-b949-0d462d49ec3d.png">

<h6> Figure 8: NonTrivial Step for UC6 </h6>

GRASP patterns:

1.  Controller Pattern: CartController uses the Controller pattern as it is called from the ViewItemDetails page and handles the incoming GET and POST request. It makes POST calls to remove item to cart.

2.  Information Expert Pattern: The Classes BakeryItem, CartItem and Cart in the design implements the Information Expert pattern which provides separation of concerns by decoupling the CartController class and helps the design to achieve high cohesion and low coupling. As the BakeryItem, CartItem and Cart classes have all the required information to create a new objects, we place create() method inside the respective classes.

3.  Indirection Pattern: CartController implies an Indirection pattern, once the Remove from cart task is successful, the controller navigates to a page Cart GUI and lets that page handle navigation henceforth.

4.  Pure Fabrication: DbManager has the sole responsibility of communicating with the database and does handle any other responsibilities. Hence it provides low coupling and high cohesion.

GOF patterns:

1.  Singleton Pattern: A single instance of DbManagerImpl is created so that multiple DB connections are not created.

2.  Observer Pattern: Cart Item acts like an observer, so whenever Cart gets updated with a new item, its value is updated.

3.  Bridge Pattern: DbManager is implemented using the Bridge pattern to enable support for other databases in the future by providing low coupling and high cohesion.

4.  Mediator Pattern: CartController incorporates the Mediator pattern as it serves as a mediator between Cart GUI and DbManager.

5.  Handling Failures → Throwing Exceptions: CartController handles errors gracefully by logging high level exceptions like ServletException, IOException to the user and logging appropriate messages on the console.

<br><br><br>
**Abstract usecase with unique id** : **UC7. Place order**

**High level usecase:**

* **TUCBW** : TUCBW the user has added one or more items to the shopping cart

* **TUCEW** : TUCEW the user will see a order successful message


**Expanded Usecase:**

**UC7. Place order** <br>
**Precondition** : The user must have logged in to the OBS system and selected an item to view
 
| Actor: User                                                                  | System: OBS                                                                                   |
| ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
|                                                                              | 0.     System displays shopping cart                                                          |
| 1\.     The user clicks on checkout button                                   | 2\.     The system displays a page to enter the payment details and total value for the order |
| 3\.     The user enters the payment details and clicks on place order button | \*4.  The system adds the order to user’s order history                                       |
| 5.  TUCEW the user seeing order successful message                           |                                                                                               |
                                                                                          
**Postcondition:** The user will have placed the order

**Non-trivial step(s) of above expanded usecase (UC7. Place order):**

4.  The system processes the payment and adds the ordered/purchased items to user’s order history

<img width="600" alt="Usecase model" src="https://user-images.githubusercontent.com/17692244/205416465-29be2fa4-8f1b-4d60-bcf2-386899a81c9b.png">

<h6> Figure 9: NonTrivial Step for UC7 </h6>

GRASP patterns:

1.  Controller Pattern: CheckoutController uses the Controller pattern as it is called from the Checkout page and handles the incoming GET and POST requests. It makes POST calls place order and then incorporates a GET call to render the Order Confirmation page.

2.  Information Expert Pattern: The Classes BakeryItem, CartItem,Cart and Order in the design implements the Information Expert pattern which provides separation of concerns by decoupling the CheckoutController class and helps the design to achieve high cohesion and low coupling. As the BakeryItem, CartItem, Cart, Order classes have all the required information to create new objects, we place create() method inside the respective classes.

3.  Pure Fabrication: DbManager has the sole responsibility of communicating with the database and does handle any other responsibilities. Hence it provides low coupling and high cohesion.

GOF patterns:

1.  Singleton Pattern: A single instance of DbManagerImpl is created so that multiple DB connections are not created.

2.  Bridge Pattern: DbManager is implemented using the Bridge pattern to enable support for other databases in the future by providing low coupling and high cohesion.

3.  Mediator Pattern: CheckoutController incorporates the Mediator pattern as it serves as a mediator between Checkout GUI and DbManager.

4.  Handling Failures → Throwing Exceptions: CheckoutController handles errors gracefully by logging high level exceptions like ServletException, IOException to the user and logging appropriate messages on the console.

<br><br><br>
**Abstract usecase with unique id** : **UC8. View Order History**

**High level usecase:**

* **TUCBW** : TUCBW the user will click on the “Order History” button

* **TUCEW** : TUCEW the user will see the order item details


**Expanded Usecase:**

**UC8. View Order History** <br>
**Precondition** : The user must have logged in to the OBS system
 
| Actor: User                                                                                          | System: OBS                                                              |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
|                                                                                                      | 0.     The system displays the main GUI page                             |
| 1\.     TUCBW the user will click on the “Order History” icon                                        | \*2.     The system will display the user’s order history on the webpage |
| 3\.     The user will click on the “View Detail” button against an order in the user’s order history | \*4.     The system will open the order details                          |
| 5\.     TUCEW the user will see the order details page                                               |                                                                          |
                                                                                          
**Postcondition:** The user will be able to view the order history and details

**Non-trivial step(s) of above expanded usecase (UC8. View Order History):**

2. The system will display the user’s order history on the webpage <br>
4. The system will open the order detail

<img width="600" alt="Usecase model" src="https://user-images.githubusercontent.com/17692244/205416464-6dfbeb95-f6d8-4b27-82ca-2fd74185fcf6.png">

<h6> Figure 10: NonTrivial Step 2 for UC8 </h6>



<img width="600" alt="Usecase model" src="https://user-images.githubusercontent.com/17692244/205416462-e9ad91f7-7fec-47c5-bb07-3d435adeb3ab.png">

<h6> Figure 11: NonTrivial Step 4 for UC8 </h6>

GRASP patterns:

1.  Controller Pattern: OrderHistoryController uses the Controller pattern as it is called from the Homepage GUI and handles the incoming GET. It makes GET calls to retrieve order history.

2.  Information Expert Pattern: The Classes BakeryItem, CartItem,Cart and Order in the design implements the Information Expert pattern which provides separation of concerns by decoupling the CheckoutController class and helps the design to achieve high cohesion and low coupling. As the BakeryItem, CartItem, Cart, Order classes have all the required information to create a new objects, we place create() method inside the respective classes.

3.  Pure Fabrication: DbManager has the sole responsibility of communicating with the database and does handle any other responsibilities. Hence it provides low coupling and high cohesion.

GOF patterns:

1.  Singleton Pattern: A single instance of DbManagerImpl is created so that multiple DB connections are not created.

2.  Bridge Pattern: DbManager is implemented using the Bridge pattern to enable support for other databases in the future by providing low coupling and high cohesion.

3.  Mediator Pattern: OrderHistoryController incorporates the Mediator pattern as it serves as a mediator between Homepage GUI and DbManager, Order Detail GUI and DbManager, Order History and DbManager.

4.  Handling Failures → Throwing Exceptions: OrderHistory handles errors gracefully by logging high level exceptions like ServletException, IOException to the user and logging appropriate messages on the console.
<br><br><br>


<img width="350" alt="Usecase model" src="https://user-images.githubusercontent.com/17692244/205414179-0c8181ba-29a4-464a-a197-6e7eb60153e7.png">


<h6> Figure 12: Usecase Diagram </h6>





<h3> Requirement-Usecase Traceability Matrix </h3>

| Requirement ID | Requirement Priority | UC1 | UC2 | UC3 | UC4 | UC5 | UC6 | UC7 | UC8 |
| -------------- | -------------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| R1             | 10                   | X   | \-  | \-  | \-  | \-  | \-  | \-  | \-  |
| R2             | 9                    | X   | X   | \-  | \-  | \-  | \-  | \-  | \-  |
| R3             | 8                    | \-  | \-  | X   | \-  | \-  | \-  | \-  | \-  |
| R4             | 1                    | \-  | \-  | \-  | \-  | \-  | X   | \-  | \-  |
| R5             | 6                    | \-  | \-  | \-  | \-  | X   | \-  | \-  | \-  |
| R6             | 7                    | \-  | \-  | \-  | X   | \-  | \-  | \-  | \-  |
| R7             | 5                    | \-  | \-  | \-  | \-  | \-  | \-  | X   | \-  |
| R8             | 2                    | \-  | \-  | \-  | \-  | \-  | \-  | X   | \-  |
| R9             | 3                    | \-  | \-  | \-  | \-  | \-  | \-  | \-  | X   |
| R10            | 4                    | \-  | \-  | \-  | \-  | \-  | \-  | X   | \-  |
|                | Usecase Score:       | 19  | 9   | 8   | 7   | 6   | 1   | 11  | 3   |

<h3>Design Class Diagram</h3>

<img width="700" alt="Usecase model" src="https://user-images.githubusercontent.com/17692244/205423218-89377262-d90a-47a9-ac54-64392a66874e.png">

<h6> Figure 13: Design Class Diagram </h6>

<h3>List of Class and Methods</h3>

| Class                  | Methods                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RegisterController     | registerUser(String, String, String, String, String): boolean                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| LoginController        | validateUser(String, String): boolean                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| HomePageController     | retrieveAllBakeryItems() : List<BakeryItem>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| SearchController       | searchItems(String) : List<BakeryItem>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ViewController         | getItemDetails(Integer) : BakeryItem                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| OrderHistoryController | getOrderHistoryDetails(String) : List<Order> <br>getOrderDetails(String, String) : Cart                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| CheckoutController     | getUserDetails(String) : User <br>getShoppingCart(String) : Cart <br>placeOrderMain(String, String, String) : void                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| DbManagerImpl          | DbManagerImpl() <br>getInstance() : DbManagerImpl <br>establishDatabaseConnection() : void <br>getConnection() : Connection <br>setConnection(Connection) : void <br>registerUser(String,String, String, String , String) : boolean <br>getUser(String, String) : User <br>searchItems(String) : List<BakeryItem> <br>getUserByID(String) : User <br>getItem(int) : BakeryItem <br>getAllBakeryData() : List<BakeryItem> <br>getCart(String) : Cart <br>addToCart(String, String, String) : boolean <br>deleteItemFromCart(String, String) : boolean <br>clearUserCart(String) : boolean <br>getOrderNumber() : int <br>insertOrder(Order) : boolean <br>getOrderHistory(String) : List<Order> <br>getCart(String, String) : Cart <br>getPaymentID(String) : int |
| User                   | User() <br>User(String) <br>User(String, String, String, String) <br>User(String, String, String, String, String) <br>getUserID() : String <br>setUserID(String) : void <br>getUserName() : String <br>setUserName(String) : void <br>getEmail() : String <br>setEmail(String) : void <br>getPassword() : String <br>setPassword(String) : void <br>getDeliveryAddress(): String <br>setDeliveryAddress(String) : void <br>getPhone() : String <br>setPhone(String) : void <br>verify(String) : boolean                                                                                                                                                                                                                                                 |
| BakeryItem             | BakeryItem(int, String, String, String, String, float) <br>BakeryItem(int, String, String, float) <br>BakeryItem(int) <br>getBakeryItemId(): int <br>setBakeryItemId(int) : void <br>getDescription(): String <br>setDescription(String) : void <br>getImageURL() : String <br>setImageURL(String) : void <br>getItemName() : String <br>setItemName(String) : void <br>getItemSize() : String <br>setItemSize(String) : void <br>getPrice() : float <br>setPrice(float) : void                                                                                                                                                                                                                                                                  |
| Cart                   | Cart() <br>Cart(float, ArrayList<CartItem>) <br>getCartValue() : float <br>setCartValue(float) : void <br>getCartItems() : ArrayList<CartItem> <br>setCartItems(ArrayList<CartItem>) : void <br>addItem(CartItem) : boolean <br>removeItem(CartItem) : boolean                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| CartItem               | CartItem() <br>CartItem(BakeryItem, int) <br>getItemQty() : int <br>setBakeryItem(BakeryItem) : void <br>setItemQty(int) : void <br>getBakeryItem() : BakeryItem                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Order                  | Order() <br> Order(int, float, String, String) <br>getOrderId() : int <br>setOrderId(int) : void <br>getUserId() : String <br>setUserId(String) : void <br>getBakeryItemId() : int <br>setBakeryItemId(int) : void <br>getPaymentId() : int <br>setPaymentId(int) : void <br>getQuantity() : int <br>setQuantity(int) : void <br>getAmount() : float <br>setAmount(float) : void <br>getDeliveryMode() : String <br>setDeliveryMode(String) : void <br>getOrderDate() : String <br>setOrderDate(String) : void                                                                                                                                                                                                                                              |


Associations

-   RegisterController and DbManagerImpl

-   LoginController and DbManagerImpl

-   HomePageController and DbManagerImpl

-   SearchController and DbManagerImpl

-   CartController and DbManagerImpl

-   ViewController and DbManagerImpl

-   OrderHistoryController and DbManagerImpl

-   CheckoutController and DbManagerImpl

Aggregation

-   Cart and CartItem

-   CartItem and BakeryItem

Dependency

-   DbManagerImpl and User

-   DbManagerImpl and BakeryItem

-   DbManagerImpl and Cart

-   DbManagerImpl and CartItem

-   DbManagerImpl and Order

DbManagerImpl class implements the DbManager interface.

<h3>Testing</h3>

We have written Junit test cases for model classes and controller classes. Testing frameworks used are:

-   Mockito

-   JUnit

-   JUnit Coverage Runner

<img width="600" alt="Screen Shot 2022-12-02 at 9 41 11 PM" src="https://user-images.githubusercontent.com/17692244/205421009-bc434bb0-f057-4cdb-94ef-d5c761eff35a.png">

<h6> Figure 14: Branch Coverage </h6>

<br>
<img width="600" alt="Screen Shot 2022-12-02 at 9 41 35 PM" src="https://user-images.githubusercontent.com/17692244/205421012-21771914-99f7-4943-a9fb-840ded83d5d9.png">

<h6> Figure 15: Instruction Coverage </h6>






