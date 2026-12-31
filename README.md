# Yaroslav Obikhod

I build whole things: from circuit and firmware to server, website and AI models.

**[edler.pp.ua](https://edler.pp.ua)** shows my projects in one place.

## [SmartLamp](https://github.com/EdlerAG/SmartLamp)

<a href="https://github.com/EdlerAG/SmartLamp"><img src="img/lamp.webp" alt="Four screens of the lamp: clock, vinyl record, Telegram message and timer" width="100%"></a>

A lamp I made with a round screen. It shows the time, the room climate, the song playing on Spotify, Telegram messages and the next event in the calendar. You control it from a studio in the browser.

`ESP32-S3` `C++` `Python` `FastAPI` `JavaScript`

## [HEMS](https://github.com/EdlerAG/dyplom-hems-sac)

<a href="https://github.com/EdlerAG/dyplom-hems-sac"><picture><source media="(prefers-color-scheme: dark)" srcset="img/hems-dark.svg"><img src="img/hems-light.svg" alt="Battery charge over 72 simulated hours, between 10 and 47 percent, with two power outages" width="100%"></picture></a>

My Bachelor's thesis at Igor Sikorsky KPI, defended in June 2026. A reinforcement learning agent decides when to charge the home battery and the electric car, and when to save the charge. [How it works](https://edler.pp.ua/hems/)

`Python` `Soft Actor-Critic` `Bi-LSTM`

## [QuantCore](https://github.com/EdlerAG/trading_agent)

A server that executes trades on Binance futures and watches the risk. The trading strategies themselves are private and not in the code.

`Python` `FastAPI` `CCXT` `SQLite`

## [Distributed storage](https://github.com/EdlerAG/CTS-KPI)

A key-value store that keeps working when some of its machines go down. Two confirmations for every write, catching up after a failure, alerts, and an MCP server for AI agents. [Break it yourself](https://edler.pp.ua/storage/)

`Python` `FastAPI` `Docker` `Prometheus` `Grafana`

## Smaller work

- [Microservices calendar](https://github.com/EdlerAG/SOA): RabbitMQ, sign-in, automatic incidents, AI agents. Course work at KPI.
- [Soldering iron firmware](https://github.com/EdlerAG/hs02a-obikhod): new screens, fonts and a Ukrainian menu for the FNIRSI HS-02A.
- [Telegram assistant](https://github.com/EdlerAG/my_bot_telegramR): reminders and notes from plain text or voice.
- [Room booking API](https://github.com/EdlerAG/testove_abp): a test task with a price for every minute.
