# 💱 Currency Converter

A live currency converter in plain HTML, CSS and JavaScript. Enter an amount, pick two currencies, and it converts with today's real exchange rates from a free public API.

### 🌐 [Open it live](https://vineetsing9019.github.io/JavaScriptProject/)

![HTML5](https://img.shields.io/badge/HTML5-e34f26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572b6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2017-f7df1e?logo=javascript&logoColor=black)
![API](https://img.shields.io/badge/API-ExchangeRate-2ea44f)

<table>
  <tr>
    <td width="62%"><img src="screenshots/converter.png" alt="Converting 100 USD to INR on a laptop"></td>
    <td width="38%"><img src="screenshots/phone.png" alt="The same converter on a phone"></td>
  </tr>
  <tr>
    <td align="center">Laptop</td>
    <td align="center">Phone</td>
  </tr>
</table>

## Features

- Converts between **all 166 world currencies** (every currency the API supports), each with its flag and full name
- Searchable currency list: type a country or currency (e.g. "japan", "yen", "JPY"); popular currencies are shown first
- Swap button to switch From and To, and the result updates while you type
- Shows the rate both ways (1 USD = … INR and 1 INR = … USD) and when the rates were last updated
- Live exchange rates from the free [ExchangeRate API](https://www.exchangerate-api.com/docs/free) (`open.er-api.com`), no API key needed
- Checks the amount before converting (it must be a number above 0)
- Shows "Converting..." while it loads, and a clear message if the internet or the API fails
- Results with thousands separators and two decimals, e.g. `100 USD = 9,337.27 INR`

## How it works

```
Page opens
   │
   ├─ fetch https://open.er-api.com/v6/latest/USD       (async / await, once)
   │      └─ network error or bad response?  →  "Unable to load exchange rates…" + Try again
   │
   ├─ rates = { USD: 1, INR: 92.64, EUR: 0.86, … }       (166 currencies, all "1 USD = …")
   ├─ build the two searchable lists (popular first, then A–Z, with flags and names)
   │
Amount typed / currency picked / swap clicked
   │
   ├─ amount not a number, or ≤ 0?  →  "Please enter an amount above 0."
   └─ rate = rates[TO] ÷ rates[FROM]
      result = amount × rate  →  "100 USD = 9,264.15 INR"
```

The heart of it:

```js
let response = await fetch("https://open.er-api.com/v6/latest/USD");
let data = await response.json();
rates = data.rates;                                  // 1 USD = ... for every currency

let rate = rates[toCode] / rates[fromCode];          // e.g. JPY → INR
let converted = amount * rate;
```

Currency names come from the browser itself (`Intl.DisplayNames`), and flags from the free [flagcdn.com](https://flagcdn.com) images, so no long list is written by hand.

## What I used

| Concept | Where |
|---|---|
| Fetch API with `async` / `await` | loading all rates once when the page opens |
| `try` / `catch`, `response.ok` and the API's `result` field | error handling |
| `Number.isFinite` | rejecting empty or non-number amounts |
| DOM methods (`getElementById`, `querySelector`, `innerHTML`, `addEventListener`) | the searchable lists, swap button and live result |
| Array methods (`filter`, `sort`, `concat`, `forEach`) | popular currencies first, then A to Z; search filtering |
| `Intl.DisplayNames` | currency and country names straight from the browser |
| Template literals and `toLocaleString` | building and formatting the result |
| CSS Flexbox, Grid, a media query and CSS variables | layout, phone view and one navy colour theme |

## Run it locally

No install needed:

```bash
git clone https://github.com/Vineetsing9019/JavaScriptProject.git
cd JavaScriptProject
# open index.html in a browser (it needs internet for the live rates)
```

## What I learned

- Calling a real REST API from the browser with `fetch` and `async` / `await`
- Never trusting the response: checking `response.ok` and the data before using it
- Giving the user a clear message for every state: loading, wrong input, no internet
- Formatting money properly with `toLocaleString`

## Next steps

- Remember the last pair in `localStorage`
- A small chart of the rate over the last 7 days

## Author

**Vineetsing Girase**: Java Full Stack Developer, Badlapur, India
[GitHub](https://github.com/Vineetsing9019) · [Portfolio](https://vineetsing9019.github.io/portfolio/)
