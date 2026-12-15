# R1 — matriz cliente × grade, gerada por analise/regerar.py

## Rodada de 2026-10-20

| Grade | selenium | playwright | puppeteer |
|---|---|---|---|
| selenoid-ng | **passa**: WebDriver em /wd/hub, browserVersion 151.0 | **passa**: connect() em /playwright?browser=chromium-pw; sessão por HTTP em /cdp/session + connect_over_cdp em /devtools/{sid}/browser | **passa**: sessão por HTTP em /cdp/session + connect em /devtools/{sid}/browser |
| selenoid-original | **passa**: WebDriver em /wd/hub, browserVersion 128.0; WebDriver sem browserVersion (versão padrão da grade) | **passa**: sessão por HTTP em /wd/hub/session + connect_over_cdp em /devtools/{sid} | **passa**: sessão por HTTP em /wd/hub/session + connect em /devtools/{sid} |
| selenium-grid-4-dynamic 4.49.0 | **passa**: WebDriver em / | **passa**: sessão por HTTP + connect_over_cdp no caminho de se:cdp pedido ao hub | **passa**: sessão por HTTP + connect no caminho de se:cdp pedido ao hub |
| selenium-grid-4-classic 4.49.0 | **passa**: WebDriver em / | **passa**: sessão por HTTP + connect_over_cdp no caminho de se:cdp pedido ao hub | **passa**: sessão por HTTP + connect no caminho de se:cdp pedido ao hub |
| selenium-grid-4-classic 4.51.0 | **passa**: WebDriver em / | **passa**: sessão por HTTP + connect_over_cdp no caminho de se:cdp pedido ao hub | **passa**: sessão por HTTP + connect no caminho de se:cdp pedido ao hub |
| selenium-grid-4-dynamic 4.51.0 | **passa**: WebDriver em / | **passa**: sessão por HTTP + connect_over_cdp no caminho de se:cdp pedido ao hub | **passa**: sessão por HTTP + connect no caminho de se:cdp pedido ao hub |

Tentativas que falharam:

- selenoid-ng, selenium, WebDriver sem browserVersion (versão padrão da grade): `InvalidArgumentException: Message: versão chrome/cdp-gpu tem protocol "cdp"; /wd/hub/session exige "webdriver"
`
- selenium-grid-4-dynamic 4.49.0, playwright, launch() com SELENIUM_REMOTE_URL: `TimeoutError: BrowserType.launch: Timeout 90000ms exceeded.
Call log:
  - <selenium> connecting to http://<lan-39ec>:4444/
  - <selenium> connected to sessionId=7c27fdb0b6e224cad10bcf1d451dd5e7
  `
- selenium-grid-4-dynamic 4.49.0, playwright, sessão por HTTP em /session + connect_over_cdp em se:cdp: `TimeoutError: BrowserType.connect_over_cdp: Timeout 90000ms exceeded.
Call log:
  - <ws connecting> ws://10.89.0.3:4444/session/93649780b38f5c72a43608b5ede21542/se/cdp
`
- selenium-grid-4-dynamic 4.49.0, playwright, launch() com SELENIUM_REMOTE_URL: `TimeoutError: BrowserType.launch: Timeout 90000ms exceeded.
Call log:
  - <selenium> connecting to http://<lan-39ec>:4444/
  - <selenium> connected to sessionId=4e2de9355835e7ea777ceca371af7fe1
  `
- selenium-grid-4-dynamic 4.49.0, playwright, sessão por HTTP em /session + connect_over_cdp em se:cdp: `TimeoutError: BrowserType.connect_over_cdp: Timeout 90000ms exceeded.
Call log:
  - <ws connecting> ws://10.89.0.3:4444/session/1dbc505db22ab1fa606e673a1b3b364a/se/cdp
`
- selenium-grid-4-dynamic 4.49.0, puppeteer, sessão por HTTP em /session + connect em se:cdp: `RuntimeError: [object Object]`
- selenium-grid-4-dynamic 4.49.0, puppeteer, sessão por HTTP em /session + connect em se:cdp: `RuntimeError: {}`
- selenium-grid-4-classic 4.49.0, playwright, launch() com SELENIUM_REMOTE_URL: `TimeoutError: BrowserType.launch: Timeout 90000ms exceeded.
Call log:
  - <selenium> connecting to http://<lan-39ec>:4444/
  - <selenium> connected to sessionId=20c6acb1298540802aa9ef1ba4db6107
  `
- selenium-grid-4-classic 4.49.0, playwright, sessão por HTTP em /session + connect_over_cdp em se:cdp: `TimeoutError: BrowserType.connect_over_cdp: Timeout 90000ms exceeded.
Call log:
  - <ws connecting> ws://10.89.0.48:4444/session/ce9c989ad1860c3c09df0c97aa3abdf9/se/cdp
`
- selenium-grid-4-classic 4.49.0, puppeteer, sessão por HTTP em /session + connect em se:cdp: `RuntimeError: {} (endpoint ws://10.89.0.48:4444/session/9224407f25d1371b1f669bbd8d6f1ce3/se/cdp)`
- selenium-grid-4-classic 4.51.0, playwright, launch() com SELENIUM_REMOTE_URL: `TimeoutError: BrowserType.launch: Timeout 90000ms exceeded.
Call log:
  - <selenium> connecting to http://<lan-39ec>:4444/
  - <selenium> connected to sessionId=7cab11d9df9d5e59e5e3557638dba156
  `
- selenium-grid-4-classic 4.51.0, playwright, sessão por HTTP em /session + connect_over_cdp em se:cdp: `TimeoutError: BrowserType.connect_over_cdp: Timeout 90000ms exceeded.
Call log:
  - <ws connecting> ws://10.89.0.51:4444/session/bb1381b09501cd9ca47b96b0bfb7c85e/se/cdp
`
- selenium-grid-4-classic 4.51.0, puppeteer, sessão por HTTP em /session + connect em se:cdp: `RuntimeError: {} (endpoint ws://10.89.0.51:4444/session/4aa4c5878d974d2b88c81cde165c58d7/se/cdp)`
- selenium-grid-4-dynamic 4.51.0, playwright, launch() com SELENIUM_REMOTE_URL: `TimeoutError: BrowserType.launch: Timeout 90000ms exceeded.
Call log:
  - <selenium> connecting to http://<lan-39ec>:4444/
  - <selenium> connected to sessionId=35819aa3801e1cfef1fbff21c77470f4
  `
- selenium-grid-4-dynamic 4.51.0, playwright, sessão por HTTP em /session + connect_over_cdp em se:cdp: `TimeoutError: BrowserType.connect_over_cdp: Timeout 90000ms exceeded.
Call log:
  - <ws connecting> ws://10.89.0.53:4444/session/a6dfda6a285183df6ad67778fbab1161/se/cdp
`
- selenium-grid-4-dynamic 4.51.0, puppeteer, sessão por HTTP em /session + connect em se:cdp: `RuntimeError: {} (endpoint ws://10.89.0.53:4444/session/2c5d287299ba867dd5a86246e8e6372c/se/cdp)`
