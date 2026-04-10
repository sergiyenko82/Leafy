<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>Leafy</title>
<style>
  *{box-sizing:border-box;margin:0;padding:0}
  :root{
    --green:#3a6b35;--green-light:#5a9e52;--green-pale:#e8f0e5;
    --brown:#7a5c3a;--brown-light:#c49a6c;--cream:#faf7f2;
    --text:#2c2c2c;--text-muted:#7a7a6a;--white:#fff;
    --radius:16px;--shadow:0 4px 24px rgba(0,0,0,0.10);
  }
  body{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:var(--cream);color:var(--text);min-height:100vh;display:flex;flex-direction:column;align-items:center}
  #app{width:100%;max-width:480px;min-height:100vh;display:flex;flex-direction:column;position:relative;overflow:hidden}

  /* Header */
  header{padding:20px 24px 12px;display:flex;align-items:center;gap:10px}
  .logo-icon{width:36px;height:36px;background:var(--green);border-radius:10px;display:flex;align-items:center;justify-content:center}
  .logo-icon svg{width:20px;height:20px;stroke:#fff;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
  header h1{font-size:22px;font-weight:700;color:var(--green);letter-spacing:-0.5px}
  header p{font-size:13px;color:var(--text-muted);margin-left:auto}

  /* API Key setup */
  #setup{padding:24px;flex:1;display:flex;flex-direction:column;gap:16px}
  .setup-card{background:var(--white);border-radius:var(--radius);padding:24px;box-shadow:var(--shadow);border:1px solid #e0ddd6}
  .setup-card h2{font-size:17px;font-weight:600;color:var(--green);margin-bottom:8px}
  .setup-card p{font-size:14px;color:var(--text-muted);line-height:1.6;margin-bottom:16px}
  .setup-card a{color:var(--green-light);text-decoration:none;font-weight:500}
  input[type=text],input[type=password]{width:100%;padding:12px 14px;border:1.5px solid #d8d4cc;border-radius:10px;font-size:15px;background:var(--cream);color:var(--text);outline:none;transition:border-color .2s}
  input:focus{border-color:var(--green-light)}
  .btn{width:100%;padding:14px;border:none;border-radius:12px;font-size:16px;font-weight:600;cursor:pointer;transition:opacity .15s,transform .1s}
  .btn:active{transform:scale(0.98)}
  .btn-primary{background:var(--green);color:#fff}
  .btn-secondary{background:var(--green-pale);color:var(--green)}
  .btn:disabled{opacity:.5;cursor:not-allowed}

  /* Main screen */
  #main{flex:1;display:flex;flex-direction:column;padding:0 20px 32px;gap:16px}

  /* Camera area */
  .camera-area{position:relative;width:100%;aspect-ratio:4/3;background:#1a2e18;border-radius:20px;overflow:hidden;box-shadow:var(--shadow)}
  #preview{width:100%;height:100%;object-fit:cover;display:block}
  .camera-placeholder{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;color:rgba(255,255,255,0.5)}
  .camera-placeholder svg{width:48px;height:48px;stroke:currentColor;fill:none;stroke-width:1.5;stroke-linecap:round;stroke-linejoin:round}
  .camera-placeholder p{font-size:14px}
  .overlay-badge{position:absolute;top:12px;right:12px;background:rgba(0,0,0,0.45);backdrop-filter:blur(4px);color:#fff;font-size:12px;font-weight:500;padding:5px 10px;border-radius:20px}

  /* Buttons row */
  .action-row{display:flex;gap:10px}
  .action-row .btn{flex:1;display:flex;align-items:center;justify-content:center;gap:8px;font-size:15px}
  .action-row svg{width:18px;height:18px;stroke:currentColor;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round;flex-shrink:0}
  #fileInput{display:none}

  /* Result card */
  #result{background:var(--white);border-radius:var(--radius);padding:20px;box-shadow:var(--shadow);border:1px solid #e0ddd6;display:none}
  .result-header{display:flex;align-items:flex-start;gap:12px;margin-bottom:14px}
  .plant-icon{width:48px;height:48px;background:var(--green-pale);border-radius:12px;display:flex;align-items:center;justify-content:center;flex-shrink:0}
  .plant-icon svg{width:26px;height:26px;stroke:var(--green);fill:none;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
  .result-header h2{font-size:20px;font-weight:700;color:var(--text);line-height:1.2}
  .result-header p{font-size:13px;color:var(--text-muted);margin-top:3px}
  .badge{display:inline-block;padding:4px 10px;border-radius:20px;font-size:12px;font-weight:600;text-transform:capitalize}
  .badge-flower{background:#fce8f0;color:#a0335a}
  .badge-tree{background:#e3ede0;color:#2d5a27}
  .badge-grass{background:#edf5e0;color:#4a7a20}
  .badge-shrub{background:#e8efe0;color:#3d6030}
  .badge-plant{background:var(--green-pale);color:var(--green)}
  .badge-unknown{background:#f0ede8;color:#7a6a50}
  .result-body{font-size:14px;color:var(--text-muted);line-height:1.7;border-top:1px solid #f0ede8;padding-top:14px}
  .result-body b{color:var(--text);font-weight:600}

  /* Loading */
  #loading{display:none;flex-direction:column;align-items:center;justify-content:center;gap:14px;padding:32px;background:var(--white);border-radius:var(--radius);box-shadow:var(--shadow)}
  .spinner{width:40px;height:40px;border:3px solid var(--green-pale);border-top-color:var(--green);border-radius:50%;animation:spin .8s linear infinite}
  @keyframes spin{to{transform:rotate(360deg)}}
  #loading p{font-size:14px;color:var(--text-muted)}

  /* Error */
  .error-msg{background:#fff3f3;border:1px solid #ffd0d0;border-radius:10px;padding:12px 14px;font-size:13px;color:#b03030;display:none}

  /* Deploy instructions */
  #deploy{padding:0 20px 32px;display:none}
  .deploy-card{background:var(--white);border-radius:var(--radius);padding:20px;box-shadow:var(--shadow);border:1px solid #e0ddd6}
  .deploy-card h3{font-size:16px;font-weight:600;color:var(--green);margin-bottom:12px}
  ol{padding-left:20px;display:flex;flex-direction:column;gap:10px}
  ol li{font-size:13px;color:var(--text-muted);line-height:1.6}
  ol li b{color:var(--text)}
  code{background:var(--green-pale);color:var(--green);padding:2px 6px;border-radius:5px;font-size:12px;font-family:monospace}
  .key-hint{font-size:12px;color:var(--text-muted);margin-top:10px;padding:10px;background:var(--cream);border-radius:8px;line-height:1.6}

  .hidden{display:none!important}
</style>
</head>
<body>
<div id="app">
  <header>
    <div class="logo-icon">
      <svg viewBox="0 0 24 24"><path d="M12 22V12M12 12C12 7 7 4 3 6M12 12C12 7 17 4 21 6M12 12C12 17 8 20 5 19M12 12C12 17 16 20 19 19"/></svg>
    </div>
    <h1>Leafy</h1>
    <p id="keyStatus"></p>
  </header>

  <!-- Setup screen -->
  <div id="setup">
    <div class="setup-card">
      <h2>Welcome to Leafy 🌿</h2>
      <p>Enter your <a href="https://console.anthropic.com/settings/keys" target="_blank">Anthropic API key</a> to get started. Your key is only stored in your browser and never sent anywhere except directly to Anthropic.</p>
      <input type="password" id="apiKeyInput" placeholder="sk-ant-..." autocomplete="off">
      <br><br>
      <button class="btn btn-primary" onclick="saveKey()">Start identifying plants</button>
    </div>
    <div class="deploy-card">
      <h3>🚀 How to host on GitHub Pages</h3>
      <ol>
        <li><b>Save this file</b> as <code>index.html</code> on your computer</li>
        <li><b>Create a new GitHub repo</b> at <a href="https://github.com/new" target="_blank" style="color:var(--green-light)">github.com/new</a> — name it <code>leafy</code></li>
        <li><b>Upload</b> <code>index.html</code> to the repo</li>
        <li>Go to <b>Settings → Pages</b>, set source to <code>main</code> branch, <code>/ (root)</code></li>
        <li>Your app will be live at <code>https://yourusername.github.io/leafy</code> 🎉</li>
      </ol>
      <div class="key-hint">💡 Users will enter their own API key when they open the app — no backend needed!</div>
    </div>
  </div>

  <!-- Main screen -->
  <div id="main" class="hidden">
    <div class="camera-area" id="cameraArea">
      <img id="preview" style="display:none">
      <div class="camera-placeholder" id="placeholder">
        <svg viewBox="0 0 24 24"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
        <p>Tap below to identify a plant</p>
      </div>
      <div class="overlay-badge hidden" id="badgeOverlay"></div>
    </div>

    <div class="action-row">
      <button class="btn btn-primary" onclick="openCamera()">
        <svg viewBox="0 0 24 24"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
        Take Photo
      </button>
      <button class="btn btn-secondary" onclick="document.getElementById('fileInput').click()">
        <svg viewBox="0 0 24 24"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg>
        Upload
      </button>
    </div>
    <input type="file" id="fileInput" accept="image/*" onchange="handleFile(event)">

    <div id="loading">
      <div class="spinner"></div>
      <p>Identifying plant...</p>
    </div>

    <div class="error-msg" id="errorMsg"></div>

    <div id="result">
      <div class="result-header">
        <div class="plant-icon">
          <svg viewBox="0 0 24 24"><path d="M12 22V12M12 12C12 7 7 4 3 6M12 12C12 7 17 4 21 6M12 12C12 17 8 20 5 19M12 12C12 17 16 20 19 19"/></svg>
        </div>
        <div>
          <h2 id="plantName">—</h2>
          <p id="plantMeta"></p>
        </div>
      </div>
      <div class="result-body" id="plantDesc"></div>
    </div>

    <button class="btn btn-secondary" onclick="changeKey()" style="font-size:13px;padding:10px">Change API key</button>
  </div>
</div>

<input type="file" id="cameraInput" accept="image/*" capture="environment" style="display:none" onchange="handleFile(event)">

<script>
let apiKey = localStorage.getItem('leafy_key') || '';
if(apiKey) showMain();

function saveKey(){
  const v = document.getElementById('apiKeyInput').value.trim();
  if(!v.startsWith('sk-')){alert('Please enter a valid Anthropic API key (starts with sk-ant-)');return;}
  apiKey = v;
  localStorage.setItem('leafy_key', v);
  showMain();
}

function showMain(){
  document.getElementById('setup').classList.add('hidden');
  document.getElementById('main').classList.remove('hidden');
  document.getElementById('keyStatus').textContent = 'Key saved ✓';
}

function changeKey(){
  localStorage.removeItem('leafy_key');
  apiKey='';
  document.getElementById('setup').classList.remove('hidden');
  document.getElementById('main').classList.add('hidden');
  document.getElementById('keyStatus').textContent='';
}

function openCamera(){
  document.getElementById('cameraInput').click();
}

function handleFile(e){
  const file = e.target.files[0];
  if(!file) return;
  const reader = new FileReader();
  reader.onload = ev => {
    const dataUrl = ev.target.result;
    const preview = document.getElementById('preview');
    preview.src = dataUrl;
    preview.style.display = 'block';
    document.getElementById('placeholder').style.display = 'none';
    const base64 = dataUrl.split(',')[1];
    const mime = file.type || 'image/jpeg';
    identify(base64, mime);
  };
  reader.readAsDataURL(file);
  e.target.value='';
}

function showError(msg){
  const el = document.getElementById('errorMsg');
  el.textContent = msg;
  el.style.display = 'block';
  setTimeout(()=>el.style.display='none', 6000);
}

async function identify(base64, mime){
  document.getElementById('loading').style.display='flex';
  document.getElementById('result').style.display='none';
  document.getElementById('errorMsg').style.display='none';
  document.getElementById('badgeOverlay').classList.add('hidden');

  try {
    const res = await fetch('https://api.anthropic.com/v1/messages',{
      method:'POST',
      headers:{'Content-Type':'application/json','x-api-key':apiKey,'anthropic-version':'2023-06-01','anthropic-dangerous-direct-browser-access':'true'},
      body:JSON.stringify({
        model:'claude-opus-4-5',
        max_tokens:400,
        messages:[{
          role:'user',
          content:[
            {type:'image',source:{type:'base64',media_type:mime,data:base64}},
            {type:'text',text:`You are a botanist. Identify the plant, flower, tree, or grass in this image. Respond ONLY with valid JSON, no markdown, no explanation outside the JSON. Format:
{"name":"Common Name","type":"flower|tree|grass|shrub|plant|unknown","confidence":"high|medium|low","brief":"One sentence description mentioning notable features or uses."}`}
          ]
        }]
      })
    });

    const data = await res.json();
    if(data.error){showError('API error: '+data.error.message);document.getElementById('loading').style.display='none';return;}

    let raw = data.content[0].text.trim();
    raw = raw.replace(/```json|```/g,'').trim();
    const plant = JSON.parse(raw);

    document.getElementById('plantName').textContent = plant.name || 'Unknown plant';

    const typeColors = {flower:'badge-flower',tree:'badge-tree',grass:'badge-grass',shrub:'badge-shrub',plant:'badge-plant',unknown:'badge-unknown'};
    const cls = typeColors[plant.type] || 'badge-plant';
    const conf = plant.confidence==='high'?'':'· '+plant.confidence+' confidence';
    document.getElementById('plantMeta').innerHTML = `<span class="badge ${cls}">${plant.type||'plant'}</span> <span style="font-size:12px;color:var(--text-muted);margin-left:4px">${conf}</span>`;
    document.getElementById('plantDesc').innerHTML = plant.brief || '';

    const badge = document.getElementById('badgeOverlay');
    badge.textContent = plant.name;
    badge.classList.remove('hidden');

    document.getElementById('result').style.display='block';
  } catch(err){
    showError('Could not identify plant. Please try another photo.');
    console.error(err);
  }
  document.getElementById('loading').style.display='none';
}
</script>
</body>
</html>
