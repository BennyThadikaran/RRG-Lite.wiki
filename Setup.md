The configuration file for `RRG-Lite` uses a JSON file. By default, it looks for `src/user.json`. However, you can define multiple configuration files.

Below is a sample configuration file set to its default values:

```json
{
  "DATA_PATH": "",
  "WATCHLIST_FILE": null,
  "BENCHMARK": null,
  "PERIOD": 52,
  "WINDOW": 14,
  "LOADER": "EODFileLoader",
  "DEFAULT_TF": "daily",
  "DATE_COLUMN": "Date",
  "DATE_FORMAT": null
}
```

### General Fields

- **DATA_PATH**: (REQUIRED) - The path to the folder containing OHLC (Open, High, Low, Close) data files in CSV format.

#### Other Optional Fields
- **WATCHLIST_FILE**: (OPTIONAL) - The path to the watchlist CSV file. See details below.
- **LOADER**: (OPTIONAL - Default `EODFileLoader`) - The class used for loading the OHLC data.
- **DEFAULT_TF**: (OPTIONAL - Default `daily`) - The default timeframe for the OHLC data in your CSV files. Options depend on the `Loader` class:
  - `"EODFileLoader"`: `daily`, `weekly`, `monthly`, `quarterly`.
- **DATE_COLUMN**: (OPTIONAL - Default `Date`) - The name of the date column in your OHLC files. If the column is not named `Date`, specify the name here.

#### RRG Specific Fields

- **BENCHMARK**: (OPTIONAL) The benchmark index. The name must match a filename in `DATA_PATH`.
  - For `Nifty 50`, a file named `Nifty 50.csv` must exist in `DATA_PATH`.
- **PERIOD**: (OPTIONAL - Default `52`) Number of candles of a timeframe to load.
- **WINDOW**: (OPTIONAL - Default `14`) Period used in moving average calculations



## Steps to Create the Configuration File

1. **Create a New JSON File**:
   Create a new file named `user.json` in the `src` folder.

2. **Set Up `DATA_PATH`**:
   Specify the full file path to the folder containing your OHLC data files. (Must be a folder).

   ```json
   "DATA_PATH": "path/to/ohlc/data"
   ```

5. **Set `DATE_COLUMN`** (If Needed):
   If your OHLC files use a different date column name, specify it here. Otherwise, it defaults to `"Date"`.

   ```json
   "DATE_COLUMN": "Date"
   ```

6. **Provide `WATCHLIST_FILE`**:
   Specify the path to your watchlist CSV file.

   ```
   SYMBOL,ABBREV
   nifty bank,bank
   nifty financial services,fin serv
   nifty it,it
   ```


   - File must contain 2 columns: `SYMBOL`, `ABBREV`. 
   - `SYMBOL` must match the filename in `DATA_PATH`.
   - `ABBREV` is a short form of the ticker (if symbol name is too long). For example. `Nifty Consumer Durables` shortened to `Cons. Dur` in chart labels.
   - If `ABBREV` is not specified, the text label defaults to the value in `SYMBOL`.

   ```json
   "WATCHLIST_FILE": "path/to/watchlist/file"
   ```

9. **Save the Configuration File**:
   Save the `user.json` file with the specified settings.

You can create multiple config files for different data sources.

To use a config file other than user.json, use the `-c` or `--config` followed by the file path to your config file.

```bash
py init.py -c bank.json
```

## TROUBLESHOOTING

OHLC data must be a CSV file and contain `Open, High, Low, Close` columns to work correctly.

**Windows users** - Use forward slash `/` in your file paths to avoid JSON parsing errors. `~/path/to/folder`