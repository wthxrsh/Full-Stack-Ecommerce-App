# Ecommerce App

A full-stack ecommerce product catalog and shopping cart application built with React, Vite, Spring Boot, Spring Data JPA, and PostgreSQL.

The project is split into two applications:

- `ecom-frontend-5` - React frontend powered by Vite
- `ecom-proj` - Spring Boot REST API backend

## Features

- Browse products in a responsive product grid
- View individual product details with image, brand, category, description, price, stock, and release date
- Add new products with image upload
- Update existing products and product images
- Delete products
- Search products by name, description, brand, or category
- Filter products by category
- Add products to cart
- Persist cart items in browser `localStorage`
- Increase or decrease cart quantities
- Prevent cart quantity from exceeding available stock
- Checkout flow with confirmation modal
- Update backend stock quantity after checkout
- Light and dark theme toggle

## Tech Stack

### Frontend

- React 18
- Vite 5
- React Router DOM
- Axios
- Bootstrap 5
- React Bootstrap
- Bootstrap Icons
- React Icons
- Sass

### Backend

- Java 21
- Spring Boot
- Spring Web MVC
- Spring Data JPA
- PostgreSQL
- Lombok
- Maven Wrapper

## Project Structure

```text
ecommerce-app/
+-- ecom-frontend-5/
|   +-- public/
|   +-- src/
|   |   +-- assets/
|   |   +-- components/
|   |   |   +-- AddProduct.jsx
|   |   |   +-- Cart.jsx
|   |   |   +-- CheckoutPopup.jsx
|   |   |   +-- Home.jsx
|   |   |   +-- Navbar.jsx
|   |   |   +-- Product.jsx
|   |   |   +-- UpdateProduct.jsx
|   |   +-- Context/
|   |   |   +-- Context.jsx
|   |   +-- App.jsx
|   |   +-- axios.jsx
|   |   +-- main.jsx
|   |   +-- App.css
|   |   +-- index.css
|   +-- index.html
|   +-- package.json
|   +-- package-lock.json
|   +-- vite.config.js
+-- ecom-proj/
|   +-- src/
|   |   +-- main/
|   |   |   +-- java/com/wthxrsh/ecomproj/
|   |   |   |   +-- controller/ProductController.java
|   |   |   |   +-- model/Product.java
|   |   |   |   +-- repo/ProductRepo.java
|   |   |   |   +-- service/ProductService.java
|   |   |   |   +-- EcomProjApplication.java
|   |   |   +-- resources/application.properties
|   |   +-- test/
|   +-- mvnw
|   +-- mvnw.cmd
|   +-- pom.xml
+-- README.md
```

## Prerequisites

Install the following before running the project:

- Node.js 18 or newer
- npm
- Java 21
- PostgreSQL
- Maven, or use the included Maven Wrapper

## Database Setup

Create a PostgreSQL database named `ecomdb`:

```sql
CREATE DATABASE ecomdb;
```

The backend database configuration is located at:

```text
ecom-proj/src/main/resources/application.properties
```

Current configuration:

```properties
spring.application.name=ecom-proj
spring.datasource.url=jdbc:postgresql://localhost:5432/ecomdb
spring.datasource.username=postgres
spring.datasource.password=<your-postgres-password>
spring.jpa.hibernate.ddl-auto=update
```

Update the username and password to match your local PostgreSQL setup.

`spring.jpa.hibernate.ddl-auto=update` lets Hibernate create and update the `product` table automatically based on the `Product` entity.

## Backend Setup

Open a terminal in the backend folder:

```bash
cd ecom-proj
```

Run the Spring Boot application:

```bash
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

The backend runs at:

```text
http://localhost:8080
```

The API base URL is:

```text
http://localhost:8080/api
```

## Frontend Setup

Open a second terminal in the frontend folder:

```bash
cd ecom-frontend-5
```

Install dependencies:

```bash
npm install
```

Start the Vite development server:

```bash
npm run dev
```

The frontend usually runs at:

```text
http://localhost:5173
```

The frontend Axios client is configured in:

```text
ecom-frontend-5/src/axios.jsx
```

It points to:

```js
http://localhost:8080/api
```

## Available Frontend Scripts

Run these commands from `ecom-frontend-5`:

```bash
npm run dev
```

Starts the local development server.

```bash
npm run build
```

Builds the production frontend into the `dist` folder.

```bash
npm run preview
```

Serves the production build locally for preview.

```bash
npm run lint
```

Runs ESLint across JavaScript and JSX files.

## Application Routes

### Frontend Routes

| Route | Page |
| --- | --- |
| `/` | Home page with product grid |
| `/add_product` | Add product form |
| `/product/:id` | Product details page |
| `/product/update/:id` | Update product form |
| `/cart` | Shopping cart |

### Backend API Endpoints

Base URL:

```text
http://localhost:8080/api
```

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Health/greeting endpoint |
| `GET` | `/products` | Get all products |
| `GET` | `/product/{id}` | Get a single product by ID |
| `POST` | `/product` | Create a product with image upload |
| `GET` | `/product/{productId}/image` | Get product image bytes |
| `PUT` | `/product/{id}` | Update a product with image upload |
| `DELETE` | `/product/{id}` | Delete a product |
| `GET` | `/products/search?keyword=value` | Search products |

## Product Data Model

The backend `Product` entity contains:

| Field | Type | Description |
| --- | --- | --- |
| `id` | `Integer` | Auto-generated product ID |
| `name` | `String` | Product name |
| `description` | `String` | Product description |
| `brand` | `String` | Product brand |
| `price` | `BigDecimal` | Product price |
| `category` | `String` | Product category |
| `releaseDate` | `LocalDate` | Product listing/release date, formatted as `yyyy-MM-dd` |
| `productAvailable` | `Boolean` | Availability flag |
| `stockQuantity` | `Integer` | Available stock quantity |
| `imageName` | `String` | Uploaded image file name |
| `imageType` | `String` | Uploaded image MIME type |
| `imageData` | `byte[]` | Image binary data stored in the database |

## Multipart Product Requests

Create and update product requests use `multipart/form-data`.

Required parts:

- `product` - JSON blob containing product fields
- `imageFile` - uploaded image file

Example product JSON:

```json
{
  "name": "iPhone 15",
  "brand": "Apple",
  "description": "Smartphone with advanced camera",
  "price": 79999,
  "category": "Mobile",
  "releaseDate": "2026-05-27",
  "productAvailable": true,
  "stockQuantity": 10
}
```

Example `curl` request:

```bash
curl -X POST http://localhost:8080/api/product \
  -F "imageFile=@phone.jpg" \
  -F "product={\"name\":\"iPhone 15\",\"brand\":\"Apple\",\"description\":\"Smartphone with advanced camera\",\"price\":79999,\"category\":\"Mobile\",\"releaseDate\":\"2026-05-27\",\"productAvailable\":true,\"stockQuantity\":10};type=application/json"
```

## Categories

The frontend currently uses these categories:

- Laptop
- Headphone
- Mobile
- Electronics
- Toys
- Fashion

## Main Components

- `App.jsx` - Sets up routing, global layout, and app provider
- `Context.jsx` - Stores product data, cart state, refresh logic, and cart helpers
- `Navbar.jsx` - Navigation, category filter, search, theme toggle, and cart link
- `Home.jsx` - Product grid and add-to-cart action
- `Product.jsx` - Product detail view, add-to-cart, update, and delete actions
- `AddProduct.jsx` - Form for creating products with images
- `UpdateProduct.jsx` - Form for editing products and images
- `Cart.jsx` - Cart view, quantity controls, checkout, and stock updates
- `CheckoutPopup.jsx` - Checkout confirmation modal

## Search Behavior

The backend search query checks the following fields:

- `name`
- `description`
- `brand`
- `category`

Search is case-insensitive and uses partial matching.

## Cart Behavior

- Cart state is stored in React context.
- Cart data is persisted in `localStorage`.
- Adding an existing product increases its quantity.
- Quantity cannot be increased beyond the product stock quantity in the cart UI.
- Checkout sends update requests to reduce product stock quantity.
- Checkout clears the cart after confirmation.

## Development Notes

- Start the backend before using the frontend because product data and images are loaded from `http://localhost:8080/api`.
- Product images are stored directly in PostgreSQL as binary data through the `imageData` field.
- The backend has `@CrossOrigin` enabled on the product controller so the Vite frontend can call the API during development.
- The navbar brand currently links to `http://localhost:5173`.
- Some frontend requests use the shared Axios instance, while others call `http://localhost:8080/api` directly.
- Keep category values consistent between add/update forms and filters. The add form uses capitalized category values, while the update form currently contains lowercase option values.

## Testing

### Backend

Run from `ecom-proj`:

```bash
./mvnw test
```

On Windows PowerShell:

```powershell
.\mvnw.cmd test
```

### Frontend

Run from `ecom-frontend-5`:

```bash
npm run lint
```

There is no frontend test runner configured yet.

## Production Build

Build the frontend:

```bash
cd ecom-frontend-5
npm run build
```

Package the backend:

```bash
cd ecom-proj
./mvnw package
```

On Windows PowerShell:

```powershell
.\mvnw.cmd package
```

## Troubleshooting

### Backend cannot connect to database

- Make sure PostgreSQL is running.
- Make sure the `ecomdb` database exists.
- Check `spring.datasource.username` and `spring.datasource.password`.
- Confirm PostgreSQL is listening on port `5432`.

### Frontend shows no products

- Make sure the backend is running on `http://localhost:8080`.
- Check the browser console for API errors.
- Confirm that the `products` table has product records.

### Product images do not load

- Confirm the product was created with an image file.
- Check `GET /api/product/{id}/image`.
- Confirm `imageType` is saved correctly for the uploaded file.

### Search returns no results

- Confirm the backend is running.
- Check that the keyword exists in product name, description, brand, or category.
- Use the exact API URL format: `/api/products/search?keyword=value`.

## Future Improvements

- Move hard-coded API URLs into environment variables.
- Add frontend tests.
- Add backend integration tests for product CRUD and image endpoints.
- Add validation for product forms.
- Add authentication and role-based admin access for product management.
- Move image storage to object storage or filesystem storage for larger deployments.
- Normalize categories in the backend.
- Add order history and payment integration.
# Full-Stack-Ecommerce-App
