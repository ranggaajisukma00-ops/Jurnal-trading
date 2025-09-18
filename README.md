<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Jurnal Trading</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 min-h-screen flex flex-col items-center p-6">

  <h1 class="text-2xl font-bold mb-6">📊 Jurnal Trading</h1>

  <form id="tradingForm" class="bg-white p-6 rounded-2xl shadow-md w-full max-w-md">
    <!-- Tanggal -->
    <label class="block mb-2 font-medium">Tanggal</label>
    <input type="date" id="tanggal" class="w-full p-2 border rounded mb-4" required>

    <!-- Pair -->
    <label class="block mb-2 font-medium">Jenis Pair</label>
    <select id="pair" class="w-full p-2 border rounded mb-4" required>
      <option value="">-- Pilih Pair --</option>
      <option value="XAUUSD">XAUUSD</option>
      <option value="BTCUSD">BTCUSD</option>
      <option value="GBPJPY">GBPJPY</option>
      <option value="DXY">DXY</option>
    </select>

    <!-- Sesi -->
    <label class="block mb-2 font-medium">Sesi</label>
    <input type="text" id="sesi" class="w-full p-2 border rounded mb-4" placeholder="Contoh: London, New York" required>

    <!-- Saldo Awal -->
    <label class="block mb-2 font-medium">Saldo Awal</label>
    <input type="number" id="saldoAwal" class="w-full p-2 border rounded mb-4" placeholder="Masukkan saldo awal" required>

    <!-- Profit -->
    <label class="block mb-2 font-medium">Hasil Profit Trade</label>
    <input type="number" id="profit" class="w-full p-2 border rounded mb-4" placeholder="Masukkan profit (+) / loss (-)" required>

    <!-- Tombol -->
    <div class="flex gap-2">
      <button type="submit" class="flex-1 bg-blue-600 text-white p-2 rounded-lg hover:bg-blue-700">Simpan</button>
      <button type="button" id="exportBtn" class="flex-1 bg-green-600 text-white p-2 rounded-lg hover:bg-green-700">Export CSV</button>
    </div>
  </form>

  <!-- Tabel Jurnal -->
  <div class="mt-8 w-full max-w-4xl">
    <h2 class="text-xl font-semibold mb-4">📒 Riwayat Jurnal</h2>
    <table id="journalTable" class="w-full border-collapse bg-white shadow-md rounded-xl overflow-hidden">
      <thead class="bg-gray-200 text-left">
        <tr>
          <th class="p-2">Tanggal</th>
          <th class="p-2">Pair</th>
          <th class="p-2">Sesi</th>
          <th class="p-2">Saldo Awal</th>
          <th class="p-2">Profit</th>
          <th class="p-2">Saldo Akhir</th>
          <th class="p-2">% Profit</th>
        </tr>
      </thead>
      <tbody id="journalBody"></tbody>
    </table>
  </div>

  <script>
    const form = document.getElementById("tradingForm");
    const journalBody = document.getElementById("journalBody");
    const exportBtn = document.getElementById("exportBtn");

    form.addEventListener("submit", function(e) {
      e.preventDefault();

      // Ambil input
      const tanggal = document.getElementById("tanggal").value;
      const pair = document.getElementById("pair").value;
      const sesi = document.getElementById("sesi").value;
      const saldoAwal = parseFloat(document.getElementById("saldoAwal").value);
      const profit = parseFloat(document.getElementById("profit").value);

      // Hitung saldo akhir & persentase
      const saldoAkhir = saldoAwal + profit;
      const persentase = ((profit / saldoAwal) * 100).toFixed(2);

      // Tambahkan ke tabel
      const row = `
        <tr class="border-b">
          <td class="p-2">${tanggal}</td>
          <td class="p-2">${pair}</td>
          <td class="p-2">${sesi}</td>
          <td class="p-2">${saldoAwal.toLocaleString()}</td>
          <td class="p-2 ${profit >= 0 ? 'text-green-600' : 'text-red-600'}">${profit.toLocaleString()}</td>
          <td class="p-2 font-semibold">${saldoAkhir.toLocaleString()}</td>
          <td class="p-2 ${persentase >= 0 ? 'text-green-600' : 'text-red-600'}">${persentase}%</td>
        </tr>
      `;
      journalBody.innerHTML += row;

      // Reset form
      form.reset();
    });

    // Export ke CSV
    exportBtn.addEventListener("click", function() {
      let table = document.getElementById("journalTable");
      let rows = Array.from(table.querySelectorAll("tr"));
      let csvContent = rows.map(row => {
        let cols = Array.from(row.querySelectorAll("th, td"));
        return cols.map(col => `"${col.innerText}"`).join(",");
      }).join("\n");

      // Download file CSV
      let blob = new Blob([csvContent], { type: "text/csv;charset=utf-8;" });
      let link = document.createElement("a");
      link.href = URL.createObjectURL(blob);
      link.download = "jurnal_trading.csv";
      link.click();
    });
  </script>

</body>
</html>