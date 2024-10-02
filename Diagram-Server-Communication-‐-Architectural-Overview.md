# Architectural View of an example language Extension and KLighD (with Lingua Franca)
![klighd-lf-architecture](https://github.com/kieler/klighd-vscode/assets/47597619/5fc87f64-46ee-4401-ac77-9a3d7f4c69a4)


## Acronyms:
LF - Lingua Franca\
LS - Language Server\
DLS - Diagram Language Server\
LSP - Language Server Protocol\
DSP - Diagram Server Protocol\

## Links to Code:
1. https://github.com/lf-lang/lingua-franca/blob/108d4e4750283af21d200dbdf8e8ab6c2d70a61b/lsp/src/main/java/org/lflang/diagram/lsp/LFLanguageServerExtension.java#L49
2. https://github.com/lf-lang/vscode-lingua-franca/blob/052e6ef8eebf8e8be8f42f7e83f54608df98d4de/src/build_commands.ts#L39C79-L39C79
3. https://github.com/kieler/KLighD/blob/master/plugins/de.cau.cs.kieler.klighd.lsp/src/de/cau/cs/kieler/klighd/lsp/KGraphDiagramServer.xtend
4. https://github.com/kieler/klighd-vscode/blob/main/packages/klighd-core/src/diagram-server.ts

# Generic Architectural Overview of the diagram generation with the KLighD VS Code Extension
![architecture](https://github.com/kieler/klighd-vscode/assets/47597619/b1dc159f-bd79-4ea4-98d8-4f5f6176097c)

# Diagram Server API reference
The KLighD diagram server can be used to generate diagrams in VS Code or plain web sites using the KLighD CLI, and the communication API necessary is presented here.
Example implementations are the [Java Language Server](https://github.com/kieler/KLighD/tree/master/plugins/de.cau.cs.kieler.klighd.lsp) and a minimal [Python Language Server](https://github.com/kieler/plyghd-ls-demonstrator).

## Initialization
A typical language server initialization sequence looks like this, where KLighD initializes the socket connection (by default on port 5007) with the default [LSP initialize message](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#initialize).
```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "method": "initialize",
  "params": {
    "processId": null,
    "workspaceFolders": null,
    "rootUri": null,
    "clientInfo": { "name": "webview" },
    "capabilities": {},
    "initializationOptions": {
      "clientDiagramOptions": ClientDiagramOptions
    }
  }
}
```

TODO: during initialization, the server should be able to send if it can do automatic layout in the LSP `capabilities` message, with `false` being the default. We envision that the language server tells the client if it can do layout. If it cannot do layout, the client will activate layout. If it can, the layout will be done on the server.

`ClientDiagramOptions` is a collection of options stored by the client that the server should consider in its diagram generation:
```json
{
    "preference": {
        # collection of key-value pairs, representing the option's ID and its current value.
    },
    "render": {
        # collection of key-value pairs, representing the option's ID and its current value.
    },
    "synthesis": {
        # collection of key-value pairs, representing the option's ID and its current value. These are the only really important ones for the diagram synthesis.
    }
}
```

After that and some default LSP messaging, such as the *initialized* message, the client sets some more preferences with the `keith/preferences/setPreferences` message:
```json
{
    "jsonrpc": "2.0",
    "method": "keith/preferences/setPreferences",
    "params": {
        "diagram.shouldSelectDiagram": false,
        "diagram.shouldSelectText": true,
        "diagram.incrementalDiagramGenerator": false
    }
}
```
The first two preferences are for interaction of the diagram with a text editor that may be open. They indicate, if a text selection should cause a diagram update with the same element selected (`shouldSelectDiagram`) or if a selection in the diagram should also select the corresponding region in the text (`shouldSelectText`).
The `incrementalDiagramGenerator` is a preference to toggle full (`false`) or incremental (`true`) diagram generation, i.E. generation of only segments of the diagram incrementally. See the diagramPiece messages (TODO:).


## Basic diagram generation loop
All remaining diagram-related messages are sent via Sprotty's [action](https://github.com/eclipse-sprotty/sprotty/wiki/Architectural-Overview#actions) framework. Each action uses the new `diagram/accept` LSP message:
```json
{
  "jsonrpc": "2.0",
  "method": "diagram/accept",
  "params": {
    "clientId": "sprotty",
    "action": Action
  }
}
```

Whenever the client requests a diagram, it sends Sprotty's `requestModel` action like this:
```json
{
  "kind": "requestModel",
  "options": {
    "needsClientLayout": true,
    "needsServerLayout": false,
    "sourceUri": "file:///path/to/your/file.kgt",
    "diagramType": "keith-diagram"
  },
  "requestId": "client_1"
}
```

The meaning of each parameter is as follows:
- `needsClientLayout`: If the (KLighD-) client performs the layout. See the capabilities message above.
- `needsServerLayout`: If the language server performs the layout. Only reasonable for Java or JavaScript language servers using ELK or elkjs. See the capabilities message above.
- `sourceUri`: The URI of the model for that the server should provide a diagram. The file extension may be used to only show available syntheses for the model type given by that extension. Here an example as a textual KGraph file (.kgt).
- `diagramType`: Sprotty-internal type. It is always `"keith-diagram"` for any KLighD diagram.
- `requestId`: An identifier to match future diagram requests and updates to, so the server can handle multiple diagrams at once.

After this request, the server needs to answer with the following three messages.
First, an action notifying the client on the available syntheses for the requested diagram:
```json
{
  "kind": "setSyntheses",
  "syntheses": [
    Synthesis
    {
      "id": "de.cau.cs.kieler.graphs.klighd.syntheses.KGraphDiagramSynthesis",
      "displayName": "KGraphDiagramSynthesis"
    },
    {
      "id": "de.cau.cs.kieler.klighd.ide.syntheses.EObjectFallbackSynthesis",
      "displayName": "EObjectFallbackSynthesis"
    },
    {
      "id": "de.cau.cs.kieler.kicool.ui.klighd.syntheses.XtextSerializationSynthesis",
      "displayName": "XtextSerializationSynthesis"
    }
  ]
}
```
with each `Synthesis` being defined by an internal ID and a display name for the UI. An example for the synthesis for KGraphs in KLighD would result in this message:
```json
{
  "id": "de.cau.cs.kieler.graphs.klighd.syntheses.KGraphDiagramSynthesis",
  "displayName": "KGraphDiagramSynthesis"
}
```

Second, an action notifying the client on the available options for the chosen synthesis:
```json
{
  "kind": "updateOptions",
  "valuedSynthesisOptions": [
    SynthesisOption
  ],
  "layoutOptions": [],
  "actions": [],
  "modelUri": "file:///path/to/your/file.kgt"
}
```
with `SynthesisOption` being defined like these examples:
```json
{
  "synthesisOption": {
    "id": "de.cau.cs.kieler.graphs.klighd.syntheses.KGraphDiagramSynthesis.CHECK-1675366116",
    "name": "Suppress Edge Adjustement",
    "type": 0,
    "sourceHash": 1197289400,
    "initialValue": true
  },
  "currentValue": true
}
```
```json
{
  "synthesisOption": {
    "id": "de.cau.cs.kieler.graphs.klighd.syntheses.KGraphDiagramSynthesis.CHOICE227839009",
    "name": "Default Values",
    "type": 1,
    "sourceHash": 1506798321,
    "values": ["As in Model", "On", "Off"],
    "initialValue": "As in Model"
  },
  "currentValue": "As in Model"
}
```
```json
{
  "synthesisOption": {
    "id": "de.cau.cs.kieler.sccharts.ui.synthesis.hooks.LabelShorteningHook.RANGE-230395005",
    "name": "Shortening Width",
    "type": 2,
    "range": { "first": 0, "second": 1000 },
    "stepSize": 10,
    "updateAction": "de.cau.cs.kieler.sccharts.ui.synthesis.hooks.LabelShorteningHook",
    "category": {
      "id": "de.cau.cs.kieler.sccharts.ui.synthesis.GeneralSynthesisOptions.CATEGORY-2025855158",
      "name": "Layout",
      "type": 5,
      "sourceHash": 1427301019,
      "initialValue": false
    },
    "sourceHash": 1170645708,
    "initialValue": 200
  },
  "currentValue": 200
}
```
```json
TODO: TEXT option example
```
```json
TODO: SEPARATOR option example
```
```json
{
  "synthesisOption": {
    "id": "de.cau.cs.kieler.sccharts.ui.synthesis.GeneralSynthesisOptions.CATEGORY-2025855158",
    "name": "Layout",
    "type": 5,
    "sourceHash": 1427301019,
    "initialValue": false
  },
  "currentValue": false
}
```
- `"id"`: unique ID of the option
- `"name"`: Display name for the option
- `"type"`: option type with the mapping {0: check, 1: choice, 2: range, 3: text, 4: separator, 5: category}
- `"sourceHash"`: unique hash code of the option TODO: should not be needed anymore
- `"initialValue"`: the initial value of the option
- `"currentValue"`: The currently configured value of the option
- `"category"`: The full JSON definition of the category of the option (optional) TODO: I think only the ID is required here
- `"description"`: A descriptive text describing the option on hover (optional) TODO: check this
- `"range"`: the range of the option (only range options)
- `"stepSize"`: the allowed step size for ranges (only range options)
- `"values"`: the possible values of the option (only choice options)
- `""updateAction"`: ? TODO:

Third, the server can now send the entire KGraph to the client for (layout and) drawing.
In case the client should do the layout, a `requestBounds` action should be sent:
```json
{
  "kind": "requestBounds",
  "newRoot": {
    "properties": {},
    "revision": 1,
    "type": "graph",
    "id": "file:///path/to/your/file.kgt",
    "children": [
        KNode (a single root node)
    ]
  }
}
```

How this `KNode` should look like, see TODO: