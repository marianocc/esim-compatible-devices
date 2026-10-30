# eSIM Compatible Devices

An open, regularly updated list of smartphones, tablets and laptops that support **eSIM** technology — covering Apple, Samsung, Google, Xiaomi, OnePlus, OPPO, realme, Honor, Huawei, Motorola, Sony, vivo, Nothing, Fairphone and more — including the regional exceptions that matter (for example, many models sold in mainland China or Hong Kong have no eSIM).

The data is provided as a single machine-readable JSON file so anyone can reuse it in apps, websites, or tools.

## 🔎 Looking for a searchable version?

Use the **live, searchable device checker** at
**[telcomia.com/compatible-devices](https://www.telcomia.com/compatible-devices)** — type your phone model and instantly see whether it supports eSIM.

This dataset powers that page and is maintained by [Telcomia](https://www.telcomia.com), a travel eSIM and travel-intelligence platform.

## 📦 Data

The full dataset lives in [`devices.json`](./devices.json):

```json
{
  "name": "eSIM Compatible Devices",
  "source": "https://www.telcomia.com/compatible-devices",
  "updated": "2026-10-30",
  "devices": [
    {
      "brand": "Apple",
      "models": ["iPhone 18 Pro / 18 Pro Max / iPhone Duo", "..."]
    }
  ]
}
```

Each entry groups one `brand` with a list of compatible `models`. Regional limits are noted in brackets, e.g. `(not mainland China models)` or `(Japan models only)`.

Last full audit: **30 October 2026**, against manufacturers' official specifications and support pages.

## 🚀 Usage

Fetch the raw file directly:

```bash
curl -s https://raw.githubusercontent.com/marianocc/esim-compatible-devices/main/devices.json
```

```js
const data = await fetch(
  "https://raw.githubusercontent.com/marianocc/esim-compatible-devices/main/devices.json"
).then((r) => r.json());

const supportsEsim = (query) =>
  data.devices.some((b) =>
    b.models.some((m) => m.toLowerCase().includes(query.toLowerCase()))
  );
```

## 🤝 Contributing

Spotted a missing or newly released device? **Pull requests are welcome.** Add the model to the right brand in `devices.json` and open a PR.

## ⚠️ Disclaimer

This list is maintained on a best-effort basis and may not include every eSIM-capable device. The quickest check on any phone: dial **\*#06#** — if an **EID** number appears, the phone supports eSIM. The phone must also be unlocked (not tied to a carrier). Smartwatches with LTE use your carrier's phone plan and cannot take a travel eSIM.

## 📄 License

[MIT](./LICENSE) — free to use, copy, and redistribute, including commercially, with attribution.

---

Maintained by **[Telcomia OÜ](https://www.telcomia.com)**.
