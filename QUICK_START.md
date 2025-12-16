# SRMS 2 - Quick Start Guide

## Prerequisites
- Java 21 or later
- Maven 3.6+
- Node.js 16+ and npm
- MySQL (optional - currently uses H2 in-memory database)

---

## Running the Application

### Step 1: Start the Backend
```bash
cd "backend/realestate-backend"
mvn clean install
mvn spring-boot:run
```
✅ Backend will be running on: **http://localhost:8080**

Look for: `Started App in X seconds`

### Step 2: Start the Frontend
```bash
cd frontend
npm install
npm start
```
✅ Frontend will automatically open: **http://localhost:3000**

---

## First-Time Setup

### 1. Create an Account
- Navigate to: http://localhost:3000/register
- Fill in the registration form:
  - **Name**: Your Name
  - **Email**: your.email@example.com
  - **Password**: Choose a password (min 6 characters)
  - **Role**: Select from Buyer, Agent, or Admin
- Click **Register**

### 2. Login
- Go to: http://localhost:3000/login
- Enter your email and password
- Click **Login**

### 3. Explore Features
After logging in, you'll see the Dashboard with options to:
- **View Properties** - Browse available properties
- **Add Property** - Create new property listings (if Agent/Admin)
- **My Bookings** - View and manage your bookings

---

## Main Features

### 👤 Authentication
- Email-based login/registration
- JWT token-based security
- Automatic logout on token expiration

### 🏠 Properties
- View all properties
- See property details (price, location, status)
- Filter by availability status
- Add new properties (Agents/Admins)
- Edit and delete properties

### 📅 Bookings
- Book available properties
- View your bookings
- Cancel pending bookings
- Track booking status

---

## API Endpoints

```
Authentication:
POST   /api/auth/login          - User login
POST   /api/auth/register       - User registration

Properties:
GET    /api/properties          - Get all properties
GET    /api/properties/{id}     - Get property details
GET    /api/properties/available - Get available properties
POST   /api/properties          - Create new property
PUT    /api/properties/{id}     - Update property
DELETE /api/properties/{id}     - Delete property

Bookings:
GET    /api/bookings            - Get user's bookings
GET    /api/bookings/{id}       - Get booking details
POST   /api/bookings            - Create new booking
PUT    /api/bookings/{id}       - Update booking
DELETE /api/bookings/{id}       - Cancel booking
```

---

## Troubleshooting

### Frontend won't connect to backend
- ✅ Make sure backend is running on port 8080
- ✅ Check CORS is enabled (it is by default)
- ✅ Clear browser cache: Ctrl+Shift+Delete

### "Invalid email or password" error
- ✅ Make sure you're using the email (not username)
- ✅ Check caps lock is off
- ✅ Try registering a new account

### Backend won't start
- ✅ Check Java version: `java -version` (must be 21+)
- ✅ Make sure port 8080 is not in use
- ✅ Run: `mvn clean install` first

### Properties API returns 401
- ✅ You need to be logged in to access this endpoint
- ✅ Token might have expired - logout and login again

---

## Database

### Current Setup
- **Database**: H2 (in-memory)
- **Data persistence**: Only while application is running
- **Reset on**: Application restart

### Switch to MySQL (Optional)
Edit `backend/realestate-backend/src/main/resources/application.properties`:

```properties
# Change from:
spring.datasource.url=jdbc:h2:mem:testdb

# To:
spring.datasource.url=jdbc:mysql://localhost:3306/srms
spring.datasource.driverClassName=com.mysql.cj.jdbc.Driver
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
```

---

## Default Roles

| Role | Capabilities |
|------|--------------|
| **BUYER** | View properties, Book properties, Manage bookings |
| **AGENT** | All buyer features + Add/Edit properties |
| **ADMIN** | All agent features + Manage users |

---

## Security Notes

⚠️ **Important for Production**
- JWT secret is currently: `myVerySecureSecretKeyThatIsAtLeast32CharactersLongForHS256Algorithm`
- Change this to a unique, strong value in production
- Enable HTTPS in production
- Consider adding refresh token mechanism
- Add rate limiting on auth endpoints

---

## Need Help?

Check these files:
- **FIXES_SUMMARY.md** - Detailed explanation of all fixes
- Backend logs: `backend/realestate-backend/output.log`
- Browser console: F12 → Console tab

---

**Happy coding! 🚀**