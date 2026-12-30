# Workflow how to prepare data for an edirom edition

- [Workflow how to prepare data for an edirom edition](#workflow-how-to-prepare-data-for-an-edirom-edition)
  - [Prepare repositories](#prepare-repositories)
  - [Prepare the working environment](#prepare-the-working-environment)
  - [Data structure of the edition](#data-structure-of-the-edition)
  - [Images](#images)
  - [Create measure-zones](#create-measure-zones)
  - [MEI](#mei)
  - [TEI](#tei)
  - [Edirom Online data features](#edirom-online-data-features)
  - [Annotations](#annotations)
  - [Preferences](#preferences)
  - [Concordances](#concordances)
  - [Export to METS/MODS](#export-to-metsmods)
  - [Examples of Edirom editions](#examples-of-edirom-editions)

The description of how to [setup](docs/setup.md) Edirom Online on a local machine assumes that you already have a data package.
In the early days of Edirom there was an Edirom Editor that supported the data creation for writing annotations, creating zones for measures and creating concordances. It also created the data package, but this has since been deprecated.
This document therefore describes the workflow for generating data for an Edirom edition.
If you beyond that also want to customize Edirom Online and the content, e.g. the table of contents of your edition shown in the online publication, have a look at the [customize.md](docs/customize.md).

## Prepare repositories

Start by creating of two repositories on your own account or create an organization for your edition that will contain all the content.
* Software: Create a fork of the [Edirom Online](https://github.com/Edirom/Edirom-Online) repository for your own edition, to allow for later edition-specific modifications to the software.
* Data: Create a repository for your Edirom data. The [Edition Example](https://github.com/Edirom/EditionExample) might be helpful as a starting point, but you can also fill up your own data repository.

## Prepare the working environment

There are three different ways to work with your edition data, which affects the editor you choose.
1. eXide, the build-in XQuery IDE from eXist-db:
    - If you work with this editor, your changes will only be visible temporarily as long as your local Edirom Online is running.
    - It is more likely that you will use this option for testing small changes only, but you should also save your changes permanently.
2. oXygen XML editor:
    - Save changes locally.
    - If you chose the Edition Example as a blueprint and started making changes to the data, you need to build your data package.
      - Open the terminal, navigate to your data package and enter ``` ant ``` (you will need to have Ant installed on your machine).
      - Alternatively, after opening the file build.xml in oXygen, press the “play-Button".
    - The directory `/dist` will be generated containing a .xar that contains the build of your data package.
    - Put your newly built .xar file into the eXist package manager.
    - Reload Edirom Online and see the changes.
3. VS Code with exist-db plugin:
    - Install Visual Studio Code and within this editor the extension "existdb-vscode".
    - Assuming you are useing the [Edition Example](https://github.com/Edirom/EditionExample/blob/develop/.existdb.json.sample) as a blueprint, make the following modifications to the file .existdb.json.sample. If not, add this file to your data package.
      - Rename the file to `.existdb.json`.
      - Add your password in [line 6](https://github.com/Edirom/EditionExample/blob/290be01d3ff9f4605be3fa8ba6d4573e52e3d554/.existdb.json.sample#L6).
      - Check and modify the root path where the sync can be found in [line 11](https://github.com/Edirom/EditionExample/blob/290be01d3ff9f4605be3fa8ba6d4573e52e3d554/.existdb.json.sample#L11).
      - Restart VS Code.
        - Open the folder of your edition.
        - Confirm the pop-up question to install to existdb.
        - See the barrel symbol next to "EditionExample” at the bottom right of the editor. Click on the circulating arrow symbol to change from “off” to “on”. You will see "synchronization" at the top. Click on this to start the connection.
      - Write and save to your files to see all changes directly in Edirom Online.

## Data structure of the edition

As you can see from the Edition Example, the structure consists of different files that require specific content. You can modify these files or add your own content. You are not obliged to follow the Edition Example's structure. Another edition that could provide inspiration for modifying and adapting the data structure is the clarinet quintet. Please ensure you update all links and rename them accordingly.
- Edition file:
  - Change the information in the "Navigator" list shown on the right of an Edirom Online edition. For example, change the names of the items in the [`navigatorDefinition`](https://github.com/Edirom/EditionExample/blob/290be01d3ff9f4605be3fa8ba6d4573e52e3d554/content/ediromEditions/edirom_edition_example.xml#L13).
  - `concordances` can be added in this file.
- Source files can contain measure zones; see [Create measure-zones](#create-measure-zones) for a description.
- The work file can contain annotations of your edition. See [Annotations](#annotations) for a description.
- The `prefs.xml` file provides edition-specific preferences for Edirom Online. See [Preferences](#preferences) for a description.
- If your repository contains a `CITATION.cff` file ([Citation File Format](https://citation-file-format.github.io/)) in its root, Edirom Online displays its citation metadata in the About window. This optional file describes how to cite your edition and its creators. The [MEI Metadata Toolkit](https://github.com/Edirom/mei-metadata-toolkit) provides tools to help create one from the MEI files in the edition.

## Images

Check whether you need to host the images yourself or if the library or institution can provide you with IIIF.
If you have to host the images yourself, make sure the image names are correct to avoid potential problems later on (e.g. special characters, vowel mutation, spaces).
Try to decide which sources should be included in your edition at an early stage so that you can complete this step in one go.

How to add images to your edition data:
1. Use IIIF manifests that are publicly available online.
   - You need the URL of an IIIF-manifest.
   - Import the IIIF manifest to the [cartographer app](https://cartographer-app.zenmem.de/) and download it as an MEI file.
   - Add this MEI file to the sources directory.
   - Add a new entry to the navigatorDefinition in the edition file and take care to make the necessary modifications (e.g. paths).
2. Locally stored images
   * Put the images of each source into one folder, in page order, e.g. `page_001.jpg`, `page_002.jpg`, … Use JPG, PNG or TIFF. Avoid spaces in file names so the pages sort predictably.
   * Start Edirom Online together with digilib (IIIF image server) and Cartographer from your Edirom-Online folder:
```bash
     export IMAGES_DIR=/full/path/to/your/image/folder
     docker compose --profile digilib --profile cartographer up
```
     (Tip for macOS: type `export IMAGES_DIR=` and drag the folder from Finder into the terminal to get the exact path.)
   * digilib serves your images and automatically creates an IIIF manifest for folders, so you can serve several sources at once:
     * The root folder `IMAGES_DIR` is available as: http://localhost:8182/Manifester/IIIF/
     * Each sub-folder of `IMAGES_DIR` becomes its own manifest, and sub-sub-folders are segmented by a `!`, e.g. a sub-folder `images2` is available as http://localhost:8182/Manifester/IIIF/images2 and its nested folder images2a as http://localhost:8182/Manifester/IIIF/images2!images2a
     * New images and folders are picked up on the next reload; no restart is needed.
   * Import the manifest of a source into the local Cartographer (http://localhost:8081) and download it as an MEI file. Repeat for each source.
   * Add this MEI file to the sources directory.
   * Add a new entry to the navigatorDefinition in the edition file and take care to make the necessary modifications (e.g. paths).
   * Note: the images are served from your own computer (`localhost`), so they are only visible while digilib is running. For a published edition, the images have to be hosted on a public IIIF server (see point 1).

## Create measure-zones

You can use the [cartographer-app](https://github.com/Edirom/cartographer-app) to create MEI representations of your sources. The app utilises information from IIIF manifests to generate references for each image within a source. You can define zones on each image to reference individual measures. All data is stored in an MEI file, which can be downloaded afterwards.
To modify, add, or remove zones at a later stage, you can upload the MEI file and edit it accordingly.
Please be aware of joint measures in your sources (e.g. due to system or accolade changes within a measure). In such cases, ensure that a single measure is linked to two or more zones, rather than creating separate measures. Each fragment needs its own zone carrying `type="measure"`, and the zones should be listed in the facs-attribute in reading order, because Edirom Online lays the fragments out in the order it finds them there.

## MEI

Of course, you could write the MEI from scratch in your editor, but it is more likely that you will use the music notation software of your choice to enter your music.
You need to save this as MEI if possible. If not, MusicXML should at least be a possible format. If you have a MusicXML file, you can use [mei-friend](https://mei-friend.mdw.ac.at/) to import and convert it to MEI.
You can also use MEI-friend to proofread and make adjustments to your MEI file.
If you have old MEI files that need updating to a newer MEI version, you can use [MEI garage](https://meigarage.edirom.de/) to convert between different MEI versions. The MEI Garage uses scripts from [music-encoding/encoding-tools](https://github.com/music-encoding/encoding-tools),  so choose whether to use the scripts directly from Music-Encoding or the MEI Garage option with a graphical user interface.

**Attribute n vs label**

For [surface](https://music-encoding.org/guidelines/v5/elements/surface.html#attributes_full_tab) and [measure](https://music-encoding.org/guidelines/v5/elements/measure.html#attributes_full_tab) elements the n-attribute and label-attribute can be used according to the MEI guidelines.
Since the n-attribute captures the total number of elements, the measure or surface elements also provide a label-attribute, e.g. label="1verso" for surface (=page) or label="2b" for measure. A measure that is merely interrupted by a line or system break is not such a case, even if the source repeats its number at the start of the new system: it remains a single measure linked to two or more zones (see [Create measure-zones](#create-measure-zones)), e.g. `<measure n="204" xml:id="bar-172575" facs="#zone_bar-172574 #zone_bar-172575"/>`.

For both elements the Edirom Online prioritizes the value of the label-attribute to be displayed in the edition and uses the n-attribute only, if no label-attribute is provided.

Whichever of the two applies is what Edirom Online calls the measure's *designation*. It is the number shown in the measure spinner, and it is what a reference to that measure is built from, so it should be the number a reader would recognise.

Two characters must not appear in a label-attribute you want to reference: an underscore, and whitespace or a semicolon. The first breaks the reference apart, the second breaks the lists that references travel in. An alphanumeric label such as `2b` is fine; `2 b` and `2_b` are not.

**One measure standing for several**

A measure can account for more than one measure number. Edirom Online recognises two encodings for that, and in both cases every number becomes selectable in its own right while still showing the one measure — and therefore the one zone — that represents it.

*A range in the label.* State the span in the label-attribute using an en dash (U+2013), e.g. `label="38–46"`. The en dash is significant here: a label containing one is read as a range, so do not use it for anything else. Both bounds have to be numbers.

*A multiRest.* Where a part rests for several measures, encode the rest once and let `multiRest/@num` state how many measures it stands for. The designation of the measure carrying the rest has to be a number, because Edirom Online counts `@num` forward from it. A designation such as `2b` cannot be expanded, and that part will then be missing from every measure of the rest but the first.

If you encode both an abbreviated and an expanded form of the same passage — the multiRest under `abbr`, the individual measures under `expan` — Edirom Online reads the expansion and ignores the abbreviated measure, so the numbers are not counted twice. An `abbr` with no `expan` beside it is expanded from `@num` as described above.

## TEI

You can write the text sections of your editions, such as introductions in HTML or TEI. If you need to convert them into other text formats, you can use [TEI garage](https://teigarage.tei-c.org/).

## Edirom Online data features

Edirom Online is sensitive to some special features in your edition data that are not covered by the standard definitions of MEI or TEI. This is a short explanation of these features.

**Source Descriptions**

```xml
<annot type="descLink" plist="xmldb:exist:///db/apps/weber-klarinettenquintett-eol-emeritus/texts/sourceDesc-1.xml"/>
```

If Edirom Online deems an MEI file to be a source, it looks for an `mei:annot`element with the `@type` attribute set to `descLink`. The `@plist` attribute of this element is interpreted as xmldb-link to a source description. The source description has to be encoded in TEI. Two new views will be added to the source window:

1. Source Description
2. XML Source Description

There is no absolute rule, where the descLink-annot has to be in the MEI structure of a source. In the case of multiple `mei:annot[@type="descLink]" Edirom Online will pick the first one in document order.

As this feature was introduced prior to the introduction of [FRBR](https://music-encoding.org/guidelines/v5/content/metadata.html#FRBR) (Functional Requirements of Bibliographic Records, more information on FRBR can be found in the [FRBR Bibliography](https://www.ifla.org/g/bcm-rg/frbr-bibliography/)) features in MEI it has been common practice to put it into a `mei:notesStmt` which could already appear in the `mei:fileDesc`. Putting the `mei:noteStmt` into `mei:manifestation` or `mei:item` (depnding on the nature of the source being described) adds FRBR-semantic sugar.

## Annotations

You can add annotations to your edition, providing them with a category and priority. In general, Edirom Online looks for annotations encoded with the `annot` element, but the location at which an edition project captures these `annot` elements is not strictly set.

**Annotations in work-file**

Many editions capture their `annot` elements inside the `notesStmt` in their work file. For an example see the work file of the [EditionExample](https://github.com/Edirom/EditionExample/blob/develop/content/works/edirom_work_291f7ad8-9bb8-45eb-9186-801dec2f80d9.xml).
As mentioned above, you can modify the categories and priorities for annotations; this is also done in the work file of the EditionExample. Ensure to modify them accordingly in the `termList` of your work file. See `termList classcode="#ediromCategory"` for [category](https://github.com/Edirom/EditionExample/blob/1b2361e9b92a0c1b19def754a8dcd8d7acdbfeb1/content/works/edirom_work_291f7ad8-9bb8-45eb-9186-801dec2f80d9.xml#L112C21-L112C59) and `termList classcode="#ediromPriority"` for [priority](https://github.com/Edirom/EditionExample/blob/1b2361e9b92a0c1b19def754a8dcd8d7acdbfeb1/content/works/edirom_work_291f7ad8-9bb8-45eb-9186-801dec2f80d9.xml#L174C21-L174C59) of the EditionExample.

**Annotations in MEI source-file**

Another approach to capturing annotations is to encode the `annot` elements in an MEI source file. In [Webers clarinet quintet](https://git.uni-paderborn.de/wega/klarinettenquintett-edirom) the annotations are encoded directly inside the [source-file](https://git.uni-paderborn.de/wega/klarinettenquintett-edirom/-/blob/main/edition/sources/source-4-MEI.xml) of the edition, in the `measure` in which the annotation begins. The edition of the clarinet quintet also defines the priorities and categories of their annotations in the same source file, in the header within the `taxonomy`element.

## Preferences

### Available Properties

| Property | Purpose |
|----------|---------|
| `application_language` | The default UI language (e.g. `de` for German, `en` for English) |
| `annotation_layout` | Specifies the layout mode for displaying annotations in the interface |
| `image_prefix` | URL prefix for image server requests to the Digilib image service |
| `image_server` | The image server backend to use (e.g. `digilib`) |
| `edition_path` | Database path where edition resources are stored (e.g. `/db/apps/contents`) |
| `start_documents_uri` | Document URI to load automatically on application startup (leave empty for default) |
| `gotomenu_display` | Display mode for the navigation menu; options include `partwise` for part-based navigation |
| `display_metadata_view` | Controls the Metadata tab for documents with an MEI or TEI header (`true` to show, `false` to hide; defaults to `true`) |

### Optional Web Components

Additional integrations (e.g. authentication via Keycloak) can be enabled by uncommenting and configuring the `<web-components>` section.
```xml
<web-components>
    <web-component key="edirom_keycloak_handler">
        <option key="url" value="https://keycloak.edirom.de" />
        <option key="realm" value="realmName" />
        <option key="client_id" value="resource-name" />
        <option key="script"
            value="resources/web-components/edirom-keycloak-handler/keycloak-handler.js" />
    </web-component>
</web-components>
```

## Concordances

The Edirom Online allows you to navigate through different sources and the edition in parallel with the concordance navigator. To achive this, a concordance of the corresponding measures from different sources must be added as a `concordance` element to the edition file. See the [example](https://git.uni-paderborn.de/wega/klarinettenquintett-edirom/-/blob/main/edition/edition.xml?ref_type=heads#L148) in the clarinet quintet edition data.

### Language-dependent concordances

To make a concordance language-dependent, add an `xml:lang` attribute to the `concordance`, `group` or `connection` elements. Elements without `xml:lang` are shown in every language; elements with `xml:lang` only if it matches the language of the Edirom Online exactly (`de-DE` does not match `de`).

If a connection exists in several languages, give each variant a `sameAs` attribute pointing to the `xml:id` of the same connection. Referencing an ID required the `#` (`sameAs="#c1"`, not `sameAs="c1"`). All variants then share one ID, so a link to a connection works in every language. The `plist` of the variants may differ, e.g. if a language variant refers to other measures.

```xml
<connection xml:id="c1" xml:lang="de" name="Takt 1" plist="source1.xml#measure_1 source2.xml#measure_1"/>
<connection xml:lang="en" sameAs="#c1" name="Bar 1" plist="source1.xml#measure_1 source2.xml#measure_1a"/>
```

If a connection only makes sense in one language (e.g. a page of a bilingual printed volume that has a QR code but no content for the other language), model it in the other language anyway, with an empty `plist`. Depending on the `skip-empty-connections` setting of the concordance navigator, the connection is then skipped or shown as empty, instead of the link failing.

```xml
<connection xml:id="c3" xml:lang="de" name="Seite 3" plist="source1.xml#measure_12"/>
<connection xml:lang="en" sameAs="#c3" name="Page 3" plist=""/>
```

> [!NOTE]
> The paths in these examples are shortened. In real data, `plist` needs full URIs (`xmldb:exist:///db/apps/…/source1.xml#measure_1`), as in the clarinet quintet example linked above.

## Export to METS/MODS

To make a source available in library viewers such as the DFG-Viewer, you can export it from MEI to METS/MODS. This is an additional file; Edirom Online itself keeps using the MEI source. See [Export of a source to METS/MODS](mets-mods-export.md).

## Examples of Edirom editions

The following examples might help you to think about the structure and content of your edition.

* Weber, [_Klarinettenquintett op.34_](https://klarinettenquintett.weber-gesamtausgabe.de/)
* Reger, [_Vokalwerke mit Orgelbegleitung_](https://www.reger-werkausgabe.de/module-ii.html)
* Bach, [_Sämtliche Orgelwerke_](https://edirom.breitkopf.com/bach-edirom/)
* Weber, [_Freischütz_](https://edition.freischuetz-digital.de/)
* Bargheer, [_Fiedellieder_](https://bargheer.edirom.de/)
