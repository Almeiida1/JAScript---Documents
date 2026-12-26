# JAScript - Documents

![Preview of the document folder](https://raw.githubusercontent.com/Almeiida1/JAScript---Documents/main/preview.gif)

🎬 [Full video (MP4)](https://github.com/Almeiida1/JAScript---Documents/raw/main/JA%20Scripts%20Documents.mp4)

A document folder for FiveM. Players write their own documents, sign them and hand them to each other, all inside a leather folder that opens on screen.

Works with **Qbox**, **QBCore** and **ESX** (detected automatically), in English, Portuguese and French.

**Version** 1.0.0 | **License** GPL-3.0

## 📸 Screenshots

| Folder | Templates | Signatures |
| :---: | :---: | :---: |
| ![Open folder](https://raw.githubusercontent.com/Almeiida1/JAScript---Documents/main/JAScript-Documents_02_folder.png) | ![Template editor](https://raw.githubusercontent.com/Almeiida1/JAScript---Documents/main/JAScript-Documents_03_templates.png) | ![Signing a document](https://raw.githubusercontent.com/Almeiida1/JAScript---Documents/main/JAScript-Documents_04_signatures.png) |
| **Show and give** | **Official documents** | **Your own look** |
| ![Showing a document](https://raw.githubusercontent.com/Almeiida1/JAScript---Documents/main/JAScript-Documents_05_show_give.png) | ![Official documents](https://raw.githubusercontent.com/Almeiida1/JAScript---Documents/main/JAScript-Documents_06_official.png) | ![Folder colours](https://raw.githubusercontent.com/Almeiida1/JAScript---Documents/main/JAScript-Documents_07_customize.png) |

## Features

- **Player templates:** create, edit, duplicate and delete them in game, with a live preview.
- **Six field types:** short text, long text, number, date, choice and yes/no.
- **Signatures:** the issuer and the recipient sign by drawing or with their character's name.
- **Sharing:** show a document, give a copy or hand over the original. The other player accepts or declines.
- **Official documents:** job emblems are locked to their job.
- **Drafts, expiry dates and voiding**, with a unique number on every document.
- **Nine webhooks**, one for each kind of action.

## 📦 Requirements

- [oxmysql](https://github.com/overextended/oxmysql)
- OneSync (`set onesync on`)
- Qbox, QBCore or ESX
- ox_inventory (optional)

## Installation

1. Download [JAScript-Documents.zip](https://github.com/Almeiida1/JAScript---Documents/raw/main/JAScript-Documents.zip) and extract it.
2. Put the `JAScript-Documents` folder in `resources`. Do not use spaces in the folder name: the interface would not load.
3. Add this to `server.cfg`, after your framework:

   ```cfg
   ensure JAScript-Documents
   ```

4. Set your language in `config/config.lua` and your webhooks in `config/server.lua`.
5. Restart the server.

The database tables are created on the first start. To import them yourself, use `sql/install.sql` and set `ServerConfig.AutoCreateTables = false`. If you change `TablePrefix`, change the table names in the SQL file too.

## Usage

| Action | Default |
| --- | --- |
| Open the folder | `/documents` |
| Close the folder | `ESC` |
| Accept a document | `Y` |
| Decline a document | `U` |

To issue a document, create a template, press **Fill in**, complete the fields, press **Issue**, choose the recipient and sign. The recipient receives it in their folder, ready to sign.

## Configuration

| File | Contents |
| --- | --- |
| `config/config.lua` | language, command, item, keys, distances, jobs, permissions, limits, signatures, emblems, look, animation and notifications |
| `config/server.lua` | webhooks, document number, table names, request limits and hooks |
| `locales/*.lua` | texts |
| `bridge/server.lua` | framework functions |

> **Warning**
> Never move `config/server.lua` to `shared_scripts`, or every player would receive your webhooks. Do not commit it with real webhook addresses either.

### Add a language

Copy `locales/en.lua`, rename it, change `Locales.en` to the new code and translate the texts. Then set `Config.Locale` to that code.

### Official documents

A template with a job emblem produces official documents that show the job's name. To add a job:

1. Add it to `Config.Permissions.Jobs`.
2. Add an emblem to `Config.Emblems` with `jobs = { 'yourjob' }`.
3. For your own logo, put the image in `web/img` and use its file name as the `icon`.

### Open the folder with an item

In `Config.Open`, set `Item = 'document_folder'` and, to make it mandatory, `RequireItem = true`. Then create the item.

<details>
<summary>ox_inventory (Qbox, or ESX with ox_inventory)</summary>

In `ox_inventory/data/items.lua`:

```lua
['document_folder'] = { label = 'Document folder', weight = 200, stack = false, close = true, consume = 0 },
```

</details>

<details>
<summary>QBCore</summary>

In `qb-core/shared/items.lua`:

```lua
document_folder = { name = 'document_folder', label = 'Document folder', weight = 200, type = 'item', image = 'document_folder.png', unique = true, useable = true, shouldClose = true, description = 'Keeps your documents' },
```

</details>

<details>
<summary>ESX</summary>

In the database:

```sql
INSERT INTO items (name, label, weight) VALUES ('document_folder', 'Document folder', 1);
```

</details>

### Hooks

`ServerConfig.Hooks` runs your own code on the server:

| Hook | When it runs |
| --- | --- |
| `CanOpen(player)` | Before the folder opens. Return `false` to block it. |
| `CanIssue(player, recipient, title)` | Before a document is issued. Return `false` to block it, or charge a fee here. |
| `OnEvent(event, src, document)` | After a document is issued, signed, refused, shown, given, voided or removed. |

## 🔒 Security

- The client has a single event to the server, and it only accepts a closed list of actions.
- Names, jobs, grades and identifiers come from the framework, never from the client.
- Ownership, permissions and distance are checked on every request, and again when the other player accepts.
- Issued documents cannot be edited. Only the recipient can sign as recipient, and only once.
- Player text is never rendered as HTML.
- Requests are rate limited, and suspicious ones go to the `security` webhook.

If you find a vulnerability, please report it privately instead of opening a public issue.

## Contributing

Issues and pull requests are welcome. When you report a bug, include your framework, your server artifact version and any errors from the server console and F8.

## License

Copyright (C) 2026 JAScript

Released under the [GNU General Public License v3.0](LICENSE) or later. You can use, edit and share this resource, as long as you keep the copyright notice, use the same license and make the source code available. It comes without any warranty.

The fonts in `web/fonts` keep their own licenses, included next to them.
