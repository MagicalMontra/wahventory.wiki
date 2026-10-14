# Market prices and filters

Available in Wahventory Refresh Fork **20.0.0.8 and later**.

## Sidebar filters

| Control | Behavior |
| --- | --- |
| **Market price > [threshold]** | Hide items priced strictly above the threshold. |
| **Market price < [threshold]** | Hide items priced strictly below the threshold. |

Both use **gil per item**, matching the **Price** column. Stack totals are not compared. Equal prices remain visible. With both enabled, either matching condition hides the item.

Checkboxes and threshold inputs stay disabled until all requests for the current inventory, selected world and price method settle. The sidebar shows progress. Saved price filters pause during refresh, and discard cannot bypass that wait. With a price filter active, unknown prices remain visible as **No data** but are excluded from discard queues.

Defaults are off, with thresholds of 1,000 gil above and 100 gil below. **Reset** turns the price filters off. **All on** enables them only when prices are ready.

## Settings

Open **Settings > Market Prices > Price method**:

| Method | Estimate |
| --- | --- |
| **Lowest current listing** | The lowest available listing for the selected world and exact normal/HQ quality. This is the default. |
| **Average sale price (4 days)** | Quantity-weighted sales over the current UTC date and preceding three dates, rounded up to whole gil. No sale data means unavailable, even if listings exist. |

Both methods use **Universalis**, a crowdsourced market-data service. Refreshing retrieves its latest snapshot; it does not cause a new in-game market-board scan. The service can have stale or missing data. [Universalis explanation](https://universalis.app/about), [API documentation](https://docs.universalis.app/).

The four-day average follows Universalis's aggregate sales calculation. [Universalis aggregate implementation](https://github.com/Universalis-FFXIV/Universalis/blob/v2/src/Universalis.Application/Controllers/V2/AggregatedMarketBoardDataController.cs).

No independent second provider is included. FFXIVMB's published API documents uploads rather than a supported price-read endpoint; other services may also use Universalis underneath. Changing the **price method** is clearly distinguished from changing the provider. [FFXIVMB public API](https://www.ffxivmb.com/PublicAPI/).

## Reading prices

Hover over a price to see:

- The selected world and normal/HQ quality.
- The pricing method.
- **Market upload:** the selected world's timestamp supplied by Universalis.
- **Fetched:** when Wahventory downloaded the result.

A recent fetch does not mean a recent market upload. If the upload timestamp is missing, the tooltip says so. Unknown or failed responses never become a zero-gil price. Failures retry sooner than valid cached prices; the toolbar refresh forces a new request.

Normal and HQ rows and caches are separate. Prices never silently fall back to another quality or data center. Manual world selection persists until the character actually changes worlds. Price filters cannot cause a selected normal stack to discard a hidden HQ stack.

[Commands](Commands) · [Installation and releases](https://github.com/MagicalMontra/wahventory)
