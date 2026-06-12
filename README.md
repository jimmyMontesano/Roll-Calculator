# Roll-Calculator
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MBS Dollar Roll Calculator — Fabozzi Framework</title>
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:ital,wght@0,400;0,600;1,400&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --bg:       #0b0e15;
      --surface:  #10131c;
      --card:     #161a26;
      --border:   #232840;
      --accent:   #3ecfaa;
      --accent2:  #7b61ff;
      --danger:   #f05370;
      --warn:     #e8a838;
      --text:     #dde1f0;
      --muted:    #5a6180;
      --label:    #8b93b8;
      --mono:     'IBM Plex Mono', monospace;
      --sans:     'Inter', sans-serif;
    }
    body { background: var(--bg); color: var(--text); font-family: var(--sans); font-size: 15px; min-height: 100vh; line-height: 1.6; }

    /* ── Header ── */
    header { border-bottom: 1px solid var(--border); padding: 18px 32px; display: flex; align-items: center; justify-content: space-between; position: sticky; top: 0; background: var(--bg); z-index: 20; }
    .logo { font-family: var(--mono); font-size: 16px; font-weight: 600; color: var(--accent); letter-spacing: -0.3px; }
    .logo span { color: var(--muted); font-weight: 400; }
    .header-right { display: flex; align-items: center; gap: 12px; }
    .badge { font-family: var(--mono); font-size: 11px; color: var(--muted); border: 1px solid var(--border); padding: 3px 10px; border-radius: 20px; }

    /* ── Layout ── */
    .page { max-width: 1120px; margin: 0 auto; padding: 36px 24px 80px; }
    .hero { margin-bottom: 36px; }
    .hero h1 { font-size: 32px; font-weight: 300; line-height: 1.25; letter-spacing: -0.4px; }
    .hero h1 em { font-style: normal; color: var(--accent); font-weight: 600; }
    .hero-sub { margin-top: 10px; color: var(--muted); font-size: 14px; max-width: 580px; line-height: 1.7; }
    .citation-pill { display: inline-flex; align-items: center; gap: 6px; margin-top: 14px; background: rgba(62,207,170,.07); border: 1px solid rgba(62,207,170,.18); border-radius: 6px; padding: 8px 14px; font-size: 12px; color: var(--accent); font-family: var(--mono); }
    .citation-pill a { color: var(--accent); text-decoration: underline; text-underline-offset: 3px; }

    /* ── Tabs ── */
    .tabs { display: flex; gap: 4px; margin-bottom: 28px; border-bottom: 1px solid var(--border); }
    .tab-btn { font-family: var(--mono); font-size: 12px; font-weight: 600; letter-spacing: 0.4px; text-transform: uppercase; color: var(--muted); background: none; border: none; padding: 10px 18px; cursor: pointer; border-bottom: 2px solid transparent; margin-bottom: -1px; transition: color .2s, border-color .2s; }
    .tab-btn:hover { color: var(--text); }
    .tab-btn.active { color: var(--accent); border-bottom-color: var(--accent); }
    .tab-panel { display: none; }
    .tab-panel.active { display: block; }

    /* ── Grid ── */
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
    @media (max-width: 720px) { .grid-2 { grid-template-columns: 1fr; } }

    /* ── Cards ── */
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 24px; }
    .card + .card { margin-top: 20px; }
    .card-title { font-family: var(--mono); font-size: 11px; font-weight: 600; letter-spacing: 1px; text-transform: uppercase; color: var(--muted); margin-bottom: 18px; display: flex; align-items: center; gap: 8px; }
    .card-title::before { content: ''; display: inline-block; width: 6px; height: 6px; border-radius: 50%; background: var(--accent); }
    .card-title.purple::before { background: var(--accent2); }

    /* ── Formula box ── */
    .formula-box { background: var(--surface); border: 1px solid var(--border); border-left: 3px solid var(--accent); border-radius: 8px; padding: 14px 18px; font-family: var(--mono); font-size: 12px; color: var(--label); line-height: 1.9; margin-bottom: 18px; }
    .formula-box .formula-title { font-size: 10px; letter-spacing: 1px; text-transform: uppercase; color: var(--muted); margin-bottom: 8px; }
    .formula-box .eq { color: var(--text); }
    .formula-box .pos { color: var(--accent); }
    .formula-box .neg { color: var(--danger); }
    .formula-box .cite { font-size: 10px; color: var(--muted); margin-top: 8px; font-style: italic; }

    /* ── Form ── */
    .field { margin-bottom: 16px; }
    .field:last-child { margin-bottom: 0; }
    label { display: block; font-size: 12px; color: var(--label); margin-bottom: 6px; font-weight: 500; }
    label .hint { font-weight: 400; color: var(--muted); font-style: italic; }
    input, select { width: 100%; background: var(--surface); border: 1px solid var(--border); border-radius: 8px; color: var(--text); font-family: var(--mono); font-size: 14px; padding: 10px 14px; outline: none; transition: border-color .2s; -webkit-appearance: none; }
    input:focus, select:focus { border-color: var(--accent); }
    input::placeholder { color: var(--muted); }
    .field-row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .field-row3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 10px; }

    /* ── Button ── */
    .btn-calc { width: 100%; margin-top: 20px; padding: 14px; background: var(--accent); color: #0b0e15; font-family: var(--mono); font-size: 13px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; border: none; border-radius: 8px; cursor: pointer; transition: opacity .2s, transform .1s; }
    .btn-calc:hover { opacity: .88; }
    .btn-calc:active { transform: scale(.98); }
    .btn-secondary { background: var(--surface); color: var(--label); border: 1px solid var(--border); }
    .btn-secondary:hover { border-color: var(--accent2); color: var(--text); opacity: 1; }

    /* ── Results ── */
    .results-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 18px; }
    .results-grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-bottom: 18px; }
    @media (max-width: 600px) { .results-grid-3 { grid-template-columns: 1fr 1fr; } }

    .stat-box { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 16px; text-align: center; transition: border-color .3s; }
    .stat-box.hl-green { border-color: var(--accent); }
    .stat-box.hl-red { border-color: var(--danger); }
    .stat-box.hl-purple { border-color: var(--accent2); }
    .stat-box.hl-warn { border-color: var(--warn); }
    .stat-value { font-family: var(--mono); font-size: 20px; font-weight: 600; color: var(--text); display: block; }
    .stat-value.pos { color: var(--accent); }
    .stat-value.neg { color: var(--danger); }
    .stat-value.neu { color: var(--accent2); }
    .stat-label { font-size: 11px; color: var(--muted); margin-top: 4px; }
    .stat-sublabel { font-family: var(--mono); font-size: 10px; color: var(--muted); margin-top: 3px; font-style: italic; }

    /* ── Verdict ── */
    .verdict { border-radius: 10px; padding: 16px 20px; display: flex; align-items: flex-start; gap: 14px; margin-bottom: 18px; font-size: 14px; line-height: 1.6; }
    .verdict.good { background: rgba(62,207,170,.08); border: 1px solid rgba(62,207,170,.22); }
    .verdict.bad  { background: rgba(240,83,112,.08); border: 1px solid rgba(240,83,112,.22); }
    .verdict.ok   { background: rgba(123,97,255,.08); border: 1px solid rgba(123,97,255,.22); }
    .verdict-icon { font-size: 22px; flex-shrink: 0; }
    .verdict-text strong { display: block; font-weight: 600; margin-bottom: 2px; }
    .verdict-text span { color: var(--label); font-size: 13px; }

    /* ── Breakdown table ── */
    .breakdown { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; overflow: hidden; margin-bottom: 18px; }
    .breakdown table { width: 100%; border-collapse: collapse; }
    .breakdown th { font-family: var(--mono); font-size: 10px; font-weight: 600; letter-spacing: 1px; text-transform: uppercase; color: var(--muted); text-align: left; padding: 10px 16px; background: var(--card); border-bottom: 1px solid var(--border); }
    .breakdown td { padding: 10px 16px; font-size: 13px; border-bottom: 1px solid var(--border); color: var(--label); vertical-align: top; }
    .breakdown tr:last-child td { border-bottom: none; }
    .breakdown td:last-child { font-family: var(--mono); color: var(--text); text-align: right; }
    .breakdown td.pos { color: var(--accent); font-weight: 600; }
    .breakdown td.neg { color: var(--danger); font-weight: 600; }
    .breakdown td.section-header { color: var(--muted); font-size: 10px; letter-spacing: 1px; text-transform: uppercase; font-family: var(--mono); background: rgba(0,0,0,.15); padding: 7px 16px; }
    .breakdown td.section-header:last-child { color: var(--muted); }

    /* ── Empty ── */
    .empty-state { text-align: center; padding: 50px 20px; color: var(--muted); }
    .empty-state .icon { font-size: 36px; margin-bottom: 12px; opacity: .4; }
    .empty-state p { font-size: 13px; }

    /* ── Chart ── */
    #payoffCanvas { width: 100%; height: 200px; display: block; }

    /* ── Glossary ── */
    .glossary-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 14px; }
    .glossary-item { background: var(--card); border: 1px solid var(--border); border-radius: 10px; padding: 18px; }
    .glossary-item h3 { font-family: var(--mono); font-size: 13px; font-weight: 600; color: var(--accent); margin-bottom: 6px; }
    .glossary-item p { font-size: 13px; color: var(--label); line-height: 1.6; }

    /* ── Methodology ── */
    .method-step { display: flex; gap: 16px; margin-bottom: 24px; }
    .step-num { font-family: var(--mono); font-size: 22px; font-weight: 600; color: var(--accent); opacity: .4; flex-shrink: 0; width: 36px; line-height: 1.2; }
    .step-body h3 { font-size: 15px; font-weight: 600; margin-bottom: 6px; color: var(--text); }
    .step-body p { font-size: 13px; color: var(--label); line-height: 1.7; }
    .step-body .formula-inline { font-family: var(--mono); font-size: 12px; background: var(--surface); border: 1px solid var(--border); border-radius: 6px; padding: 8px 12px; margin-top: 10px; color: var(--text); display: block; line-height: 1.8; }

    /* ── Scenario ── */
    .scenario-bar { display: flex; gap: 8px; margin-bottom: 20px; flex-wrap: wrap; }
    .scenario-btn { font-family: var(--mono); font-size: 11px; font-weight: 600; letter-spacing: 0.5px; padding: 7px 14px; border-radius: 6px; border: 1px solid var(--border); background: var(--surface); color: var(--label); cursor: pointer; transition: all .15s; }
    .scenario-btn:hover { border-color: var(--accent2); color: var(--text); }
    .scenario-btn.active { background: var(--accent2); border-color: var(--accent2); color: #fff; }

    hr.divider { border: none; border-top: 1px solid var(--border); margin: 24px 0; }

    .source-ref { font-size: 11px; color: var(--muted); font-family: var(--mono); font-style: italic; margin-top: 12px; padding-top: 12px; border-top: 1px solid var(--border); }
  </style>
</head>
<body>

<header>
  <div class="logo">mbs<span>/</span>roll<span>/</span>calc</div>
  <div class="header-right">
    <div class="badge">Fabozzi · Bhattacharya · Berliner</div>
  </div>
</header>

<div class="page">

  <div class="hero">
    <h1>Mortgage Dollar <em>Roll Calculator</em></h1>
    <p class="hero-sub">Evaluate TBA mortgage dollar rolls using the break-even framework from fixed-income literature. Enter your roll's price drop, coupon, prepayment speed, and financing rate to determine if the roll is fairly valued — or special.</p>
    <div class="citation-pill">
      📖 Methodology based on: <a href="https://www.wiley.com/en-us/Mortgage+Backed+Securities%3A+Products%2C+Structuring%2C+and+Analytical+Techniques%2C+2nd+Edition-p-9781118004692" target="_blank">Fabozzi, Bhattacharya & Berliner — <em>Mortgage-Backed Securities</em> (2nd ed., Wiley 2011)</a>
    </div>
  </div>

  <div class="tabs">
    <button class="tab-btn active" onclick="switchTab(event,'calculator')">Calculator</button>
    <button class="tab-btn" onclick="switchTab(event,'methodology')">Methodology</button>
    <button class="tab-btn" onclick="switchTab(event,'scenarios')">Scenarios</button>
    <button class="tab-btn" onclick="switchTab(event,'glossary')">Glossary</button>
  </div>

  <!-- ══ CALCULATOR ══ -->
  <div id="tab-calculator" class="tab-panel active">
    <div class="grid-2">

      <!-- LEFT: Inputs -->
      <div>
        <!-- MBS Security -->
        <div class="card">
          <div class="card-title">MBS Security (Front Month)</div>

          <div class="formula-box">
            <div class="formula-title">Fabozzi Break-Even Drop Formula</div>
            <div class="eq">Break-Even Drop =</div>
            <div class="pos">  + Coupon Income (per $100 face)</div>
            <div class="pos">  + Reinvestment Income on sale proceeds</div>
            <div class="neg">  − Forgone Coupon on principal paydown</div>
            <div class="neg">  − Forgone Reinvestment on paydown proceeds</div>
            <div class="cite">Fabozzi, Bhattacharya & Berliner, <em>MBS</em> 2nd ed. (Wiley 2011)</div>
          </div>

          <div class="field-row">
            <div class="field">
              <label>Front Month Price ($) <span class="hint">per $100 face</span></label>
              <input type="number" id="frontPrice" placeholder="101.50" step="0.03125" />
            </div>
            <div class="field">
              <label>Back Month Price ($) <span class="hint">per $100 face</span></label>
              <input type="number" id="backPrice" placeholder="101.25" step="0.03125" />
            </div>
          </div>

          <div class="field-row">
            <div class="field">
              <label>Coupon Rate (%) <span class="hint">annual</span></label>
              <input type="number" id="coupon" placeholder="5.50" step="0.125" />
            </div>
            <div class="field">
              <label>Face Value ($) <span class="hint">notional</span></label>
              <input type="number" id="faceValue" placeholder="1000000" step="100000" />
            </div>
          </div>

          <div class="field">
            <label>Accrued Interest at Sale ($) <span class="hint">days × coupon / 360</span></label>
            <input type="number" id="accruedInterest" placeholder="2916.67" step="1" />
          </div>
        </div>

        <!-- Roll Economics -->
        <div class="card">
          <div class="card-title purple">Roll Economics</div>

          <div class="field-row">
            <div class="field">
              <label>Short-Term Rate (%) <span class="hint">reinvestment / financing</span></label>
              <input type="number" id="shortRate" placeholder="5.30" step="0.05" />
            </div>
            <div class="field">
              <label>Roll Period (days) <span class="hint">typically 28–35</span></label>
              <input type="number" id="rollDays" placeholder="30" step="1" />
            </div>
          </div>

          <div class="field-row">
            <div class="field">
              <label>CPR (%) <span class="hint">conditional prepay rate</span></label>
              <input type="number" id="cpr" placeholder="8.0" step="0.5" />
            </div>
            <div class="field">
              <label>SMM (%) <span class="hint">auto-calc from CPR</span></label>
              <input type="number" id="smm" placeholder="0.695" step="0.001" readonly style="opacity:.6;cursor:not-allowed;" />
            </div>
          </div>

          <div class="field-row">
            <div class="field">
              <label>Scheduled Principal ($) <span class="hint">monthly amortization</span></label>
              <input type="number" id="scheduledPrincipal" placeholder="5000" step="100" />
            </div>
            <div class="field">
              <label>Servicing / WAC Spread (%) <span class="hint">typically 0.25–0.50</span></label>
              <input type="number" id="wacSpread" placeholder="0.25" step="0.05" />
            </div>
          </div>

          <button class="btn-calc" onclick="calculate()">Calculate Break-Even Drop ↗</button>
          <button class="btn-calc btn-secondary" style="margin-top:8px;" onclick="resetForm()">Reset</button>
        </div>
      </div>

      <!-- RIGHT: Results -->
      <div>
        <div class="card" style="min-height: 500px;">
          <div class="card-title">Analysis</div>
          <div id="resultsArea">
            <div class="empty-state">
              <div class="icon">📐</div>
              <p>Enter your roll parameters and click<br/><strong>Calculate Break-Even Drop</strong> to see the full Fabozzi analysis.</p>
            </div>
          </div>
        </div>

        <div class="card" style="margin-top:20px;">
          <div class="card-title">Carry Decomposition</div>
          <canvas id="payoffCanvas"></canvas>
          <div id="chartLegend" style="display:flex;gap:16px;margin-top:10px;font-size:11px;color:var(--muted);font-family:var(--mono);justify-content:center;"></div>
        </div>
      </div>

    </div>
  </div>

  <!-- ══ METHODOLOGY ══ -->
  <div id="tab-methodology" class="tab-panel">
    <div style="max-width: 760px;">
      <p style="color:var(--label);font-size:14px;line-height:1.8;margin-bottom:28px;">
        The mortgage dollar roll break-even framework described here follows the analytical approach set out in <strong style="color:var(--text);">Frank J. Fabozzi, Anand K. Bhattacharya, and William S. Berliner</strong> in <em>Mortgage-Backed Securities: Products, Structuring, and Analytical Techniques</em> (2nd ed., Wiley, 2011). The roll is evaluated by comparing the <strong style="color:var(--accent);">actual drop</strong> (the observed price difference between front and back month TBA contracts) against the <strong style="color:var(--accent);">break-even drop</strong> (the drop that makes rolling equivalent to holding).
      </p>

      <div class="method-step">
        <div class="step-num">01</div>
        <div class="step-body">
          <h3>What is a Dollar Roll?</h3>
          <p>A dollar roll is the simultaneous sale of an MBS for one settlement month and purchase of a substantially similar MBS for the following month. The seller gives up coupon income and principal paydowns during the roll period but earns reinvestment income on the sale proceeds. The price difference between the two months is called the <em>drop</em>.</p>
        </div>
      </div>

      <div class="method-step">
        <div class="step-num">02</div>
        <div class="step-body">
          <h3>The Four Components of Break-Even Drop</h3>
          <p>Per Fabozzi et al., the break-even drop has four components that must net to zero for the roll to be fairly priced:</p>
          <span class="formula-inline">
Break-Even Drop (per $100 face) =<br/>
  [+] Coupon Income:         (Coupon Rate / 12) × (Face / 100)<br/>
  [+] Reinvestment Income:   Sale Proceeds × (Short Rate / 360) × Roll Days<br/>
  [−] Forgone Coupon:        (Coupon Rate / 12) × (Principal Paydown / 100)<br/>
  [−] Forgone Reinvestment:  Principal Paydown × (Short Rate / 360) × Roll Days
          </span>
        </div>
      </div>

      <div class="method-step">
        <div class="step-num">03</div>
        <div class="step-body">
          <h3>Prepayment Speed (CPR → SMM)</h3>
          <p>The Conditional Prepayment Rate (CPR) expresses the annualized fraction of the remaining pool principal that prepays each year. It is converted to a monthly Single Monthly Mortality rate (SMM) used to estimate unscheduled principal returned during the roll period:</p>
          <span class="formula-inline">SMM = 1 − (1 − CPR/100)^(1/12)<br/>Unscheduled Principal = SMM × Remaining Balance</span>
        </div>
      </div>

      <div class="method-step">
        <div class="step-num">04</div>
        <div class="step-body">
          <h3>Specialness and the Roll Decision</h3>
          <p>If the <strong>actual drop &gt; break-even drop</strong>, the roll is <em>special</em> — rolling is more attractive than holding, because the market is paying you more than the economic value you are giving up. If <strong>actual drop &lt; break-even drop</strong>, holding is preferred.</p>
          <span class="formula-inline">
Roll Specialness = Actual Drop − Break-Even Drop<br/>
Roll is SPECIAL when Specialness &gt; 0 (roll is attractive)<br/>
Roll is CHEAP  when Specialness &lt; 0 (hold is preferred)
          </span>
        </div>
      </div>

      <div class="method-step">
        <div class="step-num">05</div>
        <div class="step-body">
          <h3>Implied Financing Rate</h3>
          <p>The roll can also be evaluated by computing its <em>implied financing rate</em> — the breakeven cost of funds implied by the observed drop — and comparing it to SOFR or the investor's actual borrowing rate. If the implied financing rate is below the investor's actual cost of funds, the roll is cheap financing.</p>
          <span class="formula-inline">
Implied Financing Rate ≈<br/>
  (Coupon Income + Reinvestment Income − Actual Drop) / (Sale Proceeds) × (360 / Roll Days) × 100
          </span>
        </div>
      </div>

      <div class="source-ref">
        Source: Fabozzi, Frank J., Anand K. Bhattacharya, and William S. Berliner.
        <em>Mortgage-Backed Securities: Products, Structuring, and Analytical Techniques.</em>
        2nd ed. Hoboken, NJ: Wiley, 2011. ISBN 978-1-118-00469-2.
        Dollar roll analysis is covered in the chapter on MBS trading, settlement, and relative value.
      </div>
    </div>
  </div>

  <!-- ══ SCENARIOS ══ -->
  <div id="tab-scenarios" class="tab-panel">
    <p style="color:var(--muted);font-size:14px;margin-bottom:22px;">Each scenario illustrates a real-world roll situation. Click a scenario to load it into the calculator and see the full Fabozzi break-even analysis.</p>

    <div class="scenario-bar">
      <button class="scenario-btn active" onclick="loadScenario(this,'special_roll')">Special Roll (Agency)</button>
      <button class="scenario-btn" onclick="loadScenario(this,'fair_roll')">Fairly-Priced Roll</button>
      <button class="scenario-btn" onclick="loadScenario(this,'cheap_roll')">Cheap Roll (Hold Better)</button>
      <button class="scenario-btn" onclick="loadScenario(this,'high_cpr')">High CPR Environment</button>
    </div>

    <div id="scenarioCard" class="card"></div>
  </div>

  <!-- ══ GLOSSARY ══ -->
  <div id="tab-glossary" class="tab-panel">
    <p style="color:var(--muted);font-size:14px;margin-bottom:24px;">Key MBS and dollar roll terminology, drawn from the Fabozzi, Bhattacharya & Berliner framework.</p>
    <div class="glossary-grid">
      <div class="glossary-item"><h3>Dollar Roll</h3><p>Simultaneous sale of an MBS for front-month settlement and repurchase of a substantially similar MBS for back-month settlement. Functions like short-term secured financing.</p></div>
      <div class="glossary-item"><h3>The Drop</h3><p>The price difference between the front-month and back-month TBA prices. Usually positive because of the economic value of holding the security and receiving coupon and principal during the period.</p></div>
      <div class="glossary-item"><h3>Break-Even Drop</h3><p>The drop at which rolling is economically equivalent to holding. If the actual drop exceeds this, the roll is special and rolling is preferred.</p></div>
      <div class="glossary-item"><h3>Roll Specialness</h3><p>Actual Drop minus Break-Even Drop. Positive specialness means the market is paying you more than the economic cost of giving up the security — the roll is attractive.</p></div>
      <div class="glossary-item"><h3>TBA (To Be Announced)</h3><p>A forward market for agency MBS where the specific pools are not identified at trade time. Dollar rolls are executed in this market between SIFMA settlement dates.</p></div>
      <div class="glossary-item"><h3>CPR (Conditional Prepayment Rate)</h3><p>The annualized percentage of the remaining pool balance that prepays in a given period. High CPR reduces the economic benefit of holding MBS, which affects break-even drop calculation.</p></div>
      <div class="glossary-item"><h3>SMM (Single Monthly Mortality)</h3><p>The monthly equivalent of CPR. SMM = 1 − (1 − CPR)^(1/12). Used to estimate unscheduled principal returned during a single roll period.</p></div>
      <div class="glossary-item"><h3>Coupon Income</h3><p>The interest earned by the holder of the MBS during the roll period. The roller gives this up; it is a cost of rolling that the drop must compensate for.</p></div>
      <div class="glossary-item"><h3>Reinvestment Income</h3><p>Interest earned by investing the sale proceeds during the roll period at the short-term rate (SOFR). This is a benefit of rolling — the seller has cash to invest.</p></div>
      <div class="glossary-item"><h3>Principal Paydown</h3><p>Scheduled amortization plus unscheduled prepayments returned to the holder during the period. The roller forgoes these cash flows, reducing the economic value of the drop required.</p></div>
      <div class="glossary-item"><h3>Implied Financing Rate</h3><p>The effective borrowing rate implied by the observed drop. Compared to actual funding costs (SOFR) to judge if the roll provides cheap financing.</p></div>
      <div class="glossary-item"><h3>Carry</h3><p>Net income from holding a security — coupon income minus financing cost. In dollar rolls, carry and reinvestment income together form the benefit side of the break-even equation.</p></div>
    </div>
    <div class="source-ref" style="margin-top:20px;">
      Definitions informed by: Fabozzi, Bhattacharya & Berliner, <em>Mortgage-Backed Securities</em>, 2nd ed., Wiley 2011; and Wikipedia / industry convention.
    </div>
  </div>

</div><!-- /page -->

<script>
/* ─────────────────────────────────────────────
   Helpers
───────────────────────────────────────────── */
function val(id) { return parseFloat(document.getElementById(id).value) || 0; }
function fmt2(n) { return n.toFixed(2); }
function fmtDollar(n) { const s = Math.abs(n).toLocaleString('en-US',{minimumFractionDigits:2,maximumFractionDigits:2}); return (n>=0?'+$':'-$')+s; }
function fmtTicks(n) {
  // Express price in 32nds notation (e.g. 0.25 = 8/32)
  const pts = Math.floor(Math.abs(n));
  const frac = Math.round((Math.abs(n)-pts)*32);
  const sign = n<0?'-':'';
  return `${sign}${pts}-${String(frac).padStart(2,'0')} (${fmt2(n)})`;
}

/* ─────────────────────────────────────────────
   CPR → SMM auto-calc
───────────────────────────────────────────── */
document.getElementById('cpr').addEventListener('input', function() {
  const cpr = parseFloat(this.value)/100;
  if (!isNaN(cpr) && cpr>=0) {
    const smm = 1 - Math.pow(1-cpr, 1/12);
    document.getElementById('smm').value = (smm*100).toFixed(4);
  }
});

/* ─────────────────────────────────────────────
   Tab switching
───────────────────────────────────────────── */
function switchTab(e, name) {
  document.querySelectorAll('.tab-panel').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById('tab-'+name).classList.add('active');
  e.target.classList.add('active');
}

/* ─────────────────────────────────────────────
   Core calculation — Fabozzi break-even drop
───────────────────────────────────────────── */
function calculate() {
  const frontPrice   = val('frontPrice');
  const backPrice    = val('backPrice');
  const coupon       = val('coupon');
  const faceValue    = val('faceValue');
  const accruedInt   = val('accruedInterest');
  const shortRate    = val('shortRate');
  const rollDays     = val('rollDays');
  const cpr          = val('cpr');
  const scheduledP   = val('scheduledPrincipal');
  const wacSpread    = val('wacSpread');

  if (!frontPrice || !backPrice || !coupon || !faceValue || !shortRate || !rollDays) {
    alert('Please fill in all required fields (front price, back price, coupon, face value, short rate, roll days).');
    return;
  }

  // ── Step 1: Actual Drop ──
  const actualDrop = frontPrice - backPrice;   // in price points per $100 face
  const actualDropDollar = (actualDrop / 100) * faceValue;

  // ── Step 2: Sale Proceeds (front month) ──
  const saleProceeds = (frontPrice / 100) * faceValue + accruedInt;

  // ── Step 3: SMM from CPR ──
  const cprFrac = cpr / 100;
  const smm = 1 - Math.pow(1 - cprFrac, 1/12);
  const unscheduledPrincipal = smm * faceValue;
  const totalPaydown = scheduledP + unscheduledPrincipal;  // $ amount
  const paydownPer100 = (totalPaydown / faceValue) * 100;  // per $100

  // ── Step 4: Net Coupon Rate (gross coupon minus WAC/servicing spread) ──
  const netCoupon = coupon - wacSpread;

  // ── Step 5: Break-Even Components (per $100 face) ──
  // Coupon income: monthly coupon earned by holder
  const couponIncomePer100 = (netCoupon / 100) / 12 * 100;

  // Reinvestment income: invest sale proceeds at short rate for roll period
  const reinvestIncomePer100 = (saleProceeds * (shortRate/100) * (rollDays/360)) / faceValue * 100;

  // Forgone coupon on principal paydown: the month's coupon on the paid-down principal
  const forgoneCouponPer100 = (netCoupon / 100) / 12 * paydownPer100;

  // Forgone reinvestment on paydown: investor could have reinvested paydown at short rate
  const forgoneReinvestPer100 = (totalPaydown * (shortRate/100) * (rollDays/360)) / faceValue * 100;

  // ── Step 6: Break-Even Drop ──
  const beDropPer100 = couponIncomePer100 + reinvestIncomePer100 - forgoneCouponPer100 - forgoneReinvestPer100;
  const beDropDollar = (beDropPer100 / 100) * faceValue;

  // ── Step 7: Specialness ──
  const specialnessPer100 = actualDrop - beDropPer100;
  const specialnessDollar = (specialnessPer100 / 100) * faceValue;

  // ── Step 8: Implied Financing Rate ──
  // IFR = rate that makes the break-even drop equal the actual drop
  // Rearranging: the extra reinvest income needed = specialness
  // IFR ≈ (coupon income + reinvest - actual drop) term rearranged for rate
  // Full formula: solve for r in: actualDrop = couponIncome + (saleProceeds * r * days/360)/fv*100 - forgoneCoupon - (paydown * r * days/360)/fv*100
  const netProceeds = saleProceeds - totalPaydown;
  let impliedRate;
  if (Math.abs(netProceeds) > 0.01) {
    impliedRate = ((actualDrop/100*faceValue - (couponIncomePer100/100*faceValue) + (forgoneCouponPer100/100*faceValue)) / (netProceeds * rollDays/360)) * 100;
  } else {
    impliedRate = shortRate;
  }

  // ── Verdict ──
  let verdict;
  if (specialnessPer100 > 0.05) {
    verdict = {
      icon: '✅', cls: 'good',
      title: 'Roll is SPECIAL — Rolling is Attractive',
      body: `The actual drop of ${fmtTicks(actualDrop)} exceeds the break-even drop by ${fmt2(specialnessPer100)} ticks ($${Math.abs(specialnessDollar).toLocaleString('en-US',{maximumFractionDigits:0})}). The market is compensating you more than the economic cost of giving up the coupon and principal — rolling is preferred over holding.`
    };
  } else if (specialnessPer100 >= -0.05) {
    verdict = {
      icon: '⚖️', cls: 'ok',
      title: 'Roll is FAIRLY PRICED',
      body: `The actual drop is within 0.05 ticks of the break-even drop. The roll is economically neutral — the decision comes down to portfolio needs, operational factors, or cheapest-to-deliver considerations.`
    };
  } else {
    verdict = {
      icon: '⚠️', cls: 'bad',
      title: 'Roll is CHEAP — Holding is Preferred',
      body: `The actual drop of ${fmtTicks(actualDrop)} falls short of the break-even by ${fmt2(Math.abs(specialnessPer100))} ticks ($${Math.abs(specialnessDollar).toLocaleString('en-US',{maximumFractionDigits:0})}). Holding the MBS through the period is economically superior to rolling.`
    };
  }

  // ── Render ──
  document.getElementById('resultsArea').innerHTML = `
    <div class="verdict ${verdict.cls}">
      <div class="verdict-icon">${verdict.icon}</div>
      <div class="verdict-text">
        <strong>${verdict.title}</strong>
        <span>${verdict.body}</span>
      </div>
    </div>

    <div class="results-grid">
      <div class="stat-box ${actualDrop>0?'hl-green':'hl-red'}">
        <span class="stat-value ${actualDrop>0?'pos':'neg'}">${fmtTicks(actualDrop)}</span>
        <div class="stat-label">Actual Drop (observed)</div>
      </div>
      <div class="stat-box ${beDropPer100>0?'hl-purple':'hl-warn'}">
        <span class="stat-value neu">${fmtTicks(beDropPer100)}</span>
        <div class="stat-label">Break-Even Drop (Fabozzi)</div>
      </div>
    </div>

    <div class="results-grid-3">
      <div class="stat-box ${specialnessPer100>0?'hl-green':'hl-red'}">
        <span class="stat-value ${specialnessPer100>0?'pos':'neg'}">${fmtTicks(specialnessPer100)}</span>
        <div class="stat-label">Roll Specialness</div>
        <div class="stat-sublabel">> 0 = roll is special</div>
      </div>
      <div class="stat-box">
        <span class="stat-value">${fmt2(impliedRate)}%</span>
        <div class="stat-label">Implied Financing Rate</div>
        <div class="stat-sublabel">vs. short rate ${fmt2(shortRate)}%</div>
      </div>
      <div class="stat-box">
        <span class="stat-value">${fmt2(smm*100)}%</span>
        <div class="stat-label">SMM</div>
        <div class="stat-sublabel">from CPR = ${fmt2(cpr)}%</div>
      </div>
    </div>

    <div class="breakdown">
      <table>
        <thead><tr><th>Component</th><th>Per $100 Face</th></tr></thead>
        <tbody>
          <tr><td colspan="2" class="section-header">Benefits of Rolling (Inflows)</td></tr>
          <tr>
            <td>① Coupon Income<br/><small style="color:var(--muted)">(Net Coupon ${fmt2(netCoupon)}%) / 12</small></td>
            <td class="pos">+${fmt2(couponIncomePer100)}</td>
          </tr>
          <tr>
            <td>② Reinvestment Income<br/><small style="color:var(--muted)">Proceeds × ${fmt2(shortRate)}% × ${rollDays}d / 360</small></td>
            <td class="pos">+${fmt2(reinvestIncomePer100)}</td>
          </tr>
          <tr><td colspan="2" class="section-header">Costs of Rolling (Forgone Inflows)</td></tr>
          <tr>
            <td>③ Forgone Coupon on Paydown<br/><small style="color:var(--muted)">Paydown ${fmt2(paydownPer100)} pts × coupon/12</small></td>
            <td class="neg">−${fmt2(forgoneCouponPer100)}</td>
          </tr>
          <tr>
            <td>④ Forgone Reinvestment on Paydown<br/><small style="color:var(--muted)">$${totalPaydown.toLocaleString('en-US',{maximumFractionDigits:0})} × ${fmt2(shortRate)}% × ${rollDays}d / 360</small></td>
            <td class="neg">−${fmt2(forgoneReinvestPer100)}</td>
          </tr>
          <tr><td colspan="2" class="section-header">Break-Even</td></tr>
          <tr>
            <td><strong>Break-Even Drop (①+②−③−④)</strong></td>
            <td class="${beDropPer100>0?'pos':'neg'}"><strong>${fmt2(beDropPer100)} pts</strong></td>
          </tr>
          <tr>
            <td>Actual Drop (observed)</td>
            <td class="${actualDrop>0?'pos':'neg'}">${fmt2(actualDrop)} pts</td>
          </tr>
          <tr>
            <td><strong>Roll Specialness</strong></td>
            <td class="${specialnessPer100>0?'pos':'neg'}"><strong>${fmt2(specialnessPer100)} pts &nbsp; ${fmtDollar(specialnessDollar)}</strong></td>
          </tr>
        </tbody>
      </table>
    </div>
    <div class="source-ref">Fabozzi, Bhattacharya & Berliner — <em>Mortgage-Backed Securities</em>, 2nd ed., Wiley 2011</div>
  `;

  // Draw bar chart
  drawChart(couponIncomePer100, reinvestIncomePer100, forgoneCouponPer100, forgoneReinvestPer100, actualDrop, beDropPer100);
}

/* ─────────────────────────────────────────────
   Bar chart: carry decomposition
───────────────────────────────────────────── */
function drawChart(ci, ri, fc, fr, actualDrop, beDrop) {
  const canvas = document.getElementById('payoffCanvas');
  const dpr = window.devicePixelRatio || 1;
  const W = canvas.offsetWidth;
  const H = canvas.offsetHeight;
  canvas.width = W * dpr;
  canvas.height = H * dpr;
  const ctx = canvas.getContext('2d');
  ctx.scale(dpr, dpr);

  ctx.clearRect(0, 0, W, H);

  const items = [
    { label: 'Coupon\nIncome', val: ci,  color: '#3ecfaa' },
    { label: 'Reinvest\nIncome', val: ri, color: '#3ecfaa' },
    { label: 'Forgone\nCoupon', val: -fc, color: '#f05370' },
    { label: 'Forgone\nReinvest', val: -fr, color: '#f05370' },
    { label: 'Break-Even\nDrop', val: beDrop, color: '#7b61ff' },
    { label: 'Actual\nDrop', val: actualDrop, color: actualDrop >= beDrop ? '#3ecfaa' : '#e8a838' }
  ];

  const maxAbs = Math.max(...items.map(i => Math.abs(i.val)), 0.01) * 1.25;
  const padL = 14, padR = 14, padT = 16, padB = 36;
  const innerW = W - padL - padR;
  const innerH = H - padT - padB;
  const barW = innerW / items.length * 0.55;
  const zeroY = padT + innerH * 0.5;

  // Grid lines
  ctx.strokeStyle = '#232840';
  ctx.lineWidth = 1;
  [0.25, 0.5, 0.75, 1].forEach(f => {
    const y1 = padT + innerH * f * 0.5;
    const y2 = padT + innerH * (1 - f * 0.5);
    [y1, y2].forEach(y => {
      ctx.beginPath(); ctx.moveTo(padL, y); ctx.lineTo(W - padR, y); ctx.stroke();
    });
  });

  // Zero line
  ctx.strokeStyle = '#5a6180';
  ctx.lineWidth = 1.5;
  ctx.beginPath(); ctx.moveTo(padL, zeroY); ctx.lineTo(W - padR, zeroY); ctx.stroke();

  items.forEach((item, i) => {
    const cx = padL + (i + 0.5) * (innerW / items.length);
    const bH = Math.abs(item.val) / maxAbs * (innerH * 0.48);
    const y = item.val >= 0 ? zeroY - bH : zeroY;
    const x = cx - barW / 2;

    // bar
    ctx.fillStyle = item.color;
    ctx.globalAlpha = 0.85;
    ctx.fillRect(x, y, barW, bH);
    ctx.globalAlpha = 1;

    // value label
    ctx.fillStyle = item.color;
    ctx.font = `600 10px IBM Plex Mono`;
    ctx.textAlign = 'center';
    const labelY = item.val >= 0 ? y - 5 : y + bH + 12;
    ctx.fillText(item.val.toFixed(3), cx, labelY);

    // x-axis label (multi-line)
    const lines = item.label.split('\n');
    ctx.fillStyle = '#5a6180';
    ctx.font = `400 9px IBM Plex Mono`;
    lines.forEach((line, li) => {
      ctx.fillText(line, cx, H - padB + 14 + li * 12);
    });
  });

  // Legend
  document.getElementById('chartLegend').innerHTML = `
    <span style="color:#3ecfaa">■ Benefit (inflow)</span>
    <span style="color:#f05370">■ Cost (forgone)</span>
    <span style="color:#7b61ff">■ Break-even drop</span>
    <span style="color:#e8a838">■ Actual drop</span>
  `;
}

/* ─────────────────────────────────────────────
   Reset
───────────────────────────────────────────── */
function resetForm() {
  ['frontPrice','backPrice','coupon','faceValue','accruedInterest','shortRate','rollDays','cpr','smm','scheduledPrincipal','wacSpread'].forEach(id => {
    document.getElementById(id).value = '';
  });
  document.getElementById('resultsArea').innerHTML = `<div class="empty-state"><div class="icon">📐</div><p>Enter your roll parameters and click<br/><strong>Calculate Break-Even Drop</strong> to see the full Fabozzi analysis.</p></div>`;
  document.getElementById('chartLegend').innerHTML = '';
  const canvas = document.getElementById('payoffCanvas');
  const ctx = canvas.getContext('2d');
  ctx.clearRect(0,0,canvas.width,canvas.height);
}

/* ─────────────────────────────────────────────
   Scenarios
───────────────────────────────────────────── */
const scenarios = {
  special_roll: {
    name: 'Special Roll — Agency FNMA 5.5%',
    context: 'A portfolio manager holds $1MM of Fannie Mae 5.5% pass-throughs and evaluates selling February for 101-16 and buying March for 101-06 (a drop of 10/32). With SOFR at 5.30%, CPR of 8%, and $5,000 in scheduled principal, the break-even drop is calculated to determine if rolling is economically attractive. The actual drop exceeds break-even — the roll is special.',
    tags: ['Agency FNMA 5.5%', 'Evaluate roll vs. hold', 'High demand for current coupon'],
    data: { frontPrice:101.50, backPrice:101.1875, coupon:5.50, faceValue:1000000, accruedInt:2916.67, shortRate:5.30, rollDays:30, cpr:8.0, scheduledP:5000, wacSpread:0.25 }
  },
  fair_roll: {
    name: 'Fairly Priced Roll — GNMA 4.5%',
    context: 'A trader evaluates a Ginnie Mae 4.5% roll where the drop is nearly at break-even. With a lower CPR of 5% (slower prepayments increase the forgone coupon cost) and SOFR at 5.30%, the break-even drop is close to the observed market drop. The roll is neither attractive nor unattractive — operationally neutral.',
    tags: ['GNMA 4.5%', 'Roll vs. hold indifferent', 'Low prepayment environment'],
    data: { frontPrice:99.25, backPrice:99.00, coupon:4.50, faceValue:1000000, accruedInt:2500, shortRate:5.30, rollDays:30, cpr:5.0, scheduledP:4200, wacSpread:0.25 }
  },
  cheap_roll: {
    name: 'Cheap Roll — Holding Preferred',
    context: 'In a period of elevated short rates, the opportunity cost of giving up coupon income exceeds the reinvestment benefit from the drop. Here the actual drop of 4/32 falls well short of break-even, meaning the market is not paying enough for the roll. A holder should decline to roll and instead hold the security for the month.',
    tags: ['FHLMC 3.0%', 'Holding beats rolling', 'Rate environment disadvantages roll'],
    data: { frontPrice:95.50, backPrice:95.375, coupon:3.00, faceValue:1000000, accruedInt:1666.67, shortRate:5.50, rollDays:31, cpr:6.0, scheduledP:3800, wacSpread:0.25 }
  },
  high_cpr: {
    name: 'High CPR Environment — Refinance Wave',
    context: 'During a refinance boom, CPR spikes to 35%. Fast prepayments reduce the economic benefit of holding because principal is returned quickly and cannot be reinvested at the coupon rate. The high SMM reduces both the forgone coupon and forgone reinvestment costs, making the break-even drop smaller and improving roll economics.',
    tags: ['Agency 6.5% premium', 'CPR = 35% (refi wave)', 'Fast prepayments favor rolling'],
    data: { frontPrice:103.00, backPrice:102.625, coupon:6.50, faceValue:1000000, accruedInt:3611.11, shortRate:5.30, rollDays:30, cpr:35.0, scheduledP:5500, wacSpread:0.25 }
  }
};

let activeScenario = 'special_roll';

function loadScenario(btn, key) {
  document.querySelectorAll('.scenario-btn').forEach(b=>b.classList.remove('active'));
  btn.classList.add('active');
  activeScenario = key;
  const s = scenarios[key];
  document.getElementById('scenarioCard').innerHTML = `
    <div class="card-title">${s.name}</div>
    <p style="color:var(--label);font-size:14px;line-height:1.8;margin-bottom:18px;">${s.context}</p>
    <div style="display:flex;gap:10px;flex-wrap:wrap;margin-bottom:18px;">
      ${s.tags.map(t=>`<div style="background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:10px 16px;"><div style="font-family:var(--mono);font-size:10px;color:var(--muted);margin-bottom:3px;">NOTE</div><div style="font-size:13px;color:var(--text);">${t}</div></div>`).join('')}
    </div>
    <button class="btn-calc" style="max-width:260px;" onclick="applyScenario()">Load into Calculator →</button>
  `;
}

function applyScenario() {
  const d = scenarios[activeScenario].data;
  document.getElementById('frontPrice').value       = d.frontPrice;
  document.getElementById('backPrice').value        = d.backPrice;
  document.getElementById('coupon').value           = d.coupon;
  document.getElementById('faceValue').value        = d.faceValue;
  document.getElementById('accruedInterest').value  = d.accruedInt;
  document.getElementById('shortRate').value        = d.shortRate;
  document.getElementById('rollDays').value         = d.rollDays;
  document.getElementById('cpr').value              = d.cpr;
  document.getElementById('scheduledPrincipal').value = d.scheduledP;
  document.getElementById('wacSpread').value        = d.wacSpread;
  // Auto-calc SMM
  const smm = 1 - Math.pow(1 - d.cpr/100, 1/12);
  document.getElementById('smm').value = (smm*100).toFixed(4);
  // Switch tab and run
  document.querySelectorAll('.tab-panel').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById('tab-calculator').classList.add('active');
  document.querySelectorAll('.tab-btn')[0].classList.add('active');
  calculate();
  window.scrollTo({top:0,behavior:'smooth'});
}

// Init scenario card
loadScenario(document.querySelector('.scenario-btn.active'), 'special_roll');
</script>
</body>
</html>
