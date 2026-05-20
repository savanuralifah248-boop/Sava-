<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes, shrink-to-fit=no">
  <title>Sava • Catatan Keuangan Jajan</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: linear-gradient(145deg, #f9f3e8 0%, #ffe9d4 100%);
      font-family: 'Segoe UI', 'Quicksand', system-ui, -apple-system, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 20px;
    }

    .app-container {
      max-width: 500px;
      width: 100%;
      background: rgba(255, 248, 240, 0.8);
      backdrop-filter: blur(20px);
      background: #fffaf2;
      border-radius: 48px 48px 36px 36px;
      box-shadow: 0 30px 50px rgba(160, 100, 60, 0.15), 0 10px 20px rgba(0,0,0,0.05);
      padding: 28px 20px 32px;
      border: 1px solid rgba(255, 215, 170, 0.7);
      transition: all 0.2s ease;
    }

    /* Header & Nama Aplikasi */
    .sava-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 20px;
      padding: 0 8px;
    }

    .sava-title {
      display: flex;
      align-items: baseline;
      gap: 8px;
      cursor: pointer;
      user-select: none;
      transition: transform 0.2s ease;
      background: transparent;
      border: none;
      font-family: inherit;
    }

    .sava-title:active {
      transform: scale(0.96);
    }

    .sava-icon {
      font-size: 2.4rem;
      filter: drop-shadow(0 4px 6px rgba(255, 180, 100, 0.5));
    }

    .sava-name {
      font-size: 2.2rem;
      font-weight: 700;
      letter-spacing: 1px;
      background: linear-gradient(135deg, #c97e4b, #a1582b);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      text-shadow: 2px 2px 10px rgba(200, 130, 70, 0.2);
    }

    .saldo-ring {
      background: #fbe9d7;
      padding: 10px 16px;
      border-radius: 100px;
      box-shadow: inset 0 1px 5px rgba(0,0,0,0.03);
      font-weight: 600;
      color: #6b4a2c;
      display: flex;
      align-items: center;
      gap: 6px;
      font-size: 0.95rem;
      border: 1px solid #f7d5b0;
    }

    .saldo-amount {
      background: white;
      padding: 4px 12px;
      border-radius: 30px;
      font-weight: 700;
      color: #4b6b3e;
      box-shadow: 0 2px 8px rgba(150, 100, 50, 0.1);
    }

    /* Menu Grid */
    .menu-label {
      font-size: 1rem;
      font-weight: 600;
      color: #b0764a;
      margin: 12px 0 10px 8px;
      letter-spacing: 0.4px;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
      margin-bottom: 24px;
    }

    .menu-card {
      background: white;
      border-radius: 28px;
      padding: 18px 8px 14px;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      box-shadow: 0 8px 18px rgba(170, 110, 40, 0.08);
      transition: all 0.2s ease;
      border: 1px solid #ffe0c0;
      cursor: pointer;
      background: #fffbf5;
      position: relative;
      overflow: hidden;
    }

    .menu-card:active {
      transform: scale(0.95);
      background: #fff5e9;
      box-shadow: 0 4px 12px rgba(200, 120, 40, 0.2);
      border-color: #ecbc8b;
    }

    .menu-emoji {
      font-size: 2.8rem;
      margin-bottom: 6px;
      filter: drop-shadow(0 6px 8px rgba(0,0,0,0.1));
    }

    .menu-name {
      font-weight: 700;
      font-size: 1.1rem;
      color: #4d3822;
      margin: 4px 0 8px;
    }

    .menu-price {
      background: #f1e0cc;
      color: #5c3b1f;
      padding: 5px 18px;
      border-radius: 30px;
      font-weight: 700;
      font-size: 0.9rem;
      letter-spacing: 0.3px;
      margin-top: 4px;
    }

    /* Riwayat transaksi */
    .history-section {
      background: #fff6ed;
      border-radius: 32px;
      padding: 16px 16px 12px;
      margin: 8px 0 18px;
      border: 1px solid #fad9b5;
    }

    .history-title {
      font-weight: 700;
      color: #7b583a;
      display: flex;
      justify-content: space-between;
      font-size: 0.95rem;
      margin-bottom: 10px;
    }

    .transaction-list {
      list-style: none;
      max-height: 170px;
      overflow-y: auto;
      padding-right: 4px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .transaction-item {
      background: white;
      border-radius: 20px;
      padding: 10px 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.9rem;
      box-shadow: 0 2px 6px rgba(0,0,0,0.02);
      border-left: 5px solid #e5b584;
    }

    .item-detail {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .item-emoji {
      font-size: 1.4rem;
    }

    .item-info {
      display: flex;
      flex-direction: column;
    }

    .item-name {
      font-weight: 700;
      color: #4b3621;
    }

    .item-time {
      font-size: 0.7rem;
      color: #b5926c;
    }

    .item-price {
      font-weight: 700;
      color: #b45f2a;
    }

    .empty-message {
      color: #ccaa88;
      text-align: center;
      font-style: italic;
      padding: 16px;
      font-size: 0.9rem;
    }

    .reset-area {
      display: flex;
      justify-content: flex-end;
    }

    .reset-btn {
      background: none;
      border: 1px solid #e7c7a0;
      background: #fff6ee;
      padding: 8px 18px;
      border-radius: 30px;
      font-weight: 600;
      color: #8b6642;
      cursor: pointer;
      font-size: 0.8rem;
      transition: 0.2s;
      display: flex;
      align-items: center;
      gap: 4px;
    }

    .reset-btn:active {
      background: #ffddd0;
      border-color: #cc9e7a;
    }

    .footer-note {
      text-align: center;
      margin-top: 14px;
      color: #d8b188;
      font-weight: 500;
      font-size: 0.75rem;
    }

    button {
      background: transparent;
      border: none;
      font-family: inherit;
    }
  </style>
</head>
<body>
<div class="app-container">
  <!-- Header dengan nama aplikasi Sava yang bisa diklik -->
  <div class="sava-header">
    <button class="sava-title" id="savaClickable" aria-label="Sava App Title">
      <span class="sava-icon">✨</span>
      <span class="sava-name">Sava</span>
    </button>
    <div class="saldo-ring">
      <span>💰 Saldo</span>
      <span class="saldo-amount" id="saldoDisplay">Rp50.000</span>
    </div>
  </div>

  <div class="menu-label">
    <span>✨ Pilih Jajan Favorit</span>
  </div>

  <!-- Menu grid dengan item yang bisa diklik -->
  <div class="menu-grid">
    <div class="menu-card" data-menu="dimsum" data-price="18000" data-emoji="🥟">
      <span class="menu-emoji">🥟🔥</span>
      <span class="menu-name">Dimsum Bakar</span>
      <span class="menu-price">Rp18.000</span>
    </div>
    <div class="menu-card" data-menu="shihlin" data-price="22000" data-emoji="🍗">
      <span class="menu-emoji">🍗✨</span>
      <span class="menu-name">Shihlin</span>
      <span class="menu-price">Rp22.000</span>
    </div>
    <div class="menu-card" data-menu="takoyaki" data-price="16000" data-emoji="🐙">
      <span class="menu-emoji">🐙🔴</span>
      <span class="menu-name">Takoyaki</span>
      <span class="menu-price">Rp16.000</span>
    </div>
    <div class="menu-card" data-menu="matcha" data-price="20000" data-emoji="🍵">
      <span class="menu-emoji">🍵💚</span>
      <span class="menu-name">Es Matcha</span>
      <span class="menu-price">Rp20.000</span>
    </div>
  </div>

  <!-- Riwayat pembelian -->
  <div class="history-section">
    <div class="history-title">
      <span>📋 Riwayat Jajan</span>
      <span id="totalTransaksi">0 item</span>
    </div>
    <ul class="transaction-list" id="transactionList">
      <li class="empty-message">🌸 Belum ada transaksi. Klik menu di atas ya!</li>
    </ul>
  </div>

  <div class="reset-area">
    <button class="reset-btn" id="resetButton">
      <span>🔄</span> Reset Saldo
    </button>
  </div>
  <div class="footer-note">
    ✨ Sava · catatan jajan ajaib ✨
  </div>
</div>

<script>
  (function() {
    // Data state
    let saldo = 50000;
    const SALDO_AWAL = 50000;
    
    // Harga sesuai menu
    const menuPrices = {
      dimsum: 18000,
      shihlin: 22000,
      takoyaki: 16000,
      matcha: 20000
    };

    const menuEmoji = {
      dimsum: "🥟",
      shihlin: "🍗",
      takoyaki: "🐙",
      matcha: "🍵"
    };

    const menuDisplayName = {
      dimsum: "Dimsum Bakar",
      shihlin: "Shihlin",
      takoyaki: "Takoyaki",
      matcha: "Es Matcha"
    };

    // Transaksi array
    let transactions = [];

    // DOM Elements
    const saldoDisplay = document.getElementById('saldoDisplay');
    const transactionList = document.getElementById('transactionList');
    const totalTransaksiSpan = document.getElementById('totalTransaksi');
    const savaTitleBtn = document.getElementById('savaClickable');
    const resetBtn = document.getElementById('resetButton');
    const menuCards = document.querySelectorAll('.menu-card');

    // Fungsi format rupiah
    function formatRupiah(angka) {
      return 'Rp' + angka.toLocaleString('id-ID');
    }

    // Update UI saldo
    function updateSaldoUI() {
      saldoDisplay.textContent = formatRupiah(saldo);
    }

    // Generate waktu singkat
    function getCurrentTime() {
      const now = new Date();
      const hours = String(now.getHours()).padStart(2,'0');
      const minutes = String(now.getMinutes()).padStart(2,'0');
      return `${hours}:${minutes}`;
    }

    // Render transaksi ke list
    function renderTransactions() {
      transactionList.innerHTML = '';
      
      if (transactions.length === 0) {
        transactionList.innerHTML = '<li class="empty-message">🌸 Belum ada transaksi. Klik menu di atas ya!</li>';
        totalTransaksiSpan.textContent = '0 item';
        return;
      }

      // Tampilkan dari terbaru ke lama (paling atas terbaru)
      const reversed = [...transactions].reverse();
      
      reversed.forEach(trans => {
        const li = document.createElement('li');
        li.className = 'transaction-item';
        
        const emoji = menuEmoji[trans.menu] || '🍽️';
        const name = menuDisplayName[trans.menu] || trans.menu;
        
        li.innerHTML = `
          <div class="item-detail">
            <span class="item-emoji">${emoji}</span>
            <div class="item-info">
              <span class="item-name">${name}</span>
              <span class="item-time">${trans.time}</span>
            </div>
          </div>
          <span class="item-price">-${formatRupiah(trans.price)}</span>
        `;
        transactionList.appendChild(li);
      });

      totalTransaksiSpan.textContent = `${transactions.length} item`;
    }

    // Fungsi tambah transaksi
    function addTransaction(menuKey) {
      const price = menuPrices[menuKey];
      if (!price) return;

      // Cek saldo mencukupi
      if (saldo < price) {
        alert('💸 Saldo tidak cukup untuk membeli ' + menuDisplayName[menuKey] + '! Silakan isi ulang atau reset saldo.');
        return;
      }

      // Kurangi saldo
      saldo -= price;
      
      // Catat transaksi
      const newTransaction = {
        menu: menuKey,
        price: price,
        time: getCurrentTime()
      };
      
      transactions.push(newTransaction);
      
      // Update UI
      updateSaldoUI();
      renderTransactions();
    }

    // Reset saldo ke awal dan hapus transaksi
    function resetSaldoDanTransaksi() {
      if (transactions.length === 0 && saldo === SALDO_AWAL) {
        alert('✨ Saldo masih utuh dan belum ada transaksi, Sava tetap aman!');
        return;
      }
      
      const konfirmasi = confirm('🔄 Reset saldo ke Rp50.000 dan hapus semua riwayat jajan?');
      if (konfirmasi) {
        saldo = SALDO_AWAL;
        transactions = [];
        updateSaldoUI();
        renderTransactions();
      }
    }

    // Event ketika nama Sava diklik
    function onSavaClick() {
      alert('✨ Sava - Pencatat Keuangan Jajan Ajaib!\n\nDimsum Bakar • Shihlin • Takoyaki • Es Matcha\nKelola jajanmu dengan praktis ✨');
    }

    // Attach event listeners ke menu cards
    menuCards.forEach(card => {
      card.addEventListener('click', function(e) {
        const menu = this.dataset.menu;
        if (menu) {
          addTransaction(menu);
        }
      });
    });

    // Event tombol reset
    resetBtn.addEventListener('click', resetSaldoDanTransaksi);

    // Event klik pada Sava title
    savaTitleBtn.addEventListener('click', onSavaClick);

    // Inisialisasi tampilan
    updateSaldoUI();
    renderTransactions();
  })();
</script>
</body>
</html>

