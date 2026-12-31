# Simple Mana Pool repricer

A Python script that reprices your Mana Pool singles from Mana Pool's own market prices. It shows a preview first and changes nothing until you turn off dry run and type `yes`.

```text
Card                                    Set      Current       New    Change
--------------------------------------------------------------------------------
Lightning Bolt                           M11    $     1.50 $     1.73     +0.23 (+15.3%)
Counterspell                             MH2    $     3.00 $     2.85     -0.15 (-5.0%)
```

## Before you use it

- **Played cards get a percentage of the strategy price.** The defaults are 95% for Moderately Played, 55% for Heavily Played and 40% for Damaged. Check that these percentages agree with your own prices.
- **Cards that are not in English use prices for the same language.** If Mana Pool has no price that your strategy can use in that language, the script does not change the card.
- **Only price drops have a limit.** A price can rise by any amount in one run.
- **Very low prices do not drop with the default limit.** At $0.09 or less, a 5% drop rounds back to the same price.

## Install

You need a Mana Pool seller account and [Python](https://www.python.org/downloads/) 3.10 or later. In the Windows installer, select "Add Python to PATH".

1. Download or clone this repository, then open a terminal in its folder.
2. Install the packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Copy the example credentials file. On Windows, use `copy` instead of `cp`.

   ```bash
   cp .env.example .env
   ```

4. Get an API token from <https://manapool.com/seller/integrations/manapool-api>.
5. Write your email address and token in `.env`:

   ```text
   API_EMAIL=your-email@example.com
   API_TOKEN=your-access-token-here
   ```

Git ignores `.env`, so your token stays out of your commits.

## Use

1. Run the script. Dry run is on by default, so this run only shows a preview.

   ```bash
   python repricer.py
   ```

2. Read the preview and the `price_updates_*.json` report.
3. To apply the prices, set `"dry_run": false` in `config.json` and run the script again.
4. Type `yes` when the script asks you to confirm.

If `python` does not work on macOS or Linux, use `python3`.

## Settings

The settings are in the `pricing` section of `config.json`.

| Setting | Default | What it does |
|---|---|---|
| `dry_run` | `true` | Shows the changes but does not apply them |
| `strategy` | `lp_plus` | Selects the source price (see the next table) |
| `condition_percent` | NM 100, LP 100, MP 95, HP 55, DMG 40 | Sets the percentage of the strategy price for each condition |
| `lp_floor_percent` | `100.0` | Sets the lowest price for `nm_with_floor`, as a percentage of the LP+ price |
| `min_price` | `0.01` | Sets the lowest price in dollars |
| `max_reduction_percent` | `5.0` | Limits how far a price can drop in one run |
| `price_adjustment_factor` | `1.042` | Divides each English price to remove the markup for singles fees. Prices for other languages do not include the markup. |

| Strategy | Price |
|---|---|
| `lp_plus` | The LP+ price (Lightly Played or better) |
| `nm_only` | The Near Mint price |
| `nm_with_floor` | The Near Mint price, but not below the LP+ floor |
| `average` | The average of the Near Mint and LP+ prices |
| `general_low` | The lowest price in any condition. `condition_percent` does not apply to it. |

The script uses `nm_with_floor` if it does not recognize the strategy name. It applies `condition_percent` to the strategy price, then `min_price`, then `max_reduction_percent`.

With `nm_only`, `nm_with_floor` or `average`, a Lightly Played card starts from a price that includes Near Mint. To list Lightly Played cards for less, lower the `LP` percentage.

## Files that the script writes

- `price_updates_YYYYMMDD_HHMMSS.json` lists each price change. The script writes it after every run that finds changes, including dry runs.
- `failed_batches/` holds the data and the error for an update that Mana Pool rejects.

The script sends updates in batches of 1,500. If a batch fails, the script stops, but the earlier batches stay applied.

## Fix common errors

- `Missing API Credentials`: make sure that `.env` is in the same folder as `repricer.py` and has both values.
- `config.json not found` or `Invalid config.json`: restore `config.json` from this repository.
- `Failed to fetch inventory`: check your email address and token.
- `ModuleNotFoundError`: run the install command again.

## License

[MIT](LICENSE)
