## Application URL
The Recipe App is hosted at: **https://my-recipe-app-ushan.netlify.app**

## Accessing the Application

### 1. Home Page Access
- Navigate to the main URL: `https://my-recipe-app-ushan.netlify.app`
- The home page is publicly accessible without authentication
- You can browse recipes and view basic functionality without logging in

#### Recipe Browsing and Filtering
- **Filter by Categories**: Use the category filter located in the left sidebar of the home page
- **Search by Name**: Search for recipes using the recipe name search functionality
- **Combined Filtering**: When you select a category and then search by name, only recipes that match both the selected category AND the search term will be displayed

**Important**: The search function works in conjunction with category selection - if you have a category selected, your search results will only show recipes that belong to that category and match your search term.

### 2. User Authentication

#### Login Process
- **Option 1**: Click the "Login" button/link located in the top-right corner of the navigation bar
- **Option 2**: Direct access via URL: `https://my-recipe-app-ushan.netlify.app/auth/login`

#### Registration Process
- **Option 1**: Navigate to the registration page directly: `https://my-recipe-app-ushan.netlify.app/auth/register`
- **Option 2**: Click the "Register" button inside the login form

#### Registration Requirements
To successfully register, you must fill in the following fields:
- **First Name** (required)
- **Email** (required)
- **Username** (required)
- **Password** (required - minimum 6 characters)
- **Confirm Password** (required)
- **Last Name** (optional)

**Note**: All fields are required except for the last name field.

### 3. Authenticated Features

Once you have successfully logged in, you can access additional features:

#### Favorites Functionality
- Access the "Favorites" page: `https://my-recipe-app-ushan.netlify.app/favorite` (available only after login)
- Add recipes to your favorites list by clicking the heart button on any recipe card
- Manage your personal collection of favorite recipes

#### Session Management
- After successful login, your session remains valid for **1 hour**
- You will need to log in again after the session expires
- **Important**: Do not use incognito/private browsing mode as it may cause issues with session management

## Quick Access URLs
- **Home Page**: `https://my-recipe-app-ushan.netlify.app`
- **Login Page**: `https://my-recipe-app-ushan.netlify.app/auth/login`
- **Register Page**: `https://my-recipe-app-ushan.netlify.app/auth/register`
- **Favorites Page**: `https://my-recipe-app-ushan.netlify.app/favorite` (requires login)

## Getting Started
1. Visit the home page to explore the application
2. Register for an account using the registration form
3. Log in with your credentials
4. Start adding recipes to your favorites by clicking the heart icons
5. Access your favorites collection through the favorites page