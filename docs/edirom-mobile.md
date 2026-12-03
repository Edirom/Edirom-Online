# Edirom Mobile

- [What it is](#what-it-is)
- [Using it](#using-it)
- [Expanding the workspace](#expanding-the-workspace)
- [How it differs from the desktop interface](#how-it-differs-from-the-desktop-interface)
- [Setup](#setup)
- [Edition preferences](#edition-preferences)

## What it is

Edirom Online was made for large screens with many windows side by side. Edirom Mobile brings the edition to smartphones and tablets. Since almost everybody carries a smartphone, an edition is no longer bound to the desk: it can be consulted in the library next to a manuscript, in the archive, in the rehearsal room or on a journey, wherever a question about a passage comes up. The same URL works on every device, because Edirom Online opens the interface that fits.

With QR codes in the printed volumes (as in the Korngold Werkausgabe), Edirom Mobile links the printed and the digital edition. Scanning the code next to a passage opens exactly this passage, with its sources, annotations and concordances a tap away. The printed score can thus be compared directly with the digitised sources, and the editorial decision on the page with the evidence behind it: both parts complete each other in a hybrid way of research.

## Using it

Phones and tablets are forwarded from Edirom Online to Edirom Mobile automatically. All other devices get the desktop interface. Add `ui=mobile` or `ui=desktop` to the URL to choose the interface regardless of the device, e.g. `http://localhost:8089/?ui=mobile`. Each UI also has a dedicated button that allows the manual switch between them.

**Reading an edition**

Choose an edition and a work, and the navigator offers the sources, texts and other documents the editors have put together. A source opens as a facsimile that can be read page by page or measure by measure; for part-wise sources the parts are chosen in the same view. Measure numbers and the editors' annotations can be shown on the facsimile. Following an annotation leads to its text or its passage in the source. The text and annotation views of a document are chosen in the view header.

Questions of a critical edition are usually questions of comparison. Select a connection in the concordance navigator, and the corresponding passages of all sources are at hand in the navigator. **Back** returns to the passage you came from in the state in which you left it, so you can follow a note, compare and return without losing your place.

If the edition enables it, the QR code scanner of the concordance navigator opens the passage a code in a printed edition links to.

## Expanding the workspace

A critical edition compares many sources, and on one screen their windows compete for space. With the [Connected Workspace](connected-workspace.md) the phone or tablet becomes part of the desktop workspace: the screens of several devices act as one.

A typical setup: the scores and the text are open on the desktop PC, and the phone in your hand shows the concordance navigator. Step through the concordance on the phone and the sources on the PC follow. Or the other way round: keep a source on the tablet next to the keyboard while you work with the others on the big screen.

1. On the desktop, create a session in the Connected Workspace and choose **Add new device**.
2. Open the **QR code** or the **invite URL** with the phone. It is forwarded to Edirom Mobile and joins the session.
3. Select a concordance connection on either device. Both follow.

The edition, the work and the concordance connection are synchronised; each device keeps its own open views. A device stays in its session when it switches between the interfaces.

## How it differs from the desktop interface

Edirom Mobile has no windows. It shows **one view at a time**, and **Back** returns to the previous one. The views are the ones of the desktop interface, adapted to the screen.

The **Navigator is the central place**. It has a tab with the table of contents of the edition. As soon as a concordance connection is selected, a second tab lists the documents of that connection, placed in the structure of the table of contents. A document is opened from there, and a view can be opened from the other views by their links.

The **concordance navigator** is a bar that is always at hand, instead of a window of its own. Choosing **Free exploration** switches the concordance off: the second tab disappears and the views are no longer tied to a connection, so you read the edition freely.

## Setup

Edirom Mobile is built into the Frontend (Docker Compose and `.xar`) and served at `<frontend>/mobile/`, e.g. `http://localhost:8089/mobile/index.html`, or `/exist/apps/Edirom-Online-Frontend/mobile/index.html` in eXist-db. There is nothing to set up; the Frontend is built from a clone with submodules (the Dockerfile does that).

Edirom Mobile reads the backend URL and the WebSocket server URL from the `config.json` of the Frontend. Configure them as described in the [setup](setup.md#dynamic-backend-url-configuration) and in the [Connected Workspace](connected-workspace.md#2-tell-edirom-online-where-the-server-is) documentation. Without a WebSocket server URL there is no Connected Workspace in Edirom Mobile either.

The labels of Edirom Mobile (keys `mobile.*`) come from the language files of the Backend. Use matching versions of Frontend and Backend.

For the URL parameters and development, see the [Edirom Mobile README](https://github.com/Edirom/edirom-mobile#readme).

## Edition preferences

Edirom Mobile reads options from the `web-components` section of the [preferences](data-creation-workflow.md#preferences) of the edition:

| Option                   | Description                                                                                                                                         |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enable_qr_code_scanner` | `true` shows the QR code scanner in the concordance navigator. Off by default.                                                                      |
| `qr_regex`               | Regular expression that scanned codes from outside Edirom Online have to match, e.g. short links of the edition. Set it whenever the scanner is on. |

```xml
<web-components>
    <web-component key="edirom_concordance_navigator">
        <option key="enable_qr_code_scanner" value="true"/>
        <option key="qr_regex" value="^https://qr\.example\.com/"/>
    </web-component>
</web-components>
```

### What a scanned QR code does

- A **document URI** (`xmldb:exist://…`) opens the document.
- A **link to Edirom Mobile itself** changes the edition, the work and the concordance connection in place. The invite QR code of a Connected Workspace session works this way: the scanning device joins the session.
- Any **other web address** is asked once whether it is a short link. If the server answers with the address it stands for, that one is opened; otherwise the address is opened as it is.

The first two are accepted without `qr_regex`. How a short-link server has to answer is described in the [Edirom Mobile README](https://github.com/Edirom/edirom-mobile#what-a-scanned-qr-code-does).
