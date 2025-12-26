# AeroCart

A modern, high-performance e-commerce platform built with React, Vite, Redux Toolkit, and Tailwind CSS. AeroCart features a comprehensive Admin Dashboard for managing inventory and orders, alongside a responsive, feature-rich Customer Storefront.

## Features

### 🛍️ Customer Storefront
- **Responsive Design**: Seamless experience across mobile, tablet, and desktop devices.
- **Product Browsing**: Advanced filtering, search, and category navigation.
- **Shopping Experience**: Full cart management, checkout flow, and order tracking.
- **User Accounts**: Profile management, order history, and saved preferences.

### ⚙️ Admin Dashboard
- **Dashboard Overview**: Visual charts and metrics for sales, revenue, and customer growth.
- **Product Management**: Create, edit, and delete products with image uploads and stock tracking.
- **Order Management**: View and update order status, manage shipments, and handle returns.
- **User Management**: Manage customer accounts and administrative access.

## Tech Stack

- **Frontend**: [React 18](https://reactjs.org/), [Vite](https://vitejs.dev/)
- **State Management**: [Redux Toolkit](https://redux-toolkit.js.org/), Redux Persist
- **Styling**: [Tailwind CSS](https://tailwindcss.com/), Material UI
- **Data Fetching**: Axios
- **Visualization**: Chart.js, Recharts

## Getting Started

Follow these steps to set up the project locally.

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment

Create a `.env` file in the root directory and configure your API endpoint:

```env
VITE_BACKEND_DOMAIN_NAME=http://localhost:5000
```

### 3. Run Locally

Start the development server:

```bash
npm run dev
```

## License

This project is open source and available under the [MIT License](LICENSE).
