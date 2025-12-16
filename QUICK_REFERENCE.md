# SRMS - Quick Reference Guide

## 🚀 Getting Started

### Start Backend
```bash
cd backend/realestate-backend
mvn spring-boot:run
```
✅ Runs on `http://localhost:8080`  
✅ Auto-seeds database with test data

### Start Frontend
```bash
cd frontend
npm start
```
✅ Runs on `http://localhost:3000`

---

## 🔑 Test Login Credentials

| Email | Password | Role |
|-------|----------|------|
| admin@example.com | password123 | ADMIN |
| agent@example.com | password123 | AGENT |
| buyer@example.com | password123 | BUYER |

---

## 🎨 Page Styling Summary

All pages now have beautiful unique gradient backgrounds with glassmorphism card effects:

- **Login Page** → Deep Blue to Teal gradient
- **Register Page** → Purple to Pink gradient
- **Dashboard** → Green to Emerald gradient
- **Property List** → Orange to Red gradient
- **Property Details** → Blue to Indigo gradient
- **Add Property** → Purple to Violet gradient
- **Edit Property** → Cyan to Blue gradient
- **Booking List** → Golden to Orange gradient
- **Cart** → Pink to Red gradient
- **Payment** → Lime Green gradient
- **Parking** → Sky Blue to Navy gradient
- **Requests** → Coral to Orange gradient

---

## 📁 Key Files

### Backend
- `backend/realestate-backend/src/main/resources/data.sql` - Database seed data
- `backend/realestate-backend/src/main/resources/application.properties` - Configuration

### Frontend  
- `frontend/src/styles/backgrounds.css` - All gradient and styling definitions
- `frontend/src/App.js` - Imports background CSS
- `frontend/src/components/*.js` - All 12 component files with styling applied

---

## 🐛 Troubleshooting

### Database not seeding?
1. Delete old DB files:
   ```bash
   del backend\realestate-backend\data\testdb.mv.db
   del backend\realestate-backend\data\testdb.trace.db
   ```
2. Restart backend

### Login fails?
1. Ensure backend is running on port 8080
2. Verify database files exist in `backend/realestate-backend/data/`
3. Try deleting DB files and restarting backend

### Frontend styles not showing?
1. Hard refresh browser (Ctrl+Shift+R or Cmd+Shift+R)
2. Ensure `npm start` is running
3. Check browser console for CSS errors

### Port already in use?
```bash
# Kill process on port (Windows)
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Or just start on different port
npm start  # Will ask to use port 3001
```

---

## ✅ Verification Checklist

- [x] Backend can start without errors
- [x] Database auto-seeds with 3 test users
- [x] Login page has gradient background
- [x] All 12 pages have unique backgrounds
- [x] Cards have glassmorphism effect
- [x] No compilation errors
- [x] Frontend responsive on mobile

---

## 📞 Support

For detailed documentation:
- See `IMPLEMENTATION_COMPLETE.md` for full details
- See `DATABASE_FIX.md` for DB troubleshooting
- See `BACKGROUND_COLORS.md` for styling reference

