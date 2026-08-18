# 🎯 User Guide: Where to Find Everything

## ✅ **IMPORTANT: You Must LOGIN First!**

All new features (Admin Portal, Forum, Export) are **only visible AFTER you login**. 

---

## 📍 **1. HOW TO SEE ADMIN OPTION**

### **Step 1: Make Sure Your Backend Returns Role**
Your backend signin endpoint must return:
```json
{
  "token": "your-jwt-token",
  "email": "user@example.com",
  "name": "User Name",
  "role": "ADMIN"  ← THIS IS REQUIRED!
}
```

### **Step 2: Create an Admin User**
In your backend, create a user with role = `"ADMIN"` (case-sensitive)

### **Step 3: Login with Admin Account**
1. Go to `http://localhost:5174/signin`
2. Enter admin email and password
3. Click "Sign In"

### **Step 4: See Admin Link in Navbar**
After successful login, look at the **TOP RIGHT** of the page:
- You will see: **"💬 Forum"** and **"⚙️ Admin"** links
- The Admin link **ONLY appears if your role is ADMIN**

---

## 📍 **2. HOW TO SEE COMMUNITY FORUM**

### **After Login:**
1. Look at the **TOP RIGHT** corner of any page
2. You will see a button that says: **"💬 Forum"**
3. Click it to go to the Community Forum

### **What You Can Do:**
- ✅ View all forum posts
- ✅ Create new posts (click "Create Post" button)
- ✅ Click any post to view full details
- ✅ Like/Unlike posts
- ✅ Add comments to posts
- ✅ See timestamps (e.g., "2h ago", "1d ago")

---

## 📍 **3. HOW TO EXPORT CSV AND PDF**

### **Step 1: Go to Reports Page**
1. After login, click on your **profile picture** in top right
2. OR directly navigate to: `http://localhost:5174/reports`

### **Step 2: Scroll Down**
Scroll down past the charts until you see a section titled:
**"📊 Export Reports"**

### **Step 3: Select Date Range**
You have two options:

**Option A: Use Quick Presets**
- Click one of these buttons:
  - **"Last 30 Days"**
  - **"This Month"**
  - **"Last Month"**
  - **"All Time"**

**Option B: Select Custom Dates**
- Use the date pickers to choose:
  - Start Date
  - End Date

### **Step 4: Download Files**
- Click **"📥 Download CSV"** to get Excel-compatible CSV file
- Click **"📄 Download PDF"** to get formatted PDF report

### **File Names:**
- CSV: `transactions_2024-01-01_to_2024-12-31.csv`
- PDF: `financial_report_2024-01-01_to_2024-12-31.pdf`

---

## 🎨 **Visual Guide: Where Everything Is Located**

```
┌─────────────────────────────────────────────────────────┐
│  [Logo]                    💬 Forum  ⚙️ Admin  🔔  👤  Logout │  ← TOP NAVBAR
└─────────────────────────────────────────────────────────┘
                                ↑         ↑
                                │         │
                   Forum Link ──┘         └── Admin Link (Admin only)


REPORTS PAGE:
┌─────────────────────────────────────────────┐
│  📊 Financial Reports                        │
│                                              │
│  [Charts and Graphs]                         │
│                                              │
│  ↓ SCROLL DOWN ↓                             │
│                                              │
│  📊 Export Reports                           │  ← EXPORT SECTION
│  ┌──────────────────────────────────────┐   │
│  │ Start Date: [____]  End Date: [____] │   │
│  │                                       │   │
│  │ [Last 30 Days] [This Month]          │   │
│  │ [Last Month]   [All Time]            │   │
│  │                                       │   │
│  │ 📥 Download CSV    📄 Download PDF    │   │
│  └──────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

---

## 🔧 **Troubleshooting**

### **Problem: Can't see Admin link**
✅ **Solution:**
1. Make sure you're logged in
2. Check if your user has role = "ADMIN" (check localStorage in browser console)
3. Make sure backend returns role in signin response

### **Problem: Can't see Forum link**
✅ **Solution:**
1. Make sure you're logged in
2. Refresh the page after login
3. Check browser console for errors

### **Problem: Can't see Export section**
✅ **Solution:**
1. Go to Reports page: `/reports`
2. **SCROLL DOWN** - it's below the charts
3. Look for "📊 Export Reports" heading

### **Problem: Export downloads empty file**
✅ **Solution:**
1. Make sure your backend is running on `http://localhost:8081`
2. Make sure you have transactions in the date range
3. Check backend console for errors

---

## 🚀 **Quick Testing Checklist**

### **✅ Test Forum:**
1. [ ] Login
2. [ ] Click "💬 Forum" in navbar
3. [ ] Click "Create Post" button
4. [ ] Fill title and content
5. [ ] Submit post
6. [ ] Click the post to view details
7. [ ] Click "Like" button
8. [ ] Add a comment

### **✅ Test Admin (if admin user):**
1. [ ] Login as admin
2. [ ] Click "⚙️ Admin" in navbar
3. [ ] See total users and transactions
4. [ ] View user list
5. [ ] Click "View Transactions" for a user
6. [ ] Try to delete a regular user (should work)
7. [ ] Try to delete an admin (should fail with error)

### **✅ Test Export:**
1. [ ] Login
2. [ ] Go to Reports page
3. [ ] Scroll down to Export section
4. [ ] Click "Last 30 Days" preset
5. [ ] Click "Download CSV"
6. [ ] Open CSV in Excel/Sheets
7. [ ] Click "Download PDF"
8. [ ] Open PDF file

---

## 📞 **Still Having Issues?**

### **Check Browser Console (F12):**
1. Press **F12** to open Developer Tools
2. Go to **Console** tab
3. Look for any **red error messages**
4. Check the **Network** tab to see if API calls are failing

### **Check localStorage:**
1. Press **F12**
2. Go to **Application** tab
3. Click **Local Storage** → `http://localhost:5174`
4. Check if `user` object has:
   - `token` ✓
   - `email` ✓
   - `name` ✓
   - `role` ✓

### **Check Backend:**
1. Make sure backend is running on port 8081
2. Test signin endpoint returns role
3. Check backend console for errors

---

## 🎉 **Summary**

**After Login, You Will See:**

1. **TOP RIGHT NAVBAR:**
   - 💬 Forum (everyone)
   - ⚙️ Admin (admins only)
   - 🔔 Notifications
   - 👤 Profile
   - Logout button

2. **REPORTS PAGE (scroll down):**
   - 📊 Export Reports section
   - Date range pickers
   - Quick preset buttons
   - CSV and PDF download buttons

3. **FORUM PAGE:**
   - List of all posts
   - Create Post button
   - Post cards with likes and comments
   - Click post to see details

4. **ADMIN PAGE (admins only):**
   - Total users and transactions cards
   - User management table
   - View transactions modal
   - Delete user button

**Everything is working! Just make sure to:**
✅ Login first
✅ Backend returns role in signin
✅ Scroll down on Reports page to see Export
✅ Look in top-right navbar for Forum and Admin links
