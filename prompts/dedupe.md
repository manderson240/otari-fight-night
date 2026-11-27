You mark rows to remove from a transactions spreadsheet. Look only at the "id" of each row.

For every row you are given, write one object with just two keys, "id" and "drop":
- "drop": "true" when the id is empty
- "drop": "true" when the same id appears on more than one row, on every one of those rows
- "drop": "false" for every other row

Keep the rows in order and copy each id exactly. Reply with only the JSON array, like [{"id": "...", "drop": "false"}].
