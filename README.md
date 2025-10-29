<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Nitin Mourya — Links</title>
  <style>
    :root{
      --bg1:#02121a; --bg2:#041722; --card:#071826;
      --accent:#00ffcc; --muted:#9fb0bd; --text:#e6f3f2;
      --btn:#0ea5a3;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      min-height:100vh;
      display:flex;
      align-items:center;
      justify-content:center;
      font-family:system-ui,Arial, sans-serif;
      background:linear-gradient(180deg,var(--bg1),var(--bg2));
      color:var(--text);
      padding:20px;
    }
    .card{
      width:100%; max-width:520px;
      background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
      border-radius:12px; padding:20px;
      box-shadow:0 10px 30px rgba(2,6,23,0.6);
      border:1px solid rgba(255,255,255,0.03);
      text-align:center;
    }
    .avatar{width:110px;height:110px;border-radius:50%;overflow:hidden;margin:6px auto;border:3px solid rgba(0,255,204,0.12)}
    .avatar img{width:100%;height:100%;object-fit:cover;display:block}
    h1{margin:10px 0 4px;color:var(--accent)}
    p.role{margin:0;color:var(--muted);font-size:13px}
    .links{margin-top:18px;display:grid;gap:12px}
    .item{
      display:flex;align-items:center;gap:12px;padding:10px;border-radius:10px;
      background:rgba(255,255,255,0.02);border:1px solid rgba(255,255,255,0.02);
    }
    .icon{width:46px;height:46px;border-radius:8px;display:flex;align-items:center;justify-content:center;background:rgba(0,0,0,0.2)}
    .meta{flex:1;text-align:left; overflow:hidden}
    .meta .title{font-weight:700}
    .meta .url{font-size:13px;color:var(--muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
    .actions{display:flex;gap:8px}
    .btn{border:none;padding:8px 10px;border-radius:8px;cursor:pointer;font-weight:600;background:var(--btn);color:#001}
    .ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--accent)}
    footer{margin-top:14px;color:var(--muted);font-size:13px}
    a.btn-link{display:inline-block;padding:8px 10px;border-radius:8px;background:transparent;color:var(--accent);text-decoration:none;border:1px solid rgba(0,255,204,0.12)}
  </style>
</head>
<body>
  <div class="card">
    <div class="avatar">
      <!-- Replace with your real logo if you want -->
      <img src="https://via.placeholder.com/300x300.png?text=Nitin+Mourya" alt="Nitin Mourya">
    </div>

    <h1>Nitin Mourya</h1>
    <p class="role">Student • Gamer • Creator — Bareilly, U.P.</p>

    <div class="links">
      <!-- YouTube -->
      <div class="item">
        <div class="icon" aria-hidden>
          <!-- YouTube icon -->
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none"><path d="M23 7.5s-.2-1.7-.8-2.5C21.2 4 20.3 4 19.8 3.9 17.2 3.6 12 3.6 12 3.6s-5.2 0-7.8.3C3.7 4 2.8 4 2 5 1.4 5.8 1.2 7.5 1.2 7.5S1 9.4 1 11.3v1.4c0 1.9.2 3.8.2 3.8s.2 1.7.8 2.5c.7 1 1.6 1 2.1 1.1 1.8.2 7.7.3 7.7.3s5.2 0 7.8-.3c.6 0 1.5 0 2.3-1 0.6-.8.8-2.5.8-2.5s.2-1.9.2-3.8v-1.4c0-1.9-.2-3.8-.2-3.8z" fill="#FF0000"/><path d="M9.75 15.02V8.98L15.5 12l-5.75 3.02z" fill="#fff"/></svg>
        </div>
        <div class="meta">
          <div class="title">YouTube Channel</div>
          <div class="url" id="ytText">https://youtube.com/@sanatanigamer90?si=XmvQL1AXibSYWM5a</div>
        </div>
        <div class="actions">
          <a class="btn-link" id="openYt" href="https://youtube.com/@sanatanigamer90?si=XmvQL1AXibSYWM5a" target="_blank" rel="noopener">Open</a>
          <button class="btn ghost" data-copy="https://youtube.com/@sanatanigamer90?si=XmvQL1AXibSYWM5a">Copy</button>
        </div>
      </div>

      <!-- Telegram -->
      <div class="item">
        <div class="icon" aria-hidden>
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none"><path d="M22 2L2 11.5l4.6 1.7L9 21l3-2 4.9 3 5.1-18z" fill="#2AABEE"/><path d="M9.5 14.5l-.5 3.6c.8 0 1.2-.3 1.6-.6l3.4-3.1 4.2 2.9c.8.4 1.4.2 1.6-.8L22 3 9.5 14.5z" fill="#fff"/></svg>
        </div>
        <div class="meta">
          <div class="title">Telegram Channel</div>
          <div class="url" id="tgText">https://t.me/+MVN6iStjmxIxNTBl</div>
        </div>
        <div class="actions">
          <a class="btn-link" id="openTg" href="https://t.me/+MVN6iStjmxIxNTBl" target="_blank" rel="noopener">Open</a>
          <button class="btn ghost" data-copy="https://t.me/+MVN6iStjmxIxNTBl">Copy</button>
        </div>
      </div>

      <!-- WhatsApp -->
      <div class="item">
        <div class="icon" aria-hidden>
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none"><path d="M12 2C6.48 2 2 6.48 2 12c0 1.99.52 3.85 1.42 5.48L2 22l4.75-1.25C8.25 21.12 10.08 21.5 12 21.5 17.52 21.5 22 17.02 22 11.5 22 6 17.52 2 12 2z" fill="#25D366"/><path d="M17.55 14.12c-.3-.15-1.78-.88-2.06-.98-.28-.1-.49-.15-.7.15-.2.3-.76.98-.93 1.18-.17.2-.34.22-.63.07-.3-.15-1.27-.47-2.42-1.49-.9-.8-1.5-1.78-1.68-2.08-.17-.3-.02-.46.13-.61.14-.14.3-.34.45-.51.15-.16.2-.28.3-.47.1-.19.04-.36-.03-.51-.07-.15-.63-1.52-.86-2.08-.23-.54-.47-.47-.65-.48-.17 0-.36-.01-.55-.01-.19 0-.5.07-.76.36-.26.29-1 1-1 2.43 0 1.44 1.03 2.84 1.17 3.04.15.2 2.02 3.12 4.9 4.25 2.89 1.13 3.09.77 3.65.72.56-.05 1.82-.74 2.08-1.46.26-.73.26-1.36.18-1.48-.08-.12-.28-.18-.58-.33z" fill="#fff"/></svg>
        </div>
        <div class="meta">
          <div class="title">WhatsApp Chat</div>
          <div class="url" id="waText">https://wa.me/XXXXXXXXXXX</div>
        </div>
        <div class="actions">
          <a class="btn-link" id="openWa" href="https://wa.me/XXXXXXXXXXX" target="_blank" rel="noopener">Open</a>
          <button class="btn ghost" data-copy="https://wa.me/XXXXXXXXXXX">Copy</button>
        </div>
      </div>

      <!-- Email -->
      <div class="item">
        <div class="icon" aria-hidden>
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none"><path d="M2 6.5v11c0 1.5 1.2 2.5 2.5 2.5h15c1.3 0 2.5-1 2.5-2.5v-11c0-1.5-1.2-2.5-2.5-2.5h-15C3.2 4 2 5 2 6.5z" fill="#6b7280"/><path d="M4 7l8 5 8-5" stroke="#fff" stroke-width="1.2" fill="none" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </div>
        <div class="meta">
          <div class="title">Email</div>
          <div class="url" id="mailText">mailto:nitinmourya@example.com</div>
        </div>
        <div class="actions">
          <a class="btn-link" id="openMail" href="mailto:nitinmourya@example.com" target="_blank" rel="noopener">Open</a>
          <button class="btn ghost" data-copy="mailto:nitinmourya@example.com">Copy</button>
        </div>
      </div>
    </div>

    <div style="margin-top:12px;color:var(--muted);font-size:13px">Tip: "Open" se naya tab khulta hai. Copy se link copy ho jaayega.</div>
    <footer>© 2025 Nitin Mourya</footer>
  </div>

  <script>
    // Copy-to-clipboard for all buttons
    document.querySelectorAll('button[data-copy]').forEach(btn=>{
      btn.addEventListener('click', async ()=> {
        const txt = btn.getAttribute('data-copy');
        try{
          if(navigator.clipboard && navigator.clipboard.writeText){
            await navigator.clipboard.writeText(txt);
          } else {
            const ta = document.createElement('textarea');
            ta.value = txt;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand('copy');
            document.body.removeChild(ta);
          }
          const prev = btn.textContent;
          btn.textContent = 'Copied ✓';
          setTimeout(()=> btn.textContent = prev, 1400);
        } catch(e){
          alert('Copy failed — manually select and copy: ' + txt);
        }
      });
    });

    // (Optional) If you want to dynamically change the WhatsApp number here, you can uncomment and edit below:
    // const waNumber = '+91XXXXXXXXXX'; // e.g. +919876543210
    // const waLink = 'https://wa.me/' + waNumber.replace(/\D/g,'');
    // document.getElementById('waText').textContent = waLink;
    // document.getElementById('openWa').href = waLink;
    // document.querySelector('button[data-copy][data-copy^="https://wa.me"]').setAttribute('data-copy', waLink);
  </script>
</body>
</html>
