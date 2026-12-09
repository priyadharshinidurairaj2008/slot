# Ex.No: 04 - Slot Time Table
## Date: 09.12.2026  
## Register Number: 26018361



## Aim
To write a HTML webpage to display the college slot timetable using Django framework.


## Design Steps

### Step 1:
Create a Django project and an application inside the project folder.

### Step 2:
Configure the newly created application in `INSTALLED_APPS` inside the `settings.py` file.

### Step 3:
Create a `templates` folder inside the application directory and create an HTML file named `timetable.html`.

### Step 4:
Design the weekly slot timetable and subject code details using HTML `<table>`, `<tr>`, `<th>`, `<td>` tags and CSS styling.

### Step 5:
Define a view function in `views.py` to render `timetable.html` and map the URL path in `urls.py`.

### Step 6:
Run the Django development server and verify the webpage output in the browser.

---

## Program

### `timetable.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Slot Time Table</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; }
        .sec-banner { width: 75%; max-width: 780px; margin: 10px auto; display: flex; align-items: center; justify-content: space-between; border: 1px solid #cbd5e1; padding: 8px 14px; }
        .sec-left { display: flex; align-items: center; gap: 12px; text-align: left; }
        .sec-name { color: #0b4f8a; font-size: 24px; font-weight: 900; }
        .autonomous-badge { background-color: #c8102e; color: #fff; font-size: 11px; font-weight: bold; padding: 3px 7px; border-radius: 3px; }
        .sec-sub { color: #0b4f8a; font-size: 17px; font-weight: 800; }
        .sec-aff { color: #334155; font-size: 11px; }
        .tnea-box { background-color: #163269; color: #fff; padding: 8px 14px; }
        .tnea-label { font-size: 11px; font-weight: bold; display: block; }
        .tnea-code { font-size: 28px; font-weight: 900; }
        table { width: 80%; margin: 10px auto 20px auto; border-collapse: collapse; font-size: 13px; }
        th, td { border: 2px solid black; padding: 8px; text-align: center; }
        .header-row th, .time-col { background-color: #f7e600; font-weight: bold; }
        .slot-cell { background-color: #19e6e6; }
    </style>
</head>
<body>
    <div class="sec-banner">
        <div class="sec-left">
            <div>
                <div><span class="sec-name">SAVEETHA</span> <span class="autonomous-badge">AUTONOMOUS</span></div>
                <div class="sec-sub">ENGINEERING COLLEGE</div>
                <div class="sec-aff">Approved by AICTE | Affiliated to Anna University</div>
            </div>
        </div>
        <div class="tnea-box">
            <span class="tnea-label">TNEA CODE</span>
            <span class="tnea-code">1216</span>
        </div>
    </div>

    <h3>SLOT TIME TABLE - உங்கள் பெயர் (Register Number)</h3>

    <table>
        <tr class="header-row">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
        </tr>
        <tr>
            <td class="time-col">8-10</td>
            <td class="slot-cell">FUNDAMENTALS OF C PROGRAMMING</td>
            <td class="slot-cell">COMMUNICATIVE ENGLISH</td>
            <td class="slot-cell">PHYSICS FOR QUANTUM COMPUTATION</td>
            <td class="slot-cell">STATISTICS AND NUMERICAL METHODS</td>
            <td class="slot-cell">FUNDAMENTALS OF C PROGRAMMING</td>
        </tr>
        <tr>
            <td class="time-col">10-12</td>
            <td class="slot-cell">FREE SLOT</td>
            <td class="slot-cell">FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td class="slot-cell">PRINCIPLES OF CHEMISTRY IN ENGINEERING</td>
            <td class="slot-cell">FREE SLOT</td>
            <td class="slot-cell">STATISTICS AND NUMERICAL METHODS</td>
        </tr>
        <tr>
            <td class="time-col">12-1</td>
            <td colspan="5" class="slot-cell"><b>L U N C H</b></td>
        </tr>
        <tr>
            <td class="time-col">1-3</td>
            <td class="slot-cell">FREE SLOT</td>
            <td class="slot-cell">FREE SLOT</td>
            <td class="slot-cell">COMMUNICATIVE ENGLISH</td>
            <td class="slot-cell">FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td class="slot-cell">SOFT SKILLS</td>
        </tr>
        <tr>
            <td class="time-col">3-5</td>
            <td class="slot-cell">STATISTICS AND NUMERICAL METHODS</td>
            <td class="slot-cell">FREE SLOT</td>
            <td class="slot-cell">FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</td>
            <td class="slot-cell">PHYSICS FOR QUANTUM COMPUTATION</td>
            <td class="slot-cell">PRINCIPLES OF CHEMISTRY IN ENGINEERING</td>
        </tr>
    </table>
</body>
</html>
```

### `views.py`
```python
from django.shortcuts import render

def timetable(request):
    return render(request, 'timetable.html')
```

### `urls.py`
```python
from django.contrib import admin
from django.urls import path
from slotapp import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.timetable, name='timetable'),
]
```

---

## Output
![alt text](<Screenshot 2026-12-09 080827.png>)
![alt text](<Screenshot 2026-12-09 080813.png>)

## Result
Thus the webpage to display the college slot timetable using Django framework has been created and executed successfully.