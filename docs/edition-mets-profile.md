# METS/MODS profile for an edition as a whole

An Edirom edition consists of many files: the edition file, works, sources, editions (scores), texts, recordings, preferences, language files. Edition-wide information – title, editors, licence, version – is currently spread over several of them (`CITATION.cff`, `repo.xml`, MEI headers) and can contradict itself. A `mets.xml` in the root of the edition collects this information in one place and lists all files of the edition and how they belong together.

> [!NOTE]
> Profile version 0.1, a draft. Edirom Online does not read `mets.xml` yet; editions without it keep working. Planned: the backend reads the title and the list of works from `mets.xml` if present and falls back to the edition file otherwise (https://github.com/Edirom/Edirom-Online/issues/685).

Reference: [`mets.xml` of the Edition Example](https://github.com/Edirom/EditionExample/blob/develop/mets.xml).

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
| editors | one `mods:name type="personal"` per person: `mods:namePart type="family"` and `type="given"`, `mods:displayForm` („Family, Given“), `mods:nameIdentifier type="orcid"` (full ORCID URL), `mods:role/mods:roleTerm authority="marcrelator" type="code"` with `edt` | yes |
| type | `mods:typeOfResource` `mixed material` | yes |
| release date, version | `mods:originInfo/mods:dateIssued encoding="w3cdtf"`, `mods:originInfo/mods:edition` | yes |
| abstract | `mods:abstract` | no |
| licence | `mods:accessCondition type="use and reproduction"` with the licence name as text and the licence URL in `xlink:href` | yes |
| repository or website | `mods:location/mods:url usage="primary"` | no |

The editors are listed in the same order as in `CITATION.cff`.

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
| `RECORDING` | recordings (MEI) |
| `3D` | 3D models (X3D) |

Each `mets:file` has an `ID`, a `MIMETYPE` and one `mets:FLocat LOCTYPE="URL"` whose `xlink:href` is the path **relative to the root of the edition**, e.g. `content/sources/edirom_source_….xml`.

Images are not listed: they are referenced from the MEI files and often lie on an external IIIF server.

### Structure (`structMap TYPE="LOGICAL"`)

```
div TYPE="edition"   (DMDID="DMD_EDITION", fptr to the EDIROM-CONFIG files)
└── div TYPE="work"  (one per work, fptr to the work file)
    └── div TYPE="source" | "edition" | "text" | "recording" | "3d"
```

- The `LABEL` of a work is its uniform title, the `LABEL` of the other divisions is the label used in the navigator. METS labels are monolingual; use English.
- `ORDER` follows the order in the navigator.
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
- Every `FILEID` points to a `mets:file`, every file is referenced from the `structMap`, and every path exists in the edition.
- Title, editors, licence and version agree with `CITATION.cff` and `repo.xml`. (Generating these files from `mets.xml` is planned, so that the information is kept in one place only.)

## Viewing it in the DFG-Viewer

Open the raw URL of `mets.xml` in the DFG-Viewer as described in [Export of a source to METS/MODS](mets-mods-export.md#opening-the-result-in-the-dfg-viewer). Known limitations:

- The DFG-Viewer shows title, abstract, licence and date, and the complete structure as table of contents. Sources with an `mptr` are highlighted and open their own METS file.
- The editors are not shown: the viewer's metadata configuration has no entry for the role `edt` ([`Initialisation/data.xml`](https://github.com/slub/dfg-viewer/blob/master/Initialisation/data.xml)). The data is still correct for other consumers.
- The structure type `edition` is shown untranslated.
