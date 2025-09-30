# FindIt - Full Stack Application

A modern lost and found platform built with React and Django REST Framework, where users can report lost items and post found items to help reunite people with their belongings.

---

## Table of Contents

- [Overview](#overview)
- [Frontend](#frontend)
- [Backend](#backend)
---

## Overview

FindIt is a full-stack web application that connects people who have lost items with those who have found them. The platform features user authentication, categorized item posts, status tracking and a responsive modern UI.

---

# Frontend

## Tech Stack

- **Framework**: React 19.1.1
- **Build Tool**: Vite 7.1.2
- **Styling**: TailwindCSS 4.1.13
- **Routing**: React Router DOM 7.9.1
- **State Management**: TanStack React Query 5.89.0
- **HTTP Client**: Axios 1.12.2
- **Form Handling**: React Hook Form 7.62.0
- **UI Components**: Radix UI, Lucide React, React Icons

## Project Structure

```
src/
├── api.js              # API configuration & base URL
├── App.jsx             # Main application component with routing
├── main.jsx            # Application entry point
├── index.css           # Global styles & TailwindCSS imports
├── components/         # Reusable components
├── pages/              # Page components (Home, Login, Profile, etc.)
├── services/           # API service functions
├── ui_components/      # Custom UI component library
├── lib/                # Utility libraries & helpers
└── images/             # Static images & assets
```

## Key Features

- **Modern React**: Leveraging React 19 with hooks and functional components
- **Fast Refresh**: Instant feedback during development with Vite HMR
- **Type-Safe Forms**: Form validation and handling with React Hook Form
- **Data Fetching**: Efficient API calls and caching with TanStack Query
- **Responsive Design**: Mobile-first approach with TailwindCSS
- **Component Library**: Custom UI components built with Radix UI primitives
- **JWT Authentication**: Secure token-based authentication with automatic refresh
- **Notifications**: User feedback with React Toastify
- **Protected Routes**: Route guards for authenticated pages

---

# Backend

A Django REST Framework API for a lost and found platform where users can report lost items and post found items.

## Features

- **User Authentication**: JWT-based authentication with custom user profiles
- **Lost & Found Posts**: Create, read, update and delete posts for lost or found items
- **Categories**: Multiple item categories (electronics, clothing, pets, documents, etc.)
- **Status Tracking**: Track items as active, reunited or closed
- **User Profiles**: Custom user profiles with bio, profile pictures and social media links
- **Image Upload**: Support for item and profile images
- **Pagination**: Paginated blog/post listings
- **Rewards**: Optional reward amounts for lost items

## Tech Stack

- **Framework**: Django 5.2.6
- **API**: Django REST Framework 3.16.1
- **Authentication**: Simple JWT (djangorestframework_simplejwt 5.5.1)
- **Database**: SQLite (development)
- **Image Processing**: Pillow 11.3.0
- **CORS**: django-cors-headers 4.8.0
- **Server**: Gunicorn 23.0.0 (production)


## API Endpoints

### Authentication
- `POST /api/token/` - Obtain JWT token pair
- `POST /api/token/refresh/` - Refresh access token

### User Management
- `POST /register_user/` - Register a new user
- `PUT /update_user_profile/` - Update user profile (authenticated)
- `GET /get_username` - Get current user's username (authenticated)
- `GET /get_userinfo/<username>` - Get user information by username

### Posts (Lost & Found Items)
- `POST /create_blog/` - Create a new post (authenticated)
- `GET /blog_list/` - List all posts (paginated, 3 per page)
- `GET /blogs/<slug>` - Get a specific post by slug
- `PUT /update_blog/<id>/` - Update a post (authenticated, author only)
- `POST /delete_blog/<id>/` - Delete a post (authenticated, author only)

## Data Models

### CustomUser
- Username, email, password (from AbstractUser)
- Bio
- Profile picture
- Social media links (Facebook, Twitter, Instagram, LinkedIn)

### Blog (Lost & Found Post)
- Title, slug, content
- Type: Lost or Found
- Category: Electronics, Clothing, Pets, etc.
- Status: Active, Reunited, Closed
- Featured image
- Location
- Contact info
- Reward amount
- Incident date
- Author (foreign key to CustomUser)
- Timestamps: created_at, updated_at, published_date

---

## Frontend Interface ##

The Home Page:

![Home Page](Home.png "Home Page")
![Home Page](Home3.png "Home Page")
![Home Page](Home2.png "Home Page")

Register Page:

![Register Page](Register.png "Register Page")


Login Page:

![Login Page](Login.png "Login Page")

Profile Page:

![Profile Page](Profile.png "Profile Page")

Create Post Page:

![CreatePost Page](CreatePost.png "CreatePost Page")






