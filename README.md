	
Initial commit
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RESPAWN | Gaming Encyclopedia</title>
<meta name="description" content="دانشنامه بازی‌های ویدیویی، برندگان Game of the Year و معرفی بهترین بازی‌های جهان">
<style>
@import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800;900&display=swap');

:root{
 --bg:#080a11;--panel:#111522;--panel2:#1a2030;
 --text:#f4f4fa;--muted:#929bb1;--purple:#a477ff;
 --cyan:#50dce8;--border:#292f42;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--text);font-family:Vazirmatn,sans-serif}
button,input,select{font-family:inherit}
button{cursor:pointer}
a{color:inherit;text-decoration:none}

header{
 position:sticky;top:0;z-index:10;
 background:#090c14ed;backdrop-filter:blur(15px);
 border-bottom:1px solid var(--border);
 padding:15px 6%;display:flex;align-items:center;
 justify-content:space-between;
}
.logo{font-size:27px;font-weight:900;letter-spacing:2px}
.logo span{color:var(--purple)}
nav{display:flex;gap:23px}
nav a{font-size:13px;color:#c5c8d5}
nav a:hover{color:var(--purple)}
.online{font-size:11px;color:#70dfad}

.hero{
 min-height:440px;padding:80px 8%;
 display:flex;align-items:center;
 background:
 linear-gradient(90deg,#090b12 5%,#090b12df 48%,#090b1270),
 linear-gradient(0deg,#080a11,transparent 60%),
 url('https://images.unsplash.com/photo-1542751371-adc38448a05e?w=1800') center/cover;
}
.hero-content{max-width:680px}
.eyebrow{color:var(--purple);font-size:12px;letter-spacing:3px;font-weight:800}
.hero h1{font-size:clamp(42px,7vw,76px);line-height:1.2;margin:20px 0}
.hero h1 span{color:var(--purple)}
.hero p{color:#c3c6d3;line-height:2;font-size:15px}
.btn{
 border:0;padding:13px 22px;border-radius:9px;
 background:var(--purple);color:white;font-weight:800;
}
.btn:hover{filter:brightness(1.2)}
.container{max-width:1350px;margin:auto;padding:35px 22px}
.section-head{
 display:flex;align-items:center;justify-content:space-between;
 gap:12px;margin:35px 0 20px;
}
.section-head h2{font-size:23px;margin:0}
.section-head p{font-size:12px;color:var(--muted)}
.goty{
 background:linear-gradient(120deg,#241a3e,#121522);
 border:1px solid #49336b;border-radius:17px;
 padding:23px;margin-bottom:45px;
}
.goty-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:13px}
.winner{
 padding:15px;background:#ffffff09;
 border:1px solid #ffffff15;border-radius:12px;
 cursor:pointer;transition:.2s;
}
.winner:hover{border-color:var(--purple);transform:translateY(-3px)}
.winner small{color:#c6a5ff}
.winner h3{font-size:14px;margin:8px 0}
.winner p{font-size:11px;color:var(--muted);margin:0}

.toolbar{display:flex;gap:10px;flex-wrap:wrap;margin:20px 0}
input,select{
 background:var(--panel);color:white;
 border:1px solid var(--border);padding:13px;
 border-radius:9px;outline:none;
}
input{flex:1;min-width:190px}
input:focus,select:focus{border-color:var(--purple)}
.filters{display:flex;gap:8px;flex-wrap:wrap;margin:17px 0}
.filter{
 padding:9px 15px;border:1px solid var(--border);
 border-radius:8px;background:var(--panel);color:#c0c5d5;
}
.filter.active{background:#35244e;border-color:var(--purple);color:white}

.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
.game{
 background:var(--panel);border:1px solid var(--border);
 border-radius:14px;overflow:hidden;transition:.25s;
 cursor:pointer;min-width:0;
}
.game:hover{transform:translateY(-5px);border-color:#7656ae}
.cover{
 height:240px;background:#171d2c;position:relative;
 overflow:hidden;
}
.cover img{
 width:100%;height:100%;object-fit:cover;
 display:block;transition:.4s;
}
.game:hover .cover img{transform:scale(1.05)}
.cover:after{
 content:"";position:absolute;inset:50% 0 0;
 background:linear-gradient(transparent,#111522);
 pointer-events:none;
}
.goty-badge{
 position:absolute;z-index:2;top:12px;right:12px;
 background:#d5a74c;color:#241705;
 padding:5px 10px;border-radius:5px;
 font-size:10px;font-weight:900;
}
.game-body{padding:15px}
.game h3{font-size:15px;margin:0 0 8px;min-height:25px}
.meta{color:var(--muted);font-size:11px}
.description{
 font-size:12px;color:#b1b6c8;
 line-height:1.9;margin-top:12px;
}
.tags{display:flex;gap:6px;flex-wrap:wrap;margin-top:13px}
.tag{
 background:#292039;color:#c5a6ff;
 border-radius:5px;padding:5px 9px;font-size:10px;
}
.read-more{
 margin-top:14px;width:100%;padding:9px;
 border:1px solid #49336b;border-radius:7px;
 background:#211832;color:#d4bdff;
}
.read-more:hover{background:#38234e}

.details{
 display:none;position:fixed;inset:0;
 background:#000e;z-index:20;
 align-items:center;justify-content:center;padding:18px;
}
.details.open{display:flex}
.detail-box{
 background:#111522;border:1px solid #34334b;
 width:100%;max-width:720px;max-height:92vh;
 overflow:auto;border-radius:17px;padding:23px;
}
.detail-top{display:flex;gap:20px;align-items:flex-start}
.detail-cover{
 width:155px;flex-shrink:0;height:220px;
 border-radius:10px;object-fit:cover;
}
.detail-heading{flex:1;min-width:0}
.detail-heading h2{font-size:22px}
.detail-box p{color:#c0c4d2;line-height:2;font-size:13px}
.detail-info{
 display:grid;grid-template-columns:repeat(2,1fr);gap:10px;
 margin-top:20px;
}
.info{background:#1b2232;padding:13px;border-radius:9px;font-size:12px}
.info span{display:block;color:var(--muted);margin-bottom:5px}
.close{
 float:left;background:#272c3e;color:white;
 border:0;padding:8px 13px;border-radius:7px;
}
.empty{grid-column:1/-1;text-align:center;padding:50px;color:var(--muted)}
footer{
 border-top:1px solid var(--border);
 text-align:center;padding:35px;color:#72798e;font-size:12px;
}
@media(max-width:1000px){.grid{grid-template-columns:repeat(3,1fr)}}
@media(max-width:700px){
 .grid{grid-template-columns:repeat(2,1fr)}
 .goty-grid{grid-template-columns:repeat(2,1fr)}
 nav{display:none}
}
@media(max-width:480px){
 .grid{grid-template-columns:1fr}
 .cover{height:290px}
 .hero{padding:55px 7%}
 .detail-top{flex-direction:column}
 .detail-cover{width:125px;height:175px}
 .goty-grid{grid-template-columns:1fr 1fr}
}
</style>
</head>
<body>

<header>
 <div class="logo">RE<span>SPAWN</span></div>
 <nav>
  <a href="#">خانه</a>
  <a href="#goty">GOTY</a>
  <a href="#games">کتابخانه بازی‌ها</a>
  <a href="#about">درباره ما</a>
 </nav>
 <div class="online">● SYSTEM ONLINE</div>
</header>

<section class="hero">
 <div class="hero-content">
  <div class="eyebrow">THE ULTIMATE GAMING ENCYCLOPEDIA</div>
  <h1>ENTER THE<br><span>WORLD OF GAMES.</span></h1>
  <p>
   از شاهکارهای تاریخ تا جدیدترین آثار صنعت بازی؛
   دنیای بازی‌های ویدیویی را کشف کن.
  </p>
  <button class="btn" onclick="document.getElementById('games').scrollIntoView()">
   کشف بازی‌ها ↓
  </button>
 </div>
</section>

<main class="container">

<section class="goty" id="goty">
 <div class="section-head">
  <div>
   <h2>🏆 GAME OF THE YEAR</h2>
   <p>برندگان بهترین بازی سال The Game Awards</p>
  </div>
 </div>
 <div class="goty-grid" id="winners"></div>
</section>

<section id="games">
 <div class="section-head">
  <div>
   <h2>🎮 GAME LIBRARY</h2>
   <p>دانشنامه بازی‌های مطرح دنیا</p>
  </div>
  <span class="meta" id="count"></span>
 </div>

 <div class="toolbar">
  <input id="search" placeholder="🔍 جست‌وجوی بازی، سازنده یا سبک..." oninput="render()">
  <select id="sort" onchange="render()">
   <option value="default">ترتیب پیش‌فرض</option>
   <option value="newest">جدیدترین سال</option>
   <option value="oldest">قدیمی‌ترین سال</option>
   <option value="az">نام بازی A-Z</option>
  </select>
 </div>

 <div class="filters" id="filters"></div>
 <div class="grid" id="library"></div>
</section>

<section id="about" style="margin-top:65px">
 <div class="section-head"><h2>ABOUT RESPAWN</h2></div>
 <p style="color:#aab0c2;line-height:2;font-size:13px">
 RESPawn یک دانشنامه مستقل بازی‌های ویدیویی است.
 هدف ما معرفی آثار مهم تاریخ، برندگان Game of the Year
 و آشنایی با سبک‌ها و سازندگان بازی‌های مطرح جهان است.
 </p>
</section>
</main>

<footer>
 <div class="logo">RE<span>SPAWN</span></div>
 <p>EXPLORE. DISCOVER. PLAY.</p>
 © 2026 RESPAWN Gaming Encyclopedia
</footer>

<div class="details" id="details" onclick="if(event.target===this)closeDetails()">
 <div class="detail-box">
  <button class="close" onclick="closeDetails()">بستن ✕</button>
  <div id="detailContent"></div>
 </div>
</div>

<script>
const games=[
{
id:1,name:"Dragon Age: Inquisition",year:2014,
genre:"RPG",studio:"BioWare",platform:"PC, PS3, PS4, Xbox",
app:"1222690",goty:true,
story:"در دنیای فانتزی Thedas، شکافی مرموز میان جهان‌ها پدید آمده است. تو در نقش رهبر سازمان Inquisition باید برای مقابله با بحران و نجات سرزمین تلاش کنی.",
features:"داستان فانتزی، همراهان متنوع، انتخاب‌های مهم و مبارزات نقش‌آفرینی."
},
{
id:2,name:"The Witcher 3: Wild Hunt",year:2015,
genre:"RPG / Open World",studio:"CD Projekt Red",platform:"PC, PS4, PS5, Xbox, Switch",
app:"292030",goty:true,
story:"در نقش گرالت از ریویا، شکارچی هیولاها، وارد دنیایی وسیع و پر از جنگ، سیاست و انتخاب‌های دشوار می‌شوی. مأموریت اصلی تو پیدا کردن سیری است.",
features:"جهان بزرگ، مأموریت‌های فرعی فوق‌العاده، انتخاب‌های داستانی و موسیقی ماندگار."
},
{
id:3,name:"Overwatch",year:2016,
genre:"FPS / Hero Shooter",studio:"Blizzard",platform:"PC, PlayStation, Xbox, Switch",
app:"2357570",goty:true,
story:"یک بازی تیراندازی تیمی با قهرمانان متنوع که هرکدام توانایی‌ها و نقش متفاوتی در نبرد دارند.",
features:"قهرمانان متنوع، مبارزات تیمی و سبک هنری رنگارنگ."
},
{
id:4,name:"The Legend of Zelda: Breath of the Wild",year:2017,
genre:"Adventure / Open World",studio:"Nintendo",platform:"Nintendo Switch, Wii U",
app:"",goty:true,
image:"https://images.unsplash.com/photo-1511512578047-dfb367046420?w=700",
story:"لینک پس از بیدار شدن از خوابی طولانی باید سرزمین Hyrule را کشف کند و با تهدیدی بزرگ روبه‌رو شود.",
features:"اکتشاف آزاد، فیزیک خلاقانه و آزادی عمل گسترده."
},
{
id:5,name:"God of War",year:2018,
genre:"Action / Adventure",studio:"Santa Monica Studio",platform:"PS4, PC",
app:"1593500",goty:true,
story:"کریتوس در سرزمین اساطیر نورس همراه پسرش آترئوس سفری را آغاز می‌کند که رابطه پدر و فرزند را به چالش می‌کشد.",
features:"مبارزات قدرتمند، اساطیر نورس، روایت احساسی و طراحی سینمایی."
},
{
id:6,name:"Sekiro: Shadows Die Twice",year:2019,
genre:"Action / Adventure",studio:"FromSoftware",platform:"PC, PS4, Xbox",
app:"814380",goty:true,
story:"یک شینوبی به نام گرگ برای نجات ارباب جوان خود وارد ژاپن فئودال می‌شود؛ دنیایی پر از مبارزه و موجودات افسانه‌ای.",
features:"سیستم مبارزه دقیق، Parry و طراحی باس‌های فراموش‌نشدنی."
},
{
id:7,name:"The Last of Us Part II",year:2020,
genre:"Action / Survival",studio:"Naughty Dog",platform:"PS4, PS5",
app:"2531310",goty:true,
story:"داستانی در جهانی پساآخرالزمانی که در آن شخصیت‌ها با پیامدهای تصمیم‌های خود روبه‌رو می‌شوند.",
features:"روایت قدرتمند، انیمیشن‌های واقع‌گرایانه و طراحی محیط."
},
{
id:8,name:"It Takes Two",year:2021,
genre:"Adventure / Co-op",studio:"Hazelight Studios",platform:"PC, PS4, PS5, Xbox, Switch",
app:"1426210",goty:true,
story:"دو شخصیت که در قالب عروسک قرار گرفته‌اند باید برای بازگشت به زندگی عادی با همکاری یکدیگر از مراحل مختلف عبور کنند.",
features:"بازی دونفره، معماهای متنوع و ایده‌های خلاقانه."
},
{
id:9,name:"Elden Ring",year:2022,
genre:"Action RPG",studio:"FromSoftware",platform:"PC, PS4, PS5, Xbox",
app:"1245620",goty:true,
story:"در سرزمینی اسرارآمیز به نام Lands Between، یک Tarnished برای تبدیل شدن به Elden Lord سفر می‌کند.",
features:"اکتشاف آزاد، مبارزات چالش‌برانگیز و طراحی محیط."
},
{
id:10,name:"Baldur's Gate 3",year:2023,
genre:"RPG",studio:"Larian Studios",platform:"PC, PS5, Xbox",
app:"1086940",goty:true,
story:"گروهی از ماجراجویان درگیر تهدیدی اسرارآمیز می‌شوند. تصمیم‌های بازیکن می‌توانند مسیر داستان و روابط شخصیت‌ها را تغییر دهند.",
features:"انتخاب‌های گسترده، مبارزات نوبتی و داستان چندشاخه."
},
{
id:11,name:"Astro Bot",year:2024,
genre:"Platformer",studio:"Team Asobi",platform:"PS5",
app:"",goty:true,
image:"https://images.unsplash.com/photo-1535223289827-42f1e9919769?w=700",
story:"در یک ماجراجویی رنگارنگ، Astro باید دوستان رباتی خود را نجات دهد و در دنیاهای متنوع به کاوش بپردازد.",
features:"طراحی خلاقانه مراحل و استفاده از قابلیت‌های کنترلر PS5."
},
{
id:12,name:"Clair Obscur: Expedition 33",year:2025,
genre:"RPG / Turn-Based",studio:"Sandfall Interactive",platform:"PC, PS5, Xbox Series",
app:"1903340",goty:true,
story:"گروهی از ماجراجویان در دنیایی فانتزی تلاش می‌کنند با تهدیدی مرموز مقابله کنند؛ تهدیدی که زندگی انسان‌ها را تحت تأثیر قرار می‌دهد.",
features:"فضای هنری خاص، داستان احساسی و سیستم مبارزه نوبتی نوآورانه."
},
{
id:13,name:"Red Dead Redemption 2",year:2018,
genre:"Action / Open World",studio:"Rockstar Games",platform:"PC, PS4, Xbox",
app:"1174180",goty:false,
story:"داستان آرتور مورگان و گروه خلافکار داچ در سال‌های پایانی دوران غرب وحشی. این بازی درباره وفاداری، خانواده، بقا و تغییر دنیاست.",
features:"جهان زنده، داستان سینمایی، شخصیت‌پردازی عمیق و جزئیات شگفت‌انگیز."
},
{
id:14,name:"Grand Theft Auto V",year:2013,
genre:"Action / Open World",studio:"Rockstar Games",platform:"PC, PS3, PS4, PS5, Xbox",
app:"271590",goty:false,
story:"سه شخصیت متفاوت در شهر خیالی لس‌سانتوس درگیر ماجراهایی از دنیای جرم، پول و جاه‌طلبی می‌شوند.",
features:"سه شخصیت قابل بازی، دنیای آزاد و حالت آنلاین."
},
{
id:15,name:"Resident Evil 4 Remake",year:2023,
genre:"Survival Horror",studio:"Capcom",platform:"PC, PS4, PS5, Xbox",
app:"2050650",goty:false,
story:"لیان اس کندی برای نجات دختر رئیس‌جمهور به روستایی مرموز در اروپا فرستاده می‌شود و با تهدیدی غیرعادی روبه‌رو می‌شود.",
features:"تعلیق، مبارزات هیجان‌انگیز و طراحی مراحل ماندگار."
},
{
id:16,name:"Cyberpunk 2077",year:2020,
genre:"RPG / Open World",studio:"CD Projekt Red",platform:"PC, PS5, Xbox Series",
app:"1091500",goty:false,
story:"در شهر آینده‌نگر Night City، شخصیت V برای رسیدن به قدرت و پیدا کردن راه نجات خود وارد ماجرایی پیچیده می‌شود.",
features:"شهر بزرگ، شخصیت‌سازی، مأموریت‌های داستانی و فضای سایبرپانک."
},
{
id:17,name:"Uncharted 4: A Thief's End",year:2016,
genre:"Action / Adventure",studio:"Naughty Dog",platform:"PS4, PC",
app:"1659420",goty:false,
story:"نیتن دریک پس از سال‌ها دوری از ماجراجویی، برای پیدا کردن گنجی افسانه‌ای دوباره به سفر می‌رود.",
features:"ماجراجویی سینمایی، معما، گرافیک چشمگیر و شخصیت‌پردازی."
},
{
id:18,name:"Metal Gear Solid 3: Snake Eater",year:2004,
genre:"Stealth / Action",studio:"Konami",platform:"PS2, PS3, PC",
app:"",goty:false,
image:"https://images.unsplash.com/photo-1518709268805-4e9042af9f23?w=700",
story:"در دوران جنگ سرد، مأموریتی مخفیانه در جنگل‌های شوروی آغاز می‌شود. Naked Snake باید مأموریتی مهم را انجام دهد.",
features:"مخفی‌کاری، بقا، داستان جاسوسی و شخصیت‌های ماندگار."
},
{
id:19,name:"The Last of Us Part I",year:2013,
genre:"Action / Survival",studio:"Naughty Dog",platform:"PS3, PS4, PS5, PC",
app:"1888930",goty:false,
story:"جوئل و الی سفری خطرناک را در دنیایی آسیب‌دیده آغاز می‌کنند؛ سفری که رابطه میان آن‌ها را تغییر می‌دهد.",
features:"داستان احساسی، طراحی محیط و شخصیت‌پردازی."
}
];

const categories=[
"همه","Action","Adventure","RPG","Open World",
"Horror","Stealth","Co-op","FPS","Platformer"
];

let active="همه";

function esc(s){
 return String(s).replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 })[c]);
}

function coverURL(g){
 if(g.image)return g.image;
 if(g.app)
 return `https://cdn.cloudflare.steamstatic.com/steam/apps/${g.app}/library_600x900.jpg`;
 return "https://images.unsplash.com/photo-1511512578047-dfb367046420?w=700";
}

function init(){
 document.getElementById("filters").innerHTML=categories.map(c=>
 `<button class="filter ${c==="همه"?"active":""}" data-category="${c}">${c}</button>`
 ).join("");

 document.getElementById("filters").addEventListener("click",e=>{
  const btn=e.target.closest("[data-category]");
  if(!btn)return;
  active=btn.dataset.category;
  document.querySelectorAll(".filter").forEach(x=>x.classList.remove("active"));
  btn.classList.add("active");
  render();
 });

 document.getElementById("winners").innerHTML=
 games.filter(g=>g.goty).sort((a,b)=>b.year-a.year).map(g=>`
 <div class="winner" data-open="${g.id}">
  <small>🏆 ${g.year}</small>
  <h3>${esc(g.name)}</h3>
  <p>${esc(g.studio)}</p>
 </div>`).join("");

 document.getElementById("winners").addEventListener("click",e=>{
  const item=e.target.closest("[data-open]");
  if(item)showDetails(Number(item.dataset.open));
 });

 render();
}

function render(){
 const q=document.getElementById("search").value.toLowerCase();
 let list=games.filter(g=>{
  const matches=[g.name,g.studio,g.genre,g.story]
   .some(v=>v.toLowerCase().includes(q));
  const category=active==="همه"||
   g.genre.toLowerCase().includes(active.toLowerCase());
  return matches&&category;
 });

 const sort=document.getElementById("sort").value;
 if(sort==="newest")list.sort((a,b)=>b.year-a.year);
 if(sort==="oldest")list.sort((a,b)=>a.year-b.year);
 if(sort==="az")list.sort((a,b)=>a.name.localeCompare(b.name));

 document.getElementById("count").textContent=list.length+" بازی";

 document.getElementById("library").innerHTML=list.length?
 list.map(g=>`
 <article class="game" data-open="${g.id}">
  <div class="cover">
   <img src="${esc(coverURL(g))}"
    alt="کاور ${esc(g.name)}"
    loading="lazy"
    onerror="this.onerror=null;this.src='https://images.unsplash.com/photo-1511512578047-dfb367046420?w=700'">
   ${g.goty?'<div class="goty-badge">🏆 GOTY</div>':""}
  </div>
  <div class="game-body">
   <h3>${esc(g.name)}</h3>
   <div class="meta">${g.year} · ${esc(g.studio)}</div>
   <div class="description">${esc(g.story.slice(0,115))}...</div>
   <div class="tags">
    <span class="tag">${esc(g.genre)}</span>
    ${g.goty?'<span class="tag">GOTY Winner</span>':""}
   </div>
   <button class="read-more">مشاهده اطلاعات کامل ←</button>
  </div>
 </article>`).join("")
 :'<div class="empty">🎮<br>بازی موردنظر پیدا نشد!</div>';
}

document.getElementById("library").addEventListener("click",e=>{
 const card=e.target.closest("[data-open]");
 if(card)showDetails(Number(card.dataset.open));
});

function showDetails(id){
 const g=games.find(x=>x.id===id);
 if(!g)return;

 document.getElementById("detailContent").innerHTML=`
 <div class="detail-top">
  <img class="detail-cover" src="${esc(coverURL(g))}"
   alt="${esc(g.name)}"
   onerror="this.onerror=null;this.src='https://images.unsplash.com/photo-1511512578047-dfb367046420?w=700'">
  <div class="detail-heading">
   <h2>${esc(g.name)}</h2>
   <div class="tags">
    <span class="tag">${esc(g.genre)}</span>
    ${g.goty?'<span class="tag">🏆 GOTY Winner</span>':""}
   </div>
   <p>${g.year} · ${esc(g.studio)}</p>
  </div>
 </div>
 <h3>📖 داستان بازی</h3>
 <p>${esc(g.story)}</p>
 <h3>✨ ویژگی‌های بازی</h3>
 <p>${esc(g.features)}</p>
 <h3>📋 مشخصات بازی</h3>
 <div class="detail-info">
  <div class="info"><span>سال انتشار</span>${g.year}</div>
  <div class="info"><span>استودیو سازنده</span>${esc(g.studio)}</div>
  <div class="info"><span>سبک</span>${esc(g.genre)}</div>
  <div class="info"><span>پلتفرم‌ها</span>${esc(g.platform)}</div>
  <div class="info"><span>برنده GOTY</span>${g.goty?"بله":"خیر"}</div>
 </div>`;
 document.getElementById("details").classList.add("open");
}

function closeDetails(){
 document.getElementById("details").classList.remove("open");
}

document.addEventListener("keydown",e=>{
 if(e.key==="Escape")closeDetails();
});

init();
</script>
</body>
</html>
