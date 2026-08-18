# 🎯 **Complete Guide: Admin Portal Access & Features**

## ⚠️ **IMPORTANT: Backend Must Set Admin Role**

Your **backend** must assign the `ADMIN` role to a user. The frontend signup page no longer has admin selection - this is for security.

---

## 🔐 **Step 1: Make a User Admin (Backend)**

### **Option A: Using Database (Recommended)**

Connect to your database and run:

```sql
-- Update existing user to admin
UPDATE users 
SET role = 'ADMIN' 
WHERE email = 'your-email@example.com';
```

### **Option B: Update Backend Signup**

If you want to programmatically set admin, modify your backend `AuthController.java`:

```java
@PostMapping("/signup")
public ResponseEntity<?> signup(@RequestBody SignupRequest request) {
    User user = new User();
    user.setName(request.getName());
    user.setEmail(request.getEmail());
    user.setPassword(passwordEncoder.encode(request.getPassword()));
    
    // Set admin role for specific email (for testing)
    if (request.getEmail().equals("admin@example.com")) {
        user.setRole("ADMIN");
    } else {
        user.setRole("USER");
    }
    
    user.setVerified(false);
    userRepository.save(user);
    
    // Send OTP...
    return ResponseEntity.ok("Signup successful!");
}
```

### **Option C: Create Admin Endpoint (Best Practice)**

Create a special endpoint to promote users to admin:

```java
@PutMapping("/users/{userId}/promote")
@PreAuthorize("hasRole('ADMIN')")
public ResponseEntity<?> promoteToAdmin(@PathVariable Long userId) {
    User user = userRepository.findById(userId)
        .orElseThrow(() -> new ResourceNotFoundException("User not found"));
    
    user.setRole("ADMIN");
    userRepository.save(user);
    
    return ResponseEntity.ok("User promoted to admin");
}
```

---

## 🚀 **Step 2: Login & Access Admin Portal**

### **1. Sign Up (Regular Account)**
- Go to: `http://localhost:5174/signup`
- Fill in: Name, Email, Password
- Click "Sign Up"
- Verify email with OTP

### **2. Make Your Account Admin**
- Update your user role to `ADMIN` in database (see Step 1)

### **3. Sign In**
- Go to: `http://localhost:5174/signin`
- Enter your email and password
- Click "Sign In"

### **4. Check Admin Badge**
After successful login, look at **top-right corner** of navbar:
```
[Logo]              💬 Forum  ⚙️ Admin  🔔  👤  Logout
                              ↑
                              └── This link appears ONLY for ADMIN users
```

### **5. Access Admin Portal**
- Click **"⚙️ Admin"** in navbar
- OR directly navigate to: `http://localhost:5174/admin`

---

## 🎯 **Admin Portal Features**

Once you access `/admin`, you will see:

### **📊 1. Dashboard Statistics**

```
┌─────────────────────────────────────────────────┐
│  System Overview                                 │
│                                                  │
│  ┌───────────┐  ┌───────────┐  ┌──────────────┐│
│  │ Total     │  │ Total     │  │ All          ││
│  │ Users     │  │ Transactions│ │ Categories  ││
│  │    15     │  │    342    │  │ [View All]   ││
│  └───────────┘  └───────────┘  └──────────────┘│
└─────────────────────────────────────────────────┘
```

**You Can See:**
- ✅ Total number of users registered on the platform
- ✅ Total number of transactions across all users
- ✅ Button to view all categories

---

### **👥 2. See All Users**

```
┌─────────────────────────────────────────────────┐
│  User Management                                 │
│                                                  │
│  Email                 | Role  | Actions        │
│  ─────────────────────────────────────────────  │
│  john@example.com      | USER  | [View] [Delete]│
│  admin@example.com     | ADMIN | [View] [Delete]│
│  jane@example.com      | USER  | [View] [Delete]│
└─────────────────────────────────────────────────┘
```

**Features:**
- ✅ View complete list of all users
- ✅ See each user's email address
- ✅ See each user's role (USER or ADMIN)
- ✅ Color-coded role badges (Admin = red, User = cyan)

---

### **🔍 3. Inspect a Single User's Data**

Click **"View Transactions"** button for any user:

```
┌─────────────────────────────────────────────────┐
│  Transactions for: john@example.com              │
│                                              [✕] │
│  ────────────────────────────────────────────── │
│  Date       | Name    | Type   | Category | Amt │
│  ────────────────────────────────────────────── │
│  2024-01-15 | Salary  | INCOME | Salary   | +₹50K│
│  2024-01-10 | Rent    | EXPENSE| Housing  | -₹15K│
│  2024-01-05 | Food    | EXPENSE| Food     | -₹2K │
└─────────────────────────────────────────────────┘
```

**You Can See:**
- ✅ Complete transaction history for any user
- ✅ Transaction date, name, type, category, and amount
- ✅ Color coding (green for income, red for expenses)
- ✅ Formatted currency display (₹)

**This is PRIVATE data** that only admins can access!

---

### **🏷️ 4. View All Categories**

Click **"View All"** button in the Categories card:

```
┌─────────────────────────────────────────────────┐
│  🏷️ All Categories                          [✕] │
│  ────────────────────────────────────────────── │
│  Category                    | Usage Count      │
│  ────────────────────────────────────────────── │
│  Food                        | 45 times         │
│  Rent                        | 12 times         │
│  Savings - Vacation          | 8 times          │
│  Transportation              | 23 times         │
│  Entertainment               | 15 times         │
└─────────────────────────────────────────────────┘
```

**You Can See:**
- ✅ Every unique category created by any user
- ✅ How many times each category has been used
- ✅ Includes custom categories (like "Savings - Vacation")
- ✅ Sorted list of all categories across the platform

---

### **🧹 5. Delete Any User**

Click **"Delete"** button for any user:

```
┌─────────────────────────────────────────────────┐
│  Are you sure you want to delete:               │
│  john@example.com?                              │
│                                                  │
│  This action cannot be undone and will delete   │
│  all their data (transactions, budgets,         │
│  savings goals).                                │
│                                                  │
│          [Cancel]    [Delete User]              │
└─────────────────────────────────────────────────┘
```

**What Gets Deleted:**
- ✅ User account
- ✅ **All their transactions**
- ✅ **All their budgets**
- ✅ **All their savings goals**
- ✅ Everything associated with that user

**⚠️ Important:**
- Cannot be undone
- Cascade delete removes all related data
- Admin users can also be deleted (but with confirmation)

---

## 🔒 **Backend Requirements**

For the admin portal to work, your **Spring Boot backend** must have these endpoints:

### **1. Admin Summary**
```java
GET /api/admin/summary
Response: {
    "totalUsers": 15,
    "totalTransactions": 342
}
```

### **2. Get All Users**
```java
GET /api/admin/users
Response: [
    {
        "id": 1,
        "email": "john@example.com",
        "role": "USER"
    },
    ...
]
```

### **3. Get User Transactions**
```java
GET /api/admin/users/{userId}/transactions
Response: [
    {
        "id": 1,
        "name": "Salary",
        "type": "INCOME",
        "amount": 50000.00,
        "category": "Salary",
        "date": "2024-01-15"
    },
    ...
]
```

### **4. Get All Categories**
```java
GET /api/admin/categories
Response: [
    {
        "category": "Food",
        "count": 45
    },
    {
        "category": "Rent",
        "count": 12
    },
    ...
]
```

### **5. Delete User**
```java
DELETE /api/admin/users/{userId}
Response: 200 OK (with cascade delete)
```

---

## 🛡️ **Security Configuration**

Your backend should have:

### **1. Role-Based Access**
```java
@PreAuthorize("hasRole('ADMIN')")
@GetMapping("/admin/summary")
public ResponseEntity<?> getAdminSummary() {
    // Only accessible to ADMIN users
}
```

### **2. JWT Token Check**
All admin endpoints should verify:
- Valid JWT token
- User has ADMIN role
- Token not expired

### **3. CORS Configuration**
Allow frontend origin:
```java
@CrossOrigin(origins = "http://localhost:5174")
```

---

## ✅ **Testing Checklist**

### **Step 1: Setup**
- [ ] Backend running on port 8081
- [ ] Frontend running on port 5174
- [ ] Database has at least one ADMIN user
- [ ] User has verified email

### **Step 2: Login & Access**
- [ ] Sign in with admin account
- [ ] See "⚙️ Admin" link in navbar
- [ ] Click Admin link
- [ ] Admin portal loads successfully

### **Step 3: Dashboard Statistics**
- [ ] See "Total Users" count
- [ ] See "Total Transactions" count
- [ ] Click "View All" in Categories card
- [ ] Categories modal opens
- [ ] See list of all categories with counts

### **Step 4: User Management**
- [ ] See list of all users
- [ ] User emails are displayed
- [ ] Roles are shown (USER/ADMIN)
- [ ] Role badges are color-coded

### **Step 5: View User Data**
- [ ] Click "View Transactions" for a user
- [ ] Modal opens showing user's transactions
- [ ] Transactions show: date, name, type, category, amount
- [ ] Close modal works

### **Step 6: Delete User**
- [ ] Click "Delete" for a user
- [ ] Confirmation dialog appears
- [ ] Confirm deletion
- [ ] Success message shows
- [ ] User removed from list
- [ ] Backend confirms all user data deleted

### **Step 7: Access Control**
- [ ] Logout from admin account
- [ ] Login as regular USER
- [ ] Admin link NOT visible in navbar
- [ ] Try accessing `/admin` directly
- [ ] Should redirect or show access denied

---

## 🎓 **Summary of Admin Capabilities**

✅ **View Dashboard Statistics**
- Total users registered
- Total transactions logged
- Access to all categories

✅ **See All Users**
- Complete user list
- Email addresses
- User roles

✅ **Inspect User Data**
- View any user's transaction history
- See private financial data
- Transaction details: date, name, type, category, amount

✅ **View All Categories**
- Every unique category created
- Usage count for each category
- Cross-platform category analytics

✅ **Delete Users**
- Remove any user account
- Cascade delete: transactions, budgets, savings goals
- Permanent deletion with confirmation

---

## 🚨 **Common Issues & Solutions**

### **Issue: Admin link not showing**
**Solution:**
1. Check localStorage: Does user object have `role: "ADMIN"`?
2. Check database: Is user's role set to `ADMIN`?
3. Try logout and login again
4. Check browser console for errors

### **Issue: 403 Forbidden on admin endpoints**
**Solution:**
1. Backend not recognizing user as admin
2. Check JWT token includes role
3. Verify `@PreAuthorize("hasRole('ADMIN')")` in backend
4. Check Spring Security configuration

### **Issue: Categories not loading**
**Solution:**
1. Backend must have `/api/admin/categories` endpoint
2. Endpoint should return array of `{category, count}`
3. Check if backend has implemented category aggregation

### **Issue: Delete user not working**
**Solution:**
1. Backend must implement cascade delete
2. Database foreign keys must support ON DELETE CASCADE
3. Check backend logs for constraint violations

---

## 🎉 **You're Ready!**

The admin portal is now fully functional with all features:
- ✅ Dashboard statistics
- ✅ User management
- ✅ Transaction inspection
- ✅ Category analytics
- ✅ User deletion with cascade

**Just make sure:**
1. Your user has `role: "ADMIN"` in database
2. Backend returns role in signin response
3. Backend has all required admin endpoints
4. You logout and login again to see admin link

**Happy Admin-ing! 🛡️**
