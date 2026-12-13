
# Wanderlust - Accommodation Listing Platform

A full-stack web application inspired by Airbnb that allows users to explore, create, manage, and review accommodation listings.

The project demonstrates RESTful API design, database management, user authentication, authorization, session management, and cloud-based image storage.

## Features

- User registration, login, and logout
- Create, edit, and delete accommodation listings
- Browse and view property listings
- Add ratings and reviews
- User authentication and authorization
- Cloud-based image uploads
- Persistent session management
- Server-side form validation
- Centralized error handling
- Responsive user interface

## Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript
- Bootstrap
- EJS

### Backend
- Node.js
- Express.js
- RESTful APIs

### Database
- MongoDB Atlas
- Mongoose

### Authentication and Security
- Passport.js
- Passport Local Mongoose
- Express Session
- Connect Mongo
- Joi Validation

### Cloud Services
- Cloudinary
- Multer

### Development Tools
- Git and GitHub
- Visual Studio Code
- npm
- Nodemon

## Application Architecture

The application follows the Model-View-Controller (MVC) architecture to maintain modularity, scalability, and separation of concerns.

- **Models:** Database schemas and data management.
- **Views:** Dynamic user interfaces using EJS.
- **Controllers:** Application and business logic.
- **Routes:** RESTful routing and endpoint management.
- **Middleware:** Authentication, authorization, and validation.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Project.git
cd Project
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory and configure the required environment variables.

```env
ATLASDB_URL=your_mongodb_connection_string
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
SECRET=your_session_secret
```

### 4. Start the application

```bash
node app.js
```

Alternatively, using Nodemon:

```bash
npx nodemon app.js
```

### 5. Open the application

Visit the following URL in your browser:

```
http://localhost:8080
```

## Key Learning Outcomes

- Full-stack web application development
- RESTful API implementation
- MongoDB database design and relationships
- Authentication and role-based resource authorization
- Session and cookie management
- Cloud-based file storage
- Middleware implementation
- MVC architecture
- Git version control

## Future Enhancements

- Advanced property search and filtering
- Map-based property exploration
- Property booking functionality
- Online payment integration
- AI-powered property recommendations
- Improved user dashboard

## Author

**Suryansh Prakash**

B.Tech in Computer Engineering

Passionate about Backend Development, Full-Stack Development, Data Structures and Algorithms, and Artificial Intelligence.
