<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Lii ❤️</title>

<style>
body{
    font-family: Arial, sans-serif;
    background:#ffebf3;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    text-align:center;
    margin:0;
}

.container{
    background:white;
    padding:40px;
    border-radius:20px;
    box-shadow:0 0 20px rgba(0,0,0,.2);
    max-width:500px;
}

h1{
    color:#ff4d88;
}

button{
    padding:12px 25px;
    margin:10px;
    border:none;
    border-radius:10px;
    cursor:pointer;
    font-size:18px;
    transition:0.2s;
}

.yes{
    background:#ff4d88;
    color:white;
}

.yes:hover{
    transform:scale(1.05);
}

.no{
    background:#d9d9d9;
}

#result{
    margin-top:25px;
    font-size:20px;
    color:#ff4d88;
    font-weight:bold;
}
</style>
</head>

<body>

<div class="container">

<h1>Amor ❤️<br>Do you love me? 🥹</h1>

<button class="yes" onclick="yesAnswer()">YES ❤️</button>
<button class="no" id="noBtn">NO 😢</button>

<p id="result"></p>

</div>

<script>
function yesAnswer(){
    document.getElementById("result").innerHTML =
    "❤️ Thank you for choosing me. You're the love of my life, Lii. I love you so much. I can't wait to see you soon. 🤍🥹";
}

const noBtn = document.getElementById("noBtn");

noBtn.addEventListener("mouseover", function(){
    noBtn.style.position = "absolute";
    noBtn.style.left = Math.random()*80 + "%";
    noBtn.style.top = Math.random()*80 + "%";
});

noBtn.addEventListener("click", function(){
    alert("Oops! 😂 You can't choose NO!");
});
</script>

</body>
</html>
