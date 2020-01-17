INSERT NODE
-----------
```xquery
(: Add a MODS "accessCondition" node containing text :)
xquery version "3.0" encoding "UTF-8";
declare namespace mods="http://www.loc.gov/mods/v3";
copy $input := .
modify insert node <accessCondition>Rights Info</accessCondition> into $input/mods:mods
return $input
```

INSERT ATTRIBUTE
----------------
```xquery
(: Add a 'foo' attribute (value 'bar' into MODS typeOfResource elements :)
xquery version "3.0" encoding "UTF-8";
declare namespace mods="http://www.loc.gov/mods/v3";
copy $input := .
modify insert node attribute foo {'bar'} into $input/mods:mods/mods:typeOfResource
return $input
```

REPLACE NODE TEXT
-----------------
```xquery
(: Replace the contents of all MODS typeOfResource nodes with "New Type" :)
xquery version "3.0" encoding "UTF-8";
declare namespace mods="http://www.loc.gov/mods/v3";
copy $input := .
modify (
  for $text in $input/mods:mods/mods:typeOfResource
  return replace value of node $text with "New Type"
)
return $input
```

REPLACE ATTRIBUTE TEXT
----------------------
```xquery
(: Replace the value of all @authority elements with "New Authority" :)
xquery version "3.0" encoding "UTF-8";
declare namespace mods="http://www.loc.gov/mods/v3";
copy $input := .
modify (
  for $att in $input//@authority
  return replace value of node $att with "New Authority"
)
return $input
```

DELETE NODE
-----------
```xquery
(: Delete the first MODS typeOfResource node :)
xquery version "3.0" encoding "UTF-8";
declare namespace mods="http://www.loc.gov/mods/v3";
copy $input := .
modify delete node $input/mods:mods/mods:typeOfResource
return $input
```

DELETE ATTRIBUTE
----------------
```xquery
(: Delete all @authority attributes :)
xquery version "3.0" encoding "UTF-8";
declare namespace mods="http://www.loc.gov/mods/v3";
copy $input := .
modify (
  for $att in $input//@authority
  return delete node $att
)
return $input
```

TEXT VALUE CONDITIONAL
----------------------
```xquery
(: Delete all @authority nodes that have the value 'marcrelator' :)
xquery version "3.0" encoding "UTF-8";
declare namespace mods="http://www.loc.gov/mods/v3";
copy $input := .
modify (
  for $att in $input//@authority
  where $att="marcrelator"
  return delete node $att
)
return $input
```

XQUERY FUNCTIONS - CONCAT
-------------------------
```xquery
(: Concatenate the string literal '-SUFFIX' onto the end of all @authority attributes :)
xquery version "3.0" encoding "UTF-8";
declare namespace mods="http://www.loc.gov/mods/v3";
copy $input := .
modify (
  for $att in $input//@authority
  return replace value of node $att with concat($att, '-SUFFIX')
)
return $input
```

XQUERY FUNCTIONS - CONTAINS
---------------------------
```xquery
(: Concatenate the string literal '-SUFFIX' onto the end of all @authority attributes
   that contain the string literal 'marc' :)
xquery version "3.0" encoding "UTF-8";
declare namespace mods="http://www.loc.gov/mods/v3";
copy $input := .
modify (
  for $att in $input//@authority
  where contains($att, 'marc')
  return replace value of node $att with concat($att, '-SUFFIX')
)
return $input
```