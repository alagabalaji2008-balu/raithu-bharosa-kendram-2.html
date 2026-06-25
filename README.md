# raithu-bharosa-kendram-2.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Raithu Bharosa Kendram — Crop Advisory &amp; Stock Register</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600;9..144,700&family=Hind:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --soil:#2B2417;
    --paper:#F7F2E7;
    --paper-2:#EFE7D6;
    --leaf:#5B7B3F;
    --leaf-dark:#43602D;
    --turmeric:#C7791F;
    --terracotta:#8B3A2B;
    --card:#FFFEFA;
    --line:#D9CDB0;
    --ink-soft:#5A5142;
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--paper);
    background-image:
      repeating-linear-gradient(180deg, transparent, transparent 38px, rgba(91,74,38,0.05) 39px),
      radial-gradient(ellipse at top left, rgba(199,121,31,0.06), transparent 50%);
    color:var(--soil);
    font-family:'Hind', sans-serif;
    -webkit-font-smoothing:antialiased;
  }
  @media (prefers-reduced-motion: reduce){
    *{animation-duration:0.001ms !important; transition-duration:0.001ms !important;}
  }
  h1,h2,h3,.display{
    font-family:'Fraunces', serif;
    font-weight:600;
    letter-spacing:-0.01em;
    margin:0;
  }
  .mono{font-family:'JetBrains Mono', monospace;}

  a{color:inherit;}
  button{font-family:inherit;cursor:pointer;}
  :focus-visible{outline:3px solid var(--turmeric); outline-offset:2px; border-radius:4px;}

  /* ===== Header / masthead ===== */
  .masthead{
    border-bottom:3px double var(--soil);
    padding:22px 24px 16px;
    background:var(--paper);
    position:sticky; top:0; z-index:30;
  }
  .masthead-inner{
    max-width:1080px; margin:0 auto;
    display:flex; align-items:flex-end; justify-content:space-between; gap:16px;
    flex-wrap:wrap;
  }
  .brand{display:flex; align-items:center; gap:14px;}
  .brand-mark{
    width:46px;height:46px;border-radius:50%;
    background:var(--leaf);
    display:flex;align-items:center;justify-content:center;
    color:var(--paper); font-family:'Fraunces',serif; font-weight:700; font-size:20px;
    flex-shrink:0;
    border:2px solid var(--soil);
  }
  .brand-text .eyebrow{
    font-size:11px; letter-spacing:0.12em; text-transform:uppercase;
    color:var(--terracotta); font-weight:600; margin-bottom:2px;
  }
  .brand-text h1{font-size:22px; line-height:1.15;}
  .brand-text .sub{font-size:13px; color:var(--ink-soft); margin-top:2px;}
  .reg-date{font-size:12px; color:var(--ink-soft); text-align:right;}
  .reg-date .mono{display:block; font-size:13px; color:var(--soil); margin-top:2px;}

  nav.tabs{
    max-width:1080px; margin:14px auto 0;
    display:flex; gap:2px; flex-wrap:wrap;
  }
  nav.tabs button{
    background:var(--paper-2);
    border:1px solid var(--line);
    border-bottom:none;
    padding:10px 18px;
    font-size:14px; font-weight:600;
    color:var(--ink-soft);
    border-radius:6px 6px 0 0;
    position:relative;
    top:1px;
  }
  nav.tabs button.active{
    background:var(--card);
    color:var(--soil);
    border-color:var(--soil);
    border-bottom:3px solid var(--leaf);
  }
  nav.tabs button .tab-num{
    font-family:'JetBrains Mono',monospace;
    font-size:11px;
    color:var(--turmeric);
    margin-right:6px;
  }

  main{max-width:1080px; margin:0 auto; padding:28px 24px 80px;}
  section.panel{display:none;}
  section.panel.active{display:block; animation:fadein 0.35s ease;}
  @keyframes fadein{from{opacity:0; transform:translateY(6px);} to{opacity:1; transform:none;}}

  .ledger-card{
    background:var(--card);
    border:1px solid var(--line);
    border-radius:4px;
    box-shadow:0 1px 0 var(--line), 0 12px 24px -16px rgba(43,36,23,0.25);
  }

  /* ===== Advisory tab ===== */
  .advisory-grid{display:grid; grid-template-columns:1fr; gap:24px;}
  @media(min-width:760px){.advisory-grid{grid-template-columns: 1.1fr 1fr;}}

  .form-card{padding:26px; }
  .form-card h2{font-size:20px; margin-bottom:4px;}
  .form-card .hint{font-size:13px; color:var(--ink-soft); margin-bottom:20px;}
  .field{margin-bottom:16px;}
  .field label{
    display:block; font-size:13px; font-weight:600; margin-bottom:6px; color:var(--soil);
  }
  .field select, .field input{
    width:100%; padding:11px 12px; font-size:14.5px;
    border:1.5px solid var(--line); border-radius:5px;
    background:var(--paper); color:var(--soil); font-family:inherit;
  }
  .field select:focus, .field input:focus{border-color:var(--leaf);}
  .field-row{display:grid; grid-template-columns:1fr 1fr; gap:12px;}

  .submit-btn{
    width:100%; padding:13px;
    background:var(--leaf); color:var(--paper);
    border:none; border-radius:5px;
    font-size:15px; font-weight:700; letter-spacing:0.01em;
    margin-top:6px;
    transition:background 0.15s;
  }
  .submit-btn:hover{background:var(--leaf-dark);}

  .advisory-result{padding:0; overflow:hidden;}
  .advisory-result .stamp-zone{
    padding:26px; min-height:380px;
    display:flex; flex-direction:column;
  }
  .empty-state{
    flex:1; display:flex; flex-direction:column; align-items:center; justify-content:center;
    text-align:center; color:var(--ink-soft); gap:10px; padding:20px;
  }
  .empty-state .glyph{font-size:34px; opacity:0.5;}
  .empty-state p{font-size:13.5px; max-width:240px; margin:0;}

  .result-head{display:flex; align-items:center; justify-content:space-between; margin-bottom:14px;}
  .result-head h3{font-size:17px;}
  .seal{
    width:64px; height:64px; flex-shrink:0;
    border:2.5px solid var(--terracotta);
    border-radius:50%;
    display:flex; align-items:center; justify-content:center;
    transform:rotate(-8deg);
    color:var(--terracotta);
    font-family:'Fraunces',serif; font-weight:700; font-size:10px; text-align:center;
    line-height:1.15; letter-spacing:0.02em;
    text-transform:uppercase;
    animation:stamp 0.4s ease;
  }
  @keyframes stamp{from{transform:rotate(-8deg) scale(2); opacity:0;} to{transform:rotate(-8deg) scale(1); opacity:1;}}

  .tip-list{list-style:none; margin:0; padding:0; display:flex; flex-direction:column; gap:10px;}
  .tip-list li{
    display:flex; gap:10px; font-size:14px; line-height:1.5; padding-bottom:10px;
    border-bottom:1px dashed var(--line);
  }
  .tip-list li:last-child{border-bottom:none; padding-bottom:0;}
  .tip-list .bullet{color:var(--leaf); font-weight:700; flex-shrink:0;}
  .summary-line{
    font-size:12.5px; color:var(--ink-soft); margin-top:16px; padding-top:14px;
    border-top:1px solid var(--line);
  }
  .summary-line .mono{color:var(--terracotta);}

  /* ===== Stock tab ===== */
  .stock-toolbar{
    display:flex; justify-content:space-between; align-items:center; gap:12px; margin-bottom:18px; flex-wrap:wrap;
  }
  .stock-toolbar h2{font-size:20px;}
  .add-btn{
    background:var(--turmeric); color:var(--paper); border:none; border-radius:5px;
    padding:10px 16px; font-size:13.5px; font-weight:700;
  }
  .add-btn:hover{background:#A8650F;}
  .add-btn.alt{background:var(--terracotta);}
  .add-btn.alt:hover{background:#702A1E;}

  table.ledger{width:100%; border-collapse:collapse; font-size:13.5px;}
  table.ledger th{
    text-align:left; font-size:11px; text-transform:uppercase; letter-spacing:0.06em;
    color:var(--ink-soft); font-weight:700; padding:8px 10px; border-bottom:2px solid var(--soil);
  }
  table.ledger td{padding:11px 10px; border-bottom:1px solid var(--line); vertical-align:middle;}
  table.ledger tr:last-child td{border-bottom:none;}
  table.ledger td.num{font-family:'JetBrains Mono',monospace; font-size:13px;}
  .row-low td.num.qty{color:var(--terracotta); font-weight:700;}
  .tag{
    display:inline-block; font-size:11px; padding:2px 8px; border-radius:20px;
    background:var(--paper-2); color:var(--ink-soft); font-weight:600;
  }
  .del-btn{
    background:none; border:none; color:var(--ink-soft); font-size:16px; padding:2px 6px;
    border-radius:4px; line-height:1;
  }
  .del-btn:hover{color:var(--terracotta); background:var(--paper-2);}
  .table-wrap{overflow-x:auto;}
  .empty-row td{text-align:center; padding:40px 10px; color:var(--ink-soft); font-style:italic;}

  .panel-pad{padding:24px;}
  .section-divider{
    display:flex; align-items:center; gap:12px; margin:30px 0 16px;
  }
  .section-divider .line{flex:1; height:1px; background:var(--line);}
  .section-divider span{font-size:12px; text-transform:uppercase; letter-spacing:0.08em; color:var(--ink-soft); font-weight:700;}

  /* modal */
  .modal-overlay{
    position:fixed; inset:0; background:rgba(43,36,23,0.45);
    display:none; align-items:center; justify-content:center; z-index:100; padding:20px;
  }
  .modal-overlay.open{display:flex;}
  .modal{
    background:var(--card); border-radius:6px; max-width:420px; width:100%;
    padding:24px; border:1px solid var(--line);
  }
  .modal h3{font-size:17px; margin-bottom:16px;}
  .modal .field-row2{display:grid; grid-template-columns:1fr 1fr; gap:10px;}
  .modal-actions{display:flex; gap:10px; margin-top:18px;}
  .modal-actions button{flex:1; padding:11px; border-radius:5px; font-size:14px; font-weight:700; border:none;}
  .modal-actions .cancel{background:var(--paper-2); color:var(--soil);}
  .modal-actions .save{background:var(--leaf); color:var(--paper);}

  footer{
    text-align:center; padding:24px; font-size:12px; color:var(--ink-soft);
    border-top:1px solid var(--line);
  }
</style>
</head>
<body>

<header class="masthead">
  <div class="masthead-inner">
    <div class="brand">
      <div class="brand-mark">ఆ</div>
      <div class="brand-text">
        <div class="eyebrow">Andhra Pradesh · Village Service Window</div>
        <h1>Raithu Bharosa Kendram</h1>
        <div class="sub">AI Crop Advisory &amp; Stock Register</div>
      </div>
    </div>
    <div class="reg-date">
      Register opened
      <span class="mono" id="todayDate">—</span>
    </div>
  </div>
  <nav class="tabs">
    <button class="tab-btn active" data-tab="advisory"><span class="tab-num">01</span>Crop Advisory</button>
    <button class="tab-btn" data-tab="inventory"><span class="tab-num">02</span>Inventory</button>
    <button class="tab-btn" data-tab="harvest"><span class="tab-num">03</span>Harvest Log</button>
  </nav>
</header>

<main>

  <!-- ===================== ADVISORY ===================== -->
  <section class="panel active" id="panel-advisory">
    <div class="advisory-grid">
      <div class="ledger-card form-card">
        <h2>Get crop advice</h2>
        <p class="hint">Tell us your crop, soil and season. We'll give you practical, field-ready tips.</p>

        <div class="field">
          <label for="cropSelect">Crop</label>
          <select id="cropSelect">
            <option value="">Select crop</option>
            <option>Paddy (Rice)</option>
            <option>Cotton</option>
            <option>Chilli</option>
            <option>Groundnut</option>
            <option>Maize</option>
            <option>Sugarcane</option>
            <option>Tomato</option>
            <option>Turmeric</option>
            <option>Red Gram (Kandi)</option>
            <option>Bengal Gram (Sanaga)</option>
          </select>
        </div>

        <div class="field-row">
          <div class="field">
            <label for="soilSelect">Soil type</label>
            <select id="soilSelect">
              <option value="">Select soil</option>
              <option>Black cotton soil</option>
              <option>Red soil</option>
              <option>Alluvial soil</option>
              <option>Sandy loam</option>
              <option>Clay loam</option>
            </select>
          </div>
          <div class="field">
            <label for="seasonSelect">Season</label>
            <select id="seasonSelect">
              <option value="">Select season</option>
              <option>Kharif (Jun–Oct)</option>
              <option>Rabi (Nov–Mar)</option>
              <option>Summer (Mar–Jun)</option>
            </select>
          </div>
        </div>

        <div class="field">
          <label for="landSize">Land size (acres) — optional</label>
          <input type="number" id="landSize" min="0" step="0.1" placeholder="e.g. 2.5">
        </div>

        <button class="submit-btn" id="getAdviceBtn">Get advisory →</button>
      </div>

      <div class="ledger-card advisory-result">
        <div class="stamp-zone" id="adviceZone">
          <div class="empty-state">
            <div class="glyph">🌾</div>
            <h3 style="font-size:15px; font-family:'Fraunces',serif;">No advisory yet</h3>
            <p>Fill the form and tap "Get advisory" — your crop sheet will be stamped here.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===================== INVENTORY ===================== -->
  <section class="panel" id="panel-inventory">
    <div class="ledger-card panel-pad">
      <div class="stock-toolbar">
        <h2>Inventory register</h2>
        <button class="add-btn" id="openInvModal">+ Add stock item</button>
      </div>
      <div class="table-wrap">
        <table class="ledger">
          <thead>
            <tr>
              <th>Item</th><th>Category</th><th>Quantity</th><th>Unit</th><th>Reorder at</th><th>Updated</th><th></th>
            </tr>
          </thead>
          <tbody id="invTableBody"></tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- ===================== HARVEST ===================== -->
  <section class="panel" id="panel-harvest">
    <div class="ledger-card panel-pad">
      <div class="stock-toolbar">
        <h2>Harvest log</h2>
        <button class="add-btn alt" id="openHarvModal">+ Add harvest entry</button>
      </div>
      <div class="table-wrap">
        <table class="ledger">
          <thead>
            <tr>
              <th>Crop</th><th>Field / plot</th><th>Yield</th><th>Unit</th><th>Harvest date</th><th></th>
            </tr>
          </thead>
          <tbody id="harvTableBody"></tbody>
        </table>
      </div>
    </div>
  </section>

</main>

<footer>Raithu Bharosa Kendram · Records are stored on this device only.</footer>

<!-- ===================== MODALS ===================== -->
<div class="modal-overlay" id="invModalOverlay">
  <div class="modal">
    <h3>Add inventory item</h3>
    <div class="field">
      <label>Item name</label>
      <input type="text" id="invName" placeholder="e.g. Urea (Neem coated)">
    </div>
    <div class="field">
      <label>Category</label>
      <select id="invCategory">
        <option>Seeds</option>
        <option>Fertilizer</option>
        <option>Pesticide</option>
        <option>Equipment</option>
        <option>Other</option>
      </select>
    </div>
    <div class="field-row2">
      <div class="field">
        <label>Quantity</label>
        <input type="number" id="invQty" min="0" step="0.1" placeholder="0">
      </div>
      <div class="field">
        <label>Unit</label>
        <select id="invUnit">
          <option>kg</option>
          <option>bags</option>
          <option>litres</option>
          <option>packets</option>
          <option>units</option>
        </select>
      </div>
    </div>
    <div class="field">
      <label>Reorder when below</label>
      <input type="number" id="invReorder" min="0" step="0.1" placeholder="e.g. 10">
    </div>
    <div class="modal-actions">
      <button class="cancel" data-close="invModalOverlay">Cancel</button>
      <button class="save" id="saveInvBtn">Save entry</button>
    </div>
  </div>
</div>

<div class="modal-overlay" id="harvModalOverlay">
  <div class="modal">
    <h3>Add harvest entry</h3>
    <div class="field">
      <label>Crop</label>
      <input type="text" id="harvCrop" placeholder="e.g. Paddy (Rice)">
    </div>
    <div class="field">
      <label>Field / plot name</label>
      <input type="text" id="harvField" placeholder="e.g. North field — 2 acres">
    </div>
    <div class="field-row2">
      <div class="field">
        <label>Yield</label>
        <input type="number" id="harvYield" min="0" step="0.1" placeholder="0">
      </div>
      <div class="field">
        <label>Unit</label>
        <select id="harvUnit">
          <option>quintals</option>
          <option>kg</option>
          <option>tonnes</option>
          <option>bags</option>
        </select>
      </div>
    </div>
    <div class="field">
      <label>Harvest date</label>
      <input type="date" id="harvDate">
    </div>
    <div class="modal-actions">
      <button class="cancel" data-close="harvModalOverlay">Cancel</button>
      <button class="save" id="saveHarvBtn">Save entry</button>
    </div>
  </div>
</div>

<script>
// ---------- Date in masthead ----------
document.getElementById('todayDate').textContent = new Date().toLocaleDateString('en-IN', {day:'2-digit', month:'short', year:'numeric'});

// ---------- Tab switching ----------
const tabBtns = document.querySelectorAll('.tab-btn');
const panels = document.querySelectorAll('.panel');
tabBtns.forEach(btn => {
  btn.addEventListener('click', () => {
    tabBtns.forEach(b => b.classList.remove('active'));
    panels.forEach(p => p.classList.remove('active'));
    btn.classList.add('active');
    document.getElementById('panel-' + btn.dataset.tab).classList.add('active');
  });
});

// ---------- In-memory state (per-session; no localStorage per artifact rules) ----------
let inventory = [
  {name:'DAP Fertilizer', category:'Fertilizer', qty:8, unit:'bags', reorder:10, updated:'18 Jun'},
  {name:'BPT-5204 Paddy Seed', category:'Seeds', qty:42, unit:'kg', reorder:15, updated:'15 Jun'},
  {name:'Chlorpyrifos 20% EC', category:'Pesticide', qty:3, unit:'litres', reorder:5, updated:'10 Jun'},
];
let harvests = [
  {crop:'Paddy (Rice)', field:'North field — 2 acres', yield:38, unit:'quintals', date:'2026-05-28'},
];

function renderInventory(){
  const body = document.getElementById('invTableBody');
  if(inventory.length === 0){
    body.innerHTML = '<tr class="empty-row"><td colspan="7">No stock recorded yet. Add your first item above.</td></tr>';
    return;
  }
  body.innerHTML = inventory.map((item, i) => {
    const low = item.qty <= item.reorder;
    return `<tr class="${low ? 'row-low' : ''}">
      <td>${escapeHtml(item.name)}</td>
      <td><span class="tag">${escapeHtml(item.category)}</span></td>
      <td class="num qty">${item.qty}</td>
      <td>${escapeHtml(item.unit)}</td>
      <td class="num">${item.reorder}</td>
      <td class="num">${escapeHtml(item.updated)}</td>
      <td><button class="del-btn" onclick="deleteInv(${i})" aria-label="Delete item">✕</button></td>
    </tr>`;
  }).join('');
}

function renderHarvest(){
  const body = document.getElementById('harvTableBody');
  if(harvests.length === 0){
    body.innerHTML = '<tr class="empty-row"><td colspan="6">No harvest entries yet. Add your first record above.</td></tr>';
    return;
  }
  body.innerHTML = harvests.map((h, i) => {
    const d = new Date(h.date);
    const dateStr = isNaN(d) ? h.date : d.toLocaleDateString('en-IN', {day:'2-digit', month:'short', year:'numeric'});
    return `<tr>
      <td>${escapeHtml(h.crop)}</td>
      <td>${escapeHtml(h.field)}</td>
      <td class="num">${h.yield}</td>
      <td>${escapeHtml(h.unit)}</td>
      <td class="num">${dateStr}</td>
      <td><button class="del-btn" onclick="deleteHarv(${i})" aria-label="Delete entry">✕</button></td>
    </tr>`;
  }).join('');
}

function escapeHtml(str){
  const d = document.createElement('div');
  d.textContent = str;
  return d.innerHTML;
}

function deleteInv(i){ inventory.splice(i,1); renderInventory(); }
function deleteHarv(i){ harvests.splice(i,1); renderHarvest(); }

renderInventory();
renderHarvest();

// ---------- Modals ----------
function openModal(id){ document.getElementById(id).classList.add('open'); }
function closeModal(id){ document.getElementById(id).classList.remove('open'); }

document.getElementById('openInvModal').addEventListener('click', () => openModal('invModalOverlay'));
document.getElementById('openHarvModal').addEventListener('click', () => openModal('harvModalOverlay'));
document.querySelectorAll('[data-close]').forEach(btn => {
  btn.addEventListener('click', () => closeModal(btn.dataset.close));
});
document.querySelectorAll('.modal-overlay').forEach(ov => {
  ov.addEventListener('click', (e) => { if(e.target === ov) closeModal(ov.id); });
});

document.getElementById('saveInvBtn').addEventListener('click', () => {
  const name = document.getElementById('invName').value.trim();
  const qty = parseFloat(document.getElementById('invQty').value);
  if(!name || isNaN(qty)){ alert('Please enter item name and quantity.'); return; }
  inventory.push({
    name,
    category: document.getElementById('invCategory').value,
    qty,
    unit: document.getElementById('invUnit').value,
    reorder: parseFloat(document.getElementById('invReorder').value) || 0,
    updated: new Date().toLocaleDateString('en-IN', {day:'2-digit', month:'short'})
  });
  renderInventory();
  document.getElementById('invName').value = '';
  document.getElementById('invQty').value = '';
  document.getElementById('invReorder').value = '';
  closeModal('invModalOverlay');
});

document.getElementById('saveHarvBtn').addEventListener('click', () => {
  const crop = document.getElementById('harvCrop').value.trim();
  const yieldVal = parseFloat(document.getElementById('harvYield').value);
  if(!crop || isNaN(yieldVal)){ alert('Please enter crop and yield.'); return; }
  harvests.push({
    crop,
    field: document.getElementById('harvField').value.trim() || '—',
    yield: yieldVal,
    unit: document.getElementById('harvUnit').value,
    date: document.getElementById('harvDate').value || new Date().toISOString().slice(0,10)
  });
  renderHarvest();
  document.getElementById('harvCrop').value = '';
  document.getElementById('harvField').value = '';
  document.getElementById('harvYield').value = '';
  closeModal('harvModalOverlay');
});

// ---------- Advisory logic (static rule-based tips) ----------
const adviceData = {
  'Paddy (Rice)': {
    base: [
      'Maintain 2–3 cm standing water during tillering; drain before harvest.',
      'Apply nitrogen in 3 split doses — basal, tillering, and panicle initiation.',
      'Watch for stem borer and leaf folder; check leaves weekly.'
    ],
    soil: {
      'Black cotton soil': 'Black cotton soil holds water well — reduce irrigation frequency to avoid waterlogging.',
      'Clay loam': 'Clay loam suits paddy well; ensure proper bunding to retain water.',
      'Sandy loam': 'Sandy loam drains fast — irrigate more frequently, in shorter intervals.'
    },
    season: {
      'Kharif (Jun–Oct)': 'Kharif is the natural paddy season — sow with the first reliable monsoon showers.',
      'Rabi (Nov–Mar)': 'For Rabi paddy, ensure assured irrigation source since rainfall will be minimal.',
      'Summer (Mar–Jun)': 'Summer paddy needs heavy irrigation — only attempt with canal or borewell backup.'
    }
  },
  'Cotton': {
    base: [
      'Go for wider row spacing (90–120 cm) to allow good boll development.',
      'Monitor for pink bollworm from 60 days after sowing onward.',
      'Avoid excess nitrogen — it encourages vegetative growth over boll formation.'
    ],
    soil: {
      'Black cotton soil': 'Black cotton soil is ideal for cotton — its moisture retention suits the crop\'s long duration.',
      'Red soil': 'Red soil needs added organic matter and balanced phosphorus for cotton.',
    },
    season: {
      'Kharif (Jun–Oct)': 'Sow cotton with onset of monsoon for best boll-setting window before winter.',
    }
  },
  'Chilli': {
    base: [
      'Raise nursery for 25–30 days before transplanting.',
      'Watch closely for thrips and mites — they cause leaf curl.',
      'Apply potassium-rich fertilizer during flowering for better fruit set.'
    ],
    soil: {
      'Red soil': 'Red soil with good drainage is well suited to chilli.',
      'Sandy loam': 'Sandy loam needs frequent light irrigation for chilli.',
    },
    season: {
      'Rabi (Nov–Mar)': 'Rabi chilli generally gives better quality fruit with fewer pest pressures.',
    }
  },
  'Groundnut': {
    base: [
      'Apply gypsum at flowering stage for healthy pod development.',
      'Ensure good drainage — groundnut is sensitive to waterlogging.',
      'Rotate with cereals to manage soil-borne diseases.'
    ]
  },
  'Maize': {
    base: [
      'Maintain plant spacing of 60x20 cm for optimum yield.',
      'Apply nitrogen in split doses at knee-high and tasseling stages.',
      'Scout for fall armyworm, especially in the whorl stage.'
    ]
  },
  'Sugarcane': {
    base: [
      'Use healthy 3-budded setts for planting; treat with fungicide before planting.',
      'Maintain consistent moisture — sugarcane is highly water-responsive.',
      'Earth up around the base at 90 and 120 days to prevent lodging.'
    ]
  },
  'Tomato': {
    base: [
      'Stake or trellis plants early to keep fruit off the soil.',
      'Watch for early blight in humid conditions — ensure airflow between rows.',
      'Apply calcium-rich nutrition to prevent blossom-end rot.'
    ]
  },
  'Turmeric': {
    base: [
      'Plant on raised beds for good drainage — rhizomes rot easily in standing water.',
      'Mulch heavily after planting to retain soil moisture.',
      'Harvest at 8–9 months when leaves yellow and dry.'
    ]
  },
  'Red Gram (Kandi)': {
    base: [
      'Intercrop with shorter-duration crops to use land efficiently.',
      'Watch for pod borer near flowering and pod stage.',
      'Avoid waterlogging — red gram roots are sensitive to excess moisture.'
    ]
  },
  'Bengal Gram (Sanaga)': {
    base: [
      'Sow with residual moisture after Kharif harvest for best Rabi establishment.',
      'Apply Rhizobium culture treatment to seed before sowing for better nodulation.',
      'Light irrigation at flowering and pod-filling stages improves yield.'
    ]
  }
};

document.getElementById('getAdviceBtn').addEventListener('click', () => {
  const crop = document.getElementById('cropSelect').value;
  const soil = document.getElementById('soilSelect').value;
  const season = document.getElementById('seasonSelect').value;
  const land = document.getElementById('landSize').value;
  const zone = document.getElementById('adviceZone');

  if(!crop){
    zone.innerHTML = `<div class="empty-state"><div class="glyph">⚠️</div><p>Please select a crop to get advisory.</p></div>`;
    return;
  }

  const data = adviceData[crop] || {base:['No specific tips available for this crop yet. General practice: test soil before sowing, follow recommended seed rate, and monitor weekly for pests.']};
  const tips = [...(data.base || [])];
  if(soil && data.soil && data.soil[soil]) tips.push(data.soil[soil]);
  if(season && data.season && data.season[season]) tips.push(data.season[season]);
  if(!soil) tips.push('Tip: select your soil type for more specific guidance.');
  if(!season) tips.push('Tip: select the season for timing-specific advice.');

  const stampText = crop.split(' ')[0].toUpperCase().slice(0,4);

  zone.innerHTML = `
    <div class="result-head">
      <h3>${escapeHtml(crop)} — Advisory Sheet</h3>
      <div class="seal">${escapeHtml(stampText)}<br>VERIFIED</div>
    </div>
    <ul class="tip-list">
      ${tips.map(t => `<li><span class="bullet">›</span><span>${escapeHtml(t)}</span></li>`).join('')}
    </ul>
    <div class="summary-line">
      Prepared for: <span class="mono">${escapeHtml(soil || 'soil not specified')}</span> ·
      <span class="mono">${escapeHtml(season || 'season not specified')}</span>
      ${land ? ` · <span class="mono">${escapeHtml(land)} acres</span>` : ''}
    </div>
  `;
});
</script>

</body>
</html>