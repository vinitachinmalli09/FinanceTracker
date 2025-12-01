# FinanceTracker - Code Examples & Walkthrough

## 📖 Reading the Code: Step by Step

This document shows you exactly how to read and understand the actual code in the project.

---

## 1️⃣ Start: models.py (Database Structure)

### What is models.py?

It defines the **database tables** and **relationships**. Each class is a table.

```python
# File: FinTech/models.py

from django.db import models
from django.contrib.auth.models import User

# TABLE 1: IncomeCategory
class IncomeCategory(models.Model):
    name = models.CharField(max_length=50)  # Column 1: Category name (max 50 chars)
    user = models.ForeignKey(User,          # Column 2: Link to User
                           related_name='user_inc_catg',
                           on_delete=models.CASCADE)
    
    def __str__(self):
        return self.name  # When printed, show category name

# TABLE 2: ExpenseCategory (Same structure)
class ExpenseCategory(models.Model):
    name = models.CharField(max_length=50)
    user = models.ForeignKey(User, 
                           related_name='user_exp_catg',
                           on_delete=models.CASCADE)
    
    def __str__(self):
        return self.name
```

### Understanding Foreign Keys

```python
# This line creates a relationship:
user = models.ForeignKey(User, on_delete=models.CASCADE)

# What it means:
# - This ExpenseCategory BELONGS TO a User
# - Each category can have ONLY ONE user
# - Each user can have MANY categories
# - on_delete=models.CASCADE means: if user deleted, delete this category too

# Example data:
┌─────────────────────────┐     ┌──────────────────────────────┐
│ User Table              │     │ ExpenseCategory Table        │
├──────┬──────┬───────────┤     ├────┬──────────┬─────────────┤
│ id   │ name │ email     │     │ id │ name     │ user_id     │
├──────┼──────┼───────────┤     ├────┼──────────┼─────────────┤
│ 5    │ Ram  │ ram@...   │────→│ 1  │ Food     │ 5           │
└──────┴──────┴───────────┘     │ 2  │ Transport│ 5           │
                                │ 3  │ Entertain│ 6           │
                                └────┴──────────┴─────────────┘

User 5 (Ram) can have multiple categories (Food, Transport)
```

### The Income Model

```python
class Income(models.Model):
    user = models.ForeignKey(User,              # Links to User (owner)
                           related_name='user_name',
                           on_delete=models.CASCADE)
    
    name = models.CharField(max_length=50)      # e.g., "Salary"
    date = models.DateField(default=date.today()) # Today's date
    amount = models.FloatField()                # e.g., 50000.50
    
    category = models.ForeignKey(IncomeCategory,  # Links to IncomeCategory
                               related_name='income_catg',
                               on_delete=models.CASCADE)
    
    note = models.TextField()                   # e.g., "Monthly salary"
    
    def __str__(self):
        return f"Income of Rs.{self.amount} for {self.name}"

# Example:
# id=1, user=5, name="Salary", amount=50000, category=1, date="2025-11-30"
```

### The Expense Model (Similar)

```python
class Expense(models.Model):
    user = models.ForeignKey(User, ...)
    name = models.CharField(max_length=50)      # e.g., "Lunch"
    date = models.DateField(default=date.today())
    amount = models.FloatField()                # e.g., 500.00
    category = models.ForeignKey(ExpenseCategory, ...)
    note = models.TextField()                   # e.g., "At cafe"
    
    def __str__(self):
        return f"Rs.{self.amount} spent for {self.name}"

# Example:
# id=1, user=5, name="Lunch", amount=500, category=1, date="2025-11-30"
```

### The Account Model

```python
class Account(models.Model):
    user = models.ForeignKey(User, ...)
    name = models.CharField(max_length=50)      # e.g., "My Savings"
    balance = models.FloatField(default=0)      # e.g., 5000.00
    details = models.CharField(max_length=100)  # e.g., "Bank savings account"
    
    def __str__(self):
        return self.name

# Example:
# id=1, user=5, name="My Account", balance=5000.00, details="..."
```

**Key Point**: When you create income/expense, the **balance updates automatically!**

---

## 2️⃣ Next: urls.py (Route Mapping)

### What is urls.py?

It maps URLs to view functions. It's like a **phone book**.

```python
# File: FinTech/urls.py

from django.urls import path
from . import views

urlpatterns = [
    # Main routes
    path('', views.index, name="index"),                    # / → index view
    path('signup', views.signup, name="signup"),            # /signup → signup view
    path('login', views.login, name="login"),              # /login → login view
    path('logout', views.logout, name="logout"),           # /logout → logout view
    
    # Dashboard
    path('dashboard', views.dashboard, name="dashboard"),   # /dashboard → dashboard view
    
    # Income routes
    path('incomes', views.income, name="incomes"),         # /incomes → income view
    path('edit-income/<int:id>', views.edit_income, name="edit-income"),      # /edit-income/5
    path('delete-income/<int:id>', views.delete_income, name="delete-income"),  # /delete-income/5
    path('add-income-category', views.add_income_category, name="add-income-category"),
    path('remove-income-category/<int:id>', views.remove_income_category, name="remove-income-category"),
    
    # Expense routes
    path('expenses', views.expenses, name="expenses"),      # /expenses → expenses view
    path('edit-expense/<int:id>', views.edit_expense, name="edit-expense"),
    path('delete-expense/<int:id>', views.delete_expense, name="delete-expense"),
    path('add-expense-category', views.add_expense_category, name="add-expense-category"),
    path('remove-expense-category/<int:id>', views.remove_expense_category, name="remove-expense-category"),
    
    # Reports
    path('expense-report/<str:duration>', views.expense_report, name="expense-report"),
    path('income-report/<str:duration>', views.income_report, name="income-report"),
    
    # User pages
    path('profile', views.profile, name="profile"),
    path('settings', views.settings, name="settings"),
]
```

### Understanding URL Patterns

```python
# Simple route
path('dashboard', views.dashboard)
# When user visits: http://localhost:8000/dashboard
# Django calls: views.dashboard(request)

# Route with parameter
path('edit-income/<int:id>', views.edit_income)
# When user visits: http://localhost:8000/edit-income/5
# Django calls: views.edit_income(request, id=5)
# <int:id> means: capture number and call it 'id'

# Route with string parameter
path('expense-report/<str:duration>', views.expense_report)
# When user visits: http://localhost:8000/expense-report/monthly
# Django calls: views.expense_report(request, duration="monthly")
```

---

## 3️⃣ The Heart: views.py (Business Logic)

### What is views.py?

It contains functions that **process requests** and return responses.

### Example 1: Simple Dashboard View

```python
# File: FinTech/views.py

def dashboard(request):
    """Show user's financial dashboard"""
    
    # STEP 1: Check if user is logged in
    if request.user.is_authenticated:
        # STEP 2: Get user's account
        my_account = Account.objects.get(user=request.user.id)
        balance = my_account.balance
        # Database Query: SELECT balance FROM account WHERE user_id=5
        # Result: 5000
        
        # STEP 3: Prepare expense data by category
        out_dict = {}  # Dictionary to store category totals
        
        # Get all expense categories for this user
        my_catg = ExpenseCategory.objects.filter(user=request.user.id)
        # Database Query: SELECT * FROM expense_category WHERE user_id=5
        # Result: [Food, Transport, Entertainment]
        
        # Initialize all categories to 0
        for catg in my_catg:
            out_dict[catg.name] = 0
        # Result: {"Food": 0, "Transport": 0, "Entertainment": 0}
        
        # STEP 4: Sum expenses for each category
        expenses = Expense.objects.filter(user=request.user.id)
        # Database Query: SELECT * FROM expense WHERE user_id=5
        # Result: [Lunch, Movie, Gas, ...]
        
        for expense in expenses:
            catg = expense.category  # Get the category
            pre_amount = expense.amount  # Get expense amount
            pre_total = out_dict[catg.name]  # Get current total for category
            out_dict[catg.name] = pre_amount + pre_total  # Add to total
        
        # Result: {"Food": 1500, "Transport": 2000, "Entertainment": 500}
        
        # STEP 5: Convert dict to lists for template
        catg_list = []
        catg_total_list = []
        items = out_dict.items()
        for item in items:
            catg_list.append(item[0])           # ["Food", "Transport", ...]
            catg_total_list.append(item[1])    # [1500, 2000, ...]
        
        # STEP 6: Get last 10 days income data
        Income_last_10days_amount = []
        for i in range(10):
            # Get income for day i
            _10days_income = Income.objects.filter(
                user=request.user.id,
                date__gte=date.today()-timedelta(days=i),
                date__lt=date.today()-timedelta(days=i-1)
            )
            # Sum income for that day
            total_of_aday = 0
            for income in _10days_income:
                total_of_aday += income.amount
            Income_last_10days_amount.append(total_of_aday)
        
        # Reverse to show in chronological order (oldest first)
        Income_last_10days_amount.reverse()
        # Result: [1000, 0, 500, 1500, 0, 0, 2000, 0, 500, 1000]
        
        # STEP 7: Similarly get last 10 days expense data
        Expense_last_10days_amount = []
        for i in range(10):
            _10days_expense = Expense.objects.filter(
                user=request.user.id,
                date__gte=date.today()-timedelta(days=i),
                date__lt=date.today()-timedelta(days=i-1)
            )
            total_of_aday = 0
            for expense in _10days_expense:
                total_of_aday += expense.amount
            Expense_last_10days_amount.append(total_of_aday)
        
        Expense_last_10days_amount.reverse()
        # Result: [500, 300, 200, 100, 400, ...]
        
        # STEP 8: Format dates (20Nov, 21Nov, ...)
        temp_pre_10days_list = [datetime.now().date()-timedelta(days=i) for i in range(10)]
        pre_10days_list = []
        for i in temp_pre_10days_list:
            day = i.day
            month_map = {
                1: "Jan", 2: "Feb", 3: "Mar", 4: "April",
                5: "May", 6: "June", 7: "July", 8: "Aug",
                9: "Sept", 10: "Oct", 11: "Nov", 12: "Dec"
            }
            month = month_map[i.month]
            pre_10days_list.append(f"{day}{month}")
        
        pre_10days_list.reverse()
        # Result: ["20Nov", "21Nov", "22Nov", ...]
        
        # STEP 9: Send all data to template
        return render(request, "dashboard.html", {
            "balance": balance,
            "category_list": catg_list,
            "catg_total_list": catg_total_list,
            "pre_10days_list": pre_10days_list,
            "Income_last_10days_amount": Income_last_10days_amount,
            "Expense_last_10days_amount": Expense_last_10days_amount
        })
    
    # Not authenticated - redirect to login
    else:
        return redirect("/")
```

### Example 2: Adding an Expense

```python
def expenses(request):
    """List expenses and handle adding new expenses"""
    
    # Check authentication
    if request.user.is_authenticated:
        
        # Check if form was submitted
        if request.method == "POST":
            # ──── HANDLE FORM SUBMISSION ────
            
            # STEP 1: Extract form data
            name = request.POST['name']                  # "Lunch"
            category_id = request.POST.get('category')  # "1"
            amount = request.POST['amount']             # "500"
            date = request.POST['date']                 # "2025-11-30"
            note = request.POST.get('note')             # "At cafe"
            
            # STEP 2: Get and validate category
            # (Important: Check that category belongs to THIS user)
            category = ExpenseCategory.objects.get(
                user=request.user.id,
                id=int(category_id)
            )
            # Database Query: SELECT * FROM expense_category 
            #                 WHERE user_id=5 AND id=1
            # This ensures user can't add expense to someone else's category!
            
            # STEP 3: Get user's account
            my_account = Account.objects.get(user=request.user.id)
            # Database Query: SELECT * FROM account WHERE user_id=5
            # Result: Account object with balance=5000
            
            # STEP 4: Update balance (SUBTRACT expense)
            my_account.balance -= float(amount)  # 5000 - 500 = 4500
            my_account.save()
            # Database Query: UPDATE account SET balance=4500 WHERE user_id=5
            print("Account Balance Updated!!")
            
            # STEP 5: Create new expense record
            Expense.objects.create(
                name=name,                      # "Lunch"
                user=request.user,              # User object
                category=category,              # Category object
                amount=amount,                  # "500"
                date=date,                      # "2025-11-30"
                note=note                       # "At cafe"
            )
            # Database Query: INSERT INTO expense 
            #                 (name, user_id, category_id, amount, date, note)
            #                 VALUES ('Lunch', 5, 1, 500, '2025-11-30', 'At cafe')
            
            # STEP 6: Redirect to expense list (best practice after POST)
            return redirect('/expenses')
        
        # ──── HANDLE GET REQUEST (Show form + list) ────
        
        # Get this user's categories (for dropdown)
        expenses_catg = ExpenseCategory.objects.filter(user=request.user.id)
        # Result: [Food, Transport, Entertainment]
        
        # Get this user's expenses (for list)
        expenses = Expense.objects.filter(user=request.user.id)
        # Result: [Lunch, Movie, Gas, ...]
        
        # Render template with data
        return render(request, "expense.html", {
            "categories": expenses_catg,
            "expenses": expenses
        })
    
    # Not authenticated
    else:
        return redirect("/")
```

### Example 3: Editing an Expense

```python
def edit_expense(request, id):
    """Edit an existing expense"""
    
    if request.user.is_authenticated:
        
        # Get the expense
        expense = Expense.objects.get(id=id)
        # Database Query: SELECT * FROM expense WHERE id=5
        # Note: Should also check: WHERE user_id=request.user.id for security!
        
        if request.method == "POST":
            # ──── HANDLE FORM SUBMISSION ────
            
            # Extract new values
            name = request.POST['name']
            category_id = request.POST.get('category')
            amount = request.POST['amount']
            date = request.POST['date']
            note = request.POST.get('note')
            
            # Get category
            category = ExpenseCategory.objects.get(
                user=request.user.id,
                id=int(category_id)
            )
            
            # Get account
            my_account = Account.objects.get(user=request.user.id)
            
            # ──── IMPORTANT: Calculate balance difference ────
            # User changed expense from 500 to 300
            # Old balance reduction: 500
            # New balance reduction: 300
            # Difference: 200 (we need to add back)
            
            if float(amount) < expense.amount:
                # New amount is LESS than old
                # Example: 300 < 500
                # Refund the difference
                my_account.balance -= float((expense.amount - float(amount)))
                # balance += (500 - 300) = balance += 200
            else:
                # New amount is MORE than old
                # Example: 600 > 500
                # Deduct the additional amount
                my_account.balance += float((float(amount) - expense.amount))
                # balance -= (600 - 500) = balance -= 100
            
            my_account.save()
            # Database Query: UPDATE account SET balance=... WHERE user_id=5
            print("Account balance updated")
            
            # Update expense record
            expense.name = name
            expense.amount = float(amount)
            if date:
                expense.date = date
            expense.note = note
            expense.category = category
            expense.save()
            # Database Query: UPDATE expense SET name=..., amount=... WHERE id=5
            print("Expense Details Updated")
            
            # Redirect to list
            return redirect("/expenses")
        
        # ──── HANDLE GET REQUEST (Show form) ────
        
        # Get all categories for dropdown
        categories = ExpenseCategory.objects.filter(user=request.user.id)
        
        # Render edit form
        return render(request, "expense_edit.html", {
            "expense": expense,
            "categories": categories
        })
    
    else:
        return redirect("/")
```

### Example 4: Deleting an Expense

```python
def delete_expense(request, id):
    """Delete an expense"""
    
    if request.user.is_authenticated:
        
        # Get the expense
        expense = Expense.objects.get(id=id)
        # Database Query: SELECT * FROM expense WHERE id=5
        
        # Get account
        my_account = Account.objects.get(user=request.user.id)
        
        # Refund the expense amount (ADD it back to balance)
        my_account.balance += float(expense.amount)
        # If deleted expense was 500, add 500 back to balance
        
        my_account.save()
        # Database Query: UPDATE account SET balance=balance+500 WHERE user_id=5
        print("Account balance updated")
        
        # Delete the expense
        Expense.objects.get(id=id).delete()
        # Database Query: DELETE FROM expense WHERE id=5
        print("Expense deleted")
        
        # Redirect to list
        return redirect("/expenses")
    
    else:
        return redirect("/")
```

---

## 4️⃣ Templates (HTML with Dynamic Data)

### What are Templates?

Templates are HTML files with **placeholders** for dynamic data.

```html
<!-- File: templates/expense.html (Simplified) -->

{% if expenses %}
    <table>
        <thead>
            <tr>
                <th>Name</th>
                <th>Amount</th>
                <th>Category</th>
                <th>Date</th>
                <th>Actions</th>
            </tr>
        </thead>
        <tbody>
            <!-- Loop through each expense -->
            {% for expense in expenses %}
            <tr>
                <!-- Display expense data -->
                <td>{{ expense.name }}</td>              <!-- Lunch -->
                <td>Rs. {{ expense.amount }}</td>        <!-- Rs. 500 -->
                <td>{{ expense.category.name }}</td>     <!-- Food -->
                <td>{{ expense.date }}</td>              <!-- 2025-11-30 -->
                <td>
                    <!-- Links to edit and delete -->
                    <a href="/edit-expense/{{ expense.id }}">Edit</a>
                    <a href="/delete-expense/{{ expense.id }}">Delete</a>
                </td>
            </tr>
            {% endfor %}
        </tbody>
    </table>
{% else %}
    <p>No expenses yet!</p>
{% endif %}

<!-- Form to add new expense -->
<form method="POST">
    {% csrf_token %}  <!-- Security token -->
    
    <input type="text" name="name" placeholder="Expense name" required>
    
    <select name="category" required>
        <option value="">Select Category</option>
        {% for category in categories %}
            <option value="{{ category.id }}">{{ category.name }}</option>
        {% endfor %}
    </select>
    
    <input type="number" name="amount" placeholder="Amount" step="0.01" required>
    <input type="date" name="date" required>
    <textarea name="note" placeholder="Notes"></textarea>
    
    <button type="submit">Add Expense</button>
</form>
```

### Template Syntax

```html
<!-- Variable -->
{{ variable }}

<!-- Dictionary access -->
{{ dict.key }}

<!-- Object properties -->
{{ object.name }}

<!-- Looping -->
{% for item in list %}
    <li>{{ item }}</li>
{% endfor %}

<!-- Conditionals -->
{% if condition %}
    <p>True!</p>
{% else %}
    <p>False!</p>
{% endif %}

<!-- Filters (format data) -->
{{ value|default:"N/A" }}              <!-- Show "N/A" if empty -->
{{ date|date:"Y-m-d" }}                <!-- Format date -->
{{ price|floatformat:2 }}              <!-- Show 2 decimal places -->

<!-- Static files -->
{% load static %}
<link href="{% static 'styles.css' %}">

<!-- URL generation -->
<a href="{% url 'expense-edit' expense.id %}">Edit</a>
```

---

## 5️⃣ How It All Works Together

### Complete Example: User adds $500 expense

```
1. USER ACTION (Browser)
   ├─ Form filled: name="Lunch", amount=500, category=1
   └─ Button clicked: "Add Expense"

2. FORM SUBMISSION (HTTP)
   └─ POST /expenses with form data

3. DJANGO ROUTING (urls.py)
   └─ Matches: path('expenses', views.expenses)
   └─ Calls: views.expenses(request)

4. VIEW PROCESSING (views.py)
   ├─ Check: if request.user.is_authenticated → YES
   ├─ Check: if request.method == "POST" → YES
   ├─ Extract: name="Lunch", amount="500", category_id="1"
   ├─ Query: category = ExpenseCategory.objects.get(user=5, id=1)
   │   │     SQL: SELECT * FROM expense_category WHERE user_id=5 AND id=1
   │   └─    Result: Food category
   ├─ Query: account = Account.objects.get(user=5)
   │   │     SQL: SELECT * FROM account WHERE user_id=5
   │   └─    Result: Account with balance=5000
   ├─ Update: account.balance -= 500 → 4500
   │   │      SQL: UPDATE account SET balance=4500 WHERE user_id=5
   │   └─     Saved!
   ├─ Create: Expense.objects.create(...)
   │   │      SQL: INSERT INTO expense (...) VALUES (...)
   │   └─     New expense ID=42 created!
   └─ Redirect: return redirect('/expenses')

5. FOLLOW REDIRECT (Browser)
   └─ GET /expenses

6. VIEW LOADS DATA (views.py)
   ├─ Query: expenses = Expense.objects.filter(user=5)
   │   └─   SQL: SELECT * FROM expense WHERE user_id=5
   └─ Render: render(request, "expense.html", {"expenses": expenses})

7. TEMPLATE RENDERING (expense.html)
   ├─ Loop through expenses
   ├─ Generate HTML table
   └─ Include new expense in table

8. BROWSER DISPLAYS (HTML Response)
   ├─ Shows expense list
   ├─ NEW expense visible: Lunch | 500 | Food | 2025-11-30
   └─ User sees "Expense added successfully!"

9. DATABASE STATE
   ├─ account table: balance=4500 (updated)
   ├─ expense table: new row with Lunch expense
   └─ Data persisted permanently!
```

---

## 6️⃣ Security Deep Dive

### Security Check 1: Authentication

```python
if request.user.is_authenticated:
    # User logged in - allow access
else:
    # User not logged in - reject
    return redirect("/")
```

### Security Check 2: Authorization

```python
# Only get this user's expenses
expenses = Expense.objects.filter(user=request.user.id)

# If Alice is logged in as user 1:
# Only gets expenses WHERE user_id=1

# If Bob tries to access:
# Gets expenses WHERE user_id=2 (his own)

# If Bob tries to hack and visit /edit-expense/5 (Alice's expense):
expense = Expense.objects.get(id=5, user=request.user.id)
# This queries: WHERE id=5 AND user_id=2
# Alice's expense has user_id=1, so NOT FOUND
# Django raises: Expense.DoesNotExist
# No data leak!
```

### Security Check 3: Input Validation

```python
# Get category with TWO conditions
category = ExpenseCategory.objects.get(
    user=request.user.id,    # ← Check ownership
    id=int(category_id)      # ← Check valid ID
)

# If someone tries to use another user's category:
# SELECT WHERE user_id=5 AND id=999 (belongs to other user)
# Returns: Expense.DoesNotExist
# Prevented!
```

### Security Check 4: CSRF Token

```html
<!-- In template -->
<form method="POST">
    {% csrf_token %}  <!-- ← Django adds hidden token -->
    ...
</form>

<!-- Generated HTML -->
<form method="POST">
    <input type="hidden" name="csrfmiddlewaretoken" value="abc123xyz">
    ...
</form>

<!-- When form submitted, Django checks:
     Does token in request match token in session?
     If NO: Reject request (protection from CSRF attacks)
-->
```

---

## 7️⃣ Common Mistakes & How to Avoid Them

### ❌ Mistake 1: Not checking authentication

```python
# WRONG - Anyone can access!
def dashboard(request):
    balance = Account.objects.get(user=request.user.id)  # ERROR if not logged in!
    return render(...)

# RIGHT - Check first
def dashboard(request):
    if not request.user.is_authenticated:
        return redirect("/")
    balance = Account.objects.get(user=request.user.id)
    return render(...)
```

### ❌ Mistake 2: Not filtering by user

```python
# WRONG - User can see everyone's data!
expenses = Expense.objects.all()  # ALL expenses in system!

# RIGHT - Filter by current user
expenses = Expense.objects.filter(user=request.user.id)  # Only their expenses
```

### ❌ Mistake 3: Not validating category ownership

```python
# WRONG - User could use someone else's category!
category = ExpenseCategory.objects.get(id=category_id)

# RIGHT - Check it belongs to them
category = ExpenseCategory.objects.get(
    user=request.user.id,
    id=category_id
)
```

### ❌ Mistake 4: Wrong balance calculation

```python
# WRONG - Balance goes negative or wrong direction!
account.balance -= amount  # For expense ✓ OK
account.balance -= amount  # For income ✗ WRONG

# RIGHT - Check operation
if is_income:
    account.balance += amount
else:  # expense
    account.balance -= amount
```

### ❌ Mistake 5: Not handling date edge cases

```python
# WRONG - Today's transaction might be missed
_10days = Expense.objects.filter(
    date__gte=date.today()-timedelta(days=10)
)
# If today is day 11, today's transaction IS included ✓

# RIGHT - Be explicit about what "10 days" means
from datetime import datetime, timedelta
past_10_days = Expense.objects.filter(
    date__gte=datetime.now() - timedelta(days=10),
    date__lte=datetime.now()
)
```

---

## 8️⃣ Testing Your Understanding

### Quiz: Trace the Flow

**Question**: When user clicks "Delete Expense #5", what happens?

**Your Answer Should Include**:
1. Which URL is visited?
2. Which view function is called?
3. How does Django verify it's the user's expense?
4. What database updates happen?
5. What is the response?

### Quiz: Find the Bug

```python
# Code in views.py
def edit_expense(request, id):
    expense = Expense.objects.get(id=id)  # ← BUG HERE?
    if request.method == "POST":
        amount = request.POST['amount']
        expense.amount = amount
        expense.save()
        return redirect("/expenses")
    return render(request, "edit.html", {"expense": expense})
```

**What's the bug?**
- Hint: What if user ID 5 tries to edit user ID 6's expense?

**The Fix**:
```python
expense = Expense.objects.get(id=id, user=request.user.id)  # ← Add user check
```

---

## 9️⃣ Database Queries Reference

### Queries in FinanceTracker

```python
# SELECT all user's expenses
Expense.objects.filter(user=request.user.id)

# SELECT single expense
Expense.objects.get(id=expense_id)

# SELECT with multiple conditions
Expense.objects.get(id=id, user=request.user.id)

# INSERT new expense
Expense.objects.create(
    user=request.user,
    name="Lunch",
    amount=500,
    category=category,
    date=date.today(),
    note="At cafe"
)

# UPDATE expense
expense.amount = 600
expense.save()

# DELETE expense
expense.delete()

# SELECT with filtering
Expense.objects.filter(
    user=request.user.id,
    date__gte=date.today()-timedelta(days=10)
)

# COUNT
count = Expense.objects.filter(user=request.user.id).count()

# SUM (aggregate)
total = Expense.objects.filter(user=request.user.id).aggregate(
    total_amount=models.Sum('amount')
)['total_amount']
```

---

## 🔟 You Now Know!

You can:
- ✅ Read and understand models.py
- ✅ Understand database relationships
- ✅ Read and understand urls.py
- ✅ Read and understand views.py
- ✅ Understand template syntax
- ✅ Trace a complete feature
- ✅ Spot security issues
- ✅ Write similar code

**Next**: Try adding a new feature!

