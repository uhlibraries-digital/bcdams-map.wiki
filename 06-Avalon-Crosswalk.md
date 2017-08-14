## Avalon Crosswalk

**Bold** = Required

### Descriptive Metadata

| Avalon Label | BCDAMS Field | MODS mapping |
|------------|--------------|---------------|
| Other Identifier, Other Identifier Type = other | [Identifier](https://uhlibraries-digital.github.io/bcdams-map#identifier)  | relatedItem@type="original"/identifier@type="other" |
| Other Identifier, Other Identifier Type = preservation location | [Preservation Location](https://uhlibraries-digital.github.io/bcdams-map#source) | relatedItem@type="original"/identifier@type="preservation location" |
| Other Identifier, Other Identifier Type = aspace uri | [ArchivesSpace URI](https://uhlibraries-digital.github.io/bcdams-map/#aSpaceUri) | relatedItem@type="original"/identifier@type="aspace uri" |
| **Title** | **[Title](https://uhlibraries-digital.github.io/bcdams-map#title)** | titleInfo/title |
| Creator | [Creator](https://uhlibraries-digital.github.io/bcdams-map#creator) | name@usage="primary"/namePart (role/roleTerm set to "Creator") |
| Contributor | [Contributor](https://uhlibraries-digital.github.io/bcdams-map#contributor) | name/namePart (role/roleTerm set to "Contributor") |
| Genre | [Genre](https://uhlibraries-digital.github.io/bcdams-map#hasType) | genre |
| Publisher | [Publisher](https://uhlibraries-digital.github.io/bcdams-map#publisher) | originInfo/publisher |
| Date Created | _N/A_ | originInfo/dateCreated@encoding=”edtf”  |
| **Date Issued**| [Date](https://uhlibraries-digital.github.io/bcdams-map#date) | originInfo/dateIssued@encoding=”edtf” |
| Abstract | [Description](https://uhlibraries-digital.github.io/bcdams-map#description) | abstract |
| Language | [Language](https://uhlibraries-digital.github.io/bcdams-map#language) | language/languageTerm |
| Physical Description | [Extent](https://uhlibraries-digital.github.io/bcdams-map/#extent) | relatedItem@type="original"/physicalDescription/extent; original carrier |
| Related Item Label |  | relatedItem@displayLabel |
| Related Item URL |  | relatedItem@displayLabel/location/url |
| Topical Subject | [Subject](https://uhlibraries-digital.github.io/bcdams-map#subject) | subject/topic |
| Geographic Subject | [Place](https://uhlibraries-digital.github.io/bcdams-map#spatial) | subject/geographic |
| Temporal Subject | [Time Period](https://uhlibraries-digital.github.io/bcdams-map#temporal) | subject/temporal |
| Terms of Use | **[Rights](https://uhlibraries-digital.github.io/bcdams-map#rights)** | accessCondition@type="use and reproduction" |
| Table of Contents | _N/A_ | tableOfContents |
| Note, Note Type = general | [Note](https://uhlibraries-digital.github.io/bcdams-map#note) | note@type="general" |
| Note, Note Type = donor | [Donor](https://uhlibraries-digital.github.io/bcdams-map#donor) | note@type="donor" |

## Administrative Fields

| Avalon Label | Guidelines |
|--------------|------------|
| Publish | Default unpublished|
| Hidden | |
| File | |
| Label | |
| Offset | default = 2 seconds; preferably selected by curator |
| Skip Transcoding | Never |
| Absolute Location | | 