<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>自動車部品検索 雛形</title>
<style>
  body { font-family: system-ui, sans-serif; max-width: 720px; margin: 24px auto; padding: 0 16px; }
  h1 { font-size: 22px; }
  .card { border: 1px solid #ddd; border-radius: 12px; padding: 16px; margin-bottom: 16px; }
  label { display: block; font-weight: 600; margin: 12px 0 6px; }
  input, select, button { font-size: 16px; padding: 10px; border-radius: 8px; border: 1px solid #bbb; width: 100%; box-sizing: border-box; }
  .row { display: flex; gap: 8px; align-items: center; }
  .row input { flex: 1; }
  .row button { width: auto; white-space: nowrap; }
  .mic-on { background: #d32f2f; color: #fff; border-color: #d32f2f; }
  .hint { color: #666; font-size: 13px; margin-top: 6px; }
  .result { margin-top: 12px; padding: 12px; background: #f6f8fa; border-radius: 8px; white-space: pre-wrap; }
  .error { color: #b00020; font-size: 14px; }
</style>
</head>
<body>

<h1>自動車部品検索</h1>

<div class="card">
  <h2>1. 車両情報</h2>

  <label for="vin">車体番号（VIN・シャシー番号）</label>
  <div class="row">
    <input id="vin" placeholder="例：MXWH60-1234567" autocomplete="off">
    <button id="vinMic" type="button">🎤 音声入力</button>
  </div>
  <div class="hint">車検証または車体の刻印番号を、そのまま読み上げてください。</div>

  <label for="modelType">類別型式</label>
  <div class="row">
    <input id="modelType" placeholder="例：6AA-ZWR90W" autocomplete="off">
    <button id="typeMic" type="button">🎤 音声入力</button>
  </div>
  <div class="hint">車検証の「型式」欄、または型式指定番号・類別区分番号から確認できます。</div>

  <label for="part">部品名・不具合</label>
  <div class="row">
    <input id="part" placeholder="例：フロントブレーキパッド、バッテリー、エアコンコンプレッサー" autocomplete="off">
    <button id="partMic" type="button">🎤 音声入力</button>
  </div>

  <button id="search" type="button" style="margin-top:16px;">部品を検索</button>
  <button id="clear" type="button" style="margin-top:8px;">入力をクリア</button>
</div>

<div class="card">
  <h2>2. 検索結果</h2>
  <div id="status" class="hint">車体番号・類別型式・部品名を入力してください。</div>
  <div id="result" class="result" hidden></div>
</div>

<script>
const fields = {
  vin: document.getElementById('vin'),
  modelType: document.getElementById('modelType'),
  part: document.getElementById('part')
};

const SpeechRecognition =
  window.SpeechRecognition || window.webkitSpeechRecognition;

if (!SpeechRecognition) {
  document.querySelectorAll('button[id$="Mic"]').forEach(btn => {
    btn.disabled = true;
    btn.textContent = '音声入力非対応';
  });
  document.getElementById('status').textContent =
    'このブラウザは音声入力に対応していません。Chrome または Edge をご利用ください。';
}

function startVoice(fieldId, buttonId) {
  const field = fields[fieldId];
  const button = document.getElementById(buttonId);
  const recognition = new SpeechRecognition();

  recognition.lang = 'ja-JP';
  recognition.interimResults = false;
  recognition.maxAlternatives = 1;

  button.classList.add('mic-on');
  button.textContent = '🎧 聞き取り中…';
  document.getElementById('status').textContent = '話してください…';

  recognition.onresult = (event) => {
    const text = event.results[0][0].transcript.trim();
    field.value = normalize(fieldId, text);
    document.getElementById('status').textContent = '音声入力を受け付けました。';
  };

  recognition.onerror = (event) => {
    document.getElementById('status').textContent =
      '音声認識エラー：' + event.error + '。マイク権限とネットワーク接続を確認してください。';
  };

  recognition.onend = () => {
    button.classList.remove('mic-on');
    button.textContent = '🎤 音声入力';
  };

  recognition.start();
}

// 音声認識で混ざりやすい表記を、部品検索向けに整形します
function normalize(fieldId, text) {
  let value = text.replace(/\s+/g, '');

  if (fieldId === 'vin' || fieldId === 'modelType') {
    value = value
      .replace(/[ー―‐–]/g, '-')
      .replace(/[Ａ-Ｚａ-ｚ]/g, ch => String.fromCharCode(ch.charCodeAt(0) - 0xFEE0))
      .replace(/[０-９]/g, ch => String.fromCharCode(ch.charCodeAt(0) - 0xFEE0))
      .toUpperCase();
  }

  return value;
}

document.getElementById('vinMic').onclick = () => startVoice('vin', 'vinMic');
document.getElementById('typeMic').onclick = () => startVoice('modelType', 'typeMic');
document.getElementById('partMic').onclick = () => startVoice('part', 'partMic');

document.getElementById('search').onclick = () => {
  const vin = fields.vin.value.trim();
  const modelType = fields.modelType.value.trim();
  const part = fields.part.value.trim();
  const result = document.getElementById('result');

  if (!vin && !modelType) {
    document.getElementById('status').textContent = '車体番号または類別型式を入力してください。';
    return;
  }

  // ここを実際の部品データベース／見積APIに置き換えます
  const query = new URLSearchParams({
    vin,
    modelType,
    part
  });

  result.hidden = false;
  result.textContent =
    `検索条件\n` +
    `・車体番号: ${vin || '未入力'}\n` +
    `・類別型式: ${modelType || '未入力'}\n` +
    `・部品名・不具合: ${part || '未入力'}\n\n` +
    `API連携用クエリ:\n${query.toString()}\n\n` +
    `※適合確認のため、最終的には車検証の型式・型式指定番号・類別区分番号での照合を推奨します。`;
};

document.getElementById('clear').onclick = () => {
  Object.values(fields).forEach(f => f.value = '');
  document.getElementById('result').hidden = true;
  document.getElementById('status').textContent = '入力をクリアしました。';
};
</script>

</body>
</html><!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>自動車部品検索 雛形</title>
<style>
  body { font-family: system-ui, sans-serif; max-width: 720px; margin: 24px auto; padding: 0 16px; }
  h1 { font-size: 22px; }
  .card { border: 1px solid #ddd; border-radius: 12px; padding: 16px; margin-bottom: 16px; }
  label { display: block; font-weight: 600; margin: 12px 0 6px; }
  input, select, button { font-size: 16px; padding: 10px; border-radius: 8px; border: 1px solid #bbb; width: 100%; box-sizing: border-box; }
  .row { display: flex; gap: 8px; align-items: center; }
  .row input { flex: 1; }
  .row button { width: auto; white-space: nowrap; }
  .mic-on { background: #d32f2f; color: #fff; border-color: #d32f2f; }
  .hint { color: #666; font-size: 13px; margin-top: 6px; }
  .result { margin-top: 12px; padding: 12px; background: #f6f8fa; border-radius: 8px; white-space: pre-wrap; }
  .error { color: #b00020; font-size: 14px; }
</style>
</head>
<body>

<h1>自動車部品検索</h1>

<div class="card">
  <h2>1. 車両情報</h2>

  <label for="vin">車体番号（VIN・シャシー番号）</label>
  <div class="row">
    <input id="vin" placeholder="例：MXWH60-1234567" autocomplete="off">
    <button id="vinMic" type="button">🎤 音声入力</button>
  </div>
  <div class="hint">車検証または車体の刻印番号を、そのまま読み上げてください。</div>

  <label for="modelType">類別型式</label>
  <div class="row">
    <input id="modelType" placeholder="例：6AA-ZWR90W" autocomplete="off">
    <button id="typeMic" type="button">🎤 音声入力</button>
  </div>
  <div class="hint">車検証の「型式」欄、または型式指定番号・類別区分番号から確認できます。</div>

  <label for="part">部品名・不具合</label>
  <div class="row">
    <input id="part" placeholder="例：フロントブレーキパッド、バッテリー、エアコンコンプレッサー" autocomplete="off">
    <button id="partMic" type="button">🎤 音声入力</button>
  </div>

  <button id="search" type="button" style="margin-top:16px;">部品を検索</button>
  <button id="clear" type="button" style="margin-top:8px;">入力をクリア</button>
</div>

<div class="card">
  <h2>2. 検索結果</h2>
  <div id="status" class="hint">車体番号・類別型式・部品名を入力してください。</div>
  <div id="result" class="result" hidden></div>
</div>

<script>
const fields = {
  vin: document.getElementById('vin'),
  modelType: document.getElementById('modelType'),
  part: document.getElementById('part')
};

const SpeechRecognition =
  window.SpeechRecognition || window.webkitSpeechRecognition;

if (!SpeechRecognition) {
  document.querySelectorAll('button[id$="Mic"]').forEach(btn => {
    btn.disabled = true;
    btn.textContent = '音声入力非対応';
  });
  document.getElementById('status').textContent =
    'このブラウザは音声入力に対応していません。Chrome または Edge をご利用ください。';
}

function startVoice(fieldId, buttonId) {
  const field = fields[fieldId];
  const button = document.getElementById(buttonId);
  const recognition = new SpeechRecognition();

  recognition.lang = 'ja-JP';
  recognition.interimResults = false;
  recognition.maxAlternatives = 1;

  button.classList.add('mic-on');
  button.textContent = '🎧 聞き取り中…';
  document.getElementById('status').textContent = '話してください…';

  recognition.onresult = (event) => {
    const text = event.results[0][0].transcript.trim();
    field.value = normalize(fieldId, text);
    document.getElementById('status').textContent = '音声入力を受け付けました。';
  };

  recognition.onerror = (event) => {
    document.getElementById('status').textContent =
      '音声認識エラー：' + event.error + '。マイク権限とネットワーク接続を確認してください。';
  };

  recognition.onend = () => {
    button.classList.remove('mic-on');
    button.textContent = '🎤 音声入力';
  };

  recognition.start();
}

// 音声認識で混ざりやすい表記を、部品検索向けに整形します
function normalize(fieldId, text) {
  let value = text.replace(/\s+/g, '');

  if (fieldId === 'vin' || fieldId === 'modelType') {
    value = value
      .replace(/[ー―‐–]/g, '-')
      .replace(/[Ａ-Ｚａ-ｚ]/g, ch => String.fromCharCode(ch.charCodeAt(0) - 0xFEE0))
      .replace(/[０-９]/g, ch => String.fromCharCode(ch.charCodeAt(0) - 0xFEE0))
      .toUpperCase();
  }

  return value;
}

document.getElementById('vinMic').onclick = () => startVoice('vin', 'vinMic');
document.getElementById('typeMic').onclick = () => startVoice('modelType', 'typeMic');
document.getElementById('partMic').onclick = () => startVoice('part', 'partMic');

document.getElementById('search').onclick = () => {
  const vin = fields.vin.value.trim();
  const modelType = fields.modelType.value.trim();
  const part = fields.part.value.trim();
  const result = document.getElementById('result');

  if (!vin && !modelType) {
    document.getElementById('status').textContent = '車体番号または類別型式を入力してください。';
    return;
  }

  // ここを実際の部品データベース／見積APIに置き換えます
  const query = new URLSearchParams({
    vin,
    modelType,
    part
  });

  result.hidden = false;
  result.textContent =
    `検索条件\n` +
    `・車体番号: ${vin || '未入力'}\n` +
    `・類別型式: ${modelType || '未入力'}\n` +
    `・部品名・不具合: ${part || '未入力'}\n\n` +
    `API連携用クエリ:\n${query.toString()}\n\n` +
    `※適合確認のため、最終的には車検証の型式・型式指定番号・類別区分番号での照合を推奨します。`;
};

document.getElementById('clear').onclick = () => {
  Object.values(fields).forEach(f => f.value = '');
  document.getElementById('result').hidden = true;
  document.getElementById('status').textContent = '入力をクリアしました。';
};
</script>

</body>
</html>
# index.html
