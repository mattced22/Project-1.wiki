# Unhinged Energy
Website: https://storage.googleapis.com/project_1_mc/index.html

## Application Architecture
This is a client-side storefront built using React, Vite, JavaScript, CSS, and Bootstrap 5. The main App.jsx component controls which view is currently displayed and also stores shared information such as the shopping cart. The information for the products were stores in products.json. ProductList uses .map() to create a ProductCard for each product. When a product is selected by the user the applicalation then displays ProductDetailView. The user now has more information on the product, select drink options, quantity, and then add the product to their shopping cart.

## Components
App.jsx – controls the main application views and shared cart state.
Navbar.jsx – provides navigation between Home, Shop, Account, and Cart, becomes dropdown menu on mobile displays.
HomeView.jsx – displays the home page and featured products.
ShopView.jsx – displays the store page with available products.
ProductList.jsx – uses .map() to display multiple products.
ProductCard.jsx – displays the information for an individual product.
ProductDetailView.jsx – displays detailed product information and allows users to select product options and quantity.
CartView.jsx – displays the shopping cart, subtotal, and checkout option.
CartItem.jsx – displays each individual item in the shopping cart and provides quantity and remove controls.
AccountView.jsx – displays the account login form and performs form validation.
CreateAccountView.jsx – provides the create-account form and client-side validation.
Pagination.jsx – provides navigation between pages of products.
CheckoutView.jsx – provides the simulated checkout for the storefront.
index.css – contains the main custom styling for the website, including the dark theme, product cards, images, logo sizing, and responsive styling.