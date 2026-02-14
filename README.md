# Shoply - Modern E-Commerce Application

A full-stack, production-ready e-commerce application built with Next.js 14, TypeScript, MongoDB, and Stripe.

## 🚀 Features

- **Storefront**: Browse products with search, filtering, and pagination.
- **Product Details**: High-quality product images, descriptions, and ratings.
- **Shopping Cart**: Real-time cart management with quantity controls and persistent state.
- **Secure Checkout**: Integrated Stripe payment processing.
- **Authentication**: User accounts powered by NextAuth.js.
- **User Profile**: View account details and order history.
- **Responsive Design**: Fully responsive UI built with Tailwind CSS.
- **Admin Dashboard**: Complete product and order management system.

## 👨‍💼 Admin Features

The admin dashboard provides complete control over your e-commerce store:

### Product Management
- **View All Products**: Browse all products in a comprehensive table view
- **Add Products**: Create new products with images, pricing, and inventory
- **Edit Products**: Update product details, prices, and stock levels
- **Delete Products**: Remove products from the store

### Order Management
- **View All Orders**: See all customer orders in one place
- **Order Details**: View customer information and order items
- **Update Status**: Change order status (Processing → Shipped → Delivered)
- **Track Payments**: Monitor payment status for each order

### Access Admin Dashboard

1. **Login as Admin**:
   - Navigate to http://localhost:3000/login
   - Email: `admin@shoply.com`
   - Password: `admin123`

2. **Access Dashboard**:
   - After login, go to http://localhost:3000/admin
   - Or navigate to your profile and click "Admin Dashboard"

3. **Manage Products**: `/admin/products`
4. **Manage Orders**: `/admin/orders`

> ⚠️ **Security Note**: Change the default admin password in production!

## 🛠️ Tech Stack

- **Framework**: [Next.js 14](https://nextjs.org/) (App Router)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Database**: [MongoDB](https://www.mongodb.com/) with [Mongoose](https://mongoosejs.com/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Authentication**: [NextAuth.js](https://next-auth.js.org/)
- **Payments**: [Stripe](https://stripe.com/)
- **Icons**: [React Icons](https://react-icons.github.io/react-icons/)

## 📦 Getting Started

Follow these steps to set up the project locally.

### Prerequisites

- Node.js 18+ installed
- MongoDB installed locally or a MongoDB Atlas URI

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd e-commerce-app
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   Create a `.env.local` file in the root directory and add the following variables:
   
   ```env
   # Database
   MONGODB_URI=mongodb://localhost:27017/ecommerce

   # NextAuth
   NEXTAUTH_URL=http://localhost:3000
   NEXTAUTH_SECRET=your_generated_secret_here

   # Stripe (Use test keys for development)
   STRIPE_SECRET_KEY=sk_test_...
   STRIPE_WEBHOOK_SECRET=whsec_...
   ```

4. **Seed the Database:**
   Populate the database with sample products:
   ```bash
   npm run seed
   ```

5. **Create Admin User (Optional):**
   To access admin features, create an admin account:
   ```bash
   npm run create-admin
   ```
   
   Default admin credentials:
   - **Email**: admin@shoply.com
   - **Password**: admin123
   
   > ⚠️ **Important**: Change these credentials in production!

6. **Run the Development Server:**
   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) to view the application.

## 💳 Stripe Integration

This project comes pre-configured with Stripe for payments.

1. Create a [Stripe account](https://stripe.com).
2. Get your **Secret Key** (`sk_test_...`) from the Developers Dashboard.
3. Update `.env.local` with your key.
4. For detailed setup instructions, see [stripe_setup_guide.md](./stripe_setup_guide.md) (if available) or check the project documentation.

## 📂 Project Structure

```
.
├── src/
│   ├── app/              # Next.js App Router pages
│   ├── components/       # Reusable UI components
│   ├── context/          # React Context (Cart, Auth)
│   ├── lib/              # Utility functions and configs
│   └── models/           # Mongoose models (Product, User, Order)
├── public/               # Static assets
├── scripts/              # Utility scripts (seeding)
└── ...
```

## 📜 Scripts

- `npm run dev`: Starts the development server.
- `npm run build`: Builds the application for production.
- `npm start`: Starts the production server.
- `npm run lint`: Runs ESLint checks.
- `npm run seed`: Seeds the database with initial product data.
- `npm run create-admin`: Creates an admin user in the database.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License.
# e-commerce
