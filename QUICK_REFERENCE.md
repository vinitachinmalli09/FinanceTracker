# FinanceTracker - Quick Reference Guide

## 📋 Project Files Quick Map

```
FinanceTracker Project
│
├── 📄 PROJECT_EXPLANATION.md        ← Read this first! Complete overview
├── 📄 FLOW_DIAGRAMS.md              ← Visual diagrams of data flow
├── 📄 TEACHING_SCRIPT.md            ← Full presentation script
├── 📄 QUICK_REFERENCE.md            ← This file
│
├── 🔧 Backend Code
│   ├── manage.py                    ← Django management tool
│   ├── db.sqlite3                   ← Database (stores all data)
│   │
│   ├── FinanceTracker/              ← Main project config
│   │   ├── settings.py              ← Project settings
│   │   ├── urls.py                  ← Main URL routes
│   │   ├── wsgi.py                  ← Web server config
│   │   └── asgi.py                  ← Async server config
│   │
│   └── FinTech/                     ← Main app (business logic)
│       ├── models.py                ← Database models
│       ├── views.py                 ← View functions
│       ├── urls.py                  ← App routes
│       ├── admin.py                 ← Django admin
│       └── migrations/              ← Database changes
│
├── 🎨 Frontend Code
│   ├── templates/                   ← HTML files
│   │   ├── index.html               ← Landing page
│   │   ├── dashboard.html           ← Dashboard
│   │   ├── income.html              ← Income list
│   │   ├── expense.html             ← Expense list
│   │   ├── profile.html             ← User profile
│   │   └── settings.html            ← Settings
│   │
│   └── static/                      ← CSS and JavaScript
│       ├── styles.css               ← Global styles
│       ├── dashboard.js             ← Dashboard logic
│       ├── script.js                ← Global scripts
│       └── (other CSS/JS)
│
└── 📦 Dependencies
    └── requirements.txt             ← Python packages needed
```

---

## 🗄️ Database Models at a Glance

### Model Relationships

```
User (Django built-in)
  ↓ (One user can have many...)
  ├→ Income
  ├→ Expense
  ├→ Account
  ├→ Budget
  ├→ IncomeCategory
  └→ ExpenseCategory
```

### Models Summary Table

| Model | Purpose | Key Fields | Notes |
|-------|---------|-----------|-------|
| **User** | Store user accounts | username, password, email | Django built-in |
| **Account** | Track balance | user, balance, name | One per user |
| **IncomeCategory** | Categorize income | name, user | User-specific |
| **Income** | Record income | user, amount, date, category, note | User-specific |
| **ExpenseCategory** | Categorize expenses | name, user | User-specific |
| **Expense** | Record expenses | user, amount, date, category, note | User-specific |
| **Budget** | Track budgets | user, balance, name | User-specific |

---

## 🔄 Views Quick Reference

### All View Functions

| URL | View Function | Method | Purpose |
|-----|---------------|--------|---------|
| / | `index()` | GET | Landing page, login, signup |
| /signup | `signup()` | GET/POST | Register new user |
| /login | `login()` | GET/POST | Login user |
| /logout | `logout()` | GET | Logout user |
| /dashboard | `dashboard()` | GET | Show financial overview |
| /incomes | `income()` | GET/POST | List incomes / Add income |
| /expenses | `expenses()` | GET/POST | List expenses / Add expense |
| /edit-income/<id> | `edit_income()` | GET/POST | Edit income |
| /edit-expense/<id> | `edit_expense()` | GET/POST | Edit expense |
| /delete-income/<id> | `delete_income()` | GET | Delete income |
| /delete-expense/<id> | `delete_expense()` | GET | Delete expense |
| /add-income-category | `add_income_category()` | GET/POST | Create income category |
| /add-expense-category | `add_expense_category()` | GET/POST | Create expense category |
| /remove-income-category/<id> | `remove_income_category()` | GET | Delete income category |
| /remove-expense-category/<id> | `remove_expense_category()` | GET | Delete expense category |
| /profile | `profile()` | GET/POST | View/edit user profile |
| /settings | `settings()` | GET/POST | App settings |
| /income-report/<duration> | `income_report()` | GET | Generate income report |
| /expense-report/<duration> | `expense_report()` | GET | Generate expense report |

---

## 📊 Feature Comparison

### Adding Income vs Adding Expense

```
ADD INCOME                          ADD EXPENSE
──────────────────────────────────────────────────
1. Get form data                   1. Get form data
2. Validate category               2. Validate category
3. balance += amount        VS     3. balance -= amount
4. Create Income record           4. Create Expense record
5. Redirect to income list        5. Redirect to expense list
```

Key difference: **Balance increases (+) for income, decreases (-) for expenses**

---

## 🔐 Security Checklist

### Every View Should Have:

```
✅ Authentication check
   if not request.user.is_authenticated:
       return redirect("/")

✅ Data filtering by user
   objects.filter(user=request.user.id)

✅ Input validation
   Check category belongs to user

✅ CSRF token in forms
   {% csrf_token %}

✅ No direct database access
   Use ORM (Django models)
```

---

## 🚀 Common Code Patterns

### Pattern 1: Check Authentication
```python
if request.user.is_authenticated:
    # User is logged in
else:
    # Redirect to login
    return redirect("/")
```

### Pattern 2: Get User's Data Only
```python
# Get all expenses for current user
expenses = Expense.objects.filter(user=request.user.id)
```

### Pattern 3: Handle Form Submission
```python
if request.method == "POST":
    # Process form
    data = request.POST['field_name']
    # Do something
else:
    # Show empty form
    return render(request, "template.html")
```

### Pattern 4: Create and Save
```python
MyModel.objects.create(
    user=request.user,
    name="value",
    amount=100
)
```

### Pattern 5: Update Existing
```python
obj = MyModel.objects.get(id=id)
obj.name = "new value"
obj.save()
```

### Pattern 6: Delete
```python
obj = MyModel.objects.get(id=id)
obj.delete()
```

### Pattern 7: Redirect After Action
```python
# Good practice: POST → redirect to GET
return redirect('/expenses')
```

### Pattern 8: Render Template with Data
```python
return render(request, "template.html", {
    "variable1": value1,
    "variable2": value2
})
```

---

## 📝 Important Django Terms

| Term | Meaning | Example |
|------|---------|---------|
| **Model** | Database table definition | `class Expense(models.Model):` |
| **View** | Function handling request | `def expenses(request):` |
| **Template** | HTML file with variables | `{{ expense.name }}` |
| **ORM** | Query database without SQL | `Expense.objects.filter()` |
| **QuerySet** | Result of database query | `queryset = Expense.objects.all()` |
| **Migration** | Database schema change | `python manage.py migrate` |
| **URL Pattern** | Map URL to view | `path('expenses', views.expenses)` |
| **Context** | Data sent to template | `{"expenses": expenses}` |
| **GET** | Fetch data (safe) | Form submission without data |
| **POST** | Send data (modifies) | Form submission with data |
| **Redirect** | Send user to new URL | `return redirect('/expenses')` |
| **Render** | Convert template to HTML | `return render(request, "...")` |

---

## 🔄 Complete Data Flow for Each Operation

### ADD EXPENSE: 7 Step Flow
```
1. User fills form & clicks submit
2. Browser POST /expenses with data
3. Django view extracts: name, amount, category, date
4. View queries: ExpenseCategory.objects.get() [validation]
5. View updates: account.balance -= amount
6. View creates: Expense.objects.create()
7. View redirects to /expenses (to GET request)
8. Browser loads expense list with new item
```

### EDIT EXPENSE: 6 Step Flow
```
1. User clicks Edit, gets form filled with current data
2. User modifies and submits POST /edit-expense/<id>
3. View calculates: new_amount - old_amount = difference
4. View updates: account.balance += difference
5. View updates: expense.save()
6. View redirects to /expenses
```

### DELETE EXPENSE: 3 Step Flow
```
1. User clicks Delete
2. View gets: expense amount
3. View does: account.balance += expense.amount [refund]
4. View deletes: expense.delete()
5. View redirects to /expenses
```

### VIEW DASHBOARD: 5 Step Flow
```
1. User visits /dashboard
2. View queries: balance, expenses by category, last 10 days
3. View aggregates: sums, groups, formats
4. View sends to template: context dict
5. Template renders with JavaScript charts
```

---

## 💻 Commands You Need to Know

### Setup Project
```bash
# Create virtual environment
python -m venv venv

# Activate it (Windows)
.\venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Django Commands
```bash
# Run development server
python manage.py runserver

# Apply migrations (update database)
python manage.py migrate

# Create new migration (after model changes)
python manage.py makemigrations

# Create admin user
python manage.py createsuperuser

# Access Django shell
python manage.py shell

# Run tests
python manage.py test
```

### Database
```bash
# Access SQLite shell
sqlite3 db.sqlite3

# Show all tables
.tables

# Show table schema
.schema FinTech_expense

# Query data
SELECT * FROM FinTech_expense LIMIT 5;
```

---

## 🎯 Quick Troubleshooting

| Problem | Likely Cause | Solution |
|---------|--------------|----------|
| 404 Not Found | Wrong URL or missing route | Check urls.py |
| 500 Server Error | View has exception | Check console output |
| No data showing | User not authenticated | Check `if request.user.is_authenticated` |
| Seeing others' data | Missing user filter | Add `.filter(user=request.user.id)` |
| Form not submitting | Missing CSRF token | Add `{% csrf_token %}` in form |
| Balance wrong | Logic error in update | Check +/- signs |
| Slow page | Too many database queries | Use `select_related()` |
| Can't add data | Form validation failed | Check field requirements |

---

## 🧮 Balance Calculation Logic

### Rule 1: Adding Income
```
new_balance = old_balance + income_amount
```
Example: balance=1000, add income=500 → balance=1500

### Rule 2: Adding Expense
```
new_balance = old_balance - expense_amount
```
Example: balance=1000, add expense=500 → balance=500

### Rule 3: Editing Expense (Increase Amount)
```
old_balance = 1000
old_expense = 300
new_expense = 500
difference = 500 - 300 = 200 (more expensive)
new_balance = 1000 - 200 = 800 ✓

Code: balance -= (new_expense - old_expense)
```

### Rule 4: Editing Expense (Decrease Amount)
```
old_balance = 800
old_expense = 500
new_expense = 300
difference = 500 - 300 = 200 (less expensive)
new_balance = 800 + 200 = 1000 ✓

Code: if new < old:
        balance += (old - new)
      else:
        balance -= (new - old)
```

---

## 📊 Database Query Examples

### Get User's Data
```python
# All expenses for user
Expense.objects.filter(user=request.user.id)

# All income for user
Income.objects.filter(user=request.user.id)

# User's account
Account.objects.get(user=request.user.id)
```

### Filter by Date
```python
from datetime import date, timedelta

# Last 10 days
Expense.objects.filter(
    user=request.user.id,
    date__gte=date.today()-timedelta(days=10)
)

# Today
Expense.objects.filter(
    user=request.user.id,
    date=date.today()
)

# This month
from datetime import datetime
this_month = datetime.now().month
Expense.objects.filter(
    user=request.user.id,
    date__month=this_month
)
```

### Aggregate Data
```python
# Total expenses
total = sum([e.amount for e in expenses])

# Group by category
by_category = {}
for expense in expenses:
    cat = expense.category.name
    if cat not in by_category:
        by_category[cat] = 0
    by_category[cat] += expense.amount

# Average
average = total / len(expenses)
```

---

## 🎨 Template Basics

### Variables
```html
{{ variable_name }}          <!-- Display value -->
{{ object.property }}        <!-- Access object properties -->
{{ value|default:"N/A" }}    <!-- Default if empty -->
{{ value|floatformat:2 }}    <!-- Format decimal to 2 places -->
```

### Loops
```html
{% for item in items %}
    <li>{{ item.name }}: {{ item.amount }}</li>
{% endfor %}
```

### Conditionals
```html
{% if balance > 0 %}
    <p>You have money!</p>
{% else %}
    <p>You're broke!</p>
{% endif %}
```

### Forms
```html
<form method="POST">
    {% csrf_token %}
    <input type="text" name="amount">
    <button type="submit">Submit</button>
</form>
```

### Static Files
```html
{% load static %}
<link rel="stylesheet" href="{% static 'styles.css' %}">
<script src="{% static 'script.js' %}"></script>
```

---

## 🔗 File Dependencies

### URLs → Views
```
urls.py defines routes
    ↓
views.py has matching function names
    ↓
View returns response (render or redirect)
```

### Views → Templates
```
View calls: render(request, "template.html", context)
    ↓
Django looks in: templates/ folder
    ↓
Template file found: "template.html"
    ↓
Template rendered with context data
```

### Views → Models
```
View calls: Model.objects.filter()
    ↓
Django ORM translates to SQL
    ↓
SQLite database executes query
    ↓
Results returned to view
    ↓
View processes and sends to template
```

---

## 🎓 Learning Progression

### Day 1: Understanding Basics
- [ ] Understand what Django is
- [ ] Understand MTV architecture
- [ ] Read PROJECT_EXPLANATION.md
- [ ] Run the app, explore features

### Day 2: Database
- [ ] Understand each model
- [ ] Learn Foreign Keys
- [ ] Read models.py carefully
- [ ] Try queries in Django shell

### Day 3: Views
- [ ] Trace a single feature flow
- [ ] Understand request processing
- [ ] Learn form handling
- [ ] Read FLOW_DIAGRAMS.md

### Day 4: Security
- [ ] Understand authentication
- [ ] Understand authorization
- [ ] Trace data filtering
- [ ] Learn CSRF protection

### Day 5: Deep Dive
- [ ] Read entire views.py
- [ ] Try to add new feature
- [ ] Fix security issues
- [ ] Optimize queries

### Week 2: Mastery
- [ ] Extend with new models
- [ ] Deploy to production
- [ ] Add tests
- [ ] Handle edge cases

---

## 📚 Additional Learning Resources

- Django Official Docs: https://docs.djangoproject.com/
- Database Design: Learn normalization
- SQL Basics: Learn SELECT, INSERT, UPDATE, DELETE
- HTTP: Learn GET vs POST
- HTML/CSS/JS: Frontend basics
- Security: OWASP Top 10

---

## ✅ Project Checklist

### To Understand This Project:
- [ ] Read PROJECT_EXPLANATION.md (30 min)
- [ ] Review FLOW_DIAGRAMS.md (20 min)
- [ ] Watch TEACHING_SCRIPT.md (30 min)
- [ ] Review this QUICK_REFERENCE.md (15 min)
- [ ] Run the application and test features (30 min)
- [ ] Read models.py and understand each field (20 min)
- [ ] Trace one complete feature from front to back (30 min)
- [ ] Read a view function and explain line by line (20 min)
- [ ] Try to add a new feature (60 min)
- [ ] Fix or improve something (60 min)

**Total: ~4 hours**

---

## 🎯 Key Points to Remember

```
1. Every action starts with USER INTERACTION
2. Browser sends HTTP REQUEST with data
3. Django ROUTES to correct VIEW
4. View EXTRACTS and VALIDATES data
5. View QUERIES database using Models
6. View MODIFIES data if needed
7. View RENDERS template with response data
8. Browser DISPLAYS HTML to user

SECURITY at each step:
- Check authentication
- Filter by user_id
- Validate input
- Check authorization
- Encrypt sensitive data
```

---

## 🚀 You're Ready!

You now have:
- ✅ Project overview document
- ✅ Visual flow diagrams
- ✅ Complete teaching script
- ✅ Quick reference guide

**Next steps:**
1. Read the docs
2. Run the app
3. Explore the code
4. Ask questions
5. Build amazing things!

Happy learning! 🎉

