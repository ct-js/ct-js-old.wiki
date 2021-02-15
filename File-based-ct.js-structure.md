Automatically converted from a Google Document. Can be partially broken.

The spec is mostly inspired by Unreal Engine 4.

[naturecodevoid’s work](https://github.com/ct-js/ct-js/pull/186) 

## Questions and issues

### Parametrized events for types ([#215](https://github.com/ct-js/ct-js/issues/215))

How to store parametrized events for types? (e.g. collision with a particular type, where that type is a parameter set by a user)

*   Ideally, we should store plain js files without any metadata. It will thus be easier for the exporter to simply pipe the whole file without the need to read its contents, and other tools like ESLint will have no issues with these files.
    *   Can’t put multiple arguments into file names (e.g. GUIDs) without losing precision.
*   alternatively, add metadata as comments at the top of the file
*   _or_ have an incrementing counter inside the metadata file, files that use event code plus this counter, and a map inside the metadata file that tells which files use which arguments. Perfectly readable as the metadata file is scanned anyway.

### Script order

*   Script order is lost 🤔🤔🤔 an additional file with an array that sets an order? the scripts are .js and the ordering file is .yaml
    *   Then data relies on an external file that can desync at some point.
    *   A possible solution is writing priorities in front of a file’s name, and these files are sorted alphabetically.
    *   Moving from manual ordering to priorities allows for scripts’ organization into folders.

### Fonts and font families

*   Fonts don’t have unique names and need to be either packed in font families or be named manually by a user, by font’s weight and style.
    *   Better create a new asset type — font family — which replaces fonts at all.

## Strategy

### Asset presentation as files

*   Each asset has a JSON file ``${name}.ct${assetType}`` for metadata and an optional (depends on asset type) folder ``${name}.ct${assetType}.data`` with source files and such.

### Linking and managing foreign keys

*   Assets link to each other by randomly generated GUIDs. Each asset has a metadata file (JSON or YAML, it depends) that has this GUID as a top-most `uid` key.
*   A project has an index file that maps each GUID to the relative file location of an asset and the list of assets (as GUIDs) that are dependent on this asset.
*   If anything encounters a path or a GUID unknown to those hashes, the whole project is rescanned to reform this index.
*   After git pull, the whole project is rescanned.

Example index’ code (JSON file):

```json
{
  "abcd-abcdefg-abcd-abcd": {
    "path": "core/BasicCharacter.cttype",
    "dependencies": ["abcd-abcdefgh-abcd-efgh", "abcd-abcdefgh-abcd-xyzw"]
  }
}
```

## The structure

So, we are at the root of a project. What we can see?

*   `actions` — for input methods
*   `assets` — this is where all the game’s resources are. Its structure is folder-based and hierarchical, accounting for more complex data types. **The asset viewer is restricted to this folder**.
*   `includes` — same as in v1.x, these files are not parsed by ct.IDE but are copied as-is at export time.
*   `node_modules` — locally installed dependencies.
*   `scripts` — for custom libraries and code pieces
*   `package.json` — the one that is used in npm. This one has all the dependencies listed, as well as authoring metadata.
*   `project.yaml` — settings, version, notes, palette. See the `IProject` TS interface.
*   `actions.yaml`
*   `splash.png`
*   `.gitignore` — should be created with a project or we will see repos with node_modules uploaded to GitHub.

## Extensions and file formats

Each asset has a metadata file of JSON or YAML folder and an optional data folder that has the same path as the asset but with .data on the end.

Metadata files that are scanned by a content browser, and which need to be opened and parsed quickly, _should_ be in a formatted JSON. If an asset is prone to 

Those files that don’t have a sturdy structure and are prone to collaborative editing and/or git conflicts, should be stored in YAML.

<table>
  <tr>
   <td><strong>Resource type</strong>
   </td>
   <td><strong>Resource extension/name</strong>
   </td>
   <td><strong><code>.data</code> folder</strong>
   </td>
   <td><strong>Read by the content browser</strong>
   </td>
   <td><strong>Misc</strong>
   </td>
  </tr>
  <tr>
   <td>Type
   </td>
   <td>.cttype
   </td>
   <td>☑
   </td>
   <td>☑
   </td>
   <td>YAML
<p>
Needs the `texture` key to show a thumbnail.
<p>


<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "See structure"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

<a href="#heading=h.jame7vge6yva">See structure</a>. 

<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "See the issue"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

<a href="#heading=h.8niy8koexlpz">See the issue</a>.
   </td>
  </tr>
  <tr>
   <td>Texture
   </td>
   <td>.cttexture
   </td>
   <td>☑
   </td>
   <td>❎
   </td>
   <td>YAML
<p>


<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "See structure"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

<a href="#heading=h.uqtzfz4wtlbv">See structure</a>
   </td>
  </tr>
  <tr>
   <td>Room
   </td>
   <td>.ctroom
   </td>
   <td>☑
   </td>
   <td>❎
   </td>
   <td>YAML
   </td>
  </tr>
  <tr>
   <td>Sound
   </td>
   <td>.ctsound
   </td>
   <td>☑
   </td>
   <td>☑
   </td>
   <td>JSON
<p>
Needs the `isMusic` key to show a proper icon.
   </td>
  </tr>
  <tr>
   <td>Action
   </td>
   <td>actions<strong>.yaml</strong>
   </td>
   <td>❎
   </td>
   <td>❎
   </td>
   <td>YAML
<p>
Placed in the root of the project.
   </td>
  </tr>
  <tr>
   <td>Emitter Tandem
   </td>
   <td>.cttandem 
   </td>
   <td>❎
   </td>
   <td>❎
   </td>
   <td>YAML
   </td>
  </tr>
  <tr>
   <td>Fonts
   </td>
   <td>.ctfont
   </td>
   <td>☑
   </td>
   <td>☑ (probably)
   </td>
   <td>YAML
<p>


<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "See the issue."). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

<a href="#heading=h.c4ulgjj63qn9">See the issue.</a>
   </td>
  </tr>
  <tr>
   <td>Scripts
   </td>
   <td>.js
   </td>
   <td>❎
   </td>
   <td>❎
   </td>
   <td>Plain JS.
<p>
Has an ordering file (scriptOrder.yaml) \
Placed in projectRoot/scripts
<p>


<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "See the issue"). Did you generate a TOC? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

<a href="#heading=h.j63vbj3ioh6">See the issue</a>.
   </td>
  </tr>
  <tr>
   <td>Skeletons
   </td>
   <td>.ctskeleton
   </td>
   <td>☑
   </td>
   <td>❎
   </td>
   <td>JSON
   </td>
  </tr>
  <tr>
   <td>Styles
   </td>
   <td>.ctstyle
   </td>
   <td>☑
   </td>
   <td>❎
   </td>
   <td>YAML
   </td>
  </tr>
</table>


## Data types and their structure

### Types

*   TypeName.cttype (`IType`)
    *   `texture`
    *   `depth`
    *   `parent`
    *   `extensions` — an object with values of module-provided fields
    *   `eventArguments` — a map (`object`) of `Array` of `unknown`; used to pass multiple arguments to parametrized events (e.g. collision events that trigger at specific types/collision groups only)
        *   Each string is ``${eventCode}-${ID}``
        *   ID is a number (a counter)
    *   `eventArgumentsID` — a counter for the above thing
*   TypeName (folder, has sources for each event)
    *   core.create.js
    *   core.step.js
    *   core.draw.js
    *   core.destroy.js
    *   fancycatmodname.eventname.js
    *   complex-mod.name.eventname.js
    *   fancycatmodname.parametrized-N.js (N is the ID of a parametrized event read from an `eventArgumentsID` counter)

### Textures

*   TextureName.cttexture.data:
    *   source.png (and only *.png)
    *   preview.png
    *   preview@2.png
*   TextureName.cttexture — a YAML file with collision shape and splitting instructions.

### Skeletons

*   SkeletonName.ctskeleton.data
    *   ske.json
    *   tex.json
    *   tex.png
    *   preview.png
*   SkeletonName.ctskeleton

### Styles

*   StyleName.ctstyle.data:
    *   preview.png
    *   preview@2.png
*   StyleName.ctstyle — a YAML file with style’s settings.

But, the main problem with the current texture manager is that users can’t stitch multiple files in one ct.js texture. Adding a little instrument for specifically this task will remove the headache and will not make the texture editor any more complex. Then, the old approach seems to be the most fitting.

### Sounds

*   SoundName.ctsound.data
    *   SoundName.wav
    *   SoundName.mp3 — needs at least one of these
    *   SoundName.ogg
*   SoundName.ctsound — is it music or not, plus any metadata required by modules (e.g. sound.howler may add settings for default hearing radius and such)
    *   `isMusic: boolean`

### Rooms

*   RoomName.ctroom — metadata (grid settings, initial camera location, starting viewport size)
*   RoomName.ctroom.data (folder)
    *   same as for types (source code for each level’s event), plus...
    *   contents.yaml — the stuff that is inside the room: backgrounds, copies, tiles. These are inside a flat array.

### Fonts

*   FontName.ctfont — metadata (font family name, weight, style).
*   FontName.ctfont.data
    *   Source.ttf
    *   Source.woff (generated automatically on import)

## Registries

Probably they will be in-memory only, but those registries will boost up access to arbitrary assets (e.g. in the content browser’s search).

Registries:

*   recently used or popular files.
*   a registry for each asset type used in a room editor.
*   **uid to path — this one is mandatory** (for linking assets inside IDE and the exporter).
*   uid to dependencies

## CRUD APIs and types’ code names

`./data/node_requires/resources` has the following API:

*   `readAsset(type, uid | path): Promise&lt;IAsset>`
*   `createAsset(type, path[, patch]): Promise&lt;IAsset>`
*   `deleteAsset(type, uid): Promise&lt;void>`
*   `patchAsset(type, uid, patch): Promise&lt;IAsset>`
*   `moveAsset(type, uid, newPath): Promise&lt;string>` (returns the new path)

It uses APIs created for each asset type:

`./data/node_requires/resources/${assetType}s/` — parametrized exactly in this way!

*   `read(uid | path): Promise&lt;I${assetType}>`
*   `create(path[, patch]): Promise&lt;I${assetType}>`
*   `delete(uid): Promise&lt;void>`
*   `patch(uid, patch): Promise&lt;I${assetType}>`
*   `move(uid, newPath): Promise&lt;string>` (returns the new path)

**All the type-specific methods are optional and run after the universal methods from <code>./data/node_requires/resources</code>.</strong>

Paths point to ``${assetName}.ct${assetType}`` files. They must not point to folders.

Patches modify an object by extending it in the sense JS’ `Object.extend` does.

Type list:

*   `texture `
*   `type`
*   `room`
*   `sound`
*   `tandem`
*   `skeleton`
*   `style`
*   `font`

### Typings

Each asset type is an interface `I${assetType}` that is extended from interface `IAsset` (see the repo).