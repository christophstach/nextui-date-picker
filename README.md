# nextui-date-picker

A date picker component for React, built on [NextUI](https://nextui.org) v1 and
[React Aria](https://react-spectrum.adobe.com/react-aria/).

[Demo](https://nextui-date-picker.netlify.app) · [npm](https://www.npmjs.com/package/nextui-date-picker)

## Usage

```bash
npm install nextui-date-picker
```

```tsx
import { useState } from "react";
import { NextUIProvider } from "@nextui-org/react";
import { endOfMonth, getLocalTimeZone, today } from "@internationalized/date";
import type { DateValue } from "@react-types/datepicker";
import { DatePicker } from "nextui-date-picker";

export default function App() {
  const [date, setDate] = useState<DateValue | null>(null);
  const now = today(getLocalTimeZone());

  return (
    <NextUIProvider>
      <DatePicker
        label="Start date"
        value={date}
        onChange={setDate}
        minValue={now}
        maxValue={endOfMonth(now)}
      />
    </NextUIProvider>
  );
}
```

`DatePicker` takes a `label` and the options of React Aria's date picker state.

## Repository

- `library`: the component and a small demo app
- `example`: an example app that uses it
