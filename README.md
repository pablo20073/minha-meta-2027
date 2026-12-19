# minha-meta-2027
Meu aplicativo de controle financeiro e metas.

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#080d16">
<title>Minha Meta 2027</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080d16;color:#f4f7fb;font-family:Arial,sans-serif}
main{max-width:950px;margin:auto;padding:25px 18px}
header{display:flex;justify-content:space-between;align-items:center;margin-bottom:35px}
.logo{font-size:21px;font-weight:bold}.logo span{color:#39e58c}
.status{color:#39e58c;font-size:11px}
h1{font-size:29px;margin-bottom:7px}
.muted{color:#8996aa;font-size:13px}
.panel{background:#111a28;border:1px solid #243247;border-radius:17px;padding:22px;margin:17px 0}
.hero{background:linear-gradient(130deg,#142638,#10251f);border-color:#28513f}
.label{font-size:11px;color:#aab6c2;letter-spacing:1px}
.total{font-size:40px;font-weight:bold;margin:18px 0}
.row{display:flex;justify-content:space-between;gap:12px;align-items:center}
.progress{height:10px;background:#27394a;border-radius:20px;overflow:hidden;margin:12px 0}
.fill{height:100%;width:0;background:#39e58c;transition:.3s}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.card{background:#111a28;padding:17px;border:1px solid #243247;border-radius:14px}
.card strong{font-size:20px;display:block;margin-top:10px}
.green{color:#39e58c}
.layout{display:grid;grid-template-columns:1fr 1fr;gap:15px}
input,select{width:100%;padding:14px;background:#080d16;border:1px solid #243247;border-radius:9px;color:white;margin:8px 0 15px;font-size:15px}
label{font-size:12px;color:#aab6c2}
button{border:0;background:#39e58c;color:#07140e;font-weight:bold;border-radius:9px;padding:14px;cursor:pointer}
button.full{width:100%}
.entry{display:flex;justify-content:space-between;align-items:center;padding:14px 0;border-bottom:1px solid #243247;gap:8px}
.entry small{display:block;color:#8996aa;margin-top:5px}
.delete{background:#47232b;color:#ff9ba7;padding:9px}
.chart{height:150px;display:flex;align-items:end;gap:7px;margin-top:15px}
.barbox{height:100%;flex:1;display:flex;flex-direction:column;justify-content:end;align-items:center;gap:7px}
.bar{width:100%;max-width:30px;background:#39e58c;border-radius:5px 5px 0 0;min-height:3px}
.barbox small{font-size:9px;color:#8996aa}
.empty{text-align:center;color:#8996aa;padding:20px;font-size:13px}
footer{text-align:center;color:#566479;font-size:11px;padding:25px}
@media(max-width:650px){.cards{grid-template-columns:1fr 1fr}.layout{grid-template-columns:1fr}.total{font-size:34px}}
</style>
</head>
<body>
<main>
<header>
<div class="logo">MINHA<span>META.</span></div>
<div class="status">● META 2027</div>
</header>

<h1>Meu objetivo</h1>
<p class="muted">Acompanhe sua evolução financeira.</p>

<section class="panel hero">
<div class="row">
<span class="label">META TOTAL</span>
<span>🏍️</span>
</div>
<div class="total">R$ 13.000,00</div>
<div class="row">
<span id="percent">0% concluído</span>
<span id="remaining">Faltam R$ 13.000,00</span>
</div>
<div class="progress"><div class="fill" id="fill"></div></div>
</section>

<div class="cards">
<div class="card"><span class="label">GUARDADO</span><strong class="green" id="saved">R$ 0,00</strong></div>
<div class="card"><span class="label">FALTAM</span><strong id="left">R$ 13.000</strong></div>
<div class="card"><span class="label">DEPÓSITOS</span><strong id="count">0</strong></div>
</div>

<div class="layout">
<section class="panel">
<h3>Adicionar depósito</h3>
<form id="form">
<label>Valor (R$)</label>
<input id="amount" type="number" min="0.01" step="0.01" placeholder="1000" required>
<label>Categoria</label>
<select id="category">
<option>Economia mensal</option>
<option>13º salário</option>
<option>Renda extra</option>
<option>Outro depósito</option>
</select>
<label>Data</label>
<input id="date" type="date" required>
<button class="full">+ Registrar depósito</button>
</form>
</section>

<section class="panel">
<h3>Evolução mensal</h3>
<div class="chart" id="chart"></div>
<p class="muted">Total acumulado em 2027</p>
</section>
</div>

<section class="panel">
<h3>Histórico de depósitos</h3>
<div id="history"><div class="empty">Nenhum depósito registrado.</div></div>
</section>

<footer>MINHA META 2027 · CONTROLE FINANCEIRO</footer>
</main>

<script>
const GOAL=13000;
const KEY="minha-meta-2027";
let deposits=JSON.parse(localStorage.getItem(KEY)||"[]");
const $=id=>document.getElementById(id);
const money=n=>n.toLocaleString("pt-BR",{style:"currency",currency:"BRL"});
$("date").value=new Date().toISOString().slice(0,10);

function render(){
let total=deposits.reduce((s,d)=>s+d.value,0);
let left=Math.max(0,GOAL-total);
let pct=Math.min(100,total/GOAL*100);
$("saved").textContent=money(total);
$("left").textContent=money(left);
$("remaining").textContent="Faltam "+money(left);
$("percent").textContent=pct.toFixed(1)+"% concluído";
$("fill").style.width=pct+"%";
$("count").textContent=deposits.length;

let history=$("history");
history.innerHTML="";
if(!deposits.length){
history.innerHTML='<div class="empty">Nenhum depósito registrado.</div>';
}
[...deposits].reverse().forEach(d=>{
let item=document.createElement("div");
item.className="entry";
let info=document.createElement("div");
let name=document.createElement("strong");
name.textContent=d.category;
let date=document.createElement("small");
date.textContent=new Date(d.date+"T12:00:00").toLocaleDateString("pt-BR");
info.append(name,date);
let right=document.createElement("div");
right.className="row";
let amount=document.createElement("span");
amount.className="green";
amount.textContent="+"+money(d.value);
let btn=document.createElement("button");
btn.className="delete";
btn.textContent="Excluir";
btn.onclick=()=>{
if(confirm("Excluir depósito?")){
deposits=deposits.filter(x=>x.id!==d.id);
save();
}
};
right.append(amount,btn);
item.append(info,right);
history.append(item);
});

let months=["Jan","Fev","Mar","Abr","Mai","Jun","Jul","Ago","Set","Out","Nov","Dez"];
let running=0;
let values=months.map((m,i)=>{
running+=deposits.filter(d=>Number(d.date.slice(5,7))===i+1).reduce((s,d)=>s+d.value,0);
return running;
});
let max=Math.max(GOAL,...values,1);
$("chart").innerHTML="";
values.forEach((v,i)=>{
let box=document.createElement("div");
box.className="barbox";
let bar=document.createElement("div");
bar.className="bar";
bar.style.height=Math.max(3,v/max*100)+"%";
bar.title=money(v);
let label=document.createElement("small");
label.textContent=months[i];
box.append(bar,label);
$("chart").append(box);
});
}

function save(){
localStorage.setItem(KEY,JSON.stringify(deposits));
render();
}

$("form").addEventListener("submit",e=>{
e.preventDefault();
let value=Number($("amount").value);
let date=$("date").value;
if(value<=0||!date)return;
deposits.push({
id:Date.now(),
value,
date,
category:$("category").value
});
$("amount").value="";
save();
});

render();
</script>
</body>
</html>
