
EX03 – TIME TABLE
=================


PROGRAM:

1. Create Django Project:

django-admin startproject TimeTable
cd TimeTable
python manage.py startapp timetable


2. settings.py

Add 'timetable' inside INSTALLED_APPS.

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'timetable',
]


3. views.py

from django.shortcuts import render

def home(request):
    return render(request, 'timetable.html')


4. Create timetable/urls.py

from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]


5. Project urls.py

Open TimeTable/urls.py

from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('timetable.urls')),
]


6. Create HTML Template

Create a folder named templates inside timetable.

Create a file named timetable.html inside templates.

<!DOCTYPE html>
<html>
<head>
    <title>My Slot Timetable</title>
</head>
<body>

<h1 align="center">MY SLOT TIMETABLE</h1>

<table border="1" align="center" cellpadding="10">

    <tr>
        <th>DAY</th>
        <th>9-10 AM</th>
        <th>10-11 AM</th>
        <th>11-12 PM</th>
        <th>12-1 PM</th>
        <th>1-2 PM</th>
    </tr>

    <tr>
        <th>Monday</th>
        <td>Python</td>
        <td>Java</td>
        <td>Maths</td>
        <td>DBMS</td>
        <td>Lunch</td>
    </tr>

    <tr>
        <th>Tuesday</th>
        <td>HTML</td>
        <td>CSS</td>
        <td>Python</td>
        <td>Maths</td>
        <td>Lunch</td>
    </tr>

    <tr>
        <th>Wednesday</th>
        <td>Java</td>
        <td>DBMS</td>
        <td>HTML</td>
        <td>CSS</td>
        <td>Lunch</td>
    </tr>

    <tr>
        <th>Thursday</th>
        <td>Maths</td>
        <td>Python</td>
        <td>Java</td>
        <td>DBMS</td>
        <td>Lunch</td>
    </tr>

    <tr>
        <th>Friday</th>
        <td>CSS</td>
        <td>HTML</td>
        <td>DBMS</td>
        <td>Python</td>
        <td>Lunch</td>
    </tr>

</table>

</body>
</html>


7. EXECUTION:

python manage.py runserver


8. OUTPUT:

Open the browser and enter:

http://127.0.0.1:8000/

The webpage displays the weekly slot timetable.


RESULT:

Thus, the Django application was successfully created
and the slot timetable was displayed using an HTML table.


## OUTPUT


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
