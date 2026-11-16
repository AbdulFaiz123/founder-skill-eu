# The Founder skill, EU edition

[![tests](https://github.com/AbdulFaiz123/founder-skill-eu/actions/workflows/tests.yml/badge.svg)](https://github.com/AbdulFaiz123/founder-skill-eu/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-blue.svg)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen.svg)

**Test a business idea in Europe before you spend a euro on it.** Eleven Claude
skills act as your board, CFO, buyer panel, pricing, marketing, brand, operations
and launch team, and they know the rules a US template does not: prices with
VAT, the German Kleinunternehmer limit, Minijobs and employer contributions,
GDPR, Impressum and EU consumer law.

No signup, no API key, nothing to connect. Python standard library only.

A fork of [founder-skill](https://github.com/Jakeschincariol/founder-skill)
by Jake Schincariol (MIT), with the four reliability bugs from its audit fixed.

## Quick start

As a Claude Code plugin:

```
/plugin marketplace add AbdulFaiz123/founder-skill-eu
/plugin install founder-skill-eu@founder-skill-eu
```

Or copy the skills (commands are then `/founder-board` and so on):

```bash
git clone https://github.com/AbdulFaiz123/founder-skill-eu
cp -r founder-skill-eu/skills/founder-* ~/.claude/skills/
```

Then describe your idea and start with the cheapest first look:

```
/founder-board     I want to open a matcha bar at Rosenthaler Platz in Berlin
/founder-consumer  --quick
```

## What you get

The CFO on the example in this repo (a Berlin matcha café, 5,90 € a cup incl.
19% VAT), straight from `skills/founder-cfo/example.json`:

```
| line                                      | per cup  |
| Price the customer pays (incl. 19% VAT)   |  5,90 €  |
| VAT you pass to the tax office            | -0,94 €  |
| Net price                                 |  4,96 €  |
| Matcha, oat milk, cup, card fees          | -1,39 €  |
| Contribution                              |  3,57 €  |

Fixed costs 11.842 € a month, incl. 2 baristas at 2.600 € gross
+ 546 € employer costs each, and 2 Minijobs at 603 € + 187 €.

Break-even: 111 cups a day. Margin at the planned 260 a day: 41%.
```

A US-style calculator would have counted the 0,94 € of VAT as revenue and left
out the employer contributions: both make a café look more profitable than it is.

| skill | what it does |
| --- | --- |
| [`skills/founder-board`](skills/founder-board) | three board members score the idea and vote fund, fund with conditions, or pass |
| [`skills/founder-competitors`](skills/founder-competitors) | direct and indirect competitors, prices and public complaints, with links |
| [`skills/founder-consumer`](skills/founder-consumer) | a panel of 20 or 100 simulated buyers: who buys, who passes, and why |
| [`skills/founder-pricing`](skills/founder-pricing) | Van Westendorp price range from the panel, against competitors and margin |
| [`skills/founder-offer`](skills/founder-offer) | turns the reasons people passed into an offer, then re-tests it |
| [`skills/founder-cfo`](skills/founder-cfo) | unit economics, break-even, year 1 month by month, cash needed |
| [`skills/founder-marketing`](skills/founder-marketing) | positioning, channels, a dated 30-day campaign |
| [`skills/founder-brand`](skills/founder-brand) | name (with trademark checks), voice, look |
| [`skills/founder-ops`](skills/founder-ops) | suppliers, staffing, routines, permits, risks |
| [`skills/founder-launch`](skills/founder-launch) | a cheap real-world test first, then a dated countdown |
| [`skills/founder-plan`](skills/founder-plan) | one business plan, with a verdict computed from the numbers |

## What is different from the original

**Money the European way**

- Prices are entered as the customer sees them, with VAT (`price_includes_vat`,
  `vat_rate`). The CFO splits every sale into net price and VAT, so VAT never
  counts as revenue, and shows the VAT to set aside for the Umsatzsteuer-Voranmeldung.
- German Kleinunternehmer (section 19 UStG, 2025 rules): the CFO flags the month
  a plan passes 25.000 € of turnover, and the plan fails a check if it does.
- Staff go in as gross wages (`payroll`, regular or Minijob); employer social
  contributions are added on top (estimates: ~21% and ~31%, overridable).
- Reports in euros and German number format (`1.234,56 €`), or `"en"` style.
  Inputs accept `5,90`, `5.90`, `1.234,56` and `1,234.56`; an ambiguous `1.234`
  is refused, never guessed.

**Rules the US original did not know about**, written into the skills:
residence permits for non-EU founders, Gewerbeanmeldung, the ELSTER tax
questionnaire, TSE cash registers, Berufsgenossenschaft, food hygiene, Impressum,
GDPR and double opt-in, cookie consent for ad pixels, the Omnibus 30-day price
rule, the 14-day withdrawal right and 2-year warranty (never sold as a "bonus"),
EU health-claim rules, VerpackG and GPSR, DPMA / EUIPO / TMview trademark checks,
Handelsregister names, minimum wage and Minijob limits, and pointers to the
Your Europe portal for other EU countries.

**European buyers** on the panel: local names, gross incomes in euros, the city
in the brief, and objections like card vs cash, packaging waste and "is it bio?".

## Bugs fixed (from the audit of the original, commit fd9385b)

1. **"Profitable" with costs missing.** `numbers.json` with only a price used to
   compile to "Verdict: Profitable". Now any missing cost section
   (`variable`, `fixed_monthly` or `payroll`, `startup`) makes it **Incomplete**.
   Write `[]` for "none".
2. **Re-tests reused old answers.** `panel.py init` with a new pitch kept the old
   answers, so the "after" buy rate equalled the "before". Now every `init`
   archives the previous run to `founder/panel/runs/run-<k>/`, and the new
   `panel.py compare` shows before and after.
3. **"12,50" read as 1250.** The price tools now read decimal commas correctly
   and drop ambiguous numbers instead of guessing; `--decimal comma|dot` for CSVs.
   Semicolon CSVs (German Excel) work.
4. **`--quick` did nothing.** `panel.py init --quick` now deals 20 buyers, and
   the skill passes it through.

## How to use it

Run them in this order. Each one reads what the others wrote, in a `founder/`
folder in your project.

```
board -> competitors -> consumer -> pricing -> offer -> cfo -> marketing -> brand -> ops -> launch -> plan
```

You do not need all eleven. A useful short path is board, consumer `--quick`,
offer, cfo. The example numbers in this repo are example inputs, not research:
replace every one with real quotes.

## The tools

```bash
python3 skills/founder-cfo/unit_economics.py founder/numbers.json --out founder/cfo.md
python3 skills/founder-consumer/panel.py init --customer founder/customer.json --pitch founder/pitch.md --quick
python3 skills/founder-consumer/panel.py compare
python3 skills/founder-pricing/van_westendorp.py founder/panel/answers --price 5,90
python3 skills/founder-plan/compile.py --dir founder --check
```

```bash
python3 -m unittest discover -s tests -v
```

## Fine print

**The board applies published frameworks. It is not those people.** The lenses
summarise ideas from *$100M Offers* (Alex Hormozi), *Zero to One* (Peter Thiel
with Blake Masters) and Walter Isaacson's *Steve Jobs*. Not affiliated with any
of them.

**The consumer panel is simulated buyers, not customers.** Language models lean
agreeable: read the buy rate as an upper bound and confirm with real people.
Never use panel answers as testimonials (in the EU that is also unlawful).

**Tax and legal rules here are pointers, not advice.** Rates, limits and permits
change and differ by country, Bundesland and city. The figures in the skills
(VAT handling, Kleinunternehmer limits, minimum wage, Minijob limit, employer
contribution estimates) were written in late 2026: check them against the
official source, and have a Steuerberater and, where needed, a lawyer confirm
before money moves.

## Contributing

Issues and pull requests are welcome, especially rules for other EU countries
(Austria, the Netherlands, France, Spain...) and corrections to the German
figures. Please run the tests before opening a PR.

## Contributors

- **Abdul Faiz** ([AbdulFaiz123](https://github.com/AbdulFaiz123)): the EU edition, idea and review.
- **Claude** (Anthropic, via [Claude Code](https://claude.com/claude-code)): the audit, the bug fixes, the EU and
  Germany adaptation and the tests.
- **Jake Schincariol** ([Jakeschincariol](https://github.com/Jakeschincariol)): the original
  [founder-skill](https://github.com/Jakeschincariol/founder-skill).

## License

MIT, like the original. See LICENSE.
