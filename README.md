<!DOCTYPE html>
<html>
<head>
    <title>Royal Enfield Tribute Page</title>
    <style>
        body {
            background-color: lightgrey;
            font-family: sans-serif;
            margin: 0;
        }
        
        /* Centering the image above the title */
        .header-img {
            display: block;
            margin: 20px auto 0 auto; /* Centers the image */
            border: 4px solid black;
            border-radius: 8px;
            width: 400px; /* Adjust size as needed */
        }

        h1 {
            text-align: center;
            background-color: black;
            color: gold;
            padding: 15px;
            margin-top: 10px; /* Space between image and text */
        }

        h2 {
            background-color: darkred;
            color: white;
            padding: 5px;
        }

        p {
            font-size: 16px;
            color: black;
            padding: 0 10px;
        }

        .navbar {
            background-color: black;
            padding: 12px;
            text-align: center;
        }

        .navbar a {
            color: gold;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }

        .box {
            border: 2px solid black;
            padding: 10px;
            width: 350px;
            background-color: white;
            margin-left: 10px;
        }

        .content-img {
            border: 3px solid darkred;
            margin: 10px;
        }
    </style>
</head>

<body>

    <div class="navbar">
        <a href="#">Home</a>
        <a href="#">About</a>
        <a href="#">Models</a>
        <a href="#">Contact</a>
    </div>

    <img src="https://images.unsplash.com/photo-1622185135505-2d795003994a?q=80&w=600" alt="Royal Enfield Bike" class="header-img">
    
    <h1>Royal Enfield</h1>
    <hr>

    <h2>About</h2>
    <p>
        Royal Enfield is one of the oldest motorcycle brands in the world.
        It was founded in 1901 and is based in Chennai, India.
        It is famous for its classic, powerful and stylish bikes.
    </p>

    <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b3/Royal_Enfield_Classic_350_Stealth_Black.jpg/320px-Royal_Enfield_Classic_350_Stealth_Black.jpg" width="300" class="content-img">

    <h2>Popular Models</h2>
    <div class="box">
        <ul>
            <li>Classic 350</li>
            <li>Bullet 350</li>
            <li>Meteor 350</li>
            <li>Himalayan</li>
            <li>Hunter 350</li>
        </ul>
    </div>

    <h2>Tag Line</h2>
    <p style="color:darkred; font-style:italic; font-weight:bold;">
        "Leave Home" - Royal Enfield
    </p>

</body>
</html>
