# Ex04 Time Table
# Date:20/11/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<!DOCTYPE html>
<html> 
<head>
    <title>Timetable</title>
</head>            
<title>Google <div class="Timetable"></div></title>
    <body> 
     <center> 
     <img src="logo.png" height="150" width="800">
     </center>
      <h3 align="center">  SLOT TIME TABLE - THARUN K ( ROLL NO: 26015534) </h3>
        <table align="center" border="5" cellpadding="6" cellspacing="2" bgcolor="cyan">
        <tr>
          <th bgcolor="yellow">Day</th>    
          <th bgcolor="yellow">8.00-9.30</th>
          <th bgcolor="yellow">9.45-11.15</th>
          <th bgcolor="yellow">11.15-1.00</th>
          <th bgcolor="yellow">1.15-2.45</th>
          <th bgcolor="yellow">3.00-4.30</th>
        </tr>
        <tr>
           <th bgcolor="yellow">MONDAY </th>
           <td><center>FREE</center></td>
           <td><center>FUN WEB APP</center></td>
           <td rowspan="6"><center>LUNCH<br>(OR)<br>MENTOR MEET</br></center> </td>
           <td><center>FREE</center></td>
           <td><CENTER>FREE</CENTER></td>
        </tr>
        <tr>
            <th bgcolor="yellow">TUESDAY  </th>
            <td><center>FREE</center></td>
            <td><center>PYTHON</center></td>
            <td><center>ENG MAC PRO DEV</center></td>
            <td><center>FREE</center></td>
         </tr> 
         <tr>
            <th bgcolor="yellow">WEDNESDAY </th>
            <td><center>FUN WEB APP</center></td>
            <td><center>FREE</center></td>
            <td><center>FREE</center></td>
            <td><center>CA</center></td>
         </tr> 
         <tr>
            <th bgcolor="yellow">THURSDAY  </th>
            <td><center>FUN WEB APP</center></td>
            <td><center>PYTHON</center></td>
            <td><center>JAPANESE</center></td>
            <td><center>ENG MAC PRO DEV</center></td>
         </tr>
          <tr>
            <th bgcolor="yellow">FRIDAY    </th>
            <td><center>STATISTICS</center></td>
            <td><center>FREE</center></td>
            <td><center>JAPANESE</center></td>
            <td><center>CA</center></td>
         </tr>
         <tr>
            <th bgcolor="yellow">SATURDAY  </th>
            <td><center>STATISTICS</center></td>
            <td><center>PYTHON</center></td>
            <td><center>BEEE</center></td>
            <td><center>FREE</center></td>
         </tr>
        </table>
        <br> 
        <table border="5" cellpadding="7" cellspacing="2" align="center">
         <tr>
           <th><h4>S.NO</h4></th>    
           <th><h4>SUBJECT CODE </h4></th>
           <th><h4>SUBJECT NAME </h4></th>
         </tr>
         <tr>
            <th>1.</th>
            <td><center>19EE305</center></td>
            <td><center>BASIC ELECTRICAL,ELECTRONICS AND MEASUREMENT ENGINEERING</center></td>
         </tr>
         <tr>
             <th>2.</th>
             <td><center>19CS305</center></td>
             <td><center>COMPUTER ARCHITECTURE</center></td>
          </tr> 
          <tr>
             <th>3.</th>
             <td><center>19AI303</center></td>
             <td><center>ENGINEERING MECHANICS AND PRODUCT DEVELOPMENT</center></td>
          </tr> 
          <tr>
             <th>4.</th>
             <td><center>19AI414</center></td>
             <td><center>FUNDAMENTAL WEB APPLICATION DEVELOPMENT</center></td>
          </tr>
           <tr>
             <th>5.</th>
             <td><center>N5</center></td>
             <td><center>JAPANESE LANGUAGE N5 BASIC</center></td>
          </tr>
          <tr>
             <th>6.</th>
             <td><center>19AI301</center></td>
             <td><center>PYTHON PROGRAMMING</center></td>
         </tr>
         <tr>
             <th>7.</th>
             <td><center>19MA211</center></td>
             <td><center>STATISTICS AND NUMERICALS METHODS</center></td>
         </tr>
         </table>   
    </body>
</html>
```
# OUTPUT
<img width="1454" height="809" alt="WhatsApp Image 2026-12-08 at 7 11 44 AM" src="https://github.com/user-attachments/assets/5f0fe9be-2de6-4efe-9965-8b84fd7892cf" />


# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
