<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#0a1017">
<title>آنالیکس</title>
<style>
:root{--bg:#0a1017;--s1:#111a24;--s2:#17222f;--ln:#243346;--tx:#e6edf5;--mt:#7f93a8;--up:#26d0a0;--dn:#ff5c75;--ac:#f2b53c}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;background:var(--bg);color:var(--tx);font:14px/1.7 Vazirmatn,Tahoma,"Segoe UI",sans-serif;padding-bottom:84px}
header{position:sticky;top:0;z-index:5;background:rgba(10,16,23,.96);border-bottom:1px solid var(--ln);padding:10px 14px;display:flex;align-items:center;justify-content:space-between}
.logo{display:flex;align-items:center;font-size:20px;font-weight:700;letter-spacing:0}
.logo svg{margin-left:8px}
.st{font-size:12px;color:var(--mt);display:flex;align-items:center}
.dot{width:8px;height:8px;border-radius:50%;background:var(--up);margin-left:6px;-webkit-animation:p 2s infinite;animation:p 2s infinite}
.dot.off{background:var(--dn);-webkit-animation:none;animation:none}
@keyframes p{50%{opacity:.35}}
.wrap{padding:14px;max-width:720px;margin:0 auto}
.sec{display:none}.sec.on{display:block}
.card{background:var(--s1);border:1px solid var(--ln);border-radius:14px;padding:14px;margin-bottom:12px}
.hero{border-top:3px solid var(--ac)}
.lbl{color:var(--mt);font-size:12px}
.big{font-size:38px;font-weight:700;direction:ltr;text-align:right;line-height:1.3;transition:color .4s}
.big small{font-size:14px;color:var(--mt);font-weight:400;margin-right:6px}
.up{color:var(--up)}.dn{color:var(--dn)}
.row{display:flex;justify-content:space-between;align-items:center}
.g2{display:grid;grid-template-columns:1fr 1fr;grid-gap:10px}
.g3{display:grid;grid-template-columns:1fr 1fr 1fr;grid-gap:8px}
.mini{background:var(--s2);border-radius:10px;padding:10px}
.mini b{display:block;direction:ltr;text-align:right;font-size:15px}
.tabs{display:flex;margin-bottom:8px}
.tabs button{flex:1;margin-left:6px;padding:6px 0;border:1px solid var(--ln);background:transparent;color:var(--mt);border-radius:8px;font:inherit;font-size:12px}
.tabs button:last-child{margin-left:0}
.tabs button.on{background:var(--ac);color:#1a1300;border-color:var(--ac);font-weight:700}
canvas{display:block;width:100%;direction:ltr}
#cinfo{font-size:11px;color:var(--mt);direction:ltr;text-align:left;min-height:18px}
label{display:block;margin:10px 0 4px;font-size:12px;color:var(--mt)}
input,select,textarea{width:100%;background:var(--s2);border:1px solid var(--ln);color:var(--tx);border-radius:10px;padding:11px;font:inherit;outline:none}
input:focus,select:focus,textarea:focus{border-color:var(--ac)}
input.l{direction:ltr;text-align:left}
.btn{display:block;width:100%;margin-top:12px;padding:12px;border:0;border-radius:10px;background:var(--ac);color:#1a1300;font:inherit;font-weight:700}
.btn.sec2{background:var(--s2);color:var(--tx);border:1px solid var(--ln)}
.k{background:var(--s2);border-radius:10px;padding:10px}
.k b{display:block;direction:ltr;text-align:right;font-size:16px}
.al{display:flex;justify-content:space-between;align-items:center;padding:10px 0;border-bottom:1px solid var(--ln)}
.al:last-child{border:0}
.al button{background:none;border:0;color:var(--dn);font-size:18px;padding:4px 10px}
.tag{font-size:11px;padding:2px 8px;border-radius:20px;background:var(--s2);color:var(--mt)}
.tag.hit{background:var(--ac);color:#1a1300}
#chat{max-height:46vh;overflow-y:auto;margin-bottom:8px}
.m{padding:9px 12px;border-radius:12px;margin:6px 0;white-space:pre-wrap;word-wrap:break-word;max-width:92%}
.m.u{background:var(--s2);margin-right:0;margin-left:auto}
.m.a{background:#14283a;border:1px solid var(--ln)}
nav{position:fixed;bottom:0;left:0;right:0;z-index:6;background:#0d151e;border-top:1px solid var(--ln);display:flex;padding-bottom:env(safe-area-inset-bottom,0)}
nav button{flex:1;background:none;border:0;color:var(--mt);padding:9px 0 8px;font:inherit;font-size:11px}
nav button svg{display:block;margin:0 auto 2px}
nav button.on{color:var(--ac)}
#ban{display:none;position:fixed;top:60px;left:12px;right:12px;z-index:9;background:var(--ac);color:#1a1300;padding:12px;border-radius:12px;font-weight:700}
.cr{display:flex;align-items:center;justify-content:space-between;padding:10px 0;border-bottom:1px solid var(--ln)}.cr:last-child{border:0}.cr .s{font-weight:700;font-size:15px}.cr .n{direction:ltr;text-align:right;font-size:14px}.cr .t{font-size:11px;color:var(--mt)}.cr button{margin-right:10px;background:var(--s2);border:1px solid var(--ln);color:var(--ac);border-radius:8px;padding:6px 10px;font:inherit;font-size:12px}
.cr{cursor:pointer}.cr .n small{font-size:10px;color:var(--mt)}
.pc{display:inline-block;font-size:11px;direction:ltr;margin-right:8px}.pc:not(.up):not(.dn){color:var(--mt)}
.chip{background:var(--s2);border:1px solid var(--ln);color:var(--ac);border-radius:8px;padding:5px 9px;font:inherit;font-size:12px;margin-right:6px}
#lk{display:none;position:fixed;top:0;left:0;right:0;bottom:0;z-index:99;background:var(--bg);align-items:center;justify-content:center;flex-direction:column;padding:30px}
nav button{font-size:10px}
.coin-row{display:flex;align-items:center;padding:10px 0;border-bottom:1px solid var(--ln);cursor:pointer}.coin-row:last-child{border:0}
.coin-ic{width:38px;height:38px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:700;color:#fff;margin-left:10px;flex:none;position:relative;overflow:hidden}
.coin-ic img{position:absolute;top:0;left:0;width:100%;height:100%;object-fit:cover}
.ci{flex:1;min-width:0}.coin-name{font-weight:700;font-size:14px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}.coin-sym{font-size:11px;color:var(--mt);direction:ltr;text-align:right}
.coin-spark{width:44px;height:20px;margin:0 8px;flex:none}
.coin-price{text-align:left;flex:none;min-width:104px}.coin-price b{direction:ltr;display:block;font-size:14px}.coin-price .tm{font-size:10px;color:var(--mt)}
.chg{font-size:12px;direction:ltr;text-align:left}.h1{font-size:10px;direction:ltr;text-align:left}
.skel{height:38px;border-radius:10px;background:var(--s2);margin:10px 0;opacity:.6}
.note{font-size:12px;color:var(--mt);margin-top:8px}
</style>
</head>
<body>
<header>
 <div class="logo"><svg width="26" height="26" viewBox="0 0 26 26"><rect x="3" y="9" width="4" height="10" rx="1" fill="#26d0a0"/><rect x="11" y="4" width="4" height="15" rx="1" fill="#f2b53c"/><rect x="19" y="11" width="4" height="9" rx="1" fill="#ff5c75"/></svg>آنالیکس</div>
 <div class="st"><span class="dot off" id="dot"></span><span id="stt">در حال اتصال…</span><button id="lkb" class="chip" style="margin-right:10px">🔒 قفل</button></div>
</header>
<div id="ban" onclick="this.style.display='none'"></div>
<div class="wrap">

<div class="sec on" id="s-mk">
 <div class="card hero">
  <div class="row"><span class="lbl">دلار (تتر) به تومان</span><span id="chg" class="lbl">—</span></div>
  <div class="big" id="pr">—<small>تومان</small></div>
  <div class="note" id="errn"></div><div class="note" id="dbg" style="display:none;white-space:pre-wrap;direction:ltr;text-align:left"></div>
  <div class="g2" style="margin-top:10px">
   <div class="mini"><span class="lbl">کمترین امروز</span><b id="lo">—</b></div>
   <div class="mini"><span class="lbl">بیشترین امروز</span><b id="hi">—</b></div>
  </div>
 </div>
 <div class="card" id="cvc">
  <div class="row" style="margin-bottom:8px"><b id="ctitle">تتر (دلار) / تومان</b><span><button class="chip" id="cana">تحلیل</button><button class="chip" id="cdemo">معامله دمو</button><button class="chip" id="cback">دلار</button></span></div>
  <div class="tabs" id="tfs"><button data-v="15">۱۵ دقیقه</button><button data-v="60">۱ ساعت</button><button data-v="240">۴ ساعت</button><button data-v="D">روزانه</button></div>
  <div class="tabs" id="mds"><button data-v="0">قیمت دلار (تومان)</button><button data-v="1">ارزش ۱۰۰۰ تومان (دلار)</button></div>
  <div id="tvw" style="display:none;height:430px;border-radius:10px;overflow:hidden"></div>
  <canvas id="cv"></canvas>
  <div id="cinfo">برای دیدن جزئیات هر کندل، روی چارت بکشید</div>
 </div>
 <div class="card">
  <div class="row"><b>بازار ارزهای دیجیتال</b><span class="lbl" id="ccount"></span></div>
  <input id="csr" type="text" placeholder="جستجوی ارز، مثلا BTC" style="margin-top:8px;direction:ltr;text-align:left">
  <button class="btn sec2" id="amk" style="margin-top:8px">تحلیل کلی بازار با هوش مصنوعی</button>
  <div id="coins" style="margin-top:6px"></div>
 </div>
</div>

<div class="sec" id="s-al">
 <div class="card">
  <b>هشدار قیمت</b>
  <label>ارز</label><select id="ak"></select>
  <label>وقتی قیمت</label><select id="ad"><option value="up">بالاتر یا مساوی شد</option><option value="dn">پایین‌تر یا مساوی شد</option></select>
  <label>این عدد</label><input class="l" id="ap" type="text" inputmode="decimal" placeholder="مثلا 100000">
  <button class="btn" id="aadd">افزودن هشدار</button>
  <button class="btn sec2" id="anot">فعال‌سازی اعلان مرورگر</button>
  <div class="note">هشدار فقط وقتی کار می‌کند که آنالیکس در مرورگر باز باشد. با رسیدن قیمت، صدا و لرزش و پیام نمایش داده می‌شود.</div>
 </div>
 <div class="card" id="alist"></div>
</div>

<div class="sec" id="s-rk">
 <div class="card">
  <b>ماشین حساب ریسک</b>
  <label>سرمایه</label><input class="l" id="rc" type="text" inputmode="decimal" placeholder="مثلا 1000">
  <div class="g2">
   <div><label>نقطه ورود</label><input class="l" id="re" type="text" inputmode="decimal"></div>
   <div><label>حد ضرر</label><input class="l" id="rs" type="text" inputmode="decimal"></div>
   <div><label>حد سود</label><input class="l" id="rt" type="text" inputmode="decimal"></div>
   <div><label>ریسک مجاز (درصد)</label><input class="l" id="rp" type="text" inputmode="decimal" placeholder="1"></div>
  </div>
  <label>حجم معامله (اختیاری، به واحد دارایی)</label><input class="l" id="rz" type="text" inputmode="decimal" placeholder="خالی بگذارید تا حجم مناسب محاسبه شود">
 </div>
 <div class="card"><div class="g2" id="rout"><div class="note">اعداد را وارد کنید.</div></div><div class="note" id="rnote"></div></div>
</div>

<div class="sec" id="s-ai">
 <div class="card">
  <div id="chat"></div>
  <textarea id="aq" rows="2" placeholder="سوال یا درخواست تحلیل…"></textarea>
  <div class="g2"><button class="btn" id="asend">ارسال</button><button class="btn sec2" id="aana">تحلیل دلار</button></div>
  <div class="note" id="aerr"></div>
 </div>
</div>

<div class="sec" id="s-dm">
 <div class="card" id="dsetup"><b>حساب دمو</b><div class="note">موجودی اولیه (به دلار/تتر) را خودتان تعیین کنید. معاملات آزمایشی هستند و با قیمت زنده ثبت می‌شوند.</div><label>موجودی اولیه</label><input class="l" id="dst" type="text" inputmode="decimal" placeholder="مثلا 1000"><button class="btn" id="dgo">شروع حساب دمو</button></div>
 <div id="dmain" style="display:none">
  <div class="card"><div class="g2"><div class="k"><span class="lbl">موجودی نقد</span><b id="dcash"></b></div><div class="k"><span class="lbl">ارزش کل</span><b id="dtot"></b></div><div class="k"><span class="lbl">سود / زیان</span><b id="dpl"></b></div><div class="k"><span class="lbl">معادل تومان</span><b id="dtm"></b></div></div></div>
  <div class="card"><b>معامله</b><label>ارز</label><select id="dsym"></select>
   <div class="tabs" id="dsd" style="margin-top:10px"><button data-v="b" class="on">خرید</button><button data-v="s">فروش</button></div>
   <div class="note" id="dpx"></div>
   <label id="dlb">مبلغ خرید (تتر)</label><input class="l" id="damt" type="text" inputmode="decimal">
   <div class="tabs" id="dpc" style="margin-top:8px"><button data-v="25">۲۵٪</button><button data-v="50">۵۰٪</button><button data-v="75">۷۵٪</button><button data-v="100">همه</button></div>
   <div class="note" id="dest"></div><button class="btn" id="dex">ثبت معامله</button></div>
  <div class="card"><b>دارایی‌ها</b><div id="dh"></div></div>
  <div class="card"><b>رسید معاملات</b><div id="dr"></div><button class="btn sec2" id="drs">ریست حساب دمو</button></div>
 </div>
</div>
<div class="sec" id="s-st">
 <div class="card">
  <b>اتصال هوش مصنوعی</b>
  <label>آدرس API (سازگار با OpenAI)</label><input class="l" id="ub" type="text" placeholder="https://.../v1">
  <label>کلید API</label><input class="l" id="uk" type="password" placeholder="sk-…">
  <label>نام مدل</label><input class="l" id="um" type="text" placeholder="gpt-4o-mini">
  <button class="btn" id="usv">ذخیره</button>
  <div class="note">همه تنظیمات، هشدارها، گفتگو و ورودی‌ها در حافظه مرورگر همین گوشی ذخیره می‌شوند.</div>
 </div>
 <div class="card"><b>رمز ورود به برنامه</b>
  <label>رمز فعلی (اگر دارید)</label><input class="l" id="opw" type="password">
  <label>رمز جدید</label><input class="l" id="npw" type="password">
  <button class="btn" id="spw">تنظیم / تغییر رمز</button><button class="btn sec2" id="rpw">حذف رمز</button>
  <div class="note">این قفل جلوی باز شدن برنامه روی همین گوشی را می‌گیرد. رمز قابل بازیابی نیست؛ اگر فراموش شد، فقط پاک کردن اطلاعات سایت در مرورگر کمک می‌کند.</div></div>
 <div class="card"><button class="btn sec2" id="uclr" style="margin:0">پاک کردن گفتگوی هوش مصنوعی</button><button class="btn sec2" id="uall">پاک کردن کل حافظه</button></div>
</div>

</div>
<div id="lk"><div class="logo" style="font-size:28px;margin-bottom:18px">آنالیکس</div><input class="l" id="lpw" type="password" placeholder="رمز ورود" style="max-width:280px"><button class="btn" id="lgo" style="max-width:280px">ورود</button><div class="dn" id="lerr" style="margin-top:10px"></div></div>
<nav id="nav">
 <button data-t="mk" class="on"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 17l5-6 4 3 8-9"/></svg>بازار</button>
 <button data-t="al"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 9a6 6 0 0112 0c0 6 2 7 2 7H4s2-1 2-7M10 20h4"/></svg>هشدار</button>
 <button data-t="rk"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 3l9 16H3zM12 10v4M12 17v.5"/></svg>ریسک</button>
 <button data-t="ai"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 5h16v11H9l-5 4z"/></svg>هوش مصنوعی</button>
 <button data-t="dm"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2v20M17 6H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6"/></svg>دمو</button>
 <button data-t="st"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="3"/><path d="M12 2v3M12 19v3M2 12h3M19 12h3M5 5l2 2M17 17l2 2M19 5l-2 2M7 17l-2 2"/></svg>تنظیمات</button>
</nav>

<script src="https://s3.tradingview.com/tv.js"></script>
<script>
var $=function(i){return document.getElementById(i)};
var mem={};
function ld(k,d){try{var v=localStorage.getItem('ax_'+k);if(v!==null)return JSON.parse(v)}catch(e){}return mem[k]!==undefined?mem[k]:d}
function sv(k,v){mem[k]=v;try{localStorage.setItem('ax_'+k,JSON.stringify(v))}catch(e){}}
function num(s){s=String(s||'').replace(/[٠-٩]/g,function(d){return d.charCodeAt(0)-1632}).replace(/[۰-۹]/g,function(d){return d.charCodeAt(0)-1776}).replace(/[,٬\s]/g,'').replace('٫','.');var n=parseFloat(s);return isNaN(n)?0:n}
function fa(n,d){if(!isFinite(n))return'—';return Number(n).toLocaleString('en-US',{maximumFractionDigits:d===undefined?0:d})}
function req(u,cb,o){o=o||{};var x=new XMLHttpRequest();x.open(o.m||'GET',u,true);x.timeout=o.t||15000;var h=o.h||{};for(var k in h)x.setRequestHeader(k,h[k]);
 x.onload=function(){var d=null;try{d=JSON.parse(x.responseText)}catch(e){}if(x.status>=200&&x.status<300)cb(null,d);else cb({status:x.status,data:d})};
 x.onerror=x.ontimeout=function(){cb({status:0})};x.send(o.b||null)}

/* tabs */
var navb=$('nav').getElementsByTagName('button');
function go(t){var s=document.getElementsByClassName('sec'),i;for(i=0;i<s.length;i++)s[i].className='sec'+(s[i].id==='s-'+t?' on':'');
 for(i=0;i<navb.length;i++)navb[i].className=navb[i].getAttribute('data-t')===t?'on':'';sv('tab',t);if(t==='mk')draw();if(t==='ai')scrollChat();if(t==='dm')dupd()}
for(var i=0;i<navb.length;i++)navb[i].onclick=function(){go(this.getAttribute('data-t'))};

/* market */
var NB='https://apiv2.nobitex.ir',WX='https://api.wallex.ir/v1',BN='https://api.binance.com/api/v3',CG='https://api.coingecko.com/api/v3';
var SRC='',CUR='usdt',P={usdt:1},Q={},H={},ROWS=[],AS={usd:'دلار (تومان)'},last=0,filled=0,DBG={},CNT=0,busyS=0,LT=null,tc=0,hc=0,BV=null;
var CRYPTO=[{v:"BTCUSDT",l:"بیت‌کوین",c1:"#F7931A",c2:"#FFB74D",ic:"₿",cg:"bitcoin",cc:"btc"},
{v:"USDTUSDT",l:"تتر",c1:"#26A17B",c2:"#6FCF97",ic:"₮",cg:"tether",cc:"usdt",noBinance:true},
{v:"ETHUSDT",l:"اتریوم",c1:"#627EEA",c2:"#8FA3FF",ic:"Ξ",cg:"ethereum",cc:"eth"},
{v:"BNBUSDT",l:"بایننس کوین",c1:"#F3BA2F",c2:"#FFD866",ic:"B",cg:"binancecoin",cc:"bnb"},
{v:"SOLUSDT",l:"سولانا",c1:"#14F195",c2:"#7CFFC4",ic:"S",cg:"solana",cc:"sol"},
{v:"XRPUSDT",l:"ریپل",c1:"#7fa6b3",c2:"#c7dee6",ic:"X",cg:"ripple",cc:"xrp"},
{v:"DOGEUSDT",l:"دوج‌کوین",c1:"#C2A633",c2:"#E4C766",ic:"D",cg:"dogecoin",cc:"doge"},
{v:"ADAUSDT",l:"کاردانو",c1:"#3468d1",c2:"#7ea6ee",ic:"A",cg:"cardano",cc:"ada"},
{v:"TONUSDT",l:"تون‌کوین",c1:"#37a1e6",c2:"#8cd1ff",ic:"T",cg:"the-open-network",cc:"ton"},
{v:"AVAXUSDT",l:"اولانچ",c1:"#E84142",c2:"#ff8a8a",ic:"A",cg:"avalanche-2",cc:"avax"},
{v:"LTCUSDT",l:"لایت‌کوین",c1:"#8a94a6",c2:"#c6ccd6",ic:"L",cg:"litecoin",cc:"ltc"},
{v:"TRXUSDT",l:"ترون",c1:"#e6392e",c2:"#ff8078",ic:"T",cg:"tron",cc:"trx"},
{v:"DOTUSDT",l:"پولکادات",c1:"#e6007a",c2:"#ff6fbb",ic:"P",cg:"polkadot",cc:"dot"},
{v:"MATICUSDT",l:"پالیگان",c1:"#8247E5",c2:"#b48bff",ic:"M",cg:"matic-network",cc:"matic"},
{v:"SHIBUSDT",l:"شیبا اینو",c1:"#FFA409",c2:"#ffc766",ic:"S",cg:"shiba-inu",cc:"shib"},
{v:"LINKUSDT",l:"چین‌لینک",c1:"#2A5ADA",c2:"#7fa1ff",ic:"L",cg:"chainlink",cc:"link"},
{v:"UNIUSDT",l:"یونی‌سواپ",c1:"#FF007A",c2:"#ff6fc0",ic:"U",cg:"uniswap",cc:"uni"},
{v:"ATOMUSDT",l:"کازماس",c1:"#2E3148",c2:"#6b7099",ic:"A",cg:"cosmos",cc:"atom"},
{v:"XLMUSDT",l:"استلار",c1:"#14B6E7",c2:"#7fe0ff",ic:"X",cg:"stellar",cc:"xlm"},
{v:"NEARUSDT",l:"نیر",c1:"#00C08B",c2:"#6fffd6",ic:"N",cg:"near",cc:"near"},
{v:"APTUSDT",l:"اپتوس",c1:"#2ED9A6",c2:"#8ff5d9",ic:"A",cg:"aptos",cc:"apt"},
{v:"ARBUSDT",l:"آربیتروم",c1:"#28A0F0",c2:"#8ed4ff",ic:"A",cg:"arbitrum",cc:"arb"},
{v:"OPUSDT",l:"اپتیمیزم",c1:"#FF0420",c2:"#ff7d8a",ic:"O",cg:"optimism",cc:"op"},
{v:"ICPUSDT",l:"اینترنت کامپیوتر",c1:"#5A2FE0",c2:"#a48bff",ic:"I",cg:"internet-computer",cc:"icp"},
{v:"FILUSDT",l:"فایل‌کوین",c1:"#0090FF",c2:"#7dc4ff",ic:"F",cg:"filecoin",cc:"fil"},
{v:"ETCUSDT",l:"اتریوم کلاسیک",c1:"#328332",c2:"#7fc97f",ic:"E",cg:"ethereum-classic",cc:"etc"},
{v:"BCHUSDT",l:"بیت‌کوین کش",c1:"#8DC351",c2:"#c3e79c",ic:"B",cg:"bitcoin-cash",cc:"bch"},
{v:"PEPEUSDT",l:"پپه",c1:"#4CAF50",c2:"#a5e0a7",ic:"P",cg:"pepe",cc:"pepe"},
{v:"SUIUSDT",l:"سویی",c1:"#4DA2FF",c2:"#9dcbff",ic:"S",cg:"sui",cc:"sui"},
{v:"INJUSDT",l:"اینجکتیو",c1:"#00D2FF",c2:"#8beeff",ic:"I",cg:"injective-protocol",cc:"inj"},
{v:"AAVEUSDT",l:"آوه",c1:"#B6509E",c2:"#e79fd4",ic:"A",cg:"aave",cc:"aave"},
{v:"ALGOUSDT",l:"الگورند",c1:"#000000",c2:"#666",ic:"A",cg:"algorand",cc:"algo"},
{v:"EGLDUSDT",l:"مولتیورس‌ایکس",c1:"#1B46C2",c2:"#7d9bff",ic:"E",cg:"elrond-erd-2",cc:"egld"},
{v:"FTMUSDT",l:"فانتوم",c1:"#1969FF",c2:"#7da8ff",ic:"F",cg:"fantom",cc:"ftm"},
{v:"SANDUSDT",l:"سندباکس",c1:"#00ADEF",c2:"#7fdcff",ic:"S",cg:"the-sandbox",cc:"sand"},
{v:"AXSUSDT",l:"اکسی اینفینیتی",c1:"#0055D5",c2:"#7ba6ff",ic:"A",cg:"axie-infinity",cc:"axs"},
{v:"GALAUSDT",l:"گالا",c1:"#1A1A2E",c2:"#5a5a7a",ic:"G",cg:"gala",cc:"gala"},
{v:"THETAUSDT",l:"تتا",c1:"#2AB8E6",c2:"#8fe3ff",ic:"T",cg:"theta-token",cc:"theta"},
{v:"EOSUSDT",l:"ایاس",c1:"#000000",c2:"#666",ic:"E",cg:"eos",cc:"eos"},
{v:"XTZUSDT",l:"تزوس",c1:"#2C7DF7",c2:"#8cb4ff",ic:"X",cg:"tezos",cc:"xtz"},
{v:"CHZUSDT",l:"چیلیز",c1:"#CD0124",c2:"#ff6f8a",ic:"C",cg:"chiliz",cc:"chz"},
{v:"ENJUSDT",l:"انجین‌کوین",c1:"#624DBF",c2:"#a394e6",ic:"E",cg:"enjincoin",cc:"enj"},
{v:"CRVUSDT",l:"کرو",c1:"#8B3FE8",c2:"#c79bff",ic:"C",cg:"curve-dao-token",cc:"crv"},
{v:"MKRUSDT",l:"میکر",c1:"#1AAB9B",c2:"#7fe0d2",ic:"M",cg:"maker",cc:"mkr"},
{v:"COMPUSDT",l:"کامپاند",c1:"#00D395",c2:"#7fffcf",ic:"C",cg:"compound-governance-token",cc:"comp"},
{v:"SNXUSDT",l:"سینتتیکس",c1:"#00D1FF",c2:"#8ff0ff",ic:"S",cg:"synthetix-network-token",cc:"snx"},
{v:"ZECUSDT",l:"زی‌کش",c1:"#F4B728",c2:"#ffd98a",ic:"Z",cg:"zcash",cc:"zec"},
{v:"DASHUSDT",l:"دش",c1:"#008CE7",c2:"#7fc4ff",ic:"D",cg:"dash",cc:"dash"},
{v:"WAVESUSDT",l:"ویوز",c1:"#0155FF",c2:"#7da3ff",ic:"W",cg:"waves",cc:"waves"},
{v:"KSMUSDT",l:"کوساما",c1:"#000000",c2:"#666",ic:"K",cg:"kusama",cc:"ksm"},
{v:"RUNEUSDT",l:"تورچین",c1:"#33FF99",c2:"#9fffce",ic:"R",cg:"thorchain",cc:"rune"},
{v:"GRTUSDT",l:"گراف",c1:"#6747ED",c2:"#a999ff",ic:"G",cg:"the-graph",cc:"grt"},
{v:"1INCHUSDT",l:"وان‌اینچ",c1:"#dd3b2c",c2:"#ff8a7c",ic:"1",cg:"1inch",cc:"1inch"},
{v:"BATUSDT",l:"بیسیک اتنشن",c1:"#FF4724",c2:"#ff9b8a",ic:"B",cg:"basic-attention-token",cc:"bat"},
{v:"ZILUSDT",l:"زیلیکا",c1:"#49C1BF",c2:"#9ce6e4",ic:"Z",cg:"zilliqa",cc:"zil"},
{v:"IOTAUSDT",l:"یوتا",c1:"#131F37",c2:"#5a6b8f",ic:"I",cg:"iota",cc:"iota"},
{v:"NEOUSDT",l:"نئو",c1:"#00A344",c2:"#7fda9f",ic:"N",cg:"neo",cc:"neo"},
{v:"QTUMUSDT",l:"کوانتوم",c1:"#2E9AD0",c2:"#8ccdec",ic:"Q",cg:"qtum",cc:"qtum"},
{v:"ONTUSDT",l:"آنتولوژی",c1:"#32A4BE",c2:"#8fe0f2",ic:"O",cg:"ontology",cc:"ont"},
{v:"HBARUSDT",l:"هدرا",c1:"#000000",c2:"#666",ic:"H",cg:"hedera-hashgraph",cc:"hbar"},
{v:"FLOWUSDT",l:"فلو",c1:"#00EF8B",c2:"#8affce",ic:"F",cg:"flow",cc:"flow"},
{v:"CAKEUSDT",l:"پنکیک‌سواپ",c1:"#D1884F",c2:"#f0c49c",ic:"C",cg:"pancakeswap-token",cc:"cake"},
{v:"ROSEUSDT",l:"اوسیس",c1:"#0092F6",c2:"#7fcaff",ic:"R",cg:"oasis-network",cc:"rose"},
{v:"GMTUSDT",l:"استپ‌ان",c1:"#0AE29F",c2:"#8ffcdc",ic:"G",cg:"stepn",cc:"gmt"},
{v:"APEUSDT",l:"ایپ‌کوین",c1:"#0054FA",c2:"#7fa7ff",ic:"A",cg:"apecoin",cc:"ape"},
{v:"DYDXUSDT",l:"دوای‌دکس",c1:"#6966FF",c2:"#b0aeff",ic:"D",cg:"dydx",cc:"dydx"},
{v:"LDOUSDT",l:"لیدو",c1:"#F69988",c2:"#ffc9bf",ic:"L",cg:"lido-dao",cc:"ldo"},
{v:"SEIUSDT",l:"سی",c1:"#8B1E3F",c2:"#d07b96",ic:"S",cg:"sei-network",cc:"sei"},
{v:"TIAUSDT",l:"سلستیا",c1:"#7B2BF9",c2:"#bd8fff",ic:"T",cg:"celestia",cc:"tia"},
{v:"WLDUSDT",l:"ورلدکوین",c1:"#000000",c2:"#666",ic:"W",cg:"worldcoin-wld",cc:"wld"},
{v:"RNDRUSDT",l:"رندر",c1:"#E63946",c2:"#ff8f97",ic:"R",cg:"render-token",cc:"rndr"},
{v:"PYTHUSDT",l:"پایت",c1:"#E6DAFE",c2:"#f5eeff",ic:"P",cg:"pyth-network",cc:"pyth"},
{v:"JUPUSDT",l:"جوپیتر",c1:"#4AC8F4",c2:"#9fe6ff",ic:"J",cg:"jupiter-exchange-solana",cc:"jup"},
{v:"STXUSDT",l:"استکس",c1:"#5546FF",c2:"#a49eff",ic:"S",cg:"blockstack",cc:"stx"},
{v:"IMXUSDT",l:"ایمیوتیبل ایکس",c1:"#17B5CB",c2:"#8fe6f2",ic:"I",cg:"immutable-x",cc:"imx"},
{v:"MINAUSDT",l:"ماینا",c1:"#F26430",c2:"#ffab8a",ic:"M",cg:"mina-protocol",cc:"mina"},
{v:"KAVAUSDT",l:"کاوا",c1:"#FF564F",c2:"#ffa29d",ic:"K",cg:"kava",cc:"kava"},
{v:"CFXUSDT",l:"کانفلاکس",c1:"#4A90D9",c2:"#9ec4ec",ic:"C",cg:"conflux-token",cc:"cfx"},
{v:"ANKRUSDT",l:"انکر",c1:"#2E7CF6",c2:"#8fb8ff",ic:"A",cg:"ankr",cc:"ankr"},
{v:"FETUSDT",l:"فچ.ای‌آی",c1:"#6E3AFF",c2:"#b39dff",ic:"F",cg:"fetch-ai",cc:"fet"},];
var VM={},CM={};for(var ci=0;ci<CRYPTO.length;ci++){VM[CRYPTO[ci].v]=CRYPTO[ci];CM[CRYPTO[ci].cc]=CRYPTO[ci]}
function nm(k){return AS[k]||k.toUpperCase()}
function pf(p){return fa(p,p>=100?2:p>=1?4:p>=0.01?6:8)}
function dbg(k,v){DBG[k]=v;var t=[],x;for(x in DBG)t.push(x+' → '+DBG[x]);$('dbg').textContent=t.join('\n')}
function toRow(c,p,ch){return{s:c.cc,v:c.v,l:c.l,c1:c.c1,c2:c.c2,ic:c.ic,cc:c.cc,p:p,c:ch,t:0}}
/* نرخ تومان: نوبیتکس، در صورت خطا والکس */
function getToman(cb){req(NB+'/market/stats?srcCurrency=usdt&dstCurrency=rls',function(e,d){var u=!e&&d&&d.stats&&d.stats['usdt-rls'];
 if(u&&+u.latest){dbg('toman','نوبیتکس');return cb({p:u.latest/10,c:parseFloat(u.dayChange)||0,hi:u.dayHigh/10,lo:u.dayLow/10,src:'nb'})}
 req(WX+'/markets',function(e2,d2){var m=!e2&&d2&&d2.result&&d2.result.symbols&&d2.result.symbols.USDTTMN,t=m&&m.stats;
  if(t&&+t.lastPrice){dbg('toman','والکس');return cb({p:+t.lastPrice,c:parseFloat(t['24h_ch'])||0,hi:+t['24h_highPrice'],lo:+t['24h_lowPrice'],src:'wx'})}
  dbg('toman','خطا نوبیتکس '+(e?e.status:'؟')+' / والکس '+(e2?e2.status:'؟'));cb(null)},{t:12000})},{t:12000})}
/* قیمت ارزها: بایننس، سپس کوین‌گکو (آخرین راه: نوبیتکس) */
function binList(){var o=[],i;for(i=0;i<CRYPTO.length;i++)if(!CRYPTO[i].noBinance)o.push(CRYPTO[i].v);return o}
function binGet(l,out,cb){req(BN+'/ticker/24hr?symbols='+encodeURIComponent(JSON.stringify(l)),function(e,d){
 if(!e&&d&&d.length!==undefined){for(var i=0;i<d.length;i++)out[d[i].symbol]=d[i];return cb()}
 if(e&&e.status!==400)return cb(e);if(l.length<2||++CNT>40)return cb();
 var h=Math.ceil(l.length/2);binGet(l.slice(0,h),out,function(x){if(x)return cb(x);binGet(l.slice(h),out,cb)})},{t:12000})}
function cgGet(cs,cb){var ids=[],i;for(i=0;i<cs.length;i++)ids.push(cs[i].cg);
 req(CG+'/simple/price?ids='+ids.join(',')+'&vs_currencies=usd&include_24hr_change=true',function(e,d){dbg('coingecko',e?'خطا '+e.status:'ok');cb(!e&&d?d:null)},{t:12000})}
function nbCall(l,dst,cb){if(++CNT>60)return cb({status:0});var q='srcCurrency='+l.join(',')+'&dstCurrency='+dst;
 req(NB+'/market/stats?'+q,function(e,d){if(!e&&d&&d.stats)return cb(null,d.stats);if(e&&e.status===0)return cb(e);
  req(NB+'/market/stats',function(e2,d2){if(!e2&&d2&&d2.stats)cb(null,d2.stats);else cb(e2&&e2.status===0?e2:{status:'bad'})},{m:'POST',h:{'Content-Type':'application/x-www-form-urlencoded'},b:q})},{t:12000})}
function nbChunk(l,dst,out,cb){nbCall(l,dst,function(e,s){if(s){for(var k in s)out[k]=s[k];return cb()}if(e.status===0)return cb(e);if(l.length<2)return cb();
 var h=Math.ceil(l.length/2);nbChunk(l.slice(0,h),dst,out,function(x){if(x)return cb(x);nbChunk(l.slice(h),dst,out,cb)})})}
function nbCoins(cb){var l=[],i,out={};CNT=0;for(i=0;i<CRYPTO.length;i++)if(!CRYPTO[i].noBinance)l.push(CRYPTO[i].cc);
 nbChunk(l,'usdt',out,function(e){var rows=[];if(!e)for(i=0;i<CRYPTO.length;i++){var c=CRYPTO[i],a=out[c.cc+'-usdt'];if(a&&+a.latest)rows.push(toRow(c,+a.latest,parseFloat(a.dayChange)||0))}
 dbg('nobitex-coins',e?'خطا '+e.status:rows.length+' ارز');cb(rows)})}
function getCoinRows(cb){var out={},k;CNT=0;
 binGet(BV||binList(),out,function(e){var got=0;for(k in out)got++;if(got&&!BV){BV=[];for(k in out)BV.push(k)}
  dbg('binance',e?'خطا '+e.status:got+' جفت');
  var miss=[],i;for(i=0;i<CRYPTO.length;i++){var c=CRYPTO[i];if(c.noBinance||!out[c.v])miss.push(c)}
  var go2=function(g){var rows=[],usedG=0,j;
   for(j=0;j<CRYPTO.length;j++){var m=CRYPTO[j],b=out[m.v],x=g&&g[m.cg];
    if(b&&+b.lastPrice)rows.push(toRow(m,+b.lastPrice,+b.priceChangePercent||0));
    else if(x&&x.usd){rows.push(toRow(m,x.usd,x.usd_24h_change||0));usedG=1}
    else if(m.cc==='usdt')rows.push(toRow(m,1,0))}
   var real=0;for(j=0;j<rows.length;j++)if(rows[j].s!=='usdt')real++;
   if(real)return cb({rows:rows,src:(got?'Binance':'')+(got&&usedG?' + ':'')+(usedG?'CoinGecko':'')});
   nbCoins(function(r){cb(r.length?{rows:r,src:'نوبیتکس'}:null)})};
  if(miss.length)cgGet(miss,go2);else go2(null)})}
function bin1h(){if(!BV||hc++%4)return;req(BN+'/ticker?windowSize=1h&symbols='+encodeURIComponent(JSON.stringify(BV)),function(e,d){
 if(!e&&d&&d.length!==undefined){for(var i=0;i<d.length;i++){var m=VM[d[i].symbol];if(m)H[m.cc]=+d[i].priceChangePercent}renderCoins()}},{t:12000})}
function fmtT(u){if(!P.usd)return'';var v=u*P.usd;if(v>=1e9)return'≈ '+fa(v/1e9,2)+' میلیارد تومان';if(v>=1e6)return'≈ '+fa(v/1e6,2)+' میلیون تومان';return'≈ '+fa(v,v<100?2:0)+' تومان'}
function spark(seed,up){var x=0,i,pts=[],y=10;for(i=0;i<seed.length;i++)x=(x*31+seed.charCodeAt(i))>>>0;
 var rnd=function(){x=(x*1103515245+12345)>>>0;return(x%1000)/1000};
 for(i=0;i<8;i++){y+=(rnd()-0.45-(up?0.15:-0.15))*8;y=Math.max(2,Math.min(18,y));pts.push((i*6.3)+','+y.toFixed(1))}
 return'<svg class="coin-spark" viewBox="0 0 44 20"><polyline points="'+pts.join(' ')+'" fill="none" stroke="'+(up?'#26d0a0':'#ff5c75')+'" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>'}
function renderCoins(){var q=$('csr').value.replace(/^\s+|\s+$/g,''),Q2=q.toUpperCase(),h='',i;
 if(!ROWS.length){$('coins').innerHTML=busyS||!filled&&!DBG.binance?'<div class="skel"></div><div class="skel"></div><div class="skel"></div><div class="skel"></div>':'<div class="note">دریافت قیمت ارزها ناموفق بود. روی «عدم اتصال» بالای صفحه بزنید تا جزئیات را ببینید.</div>';$('ccount').textContent='';return}
 for(i=0;i<ROWS.length;i++){var r=ROWS[i];if(q&&r.s.toUpperCase().indexOf(Q2)<0&&r.l.indexOf(q)<0)continue;var up=r.c>=0,hh=H[r.s];
  h+='<div class="coin-row" data-s="'+r.s+'"><div class="coin-ic" style="background:linear-gradient(135deg,'+r.c1+','+r.c2+')"><span>'+r.ic+'</span><img src="https://assets.coincap.io/assets/icons/'+r.cc+'@2x.png" onerror="this.style.display=\'none\'"></div>'
   +'<div class="ci"><div class="coin-name">'+r.l+'</div><div class="coin-sym">'+r.s.toUpperCase()+'</div></div>'+spark(r.v,up)
   +'<div class="coin-price"><b>$'+pf(r.p)+'</b><div class="tm">'+fmtT(r.p)+'</div><div class="chg '+(up?'up':'dn')+'">'+(up?'▲':'▼')+' '+fa(Math.abs(r.c),2)+'٪</div>'
   +(hh===undefined?'':'<div class="h1 '+(hh>=0?'up':'dn')+'">۱ساعت '+(hh>=0?'+':'')+fa(hh,2)+'٪</div>')+'</div></div>'}
 $('coins').innerHTML=h||'<div class="note">ارزی پیدا نشد.</div>';$('ccount').textContent=ROWS.length+' ارز'}
function fillSel(){var sel=$('ak'),cur=sel.value,o,i;sel.innerHTML='';o=document.createElement('option');o.value='usd';o.text=AS.usd;sel.appendChild(o);
 for(i=0;i<ROWS.length;i++){if(ROWS[i].s==='usdt')continue;o=document.createElement('option');o.value=ROWS[i].s;o.text=ROWS[i].l+' ('+ROWS[i].s.toUpperCase()+')';sel.appendChild(o)}if(cur)sel.value=cur}
function apply(tom,R,old){var dot=$('dot'),i,rows=R&&(R.rows||R);
 if(tom){if(!old)SRC=tom.src;P.usd=tom.p;var el=$('pr');el.innerHTML=fa(tom.p)+'<small>تومان</small>';el.className='big '+(last&&tom.p!==last?(tom.p>last?'up':'dn'):'');last=tom.p;
  $('chg').innerHTML='<span class="'+(tom.c>=0?'up':'dn')+'">'+(tom.c>=0?'▲ ':'▼ ')+fa(Math.abs(tom.c),2)+'٪ امروز</span>';$('hi').textContent=fa(tom.hi);$('lo').textContent=fa(tom.lo)}
 if(rows&&rows.length){var nf=rows.length!==ROWS.length;ROWS=rows;Q={};for(i=0;i<ROWS.length;i++){var x=ROWS[i];x.t=P.usd?x.p*P.usd:0;Q[x.s]=x;P[x.s]=x.p;if(x.s!=='usdt')AS[x.s]=x.l+' ('+x.s.toUpperCase()+')'}if(nf||!filled){filled=1;fillSel();dfill()}}
 dot.className=old?'dot off':'dot';$('stt').textContent=old?'قیمت ذخیره‌شده (آفلاین)':'زنده · '+(R&&R.src?R.src:'')+(tom?'':' (نرخ تومان ناموفق)');
 $('errn').textContent=tom||old?'':'نرخ دلار به تومان دریافت نشد.';if(!old){$('dbg').style.display=tom&&rows?'none':'block'}
 renderCoins();dupd();if(old)return;checkAlerts();if(!C.length&&!TVON)chart();if(rows)bin1h();
 if(tom&&rows)sv('cache',{tom:tom,rows:rows,t:Date.now()})}
function fail(){$('dot').className='dot off';$('stt').textContent='عدم اتصال';$('errn').textContent='قیمت دریافت نشد. روی «عدم اتصال» بزنید تا جزئیات خطا را ببینید.';$('dbg').style.display='block';renderCoins()}
function stats(){if(busyS)return;busyS=1;var T,R,pend=2,doT=!LT||tc++%4===0;
 function fin(){if(--pend)return;busyS=0;if(T)LT=T;else T=LT;if(!T&&!R)return fail();apply(T,R)}
 if(doT)getToman(function(t){T=t;fin()});else{T=LT;fin()}
 getCoinRows(function(r){R=r;fin()})}
$('stt').onclick=function(){var d=$('dbg');d.style.display=d.style.display==='block'?'none':'block'};
function hsym(s){return s==='usdt'?(SRC==='wx'?'USDTTMN':'USDTIRT'):s.toUpperCase()+'USDT'}
function hu(){return SRC==='wx'?WX+'/udf/history':NB+'/market/udf/history'}
var TVON=false;
function tvShow(s){var box=$('tvw'),m=CM[s],ok=false;TVON=false;
 if(s!=='usdt'&&m&&typeof TradingView!=='undefined'){
  try{box.innerHTML='';new TradingView.widget({autosize:true,symbol:'BINANCE:'+m.v,interval:'60',timezone:'Asia/Tehran',theme:'dark',style:'1',locale:'fa_IR',toolbar_bg:'#111a24',container_id:'tvw',backgroundColor:'#0a1017',
   studies:['MASimple@tv-basicstudies','RSI@tv-basicstudies','MACD@tv-basicstudies','BB@tv-basicstudies','StochasticRSI@tv-basicstudies']});ok=true}catch(e){ok=false}}
 TVON=ok;box.style.display=ok?'block':'none';$('cv').style.display=ok?'none':'block';$('tfs').style.display=ok?'none':'flex';$('mds').style.display=(s==='usdt')?'flex':'none';
 if(!ok)box.innerHTML='';return ok}
function openCoin(s){CUR=s;C=[];K=[];hov=-1;$('ctitle').textContent=s==='usdt'?'تتر (دلار) / تومان':(CM[s]?CM[s].l:s.toUpperCase())+' / دلار';$('cinfo').textContent='';
 var tv=tvShow(s);go('mk');if(!tv){if(s!=='usdt'&&typeof TradingView==='undefined')$('cinfo').textContent='تریدینگ‌ویو لود نشد؛ چارت ساده نمایش داده می‌شود.';chart()}
 try{$('cvc').scrollIntoView()}catch(e){window.scrollTo(0,0)}}
$('coins').onclick=function(e){var n=e.target;while(n&&n!==this){if(n.getAttribute&&n.getAttribute('data-s'))return openCoin(n.getAttribute('data-s'));n=n.parentNode}};
$('csr').oninput=renderCoins;$('cback').onclick=function(){openCoin('usdt')};
$('cdemo').onclick=function(){go('dm');if(CUR!=='usdt'&&Q[CUR]){$('dsym').value=CUR;dlab()}};
function anaGo(){if(!C.length){banner('داده چارت برای تحلیل دریافت نشد');return}go('ai');var s=[],n=Math.max(0,C.length-24),i,f=dec();for(i=n;i<C.length;i++)s.push(+C[i][4].toFixed(f));
 ask('تحلیل '+(CUR==='usdt'?'دلار (تتر) به تومان':CUR.toUpperCase()+' به دلار')+': قیمت پایانی کندل‌ها (بازه '+tf+'، قدیمی به جدید): '+s.join(', ')+'. روند، حمایت و مقاومت و سناریوی خرید و فروش را کوتاه بگو.')}
$('cana').onclick=function(){if(C.length)anaGo();else chart(anaGo)};
$('amk').onclick=function(){if(!ROWS.length)return;var a=ROWS.slice().sort(function(x,y){return Math.abs(y.c)-Math.abs(x.c)}),s=[],i;for(i=0;i<a.length&&i<40;i++)s.push(a[i].s.toUpperCase()+' '+pf(a[i].p)+'$ '+fa(a[i].c,1)+'%');go('ai');
 ask('وضعیت کلی بازار کریپتو (دلار و تغییر ۲۴ ساعته): '+s.join(' | ')+'. دلار '+fa(P.usd)+' تومان. حال کلی بازار، قوی‌ترین و ضعیف‌ترین ارزها و ریسک‌ها را خلاصه تحلیل کن.')};

/* chart */
var TF={'15':[15,172800],'60':[60,604800],'240':[240,2592000],'D':['D',15552000]};
var tf=ld('tf','60'),inv=ld('inv',0),C=[],K=[],hov=-1,CW=1;
function mark(id,v){var b=$(id).getElementsByTagName('button');for(var i=0;i<b.length;i++)b[i].className=b[i].getAttribute('data-v')===String(v)?'on':''}
function dec(){var l=K.length?K[K.length-1][4]:1;return CUR==='usdt'?(inv?3:0):(l<0.01?8:l<1?6:l<100?4:2)}
var KI={'15':'15m','60':'1h','240':'4h','D':'1d'};
var CBK=null;
function setC(R){C=R.slice(-90);hov=-1;if(!TVON)$('cinfo').textContent='';draw();if(CBK){var f=CBK;CBK=null;f()}}
function chart(cb){CBK=cb||null;var s=CUR,n=Math.floor(Date.now()/1000),m=Q[s];if(!TVON)$('cinfo').textContent='در حال بارگذاری چارت…';
 function udf(){req(hu()+'?symbol='+hsym(s)+'&resolution='+TF[tf][0]+'&from='+(n-TF[tf][1])+'&to='+n,function(e,d){if(s!==CUR)return;
  if(e||!d||d.s!=='ok'||!d.t||!d.t.length){if(!TVON)$('cinfo').textContent='چارت بارگذاری نشد، دوباره تلاش می‌شود';CBK=null;dbg('chart',e?'خطا '+e.status:String(d&&d.s));return}
  var sc=(s==='usdt'&&SRC!=='wx')?10:1,i,R=[];for(i=0;i<d.t.length;i++)R.push([d.t[i],d.o[i]/sc,d.h[i]/sc,d.l[i]/sc,d.c[i]/sc]);setC(R)},{t:15000})}
 if(s==='usdt'||!m||!BV||BV.indexOf(m.v)<0)return udf();
 req(BN+'/klines?symbol='+m.v+'&interval='+KI[tf]+'&limit=90',function(e,d){if(s!==CUR)return;
  if(!e&&d&&d.length){var R=[],i;for(i=0;i<d.length;i++)R.push([d[i][0]/1000,+d[i][1],+d[i][2],+d[i][3],+d[i][4]]);return setC(R)}udf()},{t:12000})}
function draw(){var cv=$('cv'),w=cv.parentNode.clientWidth,h=240,r=window.devicePixelRatio||1;if(!w||!C.length)return;var iv=inv&&CUR==='usdt';
 cv.width=w*r;cv.height=h*r;cv.style.height=h+'px';var g=cv.getContext('2d');g.setTransform(r,0,0,r,0,0);
 K=[];var i;for(i=0;i<C.length;i++){var k=C[i];K.push(iv?[k[0],1000/k[1],1000/k[3],1000/k[2],1000/k[4]]:k)}
 var hi=-1e18,lo=1e18;for(i=0;i<K.length;i++){if(K[i][2]>hi)hi=K[i][2];if(K[i][3]<lo)lo=K[i][3]}
 var pd=(hi-lo)*.08||1;hi+=pd;lo-=pd;var pw=58,cw=(w-pw)/K.length;CW=cw;
 var y=function(v){return 8+(hi-v)/(hi-lo)*(h-24)};
 g.font='10px Tahoma';g.textAlign='left';g.lineWidth=1;
 for(i=0;i<=4;i++){var v=lo+(hi-lo)*i/4,yy=y(v);g.strokeStyle='#1b2a3b';g.beginPath();g.moveTo(0,yy);g.lineTo(w-pw,yy);g.stroke();g.fillStyle='#7f93a8';g.fillText(fa(v,dec()),w-pw+6,yy+3)}
 for(i=0;i<K.length;i++){var c=K[i],x=i*cw+cw/2,up=c[4]>=c[1];g.strokeStyle=g.fillStyle=up?'#26d0a0':'#ff5c75';g.beginPath();g.moveTo(x,y(c[2]));g.lineTo(x,y(c[3]));g.stroke();
  var t=y(Math.max(c[1],c[4])),b=y(Math.min(c[1],c[4]));g.fillRect(x-cw*.34,t,cw*.68,Math.max(1,b-t))}
 var lc=K[K.length-1][4],ly=y(lc);g.strokeStyle='#f2b53c';g.setLineDash&&g.setLineDash([4,4]);g.beginPath();g.moveTo(0,ly);g.lineTo(w-pw,ly);g.stroke();g.setLineDash&&g.setLineDash([]);
 g.fillStyle='#f2b53c';g.fillRect(w-pw,ly-8,pw,16);g.fillStyle='#1a1300';g.fillText(fa(lc,dec()),w-pw+4,ly+3);
 if(hov>=0&&K[hov]){var hx=hov*cw+cw/2;g.strokeStyle='#7f93a8';g.beginPath();g.moveTo(hx,0);g.lineTo(hx,h-16);g.stroke();
  var q=K[hov],f=dec(),dt='';try{dt=new Date(q[0]*1000).toLocaleString('fa-IR',{month:'numeric',day:'numeric',hour:'2-digit',minute:'2-digit'})}catch(e){dt=new Date(q[0]*1000).toLocaleString()}
  $('cinfo').textContent=dt+'  O '+fa(q[1],f)+'  H '+fa(q[2],f)+'  L '+fa(q[3],f)+'  C '+fa(q[4],f)}}
function pick(ev){var cv=$('cv'),b=cv.getBoundingClientRect(),t=ev.touches?ev.touches[0]:ev,i=Math.floor((t.clientX-b.left)/CW);if(i>=0&&i<K.length){hov=i;draw()}}
$('cv').addEventListener('touchstart',pick);$('cv').addEventListener('touchmove',pick);$('cv').addEventListener('mousemove',pick);
$('cv').addEventListener('mouseleave',function(){hov=-1;$('cinfo').textContent='';draw()});
$('tfs').onclick=function(e){var v=e.target.getAttribute&&e.target.getAttribute('data-v');if(!v)return;tf=v;sv('tf',v);mark('tfs',v);chart()};
$('mds').onclick=function(e){if(CUR!=='usdt')return;var v=e.target.getAttribute&&e.target.getAttribute('data-v');if(v===null||v===undefined)return;inv=+v;sv('inv',inv);mark('mds',inv);draw()};
window.addEventListener('resize',draw);

/* alerts */
var AL=ld('alerts',[]);
fillSel();
function banner(m){var b=$('ban');b.textContent=m;b.style.display='block';setTimeout(function(){b.style.display='none'},12000)}
function beep(){try{var A=window.AudioContext||window.webkitAudioContext,c=new A(),o=c.createOscillator();o.connect(c.destination);o.frequency.value=880;o.start();setTimeout(function(){o.stop()},700)}catch(e){}}
function fire(a){var m='آنالیکس: '+nm(a.k)+(a.d==='up'?' بالاتر از ':' پایین‌تر از ')+fa(a.p,a.k==='usd'?0:6)+' رسید. اکنون '+fa(P[a.k],a.k==='usd'?0:6);
 banner(m);beep();try{navigator.vibrate&&navigator.vibrate([300,150,300,150,500])}catch(e){}
 try{if(window.Notification&&Notification.permission==='granted')new Notification('آنالیکس',{body:m})}catch(e){}}
function checkAlerts(){var ch=0;for(var i=0;i<AL.length;i++){var a=AL[i],v=P[a.k];if(a.hit||!v)continue;if((a.d==='up'&&v>=a.p)||(a.d==='dn'&&v<=a.p)){a.hit=1;ch=1;fire(a)}}if(ch){sv('alerts',AL);showAl()}}
function showAl(){var h='<b>هشدارهای من</b>';if(!AL.length)h+='<div class="note">هنوز هشداری ثبت نشده.</div>';
 for(var i=0;i<AL.length;i++){var a=AL[i];h+='<div class="al"><div>'+nm(a.k)+' '+(a.d==='up'?'≥':'≤')+' <span style="direction:ltr;display:inline-block">'+fa(a.p,6)+'</span> <span class="tag'+(a.hit?' hit':'')+'">'+(a.hit?'رسید':'فعال')+'</span></div><button data-i="'+i+'">✕</button></div>'}
 $('alist').innerHTML=h}
$('alist').onclick=function(e){var i=e.target.getAttribute&&e.target.getAttribute('data-i');if(i===null||i===undefined)return;AL.splice(+i,1);sv('alerts',AL);showAl()};
$('aadd').onclick=function(){var p=num($('ap').value);if(!p){banner('عدد قیمت را وارد کنید');return}AL.push({k:$('ak').value,d:$('ad').value,p:p,hit:0});sv('alerts',AL);$('ap').value='';showAl();checkAlerts()};
$('anot').onclick=function(){try{Notification.requestPermission(function(r){banner(r==='granted'?'اعلان مرورگر فعال شد':'اجازه اعلان داده نشد')})}catch(e){banner('این مرورگر از اعلان پشتیبانی نمی‌کند')}};

/* risk */
var RF=['rc','re','rs','rt','rp','rz'],RV=ld('risk',{});
for(var j=0;j<RF.length;j++){(function(id){if(RV[id])$(id).value=RV[id];$(id).oninput=function(){RV[id]=this.value;sv('risk',RV);calc()}})(RF[j])}
function box(l,v,c){return'<div class="k"><span class="lbl">'+l+'</span><b'+(c?' class="'+c+'"':'')+'>'+v+'</b></div>'}
function calc(){var cap=num($('rc').value),en=num($('re').value),sl=num($('rs').value),tp=num($('rt').value),rp=num($('rp').value),sz=num($('rz').value),o=$('rout'),n=$('rnote');n.textContent='';
 if(!cap||!en||!sl||en===sl){o.innerHTML='<div class="note">سرمایه، ورود و حد ضرر را وارد کنید.</div>';return}
 var long=sl<en,dist=Math.abs(en-sl),size,used='';
 if(sz){size=sz}else if(rp){size=cap*rp/100/dist;used=1}else{o.innerHTML='<div class="note">درصد ریسک یا حجم معامله را وارد کنید.</div>';return}
 var loss=size*dist,lp=loss/cap*100,val=size*en,h='';
 h+=box('جهت معامله',long?'خرید (Long)':'فروش (Short)',long?'up':'dn')+box('فاصله تا حد ضرر',fa(dist/en*100,2)+'٪')
  +box('زیان در صورت خوردن حد ضرر',fa(loss,2),'dn')+box('درصد ریسک از سرمایه',fa(lp,2)+'٪',lp>2?'dn':'up')
  +box(used?'حجم پیشنهادی':'حجم معامله',fa(size,6))+box('ارزش موقعیت',fa(val,2));
 if(tp){var okTp=long?tp>en:tp<en;if(okTp){var rw=size*Math.abs(tp-en);h+=box('سود در حد سود',fa(rw,2),'up')+box('نسبت ریسک به سود','1 : '+fa(rw/loss,2),rw/loss>=2?'up':'');}else n.textContent='حد سود در سمت اشتباه است؛ برای '+(long?'خرید باید بالاتر':'فروش باید پایین‌تر')+' از ورود باشد.'}
 if(val>cap)n.textContent+=' ارزش موقعیت از سرمایه بیشتر است؛ نیاز به اهرم '+fa(val/cap,1)+' برابر دارید.';
 o.innerHTML=h}

/* AI */
var MS=ld('chat',[]),busy=0;
function scrollChat(){var c=$('chat');c.scrollTop=c.scrollHeight}
function showChat(){var c=$('chat');c.innerHTML='';if(!MS.length){var d=document.createElement('div');d.className='note';d.textContent='ابتدا در تنظیمات آدرس، کلید و مدل را وارد کنید، سپس سوال بپرسید.';c.appendChild(d)}
 for(var i=0;i<MS.length;i++){var d2=document.createElement('div');d2.className='m '+(MS[i].role==='user'?'u':'a');d2.textContent=MS[i].content;c.appendChild(d2)}scrollChat()}
function ask(text){var b=ld('ai',{});if(busy)return;if(!b.u||!b.k||!b.m){$('aerr').textContent='آدرس، کلید و مدل را در تنظیمات وارد کنید.';return}
 var u=b.u.replace(/\/+$/,'');if(!/\/chat\/completions$/.test(u))u+='/chat/completions';
 MS.push({role:'user',content:text});if(MS.length>40)MS=MS.slice(-40);sv('chat',MS);showChat();busy=1;$('aerr').textContent='در حال دریافت پاسخ…';
 var ctx='تو تحلیلگر بازار مالی در سایت آنالیکس هستی. فارسی، کوتاه و دقیق پاسخ بده و در پایان یادآوری کن که توصیه مالی قطعی نیست. قیمت زنده: دلار '+fa(P.usd)+' تومان، BTC '+fa(P.btc,2)+' دلار، ETH '+fa(P.eth,2)+' دلار.';
 req(u,function(e,d){busy=0;var t=d&&d.choices&&d.choices[0]&&d.choices[0].message&&d.choices[0].message.content;
  if(e||!t){$('aerr').textContent='خطا'+(e&&e.status?' ('+e.status+')':'')+': آدرس، کلید، مدل یا اینترنت را بررسی کنید.';return}
  $('aerr').textContent='';MS.push({role:'assistant',content:t});sv('chat',MS);showChat()},
 {m:'POST',t:60000,h:{'Content-Type':'application/json','Authorization':'Bearer '+b.k},b:JSON.stringify({model:b.m,messages:[{role:'system',content:ctx}].concat(MS.slice(-10))})})}
$('asend').onclick=function(){var t=$('aq').value.replace(/^\s+|\s+$/g,'');if(!t)return;$('aq').value='';ask(t)};
$('aana').onclick=function(){var s=[],n=Math.max(0,C.length-24);for(var i=n;i<C.length;i++)s.push(Math.round(C[i][4]));ask('این روند اخیر قیمت دلار به تومان (کندل‌های '+tf+' ، قدیمی به جدید) است: '+s.join(', ')+'. تحلیل کوتاه روند، حمایت و مقاومت بده.')};

/* settings */
var AI=ld('ai',{});$('ub').value=AI.u||'';$('uk').value=AI.k||'';$('um').value=AI.m||'';
$('usv').onclick=function(){AI={u:$('ub').value.replace(/\s/g,''),k:$('uk').value.replace(/\s/g,''),m:$('um').value.replace(/\s/g,'')};sv('ai',AI);banner('ذخیره شد')};
$('uclr').onclick=function(){MS=[];sv('chat',MS);showChat()};
$('uall').onclick=function(){if(!confirm('کل حافظه آنالیکس پاک شود؟'))return;try{localStorage.clear()}catch(e){}location.reload()};

/* demo */
var D=ld('demo',null),DS='b',FEE=0.001;
function dsave(){sv('demo',D)}
function dt(t){try{return new Date(t).toLocaleString('fa-IR')}catch(e){return new Date(t).toLocaleString()}}
function dfill(){var sel=$('dsym'),cur=sel.value,i,o;sel.innerHTML='';for(i=0;i<ROWS.length;i++){if(ROWS[i].s==='usdt')continue;o=document.createElement('option');o.value=ROWS[i].s;o.text=ROWS[i].s.toUpperCase();sel.appendChild(o)}if(cur)sel.value=cur;dlab()}
function dest(){var s=$('dsym').value,p=P[s],a=num($('damt').value),o=$('dest');if(!p){o.textContent='';return}
 $('dpx').textContent='قیمت زنده '+s.toUpperCase()+': '+pf(p)+' دلار'+(P.usd?' ≈ '+fa(p*P.usd,p*P.usd<100?2:0)+' تومان':'');
 if(!a){o.textContent='';return}o.textContent=DS==='b'?'دریافت تقریبی: '+fa(a*(1-FEE)/p,8)+' '+s.toUpperCase()+' (کارمزد ۰٫۱٪)':'دریافتی تقریبی: '+fa(a*p*(1-FEE),2)+' تتر (کارمزد ۰٫۱٪)'}
function dlab(){$('dlb').textContent=DS==='b'?'مبلغ خرید (تتر)':'مقدار فروش (واحد '+$('dsym').value.toUpperCase()+')';dest()}
function dupd(){$('dsetup').style.display=D?'none':'block';$('dmain').style.display=D?'block':'none';if(!D)return;
 var v=D.cash,s,h='',i;for(s in D.hold)v+=D.hold[s]*(P[s]||0);var pl=v-D.start;
 $('dcash').textContent=fa(D.cash,2)+' $';$('dtot').textContent=fa(v,2)+' $';
 $('dpl').innerHTML='<span class="'+(pl>=0?'up':'dn')+'">'+(pl>=0?'+':'')+fa(pl,2)+' ('+fa(pl/D.start*100,2)+'٪)</span>';$('dtm').textContent=P.usd?fa(v*P.usd)+' تومان':'—';
 for(s in D.hold)h+='<div class="al"><b>'+s.toUpperCase()+'</b><span style="direction:ltr">'+fa(D.hold[s],8)+' ≈ '+fa(D.hold[s]*(P[s]||0),2)+' $</span></div>';
 $('dh').innerHTML=h||'<div class="note">هنوز دارایی ندارید.</div>';h='';
 for(i=0;i<D.hist.length;i++){var r=D.hist[i],b=r.side==='b';h+='<div class="al" style="display:block"><div class="row"><b class="'+(b?'up':'dn')+'">'+(b?'خرید ':'فروش ')+r.s.toUpperCase()+'</b><span class="lbl">'+dt(r.t)+'</span></div><div class="note" style="direction:ltr;text-align:left;margin:2px 0">Qty '+fa(r.q,8)+' @ '+pf(r.p)+' | Total '+fa(r.tot,2)+' | Fee '+fa(r.fee,4)+' | #'+r.id+'</div></div>'}
 $('dr').innerHTML=h||'<div class="note">هنوز معامله‌ای ثبت نشده.</div>';dest()}
$('dgo').onclick=function(){var v=num($('dst').value);if(v<=0){banner('موجودی اولیه را وارد کنید');return}D={cash:v,start:v,hold:{},hist:[]};dsave();dupd()};
$('dsd').onclick=function(e){var v=e.target.getAttribute&&e.target.getAttribute('data-v');if(!v)return;DS=v;mark('dsd',v);dlab()};
$('dsym').onchange=dlab;$('damt').oninput=dest;
$('dpc').onclick=function(e){var v=e.target.getAttribute&&e.target.getAttribute('data-v');if(!v||!D)return;var s=$('dsym').value,x=(DS==='b'?D.cash:(D.hold[s]||0))*v/100;
 $('damt').value=v==='100'&&DS==='s'?String(x):String(Math.floor(x*(DS==='b'?100:1e8))/(DS==='b'?100:1e8));dest()};
$('dex').onclick=function(){if(!D)return;var s=$('dsym').value,p=P[s],a=num($('damt').value),q,tot,fee;if(!p||!a||a<=0){banner('مقدار معتبر و قیمت زنده لازم است');return}
 if(DS==='b'){if(a>D.cash+1e-9){banner('موجودی نقد کافی نیست');return}fee=a*FEE;q=(a-fee)/p;tot=a;D.cash-=a;D.hold[s]=(D.hold[s]||0)+q}
 else{var h=D.hold[s]||0;if(a>h+1e-12){banner('موجودی این ارز کافی نیست');return}q=a;tot=a*p;fee=tot*FEE;D.cash+=tot-fee;D.hold[s]=h-a;if(D.hold[s]<1e-12)delete D.hold[s]}
 D.hist.unshift({id:Date.now().toString(36).toUpperCase(),t:Date.now(),side:DS,s:s,q:q,p:p,tot:tot,fee:fee});if(D.hist.length>200)D.hist.length=200;dsave();$('damt').value='';dupd();banner('معامله ثبت شد و رسید آن در پایین صفحه است')};
$('drs').onclick=function(){if(!confirm('حساب دمو و همه رسیدها پاک شود؟'))return;D=null;dsave();dupd()};

/* lock */
var PW=ld('pw',''),hid=0;
function hsh(x){var h=5381,h2=7,i;x='ax|'+x;for(i=0;i<x.length;i++)h=((h<<5)+h+x.charCodeAt(i))|0;for(i=x.length-1;i>=0;i--)h2=((h2<<7)^(h2>>>3)^x.charCodeAt(i))|0;return h+'.'+h2}
function lock(){if(PW){$('lk').style.display='flex';$('lpw').value='';$('lerr').textContent=''}}
function unlock(){if(hsh($('lpw').value)===PW){$('lk').style.display='none'}else $('lerr').textContent='رمز اشتباه است'}
$('lgo').onclick=unlock;$('lpw').onkeydown=function(e){if(e.keyCode===13)unlock()};
$('lkb').onclick=function(){if(PW)lock();else{go('st');banner('ابتدا در تنظیمات یک رمز تعیین کنید')}};
document.addEventListener('visibilitychange',function(){if(document.hidden)hid=Date.now();else if(PW&&hid&&Date.now()-hid>30000)lock()});
$('spw').onclick=function(){if(PW&&hsh($('opw').value)!==PW){banner('رمز فعلی اشتباه است');return}var n=$('npw').value;if(n.length<4){banner('رمز جدید حداقل ۴ کاراکتر باشد');return}PW=hsh(n);sv('pw',PW);$('opw').value=$('npw').value='';banner('رمز ذخیره شد')};
$('rpw').onclick=function(){if(!PW){banner('رمزی تنظیم نشده');return}if(hsh($('opw').value)!==PW){banner('رمز فعلی اشتباه است');return}PW='';sv('pw','');$('opw').value='';banner('رمز حذف شد')};

/* start */
mark('tfs',tf);mark('mds',inv);mark('dsd',DS);showAl();showChat();calc();lock();
var cch=ld('cache',null);if(cch&&cch.rows)apply(cch.tom,cch.rows,1);
go(ld('tab','mk'));stats();setInterval(stats,15000);setInterval(function(){if(!TVON)chart()},60000);
</script>
</body>
</html>
