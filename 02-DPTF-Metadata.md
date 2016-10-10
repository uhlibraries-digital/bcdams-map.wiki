Fields identified as important for preservation by the Digital Preservation Task Force (DPTF)

## Fields

| Label          | Namespace  | Element       | URI                                                             |
|----------------|------------|---------------|-----------------------------------------------------------------|
| Title          | dcterms    | title         | https://uhlibraries-digital.github.io/bcdams-map/#title         |
| Creator        | dcterms    | creator       | https://uhlibraries-digital.github.io/bcdams-map/#creator       |
| Date           | dc         | date          | https://uhlibraries-digital.github.io/bcdams-map/#date          |
| Description    | dcterms    | description   | https://uhlibraries-digital.github.io/bcdams-map/#description   |
| Publisher      | dcterms    | publisher     | https://uhlibraries-digital.github.io/bcdams-map/#publisher     |
| Collection     | dcterms    | isPartOf      | https://uhlibraries-digital.github.io/bcdams-map/#isPartOf      |
| Rights         | dc         | rights        | https://uhlibraries-digital.github.io/bcdams-map/#rights        |
| Access Rights  | dcterms    | accessRights  | https://uhlibraries-digital.github.io/bcdams-map/#accessRights  |

## UHDL Crosswalk

__"EAD (archdesc)" denotes collection level data__

| UHDL Label                                                                           | BCDAMS        | EAD (archdesc)  | ASpace  |
|--------------------------------------------------------------------------------------|---------------|-------------|---|
| [Digital Collection](http://digital.lib.uh.edu/about/metadata#DigitalCollection)     | _deprecated_  | _n/a_  |   |
| [Original Collection](http://digital.lib.uh.edu/about/metadata#OriginalCollection)   | Collection    | did > unittitle  |   |
| [Repository](http://digital.lib.uh.edu/about/metadata#Repository)                    | Collection    | did > repository  |
| [Creator](http://digital.lib.uh.edu/about/metadata#Creator)                          | Creator       | did > origination  |   |
| [Date](http://digital.lib.uh.edu/about/metadata#Date)                                | Date          | did > unitdate  |   |
| [Date (ISO 8601)](http://digital.lib.uh.edu/about/metadata#DateISO)                  | Date          | did > unitdate  |   |
| [Description](http://digital.lib.uh.edu/about/metadata#Description)                  | Description   | scopecontent  |   |
| _[Caption](http://digital.lib.uh.edu/about/metadata#Caption)_                          | _Description?_ _Note?_   | _n/a_  |   |
| _[Inscription](http://digital.lib.uh.edu/about/metadata#Inscription)_                  | _Description?_ _Note?_   | _n/a_  |   |
| [Publisher](http://digital.lib.uh.edu/about/metadata#Publisher)                      | Publisher     | _n/a_  |   |
| [Use and Reproduction](http://digital.lib.uh.edu/about/metadata#UseAndReproduction)  | Rights        | userestrict  |   |
| [Title](http://digital.lib.uh.edu/about/metadata#Title)                              | Title         | _n/a_  |   |

## UHDL Exceptions

| UHDL Label         | Collection                                                                        | BCDAMS Field  |
|--------------------|-----------------------------------------------------------------------------------|---------------|
| Artist (LCNAF)     | [Ship of Fools Woodcuts](http://digital.lib.uh.edu/collection/p15195coll15)       | Creator       |
| About the Date     | [Historic Texas Postcards](http://digital.lib.uh.edu/collection/p15195coll16)     | Description   |
| Creator (Printer)  | [Historic Texas Postcards](http://digital.lib.uh.edu/collection/p15195coll16)     | Creator       |
|   | []()  |   |
|   | []()  |   |
