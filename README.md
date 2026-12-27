EX-08 Student Slot Schedule using Bootstrap
Date:01/12/2026
AIM:

Design a responsive, visually appealing student slot Timetable/Schedule using Bootstrap.

DESIGN STEPS:

Step 1:
Clone the repository from GitHub.

Step 2:
Create a Django project.

Step 3:
Create a New App under the Django project.

Step 4:
Add the Bootstrap CDN link inside the <head> section.

Step 5:
Insert a table element with Bootstrap table classes.

Step 6:
Construct the complete table.

Step 7:
Add a header/footer displaying copyright information.

Step 8:
Publish the website on localhost.

PROGRAM :
<!DOCTYPE html>
<html>
<head>
<title>CAMU Schedule</title>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
<nav class="navbar navbar-dark bg-primary">
<div class="container">
<a class="navbar-brand" href="#">CAMU</a>
<span class="text-white">Student Schedule</span>
</div>
</nav>

<div class="container mt-4">
<h2 class="text-center mb-4">Weekly Class Schedule</h2>

<div class="row mb-4">
<div class="col-md-4">
<div class="card text-center bg-light">
<div class="card-body"><h5>Total Subjects</h5><h3>5</h3></div>
</div>
</div>
<div class="col-md-4">
<div class="card text-center bg-light">
<div class="card-body"><h5>Working Days</h5><h3>5</h3></div>
</div>
</div>
<div class="col-md-4">
<div class="card text-center bg-light">
<div class="card-body"><h5>Periods / Day</h5><h3>6</h3></div>
</div>
</div>
</div>

<table class="table table-bordered table-striped text-center">
<thead class="table-primary">
<tr><th>Day</th><th>9-10</th><th>10-11</th><th>11-12</th><th>1-2</th><th>2-3</th><th>3-4</th></tr>
</thead>
<tbody>
<tr><td>Monday</td><td>Web</td><td>Maths</td><td>DBMS</td><td>Python</td><td>Lab</td><td>Lab</td></tr>
<tr><td>Tuesday</td><td>DBMS</td><td>Web</td><td>English</td><td>Maths</td><td>Python</td><td>Sports</td></tr>
<tr><td>Wednesday</td><td>Python</td><td>DBMS</td><td>Web</td><td>Lab</td><td>Lab</td><td>Maths</td></tr>
<tr><td>Thursday</td><td>Maths</td><td>English</td><td>Python</td><td>Web</td><td>DBMS</td><td>Library</td></tr>
<tr><td>Friday</td><td>Web</td><td>Python</td><td>Maths</td><td>English</td><td>Lab</td><td>Lab</td></tr>
</tbody>
</table>
</div>

<footer class="bg-primary text-white text-center p-3 mt-4">
Designed by Aishlyn
</footer>
</body>
</html>

OUTPUT:
<img width="1912" height="947" alt="Screenshot 2026-12-27 180632" src="https://github.com/user-attachments/assets/5a19bf6c-6f4e-4dde-ba25-51faf29430d6" />


RESULT:
A responsive, visually appealing student slot Timetable/Schedule web page using Bootstrap was designed successfully.
