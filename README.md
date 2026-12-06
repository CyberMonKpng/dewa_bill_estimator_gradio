# DEWA Home Electricity Bill Estimator
The app estimates a monthly DEWA electricity bill from a list of appliances. The user enters an appliance name, its power in watts and its hours of use per day. The app calculates the monthly energy (kWh), applies the DEWA slab tariff (or a flat commercial rate), adds the fuel surcharge and 5% VAT, and draws a bar chart of energy use by appliance. An invalid entry shows an error message and keeps the appliances already added.

## Files

| File | What it is |
|---|---|
| `DEWA_Bill_Estimator_Phase3_Gradio.ipynb` | The Gradio application (Colab notebook) |
| `dewa_core.py` | Core logic: `DewaBill` class and `CommercialBill` subclass |
| `test_dewa_core.py` | Test script (35 tests) |
| `DEWA_Bill_Estimator_Phase2_Test_Log.docx` | Test log with results |
| `requirements.txt` | Required packages |

## Required packages

- Python 3.10 or newer
- gradio 6 (`gradio>=6,<7`)
- pandas
- matplotlib

Google Colab already has pandas and matplotlib. The notebook installs Gradio in its first cell.

## Launch steps

### Option A: Google Colab (recommended)

1. Go to https://colab.research.google.com and sign in.
2. Choose **File > Upload notebook** and select `DEWA_Bill_Estimator_Phase3_Gradio.ipynb`.
3. Choose **Runtime > Run all**.
4. Wait for the last cell to finish. It shows the app below the cell and prints a public link. Open either one.

### Option B: on your own computer

1. Install the packages: `pip install -r requirements.txt`
2. Run the console version of the core code: `python dewa_core.py`
3. Run the tests: `python test_dewa_core.py` (expected last line: `35 of 35 tests passed`)
4. To run the Gradio app, open the notebook in Jupyter or VS Code and run all cells.

## Sample inputs and expected output

**Valid input**

1. Account type: **Residential**, click **Start estimate**.
2. Appliance name **Refrigerator**, Power **150**, Hours per day **24**, click **Add appliance**.
3. Appliance name **Air conditioner**, Power **1500**, Hours per day **10**, click **Add appliance**.
4. Click **Show bill**.

Output: total energy **558.00 kWh**, energy charge AED 128.34, fuel surcharge AED 33.48, subtotal AED 161.82, VAT AED 8.09, **total AED 169.91**. The chart shows two bars: Air conditioner 450.00 kWh and Refrigerator 108.00 kWh.

**Invalid input, then correction**

1. Enter Power **ten** for an appliance and click **Add appliance**.
2. A pop-up shows: *Enter a valid power in watts greater than zero.* The appliance table is unchanged.
3. Change the power to **1500** and click **Add appliance** again. The appliance is added.

## Test log

`python test_dewa_core.py` runs 35 tests (normal, boundary and invalid inputs, the subclass, and an error followed by a correction) and prints PASS or FAIL for each. The results are recorded in `DEWA_Bill_Estimator_Phase2_Test_Log.docx`.

## Notes

- Tariff: residential slabs of 0.23, 0.28, 0.32 and 0.38 AED per kWh (each slab covers 2,000 kWh, the last is open-ended), commercial flat rate 0.38 AED per kWh, fuel surcharge 0.06 AED per kWh and 5% VAT. The slab colour names (Red, Green, Blue, Yellow) are this project's own labels.
- The fuel surcharge is a constant at the top of the code and can be changed if DEWA's rate changes.
- The estimate covers electricity only, and assumes a 30-day month.
