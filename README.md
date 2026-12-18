# VGC Team Repository Search

An unofficial search tool for the [VGCPastes Repository](https://docs.google.com/spreadsheets/d/1axlwmzPA49rYkqXh7zHvAtSP-TKbM0ijGYBPRflLSWw/), the community-maintained collection of shared Pokémon Champions (and Scarlet/Violet) teams.

Pick a regulation, then list the Pokémon a team **must include** and **must exclude**. The page lists every team in that regulation that fits, and no others, with each team's player, event, placing, date, rental code and Pokepaste link.

- Include rules can ask for a specific form: any form, regular only, any Mega, or one particular Mega (such as Mega Charizard Y).
- The Pokémon list only offers names that appear on at least one team in the chosen regulation.
- Data is read live from the VGCPastes Google Sheet each time a regulation loads, and a copy is kept in your browser so the page still works offline.

## Using it

- **Online:** open the GitHub Pages link for this repository.
- **On your own computer:** download `index.html` and double-click it. It is a single file with nothing to install.

## How it works

Everything runs in the visitor's browser. There is no server: the page downloads the chosen tab of the public sheet directly from Google and filters it locally.

## Adding a new regulation

When VGCPastes adds a new tab to the sheet, add one line to the `TABS` list near the top of the script in `index.html`, using the tab's name and the number after `gid=` in that tab's URL:

```js
{ name: "Champions M-E", gid: "1234567890" },
```

## Credits

All team data belongs to [VGCPastes](https://x.com/VGCPastes) and the players who built and shared the teams. Please follow and support them.

## Disclaimer

This is an unofficial, fan-made tool. It is not affiliated with, endorsed by, or maintained by VGCPastes or the creators of the VGCPastes Repository, so please don't send them questions or problems about this tool. Results are only as current and accurate as their sheet.

Pokémon and Pokémon Champions are trademarks of Nintendo, Creatures Inc., GAME FREAK inc. and The Pokémon Company. This tool is not affiliated with or endorsed by them.
