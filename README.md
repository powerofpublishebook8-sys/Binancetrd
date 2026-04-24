<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Pro Crypto Dashboard</title>

<script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #0b0e11;
  color: #eaecef;
}

/* Topbar */
.topbar {
  height: 60px;
  background: #11161c;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
}
.logo {
  color: #f0b90b;
  font-weight: bold;
  font-size: 20px;
}

/* Layout */
.container {
  display: grid;
  grid-template-columns: 250px 1fr 300px;
  height: calc(100vh - 60px);
}

/* Sidebar */
.sidebar {
  background: #11161c;
  padding: 20px;
}
.sidebar a {
  display: block;
  margin: 15px 0;
  color: #848e9c;
  text-decoration: none;
}
.sidebar a:hover {
  color: white;
}

/* Center (chart area) */
.center {
  padding: 20px;
}
.chart-box {
  background: #161a1e;
  padding: 15px;
  border-radius: 10px;
}

/* Right panel */
.right {
  background: #11161c;
  padding: 15px;
}

/* Cards */
.card {
  background: #161a1e;
  padding: 15px;
  border-radius: 10px;
  margin-bottom: 15px;
}

/* Table */
table {
  width: 100%;
  font-size: 12px;
}
td {
  padding: 4px;
}

/* Buy/Sell */
.trade-box input {
  width: 100%;
  padding: 8px;
  margin: 5px 0;
  background: #0b0e11;
  border: 1px solid #333;
  color: white;
}
.buy {
  background: #0ecb81;
  border: none;
  padding: 10px;
  width: 100%;
}
.sell {
  background: #f6465d;
  border: none;
  padding: 10px;
  width: 100%;
}

button {
  cursor: pointer;
}
</style>
</head>

<body>

<div class="topbar">
  <div class="logo">MyExchange</div>
  <button onclick="logout()">Logout</button>
</div>

<div class="container">

  <!-- Sidebar -->
  <div class="sidebar">
    <a href="#">Dashboard</a>
    <a href="#">Markets</a>
    <a href="#">Portfolio</a>
    <a href="#">Settings</a>
  </div>

  <!-- Center -->
  <div class="center">
    <div class="chart-box">
      <h3>BTC/USDT</h3>
      <canvas id="chart"></canvas>
    </div>
  </div>

  <!-- Right -->
  <div class="right">

    <!-- Market Prices -->
    <div class="card">
      <h4>Prices</h4>
      <p>BTC: <span id="btc">...</span></p>
      <p>ETH: <span id="eth">...</span></p>
    </div>

    <!-- Order Book -->
    <div class="card">
      <h4>Order Book</h4>
      <table>
        <tr><td>Price</td><td>Amount</td></tr>
        <tr><td>67000</td><td>0.5</td></tr>
        <tr><td>66950</td><td>0.8</td></tr>
        <tr><td>66900</td><td>1.2</td></tr>
      </table>
    </div>

    <!-- Trade Box -->
    <div class="card trade-box">
      <h4>Trade</h4>
      <input placeholder="Amount">
      <button class="buy">Buy</button>
      <button class="sell">Sell</button>
    </div>

  </div>

</div>

<script>
/* Firebase */
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  appId: "YOUR_APP_ID"
};

firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();

auth.onAuthStateChanged(user => {
  if (!user) window.location.href = "auth.html";
});

function logout() {
  auth.signOut().then(() => {
    window.location.href = "auth.html";
  });
}

/* Prices */
async function loadPrices() {
  const res = await fetch(
    "https://api.coingecko.com/api/v3/simple/price?ids=bitcoin,ethereum&vs_currencies=usd"
  );
  const data = await res.json();

  document.getElementById("btc").innerText = "$" + data.bitcoin.usd;
  document.getElementById("eth").innerText = "$" + data.ethereum.usd;
}

loadPrices();
setInterval(loadPrices, 60000);

/* Chart */
const ctx = document.getElementById('chart');
new Chart(ctx, {
  type: 'line',
  data: {
    labels: ["1","2","3","4","5","6","7"],
    datasets: [{
      label: "BTC Price",
      data: [65000, 66000, 65500, 67000, 66500, 68000, 69000],
      borderWidth: 2
    }]
  }
});
</script>

</body>
</html>
