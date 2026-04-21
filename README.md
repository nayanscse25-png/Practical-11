# Practical-11
<html>
<head>
<title>HTML5 APIs</title>
</head>
<body align="center">

<h2>Drag & Drop</h2>
<div id="box1" draggable="true" ondragstart="drag(event)" 
style="width:100px;height:50px;background:red;color:white;">
Drag Me
</div>

<div id="box2" ondrop="drop(event)" ondragover="allowDrop(event)"
style="width:150px;height:80px;border:2px solid black;">
Drop Here
</div>

<h2>Geolocation</h2>
<button onclick="loc()">Get Location</button>
<p id="demo"></p>

<h2>Web Storage</h2>
<button onclick="save()">Save Name</button>
<button onclick="show()">Show Name</button>
<p id="data"></p>

<script>
function allowDrop(e){e.preventDefault();}
function drag(e){e.dataTransfer.setData("text",e.target.id);}
function drop(e){
e.preventDefault();
var x=e.dataTransfer.getData("text");
e.target.appendChild(document.getElementById(x));
}

function loc(){
navigator.geolocation.getCurrentPosition(
p=>document.getElementById("demo").innerHTML=
p.coords.latitude+" , "+p.coords.longitude);
}

function save(){localStorage.setItem("name","Student");}
function show(){
document.getElementById("data").innerHTML=
localStorage.getItem("name");
}
</script>

</body>
</html>
