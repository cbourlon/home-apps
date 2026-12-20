# madplan

The family's meal planner: a weekly Draft of dinners from our Recipes, then the Shopping List.

## Options

- **demo**: made-up Recipes and a pretend calendar, to try madplan out. Leave off for real use.

## Busy Evenings

Home Assistant sends madplan the busy dates (dates only) every 30 minutes. Without a push in the last day, madplan treats every evening as normal.

## Data and backups

Recipes, Week Plans, the Shopping List and pictures live in the app's data folder. Before each backup madplan writes a clean copy of its database, and the backup keeps that copy. After a restore, madplan starts from it.
