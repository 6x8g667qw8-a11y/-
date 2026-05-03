<div dir="rtl"># </div>  
<div dir="rtl"></div>  
<!DOCTYPE html>  
  
<html lang="ar" dir="rtl">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">  
<meta name="apple-mobile-web-app-capable" content="yes">  
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">  
<meta name="apple-mobile-web-app-title" content="الهيثم">  
<meta name="theme-color" content="#00b4a6">  
<title>مختبر الهيثم - المنظومة المالية</title>  
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;800;900&family=Cairo:wght@300;400;600;700;900&display=swap" rel="stylesheet">  
<style>  
:root {  
  --navy:#0a1628; --navy2:#0f2044; --teal:#00b4a6; --teal2:#00d4c4;  
  --gold:#e8a020; --gold2:#f5b942; --red:#e84040; --green:#22c55e;  
  --bg:#060e1e; --card:#0d1f3c; --card2:#122448;  
  --border:rgba(0,180,166,0.18); --text:#e8f0fe; --muted:#7a94b8;  
}  
*{box-sizing:border-box;margin:0;padding:0;}  
body{font-family:'Tajawal',sans-serif;background:var(--bg);color:var(--text);min-height:100vh;  
  background-image:radial-gradient(ellipse at 80% 10%,rgba(0,180,166,0.07) 0%,transparent 60%),  
  radial-gradient(ellipse at 20% 80%,rgba(14,48,100,0.4) 0%,transparent 60%);  
  padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);}  
.header{background:linear-gradient(135deg,var(--navy2) 0%,#0a1e40 100%);border-bottom:2px solid var(--teal);  
  padding:0 16px;display:flex;align-items:center;justify-content:space-between;  
  height:64px;position:sticky;top:0;z-index:100;box-shadow:0 4px 24px rgba(0,180,166,0.12);}  
.logo{display:flex;align-items:center;gap:10px;}  
.logo-icon{width:40px;height:40px;background:linear-gradient(135deg,var(--teal),var(--teal2));border-radius:10px;  
  display:flex;align-items:center;justify-content:center;font-size:18px;box-shadow:0 0 18px rgba(0,180,166,0.4);flex-shrink:0;}  
.logo-text h1{font-family:'Cairo',sans-serif;font-size:14px;font-weight:900;color:#fff;line-height:1.2;}  
.logo-text p{font-size:10px;color:var(--teal);}  
.header-right{display:flex;align-items:center;gap:8px;}  
.header-date{font-size:10px;color:var(--muted);text-align:left;}  
.pwa-btn{background:var(--teal);color:#fff;border:none;border-radius:7px;padding:6px 10px;  
  font-size:11px;font-weight:700;cursor:pointer;font-family:'Tajawal',sans-serif;display:none;white-space:nowrap;}  
.nav{background:var(--navy2);border-bottom:1px solid var(--border);display:flex;gap:2px;  
  padding:6px 10px;overflow-x:auto;scrollbar-width:none;-webkit-overflow-scrolling:touch;}  
.nav::-webkit-scrollbar{display:none;}  
.nav-btn{padding:7px 13px;border-radius:7px;border:none;cursor:pointer;font-family:'Tajawal',sans-serif;  
  font-size:12px;font-weight:600;color:var(--muted);background:transparent;transition:all 0.2s;  
  white-space:nowrap;flex-shrink:0;-webkit-tap-highlight-color:transparent;}  
.nav-btn:hover{color:var(--text);background:rgba(255,255,255,0.06);}  
.nav-btn.active{background:var(--teal);color:#fff;box-shadow:0 0 14px rgba(0,180,166,0.35);}  
.main{padding:18px 14px;max-width:1400px;margin:0 auto;}  
.section{display:none;}.section.active{display:block;}  
.cards-row{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:10px;margin-bottom:20px;}  
.stat-card{background:var(--card);border:1px solid var(--border);border-radius:12px;padding:15px 16px;  
  position:relative;overflow:hidden;transition:transform 0.2s;}  
.stat-card:active{transform:scale(0.98);}  
.stat-card::before{content:'';position:absolute;top:0;right:0;width:60px;height:60px;  
  background:radial-gradient(circle,rgba(0,180,166,0.12),transparent 70%);}  
.stat-icon{font-size:20px;margin-bottom:7px;}  
.stat-label{font-size:11px;color:var(--muted);margin-bottom:4px;}  
.stat-val{font-size:16px;font-weight:800;}  
.green{color:var(--green);} .red{color:var(--red);} .gold{color:var(--gold);} .teal{color:var(--teal);}  
.sec-title{display:flex;align-items:center;gap:8px;font-family:'Cairo',sans-serif;font-size:14px;  
  font-weight:800;color:var(--teal);margin-bottom:14px;padding-bottom:9px;border-bottom:1px solid var(--border);}  
.form-card{background:var(--card);border:1px solid var(--border);border-radius:12px;padding:16px;margin-bottom:16px;}  
.form-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px;}  
.form-group{display:flex;flex-direction:column;gap:4px;}  
label{font-size:11px;color:var(--muted);font-weight:600;}  
input,select,textarea{background:var(--navy2);border:1px solid rgba(0,180,166,0.25);border-radius:7px;  
  color:var(--text);font-family:'Tajawal',sans-serif;font-size:14px;padding:9px 11px;  
  outline:none;transition:border-color 0.2s;-webkit-appearance:none;appearance:none;}  
input:focus,select:focus,textarea:focus{border-color:var(--teal);box-shadow:0 0 0 3px rgba(0,180,166,0.1);}  
select{background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6'%3E%3Cpath d='M5 6L0 0h10z' fill='%2300b4a6'/%3E%3C/svg%3E");background-repeat:no-repeat;background-position:left 10px center;padding-left:28px;}  
select option{background:#0f2044;}  
textarea{resize:vertical;min-height:55px;}  
.btn{padding:9px 18px;border-radius:7px;border:none;cursor:pointer;font-family:'Tajawal',sans-serif;  
  font-size:13px;font-weight:700;transition:all 0.2s;-webkit-tap-highlight-color:transparent;}  
.btn:active{transform:scale(0.97);}  
.btn-primary{background:var(--teal);color:#fff;}  
.btn-primary:hover{background:var(--teal2);}  
.btn-danger{background:var(--red);color:#fff;}  
.btn-gold{background:var(--gold);color:#fff;}  
.btn-outline{background:transparent;color:var(--teal);border:1px solid var(--teal);}  
.btn-sm{padding:5px 11px;font-size:11px;}  
.btn-row{display:flex;gap:8px;margin-top:12px;flex-wrap:wrap;}  
.table-wrap{overflow-x:auto;border-radius:10px;border:1px solid var(--border);-webkit-overflow-scrolling:touch;}  
table{width:100%;border-collapse:collapse;font-size:12px;}  
thead{background:var(--card2);}  
th{padding:10px 11px;text-align:right;color:var(--teal);font-weight:700;white-space:nowrap;border-bottom:1px solid var(--border);}  
td{padding:9px 11px;border-bottom:1px solid rgba(255,255,255,0.04);white-space:nowrap;}  
tr:last-child td{border-bottom:none;}  
tr:hover td{background:rgba(0,180,166,0.04);}  
.badge{display:inline-block;padding:2px 8px;border-radius:20px;font-size:10px;font-weight:700;}  
.badge-teal{background:rgba(0,180,166,0.18);color:var(--teal);}  
.badge-gold{background:rgba(232,160,32,0.18);color:var(--gold);}  
.badge-red{background:rgba(232,64,64,0.18);color:var(--red);}  
.badge-green{background:rgba(34,197,94,0.18);color:var(--green);}  
.date-bar{display:flex;align-items:center;gap:8px;margin-bottom:14px;background:var(--card);  
  border:1px solid var(--border);border-radius:9px;padding:9px 13px;flex-wrap:wrap;}  
.date-bar label{color:var(--muted);font-size:11px;white-space:nowrap;}  
.date-bar input{width:auto;min-width:130px;}  
.summary-box{background:linear-gradient(135deg,var(--navy2),#0a1e40);border:1px solid var(--teal);  
  border-radius:12px;padding:16px;margin-top:14px;}  
.summary-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:12px;}  
.sum-item{text-align:center;}  
.sum-item .lbl{font-size:11px;color:var(--muted);margin-bottom:4px;}  
.sum-item .val{font-size:16px;font-weight:800;}  
.two-col{display:grid;grid-template-columns:1fr 1fr;gap:14px;}  
@media(max-width:680px){.two-col{grid-template-columns:1fr;}}  
.divider{height:1px;background:var(--border);margin:14px 0;}  
.pay-tags{display:flex;gap:5px;flex-wrap:wrap;margin-top:6px;}  
.pay-tag{padding:6px 12px;border-radius:20px;font-size:12px;font-weight:600;cursor:pointer;  
  border:1px solid transparent;transition:all 0.2s;-webkit-tap-highlight-color:transparent;}  
.pay-tag:not(.selected){background:rgba(255,255,255,0.05);color:var(--muted);border-color:rgba(255,255,255,0.1);}  
.pay-tag.selected{background:var(--teal);color:#fff;border-color:var(--teal);}  
.profit-bar{margin-top:7px;height:7px;background:rgba(255,255,255,0.08);border-radius:3px;overflow:hidden;}  
.profit-fill{height:100%;background:linear-gradient(90deg,var(--teal),var(--green));border-radius:3px;transition:width 0.6s ease;}  
.sub-tabs{display:flex;gap:5px;margin-bottom:14px;flex-wrap:wrap;}  
.sub-tab{padding:6px 13px;border-radius:7px;border:1px solid var(--border);cursor:pointer;font-size:12px;  
  font-weight:600;color:var(--muted);background:transparent;transition:all 0.2s;  
  font-family:'Tajawal',sans-serif;-webkit-tap-highlight-color:transparent;}  
.sub-tab.active{background:rgba(0,180,166,0.15);border-color:var(--teal);color:var(--teal);}  
.sub-panel{display:none;}.sub-panel.active{display:block;}  
::-webkit-scrollbar{width:4px;height:4px;}  
::-webkit-scrollbar-track{background:var(--navy);}  
::-webkit-scrollbar-thumb{background:var(--teal);border-radius:2px;}  
.toast{position:fixed;bottom:calc(20px + env(safe-area-inset-bottom,0px));left:50%;  
  transform:translateX(-50%) translateY(80px);background:var(--teal);color:#fff;  
  padding:10px 20px;border-radius:9px;font-size:13px;font-weight:600;z-index:9999;  
  transition:transform 0.3s ease;box-shadow:0 6px 20px rgba(0,180,166,0.4);white-space:nowrap;}  
.toast.show{transform:translateX(-50%) translateY(0);}  
/* Settings */  
.settings-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:16px;}  
.settings-section{background:var(--card);border:1px solid var(--border);border-radius:12px;padding:18px;}  
.settings-section h3{font-family:'Cairo',sans-serif;font-size:13px;font-weight:800;color:var(--teal);  
  margin-bottom:12px;padding-bottom:9px;border-bottom:1px solid var(--border);display:flex;align-items:center;gap:7px;}  
.tag-item{display:inline-flex;align-items:center;gap:5px;background:rgba(0,180,166,0.12);  
  border:1px solid rgba(0,180,166,0.25);border-radius:20px;padding:4px 10px;margin:3px;font-size:12px;color:var(--teal);}  
.tag-item button{background:none;border:none;color:var(--red);cursor:pointer;font-size:13px;padding:0 2px;}  
.tags-container{display:flex;flex-wrap:wrap;gap:3px;margin-bottom:9px;min-height:28px;}  
.add-row{display:flex;gap:7px;}  
.add-row input{flex:1;}  
.info-box{background:rgba(0,180,166,0.07);border:1px solid rgba(0,180,166,0.18);border-radius:7px;  
  padding:10px 12px;font-size:11px;color:var(--muted);margin-top:8px;line-height:1.7;}  
.pwa-banner{background:linear-gradient(135deg,#0a2a1a,#0a1e1a);border:1px solid rgba(0,180,166,0.4);  
  border-radius:12px;padding:16px;margin-bottom:16px;display:none;}  
.pwa-banner.show{display:block;}  
.pwa-banner h3{color:var(--teal);font-size:14px;margin-bottom:10px;}  
.pwa-steps{list-style:none;}  
.pwa-steps li{padding:7px 0;border-bottom:1px solid rgba(255,255,255,0.05);font-size:12px;  
  display:flex;align-items:flex-start;gap:9px;}  
.pwa-steps li:last-child{border-bottom:none;}  
.step-num{width:20px;height:20px;border-radius:50%;background:var(--teal);color:#fff;  
  font-size:10px;font-weight:800;display:flex;align-items:center;justify-content:center;flex-shrink:0;margin-top:1px;}  
.live-clock{font-size:20px;font-weight:800;color:var(--teal);font-family:'Cairo',sans-serif;}  
.live-date-str{font-size:12px;color:var(--muted);margin-top:2px;}  
/* Modal */  
.modal-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.75);z-index:500;  
  align-items:center;justify-content:center;padding:16px;}  
.modal-overlay.open{display:flex;}  
.modal{background:var(--card);border:1px solid var(--teal);border-radius:12px;  
  padding:20px;width:100%;max-width:400px;}  
.modal h3{color:var(--teal);font-size:14px;margin-bottom:14px;font-family:'Cairo',sans-serif;}  
.modal .form-group{margin-bottom:10px;}  
.modal-btns{display:flex;gap:7px;margin-top:14px;}  
</style>  
</head>  
<body>  
  
<div class="header">  
  <div class="logo">  
    <div class="logo-icon">🔬</div>  
    <div class="logo-text">  
      <h1 id="lab-name-display">مختبر الهيثم للتحاليل الطبية</h1>  
      <p>المنظومة المالية المتكاملة</p>  
    </div>  
  </div>  
  <div class="header-right">  
    <div class="header-date" id="headerDate"></div>  
    <button class="pwa-btn" id="installBtn" onclick="installPWA()">📲 تثبيت</button>  
  </div>  
</div>  
  
<div class="nav">  
  <button class="nav-btn active" onclick="showSection('dashboard',this)">📊 الرئيسية</button>  
  <button class="nav-btn" onclick="showSection('revenue',this)">💰 الإيرادات</button>  
  <button class="nav-btn" onclick="showSection('expenses',this)">📤 المصروفات</button>  
  <button class="nav-btn" onclick="showSection('debts',this)">🏢 الموردون</button>  
  <button class="nav-btn" onclick="showSection('labs',this)">🔄 المعامل</button>  
  <button class="nav-btn" onclick="showSection('salaries',this)">👥 الرواتب</button>  
  <button class="nav-btn" onclick="showSection('monthly',this)">📅 التقرير</button>  
  <button class="nav-btn" onclick="showSection('settings',this)">⚙️ الإعدادات</button>  
</div>  
  
<div class="main">  
  
<!-- DASHBOARD -->  
  
<div class="section active" id="sec-dashboard">  
  <div class="cards-row">  
    <div class="stat-card"><div class="stat-icon">💰</div><div class="stat-label">إيرادات اليوم</div><div class="stat-val green" id="dash-today-rev">0</div></div>  
    <div class="stat-card"><div class="stat-icon">📤</div><div class="stat-label">مصروفات اليوم</div><div class="stat-val red" id="dash-today-exp">0</div></div>  
    <div class="stat-card"><div class="stat-icon">📊</div><div class="stat-label">صافي اليوم</div><div class="stat-val teal" id="dash-today-net">0</div></div>  
    <div class="stat-card"><div class="stat-icon">📅</div><div class="stat-label">إيرادات الشهر</div><div class="stat-val green" id="dash-month-rev">0</div></div>  
    <div class="stat-card"><div class="stat-icon">🏢</div><div class="stat-label">ديون الموردين</div><div class="stat-val gold" id="dash-debts">0</div></div>  
    <div class="stat-card"><div class="stat-icon">🔄</div><div class="stat-label">مستحقات المعامل</div><div class="stat-val teal" id="dash-labs">0</div></div>  
  </div>  
  <div class="two-col">  
    <div><div class="sec-title">📋 آخر الإيرادات</div>  
      <div class="table-wrap"><table><thead><tr><th>التاريخ</th><th>المبلغ</th><th>الدفع</th></tr></thead><tbody id="dash-rev-table"></tbody></table></div></div>  
    <div><div class="sec-title">📋 آخر المصروفات</div>  
      <div class="table-wrap"><table><thead><tr><th>التاريخ</th><th>البند</th><th>المبلغ</th></tr></thead><tbody id="dash-exp-table"></tbody></table></div></div>  
  </div>  
</div>  
  
<!-- REVENUE -->  
  
<div class="section" id="sec-revenue">  
  <div class="sec-title">💰 تسجيل الإيرادات اليومية</div>  
  <div class="form-card">  
    <div class="form-grid">  
      <div class="form-group"><label>التاريخ</label><input type="date" id="rev-date"></div>  
      <div class="form-group"><label>المبلغ</label><input type="number" id="rev-amount" placeholder="0" inputmode="decimal"></div>  
      <div class="form-group"><label>ملاحظات</label><input type="text" id="rev-note" placeholder="اختياري"></div>  
    </div>  
    <div style="margin-top:12px"><label>طريقة الدفع</label><div class="pay-tags" id="pay-tags-container"></div></div>  
    <div class="btn-row"><button class="btn btn-primary" onclick="addRevenue()">➕ تسجيل الإيراد</button></div>  
  </div>  
  <div class="date-bar">  
    <label>تصفية:</label><input type="date" id="rev-filter-date" oninput="renderRevenue()">  
    <button class="btn btn-sm btn-outline" onclick="document.getElementById('rev-filter-date').value='';renderRevenue()">الكل</button>  
  </div>  
  <div class="table-wrap"><table><thead><tr><th>التاريخ</th><th>المبلغ</th><th>طريقة الدفع</th><th>ملاحظات</th><th>✏️</th><th>🗑</th></tr></thead><tbody id="revenue-table"></tbody></table></div>  
  <div class="summary-box"><div class="summary-grid" id="rev-methods-summary"></div></div>  
</div>  
  
<!-- EXPENSES -->  
  
<div class="section" id="sec-expenses">  
  <div class="sec-title">📤 تسجيل المصروفات</div>  
  <div class="form-card">  
    <div class="form-grid">  
      <div class="form-group"><label>التاريخ</label><input type="date" id="exp-date"></div>  
      <div class="form-group"><label>نوع المصروف</label>  
        <select id="exp-type"><option>راتب يومي</option><option>سلفة</option><option>مستلزمات</option><option>فواتير</option><option>صيانة</option><option>أخرى</option></select></div>  
      <div class="form-group"><label>البند / الوصف</label><input type="text" id="exp-desc" placeholder="وصف المصروف"></div>  
      <div class="form-group"><label>المبلغ</label><input type="number" id="exp-amount" placeholder="0" inputmode="decimal"></div>  
      <div class="form-group"><label>المستلم</label><input type="text" id="exp-recipient" placeholder="الاسم (اختياري)"></div>  
    </div>  
    <div class="btn-row"><button class="btn btn-primary" onclick="addExpense()">➕ تسجيل المصروف</button></div>  
  </div>  
  <div class="date-bar">  
    <label>تصفية:</label><input type="date" id="exp-filter-date" oninput="renderExpenses()">  
    <button class="btn btn-sm btn-outline" onclick="document.getElementById('exp-filter-date').value='';renderExpenses()">الكل</button>  
  </div>  
  <div class="table-wrap"><table><thead><tr><th>التاريخ</th><th>النوع</th><th>البند</th><th>المستلم</th><th>المبلغ</th><th>✏️</th><th>🗑</th></tr></thead><tbody id="expenses-table"></tbody></table></div>  
  <div class="summary-box"><div class="summary-grid">  
    <div class="sum-item"><div class="lbl">رواتب يومية</div><div class="val red" id="exp-sum-salary">0</div></div>  
    <div class="sum-item"><div class="lbl">سلف</div><div class="val gold" id="exp-sum-advance">0</div></div>  
    <div class="sum-item"><div class="lbl">أخرى</div><div class="val" id="exp-sum-misc">0</div></div>  
    <div class="sum-item"><div class="lbl">الإجمالي</div><div class="val red" id="exp-sum-total">0</div></div>  
  </div></div>  
</div>  
  
<!-- DEBTS -->  
  
<div class="section" id="sec-debts">  
  <div class="sec-title">🏢 ديون شركات المحاليل</div>  
  <div class="form-card">  
    <div class="form-grid">  
      <div class="form-group"><label>اختر شركة محفوظة</label><select id="debt-company-sel"><option value="">-- اختر --</option></select></div>  
      <div class="form-group"><label>أو اكتب اسم جديد</label><input type="text" id="debt-company" placeholder="اسم الشركة"></div>  
      <div class="form-group"><label>المبلغ الأصلي</label><input type="number" id="debt-original" placeholder="0" inputmode="decimal"></div>  
      <div class="form-group"><label>تاريخ الدين</label><input type="date" id="debt-date"></div>  
      <div class="form-group"><label>رقم الفاتورة / ملاحظة</label><input type="text" id="debt-note" placeholder="اختياري"></div>  
    </div>  
    <div class="btn-row"><button class="btn btn-primary" onclick="addDebt()">➕ إضافة دين</button></div>  
  </div>  
  <div class="table-wrap"><table><thead><tr><th>الشركة</th><th>الأصلي</th><th>المدفوع</th><th>المتبقي</th><th>التاريخ</th><th>الحالة</th><th>دفع</th><th>🗑</th></tr></thead><tbody id="debts-table"></tbody></table></div>  
  <div class="summary-box"><div class="summary-grid">  
    <div class="sum-item"><div class="lbl">إجمالي الديون</div><div class="val gold" id="debt-total">0</div></div>  
    <div class="sum-item"><div class="lbl">المدفوع</div><div class="val green" id="debt-paid-total">0</div></div>  
    <div class="sum-item"><div class="lbl">المتبقي</div><div class="val red" id="debt-remaining-total">0</div></div>  
  </div></div>  
</div>  
  
<!-- LABS -->  
  
<div class="section" id="sec-labs">  
  <div class="sec-title">🔄 حسابات المعامل الخارجية</div>  
  <div class="form-card">  
    <div class="form-grid">  
      <div class="form-group"><label>اختر معمل محفوظ</label><select id="lab-name-sel"><option value="">-- اختر --</option></select></div>  
      <div class="form-group"><label>أو اكتب اسم جديد</label><input type="text" id="lab-name-input" placeholder="اسم المعمل"></div>  
      <div class="form-group"><label>الفترة / الشهر</label><input type="month" id="lab-period"></div>  
      <div class="form-group"><label>القيمة الإجمالية</label><input type="number" id="lab-total" placeholder="0" oninput="calcLabNet()" inputmode="decimal"></div>  
      <div class="form-group"><label>نسبة الخصم %</label><input type="number" id="lab-discount" placeholder="0" min="0" max="100" oninput="calcLabNet()" inputmode="decimal"></div>  
      <div class="form-group"><label>مبلغ الخصم</label><input type="number" id="lab-discount-amount" placeholder="0" readonly style="opacity:0.7"></div>  
      <div class="form-group"><label>الصافي المستحق</label><input type="number" id="lab-net" placeholder="0" readonly style="color:var(--teal);font-weight:700"></div>  
    </div>  
    <div class="btn-row"><button class="btn btn-primary" onclick="addLab()">➕ إضافة حساب معمل</button></div>  
  </div>  
  <div class="table-wrap"><table><thead><tr><th>المعمل</th><th>الفترة</th><th>الإجمالي</th><th>الخصم%</th><th>مبلغ الخصم</th><th>الصافي</th><th>الحالة</th><th>إجراء</th></tr></thead><tbody id="labs-table"></tbody></table></div>  
  <div class="summary-box"><div class="summary-grid">  
    <div class="sum-item"><div class="lbl">إجمالي القيم</div><div class="val" id="lab-sum-total">0</div></div>  
    <div class="sum-item"><div class="lbl">الخصومات</div><div class="val gold" id="lab-sum-disc">0</div></div>  
    <div class="sum-item"><div class="lbl">الصافي المستحق</div><div class="val teal" id="lab-sum-net">0</div></div>  
    <div class="sum-item"><div class="lbl">المحصل</div><div class="val green" id="lab-sum-collected">0</div></div>  
  </div></div>  
</div>  
  
<!-- SALARIES -->  
  
<div class="section" id="sec-salaries">  
  <div class="sec-title">👥 إدارة الرواتب</div>  
  <div class="sub-tabs">  
    <button class="sub-tab active" onclick="showSubTab('emp-tab',this)">🧑‍💼 الموظفون</button>  
    <button class="sub-tab" onclick="showSubTab('sal-tab',this)">💸 صرف الرواتب</button>  
    <button class="sub-tab" onclick="showSubTab('adv-tab',this)">📋 السلف</button>  
  </div>  
  <div class="sub-panel active" id="emp-tab">  
    <div class="form-card"><div class="form-grid">  
      <div class="form-group"><label>الاسم الكامل</label><input type="text" id="emp-name" placeholder="اسم الموظف"></div>  
      <div class="form-group"><label>المنصب</label><input type="text" id="emp-position" placeholder="محلل طبي"></div>  
      <div class="form-group"><label>نوع الراتب</label><select id="emp-salary-type"><option value="شهري">شهري</option><option value="يومي">يومي</option></select></div>  
      <div class="form-group"><label>الراتب الأساسي</label><input type="number" id="emp-salary" placeholder="0" inputmode="decimal"></div>  
    </div><div class="btn-row"><button class="btn btn-primary" onclick="addEmployee()">➕ إضافة موظف</button></div></div>  
    <div class="table-wrap"><table><thead><tr><th>الاسم</th><th>المنصب</th><th>النوع</th><th>الراتب</th><th>🗑</th></tr></thead><tbody id="employees-table"></tbody></table></div>  
  </div>  
  <div class="sub-panel" id="sal-tab">  
    <div class="form-card"><div class="form-grid">  
      <div class="form-group"><label>الموظف</label><select id="sal-emp"></select></div>  
      <div class="form-group"><label>الشهر</label><input type="month" id="sal-month"></div>  
      <div class="form-group"><label>المبلغ</label><input type="number" id="sal-amount" placeholder="0" inputmode="decimal"></div>  
      <div class="form-group"><label>ملاحظات</label><input type="text" id="sal-note" placeholder="راتب كامل / جزئي"></div>  
    </div><div class="btn-row"><button class="btn btn-primary" onclick="addSalaryPayment()">➕ تسجيل الراتب</button></div></div>  
    <div class="table-wrap"><table><thead><tr><th>الموظف</th><th>الشهر</th><th>المبلغ</th><th>ملاحظات</th><th>التاريخ</th><th>🗑</th></tr></thead><tbody id="salaries-table"></tbody></table></div>  
  </div>  
  <div class="sub-panel" id="adv-tab">  
    <div class="form-card"><div class="form-grid">  
      <div class="form-group"><label>الموظف</label><select id="adv-emp"></select></div>  
      <div class="form-group"><label>التاريخ</label><input type="date" id="adv-date"></div>  
      <div class="form-group"><label>المبلغ</label><input type="number" id="adv-amount" placeholder="0" inputmode="decimal"></div>  
      <div class="form-group"><label>السبب</label><input type="text" id="adv-note" placeholder="سبب السلفة"></div>  
    </div><div class="btn-row"><button class="btn btn-primary" onclick="addAdvance()">➕ تسجيل سلفة</button></div></div>  
    <div class="table-wrap"><table><thead><tr><th>الموظف</th><th>التاريخ</th><th>المبلغ</th><th>السبب</th><th>الحالة</th><th>إجراء</th></tr></thead><tbody id="advances-table"></tbody></table></div>  
    <div class="summary-box"><div class="summary-grid">  
      <div class="sum-item"><div class="lbl">إجمالي السلف</div><div class="val gold" id="adv-total">0</div></div>  
      <div class="sum-item"><div class="lbl">المسترد</div><div class="val green" id="adv-recovered">0</div></div>  
      <div class="sum-item"><div class="lbl">المتبقي</div><div class="val red" id="adv-pending">0</div></div>  
    </div></div>  
  </div>  
</div>  
  
<!-- MONTHLY REPORT -->  
  
<div class="section" id="sec-monthly">  
  <div class="sec-title">📅 التقرير الشهري</div>  
  <div class="date-bar"><label>الشهر:</label><input type="month" id="report-month" oninput="generateReport()"></div>  
  <div class="cards-row">  
    <div class="stat-card"><div class="stat-icon">💰</div><div class="stat-label">إجمالي الإيرادات</div><div class="stat-val green" id="rep-revenue">0</div></div>  
    <div class="stat-card"><div class="stat-icon">📤</div><div class="stat-label">إجمالي المصروفات</div><div class="stat-val red" id="rep-expenses">0</div></div>  
    <div class="stat-card"><div class="stat-icon">👥</div><div class="stat-label">إجمالي الرواتب</div><div class="stat-val gold" id="rep-salaries">0</div></div>  
    <div class="stat-card"><div class="stat-icon">📊</div><div class="stat-label">صافي الربح</div><div class="stat-val teal" id="rep-net">0</div></div>  
  </div>  
  <div class="summary-box">  
    <div class="sec-title" style="margin-bottom:12px">الإيرادات حسب طريقة الدفع</div>  
    <div class="summary-grid" id="rep-methods-summary"></div>  
    <div class="divider"></div>  
    <div id="rep-profit-label" style="font-size:11px;color:var(--muted);margin-bottom:5px">نسبة الربح: 0%</div>  
    <div class="profit-bar"><div class="profit-fill" id="rep-profit-bar" style="width:0%"></div></div>  
  </div>  
  <div style="margin-top:18px"><div class="sec-title">📋 تفاصيل يومية</div>  
    <div class="table-wrap"><table><thead><tr><th>اليوم</th><th>الإيرادات</th><th>المصروفات</th><th>الرواتب</th><th>الصافي</th></tr></thead><tbody id="rep-daily-table"></tbody></table></div>  
  </div>  
</div>  
  
<!-- SETTINGS -->  
  
<div class="section" id="sec-settings">  
  <div class="sec-title">⚙️ الإعدادات</div>  
  
  <div class="pwa-banner" id="pwa-banner">  
    <h3>📲 تثبيت التطبيق على الآيفون</h3>  
    <ul class="pwa-steps">  
      <li><div class="step-num">1</div><div>افتح هذه الصفحة في متصفح <strong>Safari</strong> (لا يعمل في Chrome)</div></li>  
      <li><div class="step-num">2</div><div>اضغط زر <strong>المشاركة</strong> ⬆️ في أسفل الشاشة</div></li>  
      <li><div class="step-num">3</div><div>اختر <strong>"إضافة إلى الشاشة الرئيسية"</strong></div></li>  
      <li><div class="step-num">4</div><div>اضغط <strong>إضافة</strong> ✅ — سيظهر أيقونة المختبر على شاشتك</div></li>  
    </ul>  
    <div class="info-box">💾 البيانات محفوظة على جهازك · يعمل بدون إنترنت بعد التثبيت</div>  
  </div>  
  
  <div class="settings-grid">  
    <!-- Lab Info -->  
    <div class="settings-section">  
      <h3>🏥 بيانات المختبر</h3>  
      <div class="form-group" style="margin-bottom:10px"><label>اسم المختبر</label><input type="text" id="set-lab-name"></div>  
      <div class="form-group" style="margin-bottom:10px"><label>العملة</label>  
        <select id="set-currency">  
          <option value="ر.ي">ريال يمني (ر.ي)</option>  
          <option value="ر.س">ريال سعودي (ر.س)</option>  
          <option value="د.إ">درهم إماراتي (د.إ)</option>  
          <option value="د.ك">دينار كويتي (د.ك)</option>  
          <option value="ر.ع">ريال عماني (ر.ع)</option>  
          <option value="د.ب">دينار بحريني (د.ب)</option>  
          <option value="ر.ق">ريال قطري (ر.ق)</option>  
          <option value="USD">دولار أمريكي (USD)</option>  
        </select>  
      </div>  
      <div class="form-group" style="margin-bottom:10px"><label>المنطقة الزمنية</label>  
        <select id="set-timezone">  
          <option value="Asia/Aden">اليمن +3</option>  
          <option value="Asia/Riyadh">السعودية +3</option>  
          <option value="Asia/Dubai">الإمارات +4</option>  
          <option value="Asia/Kuwait">الكويت +3</option>  
          <option value="Asia/Qatar">قطر +3</option>  
          <option value="Asia/Muscat">عُمان +4</option>  
          <option value="Asia/Bahrain">البحرين +3</option>  
          <option value="Africa/Cairo">مصر +2</option>  
          <option value="Africa/Tripoli">ليبيا +2</option>  
          <option value="Africa/Casablanca">المغرب</option>  
        </select>  
      </div>  
      <div style="background:var(--navy2);border-radius:9px;padding:12px;text-align:center;margin-bottom:12px">  
        <div class="live-clock" id="live-clock">--:--:--</div>  
        <div class="live-date-str" id="live-date-str">--</div>  
      </div>  
      <button class="btn btn-primary" style="width:100%" onclick="saveSettings()">💾 حفظ الإعدادات</button>  
    </div>  
  
```  
<!-- Suppliers -->  
<div class="settings-section">  
  <h3>🏢 شركات الموردين</h3>  
  <div class="tags-container" id="suppliers-tags"></div>  
  <div class="add-row">  
    <input type="text" id="new-supplier" placeholder="اسم الشركة المورد">  
    <button class="btn btn-primary btn-sm" onclick="addSupplier()">إضافة</button>  
  </div>  
  <div class="info-box">تظهر كخيارات سريعة في قسم ديون الموردين</div>  
</div>  
  
<!-- Ext Labs -->  
<div class="settings-section">  
  <h3>🔄 المعامل الخارجية</h3>  
  <div class="tags-container" id="extlabs-tags"></div>  
  <div class="add-row">  
    <input type="text" id="new-extlab" placeholder="اسم المعمل">  
    <button class="btn btn-primary btn-sm" onclick="addExtLab()">إضافة</button>  
  </div>  
  <div class="info-box">تظهر كخيارات سريعة في قسم حسابات المعامل</div>  
</div>  
  
<!-- Payment Methods -->  
<div class="settings-section">  
  <h3>💳 طرق الدفع</h3>  
  <div class="tags-container" id="payment-methods-tags"></div>  
  <div class="add-row">  
    <input type="text" id="new-payment" placeholder="طريقة دفع جديدة">  
    <button class="btn btn-primary btn-sm" onclick="addPaymentMethod()">إضافة</button>  
  </div>  
  <div class="info-box">تظهر عند تسجيل الإيرادات</div>  
</div>  
  
<!-- Backup -->  
<div class="settings-section">  
  <h3>💾 النسخ الاحتياطي</h3>  
  <p style="font-size:11px;color:var(--muted);margin-bottom:12px;line-height:1.7">احفظ نسخة من بياناتك أو استعدها من ملف سابق</p>  
  <div style="display:flex;flex-direction:column;gap:8px">  
    <button class="btn btn-primary" onclick="exportData()">📤 تصدير البيانات (JSON)</button>  
    <label class="btn btn-outline" style="text-align:center;cursor:pointer">  
      📥 استيراد البيانات<input type="file" accept=".json" style="display:none" onchange="importData(event)">  
    </label>  
    <button class="btn" style="background:rgba(232,64,64,0.12);color:var(--red);border:1px solid var(--red)" onclick="clearAllData()">🗑️ مسح كل البيانات</button>  
  </div>  
</div>  
  
<!-- App Info -->  
<div class="settings-section">  
  <h3>ℹ️ معلومات التطبيق</h3>  
  <div style="font-size:12px;color:var(--muted);line-height:2.2">  
    <div>📌 الإصدار: <span style="color:var(--teal)">2.0</span></div>  
    <div>💾 التخزين: <span style="color:var(--teal)">محلي على الجهاز</span></div>  
    <div>🌐 يعمل بدون إنترنت: <span style="color:var(--green)">✅ نعم</span></div>  
    <div>📱 iOS / Android / Desktop: <span style="color:var(--green)">✅</span></div>  
  </div>  
  <div class="info-box" style="margin-top:12px">🔬 <strong>مختبر الهيثم للتحاليل الطبية</strong><br>المنظومة المالية المتكاملة</div>  
</div>  
```  
  
  </div>  
</div>  
  
</div><!-- /main -->  
  
<!-- Modal -->  
  
<div class="modal-overlay" id="edit-modal">  
  <div class="modal">  
    <h3 id="modal-title">تعديل</h3>  
    <div id="modal-body"></div>  
    <div class="modal-btns">  
      <button class="btn btn-primary" onclick="saveEdit()">💾 حفظ</button>  
      <button class="btn btn-outline" onclick="closeModal()">إلغاء</button>  
    </div>  
  </div>  
</div>  
  
<div class="toast" id="toast"></div>  
  
<script>  
// Service Worker for offline support  
if('serviceWorker' in navigator){  
  const sw=`const C='haitham-v2';self.addEventListener('install',e=>{self.skipWaiting();});self.addEventListener('activate',e=>{self.clients.claim();});self.addEventListener('fetch',e=>{e.respondWith(caches.match(e.request).then(r=>r||fetch(e.request).then(res=>{const cl=res.clone();caches.open(C).then(c=>c.put(e.request,cl));return res;}).catch(()=>caches.match(e.request))));});`;  
  const blob=new Blob([sw],{type:'application/javascript'});  
  navigator.serviceWorker.register(URL.createObjectURL(blob)).catch(()=>{});  
}  
  
// ===== STATE =====  
const defaultSettings={  
  labName:'مختبر الهيثم للتحاليل الطبية',currency:'ر.ي',timezone:'Asia/Aden',  
  suppliers:['شركة فارماكير','مختبرات التحليل المتقدمة','الطب الحديث'],  
  extLabs:['مختبر المدينة','مختبر الأمل','مختبر الشفاء'],  
  paymentMethods:['كاش','يسر باي','موبي كاش','مصرفي باي','بطاقة مصرفية']  
};  
const state={  
  revenues:JSON.parse(localStorage.getItem('haitham_rev')||'[]'),  
  expenses:JSON.parse(localStorage.getItem('haitham_exp')||'[]'),  
  debts:JSON.parse(localStorage.getItem('haitham_debts')||'[]'),  
  labs:JSON.parse(localStorage.getItem('haitham_labs')||'[]'),  
  employees:JSON.parse(localStorage.getItem('haitham_employees')||'[]'),  
  salaryPayments:JSON.parse(localStorage.getItem('haitham_salaries')||'[]'),  
  advances:JSON.parse(localStorage.getItem('haitham_advances')||'[]'),  
  settings:JSON.parse(localStorage.getItem('haitham_settings')||JSON.stringify(defaultSettings))  
};  
// merge missing keys  
Object.keys(defaultSettings).forEach(k=>{if(state.settings[k]===undefined)state.settings[k]=defaultSettings[k];});  
  
function save(key,data){localStorage.setItem('haitham_'+key,JSON.stringify(data));}  
function cur(){return state.settings.currency||'ر.ي';}  
function fmt(n){return(Math.round(n*100)/100).toLocaleString('ar-SA')+' '+cur();}  
function fmtN(n){return(Math.round(n*100)/100).toLocaleString('ar-SA');}  
function getTZ(){return state.settings.timezone||'Asia/Aden';}  
function getLocalDate(){return new Date().toLocaleDateString('en-CA',{timeZone:getTZ()});}  
function getLocalMonth(){return getLocalDate().slice(0,7);}  
  
// Clock  
function updateClock(){  
  const now=new Date(),tz=getTZ();  
  const t=now.toLocaleTimeString('ar-SA',{timeZone:tz,hour:'2-digit',minute:'2-digit',second:'2-digit'});  
  const d=now.toLocaleDateString('ar-SA',{timeZone:tz,weekday:'long',year:'numeric',month:'long',day:'numeric'});  
  const dh=now.toLocaleDateString('ar-SA',{timeZone:tz,weekday:'short',year:'numeric',month:'short',day:'numeric'});  
  const cl=document.getElementById('live-clock'),dl=document.getElementById('live-date-str'),hd=document.getElementById('headerDate');  
  if(cl)cl.textContent=t; if(dl)dl.textContent=d; if(hd)hd.textContent=dh;  
}  
setInterval(updateClock,1000); updateClock();  
  
// PWA  
let deferredPrompt;  
window.addEventListener('beforeinstallprompt',e=>{e.preventDefault();deferredPrompt=e;document.getElementById('installBtn').style.display='block';});  
function installPWA(){if(deferredPrompt){deferredPrompt.prompt();deferredPrompt.userChoice.then(()=>{deferredPrompt=null;document.getElementById('installBtn').style.display='none';});}}  
const isIOS=/iPad|iPhone|iPod/.test(navigator.userAgent)&&!window.MSStream;  
const isSA=window.navigator.standalone||window.matchMedia('(display-mode: standalone)').matches;  
if(isIOS&&!isSA)document.getElementById('pwa-banner').classList.add('show');  
  
// Nav  
function showSection(id,btn){  
  document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));  
  document.querySelectorAll('.nav-btn').forEach(b=>b.classList.remove('active'));  
  document.getElementById('sec-'+id).classList.add('active');  
  if(btn)btn.classList.add('active');  
  if(id==='dashboard')updateDashboard();  
  if(id==='monthly')generateReport();  
  if(id==='salaries')refreshEmpSelects();  
  if(id==='settings')renderSettings();  
  if(id==='debts')renderDebtSel();  
  if(id==='labs')renderLabSel();  
}  
function showSubTab(tabId,btn){  
  document.querySelectorAll('.sub-panel').forEach(p=>p.classList.remove('active'));  
  document.querySelectorAll('.sub-tab').forEach(b=>b.classList.remove('active'));  
  document.getElementById(tabId).classList.add('active');btn.classList.add('active');  
  if(tabId==='sal-tab'||tabId==='adv-tab')refreshEmpSelects();  
}  
  
// Toast  
function showToast(msg){const t=document.getElementById('toast');t.textContent=msg;t.classList.add('show');setTimeout(()=>t.classList.remove('show'),2500);}  
  
// Modal  
let editCtx=null;  
function openModal(title,body,ctx){document.getElementById('modal-title').textContent=title;document.getElementById('modal-body').innerHTML=body;editCtx=ctx;document.getElementById('edit-modal').classList.add('open');}  
function closeModal(){document.getElementById('edit-modal').classList.remove('open');editCtx=null;}  
function saveEdit(){if(editCtx)editCtx();closeModal();}  
  
// Payment tags  
let selectedPayment='';  
function buildPayTags(){  
  const methods=state.settings.paymentMethods||['كاش'];  
  if(!selectedPayment||!methods.includes(selectedPayment))selectedPayment=methods[0];  
  const c=document.getElementById('pay-tags-container');if(!c)return;  
  c.innerHTML=methods.map(m=>`<span class="pay-tag ${m===selectedPayment?'selected':''}" onclick="selectPayment(this,'${m}')">${m}</span>`).join('');  
}  
function selectPayment(el,m){document.querySelectorAll('.pay-tag').forEach(t=>t.classList.remove('selected'));el.classList.add('selected');selectedPayment=m;}  
  
// Settings render  
function renderSettings(){  
  const s=state.settings;  
  document.getElementById('set-lab-name').value=s.labName||'';  
  document.getElementById('set-currency').value=s.currency||'ر.ي';  
  document.getElementById('set-timezone').value=s.timezone||'Asia/Aden';  
  renderTagList('suppliers-tags',s.suppliers,'removeSupplier');  
  renderTagList('extlabs-tags',s.extLabs,'removeExtLab');  
  renderTagList('payment-methods-tags',s.paymentMethods,'removePaymentMethod');  
}  
function renderTagList(cid,items,fn){  
  document.getElementById(cid).innerHTML=(items||[]).map((item,i)=>`<span class="tag-item">${item}<button onclick="${fn}(${i})">✕</button></span>`).join('');  
}  
function saveSettings(){  
  state.settings.labName=document.getElementById('set-lab-name').value||'مختبر الهيثم';  
  state.settings.currency=document.getElementById('set-currency').value;  
  state.settings.timezone=document.getElementById('set-timezone').value;  
  save('settings',state.settings);  
  document.getElementById('lab-name-display').textContent=state.settings.labName;  
  document.title=state.settings.labName+' - المنظومة المالية';  
  buildPayTags();updateClock();showToast('✅ تم حفظ الإعدادات');  
}  
function addSupplier(){const v=document.getElementById('new-supplier').value.trim();if(!v)return;state.settings.suppliers.push(v);save('settings',state.settings);document.getElementById('new-supplier').value='';renderTagList('suppliers-tags',state.settings.suppliers,'removeSupplier');renderDebtSel();showToast('✅ تمت الإضافة');}  
function removeSupplier(i){state.settings.suppliers.splice(i,1);save('settings',state.settings);renderTagList('suppliers-tags',state.settings.suppliers,'removeSupplier');renderDebtSel();}  
function addExtLab(){const v=document.getElementById('new-extlab').value.trim();if(!v)return;state.settings.extLabs.push(v);save('settings',state.settings);document.getElementById('new-extlab').value='';renderTagList('extlabs-tags',state.settings.extLabs,'removeExtLab');renderLabSel();showToast('✅ تمت الإضافة');}  
function removeExtLab(i){state.settings.extLabs.splice(i,1);save('settings',state.settings);renderTagList('extlabs-tags',state.settings.extLabs,'removeExtLab');renderLabSel();}  
function addPaymentMethod(){const v=document.getElementById('new-payment').value.trim();if(!v)return;state.settings.paymentMethods.push(v);save('settings',state.settings);document.getElementById('new-payment').value='';renderTagList('payment-methods-tags',state.settings.paymentMethods,'removePaymentMethod');buildPayTags();showToast('✅ تمت الإضافة');}  
function removePaymentMethod(i){state.settings.paymentMethods.splice(i,1);save('settings',state.settings);renderTagList('payment-methods-tags',state.settings.paymentMethods,'removePaymentMethod');buildPayTags();}  
function renderDebtSel(){const sel=document.getElementById('debt-company-sel');sel.innerHTML='<option value="">-- اختر --</option>'+(state.settings.suppliers||[]).map(s=>`<option value="${s}">${s}</option>`).join('');sel.onchange=()=>{if(sel.value)document.getElementById('debt-company').value=sel.value;};}  
function renderLabSel(){const sel=document.getElementById('lab-name-sel');sel.innerHTML='<option value="">-- اختر --</option>'+(state.settings.extLabs||[]).map(l=>`<option value="${l}">${l}</option>`).join('');sel.onchange=()=>{if(sel.value)document.getElementById('lab-name-input').value=sel.value;};}  
  
// Backup  
function exportData(){const blob=new Blob([JSON.stringify(state,null,2)],{type:'application/json'});const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=`هيثم-backup-${getLocalDate()}.json`;a.click();showToast('✅ تم تصدير البيانات');}  
function importData(e){const file=e.target.files[0];if(!file)return;const r=new FileReader();r.onload=ev=>{try{const d=JSON.parse(ev.target.result);if(confirm('سيتم استبدال جميع البيانات. تأكيد؟')){Object.keys(d).forEach(k=>{state[k]=d[k];save(k,d[k]);});initAll();showToast('✅ تم الاستيراد');}}catch{showToast('❌ خطأ في الملف');}};r.readAsText(file);}  
function clearAllData(){if(confirm('⚠️ هل أنت متأكد؟ سيتم حذف جميع البيانات!')){['rev','exp','debts','labs','employees','salaries','advances'].forEach(k=>localStorage.removeItem('haitham_'+k));['revenues','expenses','debts','labs','employees','salaryPayments','advances'].forEach(k=>state[k]=[]);initAll();showToast('🗑 تم المسح');}}  
  
// Revenue  
function addRevenue(){  
  const date=document.getElementById('rev-date').value;  
  const amount=parseFloat(document.getElementById('rev-amount').value);  
  const note=document.getElementById('rev-note').value;  
  if(!date||!amount||amount<=0){showToast('⚠️ أدخل التاريخ والمبلغ');return;}  
  state.revenues.push({id:Date.now(),date,amount,method:selectedPayment,note});  
  save('rev',state.revenues);  
  document.getElementById('rev-amount').value='';document.getElementById('rev-note').value='';  
  renderRevenue();updateDashboard();showToast('✅ تم تسجيل الإيراد');  
}  
function editRevenue(id){  
  const r=state.revenues.find(x=>x.id===id);  
  const opts=(state.settings.paymentMethods||['كاش']).map(m=>`<option ${m===r.method?'selected':''}>${m}</option>`).join('');  
  openModal('تعديل الإيراد',`  
    <div class="form-group"><label>التاريخ</label><input type="date" id="e-date" value="${r.date}"></div>  
    <div class="form-group"><label>المبلغ</label><input type="number" id="e-amount" value="${r.amount}" inputmode="decimal"></div>  
    <div class="form-group"><label>طريقة الدفع</label><select id="e-method">${opts}</select></div>  
    <div class="form-group"><label>ملاحظات</label><input type="text" id="e-note" value="${r.note||''}"></div>`,  
  ()=>{r.date=document.getElementById('e-date').value;r.amount=parseFloat(document.getElementById('e-amount').value);r.method=document.getElementById('e-method').value;r.note=document.getElementById('e-note').value;save('rev',state.revenues);renderRevenue();updateDashboard();showToast('✅ تم التعديل');});  
}  
function renderRevenue(){  
  const filter=document.getElementById('rev-filter-date').value;  
  const data=filter?state.revenues.filter(r=>r.date===filter):state.revenues;  
  const tbody=document.getElementById('revenue-table');  
  tbody.innerHTML=data.length?[...data].reverse().map(r=>`<tr><td>${r.date}</td><td style="color:var(--green);font-weight:700">${fmt(r.amount)}</td><td><span class="badge badge-teal">${r.method}</span></td><td style="color:var(--muted)">${r.note||'-'}</td><td><button class="btn btn-gold btn-sm" onclick="editRevenue(${r.id})">✏️</button></td><td><button class="btn btn-danger btn-sm" onclick="delRevenue(${r.id})">🗑</button></td></tr>`).join(''):'<tr><td colspan="6" style="text-align:center;color:var(--muted)">لا توجد بيانات</td></tr>';  
  const methods=state.settings.paymentMethods||['كاش'];  
  let total=0;  
  document.getElementById('rev-methods-summary').innerHTML=methods.map(m=>{const s=data.filter(r=>r.method===m).reduce((a,b)=>a+b.amount,0);total+=s;return`<div class="sum-item"><div class="lbl">${m}</div><div class="val teal">${fmtN(s)}</div></div>`;}).join('')+`<div class="sum-item"><div class="lbl">📊 الإجمالي</div><div class="val green">${fmt(total)}</div></div>`;  
}  
function delRevenue(id){state.revenues=state.revenues.filter(r=>r.id!==id);save('rev',state.revenues);renderRevenue();updateDashboard();showToast('🗑 تم الحذف');}  
  
// Expenses  
function addExpense(){  
  const date=document.getElementById('exp-date').value;  
  const type=document.getElementById('exp-type').value;  
  const desc=document.getElementById('exp-desc').value;  
  const amount=parseFloat(document.getElementById('exp-amount').value);  
  const recipient=document.getElementById('exp-recipient').value;  
  if(!date||!amount||amount<=0){showToast('⚠️ أدخل التاريخ والمبلغ');return;}  
  state.expenses.push({id:Date.now(),date,type,desc,amount,recipient});  
  save('exp',state.expenses);  
  document.getElementById('exp-desc').value='';document.getElementById('exp-amount').value='';document.getElementById('exp-recipient').value='';  
  renderExpenses();updateDashboard();showToast('✅ تم تسجيل المصروف');  
}  
function editExpense(id){  
  const e=state.expenses.find(x=>x.id===id);  
  const types=['راتب يومي','سلفة','مستلزمات','فواتير','صيانة','أخرى'];  
  openModal('تعديل المصروف',`  
    <div class="form-group"><label>التاريخ</label><input type="date" id="e-date" value="${e.date}"></div>  
    <div class="form-group"><label>النوع</label><select id="e-type">${types.map(t=>`<option ${t===e.type?'selected':''}>${t}</option>`).join('')}</select></div>  
    <div class="form-group"><label>البند</label><input type="text" id="e-desc" value="${e.desc||''}"></div>  
    <div class="form-group"><label>المبلغ</label><input type="number" id="e-amount" value="${e.amount}" inputmode="decimal"></div>  
    <div class="form-group"><label>المستلم</label><input type="text" id="e-recipient" value="${e.recipient||''}"></div>`,  
  ()=>{e.date=document.getElementById('e-date').value;e.type=document.getElementById('e-type').value;e.desc=document.getElementById('e-desc').value;e.amount=parseFloat(document.getElementById('e-amount').value);e.recipient=document.getElementById('e-recipient').value;save('exp',state.expenses);renderExpenses();updateDashboard();showToast('✅ تم التعديل');});  
}  
function renderExpenses(){  
  const filter=document.getElementById('exp-filter-date').value;  
  const data=filter?state.expenses.filter(e=>e.date===filter):state.expenses;  
  document.getElementById('expenses-table').innerHTML=data.length?[...data].reverse().map(e=>`<tr><td>${e.date}</td><td><span class="badge badge-gold">${e.type}</span></td><td>${e.desc||'-'}</td><td style="color:var(--muted)">${e.recipient||'-'}</td><td style="color:var(--red);font-weight:700">${fmt(e.amount)}</td><td><button class="btn btn-gold btn-sm" onclick="editExpense(${e.id})">✏️</button></td><td><button class="btn btn-danger btn-sm" onclick="delExpense(${e.id})">🗑</button></td></tr>`).join(''):'<tr><td colspan="7" style="text-align:center;color:var(--muted)">لا توجد بيانات</td></tr>';  
  const s=data.filter(e=>e.type==='راتب يومي').reduce((a,b)=>a+b.amount,0);  
  const adv=data.filter(e=>e.type==='سلفة').reduce((a,b)=>a+b.amount,0);  
  const misc=data.filter(e=>!['راتب يومي','سلفة'].includes(e.type)).reduce((a,b)=>a+b.amount,0);  
  document.getElementById('exp-sum-salary').textContent=fmt(s);document.getElementById('exp-sum-advance').textContent=fmt(adv);document.getElementById('exp-sum-misc').textContent=fmt(misc);document.getElementById('exp-sum-total').textContent=fmt(s+adv+misc);  
}  
function delExpense(id){state.expenses=state.expenses.filter(e=>e.id!==id);save('exp',state.expenses);renderExpenses();updateDashboard();showToast('🗑 تم الحذف');}  
  
// Debts  
function addDebt(){  
  const company=document.getElementById('debt-company').value||document.getElementById('debt-company-sel').value;  
  const original=parseFloat(document.getElementById('debt-original').value);  
  const date=document.getElementById('debt-date').value;  
  const note=document.getElementById('debt-note').value;  
  if(!company||!original){showToast('⚠️ أدخل اسم الشركة والمبلغ');return;}  
  state.debts.push({id:Date.now(),company,original,paid:0,date,note});  
  save('debts',state.debts);  
  document.getElementById('debt-company').value='';document.getElementById('debt-original').value='';document.getElementById('debt-note').value='';  
  renderDebts();updateDashboard();showToast('✅ تم إضافة الدين');  
}  
function payDebt(id){  
  const d=state.debts.find(x=>x.id===id);  
  openModal('تسجيل دفعة',`<div class="form-group"><label>المتبقي: ${fmt(d.original-d.paid)}</label><input type="number" id="e-amount" placeholder="المبلغ" inputmode="decimal"></div>`,  
  ()=>{const a=parseFloat(document.getElementById('e-amount').value);if(!isNaN(a)&&a>0){d.paid=Math.min(d.paid+a,d.original);save('debts',state.debts);renderDebts();updateDashboard();showToast('✅ تم الدفع');}});  
}  
function renderDebts(){  
  const tbody=document.getElementById('debts-table');  
  if(!state.debts.length){tbody.innerHTML='<tr><td colspan="8" style="text-align:center;color:var(--muted)">لا توجد ديون</td></tr>';return;}  
  tbody.innerHTML=state.debts.map(d=>{const rem=d.original-d.paid;const done=rem<=0;return`<tr><td style="font-weight:700">${d.company}</td><td style="color:var(--gold)">${fmt(d.original)}</td><td style="color:var(--green)">${fmt(d.paid)}</td><td style="color:${done?'var(--green)':'var(--red)'};font-weight:700">${fmt(rem)}</td><td>${d.date}</td><td><span class="badge ${done?'badge-green':'badge-red'}">${done?'مسدد ✅':'جاري'}</span></td><td>${done?'-':`<button class="btn btn-gold btn-sm" onclick="payDebt(${d.id})">💳</button>`}</td><td><button class="btn btn-danger btn-sm" onclick="delDebt(${d.id})">🗑</button></td></tr>`;}).join('');  
  document.getElementById('debt-total').textContent=fmt(state.debts.reduce((a,b)=>a+b.original,0));  
  document.getElementById('debt-paid-total').textContent=fmt(state.debts.reduce((a,b)=>a+b.paid,0));  
  document.getElementById('debt-remaining-total').textContent=fmt(state.debts.reduce((a,b)=>a+(b.original-b.paid),0));  
}  
function delDebt(id){state.debts=state.debts.filter(d=>d.id!==id);save('debts',state.debts);renderDebts();updateDashboard();showToast('🗑 تم الحذف');}  
  
// Labs  
function calcLabNet(){const t=parseFloat(document.getElementById('lab-total').value)||0;const d=parseFloat(document.getElementById('lab-discount').value)||0;const da=t*(d/100);document.getElementById('lab-discount-amount').value=da.toFixed(2);document.getElementById('lab-net').value=(t-da).toFixed(2);}  
function addLab(){  
  const name=document.getElementById('lab-name-input').value||document.getElementById('lab-name-sel').value;  
  const period=document.getElementById('lab-period').value;  
  const total=parseFloat(document.getElementById('lab-total').value);  
  const discount=parseFloat(document.getElementById('lab-discount').value)||0;  
  if(!name||!total){showToast('⚠️ أدخل اسم المعمل والقيمة');return;}  
  const da=total*(discount/100);  
  state.labs.push({id:Date.now(),name,period,total,discount,discAmount:da,net:total-da,collected:0});  
  save('labs',state.labs);  
  document.getElementById('lab-name-input').value='';document.getElementById('lab-total').value='';document.getElementById('lab-discount').value='';document.getElementById('lab-discount-amount').value='';document.getElementById('lab-net').value='';  
  renderLabs();updateDashboard();showToast('✅ تم إضافة المعمل');  
}  
function collectLab(id){  
  const l=state.labs.find(x=>x.id===id);  
  openModal('تسجيل تحصيل',`<div class="form-group"><label>المتبقي: ${fmt(l.net-l.collected)}</label><input type="number" id="e-amount" placeholder="المبلغ" inputmode="decimal"></div>`,  
  ()=>{const a=parseFloat(document.getElementById('e-amount').value);if(!isNaN(a)&&a>0){l.collected=Math.min(l.collected+a,l.net);save('labs',state.labs);renderLabs();updateDashboard();showToast('✅ تم التحصيل');}});  
}  
function renderLabs(){  
  const tbody=document.getElementById('labs-table');  
  if(!state.labs.length){tbody.innerHTML='<tr><td colspan="8" style="text-align:center;color:var(--muted)">لا توجد بيانات</td></tr>';return;}  
  tbody.innerHTML=state.labs.map(l=>{const done=l.collected>=l.net;return`<tr><td style="font-weight:700">${l.name}</td><td>${l.period}</td><td>${fmt(l.total)}</td><td><span class="badge badge-gold">${l.discount}%</span></td><td style="color:var(--gold)">${fmt(l.discAmount)}</td><td style="color:var(--teal);font-weight:800">${fmt(l.net)}</td><td><span class="badge ${done?'badge-green':'badge-teal'}">${done?'محصل ✅':`${fmtN(l.collected)}/${fmtN(l.net)}`}</span></td><td>${done?'':`<button class="btn btn-gold btn-sm" onclick="collectLab(${l.id})">💰</button>`}<button class="btn btn-danger btn-sm" onclick="delLab(${l.id})">🗑</button></td></tr>`;}).join('');  
  document.getElementById('lab-sum-total').textContent=fmt(state.labs.reduce((a,b)=>a+b.total,0));document.getElementById('lab-sum-disc').textContent=fmt(state.labs.reduce((a,b)=>a+b.discAmount,0));document.getElementById('lab-sum-net').textContent=fmt(state.labs.reduce((a,b)=>a+b.net,0));document.getElementById('lab-sum-collected').textContent=fmt(state.labs.reduce((a,b)=>a+b.collected,0));  
}  
function delLab(id){state.labs=state.labs.filter(l=>l.id!==id);save('labs',state.labs);renderLabs();updateDashboard();showToast('🗑 تم الحذف');}  
  
// Employees  
function addEmployee(){const name=document.getElementById('emp-name').value;const pos=document.getElementById('emp-position').value;const type=document.getElementById('emp-salary-type').value;const salary=parseFloat(document.getElementById('emp-salary').value);if(!name||!salary){showToast('⚠️ أدخل الاسم والراتب');return;}state.employees.push({id:Date.now(),name,position:pos,type,salary});save('employees',state.employees);document.getElementById('emp-name').value='';document.getElementById('emp-position').value='';document.getElementById('emp-salary').value='';renderEmployees();refreshEmpSelects();showToast('✅ تمت الإضافة');}  
function renderEmployees(){document.getElementById('employees-table').innerHTML=state.employees.length?state.employees.map(e=>`<tr><td style="font-weight:700">${e.name}</td><td>${e.position||'-'}</td><td><span class="badge badge-teal">${e.type}</span></td><td style="color:var(--gold);font-weight:700">${fmt(e.salary)}</td><td><button class="btn btn-danger btn-sm" onclick="delEmployee(${e.id})">🗑</button></td></tr>`).join(''):'<tr><td colspan="5" style="text-align:center;color:var(--muted)">لا يوجد موظفون</td></tr>';}  
function delEmployee(id){state.employees=state.employees.filter(e=>e.id!==id);save('employees',state.employees);renderEmployees();refreshEmpSelects();showToast('🗑 تم الحذف');}  
function refreshEmpSelects(){['sal-emp','adv-emp'].forEach(id=>{document.getElementById(id).innerHTML=state.employees.map(e=>`<option value="${e.id}">${e.name}</option>`).join('');});}  
function addSalaryPayment(){const empId=parseInt(document.getElementById('sal-emp').value);const month=document.getElementById('sal-month').value;const amount=parseFloat(document.getElementById('sal-amount').value);const note=document.getElementById('sal-note').value;if(!empId||!amount){showToast('⚠️ اختر موظفاً وأدخل المبلغ');return;}const emp=state.employees.find(e=>e.id===empId);state.salaryPayments.push({id:Date.now(),empId,empName:emp.name,month,amount,note,date:getLocalDate()});save('salaries',state.salaryPayments);document.getElementById('sal-amount').value='';document.getElementById('sal-note').value='';renderSalaries();showToast('✅ تم تسجيل الراتب');}  
function renderSalaries(){document.getElementById('salaries-table').innerHTML=state.salaryPayments.length?[...state.salaryPayments].reverse().map(s=>`<tr><td style="font-weight:700">${s.empName}</td><td>${s.month}</td><td style="color:var(--gold);font-weight:700">${fmt(s.amount)}</td><td>${s.note||'-'}</td><td>${s.date}</td><td><button class="btn btn-danger btn-sm" onclick="delSalary(${s.id})">🗑</button></td></tr>`).join(''):'<tr><td colspan="6" style="text-align:center;color:var(--muted)">لا توجد بيانات</td></tr>';}  
function delSalary(id){state.salaryPayments=state.salaryPayments.filter(s=>s.id!==id);save('salaries',state.salaryPayments);renderSalaries();showToast('🗑 تم الحذف');}  
function addAdvance(){const empId=parseInt(document.getElementById('adv-emp').value);const date=document.getElementById('adv-date').value;const amount=parseFloat(document.getElementById('adv-amount').value);const note=document.getElementById('adv-note').value;if(!empId||!amount){showToast('⚠️ اختر موظفاً وأدخل المبلغ');return;}const emp=state.employees.find(e=>e.id===empId);state.advances.push({id:Date.now(),empId,empName:emp.name,date,amount,note,recovered:0});save('advances',state.advances);document.getElementById('adv-amount').value='';document.getElementById('adv-note').value='';renderAdvances();showToast('✅ تم تسجيل السلفة');}  
function recoverAdvance(id){const a=state.advances.find(x=>x.id===id);openModal('تسجيل استرداد',`<div class="form-group"><label>المتبقي: ${fmt(a.amount-a.recovered)}</label><input type="number" id="e-amount" placeholder="المبلغ" inputmode="decimal"></div>`,()=>{const amt=parseFloat(document.getElementById('e-amount').value);if(!isNaN(amt)&&amt>0){a.recovered=Math.min(a.recovered+amt,a.amount);save('advances',state.advances);renderAdvances();showToast('✅ تم الاسترداد');}});}  
function renderAdvances(){document.getElementById('advances-table').innerHTML=state.advances.length?[...state.advances].reverse().map(a=>{const done=a.recovered>=a.amount;return`<tr><td style="font-weight:700">${a.empName}</td><td>${a.date}</td><td style="color:var(--gold);font-weight:700">${fmt(a.amount)}</td><td>${a.note||'-'}</td><td><span class="badge ${done?'badge-green':'badge-red'}">${done?'مسترد ✅':`متبقي ${fmtN(a.amount-a.recovered)}`}</span></td><td>${done?'-':`<button class="btn btn-gold btn-sm" onclick="recoverAdvance(${a.id})">↩</button>`}<button class="btn btn-danger btn-sm" onclick="delAdvance(${a.id})">🗑</button></td></tr>`;}).join(''):'<tr><td colspan="6" style="text-align:center;color:var(--muted)">لا توجد سلف</td></tr>';const tot=state.advances.reduce((a,b)=>a+b.amount,0);const rec=state.advances.reduce((a,b)=>a+b.recovered,0);document.getElementById('adv-total').textContent=fmt(tot);document.getElementById('adv-recovered').textContent=fmt(rec);document.getElementById('adv-pending').textContent=fmt(tot-rec);}  
function delAdvance(id){state.advances=state.advances.filter(a=>a.id!==id);save('advances',state.advances);renderAdvances();showToast('🗑 تم الحذف');}  
  
// Dashboard  
function updateDashboard(){  
  const today=getLocalDate(),month=getLocalMonth();  
  const tr=state.revenues.filter(r=>r.date===today).reduce((a,b)=>a+b.amount,0);  
  const te=state.expenses.filter(e=>e.date===today).reduce((a,b)=>a+b.amount,0);  
  const mr=state.revenues.filter(r=>r.date.startsWith(month)).reduce((a,b)=>a+b.amount,0);  
  document.getElementById('dash-today-rev').textContent=fmt(tr);document.getElementById('dash-today-exp').textContent=fmt(te);document.getElementById('dash-today-net').textContent=fmt(tr-te);document.getElementById('dash-month-rev').textContent=fmt(mr);  
  document.getElementById('dash-debts').textContent=fmt(state.debts.reduce((a,b)=>a+(b.original-b.paid),0));  
  document.getElementById('dash-labs').textContent=fmt(state.labs.reduce((a,b)=>a+(b.net-b.collected),0));  
  const r5=[...state.revenues].reverse().slice(0,5);  
  document.getElementById('dash-rev-table').innerHTML=r5.length?r5.map(r=>`<tr><td>${r.date}</td><td style="color:var(--green)">${fmt(r.amount)}</td><td><span class="badge badge-teal">${r.method}</span></td></tr>`).join(''):'<tr><td colspan="3" style="text-align:center;color:var(--muted)">لا توجد بيانات</td></tr>';  
  const e5=[...state.expenses].reverse().slice(0,5);  
  document.getElementById('dash-exp-table').innerHTML=e5.length?e5.map(e=>`<tr><td>${e.date}</td><td>${e.desc||e.type}</td><td style="color:var(--red)">${fmt(e.amount)}</td></tr>`).join(''):'<tr><td colspan="3" style="text-align:center;color:var(--muted)">لا توجد بيانات</td></tr>';  
}  
  
// Report  
function generateReport(){  
  const month=document.getElementById('report-month').value;if(!month)return;  
  const mr=state.revenues.filter(r=>r.date.startsWith(month));  
  const me=state.expenses.filter(e=>e.date.startsWith(month));  
  const ms=state.salaryPayments.filter(s=>s.month===month);  
  const tr=mr.reduce((a,b)=>a+b.amount,0),te=me.reduce((a,b)=>a+b.amount,0),ts=ms.reduce((a,b)=>a+b.amount,0);  
  const net=tr-te-ts;  
  document.getElementById('rep-revenue').textContent=fmt(tr);document.getElementById('rep-expenses').textContent=fmt(te);document.getElementById('rep-salaries').textContent=fmt(ts);document.getElementById('rep-net').textContent=fmt(net);document.getElementById('rep-net').style.color=net>=0?'var(--green)':'var(--red)';  
  document.getElementById('rep-methods-summary').innerHTML=(state.settings.paymentMethods||['كاش']).map(m=>`<div class="sum-item"><div class="lbl">${m}</div><div class="val">${fmt(mr.filter(r=>r.method===m).reduce((a,b)=>a+b.amount,0))}</div></div>`).join('');  
  const pct=tr>0?Math.min((net/tr)*100,100):0;  
  document.getElementById('rep-profit-label').textContent=`نسبة الربح: ${pct.toFixed(1)}%`;document.getElementById('rep-profit-bar').style.width=Math.max(0,pct)+'%';document.getElementById('rep-profit-bar').style.background=net>=0?'linear-gradient(90deg,var(--teal),var(--green))':'linear-gradient(90deg,var(--red),#ff6b6b)';  
  const yr=parseInt(month.split('-')[0]),mn=parseInt(month.split('-')[1]),days=new Date(yr,mn,0).getDate();  
  let rows='';  
  for(let d=1;d<=days;d++){const ds=`${month}-${String(d).padStart(2,'0')}`;const dr=mr.filter(r=>r.date===ds).reduce((a,b)=>a+b.amount,0);const de=me.filter(e=>e.date===ds).reduce((a,b)=>a+b.amount,0);const dsl=state.salaryPayments.filter(s=>s.date===ds).reduce((a,b)=>a+b.amount,0);if(dr===0&&de===0&&dsl===0)continue;const dn=dr-de-dsl;rows+=`<tr><td>${d}/${mn}</td><td style="color:var(--green)">${fmt(dr)}</td><td style="color:var(--red)">${fmt(de)}</td><td style="color:var(--gold)">${fmt(dsl)}</td><td style="color:${dn>=0?'var(--green)':'var(--red)'};font-weight:700">${fmt(dn)}</td></tr>`;}  
  document.getElementById('rep-daily-table').innerHTML=rows||'<tr><td colspan="5" style="text-align:center;color:var(--muted)">لا توجد بيانات</td></tr>';  
}  
  
// Init  
function initAll(){  
  const today=getLocalDate(),month=getLocalMonth();  
  document.getElementById('rev-date').value=today;document.getElementById('exp-date').value=today;document.getElementById('debt-date').value=today;document.getElementById('adv-date').value=today;document.getElementById('sal-month').value=month;document.getElementById('lab-period').value=month;document.getElementById('report-month').value=month;  
  document.getElementById('lab-name-display').textContent=state.settings.labName||'مختبر الهيثم للتحاليل الطبية';  
  document.title=(state.settings.labName||'مختبر الهيثم')+' - المنظومة المالية';  
  buildPayTags();renderRevenue();renderExpenses();renderDebts();renderLabs();renderEmployees();renderSalaries();renderAdvances();refreshEmpSelects();renderDebtSel();renderLabSel();updateDashboard();generateReport();  
}  
initAll();  
</script>  
  
</body>  
</html>  
