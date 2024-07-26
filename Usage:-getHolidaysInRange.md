# Usage: getHolidaysInRange

The `getHolidaysInRange` function returns an array of holidays within a given date range.

## Syntax

```typescript
function getHolidaysInRange(startDate: Date, endDate: Date, filters = {}): { date: Date, holidays: Holiday[] }[]
```

## Parameters

- `startDate`: A Date object representing the start of the range.
- `endDate`: A Date object representing the end of the range.
- `filters` (optional): An object containing filter options.
  - `types`: A string or array of strings to filter holidays by type.
  - `countries`: A string or array of strings to filter holidays by country.

## Return Value

An array of objects, each containing a date and an array of holidays for that date.

## Example

```javascript
const startDate = new Date(2024, 0, 1); // January 1, 2024
const endDate = new Date(2024, 11, 31); // December 31, 2024
const holidays = getHolidaysInRange(startDate, endDate, { countries: ['US', 'UK'] });
console.log(holidays);
```

This will return an array of all holidays in 2024 for the United States and United Kingdom.