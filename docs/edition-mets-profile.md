# METS/MODS profile for an edition as a whole

An Edirom edition consists of many files: the edition file, works, sources, editions (scores), texts, recordings, preferences, language files. Edition-wide information – title, editors, licence, version – is currently spread over several of them (`CITATION.cff`, `repo.xml`, MEI headers) and can contradict itself. A `mets.xml` in the root of the edition collects this information in one place and lists all files of the edition and how they belong together.

> [!NOTE]
> Profile version 0.1, a draft. Edirom Online does not read `mets.xml` yet; editions without it keep working. Planned: the backend reads the title and the list of works from `mets.xml` if present and falls back to the edition file otherwise (https://github.com/Edirom/Edirom-Online/issues/685).

Examples:

- [`mets.xml` of the Edition Example](https://github.com/Edirom/EditionExample/blob/develop/mets.xml) – several works, METS files of sources (layer A), 3D files; English labels
- [`mets.xml` of the Bargheer edition](https://github.com/Edirom/Bargheer-Edition/blob/develop/mets.xml) – one work, navigator categories as sections, recordings, DOI, different roles; German labels

## What goes where

The edition is described in three layers:

| Layer | Content | Format |
|---|---|---|
| A – source | one source with its pages and measure zones, for library viewers | METS/MODS, one file per source, see [Export of a source to METS/MODS](mets-mods-export.md) |
| B – edition | title, editors, licence, version, all files and the structure of the edition | METS/MODS, `mets.xml` (this profile) |
| C – display | navigator, concordances, preferences, language files, search | Edirom XML, as before; `mets.xml` only lists these files |

Works and sources are only referenced in `mets.xml`. Their metadata (composer, shelfmark, …) stays in their MEI or TEI files and is not copied.

## The profile

### Root element

```xml
<mets:mets TYPE="edirom-edition" LABEL="Edirom Edition Example" …>
```

`TYPE="edirom-edition"` marks the file as an Edirom edition description. `LABEL` repeats the title.

### Metadata of the edition (`dmdSec`)

One `mets:dmdSec` with `ID="DMD_EDITION"` containing MODS:

| Information | MODS | Required |
|---|---|---|
| title | `mods:titleInfo/mods:title` | yes |
| editors and other contributors | one `mods:name type="personal"` per person: `mods:namePart type="family"` and `type="given"`, `mods:displayForm` („Family, Given“), `mods:nameIdentifier type="orcid"` (full ORCID URL) if available, `mods:role/mods:roleTerm authority="marcrelator" type="code"` with the role (see below) | yes, at least one `edt` |
| type | `mods:typeOfResource` `mixed material` | yes |
| publisher | `mods:originInfo/mods:publisher` | no |
| release date, version | `mods:originInfo/mods:dateIssued encoding="w3cdtf"`, `mods:originInfo/mods:edition` – the latest release | yes |
| language of the edition | `mods:language/mods:languageTerm authority="iso639-2b" type="code"`, e.g. `ger` | no |
| abstract | `mods:abstract`, with `lang` (ISO 639-2b) if it is not in English | no |
| licence | `mods:accessCondition type="use and reproduction"` with the licence name as text and the licence URL in `xlink:href` | yes |
| DOI | `mods:identifier type="doi"`, without `https://doi.org/`; preferably the DOI that represents all versions (e.g. the Zenodo concept DOI) | no |
| website, repository | `mods:location/mods:url`: the main address with `usage="primary"`, further ones with a `displayLabel`, e.g. `displayLabel="Repository"` | no |

Roles (codes from the [MARC relator list](https://www.loc.gov/marc/relators/relaterm.html)):

| Code | Role | Example |
|---|---|---|
| `edt` | editor | the editors named in the edition |
| `mrk` | markup editor | encoding of the sources in MEI |
| `ctb` | contributor | technical support, maintenance of the data |

The people are listed in the same order as in `CITATION.cff`.

```xml
<mods:name type="personal">
   <mods:namePart type="family">Herold</mods:namePart>
   <mods:namePart type="given">Kristin</mods:namePart>
   <mods:displayForm>Herold, Kristin</mods:displayForm>
   <mods:nameIdentifier type="orcid">https://orcid.org/0000-0003-2915-353X</mods:nameIdentifier>
   <mods:role><mods:roleTerm authority="marcrelator" type="code">edt</mods:roleTerm></mods:role>
</mods:name>
```

### Files (`fileSec`)

Every file of the edition is listed once, in one of these file groups:

| `fileGrp USE` | Files |
|---|---|
| `EDIROM-CONFIG` | edition file, `prefs.xml`, edition-specific language files |
| `WORK` | work files (MEI) |
| `SOURCE` | sources (MEI) |
| `EDITION` | editions, i.e. edited scores or texts (MEI, TEI) |
| `TEXT` | other texts: introductions, source descriptions, start window (TEI, HTML) |
| `RECORDING` | recordings: MEI files and audio files (e.g. mp3, ogg) |
| `3D` | 3D models (X3D) |

Each `mets:file` has an `ID`, a `MIMETYPE` and one `mets:FLocat LOCTYPE="URL"` whose `xlink:href` is the path **relative to the root of the edition**, e.g. `content/sources/edirom_source_….xml`.

Texts that are only reached through links in other texts are listed here as well, even if they do not appear in the structure.

Images are not listed: they are referenced from the MEI files and often lie on an external IIIF server.

### Structure (`structMap TYPE="LOGICAL"`)

```
div TYPE="edition"          (DMDID="DMD_EDITION", fptr to the EDIROM-CONFIG files)
└── div TYPE="work"         (one per work, fptr to the work file)
    ├── div TYPE="section"  (optional: a category of the navigator)
    │   └── div TYPE="source" | "edition" | "text" | "annotations" | "recording" | "3d"
    └── div TYPE="source" | "edition" | "text" | "annotations" | "recording" | "3d"
```

- The structure follows the navigator. If the navigator has categories (e.g. „Quellen“, „Kritischer Bericht“), they can become `div TYPE="section"`.
- `annotations` is a navigator entry that opens the work file as a list of annotations (e.g. „Variantenverzeichnis“).
- A division can contain further divisions, e.g. the recordings presented in a text.
- The `LABEL` of a work is its uniform title, the `LABEL` of the other divisions is the name used in the navigator. METS labels are monolingual: use English if the edition offers English, otherwise the language of the edition.
- `ORDER` follows the order in which the navigator shows its entries (the order in the edition file).
- Commented-out navigator entries are not included. Files that the navigator does not show are only listed in the `fileSec`.
- A source with a METS file of its own (layer A) gets a `mets:mptr LOCTYPE="URL"` to that file, before its `mets:fptr`. Use an **absolute URL** (e.g. the raw URL on GitHub): the DFG-Viewer does not resolve a relative path against `mets.xml`.
- A division can point to several files, e.g. a source and its TEI description.

```xml
<mets:div ID="LOG_WORK_1_5" ORDER="5" TYPE="source" LABEL="Autograph (Ms)">
   <mets:mptr LOCTYPE="URL" xlink:href="https://raw.githubusercontent.com/Edirom/EditionExample/develop/mets-mods/mets_edirom_source_47dde5ab.xml"/>
   <mets:fptr FILEID="FILE_edirom_source_47dde5ab_b8ff_4004_bfde_b65ea5a9a15e"/>
   <mets:fptr FILEID="FILE_quellenbeschreibung_autograph"/>
</mets:div>
```

## Checking the file

- Validate against METS (http://www.loc.gov/standards/mets/mets.xsd) and MODS (http://www.loc.gov/standards/mods/mods.xsd).
- Every `FILEID` points to a `mets:file`, and every path exists in the edition.
- Every file the navigator shows is referenced from the `structMap`.
- Title, editors, licence and version agree with `CITATION.cff` and `repo.xml`. (Generating these files from `mets.xml` is planned, so that the information is kept in one place only.)

## Viewing it in the DFG-Viewer

Open the raw URL of `mets.xml` in the DFG-Viewer as described in [Export of a source to METS/MODS](mets-mods-export.md#opening-the-result-in-the-dfg-viewer). Known limitations:

- The DFG-Viewer shows title, abstract, licence and date, and the complete structure as table of contents. Sources with an `mptr` are highlighted and open their own METS file.
- The editors are not shown: the viewer's metadata configuration has no entry for the role `edt` ([`Initialisation/data.xml`](https://github.com/slub/dfg-viewer/blob/master/Initialisation/data.xml)). The data is still correct for other consumers.
- The structure type `edition` is shown untranslated.
