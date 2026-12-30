# Export of a source to METS/MODS

Library viewers such as the [DFG-Viewer](https://dfg-viewer.de/) read METS/MODS, not MEI. An Edirom source file – an MEI file with facsimile images and measure zones – can be converted to a METS/MODS file for these viewers.

The METS/MODS file is an **additional export**. Edirom Online does not read it, and the MEI source remains the file you edit. After changing the source, create the METS/MODS file again.

## The stylesheet

The conversion is done by [`scripts/edirom.mei2metsmods.xsl`](https://github.com/Edirom/data-configuration/blob/dev/scripts/edirom.mei2metsmods.xsl) in the [data-configuration](https://github.com/Edirom/data-configuration) repository (XSLT 3.0, e.g. with Saxon-HE). The same stylesheet is meant to be used by the [MEI Garage](https://github.com/Edirom/MEIGarage); that integration is not finished yet (https://github.com/Edirom/mei-xsl-converter/pull/8).

```bash
java -jar saxon-he.jar \
  -s:content/sources/edirom_source_X.xml \
  -xsl:edirom.mei2metsmods.xsl \
  -o:mets-mods/mets_edirom_source_X.xml \
  work-file=../works/edirom_work_Y.xml \
  score-file-url=https://example.org/…/edirom_source_X.xml \
  "owner-name=Name of the library" owner-site-url=https://example.org/ \
  "rights-statement=Public Domain Mark 1.0" rights-url=http://creativecommons.org/publicdomain/mark/1.0/
```

All parameters are optional. Without them, the file contains only what the source itself provides.

| Parameter | Content | Default |
|---|---|---|
| `work-file` | the work MEI file the source embodies; adds uniform title, composer (with GND) and performing resources. A relative path is resolved against the source file. If the file cannot be read, a warning is issued and these data are left out. | – |
| `score-file-url` | public URL of the MEI source, used in the `SCORE` file group | empty |
| `owner-name`, `owner-site-url`, `owner-contact`, `owner-logo` | the library holding the source (DFG-Viewer `rightsMD`) | – |
| `rights-statement`, `rights-url` | licence of the images, e.g. `Public Domain Mark 1.0` | – |
| `image-suffix-default`, `image-suffix-max`, `image-suffix-thumb` | appended to `graphic/@target` to get the image URLs | IIIF: `/full/full/0/default.jpg`, `/full/max/0/default.jpg`, `/full/200,/0/default.jpg` |
| `extent-unit` | unit of the extent | `Bl.` |

The [Edition Example](https://github.com/Edirom/EditionExample) runs this call for its sources with `ant mets` (see `build.xml` and [`FEATURES.md`](https://github.com/Edirom/EditionExample/blob/develop/FEATURES.md)).

## What is converted

| MEI source | METS/MODS |
|---|---|
| `fileDesc/titleStmt/title` | `mods:titleInfo/mods:title` |
| `manifestationList/manifestation/identifier[@type='siglum']` | `mods:identifier type="siglum"`; a siglum starting with `Ms` gives the structure type `manuscript`, with `Pr` or `Dr` `print` |
| `manifestation/identifier` with a RISM library siglum as `@type`, e.g. `<identifier type="D-KA">Mus. Hs. 1295b</identifier>` | `mods:physicalLocation` and `mods:shelfLocator` |
| `facsimile/surface/graphic/@target` (IIIF image base URL) | one file per image in the file groups `DEFAULT`, `MAX`, `THUMBS`; one page in `structMap TYPE="PHYSICAL"` |
| `zone` referenced by `measure/@facs` | one measure in `structMap TYPE="MUSICAL"` with the zone as `mets:area COORDS` and the `@xml:id` of the measure in the MEI file; a measure with several zones (`facs="#zone1 #zone2"`, e.g. split across systems or pages) gets one `mets:area` per zone, each with the image of its page |
| work file: `work/title[@type='uniform']`, `work/composer/persName`, `work/perfMedium//perfRes` | `mods:titleInfo type="uniform"`, `mods:name` (role `cmp`, GND from `@auth.uri` + `@codedval`), `mods:tableOfContents type="perfRes"` |

## Opening the result in the DFG-Viewer

The DFG-Viewer loads METS files from a public URL. Put the file online (e.g. on GitHub: open the file, click **Raw** and copy the URL), URL-encode it and append it to

```
https://dfg-viewer.de/show?tx_dlf[id]=
```

Example: EditionExample, [autograph](https://dfg-viewer.de/show?tx_dlf%5Bid%5D=https%3A%2F%2Fraw.githubusercontent.com%2FEdirom%2FEditionExample%2Fdevelop%2Fmets-mods%2Fmets_edirom_source_47dde5ab.xml)

## Known limitations

- The DFG-Viewer shows the metadata and pages; its ♪ buttons seem to step through the measures, but the measure zones are not highlighted.
- Only one source per METS file. The edition as a whole (title, editors, licence, all its files) is not exported; see https://github.com/Edirom/Edirom-Online/issues/685.
