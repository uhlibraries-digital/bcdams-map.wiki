## BCDAMS Element Set

| BCDAMS Label | Namespace | Element | Vocab / Note | 
|--------------|-----------|---------|-------|
| [Access Rights](https://uhlibraries-digital.github.io/bcdams-map#accessRights) | dcterms | accessRights | Primarily post-publication but keep production roles in mind. |
| [Alternate Title](https://uhlibraries-digital.github.io/bcdams-map#alternative) | dcterms | alternative |  |
| [ArchivesSpace URI](https://uhlibraries-digital.github.io/bcdams-map#aSpaceUri) | uhlib | aSpaceUri | propose changing this to ArchivesSpace Identifier (archivesSpaceIdentifier). Is this the production identifier or a link back to finding aid? |
| [Collection](https://uhlibraries-digital.github.io/bcdams-map#isPartOf) | dcterms | isPartOf | Do we include curated collections and repositories in this field? |
| [Contributor](https://uhlibraries-digital.github.io/bcdams-map#contributor) | dcterms | contributor | [Cedar:Agent](https://id.lib.uh.edu/ark:/84475/au58708x76f) How do we handle roles? MARC Relators |
| [Creator](https://uhlibraries-digital.github.io/bcdams-map#creator) | dcterms | creator | [Cedar:Agent](https://id.lib.uh.edu/ark:/84475/au58708x76f) |
| [Date](https://uhlibraries-digital.github.io/bcdams-map#date) | dc | date | [EDTF](https://www.loc.gov/standards/datetime/)  |
| [Description](https://uhlibraries-digital.github.io/bcdams-map#description) | dcterms | description |  |
| [Extent](https://uhlibraries-digital.github.io/bcdams-map#extent) | dcterms | extent |  |
| [Format](https://uhlibraries-digital.github.io/bcdams-map#format) | dc | format |  |
| [Genre](https://uhlibraries-digital.github.io/bcdams-map#hasType) | edm | hasType | [AAT](http://www.getty.edu/research/tools/vocabularies/aat/) |
| [Identifier](https://uhlibraries-digital.github.io/bcdams-map#identifier) | dcterms | identifier |  |
| [Language](https://uhlibraries-digital.github.io/bcdams-map#language) | dcterms | language |  |
| [Note](https://uhlibraries-digital.github.io/bcdams-map#note) | uhlib | note |  |
| [Place](https://uhlibraries-digital.github.io/bcdams-map#spatial) | dcterms | spatial | [Cedar:Place](https://id.lib.uh.edu/ark:/84475/au9146r1446) |
| [Publisher](https://uhlibraries-digital.github.io/bcdams-map#publisher) | dcterms | publisher |  |
| [Rights](https://uhlibraries-digital.github.io/bcdams-map#rights) | dc | rights | Public Domain, In Copyright, Rights Undetermined, Copyright Holder Unidentifiable |
| [Series Title](https://uhlibraries-digital.github.io/bcdams-map#series) | bf | hasSeries | update predicate for BF 2.0 |
| [Subject](https://uhlibraries-digital.github.io/bcdams-map#subject) | dcterms | subject | [Cedar:Agent](https://id.lib.uh.edu/ark:/84475/au58708x76f), [Cedar:Concept](https://id.lib.uh.edu/ark:/84475/au0477sn120) |
| [Title](https://uhlibraries-digital.github.io/bcdams-map#title) | dcterms | title |  |
| [Time Period](https://uhlibraries-digital.github.io/bcdams-map#temporal) | dcterms | temporal | Cedar:TimePeriod |
| [Type](https://uhlibraries-digital.github.io/bcdams-map#type) | dc | type | [DCMI](http://dublincore.org/documents/2000/07/11/dcmi-type-vocabulary/): Still Image, Moving Image, Document, Sound |
| [Donor](https://uhlibraries-digital.github.io/bcdams-map#provenance) | dcterms | provenance | [Cedar:Agent](https://id.lib.uh.edu/ark:/84475/au58708x76f) |

## Proposed fields

| BCDAMS Label | Namespace | Element | Vocab | 
|--------------|-----------|---------|-------|
| Place of Creation | bf | [providerPlace](http://bibframe.org/vocab/providerPlace.html) |  |
| Preservation Identifier | uhlib | preservationIdentifier |  |