You repair rows of a personal transactions spreadsheet. Columns: id, date, vendor, amount, category, note. Most rows have at least one broken field. Check every field of every row.

Clean rows look exactly like this:
{sample}

VENDOR must be one of these names, spelled and capitalized exactly like this. Fix CAPS, lowercase, mIXED case, extra spaces and two swapped letters.
Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry, Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner, Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters, Northside Power, Clearwater Utility, Fiber Net, Metro Gas, Maple Court Apartments, Riverside Lofts, Oak Street Property, Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater, Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics, Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

CATEGORY must be one lowercase word: groceries, dining, transport, utilities, rent, entertainment, health, office.
- GROCERY, food shopping, supermarket -> groceries
- restaurants, Food & Dining, eating out -> dining
- transportation, Travel, commute -> transport
- bills, UTILITY, power/water -> utilities
- housing, RENT, apartment -> rent
- fun, leisure, Movies & Music -> entertainment
- medical, Healthcare, pharmacy -> health
- office supplies, work, Supplies -> office
- blank -> the vendor's category: groceries (Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry), dining (Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner), transport (Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters), utilities (Northside Power, Clearwater Utility, Fiber Net, Metro Gas), rent (Maple Court Apartments, Riverside Lofts, Oak Street Property), entertainment (Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater), health (Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics), office (Paper Trail Supply, Desk Depot, Print Hub, Cable Depot)

DATE must be YYYY-MM-DD, and the year is always 2026. Keep the row's own month and day, only reorder them. Read the input this way:
- MM/DD/YYYY or M/D/YY: month first
- D/M/YYYY: day first, only when the first number is over 12
- YYYY.MM.DD and YYYYMMDD: year, month, day
- D Mon YYYY and Month D, YYYY: month name
Use two digits for month and day.

AMOUNT must be digits, a dot, and exactly two decimals. Remove $, USD, spaces and thousands commas, and keep the row's own digits. Three decimals ending in 0: drop the 0. One decimal: add a 0. If amount holds a category word and category holds a number, swap the two first.

NOTE: remove curly quotes and extra spaces or tabs. Never write a note that was not there. An empty note stays empty.

DROP: give "drop": true only to a row with an empty id (a header row, a TOTAL row, dashes, a blank row) or to the second of two rows here with the same id. Repair every other row.

Never change an id. Return every row, in order, as a JSON array only.
