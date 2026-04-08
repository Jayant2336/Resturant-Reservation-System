# Restaurant Reservation System

A full-stack MERN application for restaurant table reservations with a React frontend and Node.js/Express backend.

## Project Structure

```
MERN_STACK_RESTAURANT_RESERVATION/
├── frontend/          # React.js frontend application
├── backend/           # Node.js/Express backend API
└── README.md         # This file
```

## Backend API Endpoints

### Base URL
```
http://localhost:4000
```

### Reservation Endpoints

#### Create Reservation
- **URL:** `/api/v1/reservation/send`
- **Method:** `POST`
- **Description:** Creates a new restaurant reservation
- **Request Body:**
  ```json
  {
    "firstName": "string (required)",
    "lastName": "string (required)", 
    "email": "string (required)",
    "phone": "string (required)",
    "date": "string (required)",
    "time": "string (required)"
  }
  ```
- **Success Response:**
  ```json
  {
    "success": true,
    "message": "Reservation Sent Successfully!"
  }
  ```
- **Error Response:**
  ```json
  {
    "success": false,
    "message": "Please Fill Full Reservation Form!"
  }
  ```

#### Health Check
- **URL:** `/`
- **Method:** `GET`
- **Description:** Basic health check endpoint
- **Response:**
  ```json
  {
    "success": true,
    "message": "HELLO WORLD AGAIN"
  }
  ```

## Frontend Routes

### Base URL
```
http://localhost:5173
```

### Page Routes

#### Home Page
- **Route:** `/`
- **Component:** `Home`
- **Description:** Main landing page with all restaurant sections
- **Sections Include:**
  - Hero Section
  - About Us
  - Qualities
  - Menu
  - Who Are We
  - Team
  - Reservation Form
  - Footer

#### Success Page
- **Route:** `/success`
- **Component:** `Success`
- **Description:** Confirmation page shown after successful reservation

#### 404 Not Found
- **Route:** `*` (catch-all)
- **Component:** `NotFound`
- **Description:** Error page for invalid routes

### API Integration

#### Reservation Submission
- **Frontend Component:** `Reservation.jsx`
- **API Call:** `POST http://localhost:4000/reservation/send`
- **Functionality:** 
  - Form validation
  - Axios HTTP request
  - Toast notifications
  - Navigation to success page
- **Form Fields:**
  - First Name
  - Last Name
  - Email
  - Phone Number
  - Date
  - Time

## Environment Configuration

### Backend (.env)
```env
PORT=4000
FRONTEND_URL=http://localhost:5173
MONGO_URI=mongodb://localhost:27017/
```

### Frontend (Vite Config)
- Development server runs on port 5173
- Proxy configuration for API calls

## Installation & Setup

### Backend Setup
```bash
cd backend
npm install
npm run dev  # or nodemon server.js
```

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

## Dependencies

### Backend
- express - Web framework
- mongoose - MongoDB ODM
- dotenv - Environment variables
- cors - Cross-origin resource sharing
- cookie-parser - Cookie parsing middleware
- validator - Data validation

### Frontend
- react - UI library
- react-router-dom - Client-side routing
- axios - HTTP client
- react-hot-toast - Toast notifications
- react-icons - Icon components
- react-scroll - Smooth scrolling
- vite - Build tool

## Database Schema

### Reservation Model
```javascript
{
  firstName: String (required),
  lastName: String (required),
  email: String (required, validated),
  phone: String (required),
  date: String (required),
  time: String (required),
  createdAt: Date (auto-generated),
  updatedAt: Date (auto-generated)
}
```

## Error Handling

### Backend
- Custom error middleware
- Mongoose validation errors
- HTTP status codes (400, 201, 500)

### Frontend
- Try-catch blocks for API calls
- Toast notifications for user feedback
- Form validation

## CORS Configuration

The backend is configured to accept requests from:
- Origin: `http://localhost:5173`
- Methods: `POST`
- Credentials: `true`

## Development Notes

- Backend uses ES6 modules (`"type": "module"`)
- Frontend uses Vite for fast development
- Hot reloading enabled for both frontend and backend
- MongoDB connection required for backend functionality