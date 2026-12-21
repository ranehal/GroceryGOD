# GroceryGOD

**Every bazaar. One price board.** The real price per kilo, litre and piece across eight Bangladeshi grocery stores, with months of daily price history.

**Live:** https://grocerygod.vercel.app

[![GroceryGOD launch trailer](media/grocerygod-trailer-preview.gif)](media/grocerygod-trailer.mp4)

▶ [Watch the 30-second launch trailer](media/grocerygod-trailer.mp4)

## What it does

- **Real price per unit.** A 5 kg bag at ৳1,950 and a 1 kg bag at ৳400 become ৳390/kg and ৳400/kg, so packs of different sizes can be compared directly.
- **Eight stores on one board.** Shwapno, Chaldal, Meena Bazar, Othoba, Metro Mart, Unimart, Shotej Bazar and FooDIE Mart.
- **Price history.** Daily prices since February 2026, so a price drop can be told apart from a true all-time low.
- **Price drops and restocks.** Filters for the biggest drops, new items and out-of-stock items.

As of 22 December 2026 the board tracks 61,587 products.

## What is in this repository

This is the public **data** branch behind the site. It holds the daily price snapshots (Parquet files, manifests and encrypted backups) that the dashboard reads. The scrapers and the dashboard source are kept in a private project and are not published here.

## Trailer

The trailer was built from live GroceryGOD data with HTML and GSAP, and rendered to video. Every price and count in it was read from the site on 22 December 2026.

---

ভালোবাসা অবিরাম - NEHAL 💖
