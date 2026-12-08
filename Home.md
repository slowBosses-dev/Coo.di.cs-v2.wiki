Welcome to the Coo.di.cs-v2 wiki!
<!DOCTYPE html>
<html lang="pt-AO">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#111111">
<title>Coo.di.cs – Telemóveis no Huambo</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.css">
<style>
*{box-sizing:border-box;margin:0;padding:0;font-family:Arial,Helvetica,sans-serif}
body{background:#f0f0f5;color:#111;padding-bottom:84px;font-size:16px;line-height:1.45}
body.pn{background:linear-gradient(165deg,#FFF1CC 0%,#F2F2F2 45%,#D6EAE3 100%) fixed}
.top{background:#111;color:#fff;padding:14px 16px;padding-top:calc(14px + env(safe-area-inset-top,0px));display:flex;justify-content:space-between;align-items:center;position:sticky;top:0;z-index:1000}
.top b{color:#FFC700;font-size:22px}.top span{background:#FFC700;color:#000;padding:5px 10px;border-radius:20px;font-size:12px;font-weight:bold}
.w{max-width:640px;margin:0 auto;padding:16px}
section{display:none}section.on{display:block}
h1{font-size:30px;line-height:1.1;margin-bottom:10px}h2{font-size:20px;margin-bottom:8px}h3{font-size:17px;margin-bottom:6px}
p{font-size:14px;color:#555;line-height:1.5}.mu{color:#666}
.card{background:#fff;border-radius:18px;padding:16px;margin-bottom:12px;box-shadow:0 4px 16px rgba(0,0,0,.08);display:grid;gap:8px}
form.card{gap:12px}
label,legend{font-weight:bold;font-size:13px;display:block}
input,select,textarea{width:100%;margin-top:6px;padding:13px;border:1.5px solid #ddd;border-radius:10px;font-size:15px;background:#fff;color:#111}
textarea{min-height:80px;resize:vertical}fieldset{border:0}
.chk{display:flex;flex-wrap:wrap;gap:8px;margin-top:8px}.chk label{font-weight:normal;display:flex;align-items:center;gap:8px;border:1.5px solid #ddd;border-radius:999px;padding:8px 13px;background:#fff}
.chk input,.opt input{width:18px;height:18px;margin:0;accent-color:#111}
.btn{background:#FFC700;color:#000;border:0;width:100%;padding:15px;border-radius:12px;font-weight:bold;font-size:16px;cursor:pointer;text-align:center;text-decoration:none;display:block}
.btn2{background:#111;color:#fff;border:0;width:100%;padding:13px;border-radius:12px;font-weight:bold;font-size:15px;cursor:pointer;text-align:center;text-decoration:none;display:block}
.btn.g{background:#fff;border:1.5px solid #ddd}
:is(button,input,select,textarea,a):focus-visible{outline:3px solid #FFC700;outline-offset:2px}
.tag{background:#FFC700;color:#000;padding:3px 8px;border-radius:6px;font-size:11px;font-weight:bold;justify-self:start}
.badge{background:#e8f5e9;color:#1a7a2e;padding:4px 8px;border-radius:20px;font-size:11px;font-weight:bold}.badge.y{background:#fff3cd;color:#7a5a00}
.bid{border:2px solid #eee;border-radius:14px;padding:14px;margin-bottom:12px;background:#fff;display:grid;gap:6px}.bid.win{border-color:#FFC700;background:#FFFDF0}
.bid .l{display:flex;justify-content:space-between;gap:8px;align-items:center}.pr{font-size:24px;font-weight:bold}
.live{background:#111;color:#fff;padding:12px;border-radius:10px;font-size:13px}.live i{color:#2ecc71;font-style:normal}
.steps{list-style:none;display:grid;gap:12px;margin:10px 0 22px;counter-reset:s}.steps li{counter-increment:s;display:grid;grid-template-columns:36px 1fr;gap:12px}
.steps li::before{content:counter(s);width:36px;height:36px;border-radius:50%;background:#FFC700;font-weight:bold;display:grid;place-items:center}
.price{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:10px 0}.price .card{text-align:center;margin:0}.price b{font-size:26px}
.msg{min-height:18px;font-size:14px;color:#555}.msg.err{color:#B3261E}
.pr2{font-size:22px;font-weight:bold}.main{width:100%;aspect-ratio:4/3;object-fit:cover;border-radius:8px;background:#ddd}
.th{display:flex;gap:6px;overflow-x:auto}.th img{width:56px;height:56px;object-fit:cover;border-radius:6px;cursor:pointer}
.row{display:grid;grid-template-columns:1fr 1fr;gap:8px}.cta{display:grid;gap:10px;margin:16px 0 22px}
.hi{background:#111;color:#fff;border-radius:16px;padding:20px 18px;margin-bottom:12px;position:relative;overflow:hidden}.hi::after{content:"";position:absolute;right:-30px;top:-30px;width:120px;height:120px;border-radius:50%;background:#FFC700;opacity:.9}
.hi h2{color:#FFC700;margin:0 0 4px;position:relative;z-index:1}.hi p{color:#ddd;position:relative;z-index:1}
.st{border-radius:12px;padding:14px;margin-bottom:12px;display:grid;gap:8px;background:#fff;border-left:6px solid #2E9E6B}.st.av{border-left-color:#FFC700}.st.ex{border-left-color:#B3261E}
.sub{display:grid;grid-template-columns:1fr 1fr;gap:6px;margin-bottom:12px}.sub button,.fl button{padding:10px;border:2px solid #ddd;background:#fff;border-radius:10px;font-weight:bold;cursor:pointer}
.sub button[aria-pressed=true],.fl button[aria-pressed=true]{border-color:#FFC700;background:#FFF8D6}
.fl{display:flex;gap:6px;margin-bottom:10px;flex-wrap:wrap}.fl button{padding:8px 12px;font-size:13px}
.glass{display:flex;gap:10px;margin-top:8px}
.glass button{flex:1;padding:14px 6px;border-radius:16px;border:1px solid rgba(255,255,255,.6);background:rgba(255,255,255,.55);backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);box-shadow:0 8px 20px rgba(0,0,0,.1);font-weight:bold;cursor:pointer;font-size:13px}
.glass button[aria-pressed=true]{background:rgba(255,199,0,.85);border-color:#FFC700;box-shadow:0 8px 20px rgba(255,199,0,.35)}
.glass small{display:block;font-weight:normal;color:#444;margin-top:4px}
.progress{display:flex;justify-content:space-between;margin:14px 0;position:relative}
.progress:before{content:"";position:absolute;top:14px;left:10px;right:10px;height:4px;background:#ddd}
.progress>div{position:relative;text-align:center;flex:1;font-size:11px}
.dot{width:30px;height:30px;border-radius:50%;background:#ddd;margin:0 auto 4px;display:flex;align-items:center;justify-content:center;font-weight:bold}.dot.on{background:#FFC700}
.mf{position:fixed;right:16px;bottom:calc(84px + env(safe-area-inset-bottom,0px));width:62px;height:62px;border-radius:50%;background:#111;border:3px solid #FFC700;color:#fff;font-size:26px;z-index:1002;box-shadow:0 10px 25px rgba(0,0,0,.35);cursor:pointer}
.mf span{position:absolute;top:-6px;right:-2px;background:#FFC700;color:#000;font-size:10px;font-weight:bold;padding:2px 6px;border-radius:10px}
#mapModal{display:none;position:fixed;inset:0;background:#0a1a0f;z-index:2000;color:#fff;flex-direction:column;padding-top:env(safe-area-inset-top,0px)}
#mapModal.open{display:flex}
.mh{padding:14px 16px;display:flex;justify-content:space-between;align-items:center;background:rgba(0,0,0,.6)}
.mh b{color:#7CFC00;letter-spacing:1px}.mh button{background:#fff;border:0;padding:8px 12px;border-radius:20px;font-weight:bold;cursor:pointer}
.ms{margin:12px 16px;background:rgba(255,255,255,.95);border-radius:12px;padding:4px;display:flex}
.ms input{border:0;outline:0;flex:1;padding:12px;color:#111;margin:0;background:transparent}
.ms button{background:#7CFC00;border:0;padding:10px 16px;border-radius:10px;font-weight:bold;cursor:pointer}
#mapa{flex:1;margin:0 12px 12px;border-radius:16px;border:2px solid #2a4a35;min-height:200px}
#mapa .leaflet-tile-pane{filter:invert(1) hue-rotate(120deg) saturate(.7) brightness(.8) contrast(1.15)}
.pin{width:44px;height:44px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:21px;border:3px solid #fff;box-shadow:0 5px 15px rgba(0,0,0,.5)}
.mc{background:#fff;color:#111;margin:0 12px calc(12px + env(safe-area-inset-bottom,0px));border-radius:14px;padding:14px;display:grid;gap:8px}
.nav{position:fixed;bottom:0;left:0;right:0;background:#fff;display:flex;border-top:1px solid #ddd;padding:8px 4px calc(8px + env(safe-area-inset-bottom,0px));z-index:1001}
.nav button{flex:1;border:0;background:none;font-size:11px;color:#888;cursor:pointer;padding:2px}.nav button[aria-pressed=true]{color:#000;font-weight:bold}.nav span{display:block;font-size:20px}
footer{margin-top:26px;padding-top:14px;border-top:1px solid #ddd;font-size:14px;color:#666}[hidden]{display:none!important}
</style>
</head>
<body>
<div class="top"><b>Coo.di.cs</b><span>HUAMBO</span></div>
<div class="w">

<!-- INÍCIO -->
<section id="home" class="on">
<h1>Repare ou compre telemóveis no Huambo.</h1>
<p style="font-size:17px">As oficinas fazem leilão pelo seu pedido: compara preços, prazos e garantias e escolhe a melhor.</p>
<div class="cta"><button class="btn" data-go="cliente">Pedir orçamento de reparação</button><button class="btn2" data-go="catalogo">Ver telemóveis à venda</button></div>
<h2>Como funciona</h2>
<ol class="steps">
<li><div><b>Descreva o problema</b><br><span class="mu">Modelo, defeito e bairro. Pedir é grátis.</span></div></li>
<li><div><b>Receba orçamentos das oficinas</b><br><span class="mu">Preço, prazo e garantia lado a lado.</span></div></li>
<li><div><b>Escolha e fale com a oficina</b><br><span class="mu">Só a escolhida vê o seu contacto.</span></div></li>
</ol>
<h2>Tem oficina ou vende telemóveis?</h2>
<p>Responda a pedidos de clientes, apareça no mapa e publique telemóveis com até 6 fotos.</p>
<div class="price"><div class="card"><b>740 Kz</b><p>a cada 76 dias online</p></div><div class="card"><b>72,40 Kz</b><p>comissão fixa por serviço fechado</p></div></div>
<p><b>O primeiro mês é grátis.</b> Só paga depois. Sem percentagem: a comissão é sempre o mesmo valor.</p>
<div class="cta"><button class="btn" data-go="oficina">Registar o meu negócio</button></div>
</section>

<!-- PEDIR -->
<section id="cliente">
<h1>Qual é a lei de hoje? 🥷🏾🫴🏾</h1>
<p style="margin-bottom:10px;font-size:15px">Conte o que aconteceu. As oficinas do Huambo mandam preço e você escolhe o melhor.</p>
<form id="fc" class="card" novalidate>
<div><label for="c-nome">O seu nome</label><input id="c-nome" autocomplete="name"></div>
<div><label for="c-tel">O seu WhatsApp</label><input id="c-tel" type="tel" inputmode="tel" placeholder="9XX XXX XXX" autocomplete="tel"></div>
<div><label for="c-modelo">Marca e modelo</label><input id="c-modelo" placeholder="Ex.: Samsung A14, itel A60"></div>
<div><label for="c-serv">De que precisa?</label><select id="c-serv"><option value="">Não sei / outro</option></select></div>
<div><label for="c-prob">O que aconteceu?</label><textarea id="c-prob" placeholder="Ex.: caiu e o ecrã ficou preto, mas ainda vibra"></textarea></div>
<div><label for="c-bairro">Bairro ou zona</label><select id="c-bairro"><option value="">Escolha…</option></select></div>
<div><label>Como quer entregar?</label>
<div class="glass" id="entrega"><button type="button" data-v="eu_levo" aria-pressed="true">🚶 Eu levo<small>Leva à oficina</small></button><button type="button" data-v="recolha" aria-pressed="false">🏠 Recolha<small>A oficina vai buscar</small></button><button type="button" data-v="assistida" aria-pressed="false">🛒 Assistida<small>A oficina compra a peça</small></button></div>
<p id="entregaInfo" style="margin-top:8px;background:#FFF8D6;padding:10px;border-radius:10px">✓ Eu levo: leve o telemóvel à oficina escolhida.</p></div>
<button class="btn" type="submit">Pedir orçamento</button>
<p style="text-align:center;font-size:12px">Grátis pedir. O seu contacto só é dado à oficina que escolher.</p>
<div class="msg" id="mc" role="status" aria-live="polite"></div>
</form>
<div class="card" id="agora" hidden><b>🔥 Agora no Huambo</b><p id="agora-t"></p></div>
<h2>Os meus pedidos</h2>
<div id="meus-pedidos"></div>
</section>

<!-- ORÇAMENTOS DE UM PEDIDO -->
<section id="pedido">
<button class="btn g" id="pd-voltar" style="margin-bottom:12px">← Os meus pedidos</button>
<div id="pd"></div>
<button class="btn2" id="pd-atualizar" style="margin-top:6px">Atualizar</button>
</section>

<!-- COMPRAR -->
<section id="catalogo">
<h1>Telemóveis à venda</h1>
<label for="k-bairro">Zona</label><select id="k-bairro"><option value="">Todas</option></select>
<div class="msg" id="mk" role="status" aria-live="polite" style="margin-top:10px"></div>
<div id="vitrine"></div>
</section>

<!-- NEGÓCIOS: entrar / registar -->
<section id="oficina">
<h1>Área dos negócios</h1>
<form id="fo" class="card" novalidate>
<div><label for="o-email">Email</label><input id="o-email" type="email" autocomplete="email"></div>
<div><label for="o-pass">Palavra-passe (mínimo 6 caracteres)</label><input id="o-pass" type="password" autocomplete="current-password"></div>
<div id="reg" hidden style="display:grid;gap:12px">
<div><label for="o-nome">Nome do negócio</label><input id="o-nome"></div>
<div><label for="o-resp">Nome do responsável</label><input id="o-resp"></div>
<div><label for="o-bairro">Bairro ou zona</label><select id="o-bairro"><option value="">Escolha…</option></select></div>
<fieldset><legend>Que serviços faz?</legend><div class="chk" id="o-servs"></div></fieldset>
<div><label for="o-tel">WhatsApp do negócio</label><input id="o-tel" type="tel" inputmode="tel"></div>
<button class="btn2" id="o-gps" type="button">📍 Marcar a minha localização no mapa</button>
<p>Primeiro mês grátis. Depois, 740 Kz a cada 76 dias e comissão de 72,40 Kz por serviço fechado.</p>
</div>
<button class="btn" id="o-entrar" type="submit">Entrar</button>
<button class="btn g" id="o-alt" type="button">Ainda não tenho conta: registar o negócio</button>
<div class="msg" id="mo" role="status" aria-live="polite"></div>
</form>
</section>

<!-- NEGÓCIOS: painel -->
<section id="painel">
<div class="hi"><h2 id="p-titulo"></h2><p>Responda a pedidos de clientes e gira os seus telemóveis à venda.</p></div>
<div class="st" id="p-st"></div>
<div id="p-mapa"></div>
<div class="sub"><button id="s-ped" aria-pressed="true">Pedidos</button><button id="s-tel" aria-pressed="false">Os meus telemóveis</button></div>
<div id="sp-ped">
<label class="opt" style="display:flex;gap:10px;align-items:center;margin-bottom:10px"><input type="checkbox" id="p-filtro" checked> Só pedidos da minha zona e serviços</label>
<div class="msg" id="mp" role="status" aria-live="polite"></div>
<div id="lista"></div>
</div>
<div id="sp-tel" hidden>
<form id="ft" class="card" novalidate>
<h3>Publicar telemóvel</h3>
<div><label for="t-titulo">Marca e modelo</label><input id="t-titulo" placeholder="Ex.: Samsung A14 128 GB"></div>
<div><label for="t-cond">Estado</label><select id="t-cond"><option value="usado">Usado</option><option value="novo">Novo</option></select></div>
<div><label for="t-preco">Preço (Kz)</label><input id="t-preco" type="number" min="0" inputmode="numeric"></div>
<div><label for="t-desc">Descrição</label><textarea id="t-desc" placeholder="Memória, bateria, defeitos, acessórios…"></textarea></div>
<div><label for="t-bairro">Zona</label><select id="t-bairro"><option value="">Escolha…</option></select></div>
<div><label for="t-loc">Localização (rua, referência)</label><input id="t-loc" placeholder="Ex.: junto ao mercado, loja 5"></div>
<div><label for="t-fotos">Fotos (até 6)</label><input id="t-fotos" type="file" accept="image/*" multiple></div>
<button class="btn" type="submit">Publicar</button>
<div class="msg" id="mt" role="status" aria-live="polite"></div>
</form>
<div id="meus"></div>
</div>
<button class="btn g" id="p-sair" style="margin-top:16px">Sair</button>
</section>

<footer>Coo.di.cs · Huambo, Angola · <a href="https://wa.me/244949387154" style="color:inherit">Fale connosco no WhatsApp</a></footer>
</div>

<button class="mf" id="mf" aria-label="Abrir o mapa de bisnos">🗺️<span>BISNO</span></button>
<div id="mapModal" role="dialog" aria-label="Mapa de bisnos">
<div class="mh"><b>🗺️ MAPA BISNO · HUAMBO</b><button id="mclose">✕ Fechar</button></div>
<div class="ms"><input id="mq" placeholder="Pesquisa um bisno... Ex: Paulo Tech" autocomplete="off"><button id="mperto" aria-label="Perto de mim">📍</button></div>
<div id="mapa"></div>
<div class="mc" id="mcard"></div>
</div>
<nav class="nav">
<button id="n-home" aria-pressed="true"><span>🏠</span>Início</button>
<button id="n-cliente" aria-pressed="false"><span>🔧</span>Pedir</button>
<button id="n-catalogo" aria-pressed="false"><span>📱</span>Comprar</button>
<button id="n-mapa" aria-pressed="false"><span>🗺️</span>Mapa</button>
<button id="n-oficina" aria-pressed="false"><span>👤</span>Negócios</button>
</nav>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.112.3"></script>
<script src="https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
var SUPABASE_URL = "https://oiwbfrahfqzfndhzwcsz.supabase.co";
var SUPABASE_KEY = "sb_publishable_VRknGmnSYBiXOrp0GsvHow_luheJKRk";

var db = supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
var $ = function(i){ return document.getElementById(i); };
var ST = { aberto:"À espera de orçamentos", escolhido:"Oficina escolhida", fechado:"Concluído", cancelado:"Cancelado" };
var modoReg=false, oficina=null, servicos=[], bairros=[], pedidos=[], meusOrc={}, atual=null, auto=null, reg={lat:null,lng:null};
var mapa=null, marcas=[], pontos=[], entrega="eu_levo";
var ENT={eu_levo:["Eu levo","leve o telemóvel à oficina escolhida."],recolha:["Recolha","a oficina vai buscar o telemóvel a si. Combine com ela no orçamento."],assistida:["Assistida","a oficina compra a peça por si. Combine os valores no orçamento."]};
document.querySelectorAll("#entrega button").forEach(function(b){ b.onclick=function(){ entrega=b.dataset.v;
  document.querySelectorAll("#entrega button").forEach(function(x){ x.setAttribute("aria-pressed",String(x===b)); }); $("entregaInfo").textContent="✓ "+ENT[entrega][0]+": "+ENT[entrega][1]; }; });

function el(t,c,x){ var e=document.createElement(t); if(c) e.className=c; if(x!=null) e.textContent=x; return e; }
function opt(v,t){ var o=el("option",null,t); o.value=v; return o; }
function msg(i,t,err){ var e=$(i); e.textContent=t; e.className="msg"+(err?" err":""); }
function tel(v){ var d=String(v).replace(/\D/g,""); return d.length===9 ? "244"+d : d; }
function kz(n){ return Number(n).toLocaleString("pt-PT")+" Kz"; }
function nomeDe(l,id){ var r=l.filter(function(x){ return String(x.id)===String(id); })[0]; return r ? r.name : ""; }
function foto(p){ return db.storage.from("phones").getPublicUrl(p).data.publicUrl; }
function wa(num,txt){ var a=el("a"); a.target="_blank"; a.rel="noopener"; a.href="https://wa.me/"+num+"?text="+encodeURIComponent(txt); return a; }
function gps(ok,err){ if(!navigator.geolocation){ err(); return; } navigator.geolocation.getCurrentPosition(function(p){ ok(p.coords.latitude,p.coords.longitude); },err,{enableHighAccuracy:true,timeout:15000}); }
function meus(){ try{ return JSON.parse(localStorage.getItem("cdcs")||"[]"); }catch(e){ return []; } }
function guardar(l){ try{ localStorage.setItem("cdcs",JSON.stringify(l.slice(0,20))); }catch(e){} }

/* navegação */
var VISTAS = { home:"n-home", cliente:"n-cliente", pedido:"n-cliente", catalogo:"n-catalogo", oficina:"n-oficina", painel:"n-oficina" };
function vista(v){
  clearInterval(auto);
  Object.keys(VISTAS).forEach(function(x){ $(x).className = (x===v ? "on" : ""); });
  ["n-home","n-cliente","n-catalogo","n-mapa","n-oficina"].forEach(function(n){ $(n).setAttribute("aria-pressed",String(n===VISTAS[v])); });
  document.body.classList.toggle("pn", v==="painel"); window.scrollTo(0,0);
  if(v==="catalogo") carregarVitrine(); if(v==="cliente") listarMeus();
}
$("n-home").onclick=function(){ vista("home"); }; $("n-cliente").onclick=function(){ vista("cliente"); };
$("n-catalogo").onclick=function(){ vista("catalogo"); }; $("n-mapa").onclick=function(){ abrirMapa(); };
$("n-oficina").onclick=function(){ vista(oficina?"painel":"oficina"); };
document.querySelectorAll("[data-go]").forEach(function(b){ b.onclick=function(){ var g=b.dataset.go; vista(g==="oficina"&&oficina?"painel":g); }; });

async function carregarListas(){
  var b=await db.from("neighborhoods").select("*").order("name"), s=await db.from("services").select("*").order("name");
  bairros=b.data||[]; servicos=s.data||[];
  bairros.forEach(function(x){ ["c-bairro","o-bairro","t-bairro","k-bairro"].forEach(function(i){ $(i).appendChild(opt(x.id,x.name)); }); });
  servicos.forEach(function(x){ $("c-serv").appendChild(opt(x.id,x.name)); var l=el("label"), i=el("input"); i.type="checkbox"; i.value=x.id; l.append(i,document.createTextNode(x.name)); $("o-servs").appendChild(l); });
}

/* ---------- CLIENTE: pedir e acompanhar ---------- */
$("fc").addEventListener("submit", async function(e){
  e.preventDefault();
  var bid=$("c-bairro").value, sid=$("c-serv").value, tok=crypto.randomUUID();
  var v={ token:tok, client_name:$("c-nome").value.trim(), client_whatsapp:tel($("c-tel").value), device:$("c-modelo").value.trim(), problem:$("c-prob").value.trim(),
          neighborhood_id:bid?Number(bid):null, neighborhood:nomeDe(bairros,bid), service_id:sid?Number(sid):null, delivery:entrega };
  if(!v.client_name||v.client_whatsapp.length<9||!v.device||!v.problem||!bid){ msg("mc","Preencha todos os campos, incluindo o bairro e o WhatsApp.",true); return; }
  msg("mc","A enviar…");
  var r=await db.from("requests").insert(v);
  if(r.error){ msg("mc","Não foi possível enviar. Tente outra vez.",true); return; }
  var l=meus(); l.unshift({t:tok,d:v.device}); guardar(l); $("fc").reset(); msg("mc",""); abrirPedido(tok);
});
async function listarMeus(){
  var box=$("meus-pedidos"); box.textContent=""; var l=meus();
  if(!l.length){ box.appendChild(el("p","mu","Ainda não fez pedidos neste telemóvel.")); return; }
  var rs=await Promise.all(l.map(function(x){ return db.rpc("ver_pedido",{tok:x.t}); }));
  l.forEach(function(x,i){
    var d=rs[i].data; if(!d) return;
    var c=el("div","card"), n=(d.quotes||[]).length;
    c.append(el("b",null,d.device), el("span","tag",ST[d.status]+(d.status==="aberto"?" · "+n+" orçamento"+(n===1?"":"s"):"")));
    var b=el("button","btn2","Ver orçamentos"); b.onclick=function(){ abrirPedido(x.t); }; c.appendChild(b); box.appendChild(c);
  });
}
function abrirPedido(tok){ vista("pedido"); atual=tok; desenharPedido(); auto=setInterval(desenharPedido,20000); }
$("pd-voltar").onclick=function(){ vista("cliente"); }; $("pd-atualizar").onclick=function(){ desenharPedido(); };
async function desenharPedido(){
  var r=await db.rpc("ver_pedido",{tok:atual}), d=r.data, box=$("pd"); box.textContent="";
  if(!d){ box.appendChild(el("p",null,"Pedido não encontrado.")); return; }
  var h=el("div","card"), qs=d.quotes||[];
  h.append(el("span","tag",ST[d.status]), el("h2",null,d.device), el("p",null,d.problem+" · "+d.neighborhood));
  var esc=qs.filter(function(q){ return q.status==="escolhido"||q.status==="fechado"; })[0];
  var passos=[["Pedido",true],["Orçamentos",qs.length>0],["Escolhida",!!esc],["A reparar",!!(esc&&(esc.started||esc.status==="fechado"))],["Concluído",d.status==="fechado"]];
  if(d.status!=="cancelado"){ var pg=el("div","progress"); passos.forEach(function(x,i){ var w=el("div"); w.append(el("div","dot"+(x[1]?" on":""),x[1]?"✓":String(i+1)),document.createTextNode(x[0])); pg.appendChild(w); }); h.appendChild(pg); }
  if(d.status==="aberto") h.appendChild(el("div","live", qs.length ? qs.length+" oficina"+(qs.length===1?"":"s")+" já responderam. Escolha a melhor." : "As oficinas da sua zona foram avisadas. Volte daqui a pouco."));
  box.appendChild(h);
  var min=Math.min.apply(null,qs.map(function(q){ return q.price_kz; })), rap=Math.min.apply(null,qs.map(function(q){ return q.days; }));
  qs.forEach(function(q){
    var on=q.status==="escolhido"||q.status==="fechado";
    if(d.status!=="aberto" && !on) return;
    var c=el("div","bid"+(on?" win":"")), l=el("div","l"); l.appendChild(el("b",null,q.workshop));
    if(qs.length>1 && q.price_kz===min) l.appendChild(el("span","badge","MAIS BARATO")); else if(qs.length>1 && q.days===rap) l.appendChild(el("span","badge y","MAIS RÁPIDO"));
    c.append(l, el("small","mu",q.neighborhood+" · "+q.done+" serviço"+(q.done==1?"":"s")+" fechado"+(q.done==1?"":"s")), el("div","pr",kz(q.price_kz)),
      el("small","mu",q.days+" dia"+(q.days==1?"":"s")+" · "+(q.warranty_months?"Garantia "+q.warranty_months+" "+(q.warranty_months==1?"mês":"meses"):"Sem garantia")));
    if(q.message) c.appendChild(el("p",null,"“"+q.message+"”"));
    if(d.status==="aberto"){
      var b=el("button",on?"btn":"btn2","Escolher "+q.workshop);
      b.onclick=async function(){
        if(!b.dataset.ok){ b.dataset.ok="1"; b.textContent="Toque outra vez para confirmar"; return; }
        var e=await db.rpc("escolher_orcamento",{tok:atual,qid:q.id}); if(e.error){ b.textContent="Não foi possível. Atualize."; return; } desenharPedido();
      }; c.appendChild(b);
    } else if(q.whatsapp){
      var a=wa(q.whatsapp,"Olá! Escolhi o vosso orçamento na Coo.di.cs para: "+d.device+" ("+kz(q.price_kz)+")."); a.className="btn"; a.textContent="Falar com "+q.workshop+" no WhatsApp"; c.appendChild(a);
    }
    box.appendChild(c);
  });
}

/* ---------- CATÁLOGO ---------- */
$("k-bairro").onchange=carregarVitrine;
async function carregarVitrine(){
  var q=db.from("phones").select("*").eq("active",true).order("created_at",{ascending:false}).limit(60), b=$("k-bairro").value;
  if(b) q=q.eq("neighborhood_id",Number(b));
  var r=await q, box=$("vitrine"); box.textContent="";
  if(r.error){ msg("mk","Não foi possível carregar os telemóveis.",true); return; }
  msg("mk", r.data.length ? "" : "Ainda não há telemóveis publicados nesta zona.");
  r.data.forEach(function(p){ box.appendChild(cartaoTel(p,false)); });
}
function cartaoTel(p,meu){
  var c=el("div","card"), fs=p.photos||[];
  if(fs.length){ var m=el("img","main"); m.src=foto(fs[0]); m.alt=p.title; m.loading="lazy"; c.appendChild(m);
    if(fs.length>1){ var th=el("div","th"); fs.forEach(function(f){ var t=el("img"); t.src=foto(f); t.alt=""; t.onclick=function(){ m.src=t.src; }; th.appendChild(t); }); c.appendChild(th); } }
  c.append(el("b",null,p.title), el("div","pr2",kz(p.price_kz)), el("span","tag",p.condition==="novo"?"Novo":"Usado"));
  if(p.description) c.appendChild(el("p",null,p.description));
  c.appendChild(el("small","mu",[p.neighborhood,p.location].filter(Boolean).join(" · ")));
  if(!meu){ var a=wa(p.whatsapp,"Olá! Vi o "+p.title+" ("+kz(p.price_kz)+") na Coo.di.cs. Ainda está disponível?"); a.className="btn"; a.textContent="Falar com o vendedor no WhatsApp"; c.appendChild(a); }
  else {
    var v=el("button","btn g",p.active?"Marcar como vendido":"Voltar a publicar"); v.onclick=async function(){ await db.from("phones").update({active:!p.active}).eq("id",p.id); carregarMeus(); };
    var d=el("button","btn g","Apagar"); d.onclick=async function(){ if(!d.dataset.ok){ d.dataset.ok="1"; d.textContent="Toque outra vez para apagar"; return; }
      if(fs.length) await db.storage.from("phones").remove(fs); await db.from("phones").delete().eq("id",p.id); carregarMeus(); };
    c.append(el("small","mu",!p.active?"Vendido (oculto)":(expirado()?"Oculto: assinatura terminada":"Visível no catálogo")), v, d);
  }
  return c;
}

/* ---------- MAPA (bisnos) ---------- */
$("mf").onclick=function(){ abrirMapa(); }; $("mclose").onclick=function(){ $("mapModal").classList.remove("open"); };
async function abrirMapa(){
  $("mapModal").classList.add("open");
  if(typeof L==="undefined"){ $("mcard").textContent="Não foi possível carregar o mapa. Verifique a ligação."; return; }
  if(!mapa){ mapa=L.map("mapa").setView([-12.776,15.739],13);
    L.tileLayer("https://tile.openstreetmap.org/{z}/{x}/{y}.png",{maxZoom:19,attribution:"© OpenStreetMap"}).addTo(mapa); }
  setTimeout(function(){ mapa.invalidateSize(); },150);
  var r=await db.from("public_workshops").select("*"); pontos=r.data||[]; desenharMapa();
}
function infoPadrao(){ var c=$("mcard"); c.textContent=""; c.append(el("b",null,"👆 Toque num pin no mapa"), el("p",null,pontos.length ? pontos.length+" bisno"+(pontos.length===1?"":"s")+" online. Ou pesquise por nome." : "Ainda não há bisnos no mapa.")); }
function desenharMapa(){
  marcas.forEach(function(m){ m.remove(); }); marcas=[];
  var q=$("mq").value.toLowerCase().trim(), achados=[];
  pontos.forEach(function(p){
    if(q && p.name.toLowerCase().indexOf(q)<0) return;
    var venda=(p.services||"").indexOf("Venda de telemóveis")>-1;
    var m=L.marker([p.lat,p.lng],{icon:L.divIcon({className:"",html:'<div class="pin" style="background:'+(venda?"#7CFC00":"#FFC700")+'">'+(venda?"📱":"🔧")+"</div>",iconSize:[44,44],iconAnchor:[22,22]})}).addTo(mapa);
    m.on("click",function(){ escolherPin(p); }); marcas.push(m); achados.push(p);
  });
  if(!q){ infoPadrao(); return; }
  if(!achados.length){ var c=$("mcard"); c.textContent=""; c.append(el("b",null,"Nenhum bisno com esse nome"), el("p",null,"Tente outro nome.")); return; }
  if(achados.length===1) escolherPin(achados[0]); else infoPadrao();
  mapa.fitBounds(L.latLngBounds(achados.map(function(p){ return [p.lat,p.lng]; })).pad(.3),{maxZoom:16});
}
function escolherPin(p){
  var c=$("mcard"); c.textContent=""; c.append(el("b",null,p.name), el("p",null,[p.neighborhood,p.services].filter(Boolean).join(" · ")));
  var a=wa(p.whatsapp,"Olá! Vi o vosso bisno no mapa da Coo.di.cs."); a.className="btn"; a.textContent="Falar no WhatsApp"; c.appendChild(a);
  var b=el("button","btn2","Pedir orçamento"); b.onclick=function(){ $("mapModal").classList.remove("open"); vista("cliente"); }; c.appendChild(b);
}
$("mq").oninput=function(){ if(mapa) desenharMapa(); };
$("mperto").onclick=function(){ if(mapa) mapa.locate({setView:true,maxZoom:15}); };
async function contarBisnos(){ var n=await db.from("public_workshops").select("id",{count:"exact",head:true}); if(n.count){ $("agora").hidden=false; $("agora-t").textContent=n.count+" bisno"+(n.count===1?"":"s")+" online no mapa."; } }

/* ---------- NEGÓCIOS: entrar / registar ---------- */
$("o-gps").onclick=function(){ $("o-gps").textContent="A obter localização…";
  gps(function(a,b){ reg.lat=a; reg.lng=b; $("o-gps").textContent="📍 Localização guardada ✓"; }, function(){ $("o-gps").textContent="📍 Não foi possível. Toque para tentar outra vez"; }); };
$("o-alt").onclick=function(){
  modoReg=!modoReg; $("reg").hidden=!modoReg; $("o-entrar").textContent=modoReg?"Registar negócio":"Entrar";
  $("o-alt").textContent=modoReg?"Já tenho conta: entrar":"Ainda não tenho conta: registar o negócio"; msg("mo","");
};
$("fo").addEventListener("submit", async function(e){
  e.preventDefault();
  var email=$("o-email").value.trim(), pass=$("o-pass").value;
  if(!email||pass.length<6){ msg("mo","Indique o email e uma palavra-passe de pelo menos 6 caracteres.",true); return; }
  msg("mo","Um momento…");
  if(modoReg){
    var ids=Array.prototype.map.call($("o-servs").querySelectorAll("input:checked"),function(c){ return Number(c.value); }), bid=$("o-bairro").value;
    var pf={ name:$("o-nome").value.trim(), owner_name:$("o-resp").value.trim(), neighborhood_id:bid?Number(bid):null, neighborhood:nomeDe(bairros,bid),
             whatsapp:tel($("o-tel").value), services:ids.map(function(i){ return nomeDe(servicos,i); }).join(", "), lat:reg.lat, lng:reg.lng };
    if(!pf.name||!bid||pf.whatsapp.length<9||!ids.length){ msg("mo","Indique o nome, o bairro, o WhatsApp e pelo menos um serviço.",true); return; }
    var s=await db.auth.signUp({email:email,password:pass});
    if(s.error){ msg("mo","Não foi possível registar: "+s.error.message,true); return; }
    if(!s.data.session){ msg("mo","Registo feito. Confirme o seu email e depois entre."); return; }
    pf.id=s.data.user.id; var p=await db.from("workshops").insert(pf);
    if(p.error){ msg("mo","Conta criada, mas o perfil falhou. Tente entrar.",true); return; }
    await db.from("workshop_services").insert(ids.map(function(i){ return {workshop_id:pf.id,service_id:i}; }));
  } else {
    var l=await db.auth.signInWithPassword({email:email,password:pass});
    if(l.error){ msg("mo","Email ou palavra-passe incorretos.",true); return; }
  }
  abrirPainel();
});

/* ---------- PAINEL ---------- */
function sub(v){ $("sp-ped").hidden=v!=="ped"; $("sp-tel").hidden=v!=="tel"; $("s-ped").setAttribute("aria-pressed",String(v==="ped")); $("s-tel").setAttribute("aria-pressed",String(v==="tel")); if(v==="tel") carregarMeus(); }
$("s-ped").onclick=function(){ sub("ped"); }; $("s-tel").onclick=function(){ sub("tel"); };
function expirado(){ return new Date(oficina.active_until)<=new Date(); }
async function abrirPainel(){
  var u=await db.auth.getUser();
  if(!u.data||!u.data.user){ vista("oficina"); return; }
  var w=await db.from("workshops").select("*").eq("id",u.data.user.id).maybeSingle();
  if(!w.data){ vista("oficina"); msg("mo","Esta conta ainda não tem negócio. Use o registo.",true); return; }
  oficina=w.data; oficina.email=u.data.user.email;
  var ws=await db.from("workshop_services").select("service_id").eq("workshop_id",oficina.id);
  oficina.serviceIds=(ws.data||[]).map(function(x){ return x.service_id; });
  $("p-titulo").textContent="Bem-vindo, "+oficina.name; estadoAssinatura(); cartaoMapa(); vista("painel"); sub("ped"); await carregarPedidos();
}
function estadoAssinatura(){
  var d=Math.ceil((new Date(oficina.active_until)-Date.now())/864e5), pago=!!oficina.last_paid_at, ok=d>0, box=$("p-st"); box.textContent="";
  box.className="st "+(!ok?"ex":(d<=7?"av":""));
  box.appendChild(el("b",null, !ok ? "A sua assinatura terminou. O negócio está offline." : (pago ? "Assinatura ativa: faltam "+d+" dias." : "Primeiro mês grátis: faltam "+d+" dias.")));
  if(ok&&!pago) box.appendChild(el("span","mu","Depois do período grátis, a assinatura custa 740 Kz e mantém-no online por 76 dias."));
  if(!ok||d<=7){
    box.appendChild(el("span","mu", ok ? "Renove agora para não ficar offline. Cada pagamento de 740 Kz dá mais 76 dias." : "Pague 740 Kz para voltar a ficar online durante 76 dias."));
    var a=wa("244949387154","Olá! Quero pagar a assinatura (740 Kz) da Coo.di.cs. Negócio: "+oficina.name+". Email: "+oficina.email); a.className="btn"; a.textContent=ok?"Renovar assinatura (740 Kz)":"Reativar (740 Kz)"; box.appendChild(a);
  }
}
function cartaoMapa(){
  var b=$("p-mapa"); b.textContent=""; if(oficina.lat) return;
  var c=el("div","st av"), x=el("button","btn2","📍 Marcar a minha localização no mapa");
  c.append(el("b",null,"O seu negócio ainda não está no mapa."), x);
  x.onclick=function(){ x.textContent="A obter localização…"; gps(async function(a,o){
    var r=await db.from("workshops").update({lat:a,lng:o}).eq("id",oficina.id); if(r.error){ x.textContent="Não foi possível guardar."; return; } oficina.lat=a; cartaoMapa();
  }, function(){ x.textContent="Não foi possível. Toque para tentar outra vez"; }); };
  b.appendChild(c);
}
async function carregarPedidos(){
  var r=await db.from("requests").select("id,device,problem,neighborhood_id,neighborhood,service_id,status,created_at,delivery").order("created_at",{ascending:false}).limit(100), q=await db.from("quotes").select("*").eq("workshop_id",oficina.id);
  if(r.error){ msg("mp","Não foi possível carregar os pedidos.",true); return; }
  pedidos=r.data; meusOrc={}; (q.data||[]).forEach(function(x){ meusOrc[x.request_id]=x; }); desenhar();
}
$("p-filtro").onchange=function(){ if(oficina) desenhar(); };
function desenhar(){
  var box=$("lista"); box.textContent="";
  if(expirado()){ msg("mp","Renove a assinatura para voltar a ver os pedidos.",true); return; }
  var so=$("p-filtro").checked;
  var l=pedidos.filter(function(q){
    if(meusOrc[q.id]) return true; if(q.status!=="aberto") return false; if(!so) return true;
    return q.neighborhood_id===oficina.neighborhood_id && (!q.service_id || oficina.serviceIds.indexOf(q.service_id)>-1);
  });
  msg("mp", l.length ? "" : (so ? "Sem pedidos novos para a sua zona e serviços. Desmarque o filtro para ver todos." : "Ainda não há pedidos."));
  l.forEach(function(q){ box.appendChild(cartao(q)); });
}
function cartao(q){
  var o=meusOrc[q.id], c=el("div","card");
  c.append(el("b",null,q.device), el("p",null,q.problem), el("small","mu",(q.neighborhood||"")+(q.service_id?" · "+nomeDe(servicos,q.service_id):"")+" · "+new Date(q.created_at).toLocaleDateString("pt-PT")));
  if(q.delivery&&q.delivery!=="eu_levo") c.appendChild(el("span","tag",q.delivery==="recolha"?"🏠 Cliente pede recolha em casa":"🛒 Cliente pede compra assistida"));
  if(!o){ c.appendChild(formOrc(q)); return c; }
  c.appendChild(el("span","tag",{enviado:"Orçamento enviado",escolhido:"Cliente escolheu a sua oficina!",fechado:"Serviço fechado"+(o.commission_kz?" · comissão "+String(o.commission_kz).replace(".",",")+" Kz":""),perdido:"Não foi escolhido"}[o.status]));
  c.appendChild(el("small","mu","O seu orçamento: "+kz(o.price_kz)+" · "+o.days+" dia(s)"));
  if(o.status==="escolhido"){
    var ct=el("div"), b=el("button","btn2","Ver contacto do cliente");
    b.onclick=async function(){ var r=await db.rpc("contacto_cliente",{rid:q.id}), k=(r.data||[])[0]; if(!k){ msg("mp","Contacto indisponível.",true); return; }
      var a=wa(k.client_whatsapp,"Olá "+k.client_name+"! Sou da "+oficina.name+" (Coo.di.cs). Escolheu o nosso orçamento para: "+q.device+". Quando pode passar cá?"); a.className="btn"; a.textContent="Falar com "+k.client_name+" no WhatsApp"; ct.replaceChildren(a); };
    ct.appendChild(b); c.appendChild(ct);
    if(!o.started){ var sb=el("button","btn g","🔧 Marcar: reparação iniciada"); sb.onclick=async function(){ var e=await db.from("quotes").update({started:true}).eq("id",o.id); if(e.error){ msg("mp","Não foi possível guardar.",true); return; } carregarPedidos(); }; c.appendChild(sb); }
    else c.appendChild(el("small","mu","🔧 Reparação em curso"));
    var pr=el("input"); pr.type="number"; pr.min="0"; pr.inputMode="numeric"; pr.placeholder="Valor final (Kz)"; pr.value=o.price_kz;
    var f=el("button","btn","Serviço fechado"), d=el("button","btn g","Cliente desistiu"), row=el("div","row"); row.append(f,d); c.append(el("label",null,"Valor final (Kz)"),pr,row);
    f.onclick=async function(){ var e=await db.from("quotes").update({status:"fechado",final_price_kz:Number(pr.value)}).eq("id",o.id); if(e.error){ msg("mp","Não foi possível guardar.",true); return; } carregarPedidos(); };
    d.onclick=async function(){ var e=await db.from("quotes").update({status:"perdido"}).eq("id",o.id); if(e.error){ msg("mp","Não foi possível guardar.",true); return; } carregarPedidos(); };
  }
  return c;
}
function formOrc(q){
  var f=el("div"), r1=el("div","row"), p=el("input"), d=el("input"), g=el("select"), m=el("input"), b=el("button","btn","Enviar orçamento"), x=el("div");
  f.style.display="grid"; f.style.gap="8px";
  p.type="number"; p.min="1"; p.inputMode="numeric"; p.placeholder="Preço (Kz)"; d.type="number"; d.min="1"; d.max="60"; d.inputMode="numeric"; d.placeholder="Prazo (dias)";
  [["0","Sem garantia"],["1","Garantia 1 mês"],["3","Garantia 3 meses"],["6","Garantia 6 meses"]].forEach(function(o){ g.appendChild(opt(o[0],o[1])); });
  m.placeholder="Mensagem ao cliente (opcional)"; m.maxLength=300; r1.append(p,d); f.append(r1,g,m,b,x); x.className="msg";
  b.onclick=async function(){
    if(!(Number(p.value)>0)||!(Number(d.value)>=1)){ x.className="msg err"; x.textContent="Indique o preço e o prazo."; return; }
    var e=await db.from("quotes").insert({request_id:q.id,workshop_id:oficina.id,price_kz:Number(p.value),days:Number(d.value),warranty_months:Number(g.value),message:m.value.trim()||null});
    if(e.error){ x.className="msg err"; x.textContent="Não foi possível enviar (o pedido pode já ter sido fechado)."; return; } carregarPedidos();
  };
  return f;
}

/* ---------- PAINEL: telemóveis à venda ---------- */
function reduzir(f){ return new Promise(function(ok,ko){ var im=new Image(); im.onload=function(){ var s=Math.min(1,1000/Math.max(im.width,im.height)), cv=el("canvas");
  cv.width=Math.round(im.width*s); cv.height=Math.round(im.height*s); cv.getContext("2d").drawImage(im,0,0,cv.width,cv.height); cv.toBlob(function(b){ b?ok(b):ko(); },"image/jpeg",.8); }; im.onerror=ko; im.src=URL.createObjectURL(f); }); }
async function carregarMeus(){ var r=await db.from("phones").select("*").eq("seller_id",oficina.id).order("created_at",{ascending:false}), box=$("meus"); box.textContent=""; (r.data||[]).forEach(function(p){ box.appendChild(cartaoTel(p,true)); }); }
$("ft").addEventListener("submit", async function(e){
  e.preventDefault();
  var fs=Array.prototype.slice.call($("t-fotos").files), bid=$("t-bairro").value, preco=$("t-preco").value;
  var v={ seller_id:oficina.id, title:$("t-titulo").value.trim(), condition:$("t-cond").value, price_kz:Number(preco), description:$("t-desc").value.trim(),
          neighborhood_id:bid?Number(bid):null, neighborhood:nomeDe(bairros,bid), location:$("t-loc").value.trim(), whatsapp:oficina.whatsapp };
  if(!v.title||preco===""||!bid){ msg("mt","Indique o modelo, o preço e a zona.",true); return; }
  if(fs.length>6){ msg("mt","Escolha no máximo 6 fotos.",true); return; }
  if(!fs.length){ msg("mt","Adicione pelo menos 1 foto.",true); return; }
  msg("mt","A enviar fotos…"); v.photos=[];
  try{ for(var i=0;i<fs.length;i++){ var b=await reduzir(fs[i]), path=oficina.id+"/"+Date.now()+"-"+i+".jpg";
    var up=await db.storage.from("phones").upload(path,b,{contentType:"image/jpeg"}); if(up.error) throw up.error; v.photos.push(path); } }
  catch(err){ msg("mt","Não foi possível enviar as fotos. Tente outra vez.",true); return; }
  var r=await db.from("phones").insert(v);
  if(r.error){ msg("mt","Não foi possível publicar.",true); return; }
  $("ft").reset(); msg("mt","Telemóvel publicado."); carregarMeus();
});
$("p-sair").onclick=async function(){ await db.auth.signOut(); oficina=null; vista("oficina"); };

carregarListas(); contarBisnos();
db.auth.getSession().then(function(r){ if(r.data&&r.data.session){ abrirPainel().then(function(){ if(oficina) vista("home"); }); } });
</script>
</body>
</html>
