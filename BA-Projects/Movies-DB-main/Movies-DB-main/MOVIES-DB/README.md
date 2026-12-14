[Software projects](../../../) / SQL / Python

# Movie ratings database

Connect film metadata to user ratings and compare release trends, genre averages and reviewer activity.

## From schema to queries

1. Open the [relationship diagram](movies.drawio) in diagrams.net to inspect the data model.
2. Review [Part A](partA/PartA.sql) for database preparation and check local file paths before importing data.
3. Run the statements in [Part B](partB/PartB.sql) individually in PostgreSQL. The queries group releases by year and join ratings to movie IDs.
4. See [dataplotter.py](dataplotter.py) for the plotting code.

The raw movie and ratings tables must be supplied separately. The genre query groups by the stored genre field, so combinations of genres can form their own groups.
