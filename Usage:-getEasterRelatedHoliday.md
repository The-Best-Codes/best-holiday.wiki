# Usage: getEasterRelatedHoliday

The `getEasterRelatedHoliday` function calculates the date of a holiday related to Easter for a given year.

## Syntax

```typescript
function getEasterRelatedHoliday(year: number, offsetDays: number = 0): Date
```

## Parameters

- `year`: The year for which to calculate the Easter-related holiday.
- `offsetDays` (optional): The number of days before or after Easter Sunday. Default is 0.

## Return Value

A Date object representing the calculated holiday.

## Example

```javascript
const goodFriday = getEasterRelatedHoliday(2024, -2);
console.log(goodFriday);
```

This will return the date of Good Friday in 2024 (2 days before Easter Sunday).