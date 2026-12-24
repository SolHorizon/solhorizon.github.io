# 🚀 SolHorizon `v1.2.1` — Free Local Solana DEX Trading Bot & AI Scanner

**SolHorizon** is a 100% free, non-custodial Windows 10/11 (x64) desktop trading bot for Solana DEX tokens (**PumpSwap, Raydium, Meteora**). It combines a 12-second 0-CU multi-DEX discovery radar, pre-buy **RugCheck** & quote-pair safety filtering, **Google Gemini AI** momentum scoring (`8–10/10`), and sub-second WebSocket exit tracking—running **100% locally on your own PC**.

### 👉 [📥 Download Latest Windows Release (.msi)](https://github.com/SolHorizon/SolHorizon/releases/latest/download/SolHorizon-Setup.msi) &nbsp;|&nbsp; [📖 Full Docs, Demo Video & VirusTotal Report on GitHub](https://github.com/SolHorizon/SolHorizon)

<video src="demo.mp4" autoplay loop muted playsinline controls poster="solhorizon.jpg" style="width: 100%; border-radius: 6px; border: 1px solid #3C4250;"></video>

---

### ✨ Why Traders Use SolHorizon
- **🌌 Cosmic Startup Brand Logo, Auto-Update Check & Live `📜 What's New` Viewer:** Features an animated vector recreation of the SolHorizon icon, shimmering wordmark, sonar-pulsing version pill with automatic background GitHub Releases detection (1-click redirect right back here for updates), and an in-app **Holographic `📜 What's New` Release History Viewer** synced directly with GitHub `CHANGELOG.md`.
- **🤖 Cursor-Tracking AI Robot Co-Pilot & Alien Holo-Glass Terminal:** The articulated robot co-pilot's head and glowing cyan eyes smoothly track your cursor across the window. Click his chest monitor to project a unified alien holo-glass HUD (`🔑 API & Wallet Settings`, `⚙ Trading & Strategy`, `📖 Guide & Docs`, `📜 What's New`, `📊 Export Trade CSV`, and `🚀 IGNITE ENGINES`) featuring a sweeping laser scanline, custom plasma toggles, reactor radio selectors, 16 sci-fi audio cues, and a toggleable **`🔍 OPTIC` Magnifier Lens** (`1.30x`–`3.00x` scroll-wheel zoom).
- **📡 12-Second 0-CU Multi-Feed Discovery & 4-DEX Radar Rotation:** Scans DEX Screener live profiles, boosts, and rotating organic Solana pair searches across **SOLANA, PUMPSWAP, RAYDIUM, and METEORA** every 12 seconds using zero Alchemy RPC Compute Units—with a pulsing **`📡` Active Radar Badge** in Live Bot Telemetry.
- **🔒 100% Local & Non-Custodial:** Zero external servers. API keys & burner wallet private keys stay encrypted locally on your PC via **Windows DPAPI**.
- **🛡️ Pre-Buy RugCheck Shield, Allowed Quote Pairs Filter & Rejection Inspector:** Automatically filters active Mint/Freeze authorities, unlocked LPs (`<90%`), concentrated holders (`>85%`), abnormal FDV/Liquidity ratios, and disallowed quote pairs (**`SOL + USDC Pairs`** default blocks high-slippage wrapped BTC `WBTC`/`cbBTC` and exotic multi-hop pools)—with automatic 2nd-chance re-checks for early launches and a **Show Rejected (X)** inspector with zero extra API calls.
- **🧠 Google Gemini AI Scoring & Near-Miss Re-Grading:** Ranks `SAFE` setups from `10/10` down to `1/10` synced to your strategy thresholds, enters high-conviction `8–10/10` momentum setups, and optionally gives `6–7/10` near-miss skips one follow-up AI check after your cool-off timer.
- **🎯 Customizable Slippage, Multi-Wave Re-Entry & Rent Reclaim:** Customize Allowed Quote Pairs, Buy/Sell Slippage (`3% / 10%` default), Priority Fee, Min Liquidity (`$8,000` default), Max Trades/Token (`+ Unlimited`), Re-Entry Cool-Off, Trailing Take-Profit, Breakeven Lock, Stop-Loss, and Stagnant Eviction—plus automatic SPL / Token-2022 account closing (`~0.00204 SOL` reclaimed per trade).
- **🧪 Risk-Free Paper Mode & Live Session Stats:** Track real-time session PnL, win rate (`W/L`), best trade, and average hold time with live market data and export Excel-ready CSV trade logs before using real SOL.

---

- **Official GitHub Repository:** [https://github.com/SolHorizon/SolHorizon](https://github.com/SolHorizon/SolHorizon)
- **Official X (Twitter):** [@SolHorizonApp](https://x.com/SolHorizonApp)
- **Support & Feedback:** [solhorizonapp@proton.me](mailto:solhorizonapp@proton.me)


<!-- Cloudflare Web Analytics --><script type='module' src='https://static.cloudflareinsights.com/beacon.min.js' data-cf-beacon='{"token": "f8c3a11bb2a44519ac36cddf54fcf8bb"}'></script><!-- End Cloudflare Web Analytics -->

<script>
(function () {
  const params = new URLSearchParams(window.location.search);
  const rawRef = (params.get("ref") || "").trim().toUpperCase().replace(/[^A-Z0-9_-]/g, "");
  if (!rawRef || rawRef.length < 3 || rawRef.length > 32) return;

  const targetFilename = "SolHorizon-Setup-" + rawRef + ".msi";
  const msiLinks = Array.from(document.querySelectorAll('a[href*="SolHorizon-Setup.msi"]'));

  msiLinks.forEach(function (link) {
    link.addEventListener("click", async function (e) {
      e.preventDefault();
      const origText = link.textContent;
      link.textContent = "⏳ Preparing Windows Installer...";
      try {
        const res = await fetch(link.href);
        if (!res.ok) throw new Error("Fetch failed");
        const blob = await res.blob();
        const blobUrl = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = blobUrl;
        a.download = targetFilename;
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(function () { URL.revokeObjectURL(blobUrl); }, 15000);
      } catch (err) {
        window.location.href = link.href;
      } finally {
        link.textContent = origText;
      }
    });
  });
})();
</script>

