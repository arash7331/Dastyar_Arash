"""Nasdaq / Dow Jones report to Telegram.  usage: report.py daily | check"""
import os, sys, html, datetime as dt, xml.etree.ElementTree as ET
from zoneinfo import ZoneInfo
import requests
import pandas as pd

TEHRAN = ZoneInfo("Asia/Tehran")
SYMBOLS = {"نزدک (NQ)": "NQ=F", "داوجونز (YM)": "YM=F"}
FIBS = (0.38, 0.50, 0.62, 0.79)
UA = {"User-Agent": "Mozilla/5.0"}


def pivots(df, n=3):
    """Last confirmed swing high and low (n candles lower/higher on each side)."""
    h, l = df["High"], df["Low"]
    hi = h[h == h.rolling(2 * n + 1, center=True).max()]
    lo = l[l == l.rolling(2 * n + 1, center=True).min()]
    if hi.empty or lo.empty:
        return None
    return hi.index[-1], lo.index[-1]


def analyze(df):
    p = pivots(df)
    if not p:
        return None
    th, tl = p
    # the leg runs from the older pivot to the extreme reached since then
    if th > tl:
        low, after = df.at[tl, "Low"], df.loc[tl:]
        high, up = after["High"].max(), True
    else:
        high, after = df.at[th, "High"], df.loc[th:]
        low, up = after["Low"].min(), False
    size = high - low
    levels = {f: (high - size * f if up else low + size * f) for f in FIBS}
    return up, high, low, levels


def candles(ticker, interval, period):
    import yfinance as yf
    df = yf.Ticker(ticker).history(interval=interval, period=period)
    return df.dropna(subset=["High", "Low", "Close"])


def symbol_block(name, ticker):
    h1 = candles(ticker, "60m", "60d")
    h4 = h1.resample("4h").agg({"Open": "first", "High": "max", "Low": "min", "Close": "last"}).dropna()
    price = h1["Close"].iloc[-1]
    age = dt.datetime.now(dt.timezone.utc) - h1.index[-1].to_pydatetime()
    out = [f"<b>{name}</b>  قیمت: {price:,.0f}"]
    if age > dt.timedelta(hours=4):
        out.append("⚠️ داده قدیمی است (بازار بسته یا تأخیر)")
    for label, df in (("۴ساعته", h4), ("۱ساعته", h1)):
        r = analyze(df)
        if not r:
            out.append(f"{label}: سقف/کف پیدا نشد")
            continue
        up, high, low, levels = r
        out.append(f"\n{label} | موج آخر: {'صعودی ⬆️' if up else 'نزولی ⬇️'}")
        out.append(f"سقف {high:,.0f} | کف {low:,.0f}")
        out.append("فیبو: " + " | ".join(f"{int(f*100)}٪ {v:,.0f}" for f, v in levels.items()))
    return "\n".join(out)


def to_persian(text):
    """Free Google Translate endpoint (unofficial); keeps English if it fails."""
    try:
        r = requests.get("https://translate.googleapis.com/translate_a/single", headers=UA, timeout=20,
                         params={"client": "gtx", "sl": "en", "tl": "fa", "dt": "t", "q": text})
        r.raise_for_status()
        return "".join(part[0] for part in r.json()[0])
    except Exception as e:
        print("translate", repr(e))
        return text


def calendar_block():
    r = requests.get("https://nfs.faireconomy.media/ff_calendar_thisweek.json", headers=UA, timeout=30)
    r.raise_for_status()
    today = dt.datetime.now(TEHRAN).date()
    rows = []
    for e in r.json():
        if e.get("country") != "USD" or e.get("impact") != "High":
            continue
        t = dt.datetime.fromisoformat(e["date"]).astimezone(TEHRAN)
        if t.date() == today:
            rows.append(f"🔴 {t:%H:%M}  {html.escape(to_persian(e['title']))}")
    return "<b>خبرهای مهم امروز (وقت تهران)</b>\n" + ("\n".join(rows) or "خبر پراهمیتی در تقویم نیست.")


def headlines_block():
    r = requests.get("https://www.cnbc.com/id/100003114/device/rss/rss.html", headers=UA, timeout=30)
    r.raise_for_status()
    titles = [i.findtext("title", "") for i in ET.fromstring(r.content).iter("item")][:5]
    return "<b>تیترهای بازار</b>\n" + "\n".join("• " + html.escape(to_persian(t)) for t in titles)


def safe(title, fn, *args):
    try:
        return fn(*args)
    except Exception as e:  # one broken source must not stop the report
        print(title, repr(e))
        return f"{title}: دریافت نشد"


def build_report():
    parts = [f"📊 گزارش {dt.datetime.now(TEHRAN):%Y-%m-%d %H:%M}"]
    parts += [safe(n, symbol_block, n, t) for n, t in SYMBOLS.items()]
    parts += [safe("تقویم", calendar_block), safe("تیترها", headlines_block)]
    parts.append("سطوح از قیمت فیوچرز است و با US100/US30 بروکرت کمی فرق دارد. سیگنال معامله نیست.")
    return "\n\n".join(parts)


def telegram(method, **data):
    url = f"https://api.telegram.org/bot{os.environ['BOT_TOKEN']}/{method}"
    r = requests.post(url, json=data, timeout=30)
    if not r.ok:  # do not print the URL, it contains the token
        sys.exit(f"Telegram {method} failed: {r.status_code} {r.json().get('description')}")
    return r.json()["result"]


def main():
    chat = os.environ["CHAT_ID"]
    if sys.argv[1:] == ["check"]:
        updates = telegram("getUpdates", timeout=0)
        if not updates:
            return
        asked = any(str(u.get("message", {}).get("chat", {}).get("id")) == chat for u in updates)
        telegram("getUpdates", offset=updates[-1]["update_id"] + 1, timeout=0)  # mark as read
        if not asked:
            return
    telegram("sendMessage", chat_id=chat, text=build_report(), parse_mode="HTML")


if __name__ == "__main__":
    main()
