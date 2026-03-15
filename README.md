<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Afripanier - Livraison de légumes à Kinshasa</title>

<style>

body{
font-family: Arial, sans-serif;
margin:0;
background:#f5f5f5;
}

header{
background:green;
color:white;
padding:20px;
text-align:center;
}

h1{
margin:0;
}

.container{
padding:20px;
}

.products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:20px;
}

.product{
background:white;
padding:15px;
border-radius:10px;
box-shadow:0 3px 10px rgba(0,0,0,0.1);
text-align:center;
}

.product img{
width:100%;
height:150px;
object-fit:cover;
border-radius:10px;
}

button{
background:orange;
border:none;
padding:10px;
border-radius:5px;
cursor:pointer;
color:white;
font-weight:bold;
}

button:hover{
background:darkorange;
}

.cart{
margin-top:30px;
background:white;
padding:20px;
border-radius:10px;
}

input,select{
width:100%;
padding:10px;
margin:5px 0;
border-radius:5px;
border:1px solid #ccc;
}

footer{
margin-top:30px;
background:#222;
color:white;
text-align:center;
padding:15px;
}

</style>
</head>

<body>

<header>
<h1>🥬 Afripanier</h1>
<p>Produits frais livrés à Kinshasa</p>
</header>

<div class="container">

<h2>Nos Produits</h2>

<div class="products">

<div class="product">
<img src="https://images.unsplash.com/photo-1546094096-0df4bcaaa337">
<h3>Tomates</h3>
<p>2000 FC / kg</p>
<button onclick="addToCart('Tomates',2000)">Ajouter</button>
</div>

<div class="product">
<img src="https://images.unsplash.com/photo-1610832958506-aa56368176cf">
<h3>Oignons</h3>
<p>2500 FC / kg</p>
<button onclick="addToCart('Oignons',2500)">Ajouter</button>
</div>

<div class="product">
<img src="https://images.unsplash.com/photo-1576045057995-568f588f82fb">
<h3>Choux</h3>
<p>3000 FC</p>
<button onclick="addToCart('Choux',3000)">Ajouter</button>
</div>

<div class="product">
<img src="https://images.unsplash.com/photo-1582515073490-dc6cbbf9c3e7">
<h3>Banane</h3>
<p>3000 FC</p>
<button onclick="addToCart('Banane',3000)">Ajouter</button>
</div>

<div class="product">
<img src="https://images.unsplash.com/photo-1567306226416-28f0efdc88ce">
<h3>Orange</h3>
<p>5000 FC</p>
<button onclick="addToCart('Orange',5000)">Ajouter</button>
</div>

<div class="product">
<img src="https://images.unsplash.com/photo-1586201375761-83865001e31c">
<h3>Riz</h3>
<p>3500 FC / kg</p>
<button onclick="addToCart('Riz',3500)">Ajouter</button>
</div>

</div>

<div class="cart">

<h2>Commande Client</h2>

<label>Nom complet</label>
<input id="nom">

<label>Téléphone</label>
<input id="phone">

<label>Commune</label>
<select id="commune">
<option value="3000">Gombe - Livraison 3000 FC</option>
<option value="3000">Lingwala - Livraison 3000 FC</option>
<option value="3500">Bandalungwa - Livraison 3500 FC</option>
<option value="4000">Masina - Livraison 4000 FC</option>
<option value="4500">Kimbanseke - Livraison 4500 FC</option>
<option value="4000">Ndjili - Livraison 4000 FC</option>
</select>

<h3>Panier</h3>
<p id="panier">Aucun produit</p>

<h3>Total : <span id="total">0</span> FC</h3>

<button onclick="sendOrder()">Commander via WhatsApp</button>

</div>

</div>

<footer>

<p>Heures de livraison</p>
<p>08h00 - 12h00 | 13h00 - 17h00 | 18h00 - 21h00</p>

<p>Paiement Orange Money : 0892693898</p>

</footer>

<script>

let cart=[]
let total=0

function addToCart(name,price){

cart.push(name)

total+=price

document.getElementById("panier").innerText=cart.join(", ")

document.getElementById("total").innerText=total

}

function sendOrder(){

let nom=document.getElementById("nom").value

let phone=document.getElementById("phone").value

let livraison=parseInt(document.getElementById("commune").value)

let totalFinal=total+livraison

let message="Commande Afripanier %0A"

message+="Nom : "+nom+"%0A"

message+="Téléphone : "+phone+"%0A"

message+="Produits : "+cart.join(", ")+"%0A"

message+="Total : "+totalFinal+" FC"

let url="https://wa.me/243892693898?text="+message

window.open(url)

}

</script>

</body>
</html>
