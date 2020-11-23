# Description

This entry represents a toponym (settlement, region, etc), a title (knightly order, religious orders, etc) or an administrative unit (kingdom, country, etc).

# Example
```xml
  <LocationEntity>
    <Id>example</Id>
    <GeoNamesId>[Optional: Location ID in GeoNames database]</GeoNamesId>
    <WikidataId>[Optional: Page ID on Wikidata website]</WikidataId>
    <GameIds>
      <GameId game="CK2">b_example</GameId> <!-- [Optional: In-game default name] -->
      <GameId game="HOI4" type="City" parent="7">0000</GameId> <!-- [Optional: In-game default name] -->
    </GameIds>
    <FallbackLocations>
      <!-- The names from these locations will also be used here if other ones are not defined here already -->
      <LocationId>other_example1</LocationId>
      <LocationId>other_example2</LocationId>
    </FallbackLocations>
    <Names>
      <Name language="Romanian_Before1945">Romanian name for e.g. HOI4</Name>
      <Name language="Romanian_Old">Romanian name for e.g. Crusader Kings</Name>
    </Names>
  </LocationEntity>
```

# Fields

 - Id
 - GeoNamesId _(Optional)_
 - WikidataId _(Optional)_
 - FallbackLocations
 - Names

## Id

It is a unique identifier for a location

**Conventions**:
 - Should be human-friendly
 - Should provide enough identifying information
 - Should be all lowercase
 - Underscores should be used instead of spaces

## GeoNamesId

It is an optional field that holds the location's ID in the [GeoNames database](http://geonames.org)

GeoNames is a huge database that contains (among other things) alternative names in many languages for many locations around the world.
The purpose of this field is to make it quick and easy to find that location in the database.

## WikidataId

It is an optional field that holds the location's ID on [Wikidata](http://wikidata.com)

Wikidata contains (among other things) alternative names in many languages for many locations around the world.

The purpose of this field is to make it quick and easy to find that location on the website.

## FallbackIds

It is an optional field that holds a list of IDs of other location entries whose names will be used for the current one for the languages that do not have one already explicitly defined.

Example: If the `ardeal` location does not have an english name, it can fallback to `transylvania` and use the english name from there instead. However, if both have a romanian name, then the one from `ardeal` (being the main title in this context) will be used.
