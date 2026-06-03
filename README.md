# cognizant-python-_exercise-
## EX:01:Simple Hello World 
## code:
```
print("Hello World!")
```
## output:
<img width="1267" height="105" alt="image" src="https://github.com/user-attachments/assets/a957fb80-2aed-4fd5-8e86-01ebbc86a3db" />


## EX:02:Jupyter Notebook 
## code:
```
print("Hello from Jupyter!")

```
## output:
<img width="783" height="315" alt="image" src="https://github.com/user-attachments/assets/109fe388-5c19-436c-b27f-d11eab873cc8" />

## EX:03:
## code:
```
name = "Harshini"
print("Welcome", name)
```
## output:
<img width="1036" height="74" alt="image" src="https://github.com/user-attachments/assets/38506ee3-9a00-415a-8752-596e9f2530a0" />



## EX:04:
## code:
```
num = 10.56789

print("Original:", num)
print("2 decimal places:", round(num, 2))
print("3 decimal places:", round(num, 3))

```
## output:
<img width="1271" height="282" alt="image" src="https://github.com/user-attachments/assets/668868e7-e70a-4a8a-9cab-01cceb7ec561" />

## EX:05:
## code:
```
name = input("Enter your name: ")
age = int(input("Enter your age: "))

print("Hello", name)
print("Next year your age will be", age + 1)
```
## output:
<img width="1233" height="142" alt="image" src="https://github.com/user-attachments/assets/82e3267f-c57c-4c12-947e-d93d13f893e0" />

## EX:06:
## code:
```
num = int(input("Enter a number: "))

if num % 2 == 0:
    print("Even number")
else:
    print("Odd number")
```
## output:
<img width="1282" height="133" alt="image" src="https://github.com/user-attachments/assets/ec71e078-4f0c-47f3-b7a2-cb347dfbb623" />

## EX:07:
## code:
```
n = int(input("Enter a number: "))

for i in range(1, n + 1):
    print(i)
```
## output: 
<img width="1191" height="420" alt="image" src="https://github.com/user-attachments/assets/55386dfc-2d3b-4517-a704-a29c70e11b3b" />

## EX:08:
## code:
```
fruits = ["apple", "banana", "mango", "orange"]

for fruit in fruits:
    print(fruit)

```
## output:
<img width="522" height="227" alt="image" src="https://github.com/user-attachments/assets/504b30d3-1d4e-4c15-aaa2-48ebe4e985b7" />

## EX:09
## Code:

```
text = input("Enter a string: ")

print("Uppercase:", text.upper())
print("Lowercase:", text.lower())
print("Length:", len(text))
```

## OUTPUT
<img width="566" height="161" alt="image" src="https://github.com/user-attachments/assets/98ca74d2-8ac4-4bd4-a134-52f9fb5123b4" />

## EX:10
## Code:
```
def greet(name):
    print("Hello", name)

name = input("Enter your name: ")
greet(name)
```
## Output:
<img width="596" height="119" alt="image" src="https://github.com/user-attachments/assets/95932aa7-7547-4172-85a1-e076eecbfecf" />

## EX:11 
## CODE:

```
def add_numbers(a, b):
    return a + b

num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))

result = add_numbers(num1, num2)

print("Sum is:", result)
```

## OUTPUT:
<img width="594" height="145" alt="image" src="https://github.com/user-attachments/assets/1534d060-7edf-47c5-96e8-2aa78429816c" />

## EX:12 
## CODE:
```
def multiplication_table(n):
    for i in range(1, 11):
        print(n, "x", i, "=", n * i)

num = int(input("Enter a number: "))
multiplication_table(num)
```
## OUTPUT:
<img width="613" height="335" alt="image" src="https://github.com/user-attachments/assets/d33c27b2-bf07-4f1c-a818-611946f5d30e" />

## EX:13 
## CODE:
```
def check_even_numbers(n):
    for i in range(1, n + 1):
        if i % 2 == 0:
            print(i, "is Even")

num = int(input("Enter a number: "))
check_even_numbers(num)
```
## OUTPUT:
<img width="605" height="121" alt="image" src="https://github.com/user-attachments/assets/d188c6e5-e256-4af4-992a-2311d5e9c39c" />

## EX:14
## CODE:
```
n = int(input("Enter number of rows: "))

for i in range(1, n + 1):
    print("*" * i)
```
## OUTPUT:
<img width="604" height="132" alt="image" src="https://github.com/user-attachments/assets/a3cd1f33-1f99-4dc6-bbe9-ddc38073b0a2" />

## EX:15
## CODE:
```
n = int(input("Enter number of rows: "))

for i in range(1, n + 1):
    for j in range(1, i + 1):
        print(j, end=" ")
    print()
```
## OUTPUT:
<img width="593" height="203" alt="image" src="https://github.com/user-attachments/assets/ce279be4-90b7-45e5-be4c-814a4b7df90e" />

## EX:16
## CODE:
```
def sum_of_numbers(n):
    total = 0
    for i in range(1, n + 1):
        total += i
    return total

num = int(input("Enter a number: "))
result = sum_of_numbers(num)

print("Sum of first", num, "numbers is:", result)
```
## OUTPUT:
<img width="595" height="118" alt="image" src="https://github.com/user-attachments/assets/059acc29-2ef7-483e-a180-f3198ecbcedd" />

## EX:17
## CODE:
```
def factorial(n):
    fact = 1
    for i in range(1, n + 1):
        fact *= i
    return fact

num = int(input("Enter a number: "))
result = factorial(num)

print("Factorial of", num, "is:", result)
```
## OUTPUT:
<img width="596" height="113" alt="image" src="https://github.com/user-attachments/assets/eee1c49e-eaa6-47d7-bc3e-ce441fa48494" />

## EX:18
## CODE
```
num = int(input("Enter a number: "))

reverse = 0

while num > 0:
    digit = num % 10
    reverse = reverse * 10 + digit
    num = num // 10

print("Reversed number is:", reverse)
```
## OUTPUT:
<img width="592" height="121" alt="image" src="https://github.com/user-attachments/assets/ff656b22-db04-4c4b-aefe-0955f0d4c6ed" />

## EX:19
## CODE:
```
num = int(input("Enter a number: "))

original = num
reverse = 0

while num > 0:
    digit = num % 10
    reverse = reverse * 10 + digit
    num = num // 10

if original == reverse:
    print("Palindrome Number")
else:
    print("Not a Palindrome Number")
```
## OUTPUT:
<img width="588" height="117" alt="image" src="https://github.com/user-attachments/assets/fc44ff26-1910-4283-9a75-a961ee368c4f" />

## EX:20
## CODE:
```
num = int(input("Enter a number: "))

if num <= 1:
    print("Not a Prime Number")
else:
    is_prime = True

    for i in range(2, num):
        if num % i == 0:
            is_prime = False
            break

    if is_prime:
        print("Prime Number")
    else:
        print("Not a Prime Number")
```
## OUTPUT:
<img width="589" height="129" alt="image" src="https://github.com/user-attachments/assets/4e638687-256e-41ff-a24f-5db00e80efad" />

## EX:21
## CODE:
```
n = int(input("Enter number of terms: "))

a = 0
b = 1

if n <= 0:
    print("Enter a positive number")
elif n == 1:
    print(a)
else:
    print(a)
    print(b)

    for i in range(2, n):
        c = a + b
        print(c)
        a = b
        b = c
```
## OUTPUT:
<img width="592" height="204" alt="image" src="https://github.com/user-attachments/assets/f20ddf08-5839-4cb3-83ef-0fb6747ddcde" />

## EX:22
## CODE:
```
text = input("Enter a string: ")

reverse = ""

for i in text:
    reverse = i + reverse

if text == reverse:
    print("Palindrome String")
else:
    print("Not a Palindrome String")
```
## OUTPUT:
<img width="575" height="116" alt="image" src="https://github.com/user-attachments/assets/d4541d52-9df2-4a1a-b843-b04cf9172145" />


## EX:23 
## CODE:
```
text = input("Enter a string: ")

vowels = "aeiouAEIOU"
count = 0

for ch in text:
    if ch in vowels:
        count += 1

print("Number of vowels:", count)
```
## OUTPUT:
<img width="604" height="112" alt="image" src="https://github.com/user-attachments/assets/dbc0dd8a-
9561-4cc5-8d13-20eef71562d4" />

## EX:24
## CODE:
```
n = int(input("Enter number of elements: "))

numbers = []

for i in range(n):
    num = int(input("Enter number: "))
    numbers.append(num)

largest = numbers[0]

for num in numbers:
    if num > largest:
        largest = num

print("Largest number is:", largest)
```
## OUTPUT:
<img width="601" height="168" alt="image" src="https://github.com/user-attachments/assets/927875b0-4f30-4875-a30a-ed465392bc61" />

## EX:25
## CODE:
```
def add(a, b):
    if type(a) != int or type(b) != int:
        return "Invalid input"
    
    return a + b

print(add(5, 3))
```
## OUTPUT:
<img width="581" height="99" alt="image" src="https://github.com/user-attachments/assets/cfceae0d-f0fb-4b8a-951d-790a44310a54" />

## EX:26
## CODE:
```
def area(length, width):
    if length <= 0 or width <= 0:
        return "Invalid input"
    
    return length * width

print(area(5, 3))
```
## OUTPUT:
<img width="590" height="98" alt="image" src="https://github.com/user-attachments/assets/dd199b50-893b-42c3-b824-9618d70963f0" />

## EX:27 
## CODE:
```
def find_length(text):
    if text == "":
        return "Invalid input"
    
    return len(text)

print(find_length("Harshini"))
```
## OUTPUT:

<img width="611" height="107" alt="image" src="https://github.com/user-attachments/assets/159e9540-6f13-4c31-a0e7-34245bcb0ffc" />

## EX:28
## CODE:
```
def write_file():
    file = open("output.txt", "w")
    file.write("Hello World")
    file.close()
    return "File written successfully"

print(write_file())
```
## OUTPUT:

<img width="588" height="89" alt="image" src="https://github.com/user-attachments/assets/5c148604-798a-4c3d-b0e8-59b93e100af3" />

## EX:29
## CODE:
```
def read_file():
    try:
        file = open("output.txt", "r")
        content = file.read()
        file.close()
        return content
    except FileNotFoundError:
        return "File not found"

print(read_file())
```
## OUTPUT:

<img width="588" height="95" alt="image" src="https://github.com/user-attachments/assets/76724d81-4b2e-4ff6-a678-bc2adb6cfc54" />

## EX:30 
## CODE:
```
def divide(a, b):
    try:
        result = a / b
        return result
    except ZeroDivisionError:
        return "Cannot divide by zero"

print(divide(10, 2))
print(divide(10, 0))
```
## OUTPUT:

<img width="593" height="116" alt="image" src="https://github.com/user-attachments/assets/19171096-613f-4cd6-b02d-a9dc9c8b66a9" />

## EX:31
## CODE:
```
def show_cart():
    cart = [100, 250, 75]

    if len(cart) == 0:
        return "Cart is empty"

    return cart

print("Shopping Cart:", show_cart())
```
## OUTPUT:

<img width="604" height="96" alt="image" src="https://github.com/user-attachments/assets/e47e0eb6-1503-47db-b526-d522f403c11c" />

## EX:32
## CODE:
```
def add_expense():
    expenses = [100, 200, 300]

    new_expense = 150

    if new_expense <= 0:
        return "Invalid expense"

    expenses.append(new_expense)

    return expenses

print(add_expense())
```
## OUTPUT:

<img width="592" height="102" alt="image" src="https://github.com/user-attachments/assets/63445c3f-f090-48aa-8263-9edc39d6aa45" />

## EX:33 
## CODE:
```
def update_employee():
    emp1 = {"name": "Harshini", "id": 101}
    emp2 = {"salary": 50000, "department": "AI"}

    if not emp1 or not emp2:
        return "Invalid input"

    emp1.update(emp2)

    return emp1

print(update_employee())
```
## OUTPUT:

<img width="1080" height="151" alt="image" src="https://github.com/user-attachments/assets/64bc7f10-1208-494b-b24c-42dc2c5f70f8" />

## EX:34 
## CODE:
```
def get_salary(dept, emp_name):
    employees = {
        "AI": {
            "Roshini": 60000,
            "Arun": 55000
        },
        "IT": {
            "Kiran": 70000,
            "Meena": 65000
        }
    }

    if dept not in employees:
        return "Department not found"

    if emp_name not in employees[dept]:
        return "Employee not found"

    return employees[dept][emp_name]

print(get_salary("AI", "Roshini"))
```
## OUTPUT:

<img width="594" height="107" alt="image" src="https://github.com/user-attachments/assets/de0990fe-620b-4959-bef5-d8b9637f59fa" />

## EX:35
## CODE:
```
def show_coordinates():
    coordinates = (10, 20)

    if len(coordinates) != 2:
        return "Invalid coordinates"

    x, y = coordinates

    return f"X: {x}, Y: {y}"

print(show_coordinates())
```
## OUTPUT:

<img width="591" height="95" alt="image" src="https://github.com/user-attachments/assets/ad81eb77-e4a0-45be-b6a5-32c07c694570" />

## EX:36
## CODE:
```
def common_skills():
    set1 = {"Python", "Java", "SQL", "AI"}
    set2 = {"Python", "C++", "SQL", "ML"}

    if not set1 or not set2:
        return "Invalid input"

    return set1 & set2   # intersection

print("Common Skills:", common_skills())
```
## OUTPUT:

<img width="597" height="106" alt="image" src="https://github.com/user-attachments/assets/bc14f5dc-7485-4dac-ac86-a0185552206d" />

## EX:37
## CODE:
```
class Employee:
    def __init__(self, name, emp_id):
        self.name = name
        self.emp_id = emp_id

    def display(self):
        return f"Name: {self.name}, ID: {self.emp_id}"


def main():
    emp1 = Employee("Harshini", 101)
    emp2 = Employee("Raji", 102)
    emp3 = Employee("ava", 103)

    employees = [emp1, emp2, emp3]

    for emp in employees:
        print(emp.display())


main()
```
## OUTPUT:

<img width="565" height="163" alt="image" src="https://github.com/user-attachments/assets/d16264e5-6c5c-4c2c-80ea-601de0e8806e" />

## EX:38
## CODE:
```
class Employee:
    def __init__(self, name):
        self.name = name
        self.salary = 0

    def set_salary(self, salary):
        if salary <= 0:
            self.salary = 0
        else:
            self.salary = salary
        return self

    def apply_raise(self, percent):
        if percent < 0:
            percent = 0
        self.salary += self.salary * (percent / 100)
        return self

    def display(self):
        print("Employee:", self.name)
        print("Final Salary:", self.salary)
        return self


def main():
    emp = Employee("Harshini")
    emp.set_salary(50000).apply_raise(10).display()


main()
```
## OUTPUT:

<img width="596" height="181" alt="image" src="https://github.com/user-attachments/assets/58fe4006-206e-4089-85bb-3d9db564089f" />

## EX:39
## CODE:
```
class Employee:
    def work(self):
        print("Employee is working")


class Developer(Employee):
    def work(self):
        print("Developer writes code")


class Tester(Employee):
    def work(self):
        print("Tester tests the application")


def main():
    employees = [Developer(), Tester(), Employee()]

    for emp in employees:
        emp.work()


main()
```
## OUTPUT:

<img width="598" height="171" alt="image" src="https://github.com/user-attachments/assets/7df0f54d-595c-4868-b38f-aa69c22a5e75" />

## EX:40 
## CODE:
```
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    def display(self):
        return f"Name: {self.name}, Salary: {self.salary}"

    @classmethod
    def from_string(cls, data):
        name, salary = data.split(",")

        if not salary.isdigit():
            return "Invalid salary"

        return cls(name, int(salary))


def main():
    emp = Employee.from_string("Shubh,75000")
    print(emp.display())


main()
```
## OUTPUT:

<img width="596" height="194" alt="image" src="https://github.com/user-attachments/assets/eb9ba256-7591-4492-89d8-a1997cb833d8" />

## EX:41
## CODE:
```
# OOP + File Handling + JSON)
import json

class Employee:
    def __init__(self, emp_id, name, salary):
        self.emp_id = emp_id
        self.name = name
        self.salary = salary

    def to_dict(self):
        return {
            "id": self.emp_id,
            "name": self.name,
            "salary": self.salary
        }


def save_employees(emp_list):
    data = {}

    for emp in emp_list:
        data[emp.emp_id] = emp.to_dict()

    with open("emps.json", "w") as file:
        json.dump(data, file)

    return "Data saved successfully"


def load_employees():
    try:
        with open("emps.json", "r") as file:
            data = json.load(file)
        return data
    except FileNotFoundError:
        return "No file found"


def main():
    e1 = Employee(101, "Harshini", 60000)
    e2 = Employee(102, "Shiva", 55000)

    employees = [e1, e2]

    print(save_employees(employees))
    print(load_employees())


main()
```
## OUTPUT:

<img width="593" height="162" alt="image" src="https://github.com/user-attachments/assets/72c72cce-9863-4c2f-a032-aa8e9da4925e" />

## EX:42 
## CODE:
```
import statistics

def read_sales():
    try:
        with open("sales.txt", "r") as file:
            data = file.readlines()

        sales = []

        for value in data:
            value = value.strip()

            if value.isdigit():
                sales.append(int(value))

        if len(sales) == 0:
            return "No valid data"

        mean_val = statistics.mean(sales)
        median_val = statistics.median(sales)

        return f"Mean: {mean_val}, Median: {median_val}"

    except FileNotFoundError:
        return "File not found"


print(read_sales())
```
## OUTPUT:

<img width="579" height="101" alt="image" src="https://github.com/user-attachments/assets/8deeabaa-ee96-4678-b3a2-4e86d752c9fa" />

## EX:43 
## CODE:
```
import configparser

class Config:
    def __init__(self, file_name):
        self.file_name = file_name
        self.config = configparser.ConfigParser()

    def load(self):
        self.config.read(self.file_name)
        return self.config


class DatabaseConfig(Config):
    def get_db_settings(self):
        config = self.load()

        if "database" not in config:
            return "Database section missing"

        db = config["database"]

        required_keys = ["host", "user", "password"]

        for key in required_keys:
            if key not in db:
                return f"Missing key: {key}"

        return {
            "host": db["host"],
            "user": db["user"],
            "password": db["password"]
        }


def main():
    obj = DatabaseConfig("db.ini")
    print(obj.get_db_settings())


main()
```
## OUTPUT:

<img width="610" height="211" alt="image" src="https://github.com/user-attachments/assets/e8437f45-3700-4c74-ad7a-0dbc33e9e4bb" />

## EX:44
## CODE:
```
import csv

def process_csv():
    try:
        employees = []

        with open("employees.csv", "r") as file:
            reader = csv.DictReader(file)

            for row in reader:
                row["salary"] = int(row["salary"])
                employees.append(row)

        if len(employees) == 0:
            return "No data found"

        high_salary = [emp for emp in employees if emp["salary"] > 50000]

        total_salary = sum(emp["salary"] for emp in employees)
        avg_salary = total_salary / len(employees)

        return {
            "high_salary_employees": high_salary,
            "average_salary": avg_salary
        }

    except FileNotFoundError:
        return "File not found"


print(process_csv())
```
## OUTPUT:

<img width="591" height="201" alt="image" src="https://github.com/user-attachments/assets/add7cc89-c759-42b9-91e1-20f6e70bf9ed" />

## EX:45
## CODE:
```
import csv
from datetime import datetime

def expense_tracker():
    try:
        expenses = []

        current_month = datetime.now().month
        current_year = datetime.now().year

        with open("expenses.csv", "r") as file:
            reader = csv.DictReader(file)

            for row in reader:
                date = datetime.strptime(row["date"], "%Y-%m-%d")
                amount = float(row["amount"])
                category = row["category"]

                # Filter current month
                if date.month == current_month and date.year == current_year:
                    expenses.append({
                        "date": date,
                        "amount": amount,
                        "category": category
                    })

        if not expenses:
            return "No expenses for current month"

        # Group by category
        summary = {}

        for exp in expenses:
            cat = exp["category"]
            summary[cat] = summary.get(cat, 0) + exp["amount"]

        return summary

    except FileNotFoundError:
        return "File not found"


print(expense_tracker())
```
## OUTPUT:

<img width="613" height="186" alt="image" src="https://github.com/user-attachments/assets/0ff0a975-4fc1-4a67-8bda-a84abd89a4da" />

## EX:46
## CODE:
```
import requests

def get_weather(city):
    try:
        if city.strip() == "":
            return "Invalid city name"

        url = f"https://wttr.in/{city}?format=j1"

        response = requests.get(url)

        if response.status_code != 200:
            return "Error fetching data"

        data = response.json()

        current = data["current_condition"][0]

        temp = current["temp_C"]
        weather = current["weatherDesc"][0]["value"]

        return f"Temperature: {temp}°C, Condition: {weather}"

    except requests.exceptions.RequestException:
        return "Network error"


print(get_weather("Chennai"))
```
## OUTPUT:

<img width="597" height="103" alt="image" src="https://github.com/user-attachments/assets/360fe0b1-8e57-4c40-9a1e-7ede52c6f554" />

## EX:47
## CODE:
```
def calculate(a, b, op):
    try:
        if op == "+":
            return a + b
        elif op == "-":
            return a - b
        elif op == "*":
            return a * b
        elif op == "/":
            return a / b
        else:
            return "Invalid operator"

    except ZeroDivisionError:
        return "Cannot divide by zero"
    except TypeError:
        return "Invalid input type"


def main():
    try:
        a = float(input("Enter first number: "))
        b = float(input("Enter second number: "))
        op = input("Enter operator (+, -, *, /): ")

        result = calculate(a, b, op)

        print("Result:", result)

    except ValueError:
        print("Invalid number input")


main()
```
## OUTPUT:

<img width="611" height="226" alt="image" src="https://github.com/user-attachments/assets/e0a4a85a-2140-4a4c-a791-0d25b09d14a2" />

## EX:48
## CODE:
```
class CartItem:
    def __init__(self, name, price, quantity):
        self.name = name
        self.price = price
        self.quantity = quantity

    def total_price(self):
        return self.price * self.quantity


class ShoppingCart:
    def __init__(self):
        self.items = []

    def add_item(self, item):
        self.items.append(item)

    def remove_item(self, name):
        self.items = [item for item in self.items if item.name != name]

    def calculate_total(self):
        total = sum(item.total_price() for item in self.items)
        gst = total * 0.18
        final_total = total + gst
        return total, gst, final_total

    def print_receipt(self):
        print("\n--- Receipt ---")
        for item in self.items:
            print(item.name, "-", item.quantity, "x", item.price, "=", item.total_price())

        total, gst, final_total = self.calculate_total()

        print("\nTotal:", total)
        print("GST (18%):", gst)
        print("Final Total:", final_total)


def main():
    cart = ShoppingCart()

    cart.add_item(CartItem("Rice", 50, 2))
    cart.add_item(CartItem("Milk", 30, 3))
    cart.add_item(CartItem("Soap", 40, 1))

    cart.remove_item("Soap")

    cart.print_receipt()


main()
```
## OUTPUT:

<img width="593" height="320" alt="image" src="https://github.com/user-attachments/assets/794b23dd-6118-4d9a-8a43-90fbebd78118" />

## EX:49
## CODE:
```
class TemperatureConverter:

    def c_to_f(self, c):
        return (c * 9/5) + 32

    def f_to_c(self, f):
        return (f - 32) * 5/9

    def c_to_k(self, c):
        return c + 273.15

    def k_to_c(self, k):
        return k - 273.15


def main():
    converter = TemperatureConverter()

    print("\nTemperature Converter")
    print("1. Celsius to Fahrenheit")
    print("2. Fahrenheit to Celsius")
    print("3. Celsius to Kelvin")
    print("4. Kelvin to Celsius")

    choice = input("Enter choice (1-4): ")

    try:
        temp = float(input("Enter temperature: "))

        if choice == "1":
            print("Result:", round(converter.c_to_f(temp), 2))

        elif choice == "2":
            print("Result:", round(converter.f_to_c(temp), 2))

        elif choice == "3":
            print("Result:", round(converter.c_to_k(temp), 2))

        elif choice == "4":
            print("Result:", round(converter.k_to_c(temp), 2))

        else:
            print("Invalid choice")

    except ValueError:
        print("Invalid temperature input")


main()
```
## OUTPUT:

<img width="601" height="258" alt="image" src="https://github.com/user-attachments/assets/2f6c589c-16ca-4fa2-adc8-86ba323d0e9d" />

## EX:50
## CODE:
```
import shutil
import os

def backup_files():
    source_folder = "source_files"
    backup_folder = "backup_files"
    log_file = "backup.log"

    os.makedirs(backup_folder, exist_ok=True)

    copied_files = set()

    with open(log_file, "a") as log:
        for file_name in os.listdir(source_folder):

            source_path = os.path.join(source_folder, file_name)
            backup_path = os.path.join(backup_folder, file_name)

            if file_name in copied_files:
                continue

            try:
                shutil.copy(source_path, backup_path)
                copied_files.add(file_name)
                log.write(f"Copied: {file_name}\n")

            except FileNotFoundError:
                log.write(f"Missing file: {file_name}\n")

    return "Backup completed successfully"


print(backup_files())
```
## OUTPUT:

<img width="602" height="112" alt="image" src="https://github.com/user-attachments/assets/0a9a684a-0d20-4143-b5a7-0a4c484f3c51" />

## EX:51
## CODE:
```
import hashlib

class URLShortener:
    def __init__(self):
        self.url_map = {}

    def _generate_short_code(self, url):
        # Create hash and take first 6 characters
        hash_object = hashlib.md5(url.encode())
        return hash_object.hexdigest()[:6]

    def shorten_url(self, url):
        if not url:
            return "Invalid URL"

        short_code = self._generate_short_code(url)
        self.url_map[short_code] = url

        return short_code

    def get_original_url(self, short_code):
        return self.url_map.get(short_code, "URL not found")


def main():
    shortener = URLShortener()

    url = "https://www.google.com"
    short_code = shortener.shorten_url(url)

    print("Short URL code:", short_code)
    print("Original URL:", shortener.get_original_url(short_code))


main()
```
## OUTPUT:

<img width="598" height="119" alt="image" src="https://github.com/user-attachments/assets/0a9e3419-db90-43cc-a4be-ecd1b692a2d4" />

## EX:52 
## CODE:
```
import json

# Student data structure:
# student_name -> list of grades

def calculate_gpa(grades):
    if not grades:
        return 0

    return sum(grades) / len(grades)


def add_student_grade(data, name, grade):
    if name not in data:
        data[name] = []

    if 0 <= grade <= 100:
        data[name].append(grade)
    else:
        print("Invalid grade ignored")


def class_average(data):
    all_grades = []

    for grades in data.values():
        all_grades.extend(grades)

    if not all_grades:
        return 0

    return sum(all_grades) / len(all_grades)


def save_data(data, filename="grades.json"):
    with open(filename, "w") as file:
        json.dump(data, file)


def load_data(filename="grades.json"):
    try:
        with open(filename, "r") as file:
            return json.load(file)
    except FileNotFoundError:
        return {}


def main():
    students = load_data()

    add_student_grade(students, "Harshini", 85)
    add_student_grade(students, "Arun", 90)
    add_student_grade(students, "raji", 78)

    print("GPA Harshini:", calculate_gpa(students["Harshini"]))
    print("Class Average:", class_average(students))

    save_data(students)


main()
```
## OUTPUT:

<img width="597" height="122" alt="image" src="https://github.com/user-attachments/assets/d2afd9ea-f3df-429d-b33b-546d41ae9da0" />

## EX:53 
## CODE:
```
from datetime import datetime

class Task:
    def __init__(self, name, due_date, priority):
        self.name = name
        self.due_date = datetime.strptime(due_date, "%Y-%m-%d")
        self.priority = priority

    def is_overdue(self):
        return self.due_date < datetime.now()


class TaskScheduler:
    def __init__(self):
        self.tasks = []

    def add_task(self, task):
        self.tasks.append(task)

    def get_sorted_tasks(self):
        return sorted(self.tasks, key=lambda t: t.due_date)

    def get_overdue_tasks(self):
        return [t for t in self.tasks if t.is_overdue()]

    def display_tasks(self):
        print("\n--- Task List ---")
        for task in self.get_sorted_tasks():
            status = "Overdue" if task.is_overdue() else "Pending"
            print(task.name, "-", task.due_date.date(), "-", task.priority, "-", status)


def main():
    scheduler = TaskScheduler()

    scheduler.add_task(Task("Finish Project", "2026-05-20", "High"))
    scheduler.add_task(Task("Study SQL", "2026-06-05", "Medium"))
    scheduler.add_task(Task("Practice Python", "2026-05-10", "High"))

    scheduler.display_tasks()

    print("\nOverdue Tasks:")
    for task in scheduler.get_overdue_tasks():
        print(task.name)


main()
```
## OUTPUT:

<img width="608" height="313" alt="image" src="https://github.com/user-attachments/assets/fd46b548-d276-4033-a542-5ddcee01c3ec" />

## EX:54 
## CODE:
```
#(OOP + Inheritance + Dictionaries + Sets)
class Product:
    def __init__(self, name, price, stock):
        self.name = name
        self.price = price
        self.stock = stock

    def display(self):
        return f"{self.name} | Price: {self.price} | Stock: {self.stock}"


class Perishable(Product):
    def __init__(self, name, price, stock, expiry_date):
        super().__init__(name, price, stock)
        self.expiry_date = expiry_date


class Electronics(Product):
    def __init__(self, name, price, stock, warranty_years):
        super().__init__(name, price, stock)
        self.warranty_years = warranty_years


class InventoryManager:
    def __init__(self):
        self.products = {}
        self.low_stock_alert = set()

    def add_product(self, product):
        self.products[product.name] = product

        if product.stock < 5:
            self.low_stock_alert.add(product.name)

    def update_stock(self, name, new_stock):
        if name in self.products:
            self.products[name].stock = new_stock

            if new_stock < 5:
                self.low_stock_alert.add(name)
            elif name in self.low_stock_alert:
                self.low_stock_alert.remove(name)

    def show_inventory(self):
        print("\n--- Inventory ---")
        for product in self.products.values():
            print(product.display())

    def show_low_stock(self):
        print("\n--- Low Stock Items ---")
        for item in self.low_stock_alert:
            print(item)


def main():
    manager = InventoryManager()

    p1 = Perishable("Milk", 50, 3, "2026-06-10")
    p2 = Electronics("Phone", 15000, 10, 2)
    p3 = Product("Book", 200, 2)

    manager.add_product(p1)
    manager.add_product(p2)
    manager.add_product(p3)

    manager.show_inventory()
    manager.show_low_stock()

    manager.update_stock("Phone", 3)

    print("\nAfter Update:")
    manager.show_inventory()
    manager.show_low_stock()


main()

```
## OUTPUT:

<img width="597" height="564" alt="image" src="https://github.com/user-attachments/assets/0848c73d-2af3-4edd-b2cb-3015ee5ac59a" />

## EX:55 
## CODE:
```
import matplotlib.pyplot as plt

class Category:
    def __init__(self, name, limit):
        self.name = name
        self.limit = limit
        self.spent = 0

    def add_expense(self, amount):
        if amount <= 0:
            return "Invalid amount"
        self.spent += amount

    def status(self):
        if self.spent > self.limit:
            return f"{self.name}: Budget exceeded!"
        return f"{self.name}: Within budget"


class BudgetPlanner:
    def __init__(self):
        self.categories = []

    def add_category(self, category):
        self.categories.append(category)

    def show_status(self):
        print("\n--- Budget Status ---")
        for c in self.categories:
            print(c.status())

    def show_chart(self):
        names = [c.name for c in self.categories]
        spent = [c.spent for c in self.categories]

        plt.pie(spent, labels=names, autopct="%1.1f%%")
        plt.title("Monthly Budget Distribution")
        plt.show()


def main():
    planner = BudgetPlanner()

    food = Category("Food", 5000)
    travel = Category("Travel", 3000)
    shopping = Category("Shopping", 4000)

    food.add_expense(4500)
    travel.add_expense(3500)
    shopping.add_expense(2000)

    planner.add_category(food)
    planner.add_category(travel)
    planner.add_category(shopping)

    planner.show_status()
    planner.show_chart()


main()
```
## OUTPUT:

<img width="794" height="692" alt="image" src="https://github.com/user-attachments/assets/328cfd41-c317-473f-a275-a2da2b1ccf23" />
