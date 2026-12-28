// prices bot v5 — hourly market snapshot for a private Telegram channel
// Two chart images (Iran / Global), 7-day % change, daily outlook box.
// Sources: TGJU (gold/tether), Kraken (crypto), Yahoo Finance (NVDA),
// alternative.me (Fear & Greed). Charts rendered by QuickChart.
// Secrets (Cloudflare): BOT_TOKEN, CHANNEL_ID, RUN_KEY

const UA = { "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)" };
const num = (s) => parseFloat(String(s).replace(/,/g, ""));
const fmt = (n, d = 0) =>
  n.toLocaleString("en-US", { minimumFractionDigits: d, maximumFractionDigits: d });
const arrow = (c) => (c > 0 ? "🟢 ▲" : c < 0 ? "🔴 ▼" : "➖");
const sign = (c) => (c > 0 ? "+" : "") + c.toFixed(2) + "%";

async function jget(url) {
  const r = await fetch(url, { headers: UA });
  const text = await r.text();
  try {
    return JSON.parse(text);
  } catch {
    throw new Error(url.split("/")[2] + " " + r.status);
  }
}

// ---------- Iran: 18k gold + tether (TGJU, prices in rial -> toman) ----------
async function tgjuHistory(key) {
  try {
    const h = await jget(
      "https://api.tgju.org/v1/market/indicator/summary-table-data/" + key
    );
    return h.data.slice(0, 7).map((x) => num(x[3]) / 10).reverse();
  } catch {
    return [];
  }
}

async function iranMarket() {
  const d = (await jget("https://call1.tgju.org/ajax.json")).current;
  const gold = num(d.geram18.p) / 10;
  const tether = num(d["crypto-tether-irr"].p) / 10;
  let gh = await tgjuHistory("geram18");
  let th = await tgjuHistory("crypto-tether-irr");
  if (gh.length < 2) gh = [gold, gold];
  if (th.length < 2) th = [tether, tether];
  const dayChange = (h) => ((h[h.length - 1] - h[h.length - 2]) / h[h.length - 2]) * 100;
  return { gold, tether, goldChg: dayChange(gh), tetherChg: dayChange(th), gh, th };
}

// ---------- Crypto: BTC/ETH + altcoin scan (Kraken) ----------
async function cryptoMarket() {
  const t = (
    await jget(
      "https://api.kraken.com/0/public/Ticker?pair=XBTUSD,ETHUSD,SOLUSD,XRPUSD,ADAUSD,DOGEUSD,LINKUSD,AVAXUSD,DOTUSD,LTCUSD"
    )
  ).result;

  const coin = async (pair, key) => {
    const p = num(t[key].c[0]);
    const open = num(t[key].o);
    let spark = [p, p];
    try {
      const h = (
        await jget("https://api.kraken.com/0/public/OHLC?pair=" + pair + "&interval=1440")
      ).result;
      spark = Object.values(h)[0].slice(-15).map((x) => num(x[4]));
    } catch {}
    return { p, chg: ((p - open) / open) * 100, spark };
  };

  const altKeys = [
    ["SOL", "SOLUSD"], ["XRP", "XXRPZUSD"], ["ADA", "ADAUSD"], ["DOGE", "XDGUSD"],
    ["LINK", "LINKUSD"], ["AVAX", "AVAXUSD"], ["DOT", "DOTUSD"], ["LTC", "XLTCZUSD"],
  ];
  const alts = altKeys
    .filter(([, k]) => t[k])
    .map(([n, k]) => ({
      n,
      p: num(t[k].c[0]),
      chg: ((num(t[k].c[0]) - num(t[k].o)) / num(t[k].o)) * 100,
    }))
    .sort((a, b) => b.chg - a.chg);

  return { btc: await coin("XBTUSD", "XXBTZUSD"), eth: await coin("ETHUSD", "XETHZUSD"), alts };
}

// ---------- NVDA (Yahoo Finance) ----------
async function nvdaStock() {
  const res = (
    await jget("https://query1.finance.yahoo.com/v8/finance/chart/NVDA?range=1mo&interval=1d")
  ).chart.result[0];
  const closes = res.indicators.quote[0].close.filter((x) => x != null);
  const p = res.meta.regularMarketPrice;
  const prev = closes[closes.length - 2] || res.meta.chartPreviousClose;
  return { p, chg: ((p - prev) / prev) * 100, hist: closes.slice(-7) };
}

// ---------- Fear & Greed index (alternative.me) ----------
async function fearGreed() {
  const d = await jget("https://api.alternative.me/fng/?limit=1");
  const v = parseInt(d.data[0].value, 10);
  const label =
    v <= 24 ? "ترس شدید 😱" : v <= 44 ? "ترس 😨" : v <= 55 ? "خنثی 😐" : v <= 74 ? "طمع 😏" : "طمع شدید 🤑";
  return { v, label };
}

// ---------- Charts (QuickChart, Chart.js v2 config) ----------
const pctSeries = (a) => a.map((x) => +((x / a[0] - 1) * 100).toFixed(2));

async function chartUrl(title, series) {
  const days = [...Array(7)].map((_, i) =>
    new Date(Date.now() - (6 - i) * 864e5).toLocaleDateString("en-US", {
      month: "short",
      day: "numeric",
      timeZone: "Asia/Tehran",
    })
  );
  const rgba = (hex, a) => {
    const n = parseInt(hex.slice(1), 16);
    return `rgba(${(n >> 16) & 255},${(n >> 8) & 255},${n & 255},${a})`;
  };
  const datasets = series.map(([label, data, color]) => {
    const pct = pctSeries(data.slice(-7));
    const total = pct[pct.length - 1];
    return (
      `{label:${JSON.stringify(label + " " + (total > 0 ? "+" : "") + total.toFixed(1) + "%")},` +
      `data:${JSON.stringify(pct)},borderColor:'${color}',` +
      `backgroundColor:getGradientFillHelper('vertical',['${rgba(color, 0.45)}','${rgba(color, 0.02)}']),` +
      `fill:true,lineTension:0.4,pointRadius:0,borderWidth:3}`
    );
  });
  const js =
    `{type:'line',data:{labels:${JSON.stringify(days)},datasets:[${datasets.join(",")}]},` +
    `options:{title:{display:true,text:${JSON.stringify(title)},fontColor:'#ffffff',fontSize:20},` +
    `legend:{position:'bottom',labels:{fontColor:'#c9d1e0',boxWidth:12,usePointStyle:true,fontSize:14}},` +
    `scales:{xAxes:[{ticks:{fontColor:'#8b94a7',fontSize:13},gridLines:{display:false}}],` +
    `yAxes:[{ticks:{fontColor:'#8b94a7',fontSize:13,callback:function(v){return v+'%'}},` +
    `gridLines:{color:'rgba(255,255,255,0.06)'},zeroLineColor:'rgba(255,255,255,0.25)'}]}}}`;
  // QuickChart short-URL API accepts JS configs (needed for gradients).
  const r = await fetch("https://quickchart.io/chart/create", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ chart: js, width: 1200, height: 675, backgroundColor: "#0d1117", format: "png" }),
  });
  const out = await r.json();
  if (!out.success) throw new Error("quickchart " + r.status);
  return out.url;
}

// ---------- Daily outlook: weekly trend + RSI + best alt + Fear & Greed ----------
function rsi(a) {
  if (a.length < 15) return 50;
  let gain = 0, loss = 0;
  for (let i = a.length - 14; i < a.length; i++) {
    const d = a[i] - a[i - 1];
    if (d > 0) gain += d; else loss -= d;
  }
  return loss === 0 ? 100 : 100 - 100 / (1 + gain / loss);
}

function outlookLines(cr, fg) {
  const view = (name, c) => {
    const week = (c.spark[c.spark.length - 1] / c.spark[c.spark.length - 8] - 1) * 100;
    const r = rsi(c.spark);
    const mood =
      week > 3 && r < 70 ? "صعودی"
      : week < -3 && r > 30 ? "نزولی"
      : r >= 70 ? "اشباع خرید، احتیاط"
      : r <= 30 ? "اشباع فروش، شانس برگشت"
      : "خنثی";
    return name + ": روند هفته " + sign(week) + "، RSI " + Math.round(r) + " ← <b>" + mood + "</b>";
  };
  const top = cr.alts[0];
  const alt =
    top && top.chg > 1
      ? "✨ جذاب‌ترین آلت امروز: <b>" + top.n + "</b> " + arrow(top.chg) + " " + sign(top.chg) + " (۲۴ ساعته)"
      : "✨ امروز آلت‌کوین خاصی جهش نزده؛ بازار آرومه.";
  const lines = ["<blockquote>🔮 <b>چشم‌انداز امروز</b>", view("₿ BTC", cr.btc), view("Ξ ETH", cr.eth), alt];
  if (fg) lines.push("🧭 شاخص ترس و طمع: <b>" + fg.v + "/100</b> — " + fg.label);
  lines.push("<i>بر اساس روند و مومنتومه، سیگنال قطعی خرید نیست.</i></blockquote>");
  return lines;
}

// ---------- Build + send (each source is optional; one failure won't kill the post) ----------
async function send(env) {
  const [irR, crR, nvR, fgR] = await Promise.allSettled([
    iranMarket(),
    cryptoMarket(),
    nvdaStock(),
    fearGreed(),
  ]);
  const ir = irR.status === "fulfilled" ? irR.value : null;
  const cr = crR.status === "fulfilled" ? crR.value : null;
  const nv = nvR.status === "fulfilled" ? nvR.value : null;
  const fg = fgR.status === "fulfilled" ? fgR.value : null;
  if (!ir && !cr && !nv) throw new Error("all price sources failed");

  const now = new Date().toLocaleString("fa-IR", {
    timeZone: "Asia/Tehran",
    hour: "2-digit",
    minute: "2-digit",
    day: "numeric",
    month: "long",
  });

  const cap = ["📊 <b>prices</b>  ·  " + now, ""];
  if (ir) {
    cap.push(
      "<blockquote>🇮🇷 <b>بازار ایران</b>",
      "🥇 طلای ۱۸ عیار — <b>" + fmt(ir.gold) + " تومان</b>  " + arrow(ir.goldChg) + " " + sign(ir.goldChg),
      "💵 تتر — <b>" + fmt(ir.tether) + " تومان</b>  " + arrow(ir.tetherChg) + " " + sign(ir.tetherChg) + "</blockquote>",
      ""
    );
  }
  if (cr || nv) {
    cap.push("<blockquote>🌍 <b>بازار جهانی</b>");
    if (nv) cap.push("🟩 انویدیا NVDA — <b>$" + fmt(nv.p, 2) + "</b>  " + arrow(nv.chg) + " " + sign(nv.chg));
    if (cr) {
      cap.push("₿ بیت‌کوین BTC — <b>$" + fmt(cr.btc.p) + "</b>  " + arrow(cr.btc.chg) + " " + sign(cr.btc.chg));
      cap.push("Ξ اتریوم ETH — <b>$" + fmt(cr.eth.p) + "</b>  " + arrow(cr.eth.chg) + " " + sign(cr.eth.chg));
    }
    cap[cap.length - 1] += "</blockquote>";
    cap.push("");
  }
  if (cr) cap.push(...outlookLines(cr, fg), "");
  cap.push("📈 عکس اول: طلا و تتر · عکس دوم: BTC و ETH و NVDA — تغییر درصدی ۷ روز اخیر");

  const media = [];
  if (ir) {
    media.push({
      type: "photo",
      media: await chartUrl("🇮🇷 Iran — last 7 days (%)", [
        ["Gold 18k", ir.gh, "#f5c542"],
        ["Tether", ir.th, "#26a17b"],
      ]),
    });
  }
  if (cr || nv) {
    const series = [];
    if (cr) series.push(["BTC", cr.btc.spark, "#f7931a"], ["ETH", cr.eth.spark, "#627eea"]);
    if (nv) series.push(["NVDA", nv.hist, "#76b900"]);
    media.push({ type: "photo", media: await chartUrl("🌍 Global — last 7 days (%)", series) });
  }
  media[0].caption = cap.join("\n");
  media[0].parse_mode = "HTML";

  const r = await fetch("https://api.telegram.org/bot" + env.BOT_TOKEN + "/sendMediaGroup", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ chat_id: env.CHANNEL_ID, media }),
  });
  return r.json();
}

export default {
  async scheduled(event, env, ctx) {
    ctx.waitUntil(send(env).catch((e) => console.log(e.message)));
  },
  async fetch(req, env) {
    const u = new URL(req.url);
    // Manual trigger is locked: requires ?key=RUN_KEY (set as a Worker secret).
    if (u.pathname === "/run") {
      if (!env.RUN_KEY || u.searchParams.get("key") !== env.RUN_KEY) {
        return new Response("forbidden", { status: 403 });
      }
      try {
        return Response.json(await send(env));
      } catch (e) {
        return new Response("ERR " + e.message, { status: 500 });
      }
    }
    return new Response("prices bot ok");
  },
};
