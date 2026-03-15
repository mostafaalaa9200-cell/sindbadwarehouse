<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>StockPro — نظام إدارة المخزون</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<style>
:root{--bg:#0d0f14;--bg2:#13161d;--bg3:#1a1e28;--card:#1e2230;--card2:#252a38;--border:rgba(255,255,255,0.07);--border2:rgba(255,255,255,0.13);--text:#f0f2f7;--text2:#8b91a8;--text3:#4a5068;--blue:#4f8ef7;--blue-bg:rgba(79,142,247,0.1);--green:#2dd4a0;--green-bg:rgba(45,212,160,0.1);--red:#f05555;--red-bg:rgba(240,85,85,0.1);--amber:#f0a030;--amber-bg:rgba(240,160,48,0.1);--purple:#a78bfa;--purple-bg:rgba(167,139,250,0.1);--r:12px;--rs:8px;}
*{box-sizing:border-box;margin:0;padding:0;}
html,body{height:100%;overflow:hidden;}
body{font-family:-apple-system,'Segoe UI',Tahoma,Arial,sans-serif;background:var(--bg);color:var(--text);display:flex;}
.sb{width:232px;background:var(--bg2);border-left:1px solid var(--border);display:flex;flex-direction:column;flex-shrink:0;height:100vh;overflow-y:auto;}
.sb-logo{padding:22px 18px;border-bottom:1px solid var(--border);}
.logo-box{width:34px;height:34px;background:var(--blue);border-radius:9px;display:flex;align-items:center;justify-content:center;margin-bottom:9px;}
.logo-box svg{width:18px;height:18px;fill:white;}
.logo-t{font-size:14px;font-weight:600;}
.logo-s{font-size:11px;color:var(--text3);margin-top:2px;}
.sb-nav{padding:14px 10px;flex:1;}
.nav-sec{font-size:10px;color:var(--text3);letter-spacing:.8px;padding:0 8px;margin:14px 0 5px;}
.ni{display:flex;align-items:center;gap:9px;padding:8px 11px;border-radius:var(--rs);cursor:pointer;font-size:13px;color:var(--text2);transition:all .18s;margin-bottom:1px;user-select:none;}
.ni:hover{background:var(--card);color:var(--text);}
.ni.active{background:var(--blue-bg);color:var(--blue);}
.ni svg{width:15px;height:15px;flex-shrink:0;}
.nb{margin-right:auto;background:var(--red);color:white;font-size:10px;padding:1px 7px;border-radius:10px;font-weight:600;}
.sb-foot{padding:14px 10px;border-top:1px solid var(--border);}
.ua{display:flex;align-items:center;gap:9px;padding:8px;border-radius:var(--rs);cursor:pointer;}
.ua:hover{background:var(--card);}
.av{width:30px;height:30px;background:var(--blue);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:600;color:white;flex-shrink:0;}
.un{font-size:13px;font-weight:500;}
.ur{font-size:11px;color:var(--text3);}
.main{flex:1;display:flex;flex-direction:column;height:100vh;overflow:hidden;min-width:0;}
.tb{background:var(--bg2);border-bottom:1px solid var(--border);padding:13px 24px;display:flex;align-items:center;gap:14px;flex-shrink:0;}
.tb-title{font-size:15px;font-weight:600;flex:1;}
.tb-sub{font-size:11px;color:var(--text3);}
.search{display:flex;align-items:center;gap:7px;background:var(--card);border:1px solid var(--border);border-radius:var(--rs);padding:7px 12px;width:210px;transition:border-color .2s;}
.search:focus-within{border-color:var(--blue);}
.search input{background:none;border:none;outline:none;color:var(--text);font-size:13px;font-family:inherit;width:100%;text-align:right;}
.search input::placeholder{color:var(--text3);}
.search svg{width:13px;height:13px;color:var(--text3);flex-shrink:0;}
.btn{display:inline-flex;align-items:center;gap:5px;padding:7px 14px;border-radius:var(--rs);font-size:13px;font-weight:500;cursor:pointer;border:none;font-family:inherit;transition:all .18s;white-space:nowrap;}
.btn svg{width:13px;height:13px;}
.btn-p{background:var(--blue);color:white;}
.btn-p:hover{background:#3d7be8;}
.btn-g{background:var(--card);color:var(--text2);border:1px solid var(--border);}
.btn-g:hover{background:var(--card2);color:var(--text);}
.btn-r{background:var(--red-bg);color:var(--red);border:1px solid rgba(240,85,85,.2);}
.btn-r:hover{background:rgba(240,85,85,.18);}
.btn-green{background:var(--green-bg);color:var(--green);border:1px solid rgba(45,212,160,.2);}
.page{flex:1;overflow-y:auto;padding:24px;display:none;}
.page.active{display:block;}
.alert{display:flex;align-items:center;gap:11px;background:var(--red-bg);border:1px solid rgba(240,85,85,.22);border-radius:var(--r);padding:13px 16px;margin-bottom:22px;}
.alert-ico{width:18px;height:18px;background:var(--red);border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0;}
.alert-ico svg{width:10px;height:10px;fill:white;}
.alert-txt{font-size:13px;color:#f8a0a0;flex:1;}
.alert-txt strong{color:var(--red);}
.mg{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-bottom:22px;}
.mc{background:var(--card);border:1px solid var(--border);border-radius:var(--r);padding:18px;position:relative;overflow:hidden;transition:transform .2s,border-color .2s;}
.mc:hover{transform:translateY(-2px);border-color:var(--border2);}
.mc::before{content:'';position:absolute;top:0;right:0;width:3px;height:100%;}
.mc.blue::before{background:var(--blue);}
.mc.green::before{background:var(--green);}
.mc.red::before{background:var(--red);}
.mc.amber::before{background:var(--amber);}
.mc.purple::before{background:var(--purple);}
.mi{width:34px;height:34px;border-radius:var(--rs);display:flex;align-items:center;justify-content:center;margin-bottom:12px;}
.mi.blue{background:var(--blue-bg);}
.mi.green{background:var(--green-bg);}
.mi.red{background:var(--red-bg);}
.mi.amber{background:var(--amber-bg);}
.mi.purple{background:var(--purple-bg);}
.mi svg{width:16px;height:16px;}
.mi.blue svg{color:var(--blue);}
.mi.green svg{color:var(--green);}
.mi.red svg{color:var(--red);}
.mi.amber svg{color:var(--amber);}
.mi.purple svg{color:var(--purple);}
.ml{font-size:11px;color:var(--text3);margin-bottom:5px;}
.mv{font-size:26px;font-weight:600;line-height:1;}
.mv.blue{color:var(--blue);}
.mv.green{color:var(--green);}
.mv.red{color:var(--red);}
.mv.amber{color:var(--amber);}
.mv.purple{color:var(--purple);}
.ms{font-size:11px;color:var(--text3);margin-top:5px;}
.cc{background:var(--card);border:1px solid var(--border);border-radius:var(--r);padding:20px;}
.ch{display:flex;align-items:center;justify-content:space-between;margin-bottom:16px;flex-wrap:wrap;gap:8px;}
.ct{font-size:14px;font-weight:600;}
.cs{font-size:11px;color:var(--text3);margin-top:2px;}
.two{display:grid;grid-template-columns:3fr 2fr;gap:18px;margin-bottom:22px;}
.two2{display:grid;grid-template-columns:1fr 1fr;gap:18px;margin-bottom:22px;}
.ftabs{display:flex;gap:3px;background:var(--bg3);padding:3px;border-radius:var(--rs);}
.ft{padding:5px 11px;border-radius:6px;font-size:12px;cursor:pointer;color:var(--text3);transition:all .18s;border:none;background:none;font-family:inherit;}
.ft.active{background:var(--card2);color:var(--text);}
.leg{display:flex;gap:14px;flex-wrap:wrap;margin-bottom:10px;}
.li{display:flex;align-items:center;gap:5px;font-size:12px;color:var(--text2);}
.ld{width:8px;height:8px;border-radius:2px;}
.tw{overflow-x:auto;margin:0 -20px;padding:0 20px;}
table{width:100%;border-collapse:collapse;font-size:12.5px;min-width:700px;}
th{text-align:right;padding:9px 12px;color:var(--text3);font-weight:500;font-size:11px;letter-spacing:.4px;border-bottom:1px solid var(--border);white-space:nowrap;}
td{text-align:right;padding:11px 12px;color:var(--text);border-bottom:1px solid var(--border);white-space:nowrap;}
tr:last-child td{border-bottom:none;}
tbody tr{transition:background .15s;cursor:pointer;}
tbody tr:hover td{background:var(--bg3);}
.badge{display:inline-flex;align-items:center;gap:3px;padding:3px 9px;border-radius:20px;font-size:11px;font-weight:500;}
.badge::before{content:'';width:5px;height:5px;border-radius:50%;background:currentColor;}
.bg{background:var(--green-bg);color:var(--green);}
.br{background:var(--red-bg);color:var(--red);}
.bb{background:var(--blue-bg);color:var(--blue);}
.ba{background:var(--amber-bg);color:var(--amber);}
.dp{color:var(--green);font-weight:600;}
.dn{color:var(--red);font-weight:600;}
.dz{color:var(--text3);}
.pbar{display:flex;align-items:center;gap:7px;}
.pbg{flex:1;height:4px;background:var(--bg3);border-radius:2px;min-width:50px;}
.pf{height:4px;border-radius:2px;}
.ai{padding:13px 0;border-bottom:1px solid var(--border);}
.ai:last-child{border-bottom:none;}
.at{display:flex;align-items:center;justify-content:space-between;margin-bottom:7px;}
.an{font-size:13px;font-weight:500;}
.abg{height:5px;background:var(--bg3);border-radius:3px;margin-bottom:7px;}
.af{height:5px;border-radius:3px;}
.am{display:flex;gap:14px;}
.aml{font-size:11px;color:var(--text3);}
.amv{font-size:11px;color:var(--text2);font-weight:500;}
.overlay{position:fixed;inset:0;background:rgba(0,0,0,.72);display:none;align-items:center;justify-content:center;z-index:200;backdrop-filter:blur(3px);}
.overlay.open{display:flex;}
.modal{background:var(--card);border:1px solid var(--border2);border-radius:16px;padding:26px;width:580px;max-width:95vw;max-height:90vh;overflow-y:auto;animation:mi .28s ease;}
@keyframes mi{from{opacity:0;transform:scale(.95) translateY(8px);}to{opacity:1;transform:scale(1) translateY(0);}}
.mh{display:flex;align-items:center;justify-content:space-between;margin-bottom:22px;}
.mt{font-size:15px;font-weight:600;}
.mx{cursor:pointer;background:none;border:none;color:var(--text3);font-size:22px;line-height:1;padding:0;}
.mx:hover{color:var(--text);}
.fg{display:grid;grid-template-columns:1fr 1fr;gap:13px;margin-bottom:20px;}
.fl{font-size:12px;color:var(--text2);margin-bottom:5px;}
.fi{background:var(--bg3);border:1px solid var(--border);border-radius:var(--rs);padding:8px 11px;color:var(--text);font-size:13px;font-family:inherit;outline:none;transition:border-color .2s;text-align:right;width:100%;}
.fi:focus{border-color:var(--blue);}
.fi::placeholder{color:var(--text3);}
select.fi{cursor:pointer;}
.mf{display:flex;justify-content:flex-end;gap:9px;margin-top:6px;}
.sg-item{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:18px;}
.si{background:var(--bg3);border-radius:var(--rs);padding:12px;text-align:center;}
.sv{font-size:19px;font-weight:600;margin-bottom:2px;}
.sl{font-size:11px;color:var(--text3);}
.dg{display:grid;grid-template-columns:1fr 1fr;gap:13px;margin-bottom:18px;}
.di{background:var(--bg3);border-radius:var(--rs);padding:12px;}
.dil{font-size:11px;color:var(--text3);margin-bottom:3px;}
.dv{font-size:15px;font-weight:600;}
.mcw{background:var(--bg3);border-radius:var(--rs);padding:14px;margin-top:4px;}
.mct{font-size:12px;color:var(--text3);margin-bottom:10px;}
.toast{position:fixed;bottom:22px;left:22px;background:var(--card2);border:1px solid var(--border2);border-radius:var(--r);padding:13px 16px;font-size:13px;color:var(--text);display:flex;align-items:center;gap:9px;z-index:300;transform:translateY(80px);opacity:0;transition:all .32s cubic-bezier(.34,1.56,.64,1);}
.toast.show{transform:translateY(0);opacity:1;}
.ticon{width:19px;height:19px;border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0;}
.ticon svg{width:11px;height:11px;fill:white;}
.ds{display:flex;flex-direction:column;gap:10px;margin-top:14px;}
.dsi{display:flex;align-items:center;gap:9px;}
.dsib{flex:1;height:4px;background:var(--bg3);border-radius:2px;}
.dsif{height:4px;border-radius:2px;}
.dsiv{font-size:12px;font-weight:500;min-width:28px;text-align:left;}
.sup-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin-bottom:22px;}
.scard{background:var(--card);border:1px solid var(--border);border-radius:var(--r);padding:20px;transition:border-color .2s,transform .2s;}
.scard:hover{border-color:var(--border2);transform:translateY(-2px);}
.sc-top{display:flex;align-items:center;gap:11px;margin-bottom:14px;}
.sc-av{width:42px;height:42px;border-radius:10px;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700;flex-shrink:0;}
.sc-stats{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin-bottom:14px;}
.sc-stat{background:var(--bg3);border-radius:var(--rs);padding:10px;text-align:center;}
.wh-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:16px;margin-bottom:22px;}
.whcard{background:var(--card);border:1px solid var(--border);border-radius:var(--r);padding:20px;transition:border-color .2s;}
.whcard:hover{border-color:var(--border2);}
.rep-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px;margin-bottom:22px;}
.set-grid{display:grid;grid-template-columns:180px 1fr;gap:20px;}
.sn{background:var(--card);border:1px solid var(--border);border-radius:var(--r);padding:12px;height:fit-content;}
.sn-i{padding:9px 12px;border-radius:var(--rs);cursor:pointer;font-size:13px;color:var(--text2);transition:all .18s;margin-bottom:2px;}
.sn-i:hover{background:var(--bg3);color:var(--text);}
.sn-i.active{background:var(--blue-bg);color:var(--blue);}
.sc{background:var(--card);border:1px solid var(--border);border-radius:var(--r);padding:22px;}
.sr{display:flex;align-items:center;justify-content:space-between;padding:11px 0;border-bottom:1px solid var(--border);}
.sr:last-child{border-bottom:none;}
.toggle{width:38px;height:20px;background:var(--bg3);border-radius:10px;cursor:pointer;position:relative;transition:background .2s;border:none;flex-shrink:0;}
.toggle.on{background:var(--blue);}
.toggle::after{content:'';position:absolute;top:2px;right:2px;width:16px;height:16px;background:white;border-radius:50%;transition:transform .2s;}
.toggle.on::after{transform:translateX(-18px);}
.cm{background:var(--card);border:1px solid var(--border2);border-radius:16px;padding:26px;width:380px;max-width:95vw;animation:mi .28s ease;}
.cm-ic{width:48px;height:48px;background:var(--red-bg);border-radius:12px;display:flex;align-items:center;justify-content:center;margin:0 auto 16px;}
.cm-ic svg{width:22px;height:22px;color:var(--red);}
.cm-t{font-size:15px;font-weight:600;text-align:center;margin-bottom:8px;}
.cm-s{font-size:13px;color:var(--text2);text-align:center;margin-bottom:22px;}
@media(max-width:1100px){.mg{grid-template-columns:repeat(2,1fr);}.two{grid-template-columns:1fr;}.two2{grid-template-columns:1fr;}.sup-grid{grid-template-columns:repeat(2,1fr);}.wh-grid{grid-template-columns:1fr;}}
</style>
</head>
<body>

<nav class="sb">
  <div class="sb-logo">
    <div class="logo-box"><svg viewBox="0 0 24 24"><path d="M2 7l10-5 10 5v10l-10 5L2 17V7z"/></svg></div>
    <div class="logo-t">StockPro</div>
    <div class="logo-s">نظام إدارة المخزون</div>
  </div>
  <div class="sb-nav">
    <div class="nav-sec">الرئيسية</div>
    <div class="ni active" id="nav-dashboard" onclick="goPage('dashboard')">
      <svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/></svg>
      لوحة التحكم
    </div>
    <div class="ni" id="nav-inventory" onclick="goPage('inventory')">
      <svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M21 16V8a2 2 0 00-1-1.73L13 2.27a2 2 0 00-2 0L4 6.27A2 2 0 003 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z"/></svg>
      المخزون
      <span class="nb" id="alertBadge">1</span>
    </div>
    <div class="ni" id="nav-reports" onclick="goPage('reports')">
      <svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>
      التقارير
    </div>
    <div class="nav-sec">الإدارة</div>
    <div class="ni" id="nav-suppliers" onclick="goPage('suppliers')">
      <svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><circle cx="12" cy="7" r="4"/><path d="M20 21a8 8 0 10-16 0"/></svg>
      الموردون
    </div>
    <div class="ni" id="nav-warehouses" onclick="goPage('warehouses')">
      <svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="1" y="3" width="15" height="13"/><path d="M16 8h4l3 3v5h-7V8z"/><circle cx="5.5" cy="18.5" r="2.5"/><circle cx="18.5" cy="18.5" r="2.5"/></svg>
      المخازن
    </div>
    <div class="ni" id="nav-settings" onclick="goPage('settings')">
      <svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 00.33 1.82l.06.06a2 2 0 010 2.83 2 2 0 01-2.83 0l-.06-.06A1.65 1.65 0 0015 19.4a1.65 1.65 0 00-1.65 1.5V21a2 2 0 01-4 0v-.09A1.65 1.65 0 009 19.4a1.65 1.65 0 00-1.82.33l-.06.06a2 2 0 01-2.83-2.83l.06-.06A1.65 1.65 0 004.6 15a1.65 1.65 0 00-1.5-1.65H3a2 2 0 010-4h.09A1.65 1.65 0 004.6 9a1.65 1.65 0 00-.33-1.82l-.06-.06a2 2 0 012.83-2.83l.06.06A1.65 1.65 0 009 4.6a1.65 1.65 0 001.65-1.5V3a2 2 0 014 0v.09A1.65 1.65 0 0015 4.6a1.65 1.65 0 001.82-.33l.06-.06a2 2 0 012.83 2.83l-.06.06A1.65 1.65 0 0019.4 9a1.65 1.65 0 001.5 1.65H21a2 2 0 010 4h-.09A1.65 1.65 0 0019.4 15z"/></svg>
      الإعدادات
    </div>
  </div>
  <div class="sb-foot">
    <div class="ua"><div class="av">AH</div><div><div class="un">Ahmed Hassan</div><div class="ur">مدير المخزون</div></div></div>
  </div>
</nav>

<div class="main">
  <div class="tb">
    <div><div class="tb-title" id="pageTitle">لوحة التحكم</div><div class="tb-sub" id="pageDate"></div></div>
    <div class="search">
      <svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
      <input id="searchInput" type="text" placeholder="بحث..." oninput="onSearch()">
    </div>
    <button class="btn btn-g" onclick="exportCSV()">
      <svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>تصدير
    </button>
    <button class="btn btn-p" onclick="openAddItem()">
      <svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>إضافة صنف
    </button>
  </div>

  <!-- DASHBOARD -->
  <div class="page active" id="page-dashboard">
    <div class="alert" id="mainAlert">
      <div class="alert-ico"><svg viewBox="0 0 24 24"><path d="M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z"/></svg></div>
      <div class="alert-txt"><strong>تحذير:</strong> صنف <strong>Hob 90cm</strong> — الكمية الفعلية (18) أقل من المستلمة (20) بفارق <strong>-2</strong></div>
      <button style="cursor:pointer;background:none;border:none;color:var(--text3);font-size:20px;padding:0;" onclick="this.closest('.alert').style.display='none'">×</button>
    </div>
    <div class="mg" id="dash-metrics"></div>
    <div class="two">
      <div class="cc">
        <div class="ch">
          <div><div class="ct">مقارنة الكميات</div><div class="cs">نظام · مستلم · فعلي</div></div>
          <div class="ftabs">
            <button class="ft active" onclick="switchBar(this,'all')">الكل</button>
            <button class="ft" onclick="switchBar(this,'received')">المستلم</button>
            <button class="ft" onclick="switchBar(this,'actual')">الفعلي</button>
          </div>
        </div>
        <div class="leg">
          <span class="li"><span class="ld" style="background:#4f8ef7"></span>النظام</span>
          <span class="li"><span class="ld" style="background:#2dd4a0"></span>المستلمة</span>
          <span class="li"><span class="ld" style="background:#f05555"></span>الفعلية</span>
        </div>
        <div style="position:relative;height:240px;"><canvas id="barChart"></canvas></div>
      </div>
      <div class="cc">
        <div class="ch"><div><div class="ct">حالة المخزون</div><div class="cs">توزيع الأصناف</div></div></div>
        <div style="position:relative;height:150px;width:150px;margin:0 auto;"><canvas id="donutChart"></canvas></div>
        <div class="ds" id="donutStats"></div>
      </div>
    </div>
    <div class="two2">
      <div class="cc">
        <div class="ch">
          <div><div class="ct">جدول المخزون</div><div class="cs" id="dashCount"></div></div>
          <select class="fi" style="width:auto;padding:5px 9px;font-size:12px;" id="dashStatusSel" onchange="renderDashTable()">
            <option value="all">كل الحالات</option>
            <option value="سليم">سليم</option>
            <option value="يحتاج مراجعة">يحتاج مراجعة</option>
          </select>
        </div>
        <div class="tw"><table><thead><tr><th>الصنف</th><th>رقم الصنف</th><th>المخزن</th><th>الفعلي</th><th>الفرق</th><th>الحالة</th></tr></thead><tbody id="dashTbody"></tbody></table></div>
      </div>
      <div class="cc">
        <div class="ch"><div><div class="ct">تحليل الفجوة</div><div class="cs">فعلي مقابل مستلم</div></div></div>
        <div id="gapDiv"></div>
      </div>
    </div>
  </div>

  <!-- INVENTORY -->
  <div class="page" id="page-inventory">
    <div class="mg" id="inv-metrics"></div>
    <div class="cc">
      <div class="ch">
        <div><div class="ct">إدارة المخزون الكامل</div><div class="cs" id="invCount"></div></div>
        <div style="display:flex;gap:8px;flex-wrap:wrap;">
          <select class="fi" style="width:auto;padding:6px 10px;font-size:12px;" id="invCatSel" onchange="renderInvTable()"><option value="all">كل الفئات</option></select>
          <select class="fi" style="width:auto;padding:6px 10px;font-size:12px;" id="invWhSel" onchange="renderInvTable()"><option value="all">كل المخازن</option></select>
          <select class="fi" style="width:auto;padding:6px 10px;font-size:12px;" id="invStSel" onchange="renderInvTable()"><option value="all">كل الحالات</option><option value="سليم">سليم</option><option value="يحتاج مراجعة">يحتاج مراجعة</option></select>
        </div>
      </div>
      <div class="tw">
        <table>
          <thead><tr><th>الصنف</th><th>الفئة</th><th>SKU</th><th>المخزن</th><th>الحاوية</th><th>النظام</th><th>المستلم</th><th>الفعلي</th><th>الفرق</th><th>الحد الأدنى</th><th>المورد</th><th>تاريخ الدخول</th><th>المسؤول</th><th>الحالة</th><th>إجراء</th></tr></thead>
          <tbody id="invTbody"></tbody>
        </table>
      </div>
    </div>
  </div>

  <!-- REPORTS -->
  <div class="page" id="page-reports">
    <div class="mg" id="rep-metrics"></div>
    <div class="rep-grid">
      <div class="cc"><div class="ch"><div><div class="ct">دقة المخزون لكل صنف</div><div class="cs">فعلي / مستلم (%)</div></div></div><div style="position:relative;height:260px;"><canvas id="accChart"></canvas></div></div>
      <div class="cc"><div class="ch"><div><div class="ct">الكميات حسب المخزن</div><div class="cs">توزيع الكميات الفعلية</div></div></div><div style="position:relative;height:260px;"><canvas id="whRepChart"></canvas></div></div>
    </div>
    <div class="two2">
      <div class="cc"><div class="ch"><div><div class="ct">الأصناف حسب الفئة</div></div></div><div style="position:relative;height:200px;"><canvas id="catRepChart"></canvas></div></div>
      <div class="cc"><div class="ch"><div><div class="ct">ملخص مفصّل</div></div></div><div id="repSummary"></div></div>
    </div>
  </div>

  <!-- SUPPLIERS -->
  <div class="page" id="page-suppliers">
    <div class="mg" id="sup-metrics"></div>
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;">
      <div style="font-size:14px;font-weight:600;">الموردون</div>
      <button class="btn btn-p" onclick="openAddSupplier()"><svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24" style="width:13px;height:13px;"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>إضافة مورد</button>
    </div>
    <div class="sup-grid" id="supGrid"></div>
    <div class="cc"><div class="ch"><div><div class="ct">الكميات حسب المورد</div><div class="cs">توزيع المخزون</div></div></div><div style="position:relative;height:220px;"><canvas id="supChart"></canvas></div></div>
  </div>

  <!-- WAREHOUSES -->
  <div class="page" id="page-warehouses">
    <div class="mg" id="wh-metrics"></div>
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;">
      <div style="font-size:14px;font-weight:600;">المخازن</div>
      <button class="btn btn-p" onclick="openAddWarehouse()"><svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24" style="width:13px;height:13px;"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>إضافة مخزن</button>
    </div>
    <div class="wh-grid" id="whGrid"></div>
  </div>

  <!-- SETTINGS -->
  <div class="page" id="page-settings">
    <div class="set-grid">
      <div class="sn">
        <div class="sn-i active" onclick="switchSet(this,'general')">الإعدادات العامة</div>
        <div class="sn-i" onclick="switchSet(this,'notifications')">الإشعارات</div>
        <div class="sn-i" onclick="switchSet(this,'users')">المستخدمون</div>
        <div class="sn-i" onclick="switchSet(this,'data')">البيانات</div>
      </div>
      <div class="sc" id="setContent"></div>
    </div>
  </div>
</div>

<!-- Item Modal -->
<div class="overlay" id="itemOverlay">
  <div class="modal">
    <div class="mh"><div class="mt" id="itemTitle">إضافة صنف</div><button class="mx" onclick="closeOv('itemOverlay')">×</button></div>
    <div class="fg">
      <div><div class="fl">اسم الصنف *</div><input class="fi" id="f_name" placeholder="مثال: Cabinet Door"></div>
      <div><div class="fl">الفئة *</div><input class="fi" id="f_cat" placeholder="مثال: أجهزة"></div>
      <div><div class="fl">رقم الصنف</div><input class="fi" id="f_sku" placeholder="مثال: AP300"></div>
      <div><div class="fl">المخزن</div><input class="fi" id="f_wh" placeholder="مثال: المعبئلة"></div>
      <div><div class="fl">رقم الحاوية</div><input class="fi" id="f_cont" placeholder="مثال: C4590"></div>
      <div><div class="fl">المورد</div><input class="fi" id="f_sup" value="Oppein"></div>
      <div><div class="fl">الكمية في النظام</div><input class="fi" id="f_sys" type="number" placeholder="0" min="0"></div>
      <div><div class="fl">الكمية المستلمة</div><input class="fi" id="f_rec" type="number" placeholder="0" min="0"></div>
      <div><div class="fl">الكمية الفعلية</div><input class="fi" id="f_act" type="number" placeholder="0" min="0"></div>
      <div><div class="fl">الحد الأدنى</div><input class="fi" id="f_min" type="number" placeholder="0" min="0"></div>
      <div><div class="fl">المسؤول</div><input class="fi" id="f_resp" placeholder="مثال: Ahmed"></div>
      <div><div class="fl">تاريخ الدخول</div><input class="fi" id="f_date" type="date"></div>
    </div>
    <div class="mf">
      <button class="btn btn-g" onclick="closeOv('itemOverlay')">إلغاء</button>
      <button class="btn btn-p" id="saveItemBtn" onclick="saveItem()">حفظ</button>
    </div>
  </div>
</div>

<!-- Detail Modal -->
<div class="overlay" id="detailOverlay">
  <div class="modal">
    <div class="mh"><div class="mt" id="detTitle">تفاصيل</div><button class="mx" onclick="closeOv('detailOverlay')">×</button></div>
    <div class="sg-item" id="detSum"></div>
    <div class="dg" id="detGrid"></div>
    <div class="mcw"><div class="mct">مقارنة الكميات</div><div style="position:relative;height:130px;"><canvas id="detChart"></canvas></div></div>
    <div class="mf" style="margin-top:16px;">
      <button class="btn btn-g" id="detEditBtn">تعديل الصنف</button>
    </div>
  </div>
</div>

<!-- Supplier Modal -->
<div class="overlay" id="supOverlay">
  <div class="modal">
    <div class="mh"><div class="mt" id="supTitle">إضافة مورد</div><button class="mx" onclick="closeOv('supOverlay')">×</button></div>
    <div class="fg">
      <div><div class="fl">اسم المورد *</div><input class="fi" id="s_name" placeholder="مثال: IKEA"></div>
      <div><div class="fl">البلد</div><input class="fi" id="s_country" placeholder="مثال: السويد"></div>
      <div><div class="fl">جهة الاتصال</div><input class="fi" id="s_contact" placeholder="+968 99999999"></div>
      <div><div class="fl">البريد الإلكتروني</div><input class="fi" id="s_email" placeholder="info@example.com"></div>
      <div style="grid-column:1/-1"><div class="fl">ملاحظات</div><input class="fi" id="s_notes" placeholder="أي تفاصيل إضافية..."></div>
    </div>
    <div class="mf"><button class="btn btn-g" onclick="closeOv('supOverlay')">إلغاء</button><button class="btn btn-p" onclick="saveSup()">حفظ المورد</button></div>
  </div>
</div>

<!-- Warehouse Modal -->
<div class="overlay" id="whOverlay">
  <div class="modal">
    <div class="mh"><div class="mt" id="whTitle">إضافة مخزن</div><button class="mx" onclick="closeOv('whOverlay')">×</button></div>
    <div class="fg">
      <div><div class="fl">اسم المخزن *</div><input class="fi" id="w_name" placeholder="مثال: الخوير"></div>
      <div><div class="fl">الموقع</div><input class="fi" id="w_loc" placeholder="مثال: مسقط - الخوير"></div>
      <div><div class="fl">الطاقة الاستيعابية</div><input class="fi" id="w_cap" type="number" placeholder="500"></div>
      <div><div class="fl">المسؤول</div><input class="fi" id="w_mgr" placeholder="مثال: Khalid"></div>
    </div>
    <div class="mf"><button class="btn btn-g" onclick="closeOv('whOverlay')">إلغاء</button><button class="btn btn-p" onclick="saveWh()">حفظ المخزن</button></div>
  </div>
</div>

<!-- Confirm -->
<div class="overlay" id="confirmOverlay">
  <div class="cm">
    <div class="cm-ic"><svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14H6L5 6"/><path d="M10 11v6"/><path d="M14 11v6"/><path d="M9 6V4h6v2"/></svg></div>
    <div class="cm-t">تأكيد الحذف</div>
    <div class="cm-s" id="confirmMsg">هل أنت متأكد؟</div>
    <div class="mf" style="justify-content:center;"><button class="btn btn-g" onclick="closeOv('confirmOverlay')">إلغاء</button><button class="btn btn-r" id="confirmBtn">حذف</button></div>
  </div>
</div>

<!-- Toast -->
<div class="toast" id="toast">
  <div class="ticon" id="ticon"><svg viewBox="0 0 24 24"><polyline points="20 6 9 17 4 12"/></svg></div>
  <span id="toastMsg">تم بنجاح</span>
</div>

<script>
// ─── DATA ────────────────────────────────────
var inventory = [
  {id:1,name:'Hob 90cm',category:'أجهزة',sku:'AP245',warehouse:'المعبئلة',container:'C4587',supplier:'Oppein',sysQty:20,receivedQty:20,actualQty:18,minQty:5,responsible:'Ahmed',entryDate:'2026-03-10',status:'يحتاج مراجعة'},
  {id:2,name:'Handle Black',category:'إكسسوارات',sku:'AC541',warehouse:'العذيبة',container:'C4588',supplier:'Oppein',sysQty:150,receivedQty:150,actualQty:150,minQty:50,responsible:'Mohammed',entryDate:'2026-03-10',status:'سليم'}
];
var suppliers = [
  {id:1,name:'Oppein',country:'الصين',contact:'+86 20 8888 8888',email:'sales@oppein.com',notes:'مورد رئيسي للمطابخ'}
];
var warehouses = [
  {id:1,name:'المعبئلة',location:'مسقط - المعبئلة',capacity:500,manager:'Ahmed'},
  {id:2,name:'العذيبة',location:'مسقط - العذيبة',capacity:800,manager:'Mohammed'}
];
var notifSettings = {lowStock:true,dailyReport:false,emailAlerts:true};

var currentPage='dashboard', editingItemId=null, editingSupId=null, editingWhId=null;
var barMode='all', charts={};

// ─── HELPERS ────────────────────────────────
var MOS=['يناير','فبراير','مارس','أبريل','مايو','يونيو','يوليو','أغسطس','سبتمبر','أكتوبر','نوفمبر','ديسمبر'];
function fdate(d){var x=new Date(d);return x.getDate()+' '+MOS[x.getMonth()]+' '+x.getFullYear();}
function sbadge(s){if(s==='سليم')return'<span class="badge bg">سليم</span>';if(s==='يحتاج مراجعة')return'<span class="badge br">يحتاج مراجعة</span>';return'<span class="badge ba">'+s+'</span>';}
function dcls(d){return d>0?'dp':d<0?'dn':'dz';}
function mkch(id,cfg){if(charts[id]){charts[id].destroy();delete charts[id];}charts[id]=new Chart(document.getElementById(id),cfg);}
function closeOv(id){document.getElementById(id).classList.remove('open');}
function toast(msg,ok){ok=ok===undefined?true:ok;var t=document.getElementById('toast'),ic=document.getElementById('ticon');document.getElementById('toastMsg').textContent=msg;t.style.borderColor=ok?'rgba(45,212,160,.3)':'rgba(240,85,85,.3)';ic.style.background=ok?'var(--green)':'var(--red)';ic.innerHTML=ok?'<svg viewBox="0 0 24 24" fill="white"><polyline points="20 6 9 17 4 12"/></svg>':'<svg viewBox="0 0 24 24" fill="white"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>';t.classList.add('show');setTimeout(function(){t.classList.remove('show');},3000);}
function calcStatus(a,r){return a<r?'يحتاج مراجعة':'سليم';}
function metaHTML(arr){return arr.map(function(m){return'<div class="mc '+m.c+'"><div class="mi '+m.c+'"><svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">'+m.icon+'</svg></div><div class="ml">'+m.label+'</div><div class="mv '+m.c+'">'+m.value+'</div><div class="ms">'+m.sub+'</div></div>';}).join('');}

document.querySelectorAll('.overlay').forEach(function(o){o.addEventListener('click',function(e){if(e.target===this)closeOv(this.id);});});

// ─── NAVIGATION ──────────────────────────────
var pageTitles={dashboard:'لوحة التحكم',inventory:'المخزون',reports:'التقارير',suppliers:'الموردون',warehouses:'المخازن',settings:'الإعدادات'};
function goPage(p){
  currentPage=p;
  document.querySelectorAll('.page').forEach(function(x){x.classList.remove('active');});
  document.getElementById('page-'+p).classList.add('active');
  document.querySelectorAll('.ni').forEach(function(n){n.classList.remove('active');});
  document.getElementById('nav-'+p).classList.add('active');
  document.getElementById('pageTitle').textContent=pageTitles[p];
  document.getElementById('searchInput').value='';
  if(p==='dashboard')renderDashboard();
  else if(p==='inventory')renderInvPage();
  else if(p==='reports')renderReports();
  else if(p==='suppliers')renderSuppliers();
  else if(p==='warehouses')renderWarehouses();
  else if(p==='settings')renderSettings('general');
}
function onSearch(){
  if(currentPage==='dashboard')renderDashTable();
  else if(currentPage==='inventory')renderInvTable();
}

// ─── DASHBOARD ───────────────────────────────
function renderDashboard(){
  var bad=inventory.filter(function(i){return i.status==='يحتاج مراجعة';}).length;
  var tQty=inventory.reduce(function(s,i){return s+i.sysQty;},0);
  var tA=inventory.reduce(function(s,i){return s+i.actualQty;},0);
  var tR=inventory.reduce(function(s,i){return s+i.receivedQty;},0);
  var acc=tR?Math.round(tA/tR*100):100;
  document.getElementById('dash-metrics').innerHTML=metaHTML([
    {c:'blue',icon:'<path d="M21 16V8a2 2 0 00-1-1.73L13 2.27a2 2 0 00-2 0L4 6.27A2 2 0 003 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z"/>',label:'إجمالي الأصناف',value:inventory.length,sub:'صنف نشط'},
    {c:'green',icon:'<path d="M22 11.08V12a10 10 0 11-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/>',label:'إجمالي الكميات',value:tQty,sub:'وحدة في النظام'},
    {c:'red',icon:'<circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/>',label:'تحتاج مراجعة',value:bad,sub:'أصناف بفارق سالب'},
    {c:'amber',icon:'<polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/>',label:'دقة المخزون',value:acc+'%',sub:'فعلي / مستلم'}
  ]);
  var ab=document.getElementById('alertBadge');
  ab.textContent=bad; ab.style.display=bad>0?'':'none';
  renderBarChart(); renderDonut(); renderDashTable(); renderGap();
}

function renderBarChart(){
  var labels=inventory.map(function(i){return i.name;});
  var ds=[];
  if(barMode==='all'||barMode==='received'){
    ds.push({label:'النظام',data:inventory.map(function(i){return i.sysQty;}),backgroundColor:'#4f8ef7',borderRadius:4});
    ds.push({label:'المستلمة',data:inventory.map(function(i){return i.receivedQty;}),backgroundColor:'#2dd4a0',borderRadius:4});
  }
  if(barMode==='all'||barMode==='actual'){
    ds.push({label:'الفعلية',data:inventory.map(function(i){return i.actualQty;}),backgroundColor:inventory.map(function(i){return i.actualQty<i.receivedQty?'#f05555':'#f0a030';}),borderRadius:4});
  }
  mkch('barChart',{type:'bar',data:{labels:labels,datasets:ds},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{x:{ticks:{color:'#8b91a8',font:{size:11}},grid:{color:'rgba(255,255,255,0.04)'}},y:{ticks:{color:'#8b91a8',font:{size:11}},grid:{color:'rgba(255,255,255,0.04)'},beginAtZero:true}}}});
}

function renderDonut(){
  var ok=inventory.filter(function(i){return i.status==='سليم';}).length;
  var bad=inventory.length-ok;
  mkch('donutChart',{type:'doughnut',data:{labels:['سليم','يحتاج مراجعة'],datasets:[{data:[ok,bad],backgroundColor:['#2dd4a0','#f05555'],borderWidth:0,hoverOffset:3}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},cutout:'70%'}});
  var pct=inventory.length?Math.round(ok/inventory.length*100):0;
  document.getElementById('donutStats').innerHTML=
    '<div class="dsi"><span class="ld" style="background:#2dd4a0;width:10px;height:10px;border-radius:2px;flex-shrink:0"></span><span style="font-size:12px;color:var(--text2);flex:1">سليم</span><div class="dsib"><div class="dsif" style="width:'+pct+'%;background:#2dd4a0"></div></div><span class="dsiv" style="color:var(--green)">'+pct+'%</span></div>'+
    '<div class="dsi"><span class="ld" style="background:#f05555;width:10px;height:10px;border-radius:2px;flex-shrink:0"></span><span style="font-size:12px;color:var(--text2);flex:1">يحتاج مراجعة</span><div class="dsib"><div class="dsif" style="width:'+(100-pct)+'%;background:#f05555"></div></div><span class="dsiv" style="color:var(--red)">'+(100-pct)+'%</span></div>';
}

function renderDashTable(){
  var q=document.getElementById('searchInput').value.toLowerCase();
  var sf=document.getElementById('dashStatusSel').value;
  var rows=inventory.filter(function(i){
    return(sf==='all'||i.status===sf)&&(!q||i.name.toLowerCase().includes(q)||i.sku.toLowerCase().includes(q));
  });
  document.getElementById('dashCount').textContent='عرض '+rows.length+' من '+inventory.length+' صنف';
  document.getElementById('dashTbody').innerHTML=rows.map(function(i){
    var d=i.actualQty-i.receivedQty;
    var pct=i.receivedQty?Math.round(i.actualQty/i.receivedQty*100):100;
    return '<tr onclick="openDetail('+i.id+')">'
      +'<td><strong>'+i.name+'</strong></td>'
      +'<td style="font-family:monospace;color:var(--text3)">'+i.sku+'</td>'
      +'<td>'+i.warehouse+'</td>'
      +'<td><div class="pbar">'+i.actualQty+'<div class="pbg"><div class="pf" style="width:'+pct+'%;background:'+(d<0?'#f05555':'#2dd4a0')+'"></div></div></div></td>'
      +'<td class="'+dcls(d)+'">'+(d>0?'+':'')+d+'</td>'
      +'<td>'+sbadge(i.status)+'</td>'
      +'</tr>';
  }).join('');
}

function renderGap(){
  document.getElementById('gapDiv').innerHTML=inventory.map(function(i){
    var d=i.actualQty-i.receivedQty;
    var pct=i.receivedQty?Math.round(i.actualQty/i.receivedQty*100):100;
    var c=d<0?'#f05555':'#2dd4a0';
    return '<div class="ai"><div class="at"><span class="an">'+i.name+'</span><span style="font-size:12px;color:'+c+'">'+pct+'%</span></div>'
      +'<div class="abg"><div class="af" style="width:'+Math.min(pct,100)+'%;background:'+c+'"></div></div>'
      +'<div class="am"><div class="aml">فعلي: <span class="amv">'+i.actualQty+'</span></div><div class="aml">مستلم: <span class="amv">'+i.receivedQty+'</span></div><div class="aml">فرق: <span class="amv" style="color:'+c+'">'+(d>0?'+':'')+d+'</span></div></div></div>';
  }).join('');
}

function switchBar(btn,m){document.querySelectorAll('.ft').forEach(function(t){t.classList.remove('active');});btn.classList.add('active');barMode=m;renderBarChart();}

// ─── INVENTORY PAGE ──────────────────────────
function renderInvPage(){
  var bad=inventory.filter(function(i){return i.status==='يحتاج مراجعة';}).length;
  var tA=inventory.reduce(function(s,i){return s+i.actualQty;},0);
  var tR=inventory.reduce(function(s,i){return s+i.receivedQty;},0);
  document.getElementById('inv-metrics').innerHTML=metaHTML([
    {c:'blue',icon:'<path d="M21 16V8a2 2 0 00-1-1.73L13 2.27a2 2 0 00-2 0L4 6.27A2 2 0 003 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z"/>',label:'إجمالي الأصناف',value:inventory.length,sub:'صنف'},
    {c:'green',icon:'<line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/>',label:'الكمية الفعلية',value:tA,sub:'وحدة'},
    {c:'red',icon:'<circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/>',label:'تحتاج مراجعة',value:bad,sub:'فارق سالب'},
    {c:'amber',icon:'<polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/>',label:'دقة المخزون',value:tR?Math.round(tA/tR*100)+'%':'100%',sub:'نسبة المطابقة'}
  ]);
  var cats=[...new Set(inventory.map(function(i){return i.category;}))];
  var whs=[...new Set(inventory.map(function(i){return i.warehouse;}))];
  var cs=document.getElementById('invCatSel'), ws=document.getElementById('invWhSel');
  var cv=cs.value, wv=ws.value;
  cs.innerHTML='<option value="all">كل الفئات</option>'+cats.map(function(c){return'<option value="'+c+'">'+c+'</option>';}).join('');
  ws.innerHTML='<option value="all">كل المخازن</option>'+whs.map(function(w){return'<option value="'+w+'">'+w+'</option>';}).join('');
  if(cats.includes(cv))cs.value=cv; if(whs.includes(wv))ws.value=wv;
  renderInvTable();
}

function renderInvTable(){
  var q=document.getElementById('searchInput').value.toLowerCase();
  var cf=document.getElementById('invCatSel').value;
  var wf=document.getElementById('invWhSel').value;
  var sf=document.getElementById('invStSel').value;
  var rows=inventory.filter(function(i){
    return(cf==='all'||i.category===cf)&&(wf==='all'||i.warehouse===wf)&&(sf==='all'||i.status===sf)&&(!q||i.name.toLowerCase().includes(q)||i.sku.toLowerCase().includes(q)||i.category.includes(q));
  });
  document.getElementById('invCount').textContent='عرض '+rows.length+' من '+inventory.length+' صنف';
  document.getElementById('invTbody').innerHTML=rows.map(function(i){
    var d=i.actualQty-i.receivedQty;
    var pct=i.receivedQty?Math.round(i.actualQty/i.receivedQty*100):100;
    return '<tr onclick="openDetail('+i.id+')">'
      +'<td><strong>'+i.name+'</strong></td>'
      +'<td><span class="badge bb">'+i.category+'</span></td>'
      +'<td style="font-family:monospace;color:var(--text3)">'+i.sku+'</td>'
      +'<td>'+i.warehouse+'</td>'
      +'<td style="font-family:monospace;color:var(--text3)">'+i.container+'</td>'
      +'<td>'+i.sysQty+'</td><td>'+i.receivedQty+'</td>'
      +'<td><div class="pbar">'+i.actualQty+'<div class="pbg"><div class="pf" style="width:'+pct+'%;background:'+(d<0?'#f05555':'#2dd4a0')+'"></div></div></div></td>'
      +'<td class="'+dcls(d)+'">'+(d>0?'+':'')+d+'</td>'
      +'<td>'+i.minQty+'</td><td>'+i.supplier+'</td><td>'+fdate(i.entryDate)+'</td><td>'+i.responsible+'</td>'
      +'<td>'+sbadge(i.status)+'</td>'
      +'<td onclick="event.stopPropagation()"><div style="display:flex;gap:5px;">'
      +'<button class="btn btn-g" style="padding:4px 8px;font-size:11px;" onclick="openEditItem('+i.id+')">تعديل</button>'
      +'<button class="btn btn-r" style="padding:4px 8px;font-size:11px;" onclick="confirmDel(\'item\','+i.id+')">حذف</button>'
      +'</div></td></tr>';
  }).join('');
}

// ─── REPORTS ─────────────────────────────────
function renderReports(){
  var tA=inventory.reduce(function(s,i){return s+i.actualQty;},0);
  var tR=inventory.reduce(function(s,i){return s+i.receivedQty;},0);
  var tD=tA-tR;
  var bad=inventory.filter(function(i){return i.status==='يحتاج مراجعة';}).length;
  document.getElementById('rep-metrics').innerHTML=metaHTML([
    {c:'blue',icon:'<line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/>',label:'إجمالي المستلم',value:tR,sub:'وحدة'},
    {c:'green',icon:'<path d="M22 11.08V12a10 10 0 11-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/>',label:'إجمالي الفعلي',value:tA,sub:'وحدة'},
    {c:tD<0?'red':'green',icon:'<polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/>',label:'إجمالي الفرق',value:(tD>0?'+':'')+tD,sub:'فرق كلي'},
    {c:'amber',icon:'<circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/>',label:'أصناف بمشكلة',value:bad,sub:'من '+inventory.length}
  ]);
  mkch('accChart',{type:'bar',data:{labels:inventory.map(function(i){return i.name;}),datasets:[{label:'دقة %',data:inventory.map(function(i){return i.receivedQty?Math.round(i.actualQty/i.receivedQty*100):100;}),backgroundColor:inventory.map(function(i){return i.actualQty<i.receivedQty?'#f05555':'#2dd4a0';}),borderRadius:6}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{x:{ticks:{color:'#8b91a8',font:{size:11}},grid:{display:false}},y:{ticks:{color:'#8b91a8',font:{size:11},callback:function(v){return v+'%';}},grid:{color:'rgba(255,255,255,0.04)'},max:120,beginAtZero:true}}}});
  var whNames=[...new Set(inventory.map(function(i){return i.warehouse;}))];
  var whData=whNames.map(function(w){return inventory.filter(function(i){return i.warehouse===w;}).reduce(function(s,i){return s+i.actualQty;},0);});
  mkch('whRepChart',{type:'doughnut',data:{labels:whNames,datasets:[{data:whData,backgroundColor:['#4f8ef7','#2dd4a0','#f0a030','#a78bfa'],borderWidth:0,hoverOffset:4}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{position:'bottom',labels:{color:'#8b91a8',font:{size:11},padding:12,usePointStyle:true}}},cutout:'60%'}});
  var cats=[...new Set(inventory.map(function(i){return i.category;}))];
  var catData=cats.map(function(c){return inventory.filter(function(i){return i.category===c;}).length;});
  mkch('catRepChart',{type:'bar',data:{labels:cats,datasets:[{data:catData,backgroundColor:['#4f8ef7','#2dd4a0','#f0a030','#a78bfa'],borderRadius:6}]},options:{responsive:true,maintainAspectRatio:false,indexAxis:'y',plugins:{legend:{display:false}},scales:{x:{ticks:{color:'#8b91a8',font:{size:11}},grid:{color:'rgba(255,255,255,0.04)'}},y:{ticks:{color:'#8b91a8',font:{size:11}},grid:{display:false}}}}});
  document.getElementById('repSummary').innerHTML=inventory.map(function(i){
    var d=i.actualQty-i.receivedQty; var pct=i.receivedQty?Math.round(i.actualQty/i.receivedQty*100):100;
    return '<div class="ai"><div class="at"><span class="an">'+i.name+'</span><span style="font-size:11px;padding:2px 8px;border-radius:10px;background:'+(d<0?'var(--red-bg)':'var(--green-bg)')+';color:'+(d<0?'var(--red)':'var(--green)')+'">دقة '+pct+'%</span></div>'
      +'<div class="am"><div class="aml">النظام: <span class="amv">'+i.sysQty+'</span></div><div class="aml">المستلم: <span class="amv">'+i.receivedQty+'</span></div><div class="aml">الفعلي: <span class="amv">'+i.actualQty+'</span></div><div class="aml">الفرق: <span class="amv" style="color:'+(d<0?'var(--red)':'var(--green)')+'">'+(d>0?'+':'')+d+'</span></div></div></div>';
  }).join('');
}

// ─── SUPPLIERS ───────────────────────────────
function renderSuppliers(){
  document.getElementById('sup-metrics').innerHTML=metaHTML([
    {c:'blue',icon:'<circle cx="12" cy="7" r="4"/><path d="M20 21a8 8 0 10-16 0"/>',label:'الموردون',value:suppliers.length,sub:'مورد نشط'},
    {c:'green',icon:'<path d="M21 16V8a2 2 0 00-1-1.73L13 2.27a2 2 0 00-2 0L4 6.27A2 2 0 003 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z"/>',label:'الأصناف الموردة',value:inventory.length,sub:'صنف'},
    {c:'amber',icon:'<rect x="1" y="3" width="15" height="13"/><path d="M16 8h4l3 3v5h-7V8z"/>',label:'بلدان التوريد',value:[...new Set(suppliers.map(function(s){return s.country;}))].length,sub:'دولة'},
    {c:'purple',icon:'<polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/>',label:'متوسط الأصناف',value:suppliers.length?+(inventory.length/suppliers.length).toFixed(1):0,sub:'لكل مورد'}
  ]);
  var colors=['#4f8ef7','#2dd4a0','#f0a030','#a78bfa','#f05555'];
  document.getElementById('supGrid').innerHTML=suppliers.map(function(s,idx){
    var c=colors[idx%colors.length];
    var items=inventory.filter(function(i){return i.supplier===s.name;}).length;
    var qty=inventory.filter(function(i){return i.supplier===s.name;}).reduce(function(a,i){return a+i.actualQty;},0);
    return '<div class="scard">'
      +'<div class="sc-top"><div class="sc-av" style="background:'+c+'22;color:'+c+'">'+s.name.substring(0,2).toUpperCase()+'</div><div><div style="font-size:14px;font-weight:600">'+s.name+'</div><div style="font-size:12px;color:var(--text3)">'+s.country+'</div></div></div>'
      +'<div class="sc-stats">'
      +'<div class="sc-stat"><div style="font-size:16px;font-weight:600;color:'+c+'">'+items+'</div><div style="font-size:10px;color:var(--text3)">الأصناف</div></div>'
      +'<div class="sc-stat"><div style="font-size:16px;font-weight:600;color:'+c+'">'+qty+'</div><div style="font-size:10px;color:var(--text3)">الكميات</div></div>'
      +'<div class="sc-stat"><div style="font-size:16px;font-weight:600;color:#2dd4a0">✓</div><div style="font-size:10px;color:var(--text3)">نشط</div></div>'
      +'</div>'
      +(s.email?'<div style="font-size:12px;color:var(--text3);margin-bottom:4px;">📧 '+s.email+'</div>':'')
      +(s.contact?'<div style="font-size:12px;color:var(--text3);margin-bottom:12px;">📞 '+s.contact+'</div>':'<div style="margin-bottom:12px"></div>')
      +'<div style="display:flex;gap:7px;">'
      +'<button class="btn btn-g" style="flex:1;font-size:12px;padding:6px;" onclick="openEditSup('+s.id+')">تعديل</button>'
      +'<button class="btn btn-r" style="font-size:12px;padding:6px 10px;" onclick="confirmDel(\'sup\','+s.id+')">حذف</button>'
      +'</div></div>';
  }).join('');
  var sNames=suppliers.map(function(s){return s.name;});
  var sItems=suppliers.map(function(s){return inventory.filter(function(i){return i.supplier===s.name;}).length;});
  var sQty=suppliers.map(function(s){return inventory.filter(function(i){return i.supplier===s.name;}).reduce(function(a,i){return a+i.actualQty;},0);});
  mkch('supChart',{type:'bar',data:{labels:sNames,datasets:[{label:'الأصناف',data:sItems,backgroundColor:'#4f8ef7',borderRadius:4},{label:'الكميات',data:sQty,backgroundColor:'#2dd4a0',borderRadius:4}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{position:'bottom',labels:{color:'#8b91a8',font:{size:11},usePointStyle:true}}},scales:{x:{ticks:{color:'#8b91a8',font:{size:11}},grid:{display:false}},y:{ticks:{color:'#8b91a8',font:{size:11}},grid:{color:'rgba(255,255,255,0.04)'},beginAtZero:true}}}});
}

function openAddSupplier(){editingSupId=null;document.getElementById('supTitle').textContent='إضافة مورد';['s_name','s_country','s_contact','s_email','s_notes'].forEach(function(id){document.getElementById(id).value='';});document.getElementById('supOverlay').classList.add('open');}
function openEditSup(id){
  var s=suppliers.find(function(x){return x.id===id;});if(!s)return;
  editingSupId=id;document.getElementById('supTitle').textContent='تعديل المورد';
  document.getElementById('s_name').value=s.name;document.getElementById('s_country').value=s.country||'';
  document.getElementById('s_contact').value=s.contact||'';document.getElementById('s_email').value=s.email||'';
  document.getElementById('s_notes').value=s.notes||'';document.getElementById('supOverlay').classList.add('open');
}
function saveSup(){
  var name=document.getElementById('s_name').value.trim();if(!name){toast('يرجى إدخال اسم المورد',false);return;}
  var data={name:name,country:document.getElementById('s_country').value||'غير محدد',contact:document.getElementById('s_contact').value,email:document.getElementById('s_email').value,notes:document.getElementById('s_notes').value};
  if(editingSupId){var idx=suppliers.findIndex(function(s){return s.id===editingSupId;});if(idx>=0)suppliers[idx]=Object.assign({},suppliers[idx],data);toast('تم تحديث المورد');}
  else{suppliers.push(Object.assign({id:Date.now()},data));toast('تم إضافة المورد');}
  closeOv('supOverlay');editingSupId=null;renderSuppliers();
}

// ─── WAREHOUSES ──────────────────────────────
function renderWarehouses(){
  var tCap=warehouses.reduce(function(s,w){return s+w.capacity;},0);
  var tQty=inventory.reduce(function(s,i){return s+i.actualQty;},0);
  document.getElementById('wh-metrics').innerHTML=metaHTML([
    {c:'blue',icon:'<rect x="1" y="3" width="15" height="13"/><path d="M16 8h4l3 3v5h-7V8z"/><circle cx="5.5" cy="18.5" r="2.5"/><circle cx="18.5" cy="18.5" r="2.5"/>',label:'عدد المخازن',value:warehouses.length,sub:'مخزن نشط'},
    {c:'green',icon:'<path d="M21 16V8a2 2 0 00-1-1.73L13 2.27a2 2 0 00-2 0L4 6.27A2 2 0 003 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z"/>',label:'إجمالي الطاقة',value:tCap,sub:'وحدة'},
    {c:'amber',icon:'<polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/>',label:'إجمالي الأصناف',value:inventory.length,sub:'موزعة'},
    {c:'purple',icon:'<circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/>',label:'متوسط الإشغال',value:tCap?Math.round(tQty/tCap*100)+'%':'0%',sub:'من الطاقة'}
  ]);
  var colors=['#4f8ef7','#2dd4a0','#f0a030','#a78bfa'];
  document.getElementById('whGrid').innerHTML=warehouses.map(function(w,idx){
    var c=colors[idx%colors.length];
    var items=inventory.filter(function(i){return i.warehouse===w.name;});
    var qty=items.reduce(function(s,i){return s+i.actualQty;},0);
    var fp=w.capacity?Math.min(Math.round(qty/w.capacity*100),100):0;
    return '<div class="whcard">'
      +'<div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:14px;">'
      +'<div><div style="font-size:14px;font-weight:600">'+w.name+'</div><div style="font-size:12px;color:var(--text3);margin-top:2px">'+w.location+'</div></div>'
      +'<div style="display:flex;gap:6px;"><button class="btn btn-g" style="font-size:11px;padding:5px 9px;" onclick="openEditWh('+w.id+')">تعديل</button><button class="btn btn-r" style="font-size:11px;padding:5px 9px;" onclick="confirmDel(\'wh\','+w.id+')">حذف</button></div>'
      +'</div>'
      +'<div style="margin-bottom:10px;"><div style="display:flex;justify-content:space-between;font-size:12px;color:var(--text2);margin-bottom:5px;"><span>الإشغال</span><span style="color:'+c+'">'+fp+'%</span></div><div style="height:6px;background:var(--bg3);border-radius:3px;"><div style="height:6px;border-radius:3px;width:'+fp+'%;background:'+c+'"></div></div></div>'
      +'<div style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;">'
      +'<div style="background:var(--bg3);border-radius:var(--rs);padding:9px;text-align:center;"><div style="font-size:15px;font-weight:600;color:'+c+'">'+items.length+'</div><div style="font-size:10px;color:var(--text3);margin-top:2px">الأصناف</div></div>'
      +'<div style="background:var(--bg3);border-radius:var(--rs);padding:9px;text-align:center;"><div style="font-size:15px;font-weight:600;color:'+c+'">'+qty+'</div><div style="font-size:10px;color:var(--text3);margin-top:2px">الكمية</div></div>'
      +'<div style="background:var(--bg3);border-radius:var(--rs);padding:9px;text-align:center;"><div style="font-size:15px;font-weight:600;color:'+c+'">'+w.capacity+'</div><div style="font-size:10px;color:var(--text3);margin-top:2px">الطاقة</div></div>'
      +'</div>'
      +'<div style="margin-top:12px;font-size:12px;color:var(--text3)">المسؤول: <span style="color:var(--text2)">'+w.manager+'</span></div>'
      +'</div>';
  }).join('');
}

function openAddWarehouse(){editingWhId=null;document.getElementById('whTitle').textContent='إضافة مخزن';['w_name','w_loc','w_cap','w_mgr'].forEach(function(id){document.getElementById(id).value='';});document.getElementById('whOverlay').classList.add('open');}
function openEditWh(id){
  var w=warehouses.find(function(x){return x.id===id;});if(!w)return;
  editingWhId=id;document.getElementById('whTitle').textContent='تعديل المخزن';
  document.getElementById('w_name').value=w.name;document.getElementById('w_loc').value=w.location;
  document.getElementById('w_cap').value=w.capacity;document.getElementById('w_mgr').value=w.manager;
  document.getElementById('whOverlay').classList.add('open');
}
function saveWh(){
  var name=document.getElementById('w_name').value.trim();if(!name){toast('يرجى إدخال اسم المخزن',false);return;}
  var data={name:name,location:document.getElementById('w_loc').value||'غير محدد',capacity:parseInt(document.getElementById('w_cap').value)||0,manager:document.getElementById('w_mgr').value||'غير محدد'};
  if(editingWhId){var idx=warehouses.findIndex(function(w){return w.id===editingWhId;});if(idx>=0)warehouses[idx]=Object.assign({},warehouses[idx],data);toast('تم تحديث المخزن');}
  else{warehouses.push(Object.assign({id:Date.now()},data));toast('تم إضافة المخزن');}
  closeOv('whOverlay');editingWhId=null;renderWarehouses();
}

// ─── SETTINGS ────────────────────────────────
var setPages={
  general:'<div style="font-size:13px;font-weight:600;margin-bottom:14px">إعدادات النظام</div>'
    +'<div class="sr"><div><div style="font-size:13px">العملة</div><div style="font-size:11px;color:var(--text3)">عملة عرض الأسعار</div></div><select class="fi" style="width:130px;padding:6px 9px;font-size:12px;" onchange="toast(\'تم حفظ التغييرات\')"><option>ريال عُماني (OMR)</option><option>ريال سعودي (SAR)</option><option>درهم إماراتي (AED)</option><option>دولار أمريكي (USD)</option></select></div>'
    +'<div class="sr"><div><div style="font-size:13px">المنطقة الزمنية</div><div style="font-size:11px;color:var(--text3)">Asia/Muscat — UTC+4</div></div><span style="font-size:12px;color:var(--green)">✓ محدد</span></div>'
    +'<div class="sr"><div><div style="font-size:13px">الحد الأدنى الافتراضي</div><div style="font-size:11px;color:var(--text3)">الكمية التي تطلق تنبيه المراجعة</div></div><input class="fi" type="number" value="10" style="width:80px;padding:6px 9px;font-size:12px;" onchange="toast(\'تم الحفظ\')"></div>',
  notifications:'<div style="font-size:13px;font-weight:600;margin-bottom:14px">الإشعارات</div>'
    +'<div class="sr"><div><div style="font-size:13px">تنبيهات المخزون المنخفض</div><div style="font-size:11px;color:var(--text3)">تنبيه عند الوصول للحد الأدنى</div></div><button class="toggle'+(notifSettings.lowStock?' on':'')+'" onclick="this.classList.toggle(\'on\');toast(this.classList.contains(\'on\')?\'تم التفعيل\':\'تم الإيقاف\')"></button></div>'
    +'<div class="sr"><div><div style="font-size:13px">تقرير يومي</div><div style="font-size:11px;color:var(--text3)">ملخص يومي لحركة المخزون</div></div><button class="toggle'+(notifSettings.dailyReport?' on':'')+'" onclick="this.classList.toggle(\'on\');toast(this.classList.contains(\'on\')?\'تم التفعيل\':\'تم الإيقاف\')"></button></div>'
    +'<div class="sr"><div><div style="font-size:13px">تنبيهات البريد الإلكتروني</div><div style="font-size:11px;color:var(--text3)">نسخة بريدية من التنبيهات</div></div><button class="toggle'+(notifSettings.emailAlerts?' on':'')+'" onclick="this.classList.toggle(\'on\');toast(this.classList.contains(\'on\')?\'تم التفعيل\':\'تم الإيقاف\')"></button></div>',
  users:'<div style="font-size:13px;font-weight:600;margin-bottom:14px">المستخدمون</div>'
    +[{n:'Ahmed Hassan',r:'مدير المخزون',a:'AH',c:'#4f8ef7'},{n:'Mohammed Al-Farsi',r:'أمين المخزن',a:'MF',c:'#2dd4a0'},{n:'Sara Al-Balushi',r:'محاسبة',a:'SB',c:'#f0a030'}].map(function(u){return'<div class="sr"><div style="display:flex;align-items:center;gap:10px;"><div style="width:32px;height:32px;border-radius:50%;background:'+u.c+'22;color:'+u.c+';display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700">'+u.a+'</div><div><div style="font-size:13px">'+u.n+'</div><div style="font-size:11px;color:var(--text3)">'+u.r+'</div></div></div><button class="btn btn-g" style="font-size:11px;padding:5px 10px;" onclick="toast(\'قريباً...\')">تعديل</button></div>';}).join('')
    +'<div style="margin-top:14px"><button class="btn btn-p" onclick="toast(\'سيتم إضافة هذه الميزة قريباً\')">+ إضافة مستخدم</button></div>',
  data:'<div style="font-size:13px;font-weight:600;margin-bottom:14px">إدارة البيانات</div>'
    +'<div class="sr"><div><div style="font-size:13px">تصدير البيانات</div><div style="font-size:11px;color:var(--text3)">CSV لكامل بيانات المخزون</div></div><button class="btn btn-g" style="font-size:12px;" onclick="exportCSV()">تصدير CSV</button></div>'
    +'<div class="sr"><div><div style="font-size:13px">نسخة احتياطية</div><div style="font-size:11px;color:var(--text3)">حفظ نسخة كاملة</div></div><button class="btn btn-green" style="font-size:12px;" onclick="toast(\'تم إنشاء نسخة احتياطية\')">نسخ احتياطي</button></div>'
    +'<div class="sr"><div><div style="font-size:13px">مسح جميع البيانات</div><div style="font-size:11px;color:var(--red)">تحذير: لا يمكن التراجع</div></div><button class="btn btn-r" style="font-size:12px;" onclick="clearAll()">مسح الكل</button></div>'
};
function renderSettings(sec){document.getElementById('setContent').innerHTML=setPages[sec]||'';}
function switchSet(el,sec){document.querySelectorAll('.sn-i').forEach(function(i){i.classList.remove('active');});el.classList.add('active');renderSettings(sec);}
function clearAll(){
  document.getElementById('confirmMsg').textContent='سيتم حذف جميع بيانات المخزون. هل أنت متأكد تماماً؟';
  document.getElementById('confirmOverlay').classList.add('open');
  document.getElementById('confirmBtn').onclick=function(){inventory=[];closeOv('confirmOverlay');renderDashboard();renderInvPage();toast('تم مسح البيانات',false);};
}

// ─── ITEM CRUD ────────────────────────────────
function openAddItem(){
  editingItemId=null;
  document.getElementById('itemTitle').textContent='إضافة صنف جديد';
  document.getElementById('saveItemBtn').textContent='حفظ الصنف';
  ['f_name','f_cat','f_sku','f_wh','f_cont','f_sys','f_rec','f_act','f_min','f_resp'].forEach(function(id){document.getElementById(id).value='';});
  document.getElementById('f_sup').value='Oppein';
  document.getElementById('f_date').value=new Date().toISOString().split('T')[0];
  document.getElementById('itemOverlay').classList.add('open');
}
function openEditItem(id){
  var item=inventory.find(function(i){return i.id===id;});if(!item)return;
  editingItemId=id;
  document.getElementById('itemTitle').textContent='تعديل الصنف';
  document.getElementById('saveItemBtn').textContent='حفظ التعديلات';
  document.getElementById('f_name').value=item.name;document.getElementById('f_cat').value=item.category;
  document.getElementById('f_sku').value=item.sku;document.getElementById('f_wh').value=item.warehouse;
  document.getElementById('f_cont').value=item.container;document.getElementById('f_sup').value=item.supplier;
  document.getElementById('f_sys').value=item.sysQty;document.getElementById('f_rec').value=item.receivedQty;
  document.getElementById('f_act').value=item.actualQty;document.getElementById('f_min').value=item.minQty;
  document.getElementById('f_resp').value=item.responsible;document.getElementById('f_date').value=item.entryDate;
  document.getElementById('itemOverlay').classList.add('open');
}
function saveItem(){
  var name=document.getElementById('f_name').value.trim();
  if(!name){toast('يرجى إدخال اسم الصنف',false);return;}
  var sys=parseInt(document.getElementById('f_sys').value)||0;
  var rec=parseInt(document.getElementById('f_rec').value)||0;
  var act=parseInt(document.getElementById('f_act').value)||0;
  var min=parseInt(document.getElementById('f_min').value)||0;
  var data={name:name,category:document.getElementById('f_cat').value||'عام',sku:document.getElementById('f_sku').value||'N/A',warehouse:document.getElementById('f_wh').value||'غير محدد',container:document.getElementById('f_cont').value||'N/A',supplier:document.getElementById('f_sup').value||'Oppein',sysQty:sys,receivedQty:rec,actualQty:act,minQty:min,responsible:document.getElementById('f_resp').value||'غير محدد',entryDate:document.getElementById('f_date').value||new Date().toISOString().split('T')[0],status:calcStatus(act,rec)};
  if(editingItemId){
    var idx=inventory.findIndex(function(i){return i.id===editingItemId;});
    if(idx>=0)inventory[idx]=Object.assign({},inventory[idx],data);
    toast('تم تحديث الصنف');
  }else{inventory.push(Object.assign({id:Date.now()},data));toast('تم إضافة الصنف');}
  closeOv('itemOverlay');editingItemId=null;
  if(currentPage==='dashboard')renderDashboard();
  else if(currentPage==='inventory')renderInvPage();
}

function confirmDel(type,id){
  var msg='هل أنت متأكد من الحذف؟';
  if(type==='item'){var item=inventory.find(function(i){return i.id===id;});msg='حذف "'+( item?item.name:'')+'"؟';}
  else if(type==='sup'){var s=suppliers.find(function(x){return x.id===id;});msg='حذف المورد "'+( s?s.name:'')+'"؟';}
  else if(type==='wh'){var w=warehouses.find(function(x){return x.id===id;});msg='حذف المخزن "'+( w?w.name:'')+'"؟';}
  document.getElementById('confirmMsg').textContent=msg;
  document.getElementById('confirmOverlay').classList.add('open');
  document.getElementById('confirmBtn').onclick=function(){
    if(type==='item'){inventory=inventory.filter(function(i){return i.id!==id;});if(currentPage==='dashboard')renderDashboard();else renderInvPage();}
    else if(type==='sup'){suppliers=suppliers.filter(function(s){return s.id!==id;});renderSuppliers();}
    else if(type==='wh'){warehouses=warehouses.filter(function(w){return w.id!==id;});renderWarehouses();}
    closeOv('confirmOverlay');toast('تم الحذف');
  };
}

// ─── DETAIL MODAL ─────────────────────────────
function openDetail(id){
  var item=inventory.find(function(i){return i.id===id;});if(!item)return;
  var d=item.actualQty-item.receivedQty;
  document.getElementById('detTitle').textContent=item.name+' — تفاصيل';
  document.getElementById('detSum').innerHTML=
    '<div class="si"><div class="sv" style="color:var(--blue)">'+item.sysQty+'</div><div class="sl">في النظام</div></div>'+
    '<div class="si"><div class="sv" style="color:var(--green)">'+item.receivedQty+'</div><div class="sl">المستلمة</div></div>'+
    '<div class="si"><div class="sv" style="color:'+(d<0?'var(--red)':'var(--green)')+'">'+(d>0?'+':'')+d+'</div><div class="sl">الفرق</div></div>';
  document.getElementById('detGrid').innerHTML=
    '<div class="di"><div class="dil">الفئة</div><div class="dv">'+item.category+'</div></div>'+
    '<div class="di"><div class="dil">رقم الصنف</div><div class="dv" style="font-family:monospace">'+item.sku+'</div></div>'+
    '<div class="di"><div class="dil">المخزن</div><div class="dv">'+item.warehouse+'</div></div>'+
    '<div class="di"><div class="dil">الحاوية</div><div class="dv" style="font-family:monospace">'+item.container+'</div></div>'+
    '<div class="di"><div class="dil">المورد</div><div class="dv">'+item.supplier+'</div></div>'+
    '<div class="di"><div class="dil">الحد الأدنى</div><div class="dv">'+item.minQty+'</div></div>'+
    '<div class="di"><div class="dil">المسؤول</div><div class="dv">'+item.responsible+'</div></div>'+
    '<div class="di"><div class="dil">تاريخ الدخول</div><div class="dv" style="font-size:13px">'+fdate(item.entryDate)+'</div></div>';
  mkch('detChart',{type:'bar',data:{labels:['النظام','المستلمة','الفعلية','الحد الأدنى'],datasets:[{data:[item.sysQty,item.receivedQty,item.actualQty,item.minQty],backgroundColor:['#4f8ef7','#2dd4a0',d<0?'#f05555':'#f0a030','#4a5068'],borderRadius:4}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{x:{ticks:{color:'#8b91a8',font:{size:11}},grid:{display:false}},y:{ticks:{color:'#8b91a8',font:{size:10}},grid:{color:'rgba(255,255,255,0.06)'},beginAtZero:true}}}});
  document.getElementById('detEditBtn').onclick=function(){closeOv('detailOverlay');openEditItem(id);};
  document.getElementById('detailOverlay').classList.add('open');
}

// ─── EXPORT ───────────────────────────────────
function exportCSV(){
  var h=['اسم الصنف','الفئة','رقم الصنف','المخزن','رقم الحاوية','النظام','المستلم','الفعلي','الفرق','الحد الأدنى','المورد','تاريخ الدخول','المسؤول','الحالة'];
  var rows=inventory.map(function(i){return[i.name,i.category,i.sku,i.warehouse,i.container,i.sysQty,i.receivedQty,i.actualQty,i.actualQty-i.receivedQty,i.minQty,i.supplier,i.entryDate,i.responsible,i.status];});
  var csv='\uFEFF'+h.join(',')+'\n'+rows.map(function(r){return r.join(',');}).join('\n');
  var a=document.createElement('a');a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv;charset=utf-8;'}));a.download='inventory_'+new Date().toISOString().split('T')[0]+'.csv';a.click();
  toast('تم تصدير البيانات');
}

// ─── INIT ─────────────────────────────────────
window.addEventListener('DOMContentLoaded', function(){
  document.getElementById('pageDate').textContent=fdate(new Date().toISOString().split('T')[0]);
  renderDashboard();
});
</script>
</body>
</html>
