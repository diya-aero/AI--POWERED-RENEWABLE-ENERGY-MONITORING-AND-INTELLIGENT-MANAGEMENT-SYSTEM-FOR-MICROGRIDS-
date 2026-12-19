# AI--POWERED-RENEWABLE-ENERGY-MONITORING-AND-INTELLIGENT-MANAGEMENT-SYSTEM-FOR-MICROGRIDS-
Microgrids face challenges in balancing renewable energy generation, electricity consumption and battery storage. This project develops an AI-powered system to monitor energy usage, predict demand, detect shortages and surplus, and recommend efficient energy management strategies to reduce wastage and improve clean energy utilisation.

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>GridWise | AI Microgrid Demo</title>
<style>
:root{--bg:#f3f7f5;--card:#fff;--ink:#17352d;--muted:#6b7d75;--green:#16845b;--lime:#d9f3a7;--line:#e1ebe5;--orange:#ef9b36;--red:#d94c4c}
*{box-sizing:border-box}body{margin:0;font:15px/1.5 Inter,system-ui,Arial;background:var(--bg);color:var(--ink)}
header{background:linear-gradient(120deg,#103e32,#16845b);color:white;padding:22px max(5vw,20px);display:flex;justify-content:space-between;align-items:center;gap:15px;flex-wrap:wrap}
.brand{font-size:22px;font-weight:800;letter-spacing:.4px}.brand span{color:#c9f08a}header small{opacity:.8}
main{max-width:1180px;margin:26px auto;padding:0 18px}.intro{display:flex;justify-content:space-between;align-items:end;gap:12px;flex-wrap:wrap;margin-bottom:18px}
h1{font-size:27px;margin:0 0 3px}p{margin:4px 0;color:var(--muted)}button,select{border:0;border-radius:10px;padding:11px 15px;font-weight:700;cursor:pointer;font-size:14px}
button.primary{background:var(--green);color:white}button.secondary{background:#e7f3ec;color:#176445;border:1px solid #cfe5d7}button:hover{filter:brightness(.96)}
select{background:white;border:1px solid var(--line);color:var(--ink);min-width:170px}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:17px;box-shadow:0 5px 18px #163d2b08}
.metric{font-size:27px;font-weight:800;margin:7px 0 1px}.metric small{font-size:13px;color:var(--muted);font-weight:600}.label{color:var(--muted);font-size:13px}.icon{font-size:20px;float:right}
.section{margin-top:19px}.section h2{font-size:18px;margin:0 0 11px}.two{display:grid;grid-template-columns:1.15fr .85fr;gap:14px}.actions{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
.action{background:#f9fcfa;border:1px solid var(--line);border-radius:12px;padding:13px;text-align:left;color:var(--ink)}.action b{display:block;margin-bottom:3px}.action span{font-size:12px;color:var(--muted);font-weight:500}
canvas{width:100%;height:205px;display:block}.bars{display:flex;align-items:end;gap:13px;height:170px;padding:12px 5px 0;border-bottom:1px solid var(--line)}.barcol{flex:1;text-align:center;font-size:11px;color:var(--muted)}.bar{margin:0 auto 7px;width:min(42px,70%);background:linear-gradient(#8edc9d,#16845b);border-radius:7px 7px 2px 2px}.barcol strong{display:block;color:var(--ink);font-size:12px}
.output{min-height:130px;background:#f8fbf9;border:1px dashed #bcd7c7;border-radius:12px;padding:14px;color:#33594a}.output h3{margin:0 0 6px;font-size:16px}.output ul{margin:6px 0;padding-left:20px}.pill{display:inline-block;border-radius:20px;padding:4px 9px;background:#e3f4e9;color:#176445;font-size:11px;font-weight:800}.warning{background:#fff5e8;color:#945b12}.danger{background:#fff0ef;color:#ad3434}
table{width:100%;border-collapse:collapse;font-size:13px}td,th{text-align:left;padding:10px;border-bottom:1px solid var(--line)}th{color:var(--muted);font-weight:600}
footer{text-align:center;color:var(--muted);font-size:12px;padding:25px}
@media(max-width:760px){.grid{grid-template-columns:repeat(2,1fr)}.two{grid-template-columns:1fr}.actions{grid-template-columns:repeat(2,1fr)}h1{font-size:22px}}@media(max-width:420px){.actions{grid-template-columns:1fr}.metric{font-size:23px}}
</style></head>
<body>
<header><div><div class="brand">⚡ GRID<span>WISE</span></div><small>AI-powered renewable energy monitoring & intelligent management</small></div><div><span class="pill">● DEMO MODE</span></div></header>
<main>
<div class="intro"><div><h1>Microgrid Monitoring Dashboard</h1><p>Live-style sample data for your college campus presentation.</p></div><div><label for="site">Select microgrid&nbsp; </label><select id="site"><option>College Campus</option><option>Hospital</option><option>Industrial Unit</option></select></div></div>
<div class="grid">
<div class="card"><span class="icon">☀️</span><div class="label">Solar generation</div><div class="metric" id="solar">500 <small>kWh/day</small></div><div class="label">Renewable energy produced</div></div>
<div class="card"><span class="icon">🏢</span><div class="label">Electricity consumption</div><div class="metric" id="load">350 <small>kWh/day</small></div><div class="label">Energy used by buildings</div></div>
<div class="card"><span class="icon">🔋</span><div class="label">Battery charge</div><div class="metric" id="battery">80<small>%</small></div><div class="label">Current state of charge</div></div>
<div class="card"><span class="icon">↗️</span><div class="label">Energy balance</div><div class="metric" id="balance">+150 <small>kWh/day</small></div><div class="label">Generation minus consumption</div></div>
</div>
<div class="section two">
<div class="card"><h2>Predicted electricity demand</h2><p>Illustrative AI forecast by time of day</p><div class="bars" id="bars"></div></div>
<div class="card"><h2>Energy overview</h2><p>Daily generation compared with consumption</p><div style="display:flex;gap:18px;align-items:center;margin:20px 0"><div style="flex:1"><div class="label">Generation</div><div class="metric" id="gen2">500</div><div class="label">kWh/day</div></div><div style="flex:1"><div class="label">Consumption</div><div class="metric" id="con2">350</div><div class="label">kWh/day</div></div></div><div style="height:12px;background:#edf2ee;border-radius:20px;overflow:hidden"><div id="usagebar" style="height:100%;width:70%;background:linear-gradient(90deg,#8edc9d,#16845b);border-radius:20px"></div></div><p style="font-size:12px;margin-top:8px">Consumption as a share of generation</p></div>
</div>
<div class="section card"><h2>AI analysis & smart actions</h2><p>Select an action to run a sample analysis. Outputs are simulated for demonstration.</p><div class="actions" style="margin-top:13px">
<button class="action" onclick="analyse()"><b>🧠 Analyse Energy</b><span>Review generation, load and battery</span></button>
<button class="action" onclick="predict()"><b>📈 Predict Future Demand</b><span>View the hourly demand forecast</span></button>
<button class="action" onclick="surplus()"><b>☀️ Detect Energy Surplus</b><span>Identify excess renewable energy</span></button>
<button class="action" onclick="batteryPlan()"><b>🔋 Smart Battery Management</b><span>Get charging and discharging advice</span></button>
<button class="action" onclick="shortage()"><b>⚠️ Energy Shortage Prediction</b><span>Check for potential supply gaps</span></button>
<button class="action" onclick="compare()"><b>🏙️ Compare Microgrids</b><span>Compare three sample sites</span></button>
</div><div class="output" id="output" style="margin-top:14px"><h3>Ready to analyse</h3>Choose any AI action above to display its sample result here.</div></div>
<div class="section card"><div style="display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap"><div><h2 style="margin:0">Energy report</h2><p>Download a printable summary of the selected microgrid.</p></div><button class="primary" onclick="report()">⬇ Generate / Download Report</button></div><div id="reportstatus" class="label" style="margin-top:10px">Report not generated yet.</div></div>
<div class="section card"><h2>How the platform works</h2><table><tr><th>Stage</th><th>System activity</th></tr><tr><td>1. Data collection</td><td>Collect solar generation, electricity use and battery status.</td></tr><tr><td>2. Monitoring</td><td>Display energy information in one dashboard.</td></tr><tr><td>3. AI analysis</td><td>Analyse patterns and estimate future demand.</td></tr><tr><td>4. Decision support</td><td>Detect surplus or shortage and recommend battery actions.</td></tr><tr><td>5. Reporting</td><td>Generate a summary for energy planning.</td></tr></table></div>
</main><footer>GRIDWISE • Academic prototype • All displayed values are sample values, not live measurements.</footer>
<script>
const sites={
"College Campus":{solar:500,load:350,battery:80,forecast:[40,65,80,120]},
"Hospital":{solar:420,load:470,battery:62,forecast:[55,75,95,135]},
"Industrial Unit":{solar:680,load:610,battery:74,forecast:[90,115,145,130]}
};
let current="College Campus";
function data(){return sites[current]}
function render(){let d=data(),bal=d.solar-d.load;document.getElementById('solar').innerHTML=d.solar+' <small>kWh/day</small>';document.getElementById('load').innerHTML=d.load+' <small>kWh/day</small>';document.getElementById('battery').innerHTML=d.battery+'<small>%</small>';document.getElementById('balance').innerHTML=(bal>=0?'+':'')+bal+' <small>kWh/day</small>';document.getElementById('gen2').textContent=d.solar;document.getElementById('con2').textContent=d.load;document.getElementById('usagebar').style.width=Math.min(100,d.load/d.solar*100)+'%';document.getElementById('bars').innerHTML=d.forecast.map((v,i)=>`<div class="barcol"><div class="bar" style="height:${v/150*125}px"></div><strong>${v} kWh</strong>${['9 AM','12 PM','3 PM','6 PM'][i]}</div>`).join('');document.getElementById('output').innerHTML='<h3>Ready to analyse</h3>Choose any AI action above to display its sample result here.'}
function show(title,html,kind=''){document.getElementById('output').innerHTML=`<h3>${title} <span class="pill ${kind}">SAMPLE RESULT</span></h3>${html}`}
function analyse(){let d=data(),b=d.solar-d.load;show('AI energy analysis',`<p>For <b>${current}</b>, generation is <b>${d.solar} kWh/day</b> and consumption is <b>${d.load} kWh/day</b>.</p><ul><li>Energy balance: <b>${b} kWh/day</b>.</li><li>Battery state of charge: <b>${d.battery}%</b>.</li><li>${b>=0?'Potential energy surplus identified.':'Consumption is higher than solar generation; stored or backup energy may be needed.'}</li></ul><p>AI insight: plan energy use around the forecast and available battery capacity.</p>` ,b>=0?'':'warning')}
function predict(){let f=data().forecast;show('Future demand prediction',`<p>Illustrative demand forecast for ${current}:</p><ul>${f.map((v,i)=>`<li><b>${['9 AM','12 PM','3 PM','6 PM'][i]}:</b> ${v} kWh</li>`).join('')}</ul><p>Demand is highest at <b>${f.indexOf(Math.max(...f))===3?'6 PM': ['9 AM','12 PM','3 PM','6 PM'][f.indexOf(Math.max(...f))]}</b>. Consider preserving stored energy for the evening peak.</p>`)}
function surplus(){let d=data(),b=d.solar-d.load;show('Renewable energy surplus detection',b>0?`<p class="pill">Potential surplus: ${b} kWh/day</p><ul><li>Store suitable excess energy in the battery, subject to its capacity.</li><li>Consider shifting flexible loads to periods of high solar generation.</li><li>Avoid unnecessary renewable energy curtailment.</li></ul>`:`<p class="pill warning">No daily surplus: ${b} kWh/day balance</p><ul><li>Prioritise essential loads.</li><li>Use stored energy or an available backup source when needed.</li></ul>`)}
function batteryPlan(){let d=data();show('Smart battery management',`<p>Battery state of charge: <b>${d.battery}%</b>.</p><ul><li>Keep a suitable reserve for the evening demand peak.</li><li>Charge using available solar surplus when battery capacity permits.</li><li>Discharge when renewable generation is insufficient.</li><li>Respect battery operating limits and manufacturer recommendations.</li></ul><p><b>Decision support only:</b> this prototype does not control a real battery.</p>`)}
function shortage(){let d=data(),short=d.load>d.solar;show(short?'Potential energy shortage detected':'No daily energy deficit in this sample',short?`<p class="pill danger">Potential shortage: ${d.load-d.solar} kWh/day before storage/backup</p><ul><li>Preserve battery energy for essential requirements.</li><li>Reduce or reschedule non-essential consumption.</li><li>Check availability of backup energy sources.</li></ul>`:`<p class="pill">Solar generation exceeds daily consumption by ${d.solar-d.load} kWh.</p><p>Still monitor evening demand, weather uncertainty and battery reserve.</p>`,short?'danger':'')}
function compare(){show('Multi-microgrid comparison',`<table><tr><th>Microgrid</th><th>Solar</th><th>Load</th><th>Balance</th><th>Battery</th></tr>${Object.entries(sites).map(([n,d])=>`<tr><td>${n}</td><td>${d.solar}</td><td>${d.load}</td><td>${d.solar-d.load>0?'+':''}${d.solar-d.load} kWh</td><td>${d.battery}%</td></tr>`).join('')}</table><p>All figures are sample daily values. A positive balance indicates potential surplus before storage and system constraints.</p>`)}
function report(){let d=data(),b=d.solar-d.load;let txt=`GRIDWISE - AI MICROGRID ENERGY REPORT\nMicrogrid: ${current}\nAll values are sample demonstration values.\n\nSolar generation: ${d.solar} kWh/day\nElectricity consumption: ${d.load} kWh/day\nBattery charge: ${d.battery}%\nEnergy balance: ${b} kWh/day\n\nPredicted demand:\n${d.forecast.map((v,i)=>`${['9 AM','12 PM','3 PM','6 PM'][i]}: ${v} kWh`).join('\n')}\n\nRecommendations:\n- Store suitable surplus energy where battery capacity permits.\n- Preserve battery reserve for evening demand.\n- Shift flexible loads to periods of high renewable generation.\n- Monitor weather, demand and backup availability.\n\nThis is a simulated academic prototype report, not a live operational forecast.`;let blob=new Blob([txt],{type:'text/plain'}),a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='GridWise_Energy_Report.txt';a.click();URL.revokeObjectURL(a.href);document.getElementById('reportstatus').textContent='Report downloaded as a text file. Use your browser print option if you need a PDF.'}
document.getElementById('site').addEventListener('change',e=>{current=e.target.value;render()});render();
</script></body></html>
