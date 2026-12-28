# meal-cost-calculator
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Weekly Meal Plan Cost Calculator</title>
  <style>
    :root {
      --bg: #ffffff;
      --surface: #f7f8fa;
      --border: #e5e7eb;
      --text: #111827;
      --muted: #6b7280;
      --accent: #2563eb;
      --ok: #16a34a;
      --warn: #d97706;
      --bad: #dc2626;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 16px;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
    }
    .card {
      max-width: 780px;
      margin: 0 auto;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px;
      background: var(--bg);
    }
    .header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 12px;
      align-items: baseline;
      margin-bottom: 14px;
    }
    h1 { margin: 0; font-size: 18px; }
    .sub { color: var(--muted); font-size: 13px; }
    .kpis {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(155px, 1fr));
      gap: 10px;
      margin-bottom: 16px;
    }
    .kpi {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px;
    }
    .kpi-label { font-size: 11px; text-transform: uppercase; color: var(--muted); letter-spacing: 0.04em; }
    .kpi-val { font-size: 20px; font-weight: 700; margin-top: 4px; }
    .controls {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px;
      margin-bottom: 16px;
    }
    .control label {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      font-weight: 600;
      margin-bottom: 6px;
    }
    input[type="range"] { width: 100%; accent-color: var(--accent); }
    input[type="number"] {
      width: 100%;
      padding: 6px 8px;
      border: 1px solid var(--border);
      border-radius: 6px;
      font-size: 13px;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }
    th, td {
      text-align: left;
      padding: 8px 6px;
      border-bottom: 1px solid var(--border);
      vertical-align: middle;
    }
    th { color: var(--muted); font-size: 11px; text-transform: uppercase; }
    td.num, th.num { text-align: right; font-variant-numeric: tabular-nums; }
    .item-cost { width: 84px; text-align: right; }
    .actions {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 14px;
    }
    button {
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      padding: 7px 12px;
      border-radius: 8px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
    }
    button:hover { background: #eef2f7; }
    .status-ok { color: var(--ok); }
    .status-warn { color: var(--warn); }
    .status-bad { color: var(--bad); }
    .note { margin-top: 12px; font-size: 12px; color: var(--muted); }
  </style>
</head>
<body>
  <div class="card">
    <div class="header">
      <div>
        <h1>Weekly Meal Plan Cost Calculator</h1>
        <div class="sub">2,217 kcal · 197g protein/day baseline · Lactaid + BulkSupplements Isolate 90%</div>
      </div>
      <div class="sub" id="monthlyEst">Monthly est.: $191.79</div>
    </div>

    <div class="kpis">
      <div class="kpi">
        <div class="kpi-label">Period Cost</div>
        <div class="kpi-val" id="totalCost">$44.75</div>
      </div>
      <div class="kpi">
        <div class="kpi-label">Daily Average</div>
        <div class="kpi-val" id="dailyAvg">$6.39</div>
      </div>
      <div class="kpi">
        <div class="kpi-label">Budget Headroom</div>
        <div class="kpi-val" id="headroom">+$65.25</div>
      </div>
    </div>

    <div class="controls">
      <div class="control">
        <label><span>Days / Week</span><span id="daysLabel">7</span></label>
        <input id="days" type="range" min="1" max="7" step="1" value="7" />
      </div>
      <div class="control">
        <label><span>Thigh Meat Yield</span><span id="yieldLabel">60%</span></label>
        <input id="yieldPct" type="range" min="50" max="75" step="1" value="60" />
      </div>
      <div class="control">
        <label for="budgetCap"><span>Weekly Budget / BAS Cap ($)</span></label>
        <input id="budgetCap" type="number" min="0" step="5" value="110" />
      </div>
    </div>

    <table>
      <thead>
        <tr>
          <th>Food Item</th>
          <th>Daily Basis</th>
          <th class="num">Unit Price</th>
          <th class="num">Weekly Cost</th>
        </tr>
      </thead>
      <tbody id="rows"></tbody>
    </table>

    <div class="actions">
      <button type="button" id="resetBtn">Reset to Baseline</button>
      <div class="sub" id="thighRawInfo">Thighs needed: ~14.58 lb raw/wk</div>
    </div>

    <div class="note">
      Notes: Chicken thigh weekly cost scales automatically with your meat-yield slider (baseline $6.03 / 4.825 lb = $1.25/lb for 20 oz/day trimmed meat). Edit any unit price cell to test store sales.
    </div>
  </div>

  <script>
    // Daily quantities in native units for unit-price scaling
    const DEFAULTS = {
      days: 7,
      yieldPct: 60,
      budgetCap: 110,
      items: [
        { id: "thighs", name: "Chicken Thighs (bone-in, skin-on)", basis: "20 oz meat/day", unitLabel: "$/lb", unitPrice: 6.03 / 4.825, isThighs: true },
        { id: "whey",   name: "BulkSupplements Whey Isolate 90%", basis: "1 scoop (30g)", unitLabel: "$/scoop", unitPrice: 267.97 / (5000 / 30), dailyUnits: 1 },
        { id: "eggs",   name: "Eggland's Best Large Eggs", basis: "3 eggs/day", unitLabel: "$/egg", unitPrice: 5.15 / 18, dailyUnits: 3 },
        { id: "milk",   name: "Lactaid Fat Free Milk", basis: "8 oz/day", unitLabel: "$/oz", unitPrice: 5.75 / 96, dailyUnits: 8 },
        { id: "rice",   name: "Brown Rice (dry equiv.)", basis: "~4.2 oz dry/day", unitLabel: "$/lb", unitPrice: 1.09, dailyUnits: 4.2 / 16 },
        { id: "potato", name: "Potatoes", basis: "15 oz/day", unitLabel: "$/lb", unitPrice: 2.99 / 10, dailyUnits: 15 / 16 },
        { id: "oats",   name: "Rolled Oats (dry equiv.)", basis: "~2.0 oz dry/day", unitLabel: "$/oz", unitPrice: 3.99 / 42, dailyUnits: 2.025 },
        { id: "corn",   name: "Popcorn Kernels", basis: "~0.85 oz/day", unitLabel: "$/oz", unitPrice: 0.10, dailyUnits: 0.85 }
      ]
    };

    let state = JSON.parse(JSON.stringify(DEFAULTS));
    const tbody = document.getElementById("rows");

    function renderRows() {
      tbody.innerHTML = "";
      state.items.forEach((item, idx) => {
        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td><strong>${item.name}</strong></td>
          <td class="sub">${item.basis}</td>
          <td class="num">
            <input class="item-cost" type="number" step="0.01" min="0" value="${item.unitPrice.toFixed(2)}" data-idx="${idx}" aria-label="${item.name} unit price" />
            <span class="sub">${item.unitLabel}</span>
          </td>
          <td class="num" id="cost-${item.id}">$0.00</td>
        `;
        tbody.appendChild(tr);
      });

      tbody.querySelectorAll("input.item-cost").forEach(inp => {
        inp.addEventListener("input", e => {
          const i = Number(e.target.dataset.idx);
          const v = parseFloat(e.target.value);
          state.items[i].unitPrice = Number.isFinite(v) && v >= 0 ? v : 0;
          recalc();
        });
      });
    }

    function recalc() {
      const days = state.days;
      const y = state.yieldPct / 100;
      const cap = state.budgetCap;
      const rawMeatLbPerDay = (20 / 16) / y; // 20 oz trimmed meat / yield

      let total = 0;
      state.items.forEach(item => {
        const units = item.isThighs ? rawMeatLbPerDay * days : item.dailyUnits * days;
        const cost = units * item.unitPrice;
        total += cost;
        const cell = document.getElementById(`cost-${item.id}`);
        if (cell) cell.textContent = `$${cost.toFixed(2)}`;
      });

      const dailyAvg = total / days;
      const weeklyRate = dailyAvg * 7;
      const monthlyEst = weeklyRate * (52 / 12);
      const diff = cap - total;

      document.getElementById("daysLabel").textContent = days;
      document.getElementById("yieldLabel").textContent = `${state.yieldPct}%`;
      document.getElementById("totalCost").textContent = `$${total.toFixed(2)}`;
      document.getElementById("dailyAvg").textContent = `$${dailyAvg.toFixed(2)}`;
      document.getElementById("monthlyEst").textContent = `Monthly est.: $${monthlyEst.toFixed(2)}`;

      const hrEl = document.getElementById("headroom");
      hrEl.textContent = `${diff >= 0 ? "+" : "-"}$${Math.abs(diff).toFixed(2)}`;
      hrEl.className = "kpi-val " + (diff >= 15 ? "status-ok" : diff >= 0 ? "status-warn" : "status-bad");

      document.getElementById("thighRawInfo").textContent =
        `Thighs needed: ~${(rawMeatLbPerDay * days).toFixed(2)} lb raw for ${days}d (${(rawMeatLbPerDay * 7).toFixed(2)} lb/7d)`;
    }

    document.getElementById("days").addEventListener("input", e => {
      state.days = Number(e.target.value);
      recalc();
    });
    document.getElementById("yieldPct").addEventListener("input", e => {
      state.yieldPct = Number(e.target.value);
      recalc();
    });
    document.getElementById("budgetCap").addEventListener("input", e => {
      const v = parseFloat(e.target.value);
      state.budgetCap = Number.isFinite(v) && v >= 0 ? v : 0;
      recalc();
    });
    document.getElementById("resetBtn").addEventListener("click", () => {
      state = JSON.parse(JSON.stringify(DEFAULTS));
      document.getElementById("days").value = state.days;
      document.getElementById("yieldPct").value = state.yieldPct;
      document.getElementById("budgetCap").value = state.budgetCap;
      renderRows();
      recalc();
    });

    renderRows();
    recalc();
  </script>
</body>
</html>