# Usage: searchHolidays

The `searchHolidays` function allows you to search for holidays based on a query string.

## Syntax

```typescript
function searchHolidays(query: string, year: number, filters: any = {}): Holiday[]
```

## Parameters

- `query`: A string to search for in holiday names, types, or countries.
- `year`: The year to calculate dates for movable holidays.
- `filters` (optional): An object containing filter options.
  - `types`: A string or array of strings to filter holidays by type.
  - `countries`: A string or array of strings to filter holidays by country.

## Return Value

An array of Holiday objects that match the search query and filters.

## Example

```javascript
const holidays = searchHolidays('Christmas', 2024, { countries: 'US' });
console.log(holidays);
```

This will return an array of holidays in the United States in 2024 that match the query "Christmas".