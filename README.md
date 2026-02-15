# GeneratorProXyy
Um gerador de sensibilidades nível proxy
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gerador de Sensi Nível Melhorado</title>

<style>
body{
    margin:0;
    font-family: Arial, sans-serif;
    background: linear-gradient(#1a0f00,#3b1f00);
    text-align:center;
    color:white;
}

.container{
    padding:40px 20px;
}

.topo{
    max-width:500px;
    margin:auto;
}

h1{
    font-size:32px;
    color:orange;
    text-shadow:0 0 15px orange;
    margin-bottom:5px;
}

h1 span{
    color:red;
    text-shadow:0 0 15px red;
}

.aviso{
    font-size:12px;
    color:#ccc;
    margin-bottom:20px;
}

.aviso strong{
    color:yellow;
    text-decoration:underline;
}

.sub{
    margin-top:10px;
    font-size:14px;
}

button{
    width:80%;
    max-width:300px;
    padding:15px;
    margin:15px auto;
    display:block;
    border:none;
    border-radius:15px;
    font-size:18px;
    cursor:pointer;
}

.baixo{
    background:linear-gradient(orange,#ff6600);
}

.frees{
    background:linear-gradient(#ff9900,#ff8800);
}

.alta{
    background:#ff66cc;
    box-shadow:0 0 25px #ff66cc;
}

input{
    width:80%;
    max-width:300px;
    padding:12px;
    margin:10px auto;
    display:block;
    border-radius:10px;
    border:none;
    text-align:center;
}

#resultado{
    margin-top:25px;
    font-size:18px;
    text-align:left;
    max-width:300px;
    margin-left:auto;
    margin-right:auto;
}

.footer{
    margin-top:50px;
    background:linear-gradient(gold,orange);
    padding:20px;
    color:black;
    font-weight:bold;
}
</style>
</head>

<body>

<div class="container">

<div class="topo">
<h1>GERADOR DE SENSI <br><span>NÍVEL MELHORADO</span></h1>

<div class="aviso">
Se não colocar o celular a IA vai fazer apenas baseado no modo que pediu, mas tem chance de falhar. Então, <strong>COLOQUE O MODELO CELULAR</strong>
</div>
</div>

<div class="sub">
V. KkplanivekK .V<br>!<br>√
</div>

<input type="text" id="nick" placeholder="Digite seu nick">
<input type="text" id="celular" placeholder="Modelo do seu celular (opcional)">

<button class="baixo" onclick="gerar('baixo')">nível baixo</button>
<button class="frees" onclick="gerar('medio')">sensi freestyle</button>
<button class="alta" onclick="gerar('alto')">Sensi alta comum</button>

<div id="resultado"></div>

</div>

<div class="footer">
Generator nível ProXy<br>
Creator: KKknoplaqkKK
</div>

<script>

function numero(max,min){
    return Math.floor(Math.random()*(max-min+1))+min;
}

function gerar(tipo){

    var nick = document.getElementById("nick").value;
    var celular = document.getElementById("celular").value;

    if(nick==""){
        alert("Digite seu Nick!");
        return;
    }

    var geral,pv,m2,m4,awm,olho,dpi;

    if(tipo=="baixo"){
        geral = numero(140,100);
        pv = numero(130,90);
    }
    else if(tipo=="medio"){
        geral = numero(180,150);
        pv = numero(170,140);
    }
    else{
        geral = numero(198,170);
        pv = numero(198,160);
    }

    m2 = numero(198,120);
    m4 = numero(198,100);
    awm = numero(198,80);
    olho = numero(198,120);
    dpi = numero(600,400);

    document.getElementById("resultado").innerHTML = 
    "🔥 Nick: "+nick+"<br>"+
    "📱 Celular: "+(celular==""?"Não informado":celular)+"<br><br>"+
    "GERAL: "+geral+"<br>"+
    "PONTO VERMELHO: "+pv+"<br>"+
    "MIRA 2X: "+m2+"<br>"+
    "MIRA 4X: "+m4+"<br>"+
    "AWM: "+awm+"<br>"+
    "OLHADINHA: "+olho+"<br>"+
    "DPI: "+dpi;

}

</script>

</body>
</html>
