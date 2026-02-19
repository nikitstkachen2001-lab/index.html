<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Калькулятор цен</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<style>
body{margin:0;background:#fff;color:#333;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,sans-serif;display:flex;flex-direction:column;align-items:center;justify-content:center;min-height:100vh;padding:20px;box-sizing:border-box;}
#cup{max-width:80vw;max-height:50vh;}
.controls{display:flex;flex-direction:column;align-items:center;gap:15px;width:100%;max-width:300px;}
select,input,button{width:100%;padding:12px;border:none;background:rgba(218,165,32,0.1);color:#B8860B;font-size:16px;font-family:'Courier New',monospace;border-radius:8px;box-sizing:border-box;}
input{text-align:center;}
button{background:#DAA520;color:#fff;font-weight:bold;cursor:pointer;transition:background 0.2s;}
button:hover{background:#FFD700;}
button:active{transform:scale(0.98);}
#qrcode{margin-top:20px;}
#download{display:none;}
</style>
</head>
<body>
<svg id="cup" viewBox="0 0 200 400" width="300" height="450">
<defs>
<linearGradient id="cupGrad" x1="0%" y1="0%" x2="0%" y2="100%">
<stop offset="0%" stop-color="#FFD700"/>
<stop offset="60%" stop-color="#DAA520"/>
<stop offset="100%" stop-color="#B8860B"/>
</linearGradient>
<linearGradient id="screenGrad" x1="0%" y1="0%" x2="100%" y2="100%">
<stop offset="0%" stop-color="#111"/>
<stop offset="100%" stop-color="#333"/>
</linearGradient>
</defs>
<ellipse cx="100" cy="410" rx="80" ry="10" fill="#000" opacity="0.2"/>
<path d="M60 320 L140 320 L155 120 L45 120 Z" fill="url(#cupGrad)" stroke="#A67C00" stroke-width="3" stroke-linejoin="round"/>
<path d="M60 320 Q100 305 140 320" fill="none" stroke="#FFD700" stroke-width="6" stroke-linecap="round"/>
<path d="M145 250 Q170 265 155 290" fill="none" stroke="url(#cupGrad)" stroke-width="12" stroke-linecap="round" stroke-linejoin="round"/>
<path d="M155 290

<path d="M155 290 Q180 260 170 230" fill="none" stroke="url(#cupGrad)" stroke-width="12" stroke-linecap="round"/>
<rect x="45" y="115" width="110" height="15" rx="8" fill="#FFD700" stroke="#A67C00" stroke-width="4"/>
<!-- экран калькулятора на стаканчике -->
<rect x="62" y="145" width="76" height="105" rx="4" fill="#0a0a0a"/>
<text id="display" x="100" y="175" text-anchor="middle" fill="#00ff9d" font-family="'Courier New',monospace" font-size="18" font-weight="bold">0.00</text>
</svg>

<div class="controls">
  <input id="volume" type="number" value="330" placeholder="Объём мл">
  <input id="qty" type="number" value="100" placeholder="Кол-во стаканчиков">
  <select id="type"><option value="1">Картон золото</option><option value="1.2">Премиум</option></select>
  <button onclick="calcPrice()">РАССЧИТАТЬ</button>
  <div id="result" style="font-size:22px;color:#B8860B;font-weight:bold;margin:10px 0;">Цена: 0.00 грн</div>
  <button onclick="genSticker()">ГЕНЕРИРОВАТЬ НАКЛЕЙКУ</button>
</div>

<div id="qrcode"></div>
<button id="download" onclick="downloadPNG()">СКАЧАТЬ ДЛЯ ПЕЧАТИ</button>

<script src="https://telegram.org/js/telegram-web-app.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script src="https://html2canvas.hertzen.com/dist/html2canvas.min.js"></script>
<script>
Telegram.WebApp.expand(); Telegram.WebApp.ready();
let price = 0;

function calcPrice() {
  const vol = +document.getElementById('volume').value || 330;
  const qty = +document.getElementById('qty').value || 100;
  const mult = +document.getElementById('type').value;
  // ТВОЙ АЛГОРИТМ ЦЕН (замени цифры на свои):
  price = (5 + vol*0.028 + qty*0.07) * mult * 1.15; // база + объём + кол-во + наценка
  document.getElementById('result').textContent = `Цена: ${price.toFixed(2)} грн`;
  document.getElementById('display').textContent = price.toFixed(0);
}

function genSticker() {
  calcPrice();
  const qr = new QRCode("qrcode", {text: `Цена ${price.toFixed(2)} грн\n${document.getElementById('volume').value}мл`, width:180, height:180});
}

function downloadPNG() {
  html2canvas(document.getElementById('cup')).then(canvas => {
    const link = document.createElement('a');
    link.download = 'наклейка_золотой_стаканчик.png';
    link.href = canvas.toDataURL('image/png');
    link.click();
  });
}
</script>
</body>
</html>
