# Torn Wiki

A copy of the [Torn City wiki](https://wiki.torn.com): 1,963 pages saved on 16 December 2026, sorted into folders by topic. Each page is here as Markdown, and the original HTML is in `_HTML/` in the same folders.

This is an unofficial snapshot. The wiki is written by Torn players and keeps changing, so check the live page when it matters. Each page shows the date it was last edited at the bottom.

## Folder structure

```
torn-wiki/
├── index.csv            every page, with its title, files, address and dates
├── _HTML/               the original HTML pages, in the same folders as below
├── items/               1,601 pages, one folder per item type
│   ├── weapons/         primary, secondary, melee, temporary
│   ├── ammo/
│   ├── armor/
│   ├── clothing/
│   ├── jewelry/
│   ├── collectibles/
│   ├── artifacts/
│   ├── flowers/
│   ├── plushies/
│   ├── alcohol/
│   ├── candy/
│   ├── drugs/
│   ├── energy-drinks/
│   ├── medical/
│   ├── boosters/
│   ├── enhancers/
│   ├── tools/
│   ├── materials/
│   ├── electronics/
│   ├── cars/
│   ├── books/
│   ├── supply-packs/
│   ├── special/
│   ├── other/
│   ├── unused/          items that were made but never used in the game
│   ├── sets/            armor, museum and themed clothing sets
│   └── overviews/       pages about a whole type, such as Drug or Weapon
├── combat/              attacking, battle stats, weapon bonuses, status effects
│   ├── weapon-classes/  pistols, rifles, piercing, slashing and so on
│   └── armor-bonuses/   what each armor set's bonus does
├── crimes/              Crimes 2.0 and organized crime
├── factions/            chains, territory, wars
├── companies/           every company type, jobs and working stats
├── education/           every course
├── missions/            Duke's missions and the mission shop
├── casino/              casino games, and chess
├── city/                shops, bank, gym, hospital, jail, markets
├── travel/              each country, and hunting
├── characters/          Duke, Leslie and the other NPCs
├── events/              yearly events and competitions
├── player/              energy, nerve, levels, awards, merits
├── site/                rules, chat, forums, API, FAQ
├── history/             things since replaced or removed, such as Crimes 1.0
└── about-the-wiki/      main page, policies and category lists
```

| Folder | Pages |
|---|---:|
| `items/` | 1,601 |
| `combat/` | 52 |
| `companies/` | 46 |
| `city/` | 46 |
| `about-the-wiki/` | 35 |
| `events/` | 33 |
| `player/` | 32 |
| `site/` | 22 |
| `crimes/` | 17 |
| `casino/` | 15 |
| `education/` | 14 |
| `characters/` | 14 |
| `travel/` | 13 |
| `factions/` | 10 |
| `history/` | 9 |
| `missions/` | 4 |

## Finding a page

Search the repository, or open `index.csv`. Its columns are:

| Column | Meaning |
|---|---|
| `page` | The exact title on the wiki |
| `folder`, `file` | Where its Markdown file is |
| `html_file` | Where its original HTML file is |
| `url` | Its address on the live wiki |
| `categories` | The wiki's own categories for it |
| `last_edited` | When the wiki says it was last edited |
| `saved` | When this copy was made |
| `original_file` | The name the page was downloaded as |

File names can't contain characters such as `:` and `/`, so those are written as `-`. Names that start with a dot lose it: `.25 ACP Round` is `25 ACP Round.md`. The index always has the real title.

## The Markdown files

Each page starts with a block holding its `title`, `url`, `last_edited` and `saved` dates, and where known its `categories`, `item_id` and `image` address. `stub: true` means the wiki marks the page as having very little content. Prices and circulation are from when the page was last built, so treat them as old.

- Info boxes are tables. Merged table cells are repeated in every row they covered, so each row makes sense alone.
- References are footnotes (`[^1]`).
- Links between pages point to the local Markdown files. Some wiki links used an old or plural name, such as "Primary" or "Awards"; those go to the page that covers it, matched by name. About 340 links had no match and still hold the wiki's address.
- Left out on purpose: menus, contents lists, small icons, "create new history" links and the standard "please help expand this article" notices. Larger pictures are plain links, so nothing loads by itself.

