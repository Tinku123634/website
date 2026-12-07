# Ex.05 Restaurant Website
# Date:
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
## urls.py
```python
from django.contrib import admin
from django.urls import path
from restaurant import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.home, name='home'),
    path('menu/', views.menu, name='menu'),
    path('administration/', views.administration, name='administration'),
    path('contact/', views.contact, name='contact'),
]
```

## views.py
```python
from django.shortcuts import render


def home(request):
    return render(request, 'index.html')


def menu(request):
    return render(request, 'menu.html')


def administration(request):
    return render(request, 'administration.html')


def contact(request):
    return render(request, 'contact.html')
```

## base.html
```html
{% load static %}<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Spice Garden</title>
    <link rel="stylesheet" href="{% static 'style.css' %}">
</head>
<body>
    <div class="page">
        <header>
            <span class="logo">SG</span>
            <h1>SPICE GARDEN</h1>
        </header>
        <nav>
            <a href="{% url 'home' %}" {% if request.resolver_match.url_name == 'home' %}class="active"{% endif %}>Home</a>
            <a href="{% url 'menu' %}" {% if request.resolver_match.url_name == 'menu' %}class="active"{% endif %}>Menu</a>
            <a href="{% url 'administration' %}" {% if request.resolver_match.url_name == 'administration' %}class="active"{% endif %}>Administration</a>
            <a href="{% url 'contact' %}" {% if request.resolver_match.url_name == 'contact' %}class="active"{% endif %}>Contact Us</a>
        </nav>
        {% block content %}{% endblock %}
        <footer>Designed and developed by TINKU S</footer>
    </div>
</body>
</html>
```

## index.html
```html
{% extends 'base.html' %}
{% load static %}

{% block content %}
<section class="banner">
    <h2>20% Off This Weekend</h2>
    <p>Enjoy our biryani, tandoori specials and fresh dosas all weekend long. Freshly prepared every day for dine-in and takeaway.</p>
</section>
<div class="grid">
    <div class="card">
        <h3>Our New Menu</h3>
        <img src="{% static 'images/new_menu.jpg' %}" alt="Our New Menu">
        <p>Explore our freshly updated menu of South Indian, North Indian and Chinese dishes.</p>
    </div>
    <div class="card">
        <h3>Book a Table</h3>
        <img src="{% static 'images/table.jpg' %}" alt="Book a Table">
        <p>Planning a family dinner? Call us to reserve your table in advance.</p>
    </div>
    <div class="card">
        <h3>Opening Hours</h3>
        <img src="{% static 'images/hours.jpg' %}" alt="Opening Hours">
        <p>Visit us for breakfast, lunch or dinner, 7:00 AM to 11:00 PM, all days.</p>
    </div>
</div>
{% endblock %}
```

## menu.html
```html
{% extends 'base.html' %}
{% load static %}

{% block content %}
<main>
        <h2>Our Menu</h2>
        <div class="grid">
            <div class="card"><img src="{% static 'images/dosa.jpg' %}" alt="Masala Dosa"><h3>Masala Dosa</h3><p>₹80</p></div>
            <div class="card"><img src="{% static 'images/idli.jpg' %}" alt="Idli Sambar"><h3>Idli Sambar</h3><p>₹50</p></div>
            <div class="card"><img src="{% static 'images/vada.jpg' %}" alt="Medu Vada"><h3>Medu Vada</h3><p>₹45</p></div>
            <div class="card"><img src="{% static 'images/biryani.jpg' %}" alt="Chicken Biryani"><h3>Chicken Biryani</h3><p>₹220</p></div>
            <div class="card"><img src="{% static 'images/paneer.jpg' %}" alt="Paneer Butter Masala"><h3>Paneer Butter Masala</h3><p>₹180</p></div>
            <div class="card"><img src="{% static 'images/naan.jpg' %}" alt="Butter Naan"><h3>Butter Naan</h3><p>₹40</p></div>
            <div class="card"><img src="{% static 'images/friedrice.jpg' %}" alt="Veg Fried Rice"><h3>Veg Fried Rice</h3><p>₹130</p></div>
            <div class="card"><img src="{% static 'images/noodles.jpg' %}" alt="Hakka Noodles"><h3>Hakka Noodles</h3><p>₹140</p></div>
            <div class="card"><img src="{% static 'images/samosa.jpg' %}" alt="Samosa"><h3>Samosa</h3><p>₹30</p></div>
            <div class="card"><img src="{% static 'images/icecream.jpg' %}" alt="Ice Cream"><h3>Ice Cream</h3><p>₹70</p></div>
            <div class="card"><img src="{% static 'images/coffee.jpg' %}" alt="Filter Coffee"><h3>Filter Coffee</h3><p>₹35</p></div>
            <div class="card"><img src="{% static 'images/juice.jpg' %}" alt="Fresh Juice"><h3>Fresh Juice</h3><p>₹60</p></div>
        </div>
    </main>
{% endblock %}
```

## administration.html
```html
{% extends 'base.html' %}
{% load static %}

{% block content %}
<main>
        <h2>Our Administration</h2>
        <div class="grid">
            <div class="card"><img src="{% static 'images/person1.jpg' %}" alt="Arun Kumar"><h3>Arun Kumar</h3><p>Owner</p></div>
            <div class="card"><img src="{% static 'images/person2.jpg' %}" alt="Priya Sharma"><h3>Priya Sharma</h3><p>General Manager</p></div>
            <div class="card"><img src="{% static 'images/person3.jpg' %}" alt="Rahul Verma"><h3>Rahul Verma</h3><p>Head Chef</p></div>
            <div class="card"><img src="{% static 'images/person4.jpg' %}" alt="Divya Raj"><h3>Divya Raj</h3><p>Accountant</p></div>
            <div class="card"><img src="{% static 'images/person5.jpg' %}" alt="Karthik S"><h3>Karthik S</h3><p>Floor Supervisor</p></div>
            <div class="card"><img src="{% static 'images/person6.jpg' %}" alt="Meena Devi"><h3>Meena Devi</h3><p>Customer Relations</p></div>
        </div>
    </main>
{% endblock %}
```

## contact.html
```html
{% extends 'base.html' %}

{% block content %}
<main>
        <h2>Contact Us</h2>
        <p><b>Address:</b> 12, Sample Street, Chennai, Tamil Nadu</p>
        <p><b>Phone:</b> +91 00000 00000</p>
        <p><b>E-mail:</b> info@spicegarden.example</p>
        <p><b>Timings:</b> 7:00 AM to 11:00 PM, all days</p>
    </main>
{% endblock %}
```

## style.css
```css
/* Colour scheme: Maroon #7b1e1e, Gold #e0a100, Cream #fff8ec, Dark brown #2e1a12 */
* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: "Segoe UI", Arial, sans-serif; background: #fff8ec; color: #2e1a12; }
.page { max-width: 700px; margin: auto; padding: 12px; }

header { display: flex; justify-content: center; align-items: center; gap: 10px; margin-bottom: 18px; }
header h1 { color: #7b1e1e; font-size: 24px; letter-spacing: 3px; }
.logo { width: 40px; height: 40px; line-height: 40px; border-radius: 50%; background: #7b1e1e; color: #e0a100; text-align: center; font-weight: bold; }

nav { display: flex; justify-content: space-around; flex-wrap: wrap; background: #2e1a12; border-radius: 10px; padding: 10px; margin-bottom: 18px; }
nav a { color: #fff8ec; text-decoration: none; font-weight: 600; font-size: 14px; padding: 6px 10px; border-radius: 5px; }
nav a:hover, nav a.active { background: #e0a100; color: #2e1a12; }

.banner { height: 200px; border-radius: 12px; padding: 20px; display: flex; flex-direction: column; justify-content: flex-end; color: white;
    background: linear-gradient(rgba(0,0,0,0.3), rgba(0,0,0,0.75)), url("images/banner.jpg") center / cover #7b1e1e; }
.banner h2 { color: #ffd98a; }
.banner p { font-size: 13px; }

main { text-align: center; padding: 10px 0; }
main h2 { color: #7b1e1e; margin-bottom: 18px; }
main p { line-height: 1.7; }

.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 14px; margin-top: 18px; }
.card { background: #fdeed3; border: 1px solid #ecd3a4; border-radius: 10px; padding: 14px; }
.card h3 { color: #2e1a12; margin-bottom: 10px; font-size: 17px; }
.card img { width: 100%; height: 120px; object-fit: cover; border-radius: 6px; margin-bottom: 8px; }
.card p { font-size: 13px; }

footer { background: #7b1e1e; color: #fff8ec; text-align: center; padding: 14px; border-radius: 10px; margin-top: 18px; }
```

# OUTPUT:


![alt text](<Screenshot 2026-12-07 231556.png>)

![alt text](<Screenshot 2026-12-07 231605.png>)

![alt text](<Screenshot 2026-12-07 231612.png>)


![alt text](<Screenshot 2026-12-07 231621.png>)

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
