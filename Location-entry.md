# Description

This entry represents a toponym (settlement, region, etc), a title (knightly order, religious orders, etc) or an administrative unit (kingdom, country, etc).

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
