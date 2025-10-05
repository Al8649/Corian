<!doctype html>

<html lang="ar">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>كوريان كاسيل - سجل المصروفات و الربح</title>
  <style>
    :root{--sand:#f3e6b2;--accent:#b27a4b}
    html,body{height:100%;margin:0;font-family:Arial,Helvetica,sans-serif;direction:rtl}
    body{background:var(--sand);display:flex;align-items:flex-start;justify-content:center;padding:30px}
    .card{width:100%;max-width:980px;background:rgba(255,255,255,0.92);border-radius:12px;box-shadow:0 6px 20px rgba(0,0,0,0.08);padding:22px}
    header{display:flex;align-items:center;justify-content:space-between;gap:12px}
    header h1{margin:0;font-size:22px;color:#2b2b2b}
    .brand{font-weight:800;color:var(--accent)}
    .controls{display:flex;gap:10px;align-items:center}
    label{display:block;font-size:13px;margin-bottom:6px;color:#333}
    input[type="text"],input[type="number"],select{width:100%;padding:8px;border-radius:6px;border:1px solid #cbb79f;background:#fff}
    .row{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin-bottom:12px}
    .full{grid-column:1/-1}
    .table{width:100%;border-collapse:collapse;margin-top:12px}
    .table th,.table td{padding:10px;border:1px solid #e6d9b8;text-align:right}
    .table th{background:#f7f1df}
    .actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
    button{padding:8px 12px;border:none;border-radius:8px;cursor:pointer}
    .btn-primary{background:var(--accent);color:#fff}
    .btn-ghost{background:transparent;border:1px solid var(--accent);color:var(--accent)}
    .small{font-size:13px;padding:6px 8px}
    .summary{display:flex;gap:12px;flex-wrap:wrap;margin-top:16px}
    .summary .card-s{background:#fff;padding:12px;border-radius:10px;box-shadow:0 2px 6px rgba(0,0,0,0.05);min-width:140px}
    .view{display:none}
    .view.active{display:block}
    footer{margin-top:18px;text-align:center;font-size:13px;color:#5a4a31}
    @media (max-width:700px){.row{grid-template-columns:1fr}}
  </style>
</head>
<body>
  <div class="card">
    <header>
      <h1 class="brand">كوريان كاسيل</h1>
      <div class="controls">
        <button id="toEntry" class="btn-primary">سجل مصروف / مبيعات</button>
        <button id="toProfit" class="btn-ghost">اذهب لحساب الربح</button>
      </div>
    </header><!-- View: Entry -->
<section id="entryView" class="view active">
  <h2>إضافة مصروف أو إيراد</h2>

  <div class="row">
    <div>
      <label>نوع الإدخال</label>
      <select id="entryType">
        <option value="expense">مصروف</option>
        <option value="revenue">إيراد (بيع بالمتر)</option>
      </select>
    </div>
    <div>
      <label>نوع العميل</label>
      <select id="clientType">
        <option value="factory">عميل مصنع</option>
        <option value="showroom">عميل معرض</option>
      </select>
    </div>
  </div>

  <div class="row">
    <div>
      <label>اسم العميل / جهة الدفع</label>
      <input id="clientName" type="text" placeholder="مثال: محمد علي / شركة العبور">
    </div>
    <div>
      <label>مين اللي دفع / استلم</label>
      <input id="paidBy" type="text" placeholder="اسم الموظف أو الحساب">
    </div>
  </div>

  <div class="row">
    <div>
      <label id="amountLabel">المبلغ (جنيه)</label>
      <input id="amount" type="number" min="0" step="0.01" value="0">
    </div>
    <div>
      <label id="metersLabel">المتر (للمبيعات)</label>
      <input id="meters" type="number" min="0" step="0.01" value="0">
    </div>
  </div>

  <div class="row full">
    <div style="width:100%">
      <label>ملاحظة (اختياري)</label>
      <input id="note" type="text" placeholder="مثال: خامات، نقل، خصم للزبون">
    </div>
  </div>

  <div class="actions">
    <button id="addEntry" class="btn-primary">أضف السجل</button>
    <button id="clearForm" class="btn-ghost small">إفراغ الحقول</button>
  </div>

  <table class="table" id="entriesTable">
    <thead>
      <tr>
        <th>نوع</th>
        <th>العميل / جهة الدفع</th>
        <th>نوع العميل</th>
        <th>من دفع</th>
        <th>المبلغ (جنيه)</th>
        <th>المتر</th>
        <th>ملاحظة</th>
        <th>حذف</th>
      </tr>
    </thead>
    <tbody></tbody>
  </table>

  <div class="summary">
    <div class="card-s">
      <div>إجمالي المصروفات</div>
      <div id="totalExpenses">0.00 ج</div>
    </div>
    <div class="card-s">
      <div>إجمالي الإيرادات</div>
      <div id="totalRevenue">0.00 ج</div>
    </div>
    <div class="card-s">
      <div>إجمالي الأمتار المباعة</div>
      <div id="totalMeters">0.00 م</div>
    </div>
  </div>

</section>

<!-- View: Profit -->
<section id="profitView" class="view">
  <h2>حساب الربح</h2>
  <p>الربح = إجمالي الإيرادات - إجمالي المصروفات</p>

  <div class="row">
    <div>
      <label>سعر المتر (جنيه) — يُستخدم لتحويل الأمتار لإيراد إن لم يُدخل مباشرةً</label>
      <input id="pricePerMeter" type="number" min="0" step="0.01" value="0">
    </div>
    <div>
      <label>عرض البيانات حسب</label>
      <select id="groupBy">
        <option value="all">الكل</option>
        <option value="factory">عملاء مصنع</option>
        <option value="showroom">عملاء معرض</option>
        <option value="client">حسب اسم العميل</option>
      </select>
    </div>
  </div>

  <div style="margin-top:12px">
    <button id="computeProfit" class="btn-primary">احسب الربح</button>
    <button id="exportCSV" class="btn-ghost">تصدير CSV</button>
  </div>

  <div style="margin-top:16px">
    <div class="summary">
      <div class="card-s">
        <div>إجمالي الإيرادات (تحويل + مباشر)</div>
        <div id="calcRevenue">0.00 ج</div>
      </div>
      <div class="card-s">
        <div>إجمالي المصروفات</div>
        <div id="calcExpenses">0.00 ج</div>
      </div>
      <div class="card-s">
        <div>الربح</div>
        <div id="calcProfit">0.00 ج</div>
      </div>
    </div>
  </div>

  <div style="margin-top:16px">
    <table class="table" id="profitTable">
      <thead>
        <tr>
          <th>نوع</th>
          <th>العميل</th>
          <th>نوع العميل</th>
          <th>المبلغ (ج)</th>
          <th>المتر</th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>
  </div>

</section>

<footer>نسخة محلية — البيانات تحفظ مؤقتاً في متصفحك (localStorage)</footer>

  </div>  <script>
    // عنصر DOM
    const entryView = document.getElementById('entryView');
    const profitView = document.getElementById('profitView');
    const toEntry = document.getElementById('toEntry');
    const toProfit = document.getElementById('toProfit');

    function show(view){
      document.querySelectorAll('.view').forEach(v=>v.classList.remove('active'));
      view.classList.add('active');
    }
    toEntry.addEventListener('click',()=>show(entryView));
    toProfit.addEventListener('click',()=>show(profitView));

    // Form controls
    const entryType = document.getElementById('entryType');
    const clientType = document.getElementById('clientType');
    const clientName = document.getElementById('clientName');
    const paidBy = document.getElementById('paidBy');
    const amount = document.getElementById('amount');
    const meters = document.getElementById('meters');
    const note = document.getElementById('note');
    const addEntry = document.getElementById('addEntry');
    const clearForm = document.getElementById('clearForm');

    const entriesTableBody = document.querySelector('#entriesTable tbody');
    const totalExpensesEl = document.getElementById('totalExpenses');
    const totalRevenueEl = document.getElementById('totalRevenue');
    const totalMetersEl = document.getElementById('totalMeters');

    // Profit view elements
    const pricePerMeter = document.getElementById('pricePerMeter');
    const groupBy = document.getElementById('groupBy');
    const computeProfit = document.getElementById('computeProfit');
    const exportCSV = document.getElementById('exportCSV');
    const calcRevenueEl = document.getElementById('calcRevenue');
    const calcExpensesEl = document.getElementById('calcExpenses');
    const calcProfitEl = document.getElementById('calcProfit');
    const profitTableBody = document.querySelector('#profitTable tbody');

    // Storage key
    const STORAGE_KEY = 'corian_castle_entries_v1';

    // Load entries from storage
    let entries = JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');

    function save() { localStorage.setItem(STORAGE_KEY, JSON.stringify(entries)); }

    function renderEntries(){
      entriesTableBody.innerHTML = '';
      let totalExpenses=0, totalRevenue=0, totalMeters=0;
      entries.forEach((e, idx)=>{
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td>${e.type==='expense'? 'مصروف' : 'إيراد'}</td>
          <td>${e.client}</td>
          <td>${e.clientType==='factory'?'مصنع':'معرض'}</td>
          <td>${e.paidBy}</td>
          <td>${Number(e.amount).toFixed(2)}</td>
          <td>${Number(e.meters||0).toFixed(2)}</td>
          <td>${e.note||''}</td>
          <td><button class="small" data-idx="${idx}">حذف</button></td>
        `;
        entriesTableBody.appendChild(tr);
        if(e.type==='expense') totalExpenses += Number(e.amount||0);
        else totalRevenue += Number(e.amount||0);
        totalMeters += Number(e.meters||0);
      });
      totalExpensesEl.textContent = totalExpenses.toFixed(2) + ' ج';
      totalRevenueEl.textContent = totalRevenue.toFixed(2) + ' ج';
      totalMetersEl.textContent = totalMeters.toFixed(2) + ' م';

      // add delete listeners
      entriesTableBody.querySelectorAll('button').forEach(btn=>{
        btn.addEventListener('click', ()=>{
          const i = Number(btn.getAttribute('data-idx'));
          entries.splice(i,1);
          save(); renderEntries();
        });
      });
    }

    addEntry.addEventListener('click', ()=>{
      const e = {
        type: entryType.value,
        clientType: clientType.value,
        client: clientName.value || (clientType.value==='factory'? 'عميل مصنع':'عميل معرض'),
        paidBy: paidBy.value || '-',
        amount: Number(amount.value) || 0,
        meters: Number(meters.value) || 0,
        note: note.value || ''
      };
      // If type is revenue but amount is zero and meters >0 and pricePerMeter exists, optionally compute later during profit calc.
      entries.push(e); save(); renderEntries();
      // clear some fields
      amount.value = '0'; meters.value = '0'; note.value='';
    });

    clearForm.addEventListener('click', ()=>{
      clientName.value='';paidBy.value='';amount.value='0';meters.value='0';note.value='';
    });

    // Profit calculations and filtering
    function computeAndRender(){
      const ppm = Number(pricePerMeter.value) || 0;
      let filtered = entries.slice();
      const g = groupBy.value;
      if(g==='factory') filtered = filtered.filter(e=>e.clientType==='factory');
      if(g==='showroom') filtered = filtered.filter(e=>e.clientType==='showroom');

      let revenues = 0, expenses = 0;
      profitTableBody.innerHTML = '';

      filtered.forEach(e=>{
        // revenue may be zero but meters available -> convert using ppm
        let revAmount = 0;
        if(e.type==='revenue'){
          revAmount = Number(e.amount) || (ppm>0? Number(e.meters||0)*ppm : 0);
          revenues += revAmount;
        } else expenses += Number(e.amount||0);

        const tr = document.createElement('tr');
        tr.innerHTML = `<td>${e.type==='expense'?'مصروف':'إيراد'}</td><td>${e.client}</td><td>${e.clientType==='factory'?'مصنع':'معرض'}</td><td>${(e.type==='expense'? Number(e.amount||0) : revAmount).toFixed(2)}</td><td>${Number(e.meters||0).toFixed(2)}</td>`;
        profitTableBody.appendChild(tr);
      });

      calcRevenueEl.textContent = revenues.toFixed(2) + ' ج';
      calcExpensesEl.textContent = expenses.toFixed(2) + ' ج';
      calcProfitEl.textContent = (revenues - expenses).toFixed(2) + ' ج';
    }

    computeProfit.addEventListener('click', ()=>{
      show(profitView);
      computeAndRender();
    });

    exportCSV.addEventListener('click', ()=>{
      // build CSV from entries
      const rows = [['نوع','العميل','نوع العميل','من دفع','المبلغ','المتر','ملاحظة']];
      entries.forEach(e=>rows.push([e.type,e.client,e.clientType,e.paidBy,e.amount,e.meters,e.note]));
      const csv = rows.map(r=>r.map(c=>`"${String(c).replace(/"/g,'""')}"`).join(',')).join('\n');
      const blob = new Blob([csv], {type:'text/csv;charset=utf-8;'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href = url; a.download = 'corian_castle_entries.csv'; a.click(); URL.revokeObjectURL(url);
    });

    // initial render
    renderEntries();
  </script></body>
</html>
