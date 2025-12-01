# FinanceTracker - Visual Flow Diagrams & Quick Reference

## 🎯 Quick Architecture Diagram

```
BROWSER (Frontend)
    ↓ User Action (Click, Submit Form)
    ↓
DJANGO SERVER
    ├─ URL Router (urls.py)
    │   ↓
    ├─ View Function (views.py)
    │   ├─ Extract data from request
    │   ├─ Process business logic
    │   └─ Query database
    │       ↓
    ├─ Models (models.py)
    │   ↓ ORM Query
    │
DATABASE (SQLite)
    ├─ Read/Write data
    └─ Return results
    ↑
Response to Browser
    ↓
Render Template (HTML)
    ↓
Display to User
```

---

## 🔄 Request-Response Cycle (Simplified)

```
1. USER INTERACTION
   User fills form → Clicks Submit
   
2. HTTP REQUEST
   Browser sends: POST /expenses
   Data: {name, amount, category, date}
   
3. DJANGO PROCESSES
   - URL routing matches /expenses
   - expenses() view function called
   - Extract POST data
   - Query database for category
   - Update account balance
   - Create expense record
   
4. DATABASE
   - 4 database operations
   - Data persisted
   
5. HTTP RESPONSE
   Redirect to /expenses page
   
6. DISPLAY
   Browser shows updated expense list
```

---

## 📊 Data Flow for Each Feature

### INCOME MANAGEMENT
```
User ─────────┐
               │
        ┌──────┴─────────┐
        │                │
   Add Income    Edit/Delete Income
        │                │
        └──────┬─────────┘
               ↓
        View: income()
               ↓
    ┌──────────┴──────────┐
    │                     │
 Add: Create Income   Edit: Update Income
 Update Balance +     Update Balance ±
               │
               ↓
        Database Store
               │
               ↓
        Render Template
               │
               ↓
        Display Income List
```

### EXPENSE MANAGEMENT
```
User ─────────┐
               │
        ┌──────┴─────────┐
        │                │
   Add Expense   Edit/Delete Expense
        │                │
        └──────┬─────────┘
               ↓
        View: expenses()
               ↓
    ┌──────────┴──────────┐
    │                     │
 Add: Create Expense  Edit: Update Expense
 Update Balance -     Update Balance ±
               │
               ↓
        Database Store
               │
               ↓
        Render Template
               │
               ↓
        Display Expense List
```

### DASHBOARD
```
User visits /dashboard
        ↓
   View: dashboard()
        ↓
    ┌───┴───┬───┬───┐
    │       │   │   │
  Balance  Categories  10-Day Data
    │       │   │   │
    └───┬───┴───┴───┘
        ↓
  Aggregate Data
        ↓
  Send to Template
        ↓
  Render with Charts (JS)
        ↓
  Display Dashboard
```

---

## 🗂️ URL Routes & Views Mapping

```
URL Pattern              View Function      Method      Purpose
───────────────────────────────────────────────────────────────
/                        index()            GET         Landing page
/signup                  signup()           GET/POST    Register user
/login                   login()            GET/POST    Login user
/logout                  logout()           GET         Logout user

/dashboard               dashboard()        GET         Show dashboard
/incomes                 income()           GET/POST    List/Add income
/expenses                expenses()         GET/POST    List/Add expense

/edit-income/<id>        edit_income()      GET/POST    Edit income
/edit-expense/<id>       edit_expense()     GET/POST    Edit expense

/delete-income/<id>      delete_income()    GET         Delete income
/delete-expense/<id>     delete_expense()   GET         Delete expense

/add-income-category     add_income_cat()   GET/POST    Create category
/add-expense-category    add_expense_cat()  GET/POST    Create category

/profile                 profile()          GET/POST    User profile
/settings                settings()         GET/POST    App settings

/income-report/<type>    income_report()    GET         Generate report
/expense-report/<type>   expense_report()   GET         Generate report
```

---

## 🔐 Authentication Flow

```
┌─────────────────┐
│   Start Here    │
└────────┬────────┘
         │
         ↓
    ┌────────────────┐
    │ Is User Logged?│
    └────┬──────┬────┘
         │      │
       YES     NO
         │      │
         │      ↓
         │   Redirect to /
         │      │
         │      ↓
         │   Login Page
         │      │
         │      ↓
         │   User submits form
         │      │
         │      ↓
         │   Validate credentials
         │      │
         │      ├─ Wrong: Show error
         │      └─ Correct: Create session
         │      
         ↓
    User Authenticated
         │
         ↓
    Allow Access to Views
         │
         ↓
    Can see personal data only
```

---

## 💾 Database Query Examples

### Adding an Expense
```python
# Step 1: Get category (validate ownership)
category = ExpenseCategory.objects.get(
    user=request.user.id, 
    id=2
)
# SQL: SELECT * FROM FinTech_expensecategory 
#      WHERE user_id=5 AND id=2

# Step 2: Get account
account = Account.objects.get(user=request.user.id)
# SQL: SELECT * FROM FinTech_account 
#      WHERE user_id=5

# Step 3: Update balance
account.balance -= 500
account.save()
# SQL: UPDATE FinTech_account 
#      SET balance=balance-500 
#      WHERE user_id=5

# Step 4: Create expense
Expense.objects.create(
    name="Lunch",
    user=request.user,
    category=category,
    amount=500,
    date="2025-11-30",
    note="Cafe"
)
# SQL: INSERT INTO FinTech_expense 
#      (name, user_id, category_id, amount, date, note) 
#      VALUES ('Lunch', 5, 2, 500, '2025-11-30', 'Cafe')
```

### Retrieving Expenses
```python
# Get all expenses
expenses = Expense.objects.filter(user=request.user.id)
# SQL: SELECT * FROM FinTech_expense WHERE user_id=5

# Get last 10 days
from datetime import date, timedelta
recent = Expense.objects.filter(
    user=request.user.id,
    date__gte=date.today()-timedelta(days=10)
)
# SQL: SELECT * FROM FinTech_expense 
#      WHERE user_id=5 AND date >= '2025-11-20'

# Get by category
food_expenses = Expense.objects.filter(
    user=request.user.id,
    category__name="Food"
)
# SQL: SELECT E.* FROM FinTech_expense E
#      JOIN FinTech_expensecategory C ON E.category_id=C.id
#      WHERE E.user_id=5 AND C.name='Food'
```

---

## 🎨 HTML Form Flow

```
┌─ User visits /expenses page
│
├─ Template loads (expense.html)
│
├─ Django renders:
│  ├─ Form with input fields
│  ├─ Categories dropdown (from database)
│  └─ Button to submit
│
├─ User fills form
│
├─ User clicks "Add Expense"
│
├─ Browser collects form data:
│  ├─ name: "Lunch"
│  ├─ amount: "500"
│  ├─ category: "2"
│  ├─ date: "2025-11-30"
│  └─ note: "Cafe"
│
├─ Form submitted as POST request to /expenses
│
├─ Django view processes (see above)
│
└─ Page reloads with new expense
```

---

## 🔄 Edit Expense Flow

```
User clicks "Edit" button on expense
         ↓
GET /edit-expense/15
         ↓
View: edit_expense(request, id=15)
         ↓
Query: Expense.objects.get(id=15)
         ↓
Render template with:
  - Expense data filled in form
  - All categories dropdown
         ↓
User modifies data
         ↓
Form submitted as POST
         ↓
View processes:
  ├─ Get old expense: old_amount = 1000
  ├─ Get new amount: new_amount = 500
  ├─ Calculate difference: 500 (old > new)
  ├─ Update balance: balance += 500 (refund)
  ├─ Update expense record
  └─ Save changes
         ↓
Redirect to /expenses
         ↓
Show updated expense list
```

---

## 📈 Dashboard Data Aggregation

```
User visits /dashboard
         ↓
View: dashboard()
         ↓
┌────────┴────────┐
│                 │
Get Balance    Get Expenses By Category
│                 │
SELECT balance    SELECT category_id, SUM(amount)
FROM account      FROM expense
WHERE user=5      GROUP BY category_id
│                 │
└────────┬────────┘
         ↓
Get Last 10 Days Data
         ├─ Day 1: Income=1000, Expense=500
         ├─ Day 2: Income=0,    Expense=300
         ├─ Day 3: Income=500,  Expense=100
         └─ ...
         ↓
Aggregate & Format
         │
         ├─ Category List: [Food, Transport, Entertainment]
         ├─ Category Totals: [1000, 2000, 500]
         ├─ 10-Day Dates: [20Nov, 21Nov, 22Nov, ...]
         ├─ 10-Day Income: [1000, 0, 500, ...]
         └─ 10-Day Expense: [500, 300, 100, ...]
         ↓
Render template with data
         ↓
JavaScript creates charts
         ↓
Display interactive dashboard
```

---

## 🗄️ Database Schema Relationships

```
┌─────────────────┐
│      User       │ (Django built-in)
│                 │
│ - id (PK)       │
│ - username      │
│ - password      │
│ - email         │
└────────┬────────┘
         │
         ├──────────────────────────────┐
         │                              │
         ↓                              ↓
┌─────────────────┐          ┌──────────────────┐
│   Account       │          │  IncomeCategory  │
│                 │          │                  │
│ - id (PK)       │          │ - id (PK)        │
│ - user_id (FK)  │          │ - user_id (FK)   │
│ - name          │          │ - name           │
│ - balance       │          └──────────────────┘
│ - details       │                   ↑
└─────────────────┘                   │
         ↑                            │
         │                    ┌───────┴────────┐
         │                    │                │
    Update by ←─────────────┐ Has many
                │            │
┌──────────────┴────────┐   │
│     Income            │   │
│                       │   │
│ - id (PK)             │   │
│ - user_id (FK)  ──────┘   │
│ - name                     │
│ - amount                   │
│ - category_id (FK) ────────┘
│ - date
│ - note
└───────────────────────┘

         ┌──────────────────────────────┐
         │                              │
         ↓                              ↓
┌─────────────────┐          ┌──────────────────┐
│   Budget        │          │ ExpenseCategory  │
│                 │          │                  │
│ - id (PK)       │          │ - id (PK)        │
│ - user_id (FK)  │          │ - user_id (FK)   │
│ - name          │          │ - name           │
│ - balance       │          └──────────────────┘
│ - details       │                   ↑
└─────────────────┘                   │
         ↑                    ┌───────┴────────┐
         │                    │                │
    Budget for ←────────────┐ Has many
                │            │
         ┌──────┴──────────┐ │
         │                 │ │
┌────────┴─────────────┐   │ │
│     Expense          │   │ │
│                      │   │ │
│ - id (PK)            │   │ │
│ - user_id (FK) ──────┤   │ │
│ - name               │   │ │
│ - amount             │   │ │
│ - category_id (FK) ──┴───┘ │
│ - date                      │
│ - note                      │
└─────────────────────────────┘
```

---

## 📝 Common Django Patterns Used

### Pattern 1: Authentication Check
```python
if request.user.is_authenticated:
    # User logged in - show data
else:
    # User not logged - redirect to login
    return redirect("/")
```

### Pattern 2: Data Filtering by User
```python
# Ensure user can only see their own data
user_expenses = Expense.objects.filter(user=request.user.id)
```

### Pattern 3: Get or 404
```python
# If not found, show 404 error
expense = get_object_or_404(Expense, id=id)
```

### Pattern 4: Form Processing
```python
if request.method == "POST":
    # Extract and process
    data = request.POST['field_name']
else:
    # Show form
    return render(request, "template.html", data)
```

### Pattern 5: Redirect After Action
```python
# Good practice: After POST, redirect to GET
return redirect('/expenses')
```

---

## 🎓 What Each File Does

| File | Purpose | Key Content |
|------|---------|------------|
| `manage.py` | Django management tool | Run server, migrations |
| `settings.py` | Project configuration | Apps, middleware, database |
| `urls.py` (main) | Main URL routes | Include FinTech URLs |
| `FinTech/urls.py` | App URL routes | All feature endpoints |
| `FinTech/views.py` | Business logic | 461 lines of code |
| `FinTech/models.py` | Database tables | 7 models defined |
| `templates/*.html` | User interface | 8 HTML files |
| `static/*.css` | Styling | 10 CSS files |
| `static/*.js` | Frontend logic | 3+ JS files |
| `db.sqlite3` | Database | Stores all data |

---

## 🚀 Step-by-Step Execution Example

### Adding a $500 Expense for Lunch

```
STEP 1 - Browser
─────────────────
User fills form:
- Name: "Lunch"
- Amount: 500
- Category: "Food"
- Date: "2025-11-30"
- Note: "At Cafe"

STEP 2 - HTTP Request
──────────────────────
POST /expenses HTTP/1.1
Content-Type: application/x-www-form-urlencoded

name=Lunch&amount=500&category=2&date=2025-11-30&note=At+Cafe

STEP 3 - Django URL Routing
────────────────────────────
URL: /expenses
Pattern: path('expenses', views.expenses, name="expenses")
Match: YES → Call views.expenses()

STEP 4 - View Execution
────────────────────────
def expenses(request):
    if request.user.is_authenticated:  # ✓ TRUE (user logged in)
        if request.method == "POST":   # ✓ TRUE
            name = "Lunch"             # Extract POST data
            amount = "500"
            category_id = "2"
            ...
            
            # Query 1: Get category
            category = ExpenseCategory.objects.get(
                user=5,                # Current user ID
                id=2                   # Selected category
            )
            # Result: Food category object
            
            # Query 2: Get account
            my_account = Account.objects.get(user=5)
            # Result: User's account with balance=5000
            
            # Query 3: Update balance
            my_account.balance -= 500  # 5000 - 500 = 4500
            my_account.save()
            # SQL: UPDATE account SET balance=4500 WHERE user_id=5
            
            # Query 4: Create expense
            Expense.objects.create(
                name="Lunch",
                user=User(id=5),
                category=Food,
                amount=500,
                date="2025-11-30",
                note="At Cafe"
            )
            # SQL: INSERT INTO expense VALUES (...)
            
            return redirect('/expenses')  # Redirect

STEP 5 - Database Operations
─────────────────────────────
DB receives 4 operations:
1. SELECT from expensecategory WHERE id=2
2. SELECT from account WHERE user_id=5
3. UPDATE account SET balance=4500
4. INSERT into expense

All operations complete successfully

STEP 6 - Redirect Response
───────────────────────────
HTTP/1.1 302 Found
Location: /expenses

Browser follows redirect

STEP 7 - Fetch Updated Data
────────────────────────────
GET /expenses HTTP/1.1

Django router → views.expenses()

expenses = Expense.objects.filter(user=5)
# SQL: SELECT * FROM expense WHERE user_id=5
# Result: 5 expenses (including new Lunch expense)

categories = ExpenseCategory.objects.filter(user=5)

return render(request, "expense.html", {
    "expenses": expenses,
    "categories": categories
})

STEP 8 - Template Rendering
────────────────────────────
{% for expense in expenses %}
    <tr>
        <td>{{ expense.name }}</td>           <!-- Lunch -->
        <td>{{ expense.amount }}</td>         <!-- 500 -->
        <td>{{ expense.category.name }}</td>  <!-- Food -->
        <td>{{ expense.date }}</td>           <!-- 2025-11-30 -->
    </tr>
{% endfor %}

Generates HTML table with all expenses

STEP 9 - HTTP Response
──────────────────────
HTTP/1.1 200 OK
Content-Type: text/html

<html>
  <body>
    <table>
      <tr>
        <td>Lunch</td>
        <td>500</td>
        <td>Food</td>
        <td>2025-11-30</td>
      </tr>
      <!-- More expenses -->
    </table>
  </body>
</html>

STEP 10 - Browser Rendering
────────────────────────────
Browser displays table:

┌────────────────────────────────┐
│ Lunch    │ 500  │ Food │ 2025-11-30 │ ← NEW!
│ Previous │ ...  │  ... │ ...        │
└────────────────────────────────┘

User sees the new expense added! ✅

STEP 11 - Backend Database State
─────────────────────────────────
account table:
│ id │ user_id │ balance │
├────┼─────────┼─────────┤
│ 1  │ 5       │ 4500    │ ← Updated!

expense table:
│ id │ user_id │ name  │ amount │ category_id │ date       │
├────┼─────────┼───────┼────────┼─────────────┼────────────┤
│ 1  │ 5       │ Movie │ 200    │ 3           │ 2025-11-29 │
│ 2  │ 5       │ Food  │ 150    │ 1           │ 2025-11-29 │
│ 3  │ 5       │ Lunch │ 500    │ 1           │ 2025-11-30 │ ← NEW!
└────┴─────────┴───────┴────────┴─────────────┴────────────┘

All data persisted! ✅
```

---

## 💡 Key Learning Points

1. **Request-Response Cycle**: Every user action triggers HTTP request → processing → response
2. **Authentication**: Only logged-in users can access features
3. **Authorization**: Users only see their own data (filtered by user_id)
4. **CRUD Operations**: Create, Read, Update, Delete operations for data
5. **Database Relations**: Foreign keys connect models
6. **Template Context**: Backend passes data to templates as context dictionary
7. **URL Routing**: URLs map to view functions
8. **Security**: Validation and authorization at each step

---

## 🎯 Practice Questions for Students

1. What happens when you click "Add Expense"?
2. How does Django know which user to show data for?
3. What is a Foreign Key and why is it used?
4. Explain the flow from form submission to database storage.
5. How is the user's balance updated?
6. What is the difference between GET and POST requests?
7. Why does the app redirect after adding an expense?
8. How are templates rendered with dynamic data?

