# Description

The language entry represents a variant of a language for a given period of time, such as English (late 15th century - present) or Old English (5th century - late 11th century).

# Example
```xml
  <LanguageEntity>
    <!-- The unique identifier of the language variant -->
    <Id>Exemplic</Id> 

    <!-- The ISO codes from the official ISO definitions -->
    <Code iso-639-2="exe" iso-639-3="exe" iso-639-6="exem" />

    <!-- List of game IDs of cultures/countries that will use the location names defined for this language.
         Please keep it sorted alphabetically first by game and then by ID. -->
    <GameIds> 
      <GameId game="CK2">exemplic</GameId>
      <GameId game="CK3">exemplic</GameId>
      <GameId game="HOI4">EXE</GameId>
    </GameIds>

    <!-- The list of fallback languages to take names from
         The order in which the IDs are put here is the order of priority (highest first) -->
    <FallbackLanguages>
      <LanguageId>Exemplic_Before1995</LanguageId>
      <LanguageId>Exemplic_Before16Century</LanguageId>
      <LanguageId>Exemplic_Old</LanguageId>
    </FallbackLanguages>
  </LanguageEntity>
```

# Fields

 - Id
 - Code _(Optional)_
 - GameIds
 - FallbackLanguages _(Optional)_
