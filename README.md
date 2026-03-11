# BurgerBits
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BurguerBits</title>
<link rel="stylesheet" href="style.css"> />

</head>

<body>

<header>
<div class="logo"><span>🍔</span> BurguerBits</div>

<button class="cart-btn">
🛒 Carrinho (<span id="cart-count">0</span>)
</button>
</header>


<section class="hero">
<h1>Bem-vindo ao BurguerBits</h1>
<p>Os melhores mini hamburguers feitos com ingredientes selecionados</p>
</section>


<section class="menu">

<h2>Nosso Cardápio</h2>
<p>Selecione a quantidade desejada e adicione ao carrinho</p>

<div class="cards">


<div class="card">
<img src="https://images.unsplash.com/photo-1550547660-d9450f859349">

<div class="card-body">
<h3>Rodízio</h3>
<p>Rodízio com mini hamburgers à vontade, batata frita e pizza doce</p>

<div class="price">R$ 79.00</div>

<div class="controls">

<div class="qty">
<button onclick="changeQty(this,-1)">-</button>
<span>1</span>
<button onclick="changeQty(this,1)">+</button>
</div>

<button class="add-btn" onclick="addCart(this)">
Adicionar
</button>

</div>
</div>
</div>


<div class="card">
<img src="https://images.unsplash.com/photo-1606755962773-d324e2d53fbe">

<div class="card-body">
<h3>Combo Especial</h3>
<p>Trio de mini burgers gourmet com queijos especiais</p>

<div class="price">R$ 45.90</div>

<div class="controls">

<div class="qty">
<button onclick="changeQty(this,-1)">-</button>
<span>1</span>
<button onclick="changeQty(this,1)">+</button>
</div>

<button class="add-btn" onclick="addCart(this)">
Adicionar
</button>

</div>
</div>
</div>


<div class="card">
<img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd">

<div class="card-body">
<h3>Tower Burger</h3>
<p>Torre de 4 mini burgers empilhados com molhos artesanais</p>

<div class="price">R$ 52.90</div>

<div class="controls">

<div class="qty">
<button onclick="changeQty(this,-1)">-</button>
<span>1</span>
<button onclick="changeQty(this,1)">+</button>
</div>

<button class="add-btn" onclick="addCart(this)">
Adicionar
</button>

</div>
</div>
</div>

<div class="card">
    <img src="https://img.cdndsgni.com/preview/11134005.jpg">
    
    <div class="card-body">
    <h3>Pizza Doce</h3>
    <p>Pizza doce de sensação.</p>
    
    <div class="price">R$ 40,00</div>
    
    <div class="controls">
    
    <div class="qty">
    <button onclick="changeQty(this,-1)">-</button>
    <span>1</span>
    <button onclick="changeQty(this,1)">+</button>
    </div>
    
    <button class="add-btn" onclick="addCart(this)">
    Adicionar
    </button>
    
    </div>
    </div>
    </div>


</div>
</section>


<footer>
<p>© 2026 BurguerBits. Todos os direitos reservados.</p>
<p>Av. Dom Pedro I, 110 - Santo André</p>
</footer>



<script>

let cart = 0;

function changeQty(btn, value){

let span = btn.parentElement.querySelector("span");

let qty = parseInt(span.innerText);

qty += value;

if(qty < 1) qty = 1;

span.innerText = qty;

}

function addCart(btn){

let card = btn.closest(".card");

let qty = parseInt(card.querySelector(".qty span").innerText);

cart += qty;

document.getElementById("cart-count").innerText = cart;

}

</script>

</body>
</html>


CSS


*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, Helvetica, sans-serif;
}

body{
background:#e6ddd7;
}

/* HEADER */

header{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 60px;
background:#fff;
}

.logo{
font-size:22px;
font-weight:bold;
}

.logo span{
color:#ff5a00;
}

.cart-btn{
background:#ff5a00;
color:white;
padding:10px 20px;
border:none;
border-radius:8px;
cursor:pointer;
font-weight:bold;
}

/* HERO */

.hero{
background:linear-gradient(90deg,#ff6a00,#ff0000);
color:white;
text-align:center;
padding:60px 20px;
}

.hero h1{
font-size:38px;
margin-bottom:10px;
}

/* MENU */

.menu{
padding:50px 60px;
}

.menu h2{
font-size:32px;
margin-bottom:10px;
}

.menu p{
color:#666;
margin-bottom:40px;
}

.cards{
display:flex;
gap:30px;
flex-wrap:wrap;
}

/* CARD */

.card{
background:white;
border-radius:12px;
overflow:hidden;
width:320px;
box-shadow:0 4px 15px rgba(0,0,0,0.1);
}

.card img{
width:100%;
height:200px;
object-fit:cover;
}

.card-body{
padding:20px;
}

.card-body h3{
margin-bottom:10px;
}

.card-body p{
font-size:14px;
color:#555;
margin-bottom:15px;
}

.price{
color:green;
font-size:22px;
font-weight:bold;
margin-bottom:15px;
}

/* CONTROLS */

.controls{
display:flex;
align-items:center;
gap:10px;
}

.qty{
display:flex;
border:1px solid #ccc;
border-radius:6px;
overflow:hidden;
}

.qty button{
background:#eee;
border:none;
padding:8px 12px;
cursor:pointer;
}

.qty span{
padding:8px 15px;
}

.add-btn{
background:#ff5a00;
color:white;
border:none;
padding:10px 16px;
border-radius:6px;
cursor:pointer;
}

/* FOOTER */

footer{
background:#0c1b36;
color:white;
text-align:center;
padding:30px;
margin-top:40px;
font-size:14px;
}
