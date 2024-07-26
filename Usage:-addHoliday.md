# Usage: addHoliday

The `addHoliday` function allows you to add a new holiday to the list of holidays.

## Syntax

```typescript
function addHoliday(holiday: any): void
```

## Parameters

- `holiday`: An object representing the holiday to add. It must have either a `date` function or a `calculate` function.

## Example

```javascript
addHoliday({
  name: "My Custom Holiday",
  date: (year) => new Date(year, 5, 15), // June 15th every year
  country: "US",
  type: "Custom"
});
```

This adds a new custom holiday on June 15th every year for the United States.

## Note

If the holiday object doesn't have a `date` function or a `calculate` function, an error will be thrown.