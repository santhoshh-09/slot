# Ex03 Time Table
## Date:08.12.26

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Weekly Class Timetable</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #edf3fa;
            margin: 0;
            padding: 30px 15px;
        }

        h1 {
            text-align: center;
            color: #234361;
            font-size: 26px;
            margin-top: 15px;
            margin-bottom: 15px;
        }

        h2 {
            text-align: center;
            color: #111;
            font-size: 20px;
            margin-bottom: 15px;
        }

        p {
            text-align: center;
            color: #666;
            font-size: 14px;
            margin-bottom: 25px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: center;
            background-color: white;
        }

        th, td {
            border: 2px solid white;
            padding: 18px 10px;
            font-size: 13px;
        }

        th {
            background-color: #79c6d9;
            color: #243c50;
            font-weight: bold;
        }

        .time {
            background-color: #79c6d9;
            color: #243c50;
            font-weight: bold;
            white-space: nowrap;
        }

        .python {
            background-color: #c9c0ed;
            font-weight: bold;
        }

        .edm {
            background-color: #c6e7a9;
            font-weight: bold;
        }

        .fwad {
            background-color: #f2bfd5;
            font-weight: bold;
        }

        .english {
            background-color: #b8dfd5;
            font-weight: bold;
        }

        .maths {
            background-color: #fff0a6;
            font-weight: bold;
        }

        .beee {
            background-color: #f4c69f;
            font-weight: bold;
        }

        .mentor {
            background-color: #f9df9e;
            font-weight: bold;
        }

        .free {
            background-color: #d6e8ff;
            color: black;
            font-weight: bold;
        }

        .off {
            background-color: #e2e2e2;
            color: #555;
            font-weight: bold;
        }

        @media screen and (max-width: 800px) {
            .table-container {
                overflow-x: auto;
            }

            table {
                min-width: 950px;
            }
        }
    </style>
</head>

<body>

    <center>
        <img src="logo.png" width="600">
    </center>

    <h1>MY WEEKLY CLASS TIMETABLE</h1>

    <h2>SAI SANTHOSH S-(26019260)</h2>

    <p>My College Academic Schedule</p>

    <div class="table-container">

        <table>

            <tr>
                <th>TIME</th>
                <th>MONDAY</th>
                <th>TUESDAY</th>
                <th>WEDNESDAY</th>
                <th>THURSDAY</th>
                <th>FRIDAY</th>
                <th>SATURDAY</th>
            </tr>

            <tr>
                <td class="time">8:00 - 9:45 AM</td>
                <td class="python">Python Programming</td>
                <td class="python">Python Programming</td>
                <td class="python">Python Programming</td>
                <td class="english">Communicative English</td>
                <td class="off">OFF</td>
                <td class="maths">Matrix Algebra and Calculus</td>
            </tr>

            <tr>
                <td class="time">9:45 - 11:15 AM</td>
                <td class="edm">Engineering Design and Modelling</td>
                <td class="fwad">Fundamentals of Web Application Development</td>
                <td class="free">Free</td>
                <td class="edm">Engineering Design and Modelling</td>
                <td class="off">OFF</td>
                <td class="beee">Basic Electrical and Electronics Engineering</td>
            </tr>

            <tr>
                <td class="time">11:30 AM - 12:15 PM</td>
                <td class="mentor">Mentor Meeting</td>
                <td class="mentor">Mentor Meeting</td>
                <td class="mentor">Mentor Meeting</td>
                <td class="mentor">Mentor Meeting</td>
                <td class="off">OFF</td>
                <td class="off">Mentor OFF</td>
            </tr>

            <tr>
                <td class="time">1:15 - 2:45 PM</td>
                <td class="free">Free</td>
                <td class="fwad">Fundamentals of Web Application Development</td>
                <td class="free">Free</td>
                <td class="maths">Matrix Algebra and Calculus</td>
                <td class="off">OFF</td>
                <td class="english">Communicative English</td>
            </tr>

            <tr>
                <td class="time">3:00 - 4:30 PM</td>
                <td class="free">Free</td>
                <td class="free">Free</td>
                <td class="fwad">Fundamentals of Web Application Development</td>
                <td class="free">Free</td>
                <td class="off">OFF</td>
                <td class="free">Free</td>
            </tr>

        </table>

    </div>

</body>
</html>
~~~

## OUTPUT
![alt text](<Screenshot 2026-12-08 115343.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
