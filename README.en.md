<div align="center">

# xhs_one_spider

[![Release](https://img.shields.io/github/v/release/mashukui/xhs_one_spider?style=flat)](https://github.com/mashukui/xhs_one_spider/releases) [![Downloads](https://img.shields.io/github/downloads/mashukui/xhs_one_spider/total?style=flat&label=Downloads)](https://github.com/mashukui/xhs_one_spider/releases) [![Last Update](https://img.shields.io/github/release-date/mashukui/xhs_one_spider?style=flat)](https://github.com/mashukui/xhs_one_spider/releases) ![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-blue?style=flat)

[Download Latest Release](https://github.com/mashukui/xhs_one_spider/releases/) · [Video Demo](https://www.bilibili.com/video/BV1Z6rHBfExT/) · [Homepage](https://mashukui.github.io/xhs_one_spider/) · [Purchase Access](https://mgnb.pro/product/xhs)

</div>

<p align="center">
  <a href="README.md">简体中文</a> | <a href="README.en.md">English</a>
</p>

## Table of Contents

- [Features](#features)
- [Quick Start](#quick-start)
- [Screenshots](#screenshots)
- [Output Fields](#output-fields)
- [Pricing and License](#pricing-and-license)
- [Changelog](#changelog)
- [FAQ](#faq)
- [Compliance Statement](#%EF%B8%8F-compliance-statement)
- [Get the Software](#get-the-software)

## Overview

`xhs_one_spider` is a desktop GUI tool designed for Xiaohongshu data collection scenarios. It combines search note collection, comment collection, creator profile note collection, and link conversion into one client. Users do not need to install or configure a Python environment. Download the client, log in, and start using it.

It is suitable for the following scenarios:

| Scenario | Description |
| --- | --- |
| Lead generation | Collect potential leads from comments under industry, brand, or competitor-related notes |
| Seeding analysis | Collect keyword-related notes, comments, and interaction data to analyze user interests |
| Content research | Analyze high-quality creator notes, topic directions, and engagement performance |
| Xiaohongshu operations | Convert profile links, Xiaohongshu IDs, uids, and note links between different formats |

## Features

| Feature | Description | Output |
| --- | --- | --- |
| Search note collection | Search Xiaohongshu notes by keyword and collect basic note data | CSV, image files |
| Comment collection | Collect comments from search results or specified note links | CSV |
| Creator profile note collection | Collect note lists from creator profile links, with a pinned-note include/exclude filter | CSV, image files |
| Cookie rotation | All collection modules support multiple-cookie rotation | - |
| Link and uid conversion | Convert between profile links, Xiaohongshu IDs, uids, and note links; supports input text cleaning, cookie rotation, and custom wait | CSV |
| Incremental saving | Save data to CSV after each page to reduce data loss caused by interruptions | CSV |
| Runtime logs | Record runtime logs for troubleshooting | logs files |

### Technical Notes

The software is developed in Python. Core modules include:

| Module | Purpose |
| --- | --- |
| tkinter | GUI interface |
| requests | API requests |
| json | Response parsing |
| pandas | CSV export |
| logging | Runtime logging |

The software collects data through interface requests and does not rely on browser automation or RPA-style operations. During collection, results are saved by page by default. The request interval is usually about 1-2 seconds, which helps control the collection pace and reduce data loss caused by unexpected interruptions.

## Quick Start

1. Open [Releases](https://github.com/mashukui/xhs_one_spider/releases/) and download the latest version.
2. Extract the package and run the client for your operating system.
3. Use the built-in cookie helper to configure your cookie.
4. Log in to the software account (no account yet? [Day pass from 29 CNY, instant activation](#pricing-and-license)).
5. Select a collection module and enter a keyword, note link, or creator profile link.
6. Click "Start" and wait for the collection task to finish.
7. Check the CSV files, image files, and log files in the software directory.

### Supported Platforms

| Platform | Support |
| --- | --- |
| Windows | Supported. Download and run the Windows client |
| macOS | Supported. Download and run the macOS client |

## Screenshots

### Search Note and Comment Collection

Comment collection interface:

![Comment collection interface](docs/images/readme/xhs_01.jpg)

Search note result:

![Search notes CSV](docs/images/readme/xhs_02.png)

Comment collection result:

![Comments CSV](docs/images/readme/xhs_03.png)

Automatically downloaded search note images:

![Search note images](docs/images/readme/xhs_04.png)

### Creator Profile Note Collection

Creator profile note collection interface:

![Creator profile note collection interface](docs/images/readme/xhs_05.jpg)

Creator profile note result:

![Creator profile notes CSV](docs/images/readme/xhs_06.png)

Automatically downloaded creator profile note images:

![Creator profile note images](docs/images/readme/xhs_07.png)

### Link and uid Conversion

Convert a profile link to a Xiaohongshu ID:

![Convert profile link to Xiaohongshu ID](docs/images/readme/xhs_08.jpg)

Convert a Xiaohongshu ID to a profile link:

![Convert Xiaohongshu ID to profile link](docs/images/readme/xhs_09.jpg)

Convert a mobile app note link to a PC note link:

![Convert app note link to PC note link](docs/images/readme/xhs_10.jpg)

## Output Fields

The software generates different CSV files based on the selected collection module. Since there are many fields, the main field groups are shown first. You can expand the sections below to view the full field lists.

### Search Note Data

- Collection info: keyword, index
- Note info: note id, note link, long note link, cover image link, note type, note title, note content
- Author info: user id, user profile link, user nickname
- Interaction data: likes, favorites, comments, shares
- Time and location: published time, modified time, IP location

<details>
<summary>View full search note fields</summary>

Keyword, index, note id, note link, long note link, cover image link, note type, user id, user profile link, user nickname, likes, note title, note content, favorites, comments, shares, published time, modified time, IP location

</details>

### Comment Data

- Collection info: note link, long note link, page
- Commenter info: commenter nickname, commenter id, commenter profile link
- Comment info: comment time, comment IP location, comment likes, comment level, comment content

<details>
<summary>View full comment fields</summary>

Note link, long note link, page, commenter nickname, commenter id, commenter profile link, comment time, comment IP location, comment likes, comment level, comment content

</details>

### Creator Profile Note Data

- Collection info: page
- Author info: author nickname, author id, author profile link, author avatar
- Note info: note title, note id, note link, long note link, cover image link, note type, note content, pinned status
- Interaction data: likes, favorites, comments, shares
- Time and location: published time, modified time, IP location

<details>
<summary>View full creator profile note fields</summary>

Author nickname, author id, author link, page, note title, note id, note link, long note link, cover image link, note type, likes, favorites, comments, shares, note content, published time, modified time, IP location, pinned status, author avatar

</details>

## Pricing and License

| Plan | Duration | Price | Recommended Usage |
| --- | --- | --- | --- |
| Day pass | 1 day | 29 CNY | Trial use or small one-time tasks |
| Monthly pass | 1 month | 149 CNY | Short-term collection needs |
| Quarterly pass | 3 months | 349 CNY | Medium-term collection needs |
| Yearly pass | 1 year | 799 CNY | Long-term stable use |

Purchase page: [https://mgnb.pro/product/xhs](https://mgnb.pro/product/xhs)

### License and Activation Rules

- The software uses account and password login (a phone number and password are provided after purchase). One account can only be used on one computer.
- Only one software instance is allowed on a single computer. Multiple concurrent instances are not supported.
- The software is maintained by the author, and future versions will be published through GitHub Releases.

## Changelog

| Version | Date | Notes |
|---|---|---|
| v1.7 | 2026-12-24 | Added cookie rotation to all collection modules; creator profile note collection now includes published time, modified time, favorites, comments, shares, note content, IP location, pinned status, and author avatar; added a pinned-note include/exclude filter; link conversion now supports input text cleaning, cookie rotation, and custom wait; comment time range now uses a date-time picker; fixed other known issues |
| v1.5a3 | 2026-11-04 | Fixed the mp4 download issue; fixed duplicated log entries; improved collection logic and stability |
| v1.5 | 2026-07-22 | Added watermark-free video download (search / note link / profile homepage); new fields for link conversion |
| v1.4 | 2026-06-13 | Adapted to the latest API protocol; added cookie rotation; fixed lag in xhs ID to uid conversion |
| v1.3 | 2026-03-24 | Added new user registration entry |

> For the full release history, see [Releases](https://github.com/mashukui/xhs_one_spider/releases)

## FAQ

<details>
<summary>Can I use the software after changing computers or reinstalling the system?</summary>

Yes. Activation is bound to one computer per account. To switch devices, contact the [WeChat official account 老男孩的平凡之路](https://github.com/mashukui/mashukui/blob/main/wechat2.png) and request unbinding; after that you can log in on the new computer.

</details>

<details>
<summary>Do I need to purchase again for software updates?</summary>

No. During the license period, all future versions are freely available on [GitHub Releases](https://github.com/mashukui/xhs_one_spider/releases). Just download the latest version and reinstall.

</details>

<details>
<summary>Do I need to install Python?</summary>

No. The software is packaged as a desktop client. Download the version for your operating system and run it directly.

</details>

<details>
<summary>What is the cookie used for?</summary>

The cookie allows the software to access platform data under your current account session. Please use your own account cookie and keep related files secure.

</details>

<details>
<summary>Will collected data be lost if the task is interrupted?</summary>

The software saves CSV files by page instead of waiting until the whole task is complete. If the task is interrupted, data from completed pages is usually still preserved in the result files.

</details>

<details>
<summary>Where are result files saved?</summary>

By default, result files are saved in the software directory. CSV files, image files, and log files are generated by feature module.

</details>

<details>
<summary>How much data can it collect?</summary>

The actual amount of data depends on the keyword, account status, platform API response, network environment, and collection frequency. It is recommended to set a reasonable collection range and request interval.

</details>

<details>
<summary>What should I do if an error occurs?</summary>

Check the log files under the `logs` directory first. When reporting an issue, please provide:

- Software version
- Operating system
- Feature module used
- Keyword, creator profile link, or note link entered
- Error screenshot
- Log content around the time when the error occurred

</details>

## ⚠️ Compliance Statement

This software is intended only for lawful data analysis, learning, research, and authorized business scenarios. Users are responsible for complying with the target platform's terms of service, privacy policy, and applicable laws and regulations.

Do not use this software for:

- High-frequency, malicious, or destructive requests
- Unauthorized collection, distribution, or sale of sensitive personal information
- Activities that infringe the lawful rights of platforms, creators, or users
- Any other behavior that violates laws, regulations, or platform rules

Users are solely responsible for risks and liabilities caused by improper use.

## Get the Software

- GitHub Releases: [https://github.com/mashukui/xhs_one_spider/releases/](https://github.com/mashukui/xhs_one_spider/releases/)
- WeChat official account: `老男孩的平凡之路`
- Reply in the WeChat official account: `小红书`

<img width="573" height="196" alt="二维码-公众号放底部v4" src="https://github.com/user-attachments/assets/9ad83e33-0029-433c-b2b2-6ca47e2f61eb" />


---

<p align="center">
More collection tools (Douyin / Xiaohongshu / Weibo / Kuaishou / YouTube): <a href="https://mgnb.pro">马哥数据采集工坊 (mgnb.pro)</a>
</p>
