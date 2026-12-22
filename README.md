<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Gaurav Kumar - Introduction</title>
</head>
<body>

    <h1>Welcome to My Introduction Page</h1>

    <h2>My Name: Gaurav Kumar</h2>

    <img src="gaurav-photo.jpg"
         alt="My Photo" width="250">

    <h2>About Me</h2>
    <p>
        Hello! My name is Gaurav Kumar.
        I am a first-year B.Tech student
        in Computer Science and Engineering (CSE).
        I am interested in learning programming
        and web development.
    </p>

    <h2>My Education</h2>
    <ul>
        <li>B.Tech - Computer Science Engineering</li>
        <li>Currently studying in First Year</li>
    </ul>

    <h2>My Hobbies</h2>
    <ul>
        <li>Playing Cricket</li>
        <li>Learning Computer Skills</li>
        <li>Learning Programming</li>
    </ul>

    <h2>My Favourite Sport</h2>
    <p>Cricket</p>

    <h2>My Profile</h2>
    <a href="https://github.com/gauravkumar2-crypto">Visit GitHub</a>
    <br>
    <a href="https://www.linkedin.com/in/gaurav-kumar-359867457/">Visit LinkedIn</a>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
    <title>Student Registration Form</title>
</head>
<body>

<h1>Student Registration Form</h1>

<form>
    Name:
    <input type="text" value="Gaurav Kumar"><br><br>

    Email:
    <input type="email" placeholder="gaurav.kumar2@rungta.org"><br><br>

    Phone:
    <input type="tel" value="6202574486"><br><br>

    Date of Birth:
    <input type="date" value="2005-01-01"><br><br>

    Gender:<br>
    <input type="radio" name="gender"> Male
    <input type="radio" name="gender"> Female
    <input type="radio" name="gender"> Other
    <br><br>

    Course:
    <select>
        <option>B.Tech CSE</option>
        <option>BCA</option>
        <option>B.Sc</option>
    </select>
    <br><br>

    <button type="submit">Submit</button>
</form>

<h2>Student Details</h2>

<table border="1">
<tr>
    <th>Name</th>
    <th>Roll Number</th>
    <th>Course</th>
</tr>
<tr>
    <td>Rahul</td>
    <td>101</td>
    <td>B.Tech</td>
</tr>
<tr>
    <td>Amit</td>
    <td>102</td>
    <td>BCA</td>
</tr>
<tr>
    <td>Rohit</td>
    <td>103</td>
    <td>B.Sc</td>
</tr>
</table>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
    <title>My College Webpage</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>My College</h1>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#courses">Courses</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section id="home">
    <h2>Welcome to My College</h2>
    <p>Welcome to our college website.</p>
</section>

<section id="about">
    <h2>About Our College</h2>
    <p>Our college provides quality education.</p>
</section>

<section id="courses">
    <h2>Our Courses</h2>

    <div class="course">
        <h3>B.Tech CSE</h3>
        <p>Computer Science Engineering</p>
    </div>

    <div class="course">
        <h3>BCA</h3>
        <p>Bachelor of Computer Applications</p>
    </div>

    <div class="course">
        <h3>B.Sc</h3>
        <p>Bachelor of Science</p>
    </div>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p>Contact our college office.</p>
</section>

<footer>
    Created by Gaurav Kumar
</footer>

</body>
</html>

<!DOCTYPE html>
<html>
<head>
    <title>Gaurav Calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <h1>Simple Calculator</h1>
    <h3>Created by Gaurav Kumar</h3>

    <div class="calculator">

        <input type="number" id="num1"
        placeholder="Enter First Number">

        <input type="number" id="num2"
        placeholder="Enter Second Number">

        <br><br>

        <button onclick="calculate('+')">Add (+)</button>

        <button onclick="calculate('-')">Subtract (-)</button>

        <button onclick="calculate('*')">Multiply (*)</button>

        <button onclick="calculate('/')">Divide (/)</button>

        <h2 id="result">Result: 0</h2>

    </div>

    <script src="script.js"></script>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gaurav Kumar | Portfolio</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
    <h1>Gaurav Kumar</h1>
    <p>Student | B.Tech CSE</p>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About Me</a>
        <a href="#education">Education</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section id="home">
    <h2>Welcome to My Portfolio</h2>

    <img src="gaurav-photo.jpg"
         alt="Gaurav Kumar" width="200">

    <h2>Hello, I am Gaurav Kumar</h2>
    <p>Welcome to my personal portfolio website.</p>

    <button onclick="showMessage()">
        Click Me
    </button>

    <p id="message"></p>
</section>

<section id="about">
    <h2>About Me</h2>

    <p>
        My name is Gaurav Kumar.
        I am a first-year B.Tech student
        in Computer Science and Engineering.
        I love learning new computer skills
        and programming.
    </p>

    <p>My Favourite Sport: Cricket</p>
</section>

<section id="education">
    <h2>My Education</h2>

    <ul>
        <li>B.Tech - Computer Science Engineering</li>
        <li>Currently studying in First Year</li>
    </ul>
</section>

<section id="skills">
    <h2>My Skills</h2>

    <ul>
        <li>HTML</li>
        <li>CSS</li>
        <li>Python</li>
        <li>Basic Computer Knowledge</li>
    </ul>
</section>

<section id="projects">
    <h2>My Projects</h2>

    <div class="project">
        <h3>1. Introduction Page</h3>
        <p>My first HTML project.</p>
    </div>

    <div class="project">
        <h3>2. Student Registration Form</h3>
        <p>Created using HTML.</p>
    </div>

    <div class="project">
        <h3>3. College Website</h3>
        <p>Created using HTML and CSS.</p>
    </div>

    <div class="project">
        <h3>4. Simple Calculator</h3>
        <p>Created using JavaScript.</p>
    </div>
</section>

<section id="contact">
    <h2>Contact Me</h2>
    <p>Name: Gaurav Kumar</p>
    <p>Email: Add your email here</p>
</section>

<footer>
    <p>© 2026 Gaurav Kumar | My Portfolio</p>
</footer>

<script src="script.js"></script>

</body>
</html>

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #eef2f7;
    color: #222;
}

header {
    background-color: #142b4a;
    color: white;
    text-align: center;
    padding: 25px;
}

nav {
    margin-top: 20px;
}

nav a {
    color: white;
    text-decoration: none;
    padding: 10px;
    display: inline-block;
}

nav a:hover {
    background-color: orange;
    color: black;
    border-radius: 5px;
}

section {
    background-color: white;
    margin: 25px;
    padding: 25px;
    border-radius: 12px;
    border: 1px solid #ddd;
}

#home {
    text-align: center;
}

#home img {
    border-radius: 50%;
    border: 4px solid #142b4a;
    object-fit: cover;
}

h2 {
    color: #142b4a;
}

.project {
    background-color: #e5edfa;
    padding: 15px;
    margin: 12px 0;
    border-left: 5px solid #142b4a;
    border-radius: 5px;
}

button {
    background-color: #142b4a;
    color: white;
    padding: 12px 25px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background-color: orange;
    color: black;
}

footer {
    background-color: #142b4a;
    color: white;
    text-align: center;
    padding: 15px;
}

function showMessage() {

    document.getElementById("message").innerHTML =
    "Thank You for Visiting My Portfolio!";

}
