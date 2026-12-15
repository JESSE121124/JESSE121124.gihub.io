<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>哈尔滨专业大饼批发 FC | 官方网站</title>
<link rel="stylesheet" href="https://miaoda.feishu.cn/fonts/css2?family=Noto+Sans+SC:wght@300;400;500;700;900&family=Barlow+Condensed:wght@600;700&display=swap">
<style>
  :root{
    --navy:#0d1a2b;
    --navy-2:#13263d;
    --navy-3:#1b3552;
    --accent:#6c9bd6;
    --accent-2:#3d6fa8;
    --gold:#e8b84b;
    --text:#eef3f8;
    --muted:#9db4c9;
    --line:rgba(255,255,255,.12);
    --card:#16293f;
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{
    font-family:"Noto Sans SC",system-ui,-apple-system,sans-serif;
    background:var(--navy);color:var(--text);line-height:1.6;
  }
  .wrap{max-width:1180px;margin:0 auto;padding:0 24px}
  h1,h2,h3{font-family:"Barlow Condensed","Noto Sans SC",sans-serif;letter-spacing:.5px}
  a{color:inherit;text-decoration:none}

  /* ===== 顶部导航 ===== */
  header.topbar{
    position:sticky;top:0;z-index:50;
    background:rgba(13,26,43,.92);backdrop-filter:blur(10px);
    border-bottom:1px solid var(--line);
  }
  .nav{display:flex;align-items:center;justify-content:space-between;height:64px}
  .brand{display:flex;align-items:center;gap:12px}
  .crest{
    width:42px;height:42px;border-radius:50%;
    background:#fff;
    display:flex;align-items:center;justify-content:center;
    border:1px solid var(--line);overflow:hidden;flex:0 0 auto;
  }
  .crest img{width:100%;height:100%;object-fit:contain;padding:2px}
  .brand-name{font-weight:700;font-size:18px}
  .brand-name small{display:block;font-size:11px;color:var(--muted);letter-spacing:2px}
  nav.menu{display:flex;gap:28px}
  nav.menu a{font-size:15px;color:var(--muted);transition:.2s}
  nav.menu a:hover{color:var(--text)}
  .burger{display:none;background:none;border:0;color:var(--text);font-size:26px;cursor:pointer}

  /* ===== 首屏横幅 ===== */
  .hero{position:relative;min-height:78vh;display:flex;align-items:center;overflow:hidden}
  .hero-bg{position:absolute;inset:0;background:url("https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/OeI0bnwE2opx2Tx3lbUcl1NDnzc") center/cover no-repeat;opacity:.5}
  .hero-bg::after{content:"";position:absolute;inset:0;background:linear-gradient(90deg,rgba(13,26,43,.95) 20%,rgba(13,26,43,.35) 70%,rgba(13,26,43,.15))}
  .hero-inner{position:relative;z-index:2;padding:80px 0;max-width:620px}
  .hero-tag{display:inline-block;padding:6px 14px;border:1px solid var(--accent);color:var(--accent);border-radius:20px;font-size:13px;margin-bottom:22px}
  .hero h1{font-size:clamp(38px,6vw,64px);line-height:1.05;font-weight:700;text-transform:uppercase}
  .hero p{margin:18px 0 30px;color:var(--muted);font-size:17px}
  .btn-row{display:flex;gap:14px;flex-wrap:wrap}
  .btn{padding:13px 26px;border-radius:4px;font-weight:700;font-size:15px;cursor:pointer;border:1px solid transparent;transition:.2s}
  .btn-primary{background:var(--accent-2);color:#fff}
  .btn-primary:hover{background:var(--accent)}
  .btn-ghost{border-color:var(--line);color:var(--text)}
  .btn-ghost:hover{border-color:var(--accent)}

  /* ===== 区块通用 ===== */
  section{padding:70px 0}
  .sec-head{display:flex;align-items:baseline;justify-content:space-between;margin-bottom:30px;flex-wrap:wrap;gap:10px}
  .sec-head h2{font-size:32px;text-transform:uppercase}
  .sec-head h2 span{color:var(--accent)}
  .sec-more{color:var(--muted);font-size:14px}
  .sec-more:hover{color:var(--text)}

  /* ===== 赛程赛果 ===== */
  .fixtures{display:grid;grid-template-columns:repeat(auto-fill,minmax(320px,1fr));gap:18px}
  .fx-card{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:20px;transition:.2s}
  .fx-card:hover{border-color:var(--accent);transform:translateY(-3px)}
  .fx-date{font-size:13px;color:var(--muted);margin-bottom:14px;display:flex;justify-content:space-between}
  .fx-teams{display:flex;align-items:center;justify-content:space-between;gap:10px}
  .team{display:flex;flex-direction:column;align-items:center;gap:8px;flex:1;font-size:15px}
  .team .tm-name{text-align:center}
  .score{font-family:"Barlow Condensed",sans-serif;font-size:30px;font-weight:700;color:var(--gold)}
  .fx-meta{margin-top:14px;padding-top:14px;border-top:1px solid var(--line);display:flex;justify-content:space-between;font-size:13px;color:var(--muted)}
  .badge-win{color:#5ec98a}
  .badge-draw{color:var(--muted)}
  .badge-lose{color:#e07a7a}

  /* ===== 球员数据榜 ===== */
  .stats{display:grid;grid-template-columns:repeat(auto-fill,minmax(330px,1fr));gap:18px}
  .stat-card{background:var(--card);border:1px solid var(--line);border-radius:10px;overflow:hidden}
  .stat-card .st-head{padding:16px 20px;border-bottom:1px solid var(--line);display:flex;justify-content:space-between;align-items:center}
  .stat-card .st-head h3{font-size:20px}

  /* ===== 赛事战绩分组 ===== */
  .comp-list{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:18px}
  .comp-card{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:20px}
  .comp-title{font-size:19px;font-weight:700;color:var(--gold);padding-bottom:12px;margin-bottom:6px;border-bottom:1px solid var(--line);letter-spacing:.5px}
  .table-row{display:grid;grid-template-columns:40px 1fr 60px 60px;gap:8px;padding:14px 20px;align-items:center;border-bottom:1px solid rgba(255,255,255,.06)}
  .table-row:last-child{border-bottom:0}
  .table-row .rank{font-family:"Barlow Condensed",sans-serif;font-size:20px;color:var(--muted)}
  .table-row.top .rank{color:var(--gold)}
  .p-name{font-weight:500}
  .p-pos{font-size:12px;color:var(--muted)}
  .num{text-align:center;font-family:"Barlow Condensed",sans-serif;font-size:20px;font-weight:700}
  .num small{display:block;font-size:11px;color:var(--muted);font-weight:400}

  /* ===== 图集 ===== */
  .gallery{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:16px}
  .g-item{position:relative;border-radius:10px;overflow:hidden;aspect-ratio:16/10}
  .g-item img{width:100%;height:100%;object-fit:cover;transition:.35s}
  .g-item:hover img{transform:scale(1.06)}
  .g-item .cap{position:absolute;left:0;right:0;bottom:0;padding:30px 16px 12px;background:linear-gradient(transparent,rgba(0,0,0,.8));font-size:14px}
  .g-item{cursor:zoom-in}

  /* ===== 灯箱放大 ===== */
  #lightbox{position:fixed;inset:0;z-index:100;background:rgba(0,0,0,.92);display:none;align-items:center;justify-content:center;padding:36px;cursor:zoom-out}
  #lightbox.open{display:flex}
  #lightbox img{max-width:100%;max-height:100%;object-fit:contain;border-radius:8px;box-shadow:0 10px 40px rgba(0,0,0,.5)}
  .lb-close{position:absolute;top:18px;right:26px;color:#fff;font-size:34px;cursor:pointer;line-height:1;z-index:2;user-select:none}
  .lb-caption{position:absolute;bottom:22px;left:0;right:0;text-align:center;color:#eee;font-size:15px;letter-spacing:.5px}

  /* ===== 视频 ===== */
  .videos{display:grid;grid-template-columns:repeat(auto-fill,minmax(340px,1fr));gap:18px}
  .v-card{background:var(--card);border:1px solid var(--line);border-radius:10px;overflow:hidden}
  .v-thumb{position:relative;aspect-ratio:16/9;cursor:pointer}
  .v-thumb img{width:100%;height:100%;object-fit:cover}
  .v-thumb video{width:100%;height:100%;object-fit:cover;background:#000;display:block}
  .play{position:absolute;inset:0;display:flex;align-items:center;justify-content:center}
  .play-circle{width:60px;height:60px;border-radius:50%;background:rgba(13,26,43,.6);border:1px solid rgba(255,255,255,.5);display:flex;align-items:center;justify-content:center;transition:.2s}
  .v-thumb:hover .play-circle{background:var(--accent-2)}
  .play-tri{width:0;height:0;border-left:16px solid #fff;border-top:10px solid transparent;border-bottom:10px solid transparent;margin-left:4px}
  .v-dur{position:absolute;right:12px;bottom:12px;background:rgba(0,0,0,.7);padding:3px 9px;border-radius:4px;font-size:12px}
  .v-info{padding:16px}
  .v-info h3{font-size:17px;margin-bottom:6px}
  .v-info p{font-size:13px;color:var(--muted)}

  /* ===== 积分榜（附加） ===== */
  .table-wrap{background:var(--card);border:1px solid var(--line);border-radius:10px;overflow-x:auto}
  table{width:100%;border-collapse:collapse;min-width:560px}
  thead th{font-size:13px;color:var(--muted);font-weight:500;padding:14px 16px;text-align:right;border-bottom:1px solid var(--line)}
  thead th:first-child,thead th:nth-child(2){text-align:left}
  tbody td{padding:14px 16px;text-align:right;border-bottom:1px solid rgba(255,255,255,.06)}
  tbody td:first-child,tbody td:nth-child(2){text-align:left}
  tbody tr:hover{background:rgba(255,255,255,.03)}
  .pos{font-family:"Barlow Condensed",sans-serif;font-size:18px;color:var(--muted)}
  .club{font-weight:500}
  .pts{font-weight:700;color:var(--gold)}

  /* ===== 阵容名单 ===== */
  .squad-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:16px}
  .sq-card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:14px;display:flex;align-items:center;gap:14px;transition:.2s}
  .sq-card:hover{border-color:var(--accent);transform:translateY(-3px)}
  .sq-avatar{width:66px;height:66px;border-radius:12px;overflow:hidden;flex:0 0 66px;background:var(--navy-3)}
  .sq-avatar img{width:100%;height:100%;object-fit:cover;display:block}
  .sq-info{flex:1;min-width:0}
  .sq-name{font-size:17px;font-weight:700;display:flex;align-items:baseline;gap:8px}
  .sq-num{font-family:"Barlow Condensed",sans-serif;font-size:16px;font-weight:700;color:var(--gold)}
  .sq-role{display:inline-block;margin-top:6px;font-size:12px;padding:3px 10px;border-radius:12px;border:1px solid var(--line);color:var(--muted)}
  .sq-role.captain{color:var(--gold);border-color:var(--gold)}
  .sq-role.gk{color:#7fb8e8;border-color:#3d6fa8}
  .sq-role.coach{color:#5ec98a;border-color:#2f7d54}
  .sq-role.leader{color:#c9a1e8;border-color:#6b4a86}
  .empty-tip{padding:30px 20px;text-align:center;color:var(--muted);font-size:14px}

  /* ===== 赞助商 ===== */
  .sponsor-band{padding:36px 0}
  .sponsor-label{text-align:center;font-size:13px;letter-spacing:3px;color:var(--muted);margin-bottom:18px}
  .sponsor-card{max-width:440px;margin:0 auto;background:transparent;border:0;padding:0;box-shadow:none}
  .sponsor-card img{width:100%;height:auto;display:block;object-fit:contain;filter:drop-shadow(0 4px 12px rgba(0,0,0,.35))}
  .sponsor-name{text-align:center;margin-top:14px;color:var(--muted);font-size:13px;letter-spacing:1px}

  /* ===== 页脚 ===== */
  footer{background:#09131f;padding:40px 0;border-top:1px solid var(--line)}
  .foot{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:16px}
  .foot .muted{color:var(--muted);font-size:13px}
  .foot-links{display:flex;gap:20px}
  .foot-links a{color:var(--muted);font-size:14px}
  .foot-links a:hover{color:var(--text)}

  /* ===== 响应式 ===== */
  @media (max-width:760px){
    nav.menu{display:none;position:absolute;top:64px;left:0;right:0;background:var(--navy-2);flex-direction:column;padding:18px 24px;gap:18px;border-bottom:1px solid var(--line)}
    nav.menu.open{display:flex}
    .burger{display:block}
    section{padding:48px 0}
  }
</style>
</head>
<body>

<!-- ===== 顶部导航 ===== -->
<header class="topbar">
  <div class="wrap nav">
    <a class="brand" href="#top">
      <div class="crest"><img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/Hbd5bzjAno3La1xnDWVcACyEnGf" alt="队徽"></div>
      <div class="brand-name">哈尔滨专业大饼批发 FC<small>DBFC · OFFICIAL</small></div>
    </a>
    <button class="burger" id="burger" aria-label="菜单">☰</button>
    <nav class="menu" id="menu">
      <a href="#fixtures">赛程</a>
      <a href="#squad">阵容</a>
      <a href="#stats">球员数据</a>
      <a href="#gallery">图集</a>
      <a href="#videos">视频</a>
      <a href="#table">战绩</a>
    </nav>
  </div>
</header>

<!-- ===== 首屏 ===== -->
<div class="hero" id="top">
  <div class="hero-bg"></div>
  <div class="wrap hero-inner">
    <span class="hero-tag">2026 赛季 · 冬季休赛期</span>
    <h1>我爱吃饼<br>我爱吐饼</h1>
    <p>哈尔滨专业大饼批发 FC 官方网站：查看最新赛程赛果、球队阵容、比赛图集与精彩集锦，和我们一起战斗到底。</p>
    <div class="btn-row">
      <a class="btn btn-primary" href="#fixtures">查看赛程</a>
      <a class="btn btn-ghost" href="#stats">数据榜</a>
    </div>
  </div>
</div>

<!-- ===== 赞助商 ===== -->
<section class="sponsor-band">
  <div class="wrap">
    <div class="sponsor-label">官方赞助商 · OFFICIAL SPONSOR</div>
    <div class="sponsor-card">
      <img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/O0EDbjLLbopxMixoyyIcryUWnPd" alt="辣不二 地道川菜 1954">
      <div class="sponsor-name">辣不二 · 地道川菜 Since 1954</div>
    </div>
  </div>
</section>

<!-- ===== 赛程赛果 ===== -->
<section id="fixtures">
  <div class="wrap">
    <div class="sec-head">
      <h2>赛程 <span>赛果</span></h2>
      <a class="sec-more" href="#table">战绩概览 →</a>
    </div>
    <div class="fixtures" id="fixtureList"></div>
  </div>
</section>

<!-- ===== 阵容名单 ===== -->
<section id="squad" style="background:var(--navy-2)">
  <div class="wrap">
    <div class="sec-head">
      <h2>球队 <span>阵容</span></h2>
      <a class="sec-more" href="#stats">球员数据 →</a>
    </div>
    <div class="squad-grid" id="squadList"></div>
  </div>
</section>

<!-- ===== 球员数据榜 ===== -->
<section id="stats" style="background:var(--navy-2)">
  <div class="wrap">
    <div class="sec-head">
      <h2>球员 <span>数据榜</span></h2>
      <a class="sec-more" href="#gallery">更多画面 →</a>
    </div>
    <div class="stats">
      <div class="stat-card">
        <div class="st-head"><h3>射手榜</h3><span style="color:var(--muted);font-size:13px">赛季进球</span></div>
        <div id="goalsList"></div>
      </div>
      <div class="stat-card">
        <div class="st-head"><h3>助攻榜</h3><span style="color:var(--muted);font-size:13px">赛季助攻</span></div>
        <div id="assistsList"></div>
      </div>
    </div>
  </div>
</section>

<!-- ===== 图集 ===== -->
<section id="gallery">
  <div class="wrap">
    <div class="sec-head">
      <h2>比赛 <span>图集</span></h2>
      <a class="sec-more" href="#videos">精彩视频 →</a>
    </div>
    <div class="gallery">
      <div class="g-item"><img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/OeI0bnwE2opx2Tx3lbUcl1NDnzc" alt="全队合影"><div class="cap">全队合影 · 2026 赛季</div></div>
      <div class="g-item"><img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/TIM7b0sn0o9jGRxiavxcdOxznug" alt="大饼杯夺冠"><div class="cap">2026 秋季大饼杯夺冠！</div></div>
      <div class="g-item"><img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/FXSdbzybho2RMOxpJK6cpcLcnph" alt="赛前合影"><div class="cap">vs 哈尔滨冰魂 · 赛前合影</div></div>
      <div class="g-item"><img src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/Exx5bsjonoA63lxhHmucgqcNnNb" alt="大饼牛逼"><div class="cap">大饼牛逼！</div></div>
    </div>
  </div>
</section>

<!-- ===== 视频 ===== -->
<section id="videos" style="background:var(--navy-2)">
  <div class="wrap">
    <div class="sec-head">
      <h2>精彩 <span>集锦</span></h2>
    </div>
    <div class="videos">
      <div class="v-card">
        <div class="v-thumb">
          <video controls preload="metadata" poster="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/TqYPbL7zdovh0hx5ESDcbRttnTg" src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/Si24bEYwjoTyboxUQRcc82Sinyf"></video>
          <span class="v-dur">00:13</span>
        </div>
        <div class="v-info">
          <h3>孙艺博点球击中左侧门柱</h3>
          <p>主罚点球，皮球击中左侧门柱弹出</p>
        </div>
      </div>
      <div class="v-card">
        <div class="v-thumb">
          <video controls preload="metadata" poster="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/GaONbOqM0oFQNtx5LQFctsdSnKe" src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/FlUlbkHYyoJ8XPxKAYccg7J8nLg"></video>
          <span class="v-dur">00:17</span>
        </div>
        <div class="v-info">
          <h3>张翀点球稍稍高出横梁</h3>
          <p>主罚点球，皮球稍稍高出横梁</p>
        </div>
      </div>
      <div class="v-card">
        <div class="v-thumb">
          <video controls preload="metadata" poster="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/V6O1bNnRooKVymxyjoqcuojynhg" src="https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/HlUobOzxSoupyCx5GkBc3FXFnvh"></video>
          <span class="v-dur">02:30</span>
        </div>
        <div class="v-info">
          <h3>同款首发出场动画幕后</h3>
          <p>首发阵容出场动画幕后记录</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ===== 赛事战绩（按赛事分组） ===== -->
<section id="table">
  <div class="wrap">
    <div class="sec-head">
      <h2>赛事 <span>战绩</span></h2>
    </div>
    <div class="comp-list" id="compList"></div>
  </div>
</section>

<!-- ===== 页脚 ===== -->
<footer>
  <div class="wrap foot">
    <div class="muted">© 2026 哈尔滨专业大饼批发 FC · 大饼杯赛程与战绩持续更新。</div>
    <div class="foot-links">
      <a href="#fixtures">赛程</a>
      <a href="#stats">数据</a>
      <a href="#gallery">图集</a>
      <a href="#videos">视频</a>
    </div>
  </div>
</footer>

<!-- ===== 照片放大灯箱 ===== -->
<div id="lightbox">
  <span class="lb-close" id="lbClose">×</span>
  <img id="lbImg" src="" alt="">
  <div class="lb-caption" id="lbCaption"></div>
</div>

<script>
  /* ===== 大饼杯赛程赛果（最新在最上） ===== */
  const fixtures = [
    {date:"11/29", home:"大饼 FC", away:"白鹰俱乐部", score:"13 - 30", status:"lose", venue:"友谊赛", round:"友谊赛"},
    {date:"11/15", home:"大饼 FC", away:"皇家阿勒锦", score:"4 - 2", status:"win", venue:"大饼杯 · 总决赛", round:"总决赛"},
    {date:"11/01", home:"大饼 FC", away:"皇家海康智博", score:"20 - 4", status:"win", venue:"大饼杯", round:"第三轮"},
    {date:"10/25", home:"大饼 FC", away:"皇城海豹", score:"3 - 0", status:"win", venue:"大饼杯", round:"第二轮"},
    {date:"10/18", home:"大饼 FC", away:"皇家阿勒锦", score:"0 - 1", status:"lose", venue:"大饼杯", round:"第一轮"}
  ];

  const goals = [];
  const assists = [];

  /* ===== 球队阵容（2026 赛季名单） ===== */
  const DEF_AV = "https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/P8E4bG9b7oZL2ixZS0rcgThZnQe";
  const squad = [
    {num:"—", name:"何冠霖", role:"coach", roleText:"教练", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/BPsgbwlHFoVfwrxkuewcZ4ZJnCb"},
    {num:"2", name:"寇鑫朴", role:"player", roleText:"队员", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/OrIebOD7yotVaxxuJCecbMO2n7f"},
    {num:"4", name:"王淞", role:"player", roleText:"队员", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/AQxebVXR7oOcNWxukRnc0EwMnyd"},
    {num:"6", name:"满全智", role:"player", roleText:"队员", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/X11PbuOHso3zIUxQBrOcK6Klnze"},
    {num:"7", name:"孙艺博", role:"player", roleText:"队员", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/TAUIbirevonHSHxTV4BcIuYEnZe"},
    {num:"8", name:"张骏骐", role:"player", roleText:"队员", avatar:DEF_AV},
    {num:"9", name:"杨楚熙", role:"player", roleText:"队员", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/Edufb2VSNoZCHrxYtTecgdqin1g"},
    {num:"10", name:"佟雨航", role:"player", roleText:"队员", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/FzRsb3lJCoQuILx2Lrzcon7vnUd"},
    {num:"11", name:"张翀", role:"captain", roleText:"队长", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/PsfEb8eFLoN9ITx4cOOc62Eynob"},
    {num:"14", name:"钟博丞", role:"player", roleText:"队员", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/OqVhbAARXoJlAyxKuwPcsHrunKe"},
    {num:"17", name:"韩尚锦", role:"player", roleText:"队员", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/NFfKbGGvDojgB2xpWFHcNaWfnzd"},
    {num:"19", name:"陈嘉璇", role:"player", roleText:"队员", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/DiBzbiHjHoYNx7xpbF8cVIbSnaf"},
    {num:"24", name:"张骏骁", role:"player", roleText:"队员", avatar:DEF_AV},
    {num:"27", name:"周正幻", role:"player", roleText:"队员", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/CifFbiqOSoxfelxkGMCc68MdnGb"},
    {num:"29", name:"张越然", role:"gk", roleText:"门将", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/JoorbxsoNonEkExe3xLcmmKhnTg"},
    {num:"42", name:"高志铭", role:"gk", roleText:"门将", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/L2O5bGcZiociO3xaERwcuoAcn1f"},
    {num:"47", name:"刘晋析", role:"leader", roleText:"领队", avatar:"https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/ElXZbT2u7ohUuRxRQ5Fc4fVende"}
  ];

  const statusMap = {win:"badge-win", draw:"badge-draw", lose:"badge-lose", next:""};
  const statusText = {win:"胜", draw:"平", lose:"负", next:"未赛"};

  /* ===== 各赛事战绩（友谊赛不单独列栏） ===== */
  const competitions = [
    {title:"2026 秋季大饼杯", matches:4, win:3, lose:1, gf:27, ga:7}
  ];

  /* 渲染赛程 */
  function renderFixtures(){
    document.getElementById("fixtureList").innerHTML = fixtures.map(f=>`
      <div class="fx-card">
        <div class="fx-date"><span>${f.round}</span><span>${f.date}</span></div>
        <div class="fx-teams">
          <div class="team"><div class="tm-name">${f.home}</div></div>
          <div class="score">${f.score}</div>
          <div class="team"><div class="tm-name">${f.away}</div></div>
        </div>
        <div class="fx-meta">
          <span>${f.venue}</span>
          <span class="${statusMap[f.status]}">${statusText[f.status]}</span>
        </div>
      </div>`).join("");
  }

  /* 渲染数据榜 */
  function renderStats(el, data, label){
    if(!data.length){
      document.getElementById(el).innerHTML = `<div class="empty-tip">${label}数据待更新</div>`;
      return;
    }
    document.getElementById(el).innerHTML = data.map((p,i)=>`
      <div class="table-row ${i===0?'top':''}">
        <div class="rank">${i+1}</div>
        <div><div class="p-name">${p.name}</div><div class="p-pos">${p.pos}</div></div>
        <div class="num">${p.num}<small>${label}</small></div>
        <div class="num">—</div>
      </div>`).join("");
  }

  /* 渲染阵容名单 */
  function renderSquad(){
    document.getElementById("squadList").innerHTML = squad.map(p=>`
      <div class="sq-card">
        <div class="sq-avatar"><img src="${p.avatar}" alt="${p.name}" loading="lazy"></div>
        <div class="sq-info">
          <div class="sq-name">${p.name}<span class="sq-num">#${p.num}</span></div>
          <span class="sq-role ${p.role}">${p.roleText}</span>
        </div>
      </div>`).join("");
  }

  /* 渲染赛事战绩分组 */
  function renderComp(){
    document.getElementById("compList").innerHTML = competitions.map(c=>`
      <div class="comp-card">
        <div class="comp-title">${c.title}</div>
        <div class="table-row"><div class="rank">—</div><div><div class="p-name">总场次</div></div><div class="num">${c.matches}<small>场</small></div><div class="num">—</div></div>
        <div class="table-row"><div class="rank">—</div><div><div class="p-name">胜 / 负</div></div><div class="num">${c.win} / ${c.lose}<small>场</small></div><div class="num">—</div></div>
        <div class="table-row"><div class="rank">—</div><div><div class="p-name">进球 / 失球</div></div><div class="num">${c.gf} / ${c.ga}<small>球</small></div><div class="num">—</div></div>
      </div>`).join("");
  }

  renderFixtures();
  renderSquad();
  renderComp();
  renderStats("goalsList", goals, "进球");
  renderStats("assistsList", assists, "助攻");

  /* 移动端菜单 */
  const burger=document.getElementById("burger"), menu=document.getElementById("menu");
  burger.addEventListener("click",()=>menu.classList.toggle("open"));
  menu.querySelectorAll("a").forEach(a=>a.addEventListener("click",()=>menu.classList.remove("open")));

  /* 照片放大灯箱 */
  const lightbox=document.getElementById("lightbox"),
        lbImg=document.getElementById("lbImg"),
        lbCaption=document.getElementById("lbCaption"),
        lbClose=document.getElementById("lbClose");
  document.querySelectorAll(".g-item img").forEach(img=>{
    img.addEventListener("click",()=>{
      lbImg.src=img.src;
      lbImg.alt=img.alt||"";
      const cap=img.closest(".g-item").querySelector(".cap");
      lbCaption.textContent=cap?cap.textContent:"";
      lightbox.classList.add("open");
      document.body.style.overflow="hidden";
    });
  });
  function closeLightbox(){
    lightbox.classList.remove("open");
    document.body.style.overflow="";
  }
  lbClose.addEventListener("click",closeLightbox);
  lightbox.addEventListener("click",e=>{ if(e.target===lightbox) closeLightbox(); });
  document.addEventListener("keydown",e=>{ if(e.key==="Escape") closeLightbox(); });
</script>
</body>
</html>
