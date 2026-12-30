# Project-

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Online Library Management System</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
}

body {
    background: #f1f5f9;
    color: #243247;
}

header {
    background: #17365d;
    color: white;
    padding: 20px;
    text-align: center;
}

nav {
    background: #244d78;
    padding: 12px;
    text-align: center;
}

nav button {
    background: white;
    color: #17365d;
    border: none;
    padding: 10px 18px;
    margin: 5px;
    border-radius: 5px;
    cursor: pointer;
}

nav button:hover {
    background: #dceaff;
}

.page {
    display: none;
    max-width: 1000px;
    margin: 30px auto;
    padding: 25px;
}

.active {
    display: block;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 10px;
    margin-bottom: 20px;
    box-shadow: 0 2px 8px #0001;
}

h2 {
    color: #17365d;
    margin-bottom: 20px;
}

input, select {
    width: 100%;
    padding: 12px;
    margin: 10px 0;
    border: 1px solid #ccc;
    border-radius: 5px;
}

.action {
    background: #17365d;
    color: white;
    border: none;
    padding: 11px 20px;
    border-radius: 5px;
    cursor: pointer;
    margin-top: 8px;
}

.action:hover {
    background: #2864a0;
}

.stats {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
    gap: 15px;
}

.stat {
    background: #e4efff;
    padding: 20px;
    border-radius: 8px;
    text-align: center;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 15px;
}

th, td {
    border: 1px solid #ddd;
    padding: 12px;
    text-align: left;
}

th {
    background: #17365d;
    color: white;
}

@media(max-width: 600px) {
    table { font-size: 12px; }
    th, td { padding: 7px; }
}
</style>
</head>

<body>

<header>
    <h1>Online Library Management System</h1>
    <p>Read • Request • Learn</p>
</header>

<nav>
    <button onclick="showPage('login')">Login</button>
    <button onclick="showPage('student')">Student</button>
    <button onclick="showPage('librarian')">Librarian</button>
    <button onclick="showPage('admin')">Admin</button>
</nav>

<!-- LOGIN PAGE -->
<section id="login" class="page active">
<div class="card">
    <h2>Login to Your Account</h2>
    <input type="email" placeholder="Enter Email">
    <input type="password" placeholder="Enter Password">
    <select>
        <option>Select User Role</option>
        <option>Student</option>
        <option>Librarian</option>
        <option>Admin</option>
    </select>
    <button class="action" onclick="alert('Demo login page')">Login</button>
    <p style="margin-top:15px">New Student? Register Here</p>
</div>
</section>

<!-- STUDENT DASHBOARD -->
<section id="student" class="page">
<h2>Student Dashboard</h2>

<div class="stats">
    <div class="stat">
        <h3>120</h3>
        <p>Available Books</p>
    </div>
    <div class="stat">
        <h3>3</h3>
        <p>My Requests</p>
    </div>
</div>

<div class="card">
    <h2>Search Books</h2>
    <input type="text" placeholder="Search by title or author">
    <button class="action">Search</button>

    <table>
        <tr>
            <th>Book Title</th>
            <th>Author</th>
            <th>Status</th>
            <th>Action</th>
        </tr>
        <tr>
            <td>Introduction to Programming</td>
            <td>John Smith</td>
            <td>Available</td>
            <td><button class="action">Request</button></td>
        </tr>
        <tr>
            <td>Database Systems</td>
            <td>Thomas Connolly</td>
            <td>Available</td>
            <td><button class="action">Request</button></td>
        </tr>
    </table>
</div>
</section>

<!-- LIBRARIAN DASHBOARD -->
<section id="librarian" class="page">
<h2>Librarian Dashboard</h2>

<div class="card">
    <h2>Manage Books</h2>
    <input type="text" placeholder="Book Title">
    <input type="text" placeholder="Author Name">
    <input type="text" placeholder="Book Category">
    <button class="action">Add Book</button>
    <button class="action">Update Book</button>
    <button class="action">Delete Book</button>
</div>

<div class="card">
    <h2>Book Requests</h2>
    <table>
        <tr>
            <th>Student</th>
            <th>Book</th>
            <th>Action</th>
        </tr>
        <tr>
            <td>Ali Ahmed</td>
            <td>Database Systems</td>
            <td>
                <button class="action">Approve</button>
                <button class="action">Reject</button>
            </td>
        </tr>
    </table>
</div>
</section>

<!-- ADMIN DASHBOARD -->
<section id="admin" class="page">
<h2>Admin Dashboard</h2>

<div class="stats">
    <div class="stat">
        <h3>150</h3>
        <p>Students</p>
    </div>
    <div class="stat">
        <h3>5</h3>
        <p>Librarians</p>
    </div>
    <div class="stat">
        <h3>250</h3>
        <p>Books</p>
    </div>
</div>

<div class="card">
    <h2>Manage Accounts</h2>
    <input type="text" placeholder="User Name">
    <input type="email" placeholder="User Email">
    <select>
        <option>Select Account Type</option>
        <option>Student</option>
        <option>Librarian</option>
    </select>
    <button class="action">Add Account</button>
    <button class="action">Update Account</button>
    <button class="action">Delete Account</button>
</div>
</section>

<script>
function showPage(pageId) {
    document.querySelectorAll('.page').forEach(page => {
        page.classList.remove('active');
    });

    document.getElementById(pageId).classList.add('active');
}
</script>

</body>
</html>
