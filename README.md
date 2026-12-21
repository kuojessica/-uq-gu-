# -uq-gu-
<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>台日 UQ / GU 價差計算機</title>
  <style>
    :root {
      --uq-red: #e60012;
      --gu-blue: #005bac;
      --bg: #f4f5f7;
      --card: #ffffff;
      --text: #222222;
      --sub: #666666;
      --green: #0a8754;
    }
    * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans TC", sans-serif; }
    body { margin: 0; padding: 14px; background: var(--bg); color: var(--text); padding-bottom: 40px; }
    .container { max-width: 480px; margin: 0 auto; }
    
    header { text-align: center; margin-bottom: 14px; }
    header h1 { font-size: 1.25rem; margin: 0 0 6px 0; }
    .rate-bar {
      display: inline-flex; align-items: center; gap: 6px;
      background: #fff; padding: 6px 12px; border-radius: 20px;
      font-size: 0.85rem; box-shadow: 0 1px 4px rgba(0,0,0,0.06);
    }
    .rate-bar input {
      width: 68px; border: 1px solid #ddd; border-radius: 6px;
      padding: 2px 6px; font-size: 0.9rem; text-align: center; font-weight: bold;
    }

    .card {
      background: var(--card); border-radius: 14px; padding: 16px;
      margin-bottom: 14px; box-shadow: 0 2px 8px rgba(0,0,0,0.05);
    }
    .card-title { font-size: 0.95rem; font-weight: bold; margin: 0 0 12px 0; display: flex; justify-content: space-between; align-items: center; }

    .brand-toggle { display: flex; gap: 8px; margin-bottom: 12px; }
    .brand-btn {
      flex: 1; padding: 8px; border: 2px solid #e0e0e0; border-radius: 10px;
      background: #fff; font-weight: bold; font-size: 0.95rem; cursor: pointer;
    }
    .brand-btn.active.uq { border-color: var(--uq-red); color: var(--uq-red); background: #fff5f5; }
    .brand-btn.active.gu { border-color: var(--gu-blue); color: var(--gu-blue); background: #f0f7ff; }

    label { display: block; font-size: 0.82rem; color: var(--sub); margin-bottom: 4px; }
    input[type="text"], input[type="number"] {
      width: 100%; padding: 10px 12px; border: 1px solid #ddd; border-radius: 10px;
      font-size: 1rem; margin-bottom: 10px; background: #fafafa;
    }
    .row { display: flex; gap: 10px; }
    .row > div { flex: 1; }

    .switch-row {
      display: flex; align-items: center; justify-content: space-between;
      background: #f8f9fa; padding: 8px 12px; border-radius: 10px; margin-bottom: 12px; font-size: 0.85rem;
    }

    .result-box {
      background: #f0fdf4; border: 1px solid #bbf7d0; border-radius: 12px;
      padding: 12px; text-align: center; margin-bottom: 12px;
    }
    .result-main { font-size: 1.3rem; font-weight: bold; color: var(--green); }
    .result-sub { font-size: 0.85rem; color: #333; margin-top: 4px; }

    .btn-primary {
      width: 100%; padding: 12px; border: none; border-radius: 10px;
      background: #222; color: #fff; font-size: 0.95rem; font-weight: bold; cursor: pointer;
    }
    .quick-links { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 8px; }
    .link-btn {
      display: block; text-align: center; padding: 8px; border-radius: 8px;
      text-decoration: none; font-size: 0.8rem; font-weight: bold; border: 1px solid #ddd; color: #333; background: #fff;
    }
    .link-btn.uq { border-color: #f3c4c7; color: var(--uq-red); }
    .link-btn.gu { border-color: #bfd7ed; color: var(--gu-blue); }

    .saved-item {
      border-bottom: 1px solid #eee; padding: 10px 0; display: flex; justify-content: space-between; align-items: center;
    }
    .saved-item:last-child { border-bottom: none; }
    .tag {
      display: inline-block; padding: 2px 6px; border-radius: 4px; font-size: 0.72rem; font-weight: bold; color: #fff; margin-right: 4px;
    }
    .tag.uq { background: var(--uq-red); }
    .tag.gu { background: var(--gu-blue); }
    .del-btn { background: none; border: none; color: #999; font-size: 1.1rem; padding: 4px 8px; cursor: pointer; }
  </style>
</head>
<body>

<div class="container">
  <header>
    <h1>台日 UQ / GU 價差計算機</h1>
    <div class="rate-bar">
      <span>1 JPY ≈</span>
      <input type="number" id="rateInput" step="0.0001" value="0.2043">
      <span>TWD</span>
      <span id="rateStatus" style="font-size:0.75rem; color:#888;">(更新中)</span>
    </div>
  </header>

  <div class="card">
    <div class="brand-toggle">
      <button class="brand-btn uq active" id="btnUQ" onclick="setBrand('UQ')">UNIQLO</button>
      <button class="brand-btn gu" id="btnGU" onclick="setBrand('GU')">GU</button>
    </div>

    <label>商品名稱（選填）</label>
    <input type="text" id="itemName" placeholder="例如：發熱衣 / 寬褲 / 刷毛外套">

    <div class="row">
      <div>
        <label>台灣價格 (TWD)</label>
        <input type="number" id="twPrice" placeholder="例: 990" inputmode="numeric">
      </div>
      <div>
        <label>日本價格 (JPY)</label>
        <input type="number" id="jpPrice" placeholder="例: 2990" inputmode="numeric">
      </div>
    </div>

    <div class="switch-row">
      <span>日本價格以「免稅 (÷1.1)」計算</span>
      <input type="checkbox" id="taxFree" checked style="width:20px; height:20px; margin:0;">
    </div>

    <div class="result-box" id="resultBox">
      <div class="result-main" id="diffMain">輸入價格自動計算</div>
      <div class="result-sub" id="diffSub">日本折合台幣：-- 元</div>
    </div>

    <button class="btn-primary" onclick="saveItem()">+ 加入比價清單</button>
  </div>

  <div class="card">
    <div class="card-title">官網快速查價（支援輸入 6 碼貨號）</div>
    <input type="text" id="skuCode" placeholder="輸入 6 碼貨號（如 470010，留空則開首頁）" inputmode="numeric">
    <div class="quick-links">
      <a href="#" class="link-btn uq" onclick="openOfficial('UQ','TW'); return false;">台灣 UNIQLO</a>
      <a href="#" class="link-btn uq" onclick="openOfficial('UQ','JP'); return false;">日本 UNIQLO</a>
      <a href="#" class="link-btn gu" onclick="openOfficial('GU','TW'); return false;">台灣 GU</a>
      <a href="#" class="link-btn gu" onclick="openOfficial('GU','JP'); return false;">日本 GU</a>
    </div>
  </div>

  <div class="card">
    <div class="card-title">
      <span>我的比價清單</span>
      <span id="itemCount" style="font-size:0.8rem; color:#888;">0 項</span>
    </div>
    <div id="savedList">
      <p style="text-align:center; color:#999; font-size:0.85rem; margin:8px 0;">尚無紀錄</p>
    </div>
  </div>
</div>

<script>
  let currentBrand = 'UQ';
  let savedItems = JSON.parse(localStorage.getItem('uqgu_list') || '[]');

  // 自動抓取即時匯率，失敗則使用預設 0.2043
  fetch('https://open.er-api.com/v6/latest/JPY')
    .then(res => res.json())
    .then(data => {
      if (data && data.rates && data.rates.TWD) {
        document.getElementById('rateInput').value = data.rates.TWD.toFixed(4);
        document.getElementById('rateStatus').textContent = '(即時)';
        calculate();
      }
    })
    .catch(() => {
      document.getElementById('rateStatus').textContent = '(參考值)';
    });

  function setBrand(b) {
    currentBrand = b;
    document.getElementById('btnUQ').classList.toggle('active', b === 'UQ');
    document.getElementById('btnGU').classList.toggle('active', b === 'GU');
  }

  function calculate() {
    const rate = parseFloat(document.getElementById('rateInput').value) || 0.2043;
    const tw = parseFloat(document.getElementById('twPrice').value);
    const jp = parseFloat(document.getElementById('jpPrice').value);
    const taxFree = document.getElementById('taxFree').checked;

    const mainEl = document.getElementById('diffMain');
    const subEl = document.getElementById('diffSub');

    if (isNaN(jp) || jp <= 0) {
      mainEl.textContent = '輸入價格自動計算';
      subEl.textContent = '日本折合台幣：-- 元';
      return;
    }

    const effectiveJp = taxFree ? (jp / 1.1) : jp;
    const jpInTwd = Math.round(effectiveJp * rate);

    if (isNaN(tw) || tw <= 0) {
      mainEl.textContent = `日本約 NT$ ${jpInTwd}`;
      subEl.textContent = taxFree ? '（已扣除 10% 消費稅估算）' : '（含稅價估算）';
      return;
    }

    const diff = tw - jpInTwd;
    const discount = (jpInTwd / tw * 10).toFixed(1);

    if (diff > 0) {
      mainEl.style.color = '#0a8754';
      mainEl.textContent = `日本省 NT$ ${diff} (${discount}折)`;
    } else if (diff < 0) {
      mainEl.style.color = '#d93025';
      mainEl.textContent = `台灣較便宜 NT$ ${Math.abs(diff)}`;
    } else {
      mainEl.style.color = '#333';
      mainEl.textContent = '台日價格相同';
    }
    subEl.textContent = `日本約 NT$ ${jpInTwd} vs 台灣 NT$ ${tw}`;
  }

  function openOfficial(brand, region) {
    const sku = document.getElementById('skuCode').value.trim();
    let url = '';
    if (brand === 'UQ' && region === 'TW') {
      url = sku ? `https://www.uniqlo.com/tw/zh_TW/search.html?q=${encodeURIComponent(sku)}` : 'https://www.uniqlo.com/tw/zh_TW/';
    } else if (brand === 'UQ' && region === 'JP') {
      url = sku ? `https://www.uniqlo.com/jp/ja/search?q=${encodeURIComponent(sku)}` : 'https://www.uniqlo.com/jp/ja/';
    } else if (brand === 'GU' && region === 'TW') {
      url = sku ? `https://www.gu-global.com/tw/zh_TW/search.html?q=${encodeURIComponent(sku)}` : 'https://www.gu-global.com/tw/zh_TW/';
    } else {
      url = sku ? `https://www.gu-global.com/jp/ja/search?q=${encodeURIComponent(sku)}` : 'https://www.gu-global.com/jp/ja/';
    }
    window.open(url, '_blank');
  }

  function saveItem() {
    const tw = parseFloat(document.getElementById('twPrice').value);
    const jp = parseFloat(document.getElementById('jpPrice').value);
    if (isNaN(tw) || isNaN(jp)) {
      alert('請先輸入台灣與日本價格');
      return;
    }
    const name = document.getElementById('itemName').value.trim() || '未命名商品';
    const rate = parseFloat(document.getElementById('rateInput').value) || 0.2043;
    const taxFree = document.getElementById('taxFree').checked;
    const jpInTwd = Math.round((taxFree ? jp / 1.1 : jp) * rate);

    savedItems.unshift({
      id: Date.now(),
      brand: currentBrand,
      name,
      tw,
      jp,
      jpInTwd,
      diff: tw - jpInTwd
    });
    localStorage.setItem('uqgu_list', JSON.stringify(savedItems));
    renderList();
    document.getElementById('itemName').value = '';
  }

  function deleteItem(id) {
    savedItems = savedItems.filter(item => item.id !== id);
    localStorage.setItem('uqgu_list', JSON.stringify(savedItems));
    renderList();
  }

  function renderList() {
    const listEl = document.getElementById('savedList');
    document.getElementById('itemCount').textContent = `${savedItems.length} 項`;
    if (savedItems.length === 0) {
      listEl.innerHTML = '<p style="text-align:center; color:#999; font-size:0.85rem; margin:8px 0;">尚無紀錄</p>';
      return;
    }
    listEl.innerHTML = savedItems.map(item => `
      <div class="saved-item">
        <div>
          <span class="tag ${item.brand === 'UQ' ? 'uq' : 'gu'}">${item.brand}</span>
          <strong>${item.name}</strong>
          <div style="font-size:0.8rem; color:#666; margin-top:2px;">
            台 NT$${item.tw} / 日 ¥${item.jp} (約 NT$${item.jpInTwd})
          </div>
        </div>
        <div style="display:flex; align-items:center;">
          <span style="font-weight:bold; font-size:0.9rem; color:${item.diff > 0 ? '#0a8754' : '#d93025'};">
            ${item.diff > 0 ? '省' + item.diff : '貴' + Math.abs(item.diff)}
          </span>
          <button class="del-btn" onclick="deleteItem(${item.id})">×</button>
        </div>
      </div>
    `).join('');
  }

  ['rateInput', 'twPrice', 'jpPrice', 'taxFree'].forEach(id => {
    document.getElementById(id).addEventListener('input', calculate);
    document.getElementById(id).addEventListener('change', calculate);
  });

  renderList();
</script>
</body>
</html>
