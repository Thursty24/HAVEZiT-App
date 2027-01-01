<p align="center"><img src="images/logo.svg" width="520" alt="HAVEZiT"></p>

<p align="center"><b>"Do we have it?"<br>Now there's an answer. HAVEZiT.</b></p>

You're standing in the shop. Was there still milk? Did someone finish the eggs? Is that tin of beans from 2019 still hiding behind the rice?

Every household asks *"do we have it?"* a hundred times a week, usually by shouting down the passage or by buying a third jar of cinnamon. HAVEZiT ends the guessing. It knows what's in the cupboard, what's about to expire, what's on the shopping list, and what's for dinner on Thursday, and everyone at home sees the same answer.

It runs on your own server, in your browser and in the Android app. There's no cloud account, no subscription and no advertising, and your shopping habits stay in your house.

[Install the server](#1-install-the-server) · [Install the Android app](#2-install-the-android-app) · [Using it away from home](#using-it-away-from-home)

<p align="center">
  <img src="images/home.png" width="200" alt="Home in the evening: tonight's dinner, the week and every section">
  <img src="images/shopping.png" width="200" alt="The shopping list, grouped by category">
  <img src="images/recipe.png" width="200" alt="A recipe that knows what is in stock">
  <img src="images/meal-planning.png" width="200" alt="The week's meal plan">
</p>
<p align="center"><img src="images/tablet.png" width="720" alt="HAVEZiT on a tablet, in the dark theme"></p>

## What it does

### Inventory

- Products with pictures, units and packs, in your own storage places and categories
- Stock with expiry dates, oldest used first, and warnings for what expires soon or runs low
- Scan a barcode to find a product, add stock or take it out
- Every product gets its own code, such as HOME-0001, made from your household name, to print on a label
- Print labels from the Android app, straight to a Bluetooth label printer or through any printer set up on your phone
- Import products from Excel, CSV or text, and export them again
- Count what is on the shelves: Home shows how many items you have, not just how many products

### Shopping

- Several shopping lists, shared by the whole household
- Suggestions for what is low or has run out, or low stock added by itself
- Tick items off in the shop, even in that one aisle with no signal: the Android app sends the changes when it can
- Put what you bought straight into stock

### Recipes and meals

- Recipes with photos, or imported from a web link
- Cooking mode with timers, and stock taken out when you have cooked
- "What can I make?" with what is already in the cupboard
- One shared meal plan by day and week, with the week's ingredients checked against stock

### Your household

- An Owner, Members and Viewers, who join with an invitation code
- Daily backups, which you can download and restore
- Light and dark themes, and [Home Assistant support](#3-add-it-to-home-assistant-optional)

## 1. Install the server

The server needs a computer with an Intel or AMD processor and Docker.

### ZimaOS and CasaOS

1. Open the App Store, choose to install a customized app, then Import.
2. Paste the contents of [zimaos/docker-compose.yml](zimaos/docker-compose.yml).
3. Change `/path/to/havezit-data` to the folder for HAVEZiT's data, such as `/DATA/AppData/havezit` on CasaOS or `/ZimaOS-HD/AppData/havezit` on ZimaOS. Keep it on a local disk.
4. Install, and open HAVEZiT from your apps.

### Docker Compose

1. Put [docker-compose.yml](docker-compose.yml) in a folder on the server.
2. Run `docker compose up -d` and open `http://<address of the server>:9283`.

### First steps

Open HAVEZiT and create your household and the Owner. Then invite the others under Settings, Members.

## 2. Install the Android app

1. Download the APK from the [latest release](https://github.com/Thursty24/HAVEZiT-App/releases/latest) on your phone. It needs Android 8 or later, and works on phones and tablets.
2. Open it, and allow your browser to install apps if Android asks.
3. Enter the address of your server, such as `192.168.1.20:9283` or `https://havezit.example.com`, and sign in.

From version 1.2.0 the app looks for new versions on this page (it asks GitHub only, and sends nothing about you). When one is out, tap **Update**; Android asks you to confirm the install. You can turn this off under Settings, App updates. Versions before 1.2.0 do not update by themselves: install 1.2.0 over the old one once.

### Print labels

Open a product and tap **Print label**. Its QR code opens the product when you scan it.

- **Bluetooth label printer:** open **Settings, Label printer**, find your printer and follow the calibration. Have the size of your labels and the gap between them ready; it uses about 2 labels. This works with printers that use the TSPL label language. It is tested with the P1 (shown in Bluetooth as `P1_` and some characters); other printers may work.
- **Any other printer:** choose **Print another way**, which uses your phone's own print screen and can also save a PDF.

After shopping, **Update Inventory** offers to print labels for everything you bought, with the numbers already filled in. You can change or turn this off under **Settings, Label printer**.

## 3. Add it to Home Assistant (optional)

Show your meal plan and stock in Home Assistant. It only reads from HAVEZiT and talks straight to your own server, with no cloud in between.

1. In Home Assistant, open **HACS**, then the menu (⋮), then **Custom repositories**.
2. Add `https://github.com/Thursty24/HAVEZiT-HomeAssistant` with the type **Integration**.
3. Search HACS for **HAVEZiT**, download it, and restart Home Assistant.
4. In HAVEZiT, the Owner opens **Settings, Home Assistant** and chooses **Create connection key**. Copy the key: it is shown only once.
5. In Home Assistant, go to **Settings, Devices & services, Add integration**, choose **HAVEZiT**, and enter your server's address, such as `http://192.168.1.20:9283`, and the key.

You get:

| Entity | Shows |
| --- | --- |
| `calendar.havezit_meals` | The next 14 days of meals |
| `sensor.havezit_todays_dinner` | Today's dinner |
| `sensor.havezit_next_meal` | The next meal still to come |
| `sensor.havezit_shopping_list_items` | Items still to buy |
| `sensor.havezit_running_low` | Products running low |
| `sensor.havezit_out_of_stock` | Products out of stock |
| `sensor.havezit_expiring_soon` | Products expiring soon |

Home Assistant checks HAVEZiT every 5 minutes. If the key is replaced or disconnected in HAVEZiT, Home Assistant asks for the new one. Without HACS, copy `custom_components/havezit` from that repository into Home Assistant's `config/custom_components/` folder and restart.

## Using it away from home

HAVEZiT does not provide HTTPS itself. Use a VPN such as Tailscale or WireGuard, or put a reverse proxy, such as Nginx Proxy Manager or Caddy, in front of it, and do not open port 9283 to the internet. Behind your own proxy, set `HAVEZIT_TRUST_PROXY` to `"true"`. Scanning barcodes with the camera in a browser needs HTTPS.

## Forgotten Owner password

Run `docker exec -it havezit havezit reset-owner-password` on the server. Members who forget theirs ask the Owner.

## Update

From version 1.2.0 the Owner sees a notice in HAVEZiT when a new version is out (Settings, Server updates). The server cannot update itself, so follow these steps:

Make a backup under Settings, Backups. Then have ZimaOS or CasaOS update the app, or run `docker compose pull` and `docker compose up -d`. HAVEZiT also makes a backup itself before it changes its database.

## Licence

Free for personal use. Copyright TAZGER. All rights reserved. See [LICENSE](LICENSE).
