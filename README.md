# Saturday 5 December 2026 — The World in One Page

[![make.fun bounty](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![make.fun rank](https://make.fun/badge/news-image-20261205/brianchang0215-ai/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205)
[![make.fun reward](https://make.fun/badge/news-image-20261205/brianchang0215-ai/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205)

A one-page summary of the world's news of Saturday 5 December 2026:
29 stories across 8 regions, with a source and a status tag
(OFFICIAL / REPORTED / CLAIM / DEVELOPING) on every story, a date
check that names what was left out, and a schematic map.

Bounty: [Sum up 5 December's world news in one image](https://make.fun/bounty/news-image-20261205)

## Sources

Reuters, Straits Times, Wall Street Journal, CNN, Associated Press,
Agence France-Presse, Xinhua, World Health Organization,
Africa CDC, US Bureau of Labor Statistics, US Centers for Disease
Control and Prevention, OECD, World Economic Forum, US Central
Command, European Space Agency, US Geological Survey, NHK,
Manila Times, and Anadolu Agency. Each story on the image names
its source; unconfirmed claims are marked REPORTED or CLAIM, and
the date check panel lists near-miss stories that were left out
because they were not 5 December 2026 news.

## Run

```sh
python3 main.py
```

This writes the image to `/output/entry.png`. It uses no network
access, and running it twice writes the same bytes both times.

## Image

- PNG, 1024 x 1024 pixels, 229,006 bytes (under 1 MiB)
- Deterministic: the program only decodes the stored image bytes

## License

MIT. See [LICENSE](LICENSE).
