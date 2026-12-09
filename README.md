/* ---------- storage: Firebase Realtime Database + localStorage fallback ---------- */
var DB_URL = 'https://gulzor-coffe-default-rtdb.firebaseio.com';
var pollTimer = null;

function lsGet(){try{return JSON.parse(localStorage.getItem("gc_orders")||"[]")}catch(e){return[]}}
function lsSet(a){try{localStorage.setItem("gc_orders",JSON.stringify(a))}catch(e){}}

function saveOrder(ord){
  var a=lsGet();a.unshift(ord);lsSet(a);
  if(DB_URL){
    fetch(DB_URL.replace(/\/$/,'')+'/orders/'+ord.id+'.json',{
      method:'PUT',
      headers:{'Content-Type':'application/json'},
      body:JSON.stringify(ord)
    }).catch(function(){});
  }
}

function fetchOrders(){
  if(!DB_URL){adminNote=L().local;orders=lsGet();render();return;}
  fetch(DB_URL.replace(/\/$/,'')+'/orders.json')
    .then(function(r){if(!r.ok)throw new Error();return r.json();})
    .then(function(data){
      adminNote='';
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
    fetch(DB_URL.replace(/\/$/,'')+'/orders/'+id+'.json',{
      method:'PATCH',
      headers:{'Content-Type':'application/json'},
      body:JSON.stringify({status:"done"})
    }).then(fetchOrders).catch(function(){});
  }
}

function delOrder(id){
  orders=orders.filter(function(x){return x.id!==id});render();
  var a=lsGet().filter(function(x){return x.id!==id});lsSet(a);
  if(DB_URL){
    fetch(DB_URL.replace(/\/$/,'')+'/orders/'+id+'.json',{
      method:'DELETE'
    }).then(fetchOrders).catch(function(){});
  }
}
