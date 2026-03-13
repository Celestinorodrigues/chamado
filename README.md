<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Demo Sistema de Chamados</title>

<style>

body{
font-family:Arial;
background:#eef2f7;
display:flex;
justify-content:center;
align-items:center;
height:100vh;
margin:0;
}

.box{
background:white;
padding:30px;
width:380px;
border-radius:10px;
box-shadow:0 10px 30px rgba(0,0,0,0.1);
}

input, textarea{
width:100%;
padding:10px;
margin-top:10px;
border-radius:6px;
border:1px solid #ccc;
}

button{
width:100%;
padding:12px;
margin-top:15px;
background:#2563eb;
color:white;
border:none;
border-radius:6px;
font-size:16px;
}

.ticket{
background:#f4f6fb;
padding:8px;
border-radius:6px;
margin-bottom:10px;
text-align:center;
font-weight:bold;
}

</style>

</head>

<body>

<div class="box">

<div class="ticket" id="ticket"></div>

<input id="nome" placeholder="Nome">

<input id="empresa" placeholder="Empresa">

<textarea id="problema" placeholder="Descreva o problema"></textarea>

<button onclick="abrir()">Abrir Chamado</button>

<p id="msg"></p>

</div>

<script>

let numero="CH"+Math.floor(Math.random()*90000)

document.getElementById("ticket").innerText="Chamado "+numero

function abrir(){

let chamados=JSON.parse(localStorage.getItem("chamados")||"[]")

let chamado={

ticket:numero,
nome:document.getElementById("nome").value,
empresa:document.getElementById("empresa").value,
problema:document.getElementById("problema").value,
data:new Date().toLocaleString()

}

chamados.push(chamado)

localStorage.setItem("chamados",JSON.stringify(chamados))

document.getElementById("msg").innerHTML="✅ Chamado enviado!"

}

</script>

</body>
</html>
