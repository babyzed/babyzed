<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=270&section=header&text=BABYZED%20%2F%2F%20ZAHEER&fontSize=64&fontColor=e9d5ff&color=0:070b14,45:17102e,100:8b5cf6&stroke=8b5cf6&strokeWidth=1&animation=fadeIn&fontAlignY=38&desc=Python%20%C2%B7%20Telegram%20Bots%20%C2%B7%20Web%20Apps&descSize=18&descAlignY=60&descColor=c9d1d9" alt="babyzed // Zaheer" />

<a href="https://github.com/babyzed">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2600&pause=800&color=A78BFA&center=true&vCenter=true&width=780&height=56&lines=%3E+python+bots+that+run+on+real+data;%3E+telegram+%E2%86%92+live+prices+%E2%86%92+channel+automation;%3E+node+%2B+sqlite+%E2%86%92+full+Persian+e-commerce;%3E+small+scripts%2C+real+use%2C+clean+code" alt="typing" />
</a>

<br/>

<a href="https://zenoxweb.ir"><img src="https://img.shields.io/badge/ZENOX-ZENOXWEB.IR-0f0b1f?style=for-the-badge&logo=googlechrome&logoColor=a78bfa&labelColor=070b14" alt="zenoxweb" /></a>
<a href="mailto:support@zenoxweb.ir"><img src="https://img.shields.io/badge/EMAIL-SUPPORT%40ZENOXWEB.IR-0f0b1f?style=for-the-badge&logo=gmail&logoColor=a78bfa&labelColor=070b14" alt="email" /></a>
<a href="https://t.me/zenoxweb"><img src="https://img.shields.io/badge/TELEGRAM-@ZENOXWEB-0f0b1f?style=for-the-badge&logo=telegram&logoColor=a78bfa&labelColor=070b14" alt="telegram" /></a>
<a href="https://github.com/babyzed"><img src="https://img.shields.io/badge/GITHUB-BABYZED-0f0b1f?style=for-the-badge&logo=github&logoColor=a78bfa&labelColor=070b14" alt="github" /></a>
<img src="https://komarev.com/ghpvc/?username=babyzed&label=VISITORS&color=8b5cf6&style=for-the-badge&labelColor=070b14" alt="visitors" />

</div>

<br/>

```bash
$ python -i babyzed.py

  ╭──────────────────────────────────────────────╮
  │  zenox-bot --status                          │
  ╰──────────────────────────────────────────────╯
  [✓] USD/IRR ......... updated   (Wallex)
  [✓] EUR & GBP ....... updated   (ExchangeRate-API)
  [✓] 18K gold ........ updated   (Yahoo Finance)
  [✓] BTC ETH SOL TON . updated   (KuCoin)
  [✓] channel post .... refreshed (every 30s)
  [✓] users table ..... SQLite, online

>>> me
Developer(name="Zaheer", aka="babyzed", company="ZeNOx")
>>> me.focus
["Python bots", "live data", "automation", "full-stack web"]
```

<br/>

<div align="center">

## `01` &nbsp;//&nbsp; ABOUT

</div>

```python
from dataclasses import dataclass, field

@dataclass
class Developer:
    name: str = "Zaheer"
    username: str = "babyzed"
    company: str = "ZeNOx"
    website: str = "https://zenoxweb.ir"
    core_stack: list[str] = field(default_factory=lambda: [
        "Python", "JavaScript", "Node.js", "Express", "SQLite", "Docker",
    ])
    building: list[str] = field(default_factory=lambda: [
        "Telegram bots that fetch and publish live data",
        "Persian RTL e-commerce with its own admin panel",
        "Small Python tools that do one job well",
    ])
    currently: str = "shipping, learning, always brewing chai"

me = Developer()
```

I'm Zaheer — a developer at **ZeNOx**. I mostly write **Python** for bots and automation, and **JavaScript / Node.js** when a project needs a real web app.

Most of my repos follow the same idea: take a real, everyday problem (live prices in a channel, a pet shop that needs orders and payments) and turn it into something small, working, and easy to run.

> If a tool needs a manual every day, it is not finished yet.

<br/>

<div align="center">

## `02` &nbsp;//&nbsp; STACK

<table align="center">
  <tr>
    <td align="center" width="34%"><b>🐍 PYTHON & BOTS</b></td>
    <td align="center" width="33%"><b>🌐 FRONTEND</b></td>
    <td align="center" width="33%"><b>🛠 BACKEND & TOOLS</b></td>
  </tr>
  <tr>
    <td align="center"><img src="https://skillicons.dev/icons?i=python&theme=dark" alt="python" /><br/><img src="https://skillicons.dev/icons?i=telegram&theme=dark" alt="telegram" /></td>
    <td align="center"><img src="https://skillicons.dev/icons?i=js,html,css&theme=dark&perline=3" alt="frontend" /></td>
    <td align="center"><img src="https://skillicons.dev/icons?i=nodejs,express,sqlite,docker,git,github&theme=dark&perline=3" alt="backend" /></td>
  </tr>
</table>

| What | Used for |
|:--|:--|
| **Python** | Telegram bots · live data scripts · CLI games |
| **Telegram API** | Scheduled posts · channel bio updates · membership checks |
| **JavaScript** | SPA storefronts · admin panels · RTL interfaces |
| **Node.js + Express** | REST APIs · auth with JWT · SQLite storage |
| **Payments & SMS** | Saman, ZarinPal, Melli, Saderat · AmootSMS OTP & alerts |
| **Docker** | Compose setup · deploy script · end-to-end tests |

</div>

<br/>

<div align="center">

## `03` &nbsp;//&nbsp; FEATURED BUILDS

*The two repos I've put the most work into.*

</div>

<table>
  <tr>
    <td width="50%" valign="top">

### 🤖 zenox-bot
**Telegram bot for live prices**

A Python bot that keeps a Telegram channel up to date by itself. Every **30 seconds** it pulls fresh prices and rewrites both the fixed post and the channel bio.

- 💱 Currency: USD, EUR, GBP — USD/IRR from Wallex, EUR/GBP from ExchangeRate-API
- 🥇 18K gold from Yahoo Finance
- 🪙 Crypto: BTC, ETH, SOL, TON from KuCoin
- 🔄 Auto-update for channel bio + fixed post (30s)
- 🔒 Forced channel membership check
- 🛠 Admin panel: stats, TXT export, bot status, access control
- 🗄 SQLite `users` table with join date and last activity
- 📅 Persian (Jalali) dates
- ⚙️ Python 3.10+, `python-telegram-bot`, `requests`, `jdatetime`

![Python](https://img.shields.io/badge/Python_3.10+-0f0b1f?style=flat-square&logo=python&logoColor=a78bfa)
![Telegram](https://img.shields.io/badge/python--telegram--bot-0f0b1f?style=flat-square&logo=telegram&logoColor=a78bfa)
![SQLite](https://img.shields.io/badge/SQLite-0f0b1f?style=flat-square&logo=sqlite&logoColor=a78bfa)
![MIT](https://img.shields.io/badge/License_MIT-0f0b1f?style=flat-square&logo=opensourceinitiative&logoColor=a78bfa)

<a href="https://github.com/babyzed/zenox-bot"><b>→ github.com/babyzed/zenox-bot</b></a>

</td>
    <td width="50%" valign="top">

### 🐾 petshopweb
**Persian pet shop, full stack**

A complete RTL e-commerce store for pet products with a storefront, an admin panel, and a role & permission system. Built for **ZeNOxWeb.ir**.

- 🛍 Vanilla JS SPA storefront with Vazirmatn font
- 📱 Mobile UI (bottom nav, filter sheet) + desktop UI (mega menu, 4-column grid)
- 🛒 Dynamic cart, checkout, discount codes, free shipping
- 👤 Accounts: profile, addresses, orders, tracking, wishlist
- 🧑‍💼 Admin: products, orders, users, banners, blog, FAQ, reviews, coupons
- 📦 Order flow: confirm → ship → deliver, with history and SMS alerts
- 💳 Four payment gateways: Saman (SEP), ZarinPal, Melli (Sadad), Saderat (Sepehr)
- ✉️ AmootSMS: OTP, order SMS, bulk campaigns
- 🖼 Automatic WebP conversion for uploaded images
- 🔐 Roles & permissions + 30-day sales dashboard
- 🐳 Docker + Docker Compose + deploy script + E2E tests (`node tests/e2e-test.js`)

![JavaScript](https://img.shields.io/badge/Vanilla_JS_SPA-0f0b1f?style=flat-square&logo=javascript&logoColor=a78bfa)
![Node.js](https://img.shields.io/badge/Express_+_SQLite_+_JWT-0f0b1f?style=flat-square&logo=nodedotjs&logoColor=a78bfa)
![Docker](https://img.shields.io/badge/Docker-0f0b1f?style=flat-square&logo=docker&logoColor=a78bfa)

<a href="https://github.com/babyzed/petshopweb"><b>→ github.com/babyzed/petshopweb</b></a>

</td>
  </tr>
</table>

<br/>

<div align="center">

## `04` &nbsp;//&nbsp; SMALL TOOLS

*Short Python projects — written to practice clean logic.*

</div>

<table>
  <tr>
    <td width="50%" valign="top">

### 🔐 python-password-generator
**Random password generator**

The user enters a length, and the script builds a random password from **uppercase letters, lowercase letters, digits, and symbols**.

- 🎚 User-defined length
- 🎲 Random pick from all four character groups
- 🧩 Reads top to bottom, easy to extend
- 📚 Built only with Python's `random` and `string`

![Python](https://img.shields.io/badge/Python-0f0b1f?style=flat-square&logo=python&logoColor=a78bfa)

<a href="https://github.com/babyzed/python-password-generator"><b>→ github.com/babyzed/python-password-generator</b></a>

</td>
    <td width="50%" valign="top">

### 🎯 guess-the-number-game
**Terminal guessing game**

A number guessing game for the terminal, made to practice clean logic and friendly prompts.

- 🎲 Random number per round
- 🔢 Limited attempts
- ✅ Input validation
- 🔁 Play again option

```bash
python main.py
```

![Python](https://img.shields.io/badge/Python-0f0b1f?style=flat-square&logo=python&logoColor=a78bfa)

<a href="https://github.com/babyzed/guess-the-number-game"><b>→ github.com/babyzed/guess-the-number-game</b></a>

</td>
  </tr>
</table>

<br/>

<div align="center">

## `05` &nbsp;//&nbsp; HOW I BUILD

</div>

```python
# thinking
simple_over_clever = True
readable_first = True
one_job_per_module = True

# shipping
make_it_work()
handle_real_data()
validate(input)
write_it_down()
ship_next_version()

# touches I like
external_apis = ["Wallex", "ExchangeRate-API", "Yahoo Finance", "KuCoin"]
background_jobs = "every 30 seconds"
storage = "SQLite"
deployment = "Docker Compose"
interfaces = "Persian RTL"
```

<br/>

<div align="center">

## `06` &nbsp;//&nbsp; GITHUB ANALYTICS

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=babyzed&show_icons=true&hide_border=false&bg_color=0b0f1a&border_color=2a2350&title_color=a78bfa&icon_color=f0abfc&text_color=c9d1d9&ring_color=8b5cf6&rank_icon=github" alt="stats" />
<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=babyzed&layout=compact&langs_count=8&hide_border=false&bg_color=0b0f1a&border_color=2a2350&title_color=a78bfa&text_color=c9d1d9" alt="top langs" />

<img width="70%" src="https://streak-stats.demolab.com?user=babyzed&background=0B0F1A&stroke=2A2350&ring=8B5CF6&fire=FFB86B&currStreakLabel=A78BFA&currStreakNum=C9D1D9&sideNums=C9D1D9&sideLabels=8B949E&dates=8B949E&border=2A2350" alt="streak" />

<img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=babyzed&bg_color=0b0f1a&color=8b5cf6&line=8b5cf6&point=ffb86b&area=true&area_color=8b5cf6&hide_border=true&radius=8" alt="activity" />

</div>

<br/>

<div align="center">

## `07` &nbsp;//&nbsp; LET'S CONNECT

*Ideas, collaborations, or a problem worth automating — send a message.*

<a href="mailto:support@zenoxweb.ir"><img src="https://img.shields.io/badge/EMAIL-support@zenoxweb.ir-0f0b1f?style=for-the-badge&logo=gmail&logoColor=a78bfa&labelColor=070b14" alt="email" /></a>
<a href="https://t.me/zenoxweb"><img src="https://img.shields.io/badge/TELEGRAM-@zenoxweb-0f0b1f?style=for-the-badge&logo=telegram&logoColor=a78bfa&labelColor=070b14" alt="telegram" /></a>
<a href="https://instagram.com/zenoxweb"><img src="https://img.shields.io/badge/INSTAGRAM-@zenoxweb-0f0b1f?style=for-the-badge&logo=instagram&logoColor=a78bfa&labelColor=070b14" alt="instagram" /></a>
<a href="https://wa.me/989981149822"><img src="https://img.shields.io/badge/WHATSAPP-09981149822-0f0b1f?style=for-the-badge&logo=whatsapp&logoColor=a78bfa&labelColor=070b14" alt="whatsapp" /></a>
<a href="https://zenoxweb.ir"><img src="https://img.shields.io/badge/WEBSITE-ZENOXWEB.IR-0f0b1f?style=for-the-badge&logo=googlechrome&logoColor=a78bfa&labelColor=070b14" alt="website" /></a>
<a href="https://github.com/babyzed"><img src="https://img.shields.io/badge/GITHUB-Follow-0f0b1f?style=for-the-badge&logo=github&logoColor=a78bfa&labelColor=070b14" alt="github" /></a>

<br/><br/>

```text
$ echo "Thanks for reading."
> Let's build something useful.
```

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:070b14,45:17102e,100:8b5cf6&height=120&section=footer" alt="footer" />

<sub>Built &amp; maintained by Zaheer · ZeNOx</sub>

</div>
