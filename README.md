<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Options Tracker</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@300;400;500&family=Syne:wght@700;800&display=swap" rel="stylesheet">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: #0d0d0f; color: #e8e8e8; font-family: 'DM Mono', 'Courier New', monospace; min-height: 100vh; padding: 24px 20px; }
  input, select, textarea { outline: none; font-family: inherit; }
  input::placeholder { color: #555; }
  ::-webkit-scrollbar { width: 6px; height: 6px; }
  ::-webkit-scrollbar-track { background: #1a1a1e; }
  ::-webkit-scrollbar-thumb { background: #333; border-radius: 3px; }

.wrap { max-width: 1200px; margin: 0 auto; }

/* Header */
.header { display: flex; align-items: flex-end; justify-content: space-between; margin-bottom: 32px; }
.title { font-family: ‘Syne’, sans-serif; font-size: 28px; font-weight: 800; letter-spacing: -0.5px; color: #fff; }
.subtitle { font-size: 11px; color: #555; letter-spacing: 0.08em; margin-top: 2px; }
.header-btns { display: flex; gap: 8px; }

/* Buttons */
.btn-primary { background: #3b82f6; color: #fff; border: none; border-radius: 6px; padding: 9px 18px; font-size: 13px; font-family: inherit; cursor: pointer; font-weight: 500; letter-spacing: 0.02em; }
.btn-primary.cc { background: #7c3aed; }
.btn-ghost { background: transparent; color: #555; border: 1px solid #2a2a2e; border-radius: 6px; padding: 9px 16px; font-size: 13px; font-family: inherit; cursor: pointer; letter-spacing: 0.02em; transition: background 0.15s; }
.btn-ghost:hover { background: #1f1f24; }
.btn-cancel { background: transparent; color: #666; border: 1px solid #2a2a2e; border-radius: 5px; padding: 8px 16px; font-size: 13px; font-family: inherit; cursor: pointer; }
.btn-cancel:hover { background: #1f1f24; }

/* Stats */
.stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin-bottom: 28px; }
.stat-card { background: #141416; border: 1px solid #222; border-radius: 8px; padding: 16px 20px; }
.stat-label { font-size: 10px; color: #555; letter-spacing: 0.08em; margin-bottom: 6px; }
.stat-value { font-size: 20px; font-weight: 500; font-family: ‘Syne’, sans-serif; }
.stat-sub { font-size: 11px; color: #444; margin-top: 3px; }

/* Filters */
.filters { display: flex; gap: 12px; margin-bottom: 16px; align-items: center; flex-wrap: wrap; }
.type-toggle { display: flex; gap: 3px; background: #141416; border: 1px solid #222; border-radius: 6px; padding: 3px; }
.type-toggle button { background: transparent; color: #555; border: none; border-radius: 4px; padding: 4px 13px; font-size: 12px; font-family: inherit; cursor: pointer; letter-spacing: 0.04em; transition: all 0.15s; }
.type-toggle button.active { background: #2a2a2e; color: #e8e8e8; }
.status-filters { display: flex; gap: 3px; }
.status-filters button { background: transparent; color: #555; border: 1px solid transparent; border-radius: 5px; padding: 5px 11px; font-size: 12px; font-family: inherit; cursor: pointer; text-transform: capitalize; letter-spacing: 0.04em; transition: all 0.15s; }
.status-filters button.active { background: #1f1f24; color: #e8e8e8; border-color: #333; }
.status-filters button:hover { background: #1f1f24; }

/* Form */
.form-panel { background: #141416; border: 1px solid #2a2a2e; border-radius: 10px; padding: 20px 24px; margin-bottom: 20px; display: none; }
.form-panel.visible { display: block; }
.form-title { font-size: 13px; color: #888; margin-bottom: 14px; letter-spacing: 0.06em; }
.type-selector { display: flex; gap: 6px; margin-bottom: 16px; }
.type-btn { background: transparent; color: #555; border: 1px solid #2a2a2e; border-radius: 5px; padding: 6px 18px; font-size: 12px; font-family: inherit; cursor: pointer; letter-spacing: 0.04em; transition: all 0.15s; }
.type-btn.active-csp { background: rgba(59,130,246,0.12); color: #3b82f6; border-color: rgba(59,130,246,0.33); font-weight: 500; }
.type-btn.active-cc  { background: rgba(167,139,250,0.12); color: #a78bfa; border-color: rgba(167,139,250,0.33); font-weight: 500; }
.form-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(140px, 1fr)); gap: 10px; }
.field-label { font-size: 10px; color: #555; letter-spacing: 0.08em; margin-bottom: 4px; }
.field-input { width: 100%; background: #0d0d0f; border: 1px solid #2a2a2e; border-radius: 5px; padding: 7px 10px; color: #e8e8e8; font-size: 13px; font-family: inherit; }
.field-input:focus { border-color: #3b82f6; }
.notes-area { width: 100%; background: #0d0d0f; border: 1px solid #2a2a2e; border-radius: 5px; padding: 7px 10px; color: #e8e8e8; font-size: 13px; font-family: inherit; resize: vertical; }
.form-actions { display: flex; gap: 8px; margin-top: 14px; }

/* Table */
.table-wrap { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; font-size: 13px; }
th { text-align: left; padding: 8px 12px; font-size: 10px; color: #444; letter-spacing: 0.08em; font-weight: 400; white-space: nowrap; border-bottom: 1px solid #1e1e22; }
tr.trade-row { border-bottom: 1px solid #161618; cursor: pointer; transition: background 0.1s; }
tr.trade-row:hover { background: #1a1a1e; }
td { padding: 11px 12px; }
.delete-btn { background: transparent; border: none; color: #555; cursor: pointer; font-size: 16px; padding: 0 4px; font-family: inherit; opacity: 0; transition: opacity 0.15s; }
tr.trade-row:hover .delete-btn { opacity: 1; }
.badge { border-radius: 4px; padding: 3px 8px; font-size: 11px; letter-spacing: 0.04em; text-transform: capitalize; }
.type-badge { border-radius: 4px; padding: 3px 7px; font-size: 10px; letter-spacing: 0.06em; font-weight: 500; }
.empty { text-align: center; color: #333; padding: 60px 0; font-size: 13px; }

@media (max-width: 700px) {
.stats { grid-template-columns: repeat(2, 1fr); }
}
</style>

</head>
<body>
<div class="wrap">

  <!-- Header -->

  <div class="header">
    <div>
      <div class="title">Options Tracker</div>
      <div class="subtitle">CASH-SECURED PUTS · COVERED CALLS</div>
    </div>
    <div class="header-btns">
      <button class="btn-ghost" id="csvBtn" onclick="exportCSV()" style="display:none">↓ CSV</button>
      <button class="btn-primary" onclick="openNewForm()">+ New Trade</button>
    </div>
  </div>

  <!-- Stats -->

  <div class="stats">
    <div class="stat-card">
      <div class="stat-label">CSP COLLATERAL</div>
      <div class="stat-value" id="statCSPCol" style="color:#3b82f6">$0.00</div>
      <div class="stat-sub" id="statCSPSub">0 open puts</div>
    </div>
    <div class="stat-card">
      <div class="stat-label">CC SHARES COVERED</div>
      <div class="stat-value" id="statCCShares" style="color:#a78bfa">0</div>
      <div class="stat-sub" id="statCCSub">0 open calls</div>
    </div>
    <div class="stat-card">
      <div class="stat-label">OPEN PREMIUM</div>
      <div class="stat-value" id="statOpenPrem" style="color:#e8e8e8">$0.00</div>
      <div class="stat-sub">all open positions</div>
    </div>
    <div class="stat-card">
      <div class="stat-label">REALIZED P&L</div>
      <div class="stat-value" id="statPnl">$0.00</div>
      <div class="stat-sub">closed trades</div>
    </div>
  </div>

  <!-- Filters -->

  <div class="filters">
    <div class="type-toggle">
      <button id="ft-all" class="active" onclick="setTypeFilter('all')">All</button>
      <button id="ft-csp" onclick="setTypeFilter('csp')">CSP</button>
      <button id="ft-cc" onclick="setTypeFilter('cc')">CC</button>
    </div>
    <div class="status-filters">
      <button id="fs-all" class="active" onclick="setStatusFilter('all')">all</button>
      <button id="fs-open" onclick="setStatusFilter('open')">open</button>
      <button id="fs-expired" onclick="setStatusFilter('expired')">expired</button>
      <button id="fs-closed" onclick="setStatusFilter('closed')">closed</button>
      <button id="fs-assigned" onclick="setStatusFilter('assigned')">assigned</button>
      <button id="fs-called" onclick="setStatusFilter('called')">called</button>
    </div>
  </div>

  <!-- Form -->

  <div class="form-panel" id="formPanel">
    <div class="form-title" id="formTitle">NEW TRADE</div>
    <div class="type-selector">
      <button class="type-btn active-csp" id="typeBtnCSP" onclick="setFormType('csp')">Cash-Secured Put</button>
      <button class="type-btn" id="typeBtnCC" onclick="setFormType('cc')">Covered Call</button>
    </div>
    <div class="form-grid" id="formGrid">
      <div><div class="field-label">TICKER</div><input class="field-input" id="f-ticker" placeholder="AAPL"></div>
      <div><div class="field-label">STRIKE ($)</div><input class="field-input" id="f-strike" type="number" placeholder="150.00"></div>
      <div><div class="field-label">EXPIRATION</div><input class="field-input" id="f-expiration" type="date"></div>
      <div><div class="field-label">CONTRACTS</div><input class="field-input" id="f-contracts" type="number" placeholder="1"></div>
      <div><div class="field-label">PREMIUM/CONTRACT ($)</div><input class="field-input" id="f-premium" type="number" placeholder="2.50"></div>
      <div><div class="field-label">OPEN DATE</div><input class="field-input" id="f-openDate" type="date"></div>
      <div>
        <div class="field-label">STATUS</div>
        <select class="field-input" id="f-status" onchange="onStatusChange()">
          <option value="open">Open</option>
          <option value="expired">Expired Worthless</option>
          <option value="closed">Closed (BTC)</option>
          <option value="assigned" id="opt-assigned">Assigned</option>
        </select>
      </div>
      <div id="closePriceField" style="display:none">
        <div class="field-label">CLOSE PRICE ($)</div>
        <input class="field-input" id="f-closePrice" type="number" placeholder="0.50">
      </div>
    </div>
    <div style="margin-top:10px">
      <div class="field-label">NOTES</div>
      <textarea class="notes-area" id="f-notes" rows="2" placeholder="Optional notes..."></textarea>
    </div>
    <div class="form-actions">
      <button class="btn-primary" id="submitBtn" onclick="handleSubmit()">Add Trade</button>
      <button class="btn-cancel" onclick="closeForm()">Cancel</button>
    </div>
  </div>

  <!-- Table -->

  <div id="emptyState" class="empty" style="display:none">No trades yet. Add a CSP or covered call above.</div>
  <div class="table-wrap" id="tableWrap">
    <table>
      <thead>
        <tr>
          <th>TYPE</th><th>TICKER</th><th>STRIKE</th><th>EXP</th>
          <th>CONTRACTS</th><th>PREM/C</th><th>COLLATERAL</th>
          <th>TOTAL PREM</th><th>P&L</th><th>STATUS</th><th></th>
        </tr>
      </thead>
      <tbody id="tbody"></tbody>
    </table>
  </div>

</div>

<script>
  const STORAGE_KEY = 'options-tracker-trades';
  let trades = JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
  let editId = null;
  let filterType = 'all';
  let filterStatus = 'all';
  let formType = 'csp';

  function saveTrades() {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(trades));
  }

  function fmt(n, d=2) {
    return Number(n).toLocaleString('en-US', { minimumFractionDigits: d, maximumFractionDigits: d });
  }

  function collateral(t) {
    if (t.type === 'cc') return parseFloat(t.contracts) * 100;
    return parseFloat(t.strike) * parseFloat(t.contracts) * 100;
  }

  function totalPremium(t) {
    return parseFloat(t.premium) * parseFloat(t.contracts) * 100;
  }

  function pnl(t) {
    if (t.status === 'open') return null;
    const earned = totalPremium(t);
    if (t.status === 'expired') return earned;
    if (t.status === 'closed' && t.closePrice) return earned - parseFloat(t.closePrice) * parseFloat(t.contracts) * 100;
    return null;
  }

  function setTypeFilter(val) {
    filterType = val;
    document.querySelectorAll('.type-toggle button').forEach(b => b.classList.remove('active'));
    document.getElementById('ft-' + val).classList.add('active');
    render();
  }

  function setStatusFilter(val) {
    filterStatus = val;
    document.querySelectorAll('.status-filters button').forEach(b => b.classList.remove('active'));
    document.getElementById('fs-' + val).classList.add('active');
    render();
  }

  function setFormType(val) {
    formType = val;
    document.getElementById('typeBtnCSP').className = 'type-btn' + (val === 'csp' ? ' active-csp' : '');
    document.getElementById('typeBtnCC').className  = 'type-btn' + (val === 'cc'  ? ' active-cc'  : '');
    document.getElementById('submitBtn').className  = 'btn-primary' + (val === 'cc' ? ' cc' : '');
    // Swap assigned/called option
    const sel = document.getElementById('f-status');
    const lastOpt = sel.options[sel.options.length - 1];
    if (val === 'csp') { lastOpt.value = 'assigned'; lastOpt.text = 'Assigned'; }
    else               { lastOpt.value = 'called';   lastOpt.text = 'Called Away'; }
    sel.value = 'open';
    document.getElementById('closePriceField').style.display = 'none';
  }

  function onStatusChange() {
    const val = document.getElementById('f-status').value;
    document.getElementById('closePriceField').style.display = val === 'closed' ? '' : 'none';
  }

  function openNewForm() {
    editId = null;
    document.getElementById('formTitle').textContent = 'NEW TRADE';
    document.getElementById('submitBtn').textContent = 'Add Trade';
    clearForm();
    setFormType('csp');
    document.getElementById('f-openDate').value = new Date().toISOString().split('T')[0];
    document.getElementById('formPanel').classList.add('visible');
  }

  function openEditForm(id) {
    const t = trades.find(x => x.id === id);
    if (!t) return;
    editId = id;
    document.getElementById('formTitle').textContent = 'EDIT TRADE';
    document.getElementById('submitBtn').textContent = 'Update';
    setFormType(t.type || 'csp');
    document.getElementById('f-ticker').value = t.ticker || '';
    document.getElementById('f-strike').value = t.strike || '';
    document.getElementById('f-expiration').value = t.expiration || '';
    document.getElementById('f-contracts').value = t.contracts || '';
    document.getElementById('f-premium').value = t.premium || '';
    document.getElementById('f-openDate').value = t.openDate || '';
    document.getElementById('f-status').value = t.status || 'open';
    document.getElementById('f-closePrice').value = t.closePrice || '';
    document.getElementById('f-notes').value = t.notes || '';
    document.getElementById('closePriceField').style.display = t.status === 'closed' ? '' : 'none';
    document.getElementById('formPanel').classList.add('visible');
  }

  function clearForm() {
    ['ticker','strike','expiration','contracts','premium','openDate','closePrice','notes'].forEach(f => {
      document.getElementById('f-' + f).value = '';
    });
    document.getElementById('f-status').value = 'open';
    document.getElementById('closePriceField').style.display = 'none';
  }

  function closeForm() {
    editId = null;
    document.getElementById('formPanel').classList.remove('visible');
  }

  function handleSubmit() {
    const ticker = document.getElementById('f-ticker').value.trim();
    const strike = document.getElementById('f-strike').value;
    const expiration = document.getElementById('f-expiration').value;
    const contracts = document.getElementById('f-contracts').value;
    const premium = document.getElementById('f-premium').value;
    if (!ticker || !strike || !expiration || !contracts || !premium) return;

    const trade = {
      type: formType,
      ticker, strike, expiration, contracts, premium,
      openDate: document.getElementById('f-openDate').value,
      status: document.getElementById('f-status').value,
      closePrice: document.getElementById('f-closePrice').value,
      notes: document.getElementById('f-notes').value,
    };

    if (editId !== null) {
      trade.id = editId;
      trades = trades.map(t => t.id === editId ? trade : t);
      editId = null;
    } else {
      trade.id = Date.now();
      trades.push(trade);
    }
    saveTrades();
    closeForm();
    render();
  }

  function deleteTrade(id, e) {
    e.stopPropagation();
    trades = trades.filter(t => t.id !== id);
    saveTrades();
    render();
  }

  function exportCSV() {
    const headers = ['Type','Ticker','Strike','Expiration','Contracts','Premium/Contract','Open Date','Status','Close Price','Collateral','Total Premium','P&L','Notes'];
    const rows = trades.map(t => {
      const p = pnl(t);
      const col = collateral(t);
      const isCC = t.type === 'cc';
      return [
        (t.type||'csp').toUpperCase(),
        (t.ticker||'').toUpperCase(),
        t.strike, t.expiration, t.contracts, t.premium, t.openDate, t.status,
        t.closePrice || '',
        isCC ? col + ' shares' : col.toFixed(2),
        totalPremium(t).toFixed(2),
        p === null ? '' : p.toFixed(2),
        '"' + (t.notes||'').replace(/"/g,'""') + '"',
      ];
    });
    const csv = [headers, ...rows].map(r => r.join(',')).join('\n');
    const a = document.createElement('a');
    a.href = 'data:text/csv;charset=utf-8,' + encodeURIComponent(csv);
    a.download = 'options-tracker-' + new Date().toISOString().split('T')[0] + '.csv';
    a.click();
  }

  const TYPE_COLOR = { csp: '#3b82f6', cc: '#a78bfa' };
  const TYPE_BG    = { csp: 'rgba(59,130,246,0.12)', cc: 'rgba(167,139,250,0.12)' };
  const S_COLOR = { open:'#3b82f6', expired:'#22c55e', closed:'#f59e0b', assigned:'#ef4444', called:'#ef4444' };
  const S_BG    = { open:'rgba(59,130,246,0.12)', expired:'rgba(34,197,94,0.12)', closed:'rgba(245,158,11,0.12)', assigned:'rgba(239,68,68,0.12)', called:'rgba(239,68,68,0.12)' };

  function render() {
    // CSV button visibility
    document.getElementById('csvBtn').style.display = trades.length > 0 ? '' : 'none';

    // Stats
    const openCSPs = trades.filter(t => t.status === 'open' && t.type === 'csp');
    const openCCs  = trades.filter(t => t.status === 'open' && t.type === 'cc');
    const cspCol   = openCSPs.reduce((s, t) => s + collateral(t), 0);
    const ccShs    = openCCs.reduce((s, t) => s + collateral(t), 0);
    const openPrem = trades.filter(t => t.status === 'open').reduce((s, t) => s + totalPremium(t), 0);
    const earned   = trades.filter(t => t.status !== 'open').reduce((s, t) => { const p = pnl(t); return s + (p ?? 0); }, 0);

    document.getElementById('statCSPCol').textContent   = '$' + fmt(cspCol);
    document.getElementById('statCSPSub').textContent   = openCSPs.length + ' open put' + (openCSPs.length !== 1 ? 's' : '');
    document.getElementById('statCCShares').textContent = fmt(ccShs, 0);
    document.getElementById('statCCSub').textContent    = openCCs.length + ' open call' + (openCCs.length !== 1 ? 's' : '');
    document.getElementById('statOpenPrem').textContent = '$' + fmt(openPrem);
    const pnlEl = document.getElementById('statPnl');
    pnlEl.textContent = '$' + fmt(earned);
    pnlEl.style.color = earned >= 0 ? '#22c55e' : '#ef4444';

    // Filter
    const filtered = trades.filter(t => {
      const sm = filterStatus === 'all' || t.status === filterStatus;
      const tm = filterType === 'all' || t.type === filterType;
      return sm && tm;
    });

    document.getElementById('emptyState').style.display = filtered.length === 0 ? '' : 'none';
    document.getElementById('tableWrap').style.display  = filtered.length === 0 ? 'none' : '';

    const tbody = document.getElementById('tbody');
    tbody.innerHTML = '';
    filtered.forEach(t => {
      const p = pnl(t);
      const isCC = t.type === 'cc';
      const col = collateral(t);
      const pColor = p === null ? '#333' : p >= 0 ? '#22c55e' : '#ef4444';
      const pText  = p === null ? '—' : '$' + fmt(p);
      const statusLabel = t.status === 'expired' ? "Exp'd" : t.status;
      const typeLabel = (t.type || 'csp').toUpperCase();

      const tr = document.createElement('tr');
      tr.className = 'trade-row';
      tr.onclick = () => openEditForm(t.id);
      tr.innerHTML = `
        <td><span class="type-badge" style="background:${TYPE_BG[t.type]||TYPE_BG.csp};color:${TYPE_COLOR[t.type]||TYPE_COLOR.csp}">${typeLabel}</span></td>
        <td style="font-weight:500;color:#fff;letter-spacing:0.04em">${(t.ticker||'').toUpperCase()}</td>
        <td style="color:#aaa">$${fmt(t.strike)}</td>
        <td style="color:#777">${t.expiration||''}</td>
        <td style="color:#aaa">${t.contracts}</td>
        <td style="color:#aaa">$${fmt(t.premium)}</td>
        <td style="color:#ccc">${isCC ? fmt(col,0)+' shs' : '$'+fmt(col)}</td>
        <td style="color:#22c55e">$${fmt(totalPremium(t))}</td>
        <td style="color:${pColor}">${pText}</td>
        <td><span class="badge" style="background:${S_BG[t.status]||S_BG.open};color:${S_COLOR[t.status]||S_COLOR.open}">${statusLabel}</span></td>
        <td><button class="delete-btn" onclick="deleteTrade(${t.id}, event)">×</button></td>
      `;
      tbody.appendChild(tr);
    });
  }

  // Init
  render();
</script>

</body>
</html>
