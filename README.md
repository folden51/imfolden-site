<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Counter-Strike — 1999–2026 · аниме-хроника</title>
<style>
  :root{
    --bg:#0a070f; --panel:#140d1c; --ink:#f2e9ff;
    --neon:#ff4d8d; --neon2:#7c5cff; --gold:#ffd166;
    --line:rgba(255,77,141,.28);
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{
    font-family:'Segoe UI',system-ui,-apple-system,sans-serif;
    background:var(--bg); color:var(--ink);
    overflow-x:hidden;
    background-image:
      radial-gradient(900px 500px at 12% -10%, rgba(124,92,255,.28), transparent 60%),
      radial-gradient(800px 500px at 92% 10%, rgba(255,77,141,.22), transparent 60%),
      linear-gradient(180deg, var(--bg), #0e0816 60%, #0a070f);
  }
  /* аниме-гранж зерно */
  body::before{
    content:""; position:fixed; inset:0; pointer-events:none; z-index:999;
    background-image:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='160' height='160'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2'/><feColorMatrix values='0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0.5 0'/></filter><rect width='100%25' height='100%25' filter='url(%23n)' opacity='0.5'/></svg>");
    opacity:.35; mix-blend-mode:overlay;
  }
  a{color:var(--neon); text-decoration:none}
  .wrap{max-width:1100px; margin:0 auto; padding:0 24px}

  /* ── Hero ── */
  header{
    position:relative; min-height:92vh; display:flex; align-items:center;
    border-bottom:1px solid var(--line); overflow:hidden;
  }
  header::after{
    content:""; position:absolute; inset:0;
    background:linear-gradient(180deg, transparent 40%, rgba(10,7,15,.9) 80%);
  }
  .kanji{
    position:absolute; right:0; top:-60px; font-size:340px; line-height:.8;
    font-weight:900; color:rgba(255,77,141,.10); letter-spacing:-4px;
    font-family:'Yu Mincho',Georgia,serif; pointer-events:none; z-index:0;
  }
  .hero-text{position:relative; z-index:1; max-width:760px}
  .kicker{
    display:inline-block; font-size:13px; letter-spacing:.34em; text-transform:uppercase;
    color:var(--gold); border:1px solid var(--line); padding:6px 14px;
    border-radius:999px; margin-bottom:26px;
  }
  h1{
    font-size:clamp(40px,7vw,84px); line-height:.98; font-weight:900;
    letter-spacing:-2px;
  }
  h1 .accent{color:var(--neon); text-shadow:0 0 34px rgba(255,77,141,.55)}
  h1 .muted{color:#b9a6d6; font-weight:600}
  .sub{
    margin-top:22px; font-size:18px; line-height:1.6; color:#cfc0ea;
    max-width:560px;
  }
  .scroll-hint{
    position:absolute; left:50%; bottom:26px; transform:translateX(-50%);
    z-index:2; font-size:12px; letter-spacing:.25em; color:#9d8bb8;
    display:flex; flex-direction:column; align-items:center; gap:10px;
  }
  .scroll-hint span{animation:drop 1.8s ease-in-out infinite}
  @keyframes drop{0%,100%{transform:translateY(0); opacity:.5}50%{transform:translateY(10px); opacity:1}}

  /* ── Общие секции ── */
  section{padding:96px 0; position:relative}
  .sec-head{display:flex; align-items:baseline; gap:18px; margin-bottom:44px}
  .sec-no{
    font-size:15px; font-weight:800; letter-spacing:.22em; color:var(--neon);
    border:1px solid var(--line); padding:4px 12px; border-radius:6px;
  }
  .sec-title{font-size:clamp(26px,4vw,44px); font-weight:800; letter-spacing:-.5px}
  .sec-title em{font-style:normal; color:var(--gold)}

  /* ── Шкала времени ── */
  .tl{position:relative; padding-left:46px}
  .tl::before{
    content:""; position:absolute; left:14px; top:8px; bottom:8px;
    width:2px; background:linear-gradient(180deg, var(--neon), var(--neon2));
    box-shadow:0 0 18px rgba(255,77,141,.5);
  }
  .era{position:relative; margin-bottom:58px}
  .era::before{
    content:""; position:absolute; left:-46px; top:6px; width:14px; height:14px;
    border-radius:50%; background:var(--gold); box-shadow:0 0 16px var(--gold);
    border:2px solid var(--bg);
  }
  .era.y::before{background:var(--neon); box-shadow:0 0 16px var(--neon)}
  .era.g::before{background:#6fe89a; box-shadow:0 0 16px #6fe89a}
  .era h3{
    font-size:24px; font-weight:800; letter-spacing:-.3px; margin-bottom:6px;
  }
  .era .years{font-size:13px; letter-spacing:.18em; color:var(--gold); text-transform:uppercase; margin-bottom:10px}
  .era p{color:#cfc0ea; line-height:1.65; max-width:680px}
  .era .plus{display:inline-block; margin-top:12px; font-size:14px; color:var(--ink)}
  .tag{
    display:inline-block; font-size:12px; letter-spacing:.08em;
    background:rgba(124,92,255,.16); border:1px solid rgba(124,92,255,.4);
    padding:3px 10px; border-radius:999px; margin-left:8px; vertical-align:2px;
  }

  /* ── Сетка эпох ── */
  .grid{display:grid; grid-template-columns:repeat(auto-fit,minmax(300px,1fr)); gap:22px}
  .card{
    background:linear-gradient(180deg, rgba(20,13,28,.6), rgba(10,7,15,.9));
    border:1px solid var(--line); border-radius:16px; padding:26px 22px;
    position:relative; overflow:hidden; transition:transform .28s ease, border-color .28s ease;
  }
  .card:hover{transform:translateY(-6px); border-color:rgba(255,77,141,.55)}
  .card .ico{font-size:30px; margin-bottom:14px}
  .card h4{font-size:19px; font-weight:800; margin-bottom:4px}
  .card .yr{font-size:12px; letter-spacing:.16em; color:#9d8bb8; text-transform:uppercase}
  .card p{font-size:14.5px; line-height:1.6; color:#cfc0ea; margin-top:12px}
  .card .line{position:absolute; left:0; top:0; bottom:0; width:3px}
  .card.n1 .line{background:var(--neon)} .card.n2 .line{background:var(--neon2)}
  .card.n3 .line{background:var(--gold)} .card.n4 .line{background:#6fe89a}

  /* ── Цитата / веха ── */
  .quote{
    border-left:3px solid var(--neon); background:rgba(20,13,28,.55);
    border-radius:0 12px 12px 0; padding:22px 28px; margin:34px 0;
    font-size:18px; line-height:1.6; color:#e8dbff;
  }
  .quote small{display:block; margin-top:10px; color:#9d8bb8; font-size:13px; letter-spacing:.06em}

  /* ── Таблица вех ── */
  table{width:100%; border-collapse:collapse; font-size:14.5px}
  th,td{text-align:left; padding:14px 16px; border-bottom:1px solid rgba(255,255,255,.07)}
  th{color:var(--gold); font-size:12px; letter-spacing:.18em; text-transform:uppercase; font-weight:700}
  td.yr{color:var(--neon); font-weight:700; white-space:nowrap}
  tr:hover td{background:rgba(124,92,255,.08)}

  /* ── Футер ── */
  footer{padding:56px 0 34px; border-top:1px solid var(--line); color:#9d8bb8; font-size:14px}
  footer .row{display:flex; justify-content:space-between; gap:16px; flex-wrap:wrap}
  footer b{color:var(--ink)}

  @media (max-width:640px){
    section{padding:64px 0}
    .kanji{display:none}
    .sec-head{flex-direction:column; gap:8px}
  }
</style>
</head>
<body>

<header>
  <div class="kanji">突入</div>
  <div class="wrap">
    <div class="hero-text">
      <span class="kicker">Хроника · 1999–2026</span>
      <h1>От <span class="accent">мода</span> для Half-Life<br>до <span class="muted">главного</span> шутера планеты</h1>
      <p class="sub">Двадцать семь лет одной идеи: две команды, бомба, заложники, экономика раунда — и миллионы людей, которые так и не перестали спорить, какая версия лучше.</p>
    </div>
  </div>
  <div class="scroll-hint"><span>▼</span>листай</div>
</header>

<!-- 1999: рождение -->
<section>
  <div class="wrap">
    <div class="sec-head"><span class="sec-no">01</span><h2 class="sec-title">Бета. <em>19 июня 1999</em></h2></div>
    <div class="tl">
      <div class="era">
        <div class="years">1999 · Half-Life SDK</div>
        <h3>Мин «Gooseman» Ли и Джесс «Cliffe» Клифф делают мод <span class="tag">4 карты</span><span class="tag">9 стволов</span></h3>
        <p>Студент-программист Мин Ли хотел тактический шутер, где важнее думать, чем быстро бегать. Valve открыла SDK для Half-Life — и за полтора месяца появилась бета 1.0: один режим (спасение заложников), карты cs_siege, cs_mansion, cs_wpndepot, cs_prison и арсенал из девяти пушек. Мод расходился бесплатно — в России его носили на жёстких дисках от квартиры к квартире.</p>
        <p class="plus">▸ 27 июня — бета 1.1: стабильный сервер, правки оружия · 16 сентября — бета 3.1: раздельные осколочная и световая гранаты</p>
      </div>
      <div class="era y">
        <div class="years">5 ноября 1999 · BETA 4.0</div>
        <h3>Появляется сценарий <span class="tag">«заложи бомбу»</span></h3>
        <p>Тот самый режим, который станет лицом серии на четверть века. Добавлены Sig P228 и Steyr Scout. В 4.0 у игры впервые два разных способа выиграть раунд — и это раздвоение определило всю её тактику.</p>
      </div>
      <div class="era g">
        <div class="years">9 ноября 2000</div>
        <h3>Counter-Strike 1.0 — самостоятельная игра</h3>
        <p>Valve наняла обоих авторов и выкупила права. Мод стал отдельным продуктом. Дальше — семнадцать бета-версий, и каждая что-то чинила в балансе: пробивная способность пули, радиокоманды, «ignoreradio» для тех, кто устал от командования.</p>
      </div>
    </div>
  </div>
</section>

<!-- 2001–2004: киберспорт и 1.6 -->
<section style="background:rgba(20,13,28,.55)">
  <div class="wrap">
    <div class="sec-head"><span class="sec-no">02</span><h2 class="sec-title">1.6 и <em>золотой век</em> компьютерных клубов</h2></div>
    <div class="grid">
      <div class="card n1"><div class="line"></div><div class="ico">🎯</div><h4>Киберспорт с 2001-го</h4><div class="yr">WCG · CPL · Cyberathlete</div>
      <p>Первые крупные чемпионаты — ещё по «оригинальной» CS. Призовые фонды дорастают до сотен тысяч долларов; Counter-Strike встаёт в один ряд со Starcraft, Warcraft III и Quake 3.</p></div>
      <div class="card n2"><div class="line"></div><div class="ico">🛠️</div><h4>15 сентября 2003 — CS 1.6</h4><div class="yr">релиз, переживший всех</div>
      <p>Финальная доработка версий 1.0–1.5. Именно 1.6 стала «золотым стандартом»: на ней выросло поколение, убегавшее с уроков в клубы, и она до сих пор держит онлайн в клубах и на серверах.</p></div>
      <div class="card n3"><div class="line"></div><div class="ico">⚔️</div><h4>2004 — раскол</h4><div class="yr">Condition Zero · Source</div>
      <p>Condition Zero (23 марта 2004) — почти та же 1.6 на другом движке, главная неудача серии. Source (7 октября 2004) — ремейк на новом движке: понравился не всем. WCG в 2005-м пересел на Source, а в 2006-м вернулся к 1.6.</p></div>
      <div class="card n4"><div class="line"></div><div class="ico">🗺️</div><h4>Карты, которые стали языком</h4><div class="yr">Dust2 · Mansion · Office</div>
      <p>Легендарный маппул, который до сих пор цитируют: cs_mansion из беты, de_dust2 как икона, Office как эталон «заложников». Названия карт стали словарём целого поколения.</p></div>
    </div>
    <div class="quote">«В 1.6 рубились школьники, убегавшие с уроков, — и именно с этой версии Counter-Strike начинает идти по планете победоносным киберспортивным шагом.»<small>— из юбилейных хроник серии, к 20-летию игры</small></div>
  </div>
</section>

<!-- 2012–2023: GO -->
<section>
  <div class="wrap">
    <div class="sec-head"><span class="sec-no">03</span><h2 class="sec-title">Global Offensive. <em>Одиннадцать лет</em> главным шутером</h2></div>
    <div class="tl">
      <div class="era">
        <div class="years">2012 · CS:GO</div>
        <h3>Версия, которая помирила фанатов <span class="tag">скины · кейсы</span></h3>
        <p>Valve взяла лучшее от 1.6 и Source и добавила соревновательный режим как основу профессиональной сцены. Появились скины, кейсы и торговля предметами — игра стала ещё и экономической платформой. Следующие 11 лет именно GO был главным шутером планеты.</p>
      </div>
      <div class="era y">
        <div class="years">2012–2023 · сцена</div>
        <h3>Сотни тысяч долларов призовых, миллионный онлайн</h3>
        <p>Сформировались профессиональные команды, стадионные мейджоры, рынок скинов с миллиардными оборотами. К 2025-му одновременный онлайн CS2 превысил 1,8 млн игроков — сцена, которую заложил GO, никуда не делась.</p>
      </div>
    </div>
  </div>
</section>

<!-- 2023–2026: CS2 -->
<section style="background:rgba(20,13,28,.55)">
  <div class="wrap">
    <div class="sec-head"><span class="sec-no">04</span><h2 class="sec-title">Counter-Strike 2. <em>27 сентября 2023</em></h2></div>
    <div class="grid">
      <div class="card n1"><div class="line"></div><div class="ico">🚀</div><h4>Source 2</h4><div class="yr">«крупнейший технический скачок в истории серии»</div>
      <p>Бесплатное обновление, навсегда заменившее CS:GO в Steam: весь инвентарь и прогресс перенеслись. Карты пересобраны с нуля инструментами Source 2, физически достоверный рендеринг света и теней.</p></div>
      <div class="card n2"><div class="line"></div><div class="ico">💨</div><h4>Объёмные дымы</h4><div class="yr">новая механика</div>
      <p>Дым от гранат — динамические объёмные частицы: взаимодействуют со светом, реагируют на выстрелы и взрывы. Пули и гранаты разгоняют дым — тактика на смоках переписана заново.</p></div>
      <div class="card n3"><div class="line"></div><div class="ico">⏱️</div><h4>Sub-tick</h4><div class="yr">регистрация попаданий</div>
      <p>Новая клиент-серверная архитектура: передвижение, стрельба и броски гранат регистрируются между тиками сервера. Плюс звуковой радар — информацию теперь даёт и звук.</p></div>
      <div class="card n4"><div class="line"></div><div class="ico">🗺️</div><h4>Маппул в движении</h4><div class="yr">февраль 2024</div>
      <p>Из активного пула убрали Overpass, вернули Dust II. Первый крупный патч после релиза, обновление Inferno — Valve продолжает двигать игру, а не замораживает её.</p></div>
    </div>
  </div>
</section>

<!-- Сводная таблица -->
<section>
  <div class="wrap">
    <div class="sec-head"><span class="sec-no">05</span><h2 class="sec-title">Все вехи <em>одной таблицей</em></h2></div>
    <table>
      <tr><th>Год</th><th>Версия</th><th>Что изменила</th></tr>
      <tr><td class="yr">19.06.1999</td><td>Beta 1.0</td><td>Мод для Half-Life: заложники, 4 карты, 9 стволов. Бесплатно, вирусно.</td></tr>
      <tr><td class="yr">05.11.1999</td><td>Beta 4.0</td><td>Режим «заложи бомбу», Sig P228, Steyr Scout.</td></tr>
      <tr><td class="yr">09.11.2000</td><td>CS 1.0</td><td>Отдельная игра: Valve наняла авторов и выкупила права.</td></tr>
      <tr><td class="yr">2001</td><td>Киберспорт</td><td>WCG / CPL — первые крупные чемпионаты, сотни тысяч $ призовых.</td></tr>
      <tr><td class="yr">15.09.2003</td><td>CS 1.6</td><td>«Золотой стандарт». Самая популярная и долгоживущая версия.</td></tr>
      <tr><td class="yr">23.03.2004</td><td>Condition Zero</td><td>Практически 1.6 на другом движке — главная неудача серии.</td></tr>
      <tr><td class="yr">07.10.2004</td><td>Source</td><td>Ремейк на Source: смутил фанатов, WCG в 2006-м вернулся к 1.6.</td></tr>
      <tr><td class="yr">2012</td><td>CS:GO</td><td>Соревновательный режим, скины и кейсы. 11 лет — главный шутер планеты.</td></tr>
      <tr><td class="yr">22.03.2023</td><td>Анонс CS2</td><td>Слухи подтвердились: перенос GO на Source 2.</td></tr>
      <tr><td class="yr">27.09.2023</td><td>CS2 релиз</td><td>Бесплатная замена CS:GO в Steam: дымы, sub-tick, Source 2, инвентарь сохранён.</td></tr>
      <tr><td class="yr">2024–2026</td><td>CS2 живёт</td><td>Патчи маппула (вернули Dust II), онлайн 1,8 млн — серия не останавливается.</td></tr>
    </table>
  </div>
</section>

<footer>
  <div class="wrap">
    <div class="row">
      <div><b>Counter-Strike · 1999–2026</b><br>Хроника в аниме-стиле · один файл, без зависимостей</div>
      <div style="text-align:right">Двадцать семь лет одной идеи.<br>Две команды. Бомба. Заложники. Экономика раунда.</div>
    </div>
  </div>
</footer>

</body>
</html>
