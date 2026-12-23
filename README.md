# Matter Workshop · 万物工坊

An offline pixel sandbox with 86 materials, survival and creative modes. Explore heat, fluids and electricity in 11 languages.

[Try it in your browser](https://shengtenghou4-star.github.io/matter-workshop/) · [Download the offline edition](https://github.com/shengtenghou4-star/matter-workshop/releases/tag/v1.0.0-rc.2) · [Privacy](#privacy)

![Matter Workshop preview](preview.png)

## Getting started

Open Controls, then try A/D to move, Space to jump and the left mouse button to dig. Switch to Creative to experiment freely. Use Save before leaving. Keyboard and mouse recommended. Simplified physics, for play only.

探索由 86 种物质构成的像素大陆。切换生存与创造模式，尝试挖掘、生火和电路，打开图鉴记录发现。推荐使用键盘与鼠标，世界需要手动存档。模拟规则经过简化。

解压发布包后直接打开 index.html。网页顶部可切换语言，选择保存在当前浏览器。

## Languages

简体中文 · 繁體中文 · English · 日本語 · 한국어 · Français · Español · Deutsch · Português · Русский · العربية

The app starts with your browser language. Change it any time without resetting the current session. The translations are bundled for offline use. Machine-assisted translations have been edited selectively. Generated instructions and narratives may contain awkward wording. Please report mismatches with the locale, the screen and a non-personal example.

## Privacy

The standalone HTML and the static demo do not transmit app analytics. Hosting providers may still receive ordinary web requests. Usage counts are off by default. You may turn them on, review and export 30 days of local counts, or switch them off. Exported reports include only a product code and counters. Do not post personal information in public issues.

In the optional self-hosted edition, opting in also sends allowlisted product and event codes to the same site. The sample collector stores daily totals for up to 30 UTC dates. It does not store account IDs, IP addresses, entered content, simulated worlds or exact event timestamps. Server operators should review their own proxy logs. Counts are estimates and do not identify unique users.

## Source and self-hosting

The readable app source, styles and language tables are in [docs/index.html](docs/index.html). No build step or external libraries are required to run the app. The optional server uses Node.js 20 or later and built-in modules.

```sh
node server.mjs
```

Open http://127.0.0.1:4281/ for the app. The dashboard is available locally at http://127.0.0.1:4282/ in a separate tab. Use Ctrl+C to stop. To host, set TRIAL_ORIGIN to one exact HTTPS origin without a trailing slash and proxy only the application port, preserving Host and Origin. Never expose the dashboard, the repository root or runtime files. These single-process tools are for small trials.

## Release checks

Switch languages on desktop and narrow screens. Check that your choice persists after reload. Test the main workflow, then turn counters on and off. The standalone page should make no external requests. Use only synthetic examples for reports.

MIT license. See [LICENSE](LICENSE).
