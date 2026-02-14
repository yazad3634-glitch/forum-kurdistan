<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Forum Kurdistan</title>
<meta name="viewport" content="width=device-width, initial-scale=1">

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #111;
    color: white;
}

header {
    background: linear-gradient(to right, red, white, green);
    padding: 20px;
    text-align: center;
    color: black;
}

.container {
    width: 90%;
    max-width: 800px;
    margin: 30px auto;
}

.card {
    background: #1e1e1e;
    padding: 20px;
    border-radius: 15px;
    margin-bottom: 20px;
}

input, textarea {
    width: 100%;
    padding: 10px;
    margin-top: 10px;
    border-radius: 8px;
    border: none;
}

button {
    margin-top: 10px;
    padding: 10px;
    background: green;
    border: none;
    color: white;
    border-radius: 8px;
    cursor: pointer;
}

button:hover {
    background: darkgreen;
}

.post {
    background: #2a2a2a;
    padding: 15px;
    border-radius: 10px;
    margin-bottom: 10px;
}

.post small {
    color: gray;
}
</style>
</head>

<body>

<header>
    <h1>🌄 Forum Kurdistan</h1>
</header>

<div class="container">

    <div class="card" id="loginCard">
        <h2>Connexion simple</h2>
        <input type="text" id="usernameInput" placeholder="Nom et prénom">
        <button onclick="login()">Se connecter</button>
    </div>

    <div class="card" id="forumSection" style="display:none;">
        <h2 id="welcomeText"></h2>

        <textarea id="messageInput" rows="3" placeholder="Écris ton message..."></textarea>
        <button onclick="addPost()">Publier</button>
    </div>

    <div id="posts"></div>

</div>

<script>

let currentUser = localStorage.getItem("username");

if(currentUser){
    showForum();
}

function login(){
    let username = document.getElementById("usernameInput").value;
    if(username === ""){
        alert("Entre ton nom !");
        return;
    }
    localStorage.setItem("username", username);
    currentUser = username;
    showForum();
}

function showForum(){
    document.getElementById("loginCard").style.display = "none";
    document.getElementById("forumSection").style.display = "block";
    document.getElementById("welcomeText").innerText = "Bienvenue " + currentUser;
    loadPosts();
}

function addPost(){
    let message = document.getElementById("messageInput").value;
    if(message === "") return;

    let posts = JSON.parse(localStorage.getItem("posts")) || [];

    let newPost = {
        user: currentUser,
        text: message,
        date: new Date().toLocaleString()
    };

    posts.unshift(newPost);
    localStorage.setItem("posts", JSON.stringify(posts));

    document.getElementById("messageInput").value = "";
    loadPosts();
}

function loadPosts(){
    let posts = JSON.parse(localStorage.getItem("posts")) || [];
    let postsDiv = document.getElementById("posts");
    postsDiv.innerHTML = "";

    posts.forEach(post => {
        postsDiv.innerHTML += `
            <div class="post">
                <strong>${post.user}</strong><br>
                <small>${post.date}</small>
                <p>${post.text}</p>
            </div>
        `;
    });
}

</script>

</body>
</html>
