<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="utf-8">
<title>Gulzor Coffee — Specialty Coffee Pre-Order</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root {
  --bg-dark: #0f0a08;
  --card-bg: rgba(28, 20, 16, 0.72);
  --card-border: rgba(242, 182, 109, 0.18);
  --ink: #fbf6f0;
  --muted: rgba(251, 246, 240, 0.62);
  --acc: #e5a967;
  --acc-hover: #f0bc82;
  --acc-dark: #1f130c;
  --ok: #6ee7b7;
  --danger: #fca5a5;
}

* { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

html, body {
  margin: 0;
  min-height: 100%;
  font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
  color: var(--ink);
  background-color: var(--bg-dark);
  overflow-x: hidden;
}

/* Zamonaviy chuqur fon va yumshoq yorug'lik */
.bg {
  position: fixed;
  inset: 0;
  z-index: 0;
  background: 
    radial-gradient(circle at 15% 15%, rgba(196, 125, 62, 0.22), transparent 45%),
    radial-gradient(circle at 85% 80%, rgba(114, 62, 30, 0.28), transparent 50%),
    radial-gradient(circle at 50% 50%, #1a110d 0%, #0d0806 100%);
}

.bg::after {
  content: "";
  position: absolute;
  inset: 0;
  background-image: radial-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 0);
  background-size: 24px 24px;
  pointer-events: none;
}

header {
  position: relative;
  z-index: 2;
  max-width: 560px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 20px 10px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-family: 'Playfair Display', serif;
  font-weight: 700;
  font-size: 22px;
  letter-spacing: 0.4px;
  color: var(--ink);
}

.logo-icon {
  width: 36px;
  height: 36px;
  border-radius: 12px;
  background: linear-gradient(135deg, #e5a967, #9c5d27);
  display: grid;
  place-items: center;
  font-size: 18px;
  box-shadow: 0 4px 15px rgba(229, 169, 103, 0.3);
}

.lang {
  display: flex;
  gap: 2px;
  padding: 4px;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(12px);
}

.lang button {
  border: 0;
  background: transparent;
  color: var(--muted);
  padding: 6px 11px;
  border-radius: 10px;
  font-family: inherit;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.lang button.on {
  background: var(--acc);
  color: var(--acc-dark);
}

main {
  position: relative;
  z-index: 1;
  display: flex;
  justify-content: center;
  padding: 16px 16px 100px;
}

.panel {
  width: 100%;
  max-width: 520px;
  padding: 32px 28px;
  border-radius: 28px;
  background: var(--card-bg);
  backdrop-filter: blur(24px) saturate(140%);
  -webkit-backdrop-filter: blur(24px) saturate(140%);
  border: 1px solid var(--card-border);
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.65), inset 0 1px 0 rgba(255, 255, 255, 0.08);
  animation: fadeUp 0.35s ease;
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.badge {
  display: inline-block;
  padding: 5px 12px;
  border-radius: 999px;
  background: rgba(229, 169, 103, 0.14);
  color: var(--acc);
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.5px;
  text-transform: uppercase;
  margin-bottom: 12px;
}

h1 {
  font-family: 'Playfair Display', serif;
  margin: 0 0 8px;
  font-size: 30px;
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: -0.3px;
}

p.sub {
  margin: 0 0 24px;
  color: var(--muted);
  font-size: 15px;
  line-height: 1.5;
}

.steps {
  display: flex;
  gap: 8px;
  margin-bottom: 26px;
}

.steps i {
  flex: 1;
  height: 4px;
  border-radius: 99px;
  background: rgba(255, 255, 255, 0.1);
  transition: background 0.3s ease;
}

.steps i.on {
  background: var(--acc);
  box-shadow: 0 0 10px rgba(229, 169, 103, 0.4);
}

input {
  width: 100%;
  padding: 16px 18px;
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.14);
  background: rgba(0, 0, 0, 0.35);
  color: var(--ink);
  font-family: inherit;
  font-size: 16px;
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s;
}

input::placeholder { color: rgba(251, 246, 240, 0.35); }
input:focus {
  border-color: var(--acc);
  box-shadow: 0 0 0 3px rgba(229, 169, 103, 0.15);
}

.opts {
  display: grid;
  gap: 12px;
}

/* Kartochka ko'rinishidagi tanlov tugmalari */
.card-opt {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  width: 100%;
  padding: 16px 18px;
  border-radius: 18px;
  border: 1px solid rgba(255, 255, 255, 0.09);
  background: rgba(255, 255, 255, 0.03);
  color: var(--ink);
  font-family: inherit;
  text-align: left;
  cursor: pointer;
  transition: all 0.2s ease;
}

.card-opt:hover {
  background: rgba(229, 169, 103, 0.1);
  border-color: rgba(229, 169, 103, 0.45);
  transform: translateY(-2px);
}

.card-left {
  display: flex;
  align-items: center;
  gap: 14px;
}

.card-ico {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  background: rgba(229, 169, 103, 0.12);
  display: grid;
  place-items: center;
  font-size: 22px;
  flex-shrink: 0;
}

.card-title {
  font-weight: 600;
  font-size: 16px;
  margin-bottom: 3px;
}

.card-desc {
  font-size: 13px;
  color: var(--muted);
}

.card-price {
  font-weight: 700;
  font-size: 14px;
  color: var(--acc);
  white-space: nowrap;
  background: rgba(229, 169, 103, 0.1);
  padding: 6px 10px;
  border-radius: 10px;
}

.btn {
  font-family: inherit;
  cursor: pointer;
  border-radius: 16px;
  padding: 16px 20px;
  font-size: 16px;
  font-weight: 600;
  border: 0;
  transition: all 0.2s ease;
  width: 100%;
}

.btn.pri {
  background: linear-gradient(135deg, #ecc086, #c8823b);
  color: var(--acc-dark);
  margin-top: 20px;
  box-shadow: 0 10px 25px -5px rgba(229, 169, 103, 0.4);
}

.btn.pri:hover {
  background: linear-gradient(135deg, #f3cca0, #d48e46);
  transform: translateY(-1px);
}

.btn.ghost {
  margin-top: 10px;
  background: transparent;
  color: var(--muted);
  font-size: 14px;
  padding: 12px;
}

.btn.ghost:hover { color: var(--ink); }

/* Chek (Receipt) ko'rinishi */
.receipt {
  background: rgba(0, 0, 0, 0.3);
  border: 1px dashed rgba(255, 255, 255, 0.18);
  border-radius: 20px;
  padding: 18px;
  margin-bottom: 8px;
}

.sum {
  margin: 0;
  padding: 0;
  list-style: none;
  display: grid;
  gap: 12px;
}

.sum li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 15px;
}

.sum span { color: var(--muted); }
.sum b { font-weight: 600; text-align: right; }

.total-row {
  margin-top: 14px;
  padding-top: 14px;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 18px;
}

.total-row b { color: var(--acc); font-size: 20px; }

.success-box {
  text-align: center;
  padding: 10px 0;
}

.check-circle {
  width: 72px;
  height: 72px;
  border-radius: 50%;
  background: rgba(110, 231, 183, 0.15);
  border: 2px solid var(--ok);
  color: var(--ok);
  font-size: 34px;
  display: grid;
  place-items: center;
  margin: 0 auto 20px;
  box-shadow: 0 0 30px rgba(110, 231, 183, 0.25);
}

/* Admin tugmasi va paneli */
.adminBtn {
  position: fixed;
  right: 18px;
  bottom: calc(18px + env(safe-area-inset-bottom, 0px));
  z-index: 3;
  border: 1px solid rgba(255, 255, 255, 0.12);
  color: var(--muted);
  padding: 10px 16px;
  border-radius: 999px;
  font-family: inherit;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  background: rgba(20, 14, 11, 0.8);
  backdrop-filter: blur(16px);
  transition: all 0.2s;
}

.adminBtn:hover {
  color: var(--ink);
  border-color: var(--acc);
}

.stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  margin-bottom: 18px;
}

.stats div {
  padding: 14px 10px;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.07);
  text-align: center;
}

.stats b {
  display: block;
  font-size: 22px;
  color: var(--acc);
  margin-bottom: 2px;
}

.stats span {
  font-size: 12px;
  color: var(--muted);
}

.ord {
  padding: 16px;
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  margin-bottom: 12px;
}

.ord.done {
  opacity: 0.55;
  border-color: rgba(110, 231, 183, 0.2);
}

.ord h3 {
  margin: 0 0 6px;
  font-size: 16px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.ord-details {
  font-size: 14px;
  color: var(--ink);
  margin-bottom: 6px;
}

.ord small {
  color: var(--muted);
  font-size: 12.5px;
}

.row {
  display: flex;
  gap: 8px;
  margin-top: 12px;
}

.row button {
  flex: 1;
  padding: 10px;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.12);
  background: rgba(255, 255, 255, 0.06);
  color: var(--ink);
  font-family: inherit;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: 0.2s;
}

.row button.ok-btn:hover { background: rgba(110, 231, 183, 0.2); border-color: var(--ok); }
.row button.del-btn:hover { background: rgba(252, 165, 165, 0.2); border-color: var(--danger); }

.note { font-size: 12.5px; color: var(--muted); margin: 12px 0 0; }
.err { color: var(--danger); font-size: 13.5px; margin: 10px 0 0; min-height: 1.2em; }
.list { max-height: 55vh; overflow-y: auto; padding-right: 4px; }
.list::-webkit-scrollbar { width: 4px; }
.list::-webkit-scrollbar-thumb { background: rgba(255, 255, 255, 0.15); border-radius: 4px; }

@media (max-width: 480px) {
  .panel { padding: 24px 20px; border-radius: 24px; }
  h1 { font-size: 26px; }
}
</style>
</head>
<body>
<div class="bg"></div>
<header>
  <div class="logo">
    <div class="logo-icon">☕</div>
    <span>Gulzor Coffee</span>
  </div>
  <div class="lang" id="lang"></div>
</header>
<main><div class="panel" id="app"></div></main>
<button class="adminBtn" id="adminBtn"></button>

<script>
var MENU = {
  espresso:   { ico: "☕", price: 15000 },
  americano:  { ico: "🥃", price: 18000 },
  cappuccino: { ico: "🤎", price: 24000 },
  latte:      { ico: "🥛", price: 26000 },
  raf:        { ico: "✨", price: 28000 }
};

var SIZES = [
  { id: "S (250 ml)", add: 0 },
  { id: "M (350 ml)", add: 4000 },
  { id: "L (450 ml)", add: 8000 }
];

var TOPS = {
  none:     { ico: "🚫", price: 0 },
  cinnamon: { ico: "🌿", price: 2000 },
  vanilla:  { ico: "🌼", price: 4000 },
  caramel:  { ico: "🍯", price: 4000 }
};

var T = {
  en: {
    badge: "Express Pre-Order",
    sub: "Order ahead and pick up your freshly brewed coffee without waiting.",
    nameQ: "Welcome to Gulzor",
    ph: "Enter your name",
    next: "Start Order →",
    back: "← Back",
    coffeeQ: "Choose your coffee",
    sizeQ: "Select cup size",
    topQ: "Any extra flavor?",
    check: "Order Summary",
    name: "Guest",
    coffee: "Drink",
    size: "Volume",
    top: "Extra",
    pay: "Payment",
    totalSum: "Total",
    cash: "Cash on pickup",
    place: "Confirm Order",
    thanks: "Order Received!",
    thx2: "Our barista has started preparing your drink. Pay in cash at the counter.",
    again: "Order Another",
    needName: "Please enter your name to continue",
    admin: "Barista",
    code: "Enter staff access code",
    enter: "Unlock Panel",
    wrong: "Incorrect access code",
    panel: "Barista Dashboard",
    total: "All Orders",
    newO: "Active",
    doneO: "Completed",
    markDone: "Mark Ready ✓",
    del: "Remove",
    empty: "No incoming orders yet",
    out: "Exit Dashboard",
    noAccess: "Database permission error. Check Firebase Rules.",
    local: "Offline mode: orders saved locally.",
    cur: "UZS",
    c: {
      espresso:   { n: "Espresso",   d: "Rich & bold single-origin shot" },
      americano:  { n: "Americano",  d: "Espresso softened with hot water" },
      cappuccino: { n: "Cappuccino", d: "Balanced espresso with velvety foam" },
      latte:      { n: "Caffè Latte",d: "Silky steamed milk over espresso" },
      raf:        { n: "Vanilla Raf",d: "Creamy whipped espresso & vanilla" }
    },
    sDesc: ["Standard cup", "Most popular", "Extra large"],
    t: {
      none:     { n: "No extras",     d: "Classic pure taste" },
      cinnamon: { n: "Cinnamon",      d: "Warm aromatic spice dusting" },
      vanilla:  { n: "Vanilla Syrup", d: "Sweet Madagascan vanilla note" },
      caramel:  { n: "Salted Caramel",d: "Rich buttery caramel drizzle" }
    }
  },
  ru: {
    badge: "Предзаказ кофе",
    sub: "Закажите заранее и заберите свежесваренный кофе без очереди.",
    nameQ: "Добро пожаловать",
    ph: "Ваше имя",
    next: "Перейти к меню →",
    back: "← Назад",
    coffeeQ: "Выберите напиток",
    sizeQ: "Выберите объём",
    topQ: "Добавить сироп или специи?",
    check: "Ваш заказ",
    name: "Гость",
    coffee: "Напиток",
    size: "Объём",
    top: "Добавка",
    pay: "Оплата",
    totalSum: "Итого",
    cash: "Наличными на кассе",
    place: "Подтвердить заказ",
    thanks: "Заказ принят!",
    thx2: "Бариста уже получил ваш заказ. Оплата наличными при получении.",
    again: "Новый заказ",
    needName: "Пожалуйста, введите ваше имя",
    admin: "Бариста",
    code: "Введите код доступа",
    enter: "Войти",
    wrong: "Неверный код доступа",
    panel: "Панель бариста",
    total: "Всего",
    newO: "Новые",
    doneO: "Готово",
    markDone: "Готов ✓",
    del: "Удалить",
    empty: "Активных заказов пока нет",
    out: "Выйти",
    noAccess: "Нет доступа к базе. Проверьте Rules в Firebase.",
    local: "Локальный режим: заказы только в этом браузере.",
    cur: "сум",
    c: {
      espresso:   { n: "Эспрессо",   d: "Насыщенный классический шот" },
      americano:  { n: "Американо",  d: "Эспрессо с добавлением горячей воды" },
      cappuccino: { n: "Капучино",   d: "Идеальный баланс кофе и молочной пены" },
      latte:      { n: "Латте",      d: "Нежный напиток с воздушным молоком" },
      raf:        { n: "Раф кофе",   d: "Сливочный кофе с ванильным сахаром" }
    },
    sDesc: ["Классический", "Оптимальный выбор", "Большой стакан"],
    t: {
      none:     { n: "Без добавок",      d: "Чистый вкус кофе" },
      cinnamon: { n: "Корица",           d: "Ароматная пряная посыпка" },
      vanilla:  { n: "Ванильный сироп",  d: "Мягкая сладкая нотка ванили" },
      caramel:  { n: "Солёная карамель", d: "Густой карамельный топпинг" }
    }
  },
  uz: {
    badge: "Tezkor buyurtma",
    sub: "Qahvani oldindan buyurtma qiling va navbatsiz issiq holda olib keting.",
    nameQ: "Xush kelibsiz!",
    ph: "Ismingizni kiriting",
    next: "Menyuga o‘tish →",
    back: "← Orqaga",
    coffeeQ: "Qahva turini tanlang",
    sizeQ: "Stakan hajmini tanlang",
    topQ: "Qo‘shimcha ta’m qo‘shamizmi?",
    check: "Buyurtma cheki",
    name: "Mijoz",
    coffee: "Ichimlik",
    size: "Hajm",
    top: "Qo‘shimcha",
    pay: "To‘lov turi",
    totalSum: "Jami summa",
    cash: "Qabul qilganda naqd",
    place: "Buyurtmani tasdiqlash",
    thanks: "Buyurtma qabul qilindi!",
    thx2: "Barista buyurtmangizni tayyorlashni boshladi. To‘lovni kassada naqd amalga oshirasiz.",
    again: "Yana buyurtma berish",
    needName: "Davom etish uchun ismingizni kiriting",
    admin: "Barista",
    code: "Admin kirish kodini kiriting",
    enter: "Kirish",
    wrong: "Kod noto‘g‘ri kiritildi",
    panel: "Barista paneli",
    total: "Jami",
    newO: "Yangi",
    doneO: "Tayyor",
    markDone: "Tayyor ✓",
    del: "O‘chirish",
    empty: "Hozircha yangi buyurtmalar yo‘q",
    out: "Chiqish",
    noAccess: "Bazaga ulanishda xatolik. Firebase Rules ni tekshiring.",
    local: "Oflayn rejim: buyurtmalar faqat shu brauzerda saqlanadi.",
    cur: "so‘m",
    c: {
      espresso:   { n: "Espresso",   d: "Quyuq va tetiklantiruvchi klassik qahva" },
      americano:  { n: "Amerikano",  d: "Issiq suv bilan yumshatilgan espresso" },
      cappuccino: { n: "Kapuchino",  d: "Espresso va mayin sut ko‘pigi uyg‘unligi" },
      latte:      { n: "Latte",      d: "Ko‘pirtirilgan iliq sutli nafis qahva" },
      raf:        { n: "Raf qahva",  d: "Qaymoqli va vanilli maxsus ichimlik" }
    },
    sDesc: ["Standart hajm", "Eng ko‘p tanlanadigan", "Katta stakan"],
    t: {
      none:     { n: "Qo‘shimchasiz",   d: "Qahvaning asl tabiiy ta’mi" },
      cinnamon: { n: "Dolchin (Koritsa)",d: "Xushbo‘y ziravor sepilmasi" },
      vanilla:  { n: "Vanil siropi",    d: "Mayin shirin vanil ifori" },
      caramel:  { n: "Karamel siropi",  d: "Quyuq karamelli shirin ta’m" }
    }
  }
};

var CODE = "08012016 Islom";
var DB_URL = "https://gulzor-coffe-default-rtdb.firebaseio.com";
var lang = "uz", step = 0, mode = "shop";
var o = { name: "", coffee: "", sizeIdx: 0, top: "none" };
var orders = [], pollTimer = null, unsub = null, adminNote = "";

var $ = function(id) { return document.getElementById(id); };
var L = function() { return T[lang]; };
var fmtPrice = function(n) { return n.toString().replace(/\B(?=(\d{3})+(?!\d))/g, " ") + " " + L().cur; };

function calcTotal() {
  var cPrice = MENU[o.coffee] ? MENU[o.coffee].price : 0;
  var sAdd = SIZES[o.sizeIdx] ? SIZES[o.sizeIdx].add : 0;
  var tPrice = TOPS[o.top] ? TOPS[o.top].price : 0;
  return cPrice + sAdd + tPrice;
}

function h(tag, cls, txt) {
  var e = document.createElement(tag);
  if (cls) e.className = cls;
  if (txt != null) e.textContent = txt;
  return e;
}

function btn(txt, cls, fn) {
  var b = h("button", cls, txt);
  b.onclick = fn;
  return b;
}

function makeCard(ico, title, desc, priceText, fn) {
  var b = h("button", "card-opt");
  var left = h("div", "card-left");
  left.appendChild(h("div", "card-ico", ico));
  var info = h("div");
  info.appendChild(h("div", "card-title", title));
  if (desc) info.appendChild(h("div", "card-desc", desc));
  left.appendChild(info);
  b.appendChild(left);
  if (priceText) b.appendChild(h("div", "card-price", priceText));
  b.onclick = fn;
  return b;
}

/* ---------- Firebase Realtime Database ---------- */
function lsGet() { try { return JSON.parse(localStorage.getItem("gc_orders") || "[]"); } catch (e) { return []; } }
function lsSet(a) { try { localStorage.setItem("gc_orders", JSON.stringify(a)); } catch (e) {} }

function saveOrder(ord) {
  var a = lsGet(); a.unshift(ord); lsSet(a);
  if (DB_URL) {
    fetch(DB_URL.replace(/\/$/, "") + "/orders/" + ord.id + ".json", {
      method: "PUT",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(ord)
    }).catch(function() {});
  }
}

function fetchOrders() {
  if (!DB_URL) { adminNote = L().local; orders = lsGet(); render(); return; }
  fetch(DB_URL.replace(/\/$/, "") + "/orders.json")
    .then(function(r) { if (!r.ok) throw new Error(); return r.json(); })
    .then(function(data) {
      adminNote = "";
      orders = data ? Object.values(data).sort(function(a, b) { return (b.ts || 0) - (a.ts || 0); }) : [];
      render();
    })
    .catch(function() { adminNote = L().noAccess; orders = lsGet(); render(); });
}

function subscribe() {
  if (unsub) { try { unsub(); } catch (e) {} unsub = null; }
  fetchOrders();
  pollTimer = setInterval(fetchOrders, 4000);
  unsub = function() { clearInterval(pollTimer); pollTimer = null; };
}

function setDone(id) {
  orders.forEach(function(x) { if (x.id === id) x.status = "done"; }); render();
  var a = lsGet(); a.forEach(function(x) { if (x.id === id) x.status = "done"; }); lsSet(a);
  if (DB_URL) {
    fetch(DB_URL.replace(/\/$/, "") + "/orders/" + id + ".json", {
      method: "PATCH",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ status: "done" })
    }).then(fetchOrders).catch(function() {});
  }
}

function delOrder(id) {
  orders = orders.filter(function(x) { return x.id !== id; }); render();
  var a = lsGet().filter(function(x) { return x.id !== id; }); lsSet(a);
  if (DB_URL) {
    fetch(DB_URL.replace(/\/$/, "") + "/orders/" + id + ".json", {
      method: "DELETE"
    }).then(fetchOrders).catch(function() {});
  }
}

/* ---------- UI ---------- */
function drawLang() {
  var box = $("lang"); box.textContent = "";
  [["uz", "O‘zb"], ["ru", "Рус"], ["en", "Eng"]].forEach(function(p) {
    var b = btn(p[1], p[0] === lang ? "on" : "", function() { lang = p[0]; drawLang(); render(); });
    box.appendChild(b);
  });
  $("adminBtn").textContent = "🔐 " + L().admin;
}

function steps(n) {
  var s = h("div", "steps");
  for (var i = 0; i < 5; i++) s.appendChild(h("i", i <= n ? "on" : ""));
  return s;
}

function render() {
  var a = $("app"); a.textContent = ""; var t = L();
  if (mode === "login") return renderLogin(a);
  if (mode === "admin") return renderAdmin(a);

  if (step < 5) a.appendChild(steps(step));

  if (step === 0) {
    a.appendChild(h("span", "badge", t.badge));
    a.appendChild(h("h1", "", t.nameQ));
    a.appendChild(h("p", "sub", t.sub));
    var i = h("input"); i.placeholder = t.ph; i.value = o.name; i.maxLength = 40;
    a.appendChild(i);
    var er = h("p", "err"); a.appendChild(er);
    var go = function() {
      var v = i.value.trim();
      if (!v) { er.textContent = t.needName; return; }
      o.name = v; step = 1; render();
    };
    i.onkeydown = function(e) { if (e.key === "Enter") go(); };
    a.appendChild(btn(t.next, "btn pri", go));
  } else if (step === 1) {
    a.appendChild(h("h1", "", t.coffeeQ));
    a.appendChild(h("p", "sub", "👋 " + o.name));
    var g = h("div", "opts");
    Object.keys(MENU).forEach(function(k) {
      g.appendChild(makeCard(MENU[k].ico, t.c[k].n, t.c[k].d, fmtPrice(MENU[k].price), function() {
        o.coffee = k; step = 2; render();
      }));
    });
    a.appendChild(g);
    a.appendChild(btn(t.back, "btn ghost", function() { step = 0; render(); }));
  } else if (step === 2) {
    a.appendChild(h("h1", "", t.sizeQ));
    a.appendChild(h("p", "sub", MENU[o.coffee].ico + " " + t.c[o.coffee].n));
    var g2 = h("div", "opts");
    SIZES.forEach(function(s, idx) {
      var pTxt = s.add === 0 ? fmtPrice(MENU[o.coffee].price) : "+" + fmtPrice(s.add);
      var icos = ["🥤", "☕", "🧋"];
      g2.appendChild(makeCard(icos[idx], s.id, t.sDesc[idx], pTxt, function() {
        o.sizeIdx = idx; step = 3; render();
      }));
    });
    a.appendChild(g2);
    a.appendChild(btn(t.back, "btn ghost", function() { step = 1; render(); }));
  } else if (step === 3) {
    a.appendChild(h("h1", "", t.topQ));
    a.appendChild(h("p", "sub", t.c[o.coffee].n + " · " + SIZES[o.sizeIdx].id));
    var g3 = h("div", "opts");
    Object.keys(TOPS).forEach(function(k) {
      var pTxt = TOPS[k].price === 0 ? "0 " + t.cur : "+" + fmtPrice(TOPS[k].price);
      g3.appendChild(makeCard(TOPS[k].ico, t.t[k].n, t.t[k].d, pTxt, function() {
        o.top = k; step = 4; render();
      }));
    });
    a.appendChild(g3);
    a.appendChild(btn(t.back, "btn ghost", function() { step = 2; render(); }));
  } else if (step === 4) {
    a.appendChild(h("h1", "", t.check));
    a.appendChild(h("p", "sub", ""));
    var box = h("div", "receipt");
    var ul = h("ul", "sum");
    var totalVal = calcTotal();
    [
      [t.name, o.name],
      [t.coffee, t.c[o.coffee].n],
      [t.size, SIZES[o.sizeIdx].id],
      [t.top, t.t[o.top].n],
      [t.pay, "💵 " + t.cash]
    ].forEach(function(r) {
      var li = h("li");
      li.appendChild(h("span", "", r[0]));
      li.appendChild(h("b", "", r[1]));
      ul.appendChild(li);
    });
    box.appendChild(ul);
    var tr = h("div", "total-row");
    tr.appendChild(h("span", "", t.totalSum));
    tr.appendChild(h("b", "", fmtPrice(totalVal)));
    box.appendChild(tr);
    a.appendChild(box);

    a.appendChild(btn(t.place, "btn pri", function() {
      saveOrder({
        id: Date.now().toString(36) + Math.random().toString(36).slice(2, 6),
        name: o.name,
        coffee: o.coffee,
        size: SIZES[o.sizeIdx].id,
        top: o.top,
        total: totalVal,
        status: "new",
        ts: Date.now()
      });
      step = 5; render();
    }));
    a.appendChild(btn(t.back, "btn ghost", function() { step = 3; render(); }));
  } else {
    var sb = h("div", "success-box");
    sb.appendChild(h("div", "check-circle", "✓"));
    sb.appendChild(h("h1", "", t.thanks));
    sb.appendChild(h("p", "sub", t.thx2));
    sb.appendChild(btn(t.again, "btn pri", function() {
      o = { name: o.name, coffee: "", sizeIdx: 0, top: "none" };
      step = 1; render();
    }));
    a.appendChild(sb);
  }
}

function renderLogin(a) {
  var t = L();
  a.appendChild(h("span", "badge", "Staff Only"));
  a.appendChild(h("h1", "", t.admin));
  a.appendChild(h("p", "sub", t.code));
  var i = h("input"); i.type = "password"; i.autocomplete = "off"; i.placeholder = "••••••••";
  a.appendChild(i);
  var er = h("p", "err"); a.appendChild(er);
  var go = function() {
    if (i.value.trim().toLowerCase() === CODE.toLowerCase()) { mode = "admin"; render(); subscribe(); }
    else er.textContent = t.wrong;
  };
  i.onkeydown = function(e) { if (e.key === "Enter") go(); };
  a.appendChild(btn(t.enter, "btn pri", go));
  a.appendChild(btn(t.back, "btn ghost", function() { mode = "shop"; render(); }));
  setTimeout(function() { i.focus(); }, 50);
}

function fmtTime(ts) {
  try { return new Date(ts).toLocaleString("ru-RU", { day: "2-digit", month: "2-digit", hour: "2-digit", minute: "2-digit" }); }
  catch (e) { return ""; }
}

function renderAdmin(a) {
  var t = L();
  a.appendChild(h("h1", "", t.panel));
  a.appendChild(h("p", "sub", "Gulzor Coffee Live Orders"));
  var n = orders.filter(function(x) { return x.status !== "done"; }).length;
  var st = h("div", "stats");
  [[orders.length, t.total], [n, t.newO], [orders.length - n, t.doneO]].forEach(function(s) {
    var d = h("div"); d.appendChild(h("b", "", String(s[0]))); d.appendChild(h("span", "", s[1])); st.appendChild(d);
  });
  a.appendChild(st);

  var list = h("div", "list");
  if (!orders.length) list.appendChild(h("p", "sub", t.empty));
  orders.forEach(function(x) {
    var c = h("div", "ord" + (x.status === "done" ? " done" : ""));
    var hd = h("h3");
    hd.appendChild(h("span", "", (x.status === "done" ? "✅ " : "🔥 ") + x.name));
    hd.appendChild(h("small", "", fmtTime(x.ts)));
    c.appendChild(hd);

    var cName = (t.c[x.coffee] && t.c[x.coffee].n) ? t.c[x.coffee].n : x.coffee;
    var tName = (t.t[x.top] && t.t[x.top].n) ? t.t[x.top].n : x.top;
    c.appendChild(h("div", "ord-details", cName + " · " + x.size + " · " + tName));
    var priceInfo = x.total ? (" · " + fmtPrice(x.total)) : "";
    c.appendChild(h("small", "", "💵 " + t.cash + priceInfo));

    var r = h("div", "row");
    if (x.status !== "done") {
      var bDone = btn(t.markDone, "ok-btn", function() { setDone(x.id); });
      r.appendChild(bDone);
    }
    var bDel = btn(t.del, "del-btn", function() { delOrder(x.id); });
    r.appendChild(bDel);
    c.appendChild(r);
    list.appendChild(c);
  });
  a.appendChild(list);
  if (adminNote) a.appendChild(h("p", "note", adminNote));
  a.appendChild(btn(t.out, "btn ghost", function() {
    if (unsub) { try { unsub(); } catch (e) {} unsub = null; }
    mode = "shop"; step = 0; render();
  }));
}

$("adminBtn").onclick = function() { mode = mode === "shop" ? "login" : mode; render(); };
drawLang(); render();
</script>
</body>
</html>
