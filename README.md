# Ex.05 Restaurant Website
## Date:2/11/2026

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
Publish the website in the given URL.

## PROGRAM:
~~~
from http.server import HTTPServer, BaseHTTPRequestHandler
content = """
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Spice Garden Restaurant</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family: Arial, sans-serif;
    background:#F5EBDD;
    color:#333;
}

header{
    text-align:center;
    padding:25px;
    background:white;
}

.logo{
    color:#2E5E4E;
    font-size:42px;
    font-weight:bold;
    letter-spacing:3px;
}

nav{
    background:#2E5E4E;
    margin:10px 20px;
    border-radius:10px;
    padding:15px;
    text-align:center;
}

nav a{
    color:white;
    text-decoration:none;
    margin:0 30px;
    font-weight:bold;
    font-size:18px;
}

nav a:hover{
    color:#ffd700;
}

.banner{
    background:url("https://images.unsplash.com/photo-1504674900247-0877df9cc836?w=1200") center/cover;
    height:350px;
    margin:20px;
    border-radius:15px;
    color:white;
    display:flex;
    align-items:center;
}

.banner-content{
    background:rgba(0,0,0,0.5);
    padding:30px;
    margin-left:30px;
    border-radius:10px;
}

.banner h1{
    font-size:50px;
    margin-bottom:10px;
}

.section{
    padding:40px 20px;
}

.section-title{
    text-align:center;
    color:#2E5E4E;
    margin-bottom:30px;
    font-size:36px;
}

.home-cards{
    display:flex;
    flex-wrap:wrap;
    gap:20px;
    justify-content:center;
}

.card{
    background:white;
    padding:20px;
    width:320px;
    border-radius:10px;
    box-shadow:0 0 10px rgba(0,0,0,0.1);
}

.card img{
    width:100%;
    border-radius:10px;
    margin:15px 0;
}

.menu-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.menu-item{
    background:white;
    border-radius:10px;
    overflow:hidden;
    text-align:center;
    box-shadow:0 0 10px rgba(0,0,0,0.1);
}

.menu-item img{
    width:100%;
    height:180px;
    object-fit:cover;
}

.menu-item h3{
    margin:15px 0;
}

.price{
    color:#E67E22;
    font-size:20px;
    font-weight:bold;
    padding-bottom:15px;
}

.admin-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.admin-card{
    background:white;
    text-align:center;
    padding:20px;
    border-radius:10px;
    box-shadow:0 0 10px rgba(0,0,0,0.1);
}

.admin-card img{
    width:140px;
    height:140px;
    border-radius:50%;
    object-fit:cover;
}

.admin-card h3{
    margin-top:15px;
}

.designation{
    color:#E67E22;
    font-weight:bold;
}

.contact-box{
    background:white;
    max-width:700px;
    margin:auto;
    padding:30px;
    border-radius:10px;
    text-align:center;
    box-shadow:0 0 10px rgba(0,0,0,0.1);
}

.contact-box p{
    margin:15px 0;
    font-size:18px;
}

footer{
    background:#2E5E4E;
    color:white;
    text-align:center;
    padding:25px;
    margin-top:40px;
}

@media(max-width:768px){
    nav a{
        display:block;
        margin:10px;
    }

    .banner h1{
        font-size:32px;
    }
}
</style>

</head>
<body>

<header>
    <div class="logo">SPICE GARDEN</div>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#administration">Administration</a>
    <a href="#contact">Contact Us</a>
</nav>

<section id="home">
    <div class="banner">
        <div class="banner-content">
            <h1>30% Off This Weekend</h1>
            <p>
                Enjoy delicious Indian, Chinese and Continental dishes
                with exciting weekend offers at Spice Garden Restaurant.
            </p>
        </div>
    </div>

    <div class="section">
        <div class="home-cards">

            <div class="card">
                <h2>Our New Menu</h2>
                <img src="https://images.unsplash.com/photo-1567188040759-fb8a883dc6d8?w=600">
                <p>
                    Discover our latest special dishes including Paneer Tikka,
                    Tandoori Chicken and Veg Biryani.
                </p>
            </div>

            <div class="card">
                <h2>Book a Table</h2>
                <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=500">
                <p>
                    Reserve your table online and enjoy a memorable dining
                    experience with family and friends.
                </p>
            </div>

            <div class="card">
                <h2>Opening Hours</h2>
                <img src="https://images.unsplash.com/photo-1552566626-52f8b828add9?w=500">
                <p>
                    Mon-Fri: 10am - 10pm<br><br>
                    Sat: 10am - 11pm<br><br>
                    Sun: 9am - 11pm
                </p>
            </div>

        </div>
    </div>
</section>

<section id="menu" class="section">
    <h1 class="section-title">Our Menu</h1>

    <div class="menu-grid">

        <div class="menu-item">
            <img src="https://images.unsplash.com/photo-1567188040759-fb8a883dc6d8?w=600" alt="Paneer Tikka">
            <h3>Paneer Tikka</h3>
            <div class="price">₹220</div>
        </div>

        <div class="menu-item">
    <img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?w=600&auto=format&fit=crop"
         alt="Veg Biryani">
    <h3>Veg Biryani</h3>
    <div class="price">₹180</div>
</div>
        <div class="menu-item">
            <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=600" alt="Butter Naan">
            <h3>Butter Naan</h3>
            <div class="price">₹40</div>
        </div>

        <div class="menu-item">
            <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=600" alt="Masala Dosa">
            <h3>Masala Dosa</h3>
            <div class="price">₹120</div>
        </div>

        <div class="menu-item">
            <img src="https://images.unsplash.com/photo-1512058564366-18510be2db19?w=600" alt="Fried Rice">
            <h3>Fried Rice</h3>
            <div class="price">₹170</div>
        </div>

        <div class="menu-item">
            <img src="https://images.unsplash.com/photo-1626804475297-41608ea09aeb?w=600" alt="Gobi Manchurian">
            <h3>Gobi Manchurian</h3>
            <div class="price">₹190</div>
        </div>

        <div class="menu-item">
            <img src="https://images.unsplash.com/photo-1529563021893-cc83c992d75d?w=600" alt="Tandoori Chicken">
            <h3>Tandoori Chicken</h3>
            <div class="price">₹320</div>
        </div>

        <div class="menu-item">
            <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?w=600" alt="Chicken 65">
            <h3>Chicken 65</h3>
            <div class="price">₹240</div>
       

    </div>
</section>

<section id="administration" class="section">
    <h1 class="section-title">Administration</h1>

    <div class="admin-grid">

        <div class="admin-card">
            <img src="https://randomuser.me/api/portraits/men/1.jpg">
            <h3>Arun Kumar</h3>
            <p class="designation">Managing Director</p>
        </div>

        <div class="admin-card">
            <img src="https://randomuser.me/api/portraits/women/2.jpg">
            <h3>Priya Sharma</h3>
            <p class="designation">Restaurant Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://randomuser.me/api/portraits/men/3.jpg">
            <h3>Rahul Verma</h3>
            <p class="designation">Head Chef</p>
        </div>

        <div class="admin-card">
            <img src="https://randomuser.me/api/portraits/women/4.jpg">
            <h3>Sneha Reddy</h3>
            <p class="designation">Assistant Chef</p>
        </div>

        <div class="admin-card">
            <img src="https://randomuser.me/api/portraits/men/5.jpg">
            <h3>Karthik Raj</h3>
            <p class="designation">Operations Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://randomuser.me/api/portraits/women/6.jpg">
            <h3>Meena Iyer</h3>
            <p class="designation">Customer Relations Officer</p>
        </div>

    </div>
</section>

<section id="contact" class="section">
    <h1 class="section-title">Contact Us</h1>

    <div class="contact-box">
        <h2>Spice Garden Restaurant</h2>

        <p>
            No. 25, Anna Salai,<br>
            Chennai - 600002,<br>
            Tamil Nadu, India
        </p>

        <p><strong>Phone:</strong> +91 98765 43210</p>

        <p><strong>Email:</strong> info@spicegarden.com</p>
    </div>
</section>

<footer>
    Designed & Developed by YOUR NAME
</footer>

</body>
</html>
"""
class myhandler(BaseHTTPRequestHandler):
    def do_GET(self):
        print("request received")
        self.send_response(200)
        self.send_header('content-type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(content.encode())
server_address = ('',8000)
httpd = HTTPServer(server_address,myhandler)
print("my webserver is running...")
httpd.serve_forever()
~~~

## OUTPUT:
![alt text](<Screenshot 2026-12-02 213945.png>)
![alt text](<Screenshot 2026-12-02 214000.png>)
![alt text](<Screenshot 2026-12-02 214014.png>)
![alt text](<Screenshot 2026-12-02 214022.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
