<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="utf-8">
<title>Gulzor Coffee</title>
<meta name="claude:search" content="Gulzor Coffee is a coffee ordering page. A visitor enters a name, picks a coffee, cup size and topping, then places a cash order. Liquid glass panels over a warm coffee background, with English, Russian and Uzbek and a code-protected admin panel for incoming orders. Similar to a café pre-order or order-ahead page.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--ink:#fff8ef;--mut:rgba(255,248,239,.7);--acc:#f2b66d;--ok:#8de0a4;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box}
html,body{margin:0;min-height:100%}
body{font-family:-apple-system,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;color:var(--ink);background:#1b0f0a;min-height:100vh;overflow-x:hidden}
.bg{position:fixed;inset:0;z-index:0;background:
radial-gradient(60% 50% at 15% 10%,rgba(214,140,70,.55),transparent 70%),
radial-gradient(50% 60% at 90% 90%,rgba(120,60,30,.8),transparent 70%),
radial-gradient(40% 40% at 70% 15%,rgba(255,200,130,.25),transparent 70%),
linear-gradient(160deg,#3b2012,#1b0f0a 60%,#2a160c)}
.beans{position:absolute;inset:0;opacity:.18;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cg fill='%23c58a52'%3E%3Cellipse cx='30' cy='35' rx='16' ry='10' transform='rotate(35 30 35)'/%3E%3Cellipse cx='115' cy='60' rx='15' ry='9' transform='rotate(-30 115 60)'/%3E%3Cellipse cx='70' cy='125' rx='16' ry='10' transform='rotate(70 70 125)'/%3E%3C/g%3E%3Cg stroke='%231b0f0a' stroke-width='2' fill='none'%3E%3Cpath d='M16 42Q30 30 44 28'/%3E%3Cpath d='M101 66Q115 56 130 52'/%3E%3Cpath d='M58 120Q70 126 82 130'/%3E%3C/g%3E%3C/svg%3E")}
.cup{position:absolute;right:-120px;bottom:-120px;width:560px;height:560px;border-radius:50%;background:
radial-gradient(circle at 38% 34%,rgba(255,225,180,.9) 0 6%,transparent 7%),
radial-gradient(circle,#c98b52 0 18%,#8a5230 19% 40%,#4a2815 41% 62%,#f4e6d4 63% 70%,#d9c3a8 71% 100%);box-shadow:0 40px 80px rgba(0,0,0,.6);filter:blur(1.5px);opacity:.9}
.cup2{position:absolute;left:-160px;top:30%;width:340px;height:340px;border-radius:50%;background:radial-gradient(circle,#b87a45 0 22%,#5a301a 23% 55%,#e8d6bd 56% 66%,#c9b08f 67% 100%);opacity:.45;filter:blur(3px)}
.glass{position:relative;border-radius:28px;background:linear-gradient(135deg,rgba(255,255,255,.26),rgba(255,255,255,.07));-webkit-backdrop-filter:blur(26px) saturate(170%);backdrop-filter:blur(26px) saturate(170%);border:1px solid rgba(255,255,255,.3);box-shadow:inset 0 1.5px 0 rgba(255,255,255,.55),inset 0 -1.5px 0 rgba(255,255,255,.12),inset 0 0 30px rgba(255,255,255,.06),0 24px 60px rgba(0,0,0,.45)}
.glass::before{content:"";position:absolute;inset:0;border-radius:inherit;pointer-events:none;background:radial-gradient(120% 60% at 20% -10%,rgba(255,255,255,.35),transparent 55%)}
header{position:relative;z-index:2;display:flex;justify-content:space-between;align-items:center;padding:16px 20px;gap:12px}
.logo{font-weight:700;font-size:20px;letter-spacing:.3px}
.lang{display:flex;gap:4px;padding:5px;border-radius:999px}
.lang button{border:0;background:transparent;color:var(--ink);padding:7px 13px;border-radius:999px;font-size:14px;font-weight:600;cursor:pointer}
.lang button.on{background:rgba(255,255,255,.28);box-shadow:inset 0 1px 0 rgba(255,255,255,.5)}
main{position:relative;z-index:1;display:flex;justify-content:center;padding:12px 16px 90px}
.panel{width:100%;max-width:520px;padding:30px 26px}
h1{margin:0 0 6px;font-size:28px;line-height:1.15}
p.sub{margin:0 0 22px;color:var(--mut)}
.steps{display:flex;gap:6px;margin-bottom:22px}
.steps i{flex:1;height:4px;border-radius:4px;background:rgba(255,255,255,.2)}
.steps i.on{background:var(--acc)}
input{width:100%;padding:15px 18px;border-radius:16px;border:1px solid rgba(255,255,255,.3);background:rgba(0,0,0,.25);color:var(--ink);font-size:17px;outline:none}
input::placeholder{color:rgba(255,248,239,.45)}
input:focus{border-color:var(--acc)}
.opts{display:grid;gap:10px}
.opt,.btn{font:inherit;color:var(--ink);cursor:pointer;border-radius:18px;border:1px solid rgba(255,255,255,.28);background:linear-gradient(135deg,rgba(255,255,255,.2),rgba(255,255,255,.06));box-shadow:inset 0 1px 0 rgba(255,255,255,.4);padding:15px 18px;font-size:17px;text-align:left;transition:transform .15s,background .15s}
.opt:hover,.btn:hover{background:rgba(255,255,255,.26);transform:translateY(-1px)}
.btn.pri{background:linear-gradient(135deg,#f2b66d,#c97d38);color:#2a160c;font-weight:700;text-align:center;border-color:rgba(255,255,255,.5);margin-top:16px;width:100%}
.btn.ghost{margin-top:12px;background:transparent;text-align:center;width:100%;font-size:15px;color:var(--mut)}
.sum{margin:0 0 6px;padding:0;list-style:none;display:grid;gap:8px}
.sum li{display:flex;justify-content:space-between;gap:12px;padding:12px 14px;border-radius:14px;background:rgba(0,0,0,.2)}
.sum span{color:var(--mut)}
.big{font-size:54px;text-align:center;margin:6px 0}
.adminBtn{position:fixed;left:16px;bottom:calc(16px + env(safe-area-inset-bottom,0px));z-index:3;border:1px solid rgba(255,255,255,.3);color:var(--ink);padding:10px 16px;border-radius:999px;font-size:14px;cursor:pointer;background:rgba(255,255,255,.12);-webkit-backdrop-filter:blur(16px);backdrop-filter:blur(16px)}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:16px}
.stats div{padding:12px;border-radius:16px;background:rgba(0,0,0,.22);text-align:center}
.stats b{display:block;font-size:24px}.stats span{font-size:12px;color:var(--mut)}
.ord{padding:14px;border-radius:18px;background:rgba(0,0,0,.22);margin-bottom:10px}
.ord.done{opacity:.6}
.ord h3{margin:0 0 4px;font-size:16px;display:flex;justify-content:space-between;gap:8px}
.ord small{color:var(--mut)}
.row{display:flex;gap:8px;margin-top:10px}
.row button{flex:1;padding:9px;font-size:14px;text-align:center}
.note{font-size:12.5px;color:var(--mut);margin:12px 0 0;line-height:1.4}
.err{color:#ffb4a8;margin:10px 0 0;min-height:1em}
.list{max-height:56vh;overflow-y:auto;padding-right:2px}
</style>
</head>
<body>
<div class="bg"><div class="beans"></div><div class="cup2"></div><div class="cup"></div></div>
<header>
  <div class="logo glass" style="padding:9px 18px;border-radius:999px">☕ Gulzor Coffee</div>
  <div class="lang glass" id="lang"></div>
</header>
<main><div class="panel glass" id="app"></div></main>
<button class="adminBtn" id="adminBtn"></button>

<script>
var T={
en:{sub:"Pre-order your coffee and pick it up ready.",nameQ:"What’s your name?",ph:"Your name",next:"Continue",back:"Back",coffeeQ:"Choose your coffee",sizeQ:"Choose a cup size",topQ:"Add something?",check:"Check your order",name:"Name",coffee:"Coffee",size:"Size",top:"Extra",pay:"Payment",cash:"Cash on pickup",place:"Place order",thanks:"Order placed!",thx2:"The barista has received your order. Pay in cash when you pick it up.",again:"New order",needName:"Please enter your name",admin:"Admin",code:"Enter admin code",enter:"Enter",wrong:"Wrong code",panel:"Admin panel",total:"Total",newO:"New",doneO:"Ready",markDone:"Ready ✓",del:"Delete",empty:"No orders yet",out:"Log out",noAccess:"No permission to read shared orders.",local:"Shared storage is off: orders are kept only in this browser.",c:{espresso:"Espresso",americano:"Americano",cappuccino:"Cappuccino",latte:"Latte",raf:"Raf"},t:{cinnamon:"Cinnamon",vanilla:"Vanilla syrup",caramel:"Caramel",none:"No extras"}},
ru:{sub:"Закажите кофе заранее и заберите готовым.",nameQ:"Как вас зовут?",ph:"Ваше имя",next:"Далее",back:"Назад",coffeeQ:"Выберите кофе",sizeQ:"Выберите размер стакана",topQ:"Добавить что-нибудь?",check:"Проверьте заказ",name:"Имя",coffee:"Кофе",size:"Размер",top:"Добавка",pay:"Оплата",cash:"Наличными при получении",place:"Оформить заказ",thanks:"Заказ принят!",thx2:"Бариста получил ваш заказ. Оплата наличными при получении.",again:"Новый заказ",needName:"Введите имя",admin:"Админ",code:"Введите код админа",enter:"Войти",wrong:"Неверный код",panel:"Админ-панель",total:"Всего",newO:"Новые",doneO:"Готово",markDone:"Готов ✓",del:"Удалить",empty:"Заказов пока нет",out:"Выйти",noAccess:"Нет прав на чтение общих заказов.",local:"Общее хранилище выключено: заказы хранятся только в этом браузере.",c:{espresso:"Эспрессо",americano:"Американо",cappuccino:"Капучино",latte:"Латте",raf:"Раф"},t:{cinnamon:"Корица",vanilla:"Ванильный сироп",caramel:"Карамель",none:"Без добавок"}},
uz:{sub:"Qahvani oldindan buyurting, tayyor holda olib ketasiz.",nameQ:"Ismingiz nima?",ph:"Ismingiz",next:"Davom etish",back:"Orqaga",coffeeQ:"Qahvani tanlang",sizeQ:"Stakan hajmini tanlang",topQ:"Biror narsa qo’shamizmi?",check:"Buyurtmani tekshiring",name:"Ism",coffee:"Qahva",size:"Hajm",top:"Qo’shimcha",pay:"To’lov",cash:"Qabul qilganda naqd",place:"Buyurtma berish",thanks:"Buyurtma qabul qilindi!",thx2:"Barista buyurtmangizni oldi. To’lov: qabul qilganda naqd pul.",again:"Yangi buyurtma",needName:"Ismingizni kiriting",admin:"Admin",code:"Admin kodini kiriting",enter:"Kirish",wrong:"Kod noto’g’ri",panel:"Admin panel",total:"Jami",newO:"Yangi",doneO:"Tayyor",markDone:"Tayyor ✓",del:"O’chirish",empty:"Hozircha buyurtmalar yo’q",out:"Chiqish",noAccess:"Umumiy buyurtmalarni o’qishga ruxsat yo’q.",local:"Umumiy xotira o’chiq: buyurtmalar faqat shu brauzerda saqlanadi.",c:{espresso:"Espresso",americano:"Amerikano",cappuccino:"Kapuchino",latte:"Latte",raf:"Raf"},t:{cinnamon:"Dolchin",vanilla:"Vanil siropi",caramel:"Karamel",none:"Qo’shimchasiz"}}
};
var SIZES=["S (250 ml)","M (350 ml)","L (450 ml)"];
var CODE="08012016 Islom";
var DB_URL="https://gulzor-coffe-default-rtdb.firebaseio.com";
var lang="uz",step=0,mode="shop",o={name:"",coffee:"",size:"",top:""},orders=[],pollTimer=null,unsub=null,adminNote="";
var $=function(id){return document.getElementById(id)};
var L=function(){return T[lang]};

function h(tag,cls,txt){var e=document.createElement(tag);if(cls)e.className=cls;if(txt!=null)e.textContent=txt;return e}
function btn(txt,cls,fn){var b=h("button",cls,txt);b.onclick=fn;return b}

/* ---------- storage: Firebase Realtime Database + localStorage fallback ---------- */
function lsGet(){try{return JSON.parse(localStorage.getItem("gc_orders")||"[]")}catch(e){return[]}}
function lsSet(a){try{localStorage.setItem("gc_orders",JSON.stringify(a))}catch(e){}}

function saveOrder(ord){
  var a=lsGet();a.unshift(ord);lsSet(a);
  if(DB_URL){
    fetch(DB_URL.replace(/\/$/,"")+"/orders/"+ord.id+".json",{
      method:"PUT",
      headers:{"Content-Type":"application/json"},
      body:JSON.stringify(ord)
    }).catch(function(){});
  }
}

function fetchOrders(){
  if(!DB_URL){adminNote=L().local;orders=lsGet();render();return;}
  fetch(DB_URL.replace(/\/$/,"")+"/orders.json")
    .then(function(r){if(!r.ok)throw new Error();return r.json();})
    .then(function(data){
      adminNote="";
      orders=data?Object.values(data).sort(function(a,b){return(b.ts||0)-(a.ts||0)}):[];
      render();
    })
    .catch(function(){adminNote=L().noAccess;orders=lsGet();render();});
}

function subscribe(){
  if(unsub){try{unsub()}catch(e){}unsub=null}
  fetchOrders();
  pollTimer=setInterval(fetchOrders,4000);
  unsub=function(){clearInterval(pollTimer);pollTimer=null;};
}

function setDone(id){
  orders.forEach(function(x){if(x.id===id)x.status="done"});render();
  var a=lsGet();a.forEach(function(x){if(x.id===id)x.status="done"});lsSet(a);
  if(DB_URL){
    fetch(DB_URL.replace(/\/$/,"")+"/orders/"+id+".json",{
      method:"PATCH",
      headers:{"Content-Type":"application/json"},
      body:JSON.stringify({status:"done"})
    }).then(fetchOrders).catch(function(){});
  }
}

function delOrder(id){
  orders=orders.filter(function(x){return x.id!==id});render();
  var a=lsGet().filter(function(x){return x.id!==id});lsSet(a);
  if(DB_URL){
    fetch(DB_URL.replace(/\/$/,"")+"/orders/"+id+".json",{
      method:"DELETE"
    }).then(fetchOrders).catch(function(){});
  }
}

/* ---------- UI ---------- */
function drawLang(){
  var box=$("lang");box.textContent="";
  [["en","Eng"],["ru","Рус"],["uz","O’zb"]].forEach(function(p){
    var b=btn(p[1],p[0]===lang?"on":"",function(){lang=p[0];drawLang();render()});box.appendChild(b)});
  $("adminBtn").textContent="🔐 "+L().admin;
}
function steps(n){var s=h("div","steps");for(var i=0;i<5;i++){s.appendChild(h("i",i<=n?"on":""))}return s}

function render(){
  var a=$("app");a.textContent="";var t=L();
  if(mode==="login")return renderLogin(a);
  if(mode==="admin")return renderAdmin(a);
  if(step<4)a.appendChild(steps(step));
  if(step===0){
    a.appendChild(h("h1","",t.nameQ));a.appendChild(h("p","sub",t.sub));
    var i=h("input");i.placeholder=t.ph;i.value=o.name;i.maxLength=40;i.id="nm";a.appendChild(i);
    var er=h("p","err");a.appendChild(er);
    var go=function(){var v=i.value.trim();if(!v){er.textContent=t.needName;return}o.name=v;step=1;render()};
    i.onkeydown=function(e){if(e.key==="Enter")go()};
    a.appendChild(btn(t.next,"btn pri",go));
  }else if(step===1){
    a.appendChild(h("h1","","☕ "+t.coffeeQ));a.appendChild(h("p","sub","👋 "+o.name));
    var g=h("div","opts");Object.keys(t.c).forEach(function(k){g.appendChild(btn(t.c[k],"opt",function(){o.coffee=k;step=2;render()}))});
    a.appendChild(g);a.appendChild(btn(t.back,"btn ghost",function(){step=0;render()}));
  }else if(step===2){
    a.appendChild(h("h1","","📏 "+t.sizeQ));a.appendChild(h("p","sub",t.c[o.coffee]));
    var g2=h("div","opts");SIZES.forEach(function(s){g2.appendChild(btn(s,"opt",function(){o.size=s;step=3;render()}))});
    a.appendChild(g2);a.appendChild(btn(t.back,"btn ghost",function(){step=1;render()}));
  }else if(step===3){
    a.appendChild(h("h1","","✨ "+t.topQ));a.appendChild(h("p","sub",t.c[o.coffee]+" · "+o.size));
    var g3=h("div","opts");Object.keys(t.t).forEach(function(k){g3.appendChild(btn(t.t[k],"opt",function(){o.top=k;step=4;render()}))});
    a.appendChild(g3);a.appendChild(btn(t.back,"btn ghost",function(){step=2;render()}));
  }else if(step===4){
    a.appendChild(steps(4));a.appendChild(h("h1","",t.check));a.appendChild(h("p","sub",""));
    var ul=h("ul","sum");
    [[t.name,o.name],[t.coffee,t.c[o.coffee]],[t.size,o.size],[t.top,t.t[o.top]],[t.pay,"💵 "+t.cash]].forEach(function(r){
      var li=h("li");li.appendChild(h("span","",r[0]));li.appendChild(h("b","",r[1]));ul.appendChild(li)});
    a.appendChild(ul);
    a.appendChild(btn(t.place,"btn pri",function(){
      saveOrder({id:Date.now().toString(36)+Math.random().toString(36).slice(2,6),name:o.name,coffee:o.coffee,size:o.size,top:o.top,status:"new",ts:Date.now()});
      step=5;render()}));
    a.appendChild(btn(t.back,"btn ghost",function(){step=3;render()}));
  }else{
    a.appendChild(h("div","big","✅"));a.appendChild(h("h1","",t.thanks));a.appendChild(h("p","sub",t.thx2));
    a.appendChild(btn(t.again,"btn pri",function(){o={name:o.name,coffee:"",size:"",top:""};step=1;render()}));
  }
}

function renderLogin(a){
  var t=L();a.appendChild(h("h1","","🔐 "+t.admin));a.appendChild(h("p","sub",t.code));
  var i=h("input");i.type="password";i.autocomplete="off";a.appendChild(i);
  var er=h("p","err");a.appendChild(er);
  var go=function(){
    if(i.value.trim().toLowerCase()===CODE.toLowerCase()){mode="admin";render();subscribe()}
    else er.textContent=t.wrong};
  i.onkeydown=function(e){if(e.key==="Enter")go()};
  a.appendChild(btn(t.enter,"btn pri",go));
  a.appendChild(btn(t.back,"btn ghost",function(){mode="shop";render()}));
  setTimeout(function(){i.focus()},50);
}

function fmtTime(ts){try{return new Date(ts).toLocaleString("ru-RU",{day:"2-digit",month:"2-digit",hour:"2-digit",minute:"2-digit"})}catch(e){return""}}

function renderAdmin(a){
  var t=L();a.appendChild(h("h1","","🔐 "+t.panel));
  var n=orders.filter(function(x){return x.status!=="done"}).length;
  var st=h("div","stats");
  [[orders.length,t.total],[n,t.newO],[orders.length-n,t.doneO]].forEach(function(s){var d=h("div");d.appendChild(h("b","",String(s[0])));d.appendChild(h("span","",s[1]));st.appendChild(d)});
  a.appendChild(st);
  var list=h("div","list");
  if(!orders.length)list.appendChild(h("p","sub",t.empty));
  orders.forEach(function(x){
    var c=h("div","ord"+(x.status==="done"?" done":""));
    var hd=h("h3");hd.appendChild(h("span","",(x.status==="done"?"✅ ":"🆕 ")+x.name));hd.appendChild(h("small","",fmtTime(x.ts)));c.appendChild(hd);
    c.appendChild(h("div","",(t.c[x.coffee]||x.coffee)+" · "+x.size+" · "+(t.t[x.top]||x.top)));
    c.appendChild(h("small","","💵 "+t.cash));
    var r=h("div","row");
    if(x.status!=="done")r.appendChild(btn(t.markDone,"opt",function(){setDone(x.id)}));
    r.appendChild(btn(t.del,"opt",function(){delOrder(x.id)}));
    c.appendChild(r);list.appendChild(c)});
  a.appendChild(list);
  if(adminNote)a.appendChild(h("p","note",adminNote));
  a.appendChild(btn(t.out,"btn ghost",function(){if(unsub){try{unsub()}catch(e){}unsub=null}mode="shop";step=0;render()}));
}

$("adminBtn").onclick=function(){mode=mode==="shop"?"login":mode;render()};
drawLang();render();
</script>
</body>
</html>
