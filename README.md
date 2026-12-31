# negativity-monitor
Rewire Negative Thought Patterns
```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="color-scheme" content="light dark">
<meta name="theme-color" content="#0e5f4a">
<meta name="description" content="Negativity Monitor: flags 'oh my God' and negative talk, buzzard alert, red stop sign, replace it with three positives. Works offline. Only flagged moments and your three positives are saved — everything else is discarded.">
<meta name="application-name" content="Negativity Monitor">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Negativity Monitor">
<link rel="icon" href="./icons/icon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="./icons/icon.svg">
<link rel="manifest" href="./manifest.json">
<title>Negativity Monitor</title>
<style>
  :root{
    color-scheme: light dark;
    --bg:#e9f4ef; --bg2:#dcefe5; --card:#ffffff; --card2:#f2f8f4;
    --ink:#12241d; --muted:#4c655a; --line:#c4ddd0;
    --green:#0e5f4a; --green2:#12805f; --mint:#cdeadd;
    --red:#d92323; --red-dark:#a31313; --amber:#e8a100; --amber-bg:#fff3d6;
    --shadow:0 10px 30px rgba(10,60,45,.14);
    --radius:18px;
  }
  @media (prefers-color-scheme: dark){
    :root{
      --bg:#0a1712; --bg2:#0e2018; --card:#12241c; --card2:#162b21;
      --ink:#eaf6ef; --muted:#a7c4b4; --line:#264737;
      --green:#1d9e78; --green2:#25b98c; --mint:#173d2e;
      --red:#e83a3a; --red-dark:#b91c1c; --amber:#f2b82e; --amber-bg:#33270a;
      --shadow:0 10px 30px rgba(0,0,0,.45);
    }
  }
  *{box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{
    margin:0; color:var(--ink);
    font-family:ui-rounded,"SF Pro Rounded",system-ui,-apple-system,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
    background:
      radial-gradient(900px 420px at 85% -80px, var(--mint), transparent 60%),
      linear-gradient(180deg,var(--bg),var(--bg2));
    min-height:100vh;
    padding-bottom:env(safe-area-inset-bottom,0px);
    overflow-wrap:break-word;
  }
  button,input,textarea,select{font:inherit;color:inherit}
  button{min-height:44px;cursor:pointer;border:0;border-radius:14px;font-weight:700}
  button:focus-visible,input:focus-visible,textarea:focus-visible,summary:focus-visible{outline:3px solid var(--amber);outline-offset:2px}
  .wrap{max-width:920px;margin:0 auto;padding:18px 16px 48px}
  @media(min-width:720px){.wrap{padding:30px 24px 64px}}

  /* status hero */
  .hero{background:var(--card);border:1px solid var(--line);border-radius:24px;box-shadow:var(--shadow);padding:22px 20px;text-align:center;position:relative;overflow:hidden}
  .hero::before{content:"";position:absolute;inset:0 0 auto;height:6px;background:linear-gradient(90deg,var(--green),var(--amber),var(--red))}
  .orb{width:104px;height:104px;margin:6px auto 10px;border-radius:50%;display:grid;place-items:center;background:var(--mint);border:3px solid var(--line);position:relative;transition:background .3s}
  .orb svg{width:56px;height:56px}
  .orb.listening{background:var(--green);border-color:var(--green2)}
  .orb.listening::after{content:"";position:absolute;inset:-14px;border-radius:50%;border:3px solid var(--green2);opacity:.55;animation:pulse 1.6s ease-out infinite}
  .orb.flagged{background:var(--red);border-color:var(--red-dark)}
  @keyframes pulse{0%{transform:scale(.86);opacity:.7}100%{transform:scale(1.12);opacity:0}}
  @media (prefers-reduced-motion: reduce){.orb.listening::after{animation:none}.buzzard{animation:none!important}html{scroll-behavior:auto}}
  h1{font-size:clamp(1.55rem,5vw,2.3rem);line-height:1.12;margin:.15em 0 .25em;letter-spacing:-.01em}
  .status{font-size:1.05rem;font-weight:700;color:var(--green);margin:0}
  @media (prefers-color-scheme: dark){.status{color:var(--green2)}}
  .sub{color:var(--muted);margin:.45em auto 0;max-width:34em;line-height:1.5}
  .heard{min-height:1.5em;margin-top:12px;font-style:italic;color:var(--muted);font-size:.95rem}
  .heard b{color:var(--ink);font-style:normal}
  .actions{display:flex;flex-wrap:wrap;gap:10px;justify-content:center;margin-top:16px}
  .btn-primary{background:var(--green);color:#fff;padding:14px 26px;font-size:1.08rem;border-radius:16px;box-shadow:0 6px 18px rgba(14,95,74,.35)}
  .btn-primary:active{transform:translateY(1px)}
  .btn-stop{background:var(--red);color:#fff;padding:14px 26px;font-size:1.08rem;border-radius:16px}
  .btn-ghost{background:var(--card2);border:1.5px solid var(--line);padding:12px 18px}
  .btn-ghost:hover{border-color:var(--green2)}
  [hidden]{display:none!important}

  .privacy{margin-top:16px;background:var(--amber-bg);border:1.5px solid var(--amber);border-radius:var(--radius);padding:16px 18px;line-height:1.55}
  .privacy strong{display:block;font-size:1.02rem;margin-bottom:4px}
  .privacy p{margin:0}
  .card{background:var(--card);border:1px solid var(--line);border-radius:var(--radius);box-shadow:var(--shadow);padding:20px;margin-top:16px}
  .card h2{margin:0 0 6px;font-size:1.25rem}
  .card p{color:var(--muted);line-height:1.55;margin:.4em 0}
  .steps{display:grid;gap:10px;margin-top:14px}
  @media(min-width:640px){.steps{grid-template-columns:repeat(3,1fr)}}
  .step{background:var(--card2);border:1px solid var(--line);border-radius:14px;padding:14px;line-height:1.45}
  .step .n{display:grid;place-items:center;width:30px;height:30px;border-radius:50%;background:var(--green);color:#fff;font-weight:800;margin-bottom:8px}
  .step b{display:block;margin-bottom:2px}
  .step span{color:var(--muted);font-size:.94rem}

  .stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:16px}
  .stat{background:var(--card);border:1px solid var(--line);border-radius:var(--radius);padding:16px 8px;text-align:center;box-shadow:var(--shadow)}
  .stat .num{font-size:1.9rem;font-weight:800;line-height:1}
  .stat .lbl{color:var(--muted);font-size:.85rem;margin-top:6px;line-height:1.3}
  .stat.red .num{color:var(--red)} .stat.green .num{color:var(--green2)}

  label.field{display:block;font-weight:700;margin:14px 0 6px}
  input[type=text],textarea{width:100%;padding:13px 14px;border:1.5px solid var(--line);border-radius:14px;background:var(--card2);min-height:48px}
  textarea{resize:vertical;min-height:64px}
  .row{display:flex;flex-wrap:wrap;gap:10px;margin-top:12px}
  .row .btn-primary,.row .btn-ghost{flex:1 1 auto}
  .result{margin-top:12px;border-radius:14px;padding:13px 15px;line-height:1.5;display:none}
  .result.clean{display:block;background:var(--mint)}
  .result.flag{display:block;background:#fde3e3;color:#7a0d0d}
  @media (prefers-color-scheme: dark){.result.flag{background:#3d1414;color:#ffc9c9}}

  .seg{display:flex;background:var(--card2);border:1.5px solid var(--line);border-radius:14px;padding:4px;gap:4px;margin-top:10px}
  .seg button{flex:1;background:transparent;border-radius:11px;padding:10px 6px;color:var(--muted)}
  .seg button[aria-pressed=true]{background:var(--green);color:#fff}
  .seg-note{font-size:.92rem}
  .toggles{display:grid;gap:8px;margin-top:14px}
  @media(min-width:640px){.toggles{grid-template-columns:repeat(3,1fr)}}
  .toggle{display:flex;align-items:center;gap:10px;background:var(--card2);border:1px solid var(--line);border-radius:14px;padding:12px 14px;cursor:pointer;min-height:52px;font-weight:600}
  .toggle input{width:22px;height:22px;accent-color:var(--green);flex:none;margin:0}
  .chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
  .chip{display:inline-flex;align-items:center;gap:8px;background:var(--mint);border-radius:999px;padding:7px 8px 7px 14px;font-weight:600;font-size:.94rem}
  .chip button{min-height:32px;min-width:32px;border-radius:50%;background:var(--card);padding:0;line-height:1}
  .empty{color:var(--muted);border:1.5px dashed var(--line);border-radius:14px;padding:18px;text-align:center;line-height:1.55}
  .log-item{border:1px solid var(--line);border-radius:14px;padding:14px 16px;margin-top:10px;background:var(--card2)}
  .log-item .when{color:var(--muted);font-size:.86rem}
  .log-item .flagged-phrase{font-weight:800;color:var(--red);font-size:1.05rem;margin:3px 0}
  .log-item ol{margin:8px 0 0;padding-left:22px;line-height:1.55}
  .log-item .skipped{color:var(--muted);font-style:italic;margin-top:6px}
  details.card summary{cursor:pointer;font-weight:800;font-size:1.12rem;min-height:44px;display:flex;align-items:center}
  details.card ul,details.card ol{line-height:1.65;color:var(--muted);padding-left:22px}
  details.card code{background:var(--card2);border:1px solid var(--line);border-radius:6px;padding:1px 6px;font-size:.9em;color:var(--ink)}
  .fine{font-size:.9rem}

  /* stop-sign alert */
  .overlay{position:fixed;inset:0;background:rgba(20,4,4,.72);backdrop-filter:blur(3px);z-index:50;display:grid;place-items:center;padding:16px;overflow-y:auto}
  .alert{background:var(--card);border-radius:26px;max-width:560px;width:100%;padding:26px 22px 22px;text-align:center;box-shadow:0 24px 60px rgba(0,0,0,.5);position:relative;margin:auto}
  .buzzard{width:150px;height:auto;margin:0 auto -6px;display:block;animation:flap .5s ease-in-out 6 alternate}
  @keyframes flap{from{transform:rotate(-3deg) translateY(0)}to{transform:rotate(3deg) translateY(-7px)}}
  .stopsign{width:158px;height:158px;margin:2px auto 8px;display:block;filter:drop-shadow(0 10px 20px rgba(217,35,35,.45));animation:pop .35s cubic-bezier(.2,1.6,.4,1)}
  @keyframes pop{from{transform:scale(.4)}to{transform:scale(1)}}
  @media (prefers-reduced-motion: reduce){.stopsign{animation:none}}
  .alert h2{font-size:1.6rem;margin:.1em 0 .2em}
  .alert .said{font-size:1.08rem;line-height:1.5;margin:0}
  .alert .said b{color:var(--red)}
  .alert .replace{color:var(--muted);line-height:1.5;margin:.5em 0 0}
  .pos-inputs{text-align:left;margin-top:8px}
  .pos-inputs label{font-weight:700;display:block;margin:12px 0 5px}
  .pos-inputs label .count{display:inline-grid;place-items:center;width:24px;height:24px;border-radius:50%;background:var(--green);color:#fff;font-size:.85rem;margin-right:7px;vertical-align:-6px}
  .starters{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-top:14px}
  .starters button{background:var(--mint);border-radius:999px;padding:9px 14px;font-size:.92rem;min-height:40px}
  .alert .btn-primary{width:100%;margin-top:18px;padding:16px}
  .alert .btn-primary:disabled{opacity:.45;cursor:not-allowed;box-shadow:none}
  .alert .dictate{width:100%;margin-top:10px}
  .alert .skip{background:none;color:var(--muted);text-decoration:underline;margin-top:10px;padding:10px}
  .pos-warn{color:var(--red);font-weight:700;min-height:1.4em;margin-top:8px}
</style>
</head>
<body>
<main class="wrap">

  <section class="hero" aria-labelledby="appTitle">
    <div class="orb" id="orb" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" id="micIcon">
        <rect x="9" y="2.5" width="6" height="11" rx="3" fill="currentColor" stroke="none"></rect>
        <path d="M5.5 11.5a6.5 6.5 0 0 0 13 0"></path>
        <path d="M12 18v3.5"></path>
      </svg>
    </div>
    <h1 id="appTitle">Negativity Monitor</h1>
    <p class="status" id="statusText" role="status" aria-live="polite">Not listening. Tap Start when you're ready.</p>
    <p class="sub">Say “oh my God” or something negative and the buzzard swoops in with a stop sign — then you replace it with <b>three positives</b>.</p>
    <p class="heard" id="heardNow" aria-hidden="true"></p>
    <div class="actions">
      <button class="btn-primary" id="startBtn" type="button">🎙️ Start listening</button>
      <button class="btn-stop" id="stopBtn" type="button" hidden>Stop listening</button>
      <button class="btn-ghost" id="selfFlagBtn" type="button">✋ Flag myself</button>
      <button class="btn-ghost" id="testBtn" type="button">🦅 Test the buzzard</button>
    </div>
  </section>

  <section class="privacy" aria-label="Privacy">
    <strong>🔒 Your privacy, plain and simple</strong>
    <p>Only two things are ever saved by this page: <b>the flagged moment</b> (the phrase that tripped the monitor, with the time) and <b>your three positives</b>. Everything else you say is checked in the moment and <b>thrown away — never saved by this page</b>. The log lives only on this device, and you can clear it below at any time. One honest note: to turn your voice into words, your phone or browser’s own speech-recognition service may process your voice online (that’s how most Android phones do it) — this page itself sends and stores nothing beyond the flagged moments and positives above.</p>
  </section>

  <section class="card" aria-labelledby="micTitle">
    <h2 id="micTitle">Why it needs your microphone</h2>
    <p>The monitor can only catch negative talk if it can hear you. That’s the whole reason for the mic — nothing else. It listens only while this page is open and you’ve tapped Start, and it restarts itself if the phone pauses it, so it keeps watch the whole time it’s up.</p>
    <div class="steps">
      <div class="step"><span class="n">1</span><b>Tap “Start listening”</b><span>Your phone will ask for microphone permission.</span></div>
      <div class="step"><span class="n">2</span><b>Tap “Allow”</b><span>That one tap is all the setup there is.</span></div>
      <div class="step"><span class="n">3</span><b>Keep it open</b><span>Leave this page on screen (plugged in is best) and it keeps listening and re-listening on its own.</span></div>
    </div>
    <p class="fine" id="micNote">Honest limits: no app or web page can keep the microphone running 24/7 in the background — Android and iPhone cut the mic off when the screen locks or the app closes, and there’s no switch anywhere that changes that. While this page is open it holds on and restarts itself; that’s as close to always-on as a phone allows. Also, on most Android phones, understanding speech uses Google’s speech service, which needs internet — offline, use the typing box below and everything else (buzzard, stop sign, positives, log) still works with no connection at all.</p>
  </section>

  <div class="stats" aria-label="Today at a glance">
    <div class="stat red"><div class="num" id="statFlags">0</div><div class="lbl">flags caught today</div></div>
    <div class="stat green"><div class="num" id="statPositives">0</div><div class="lbl">positives said today</div></div>
    <div class="stat"><div class="num" id="statClean">0m</div><div class="lbl">listening this session</div></div>
  </div>

  <section class="card" aria-labelledby="typeTitle">
    <h2 id="typeTitle">No mic? Type it instead</h2>
    <p>Works fully offline. Type what you just said (or almost said) and check it. Clean words are never saved.</p>
    <label class="field" for="typeInput">What did you say?</label>
    <textarea id="typeInput" placeholder="Type it here… e.g. oh my God, I can't do anything right" autocomplete="off"></textarea>
    <div class="row">
      <button class="btn-primary" id="checkBtn" type="button">Check my words</button>
    </div>
    <div class="result" id="typeResult" role="status" aria-live="polite"></div>
  </section>

  <section class="card" aria-labelledby="tuneTitle">
    <h2 id="tuneTitle">Tune the monitor</h2>
    <p>How strict should the buzzard be?</p>
    <div class="seg" role="group" aria-label="Sensitivity">
      <button type="button" data-sens="gentle" aria-pressed="false">Gentle</button>
      <button type="button" data-sens="standard" aria-pressed="true">Standard</button>
      <button type="button" data-sens="strict" aria-pressed="false">Strict</button>
    </div>
    <p class="seg-note" id="sensNote">Standard: “oh my God”, self-talk, and negative talk like “I hate”, “this sucks”, “what's the point”.</p>
    <div class="toggles">
      <label class="toggle"><input type="checkbox" id="soundToggle" checked> Buzzard screech</label>
      <label class="toggle"><input type="checkbox" id="voiceToggle" checked> Voice says “Stop”</label>
      <label class="toggle"><input type="checkbox" id="vibrateToggle" checked> Vibrate</label>
    </div>
    <label class="field" for="customInput">Your own watch phrases</label>
    <p class="fine">Add any phrase you personally want flagged, exactly how you say it.</p>
    <input type="text" id="customInput" placeholder="e.g. I'm so done with this" autocomplete="off">
    <div class="row"><button class="btn-ghost" id="addCustomBtn" type="button">Add watch phrase</button></div>
    <div class="chips" id="customChips"></div>
  </section>

  <section class="card" aria-labelledby="logTitle">
    <h2 id="logTitle">Your log</h2>
    <p>Flagged moments and the three positives that replaced them. Nothing else is in here — ever.</p>
    <div id="logList"></div>
    <div class="row">
      <button class="btn-ghost" id="exportBtn" type="button">⬇️ Download log</button>
      <button class="btn-ghost" id="copyBtn" type="button">Copy log</button>
      <button class="btn-ghost" id="clearBtn" type="button">Clear log</button>
    </div>
    <p class="fine" id="logMsg" role="status" aria-live="polite"></p>
  </section>

  <section class="card" aria-labelledby="offlineTitle">
    <h2 id="offlineTitle">Take it offline</h2>
    <p>This whole monitor is one self-contained file — no internet, no accounts, nothing loaded from anywhere else. Save a copy to your phone and open it anytime, Muse app or not.</p>
    <div class="row">
      <button class="btn-primary" id="downloadAppBtn" type="button">⬇️ Download the offline file</button>
    </div>
    <p class="fine">The downloaded copy starts with an empty log (your log here stays here — download the log separately above if you want it). Typing, the buzzard, the stop sign, and the log work fully offline in the file; voice listening in a browser may still want internet and a secure page, which is what the app version below solves.</p>
  </section>

  <details class="card">
    <summary>For a developer: wrapping this for Google Play</summary>
    <p>This page is built app-ready: one file, zero external assets, zero network calls, standalone display, theme color, and install icons declared in the page head, plus a web app manifest. To ship it as a real Android app (Capacitor-style shell):</p>
    <ol>
      <li>Drop this file in as the shell’s <code>index.html</code> (e.g. Capacitor <code>webDir</code>). No build step, no dependencies to bundle.</li>
      <li>Declare <code>android.permission.RECORD_AUDIO</code> in <code>AndroidManifest.xml</code> and request it at runtime right when the user taps “Start listening” — the in-page explanation card above is the pre-permission rationale Play reviewers look for.</li>
      <li>For true offline speech, bridge the native on-device recognizer (<code>SpeechRecognizer</code> with <code>EXTRA_PREFER_OFFLINE</code>, or a bundled model like Vosk/Whisper) and feed transcripts into the same flag check; the Web Speech API path already in the page works as the fallback.</li>
      <li>Keep the screen awake while monitoring with a wake lock (already requested in-page) and be upfront in the store listing: Android does not allow a 24/7 background microphone for this use, so monitoring runs while the app is open.</li>
      <li>Play Data safety form: with the on-device recognizer above, no data collected and no data shared (if you ship the Web Speech API fallback instead, declare that the platform speech service may process voice audio). The log is stored on-device only (<code>localStorage</code> in the webview / app-private storage when wrapped), is user-clearable in-app, and non-flagged speech is discarded in memory and never written anywhere.</li>
      <li>Ship a privacy policy page repeating the in-app privacy note verbatim: only flagged moments and the user’s three positives are saved; everything e
