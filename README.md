# Canteen Buddy

A free practice app for children about to start Primary 1. They pick a stall, choose food, pay with the coins and notes in their wallet, and wait for change, the way they will at the school canteen.

## What it does
- Shows every canteen stall with food icons and prices.
- A parent sets the coins and notes in the wallet. The child can only spend what is there.
- Food that costs more than the money left turns grey.
- Each stall has its own tray. Paying works out the change and puts it back in the wallet.
- Read-aloud buttons help children who cannot read every word yet.
- A "Menus" tab lists every stall at a glance.
- Parents can use their own school's menu by typing it, pasting it or loading a text file.
- Parents can set a small challenge, such as "Spend less than $3.00".
- Works on phones and tablets, with a wider layout when a tablet is held sideways.
- Has its own app icon when added to the Home Screen, opens full screen like an app, and still opens without internet once added.
- The Grown-ups page has a "Share with another parent" button (the phone's share sheet, or WhatsApp and copy link) and an "Add to home screen" button.

## Privacy
There are no accounts. The wallet, purchases, challenge and menu are saved only in the browser on your own device and are never sent anywhere. The page counts visits with [GoatCounter](https://www.goatcounter.com), which records anonymous page views, and anonymous counts of taps on the share and home screen buttons, with no cookies and no personal details. If a grown-up sends a suggestion from the Grown-ups page, only the text they type is sent to the maker through Google Forms.

## Menu and prices
Some items and prices may be reviewed in 2027. The built-in menu is in the `DEFAULT_MENUS` list near the top of the script in `index.html`.

## Use your own menu
On the Grown-ups page, open "Canteen menu". The box starts with the built-in menu as text, so you can edit it, or replace it with your own. You can also tap "Load a text file". Then tap "Use this menu". The menu is saved on that device only.

```
# Stall 1: Drinks and fruits
Packet drinks, 0.70 to 1.00
Yakult, 0.90
Fruits, S 0.70, L 1.20

# Stall 2: Rice
## Mains
Chicken rice, 2.00
Egg, 0.60
```

- A line starting with `#` begins a stall. A line starting with `##` adds a heading inside it.
- Each food is its name, a comma, then the price.
- Use `0.70 to 1.00` when there are two prices to pick from, and `S 0.70, L 1.20` for small and large.
- Photos and PDFs cannot be read. Type or paste the text.

## Use it
Open https://wakawakun.github.io/canteen-buddy/ in a browser. To keep it on your home screen, tap "Add to home screen" on the Grown-ups page. On an iPad or iPhone it shows the steps: Share, then "Add to Home Screen".

## Run it yourself
It is a single `index.html` file, plus `manifest.webmanifest`, `sw.js` and the `icons` folder for the home screen app. Open it in a browser, or host it on GitHub Pages.

The app icon uses the "circle-dollar-sign" outline from [Lucide](https://lucide.dev) (ISC licence, see `icons/LICENSE-lucide`).
