# Ex.05 Complex Problem: Restaurant Website
## Date: 16-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
home.html
```
<html>
    <head>
        <title>Home</title>
        <link href="home.css" rel="stylesheet">
    </head>
    <body>
        <nav class="id2">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav>
        <i><h1 class="homehead">Welcome to Lavanya Restaurant</h1></i>
        <i><h1 class="quote">"Every Dish Tells a Story, Every Bite Creates a Memory." </h1></i>
        <footer class="footer"> 
            &copy; Designed by Lavanya(26009527) 
        </footer>
    </body>
</html>
```
home.css
```
body
{
    background-image: url("background.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    margin: 0;
    padding: 0;
}
.id2
{
    background:rgb(221, 228, 8);
    padding: 15px 5px;
    width: 100%;
    border: solid 3px black;
    border-radius: 5px;
    display: flex;
    justify-content: space-evenly;
    flex-direction: row;
    margin: auto;
    color: orange;
}
.id2 a
{
    color: black;
    text-decoration: none;
    font-weight: bold;
    font-size: 20px;
}
.homehead
{
    text-align: center;
    font-size: 80px;
    color: rgb(86, 46, 232);
    margin-bottom: 10px;
}
.quote
{
    text-align: center;
    font-size: 45px;
    color: rgb(15, 98, 192);
    margin-top: 0;
}
.spac
{
    display: flex;
    justify-content: space-evenly;
    gap: 35px;
    margin: 40px;
    padding: 85px;
}
.footer
{
    background: rgb(173, 228, 8);
    color: black;
    text-align: center;
    border: 3px solid black;
    padding: 10px;
    border-top: 3px solid black;
    font-weight: bold;
    margin-top: 50px;
    bottom: 0;
    left: 0;
    width: 100%;
    position: fixed;
}
.img
{
    width: 360px;
    height: 270px;
    border: 3px;
    border-radius: 10px;
}
```
menu.html
```
<html>
    <head>
        <link href="menu.css" rel="stylesheet">
    </head>
    <body>
        <nav class="id2">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>
        <h1 class="foodhead">OUR DELICIOUS FOODS</h1>
        <div class="mainbox">
            <div class="box">
            <img src="chicken biryani.jpg" class="food">
            <h3>Parotta</h3>
            <h4>RS : 150</h4>
        </div>
        <div class="box">
            <img src="chicken gravy.jpg" class="food">
            <h3>Egg Biriyani</h3>
            <h4>RS : 240</h4>
        </div>
        <div class="box">
            <img src="Crispy Balls.png" class="food">
            <h3>Fried Rice(veg)</h3>
            <h4>RS :70 </h4>
        </div>
        <div class="box">
            <img src="fish fry.jpg" class="food">
            <h3>Egg Rice</h3>
            <h4>RS : 120</h4>
        </div>
        <div class="box">
            <img src="fish gravy.jpg" class="food">
            <h3>Chapathi</h3>
            <h4>RS : 150</h4>
        </div>
        <div class="box">
            <img src="Naan.png" class="food">
            <h3>Chapathi</h3>
            <h4>RS : 70</h4>
        </div>
        <div class="box">
            <img src="Noodles.png" class="food">
            <h3>Chapathi</h3>
            <h4>RS : 90</h4>
        </div>
        <div class="box">
            <img src="Paneer roll.png" class="food">
            <h3>Chapathi</h3>
            <h4>RS : 60</h4>
        </div>
        <div class="box">
            <img src="Pasta.jpg" class="food">
            <h3>Chapathi</h3>
            <h4>RS : 110</h4>
        </div>
        <div class="box">
            <img src="pizza.jpg" class="food">
            <h3>Chapathi</h3>
            <h4>RS : 320</h4>
        </div>
        <div class="box">
            <img src="Sandwich.png" class="food">
            <h3>Chapathi</h3>
            <h4>RS : 70</h4>
        </div>
        <footer class="footer"> 
            &copy; Designed by Lavanya (26009527)
        </footer>
    </body>
</html>
```
menu.css
```
body
{
    background-image: url("background.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    margin: 0;
    padding: 0 0 80px 0;
}
.id2 a
{
    color: rgb(37, 133, 64);
    text-decoration: none;
    font-weight: bold;
    font-size: 20px;
}
.id2
{
    background: rgb(31, 203, 45);
    padding: 16px 5px;
    width: 100%;
    border: 2px solid rgb(153, 0, 255);
    border-radius: 5px;
    display: flex;
    justify-content: space-evenly;
    flex-direction: row;
    margin: auto;
    top: 0;
  
}
.foodhead
{
    text-align: center;
    font-size: 45px;
    color: rgb(57, 20, 244);
    margin-top: 85px;
    margin-bottom: 100px;
}
.mainbox
{
    display: flex;
    justify-content: space-evenly;
    flex-wrap: nowrap;
    gap: 10px;
    margin: 20px 10px;
    padding: 10px;
}
.box
{
    background: rgb(249, 2, 2);
    width: 18%;
    text-align: center;
    border: 3px rgb(0, 0, 0);
    border-radius: 25px;
    padding: 2px;
}
.box h3
{
    font-size: 20px;
    color: rgb(0, 0, 0);
    margin: 10px 2px;
}
.box h4
{
    font-size: 18px;
    color: rgb(107, 229, 42);
    margin: 10px;
}
.food
{
    width: 100%;
    height: 160px;
    border: 3px black;
    border-radius: 25px;
}
.footer
{
    background: rgb(115, 127, 131);
    color: black;
    text-align: center;
    border: 3px solid black;
    padding: 10px;
    border-top: 3px solid black;
    font-weight: bold;
    margin-top: 50px;
    bottom: 0;
    left: 0;
    width: 100%;
    position: fixed;
}
```
admin.html
```
<html>
    <head>
        <link href="admin.css" rel="stylesheet">
    </head>
    <body>
        <nav class="id2">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>
        <h1 class="adminhead">Administration Team</h1>
        <div class="adminbox">
            <div class="admin">
                <img src="lavanya.jpeg">
                <h3>Lavanya</h3>
                <h3>Manager</h3>
            </div>
            <div class="admin">
                <img src="Vijay.jpg">
                <h3>Vijay</h3>
                <h3>Assistant Manager</h3>
            </div>
            <div class="admin">
                <img src="Virat Kohli.jpg">
                <h3>Virat Kholi</h3>
                <h3>Head chef</h3>
            </div>
            <div class="admin">
                <img src="Rashmika.jpg">
                <h3>Rashmika</h3>
                <h3>Assistant chef</h3>
            </div>
            <div class="admin">
                <img src="Anupama.jpg">
                <h3>Anupama</h3>
                <h3>Accountant Manager</h3>
            </div>
            <div class="admin">
                <img src="Ajith.jpg">
                <h3>Ajith</h3>
                <h3>Cashier</h3>
            </div>
        </div>
        <footer class="footer"> 
            &copy; Designed by Lavanya(26009527)
        </footer>
    </body>
</html>
```
admin.css
```
body
{
    background-image: url("background.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    margin: 0;
    padding: 0;
}
.id2
{
    background: rgb(49, 239, 122);
    padding: 15px 5px;
    width: 100%;
    border-radius: 5px;
    display: flex;
    justify-content: space-evenly;
    flex-direction: row;
    margin: auto;
    color: black;
}
.id2 a
{
    color: black;
    text-decoration: none;
    font-weight: bold;
    font-size: 20px;
}
.adminbox
{
    display: flex;
    justify-content: space-evenly;
    flex-wrap: nowrap;
    gap: 10px;
    margin: 15px;
    width: 95%;
}
.adminhead
{
    text-align: center;
    font-size: 60px;
    color: rgb(109, 16, 222);
    margin-top: 85px;
    margin-bottom: 100px;
}
.admin
{
    background: white;
    flex: 1;
    min-width: 0;
    text-align: center;
    border: 4px solid black;
    border-radius: 30px;
    padding: 4px;
}
.admin img
{
    width: 85%;
    height: 180px;
    border: 3px  black;
    border-radius: 35px;
}
.admin h3
{
    font-size: 16px;
    color: black;
    text-align: center;
}
.footer
{
    background: rgb(239, 49, 74);
    color: black;
    text-align: center;
    border: 3px solid black;
    padding: 10px;
    border-top: 3px solid black;
    font-weight: bold;
    margin-top: 50px;
    bottom: 0;
    left: 0;
    width: 100%;
    position: fixed;
}
```
contact.html
```
<html>
    <head>
        <title>Contact</title>
        <link href="contact.css" rel="stylesheet">
    </head>
    <body>
        <nav class="id2">
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>
        </nav>
        <h1 class="Contact">CONTACT US</h1>
        <div class="contactbox">
            <div class="card">
                <h2>Address</h2>
                <p>
                    No.267,Nethaji nagar,T nagar<br>
                    chennai - 603002
                </p> 
            </div>
            <div class="card">
                <h2>Mobile Number</h2>
                <p>934231xxxx</p>
            </div>
            <div class="card">
                <h2>Email ID</h2>
                <p>Lavanya@gmail.com</p>
            </div>
        </div>
        <footer class="footer">
            &copy; Designed by Lavanya (26009527)
        </footer>
    </body>
</html>
```
contact.css
```
body
{
    background-image: url("background.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    margin: 0;
    padding: 0 0 80px 0;
}
.id2
{
    background: rgb(22, 196, 77);
    padding: 14px 5px;
    width: 100%;
    border: 2px solid black;
    display: flex;
    justify-content: space-evenly;
}
.id2 a
{
    color: black;
    text-decoration: none;
    font-weight: bold;
    font-size: 20px;
}
.Contact
{
    text-align: center;
    font-size: 45px;
    color: rgb(185, 19, 19);
    margin-top: 50px;
    margin-bottom: 15px;
    text-shadow: 2px 2px 5px black;
}
.contactbox
{
    display: flex;
    justify-content: space-evenly;
    align-items: center;
    flex-wrap: wrap;
    gap: 25px;
    margin: 30px;
}
.subtitle
{
    text-align: center;
    color: white;
    font-size: 20px;
    margin-bottom: 40px;
    text-shadow: 2px 2px 5px black;
}
.card
{
    background: white;
    width: 280px;
    height: 220px;
    text-align: center;
    padding: 15px;
    border: 3px solid rgb(14, 212, 234);
    border-radius: 20px;
    box-shadow: 0px 5px 15px black;
    transition: 0.3s;
}
.card h2
{
    color: darkorange;
    font-size: 26px;
    margin: 20px 0;
}
.message
{
    background: black;
    color: white;
    text-align: center;
    width: 75%;
    margin: 45px auto;
    padding: 25px;
    border: 4px solid orange;
    border-radius: 15px;
}
.card p
{
    color: black;
    font-size: 18px;
    line-height: 1.5;
}
.message p
{
    font-size: 18px;
    line-height: 1.5;
}
.message h2
{
    color: orange;
    font-size: 30px;
}
.footer
{
    background: rgb(228, 8, 166);
    color: black;
    text-align: center;
    border: 3px solid black;
    padding: 10px;
    font-weight: bold;
    bottom: 0;
    left: 0;
    width: 100%;
    position: fixed;
}
```

## OUTPUT:
![alt text](<Screenshot (20).png>)
![alt text](<Screenshot (21).png>)
![alt text](<Screenshot (22).png>)
![alt text](<Screenshot (23).png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
