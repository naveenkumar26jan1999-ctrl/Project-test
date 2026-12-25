<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>SRI MBS CHAINS</title>
  <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 40 40'%3E%3Crect width='40' height='40' rx='8' fill='%231e7c4f'/%3E%3Ctext x='20' y='27' text-anchor='middle' font-family='Arial' font-size='22' font-weight='bold' fill='white'%3EM%3C/text%3E%3C/svg%3E">
  <style>
    :root {
      --bg: #f3f7f4;
      --card: #fff;
      --ink: #1c2a21;
      --mut: #65766c;
      --accent: #1e7c4f;
      --line: #d4e2d8;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font: 15px/1.45 Arial, Helvetica, sans-serif;
      background: var(--bg);
      color: var(--ink);
    }
    header {
      position: sticky;
      top: 0;
      z-index: 10;
      background: var(--card);
      border-bottom: 1px solid var(--line);
      padding: 10px 12px 0;
    }
    h1 { margin: 0 0 8px; font-size: 20px; color: var(--accent); }
    nav { display: flex; gap: 4px; overflow-x: auto; }
    nav button {
      border: 0;
      border-bottom: 3px solid transparent;
      border-radius: 0;
      background: none;
      color: var(--mut);
      padding: 9px 12px;
      white-space: nowrap;
    }
    nav button.active { color: var(--accent); border-bottom-color: var(--accent); }
    main { max-width: 900px; margin: 0 auto; padding: 12px; }
    .card {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 10px;
      padding: 12px;
      margin-bottom: 12px;
    }
    .row { display: flex; gap: 8px; flex-wrap: wrap; }
    .row > * { flex: 1; min-width: 140px; }
    label { display: block; color: var(--mut); font-size: 12px; }
    input, select, textarea {
      width: 100%;
      margin: 4px 0 8px;
      padding: 9px;
      border: 1px solid var(--line);
      border-radius: 8px;
      background: var(--bg);
      color: var(--ink);
      font: inherit;
    }
    button {
      margin-top: 4px;
      border: 0;
      border-radius: 8px;
      background: var(--accent);
      color: #fff;
      padding: 9px 14px;
      font: inherit;
      font-weight: bold;
      cursor: pointer;
    }
    button.secondary { background: #6b7f72; }
    table { width: 100%; border-collapse: collapse; }
    th, td {
      border-bottom: 1px solid var(--line);
      padding: 7px 5px;
      text-align: left;
      vertical-align: top;
    }
    th { color: var(--mut); font-size: 12px; }
    .wrap { overflow-x: auto; }
    .num { text-align: right; }
    .muted { color: var(--mut); font-size: 12px; }
    .positive { color: #17703a; }
    .negative { color: #b3261e; }
    .summary { font-size: 22px; font-weight: bold; color: var(--accent); }
    @media print {
      header, nav, .no-print { display: none !important; }
      body { background: #fff; }
      main { max-width: none; padding: 0; }
      .card { border: 0; margin: 0; }
    }
  </style>
</head>
<body>
  <header>
    <h1>SRI MBS CHAINS</h1>
    <nav>
      <button class="active" data-page="bill">Bill</button>
      <button data-page="customers">Customers</button>
      <button data-page="stock">Stock</button>
      <button data-page="pending">Pending</button>
      <button data-page="reports">Reports</button>
    </nav>
  </header>
  <main id="app"></main>

  <script>
    const STORAGE_KEY = "sri-mbs-chains-v1";
    const $ = (selector) => document.querySelector(selector);
    const money = (value) => "₹" + Math.round(value || 0).toLocaleString("en-IN");
    const grams = (value) => (Number(value || 0).toFixed(3)) + " g";
    const today = () => {
      const date = new Date();
      date.setMinutes(date.getMinutes() - date.getTimezoneOffset());
      return date.toISOString().slice(0, 10);
    };

    const defaults = {
      rate: 12960,
      makingPerPiece: 30,
      customers: [],
      stock: [],
      pending: [],
      bills: []
    };

    let data = load();
    let page = "bill";

    function load() {
      try {
        return Object.assign({}, defaults, JSON.parse(localStorage.getItem(STORAGE_KEY)));
      } catch (_) {
        return structuredClone(defaults);
      }
    }

    function save() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
    }

    function escapeHtml(value) {
      return String(value ?? "").replace(/[&<>"']/g, (char) => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
      })[char]);
    }

    document.querySelectorAll("nav button").forEach((button) => {
      button.addEventListener("click", () => {
        page = button.dataset.page;
        document.querySelectorAll("nav button").forEach((item) => item.classList.toggle("active", item === button));
        render();
      });
    });

    function render() {
      const pages = { bill: billPage, customers: customerPage, stock: stockPage, pending: pendingPage, reports: reportPage };
      $("#app").innerHTML = pages[page]();
    }

    function billPage() {
      const customers = data.customers.map((customer, index) =>
        `<option value="${index}">${escapeHtml(customer.code)} - ${escapeHtml(customer.name)}</option>`
      ).join("");
      return `
        <div class="card">
          <div class="row">
            <div>
              <label>Customer</label>
              <select id="billCustomer"><option value="">Choose customer</option>${customers}</select>
            </div>
            <div>
              <label>Date</label>
              <input id="billDate" type="date" value="${today()}">
            </div>
            <div>
              <label>Gold rate (₹/g)</label>
              <input id="billRate" type="number" value="${data.rate}">
            </div>
          </div>
        </div>
        <div class="card">
          <div class="row">
            <div><label>Description</label><input id="itemName" placeholder="Chain / item"></div>
            <div><label>Pieces</label><input id="itemPieces" type="number" min="0"></div>
            <div><label>Weight (g)</label><input id="itemWeight" type="number" step="0.001"></div>
            <div><label>Purity (%)</label><input id="itemPurity" type="number" step="0.01"></div>
          </div>
          <button onclick="calculateBill()">Calculate</button>
        </div>
        <div class="card" id="billResult">
          <span class="muted">Enter item details to calculate the bill.</span>
        </div>
        <div class="no-print">
          <button onclick="saveBill()">Save bill</button>
        </div>`;
    }

    function calculateBill() {
      const pieces = Number($("#itemPieces").value || 0);
      const weight = Number($("#itemWeight").value || 0);
      const purity = Number($("#itemPurity").value || 0);
      const rate = Number($("#billRate").value || data.rate);
      if (!validBillInputs(pieces, weight, purity, rate)) {
        $("#billResult").textContent = "Enter whole, non-negative pieces, a positive weight, purity from 0 to 100, and a positive gold rate.";
        return;
      }
      const pure = weight * purity / 100;
      const amount = (pure + pieces * data.makingPerPiece / rate) * rate;
      $("#billResult").innerHTML = `
        <table>
          <tr><td>Pure gold</td><td class="num">${grams(pure)}</td></tr>
          <tr><td>Making charge</td><td class="num">${money(pieces * data.makingPerPiece)}</td></tr>
          <tr><td><b>Bill amount</b></td><td class="num summary">${money(amount)}</td></tr>
        </table>`;
    }

    function saveBill() {
      const customerIndex = $("#billCustomer").value;
      const pieces = Number($("#itemPieces").value || 0);
      const weight = Number($("#itemWeight").value || 0);
      const purity = Number($("#itemPurity").value || 0);
      const rate = Number($("#billRate").value || data.rate);
      if (customerIndex === "" || !validBillInputs(pieces, weight, purity, rate)) {
        alert("Choose a customer and enter valid pieces, weight, purity, and gold rate.");
        return;
      }
      const pure = weight * purity / 100;
      const amount = (pure + pieces * data.makingPerPiece / rate) * rate;
      data.rate = rate;
      data.bills.unshift({
        number: data.bills.length + 1,
        date: $("#billDate").value,
        customer: data.customers[Number(customerIndex)].name,
        description: $("#itemName").value.trim(),
        pieces,
        weight,
        purity,
        pure,
        amount: Math.round(amount)
      });
      save();
      render();
    }

    function validBillInputs(pieces, weight, purity, rate) {
      return Number.isInteger(pieces) && pieces >= 0 &&
        Number.isFinite(weight) && weight > 0 &&
        Number.isFinite(purity) && purity >= 0 && purity <= 100 &&
        Number.isFinite(rate) && rate > 0;
    }

    function customerPage() {
      const rows = data.customers.map((customer, index) => `
        <tr>
          <td>${escapeHtml(customer.code)}</td>
          <td>${escapeHtml(customer.name)}</td>
          <td>${escapeHtml(customer.phone)}</td>
          <td class="num">${grams(customer.pending || 0)}</td>
          <td><button class="secondary" onclick="removeCustomer(${index})">Delete</button></td>
        </tr>`).join("");
      return `
        <div class="card">
          <div class="row">
            <div><label>Customer code</label><input id="customerCode"></div>
            <div><label>Customer name</label><input id="customerName"></div>
            <div><label>Phone</label><input id="customerPhone"></div>
          </div>
          <button onclick="addCustomer()">Add customer</button>
        </div>
        <div class="card wrap">
          <table>
            <tr><th>Code</th><th>Name</th><th>Phone</th><th class="num">Pending</th><th></th></tr>
            ${rows || `<tr><td colspan="5" class="muted">No customers yet</td></tr>`}
          </table>
        </div>`;
    }

    function addCustomer() {
      const code = $("#customerCode").value.trim();
      const name = $("#customerName").value.trim();
      if (!code || !name) return;
      data.customers.push({ code, name, phone: $("#customerPhone").value.trim(), pending: 0 });
      save();
      render();
    }

    function removeCustomer(index) {
      data.customers.splice(index, 1);
      save();
      render();
    }

    function stockPage() {
      const rows = data.stock.map((item, index) => `
        <tr>
          <td>${escapeHtml(item.code)}</td>
          <td>${escapeHtml(item.description)}</td>
          <td class="num">${item.pieces}</td>
          <td class="num">${grams(item.weight)}</td>
          <td><button class="secondary" onclick="removeStock(${index})">Delete</button></td>
        </tr>`).join("");
      return `
        <div class="card">
          <div class="row">
            <div><label>Item code</label><input id="stockCode"></div>
            <div><label>Description</label><input id="stockDescription"></div>
            <div><label>Pieces</label><input id="stockPieces" type="number"></div>
            <div><label>Weight (g)</label><input id="stockWeight" type="number" step="0.001"></div>
          </div>
          <button onclick="addStock()">Add stock</button>
        </div>
        <div class="card wrap">
          <table>
            <tr><th>Code</th><th>Description</th><th class="num">Pieces</th><th class="num">Weight</th><th></th></tr>
            ${rows || `<tr><td colspan="5" class="muted">No stock items yet</td></tr>`}
          </table>
        </div>`;
    }

    function addStock() {
      const code = $("#stockCode").value.trim();
      const description = $("#stockDescription").value.trim();
      if (!code || !description) return;
      data.stock.push({
        code,
        description,
        pieces: Number($("#stockPieces").value || 0),
        weight: Number($("#stockWeight").value || 0)
      });
      save();
      render();
    }

    function removeStock(index) {
      data.stock.splice(index, 1);
      save();
      render();
    }

    function pendingPage() {
      const rows = data.pending.map((entry, index) => `
        <tr>
          <td>${escapeHtml(entry.name)}</td>
          <td class="num ${entry.balance >= 0 ? "positive" : "negative"}">${grams(entry.balance)}</td>
          <td>${escapeHtml(entry.note)}</td>
          <td><button class="secondary" onclick="removePending(${index})">Delete</button></td>
        </tr>`).join("");
      return `
        <div class="card">
          <div class="row">
            <div><label>Name</label><input id="pendingName"></div>
            <div><label>Balance (g)</label><input id="pendingBalance" type="number" step="0.001"></div>
            <div><label>Note</label><input id="pendingNote"></div>
          </div>
          <button onclick="addPending()">Add pending account</button>
        </div>
        <div class="card wrap">
          <table>
            <tr><th>Name</th><th class="num">Balance</th><th>Note</th><th></th></tr>
            ${rows || `<tr><td colspan="4" class="muted">No pending accounts yet</td></tr>`}
          </table>
        </div>`;
    }

    function addPending() {
      const name = $("#pendingName").value.trim();
      if (!name) return;
      data.pending.push({
        name,
        balance: Number($("#pendingBalance").value || 0),
        note: $("#pendingNote").value.trim()
      });
      save();
      render();
    }

    function removePending(index) {
      data.pending.splice(index, 1);
      save();
      render();
    }

    function reportPage() {
      const billRows = data.bills.map((bill) => `
        <tr>
          <td>${bill.number}</td>
          <td>${escapeHtml(bill.date)}</td>
          <td>${escapeHtml(bill.customer)}</td>
          <td class="num">${grams(bill.pure)}</td>
          <td class="num">${money(bill.amount)}</td>
        </tr>`).join("");
      const stockWeight = data.stock.reduce((sum, item) => sum + Number(item.weight || 0), 0);
      const pendingTotal = data.pending.reduce((sum, item) => sum + Number(item.balance || 0), 0);
      return `
        <div class="card">
          <table>
            <tr><td>Customers</td><td class="num">${data.customers.length}</td></tr>
            <tr><td>Stock weight</td><td class="num">${grams(stockWeight)}</td></tr>
            <tr><td>Pending gold</td><td class="num ${pendingTotal >= 0 ? "positive" : "negative"}">${grams(pendingTotal)}</td></tr>
            <tr><td>Bills</td><td class="num">${data.bills.length}</td></tr>
          </table>
        </div>
        <div class="card wrap">
          <table>
            <tr><th>No.</th><th>Date</th><th>Customer</th><th class="num">Pure</th><th class="num">Amount</th></tr>
            ${billRows || `<tr><td colspan="5" class="muted">No bills yet</td></tr>`}
          </table>
        </div>
        <div class="no-print"><button onclick="window.print()">Print report</button></div>`;
    }

    render();
  </script>
</body>
</html>
