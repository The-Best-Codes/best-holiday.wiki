# Usage: getHolidaysForDay

The `getHolidaysForDay` function returns an array of holidays for a given date.

## Syntax

```typescript
function getHolidaysForDay(date: Date, filters: any = {}): Holiday[]
```

## Parameters

- `date`: A Date object representing the day for which to get holidays.
- `filters` (optional): An object containing filter options.
  - `types`: A string or array of strings to filter holidays by type.
  - `countries`: A string or array of strings to filter holidays by country.

## Return Value

An array of Holiday objects that occur on the specified date.

## Example

```javascript
const date = new Date(2024, 11, 25); // December 25, 2024
const holidays = getHolidaysForDay(date);
console.log(holidays);
```

This will return an array of holidays that occur on December 25, 2024.