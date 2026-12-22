# gold-plans

Daily plan lines (robot lines) from the Gold / EUR/USD daily report. The MT5 Daily plan EA downloads `plans/XAUUSD.txt`, `plans/EURUSD.txt`, `plans/GBPUSD.txt`, `plans/SPX500.txt` and `plans/NAS100.txt` every hour and trades the line for today's date.

Format: `DATE;side,zoneLow,zoneHigh,SL,TP1,TP2,words;...` with words `rej`, `close>X` / `close<X`, `after<X` / `after>X`, `half`.

Technical analysis only. Not financial advice.
