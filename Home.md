| english | german |
|---------|---------|
|Based on Andy Allan’s OSM-Style the OSM-data is loaded to the postgres/postGIS database with osm2pgsql. You need an *Style.txt* file to genarate the right columns in the database. In Andy Allan’s *Style.txt* template is no column to design the hiking lines/ways, so we add the column `sac_scale` to *OptimapCustom.style.txt*. See the example below: |Ausgehend vom OSM-Stil von Andy Allan, werden OSM-Daten mittels osm2pgsql in eine  postgres/postGIS-DB eingeladen. Dafür wird eine *Style.txt*-Datei benötigt, die das Anlegen der Spalten in der DB regelt. Da in der Vorlage von Andy Allan nicht alles enthalten ist was für die Gestaltung der komoot-Karte nötig ist, muss hier die Spalte `sac_scale` hinzugefügt werden:|
| **example** `*.style.txt` | **Beispiel** `*.style.txt` |

```
# OsmType  Tag          DataType     Flags
node,way   access       text         linear
node,way   addr:housename      text  linear
node,way   addr:housenumber    text  linear
…
node,way   sac_scale    text         linear # OPTIMAP CUSTOM STYLE
node,way   service      text         linear
node,way   shop         text         polygon
…

# Area tags
# We don't make columns for these tags, but objects with them are areas.
# Mainly for use with hstore
way         abandoned:aeroway       text    phstore
…

# Deleted tags
# These are tags that are generally regarded as useless for most rendering.
# Most of them are from imports or intended as internal information for mappers
# Some of them are automatically deleted by editors.
# If you want some of them, perhaps for a debugging layer, just delete the lines.

# These tags are used by mappers to keep track of data.
# They aren't very useful for rendering.
node,way    note                    text    delete
...

...
```
| english | german |
|---------|---------|
| You can find the `opstimapCustom.style.txt` in the main folder of the *map_png* repository. First you have to create a database (in our case ‘tirol’) with the extensions *postgis* and *hstore* (`CREATE EXTANSION hstore; CREATE EXSTANSION postgis;`). With the following command you can start loading the osm data to the database: | Die angepasste Style-Datei `optimapCustom.style.txt` befindet sich im Hauptordner des Repository. Zunächst wird eine Datenbank ‘tirol’ mit den Erweiterungen *postgis* und *hstore* (`CREATE EXTANSION hstore; CREATE EXSTANSION postgis;`) angelegt. Mit folgendem Befehl wird das Einladen der Daten in die PostGIS gestartet: |

`osm2pgsql -S /to/your/repro/folder/optimapCustom.style.txt -U postgres -d tirol -k /to/your/data/folder/demo/oberbayern-latest.osm.pbf`

| english | german |
|---------|---------|
| Next is to add the column `sac_scale` to the SQL queries of the TileMill classes **.bridges-fill**, **.roads-fill** und **.tunnels-fill** | Die Spalte `sac_scale` muss dann in den TileMill-Klassen **.bridges-fill**, **.roads-fill** und **.tunnels-fill** in die SQL-Abfrage hinzugefügt werden. |