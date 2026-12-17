# DS Bifrost Tools

A collection of Bifrost compounds, Maya scripts and example graphs by DreamSpace Labs.

<a id="bifrost-graph-connector-and-ds-compounds-demo"></a>
<a id="camera-projection-demo"></a>
<a id="demo-scene"></a>

## Available Tools

| Tool                                                            | Description                                                                                                           |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| [DS Compounds 1.1.2.1](DS_Compounds/README.md#compound-help)    | Bifrost compounds for geometry, cameras, arrays and diagnostics.                                                      |
| [Bifrost Graph Connector 0.5](#install-bifrost-graph-connector) | Connect Maya objects, USD prims and geometry files to a graph. Save the wiring as a preset to reuse in another scene. |
| [Maya demo](DS_Compounds/graphs/BGC_and_DSC_1_demo/)            | Open `BGC_and_DSC_1_demo.ma` from the extracted demo folder. Keep its companion files alongside it.                   |

Tested on Maya 2027.3 and Bifrost 3.3.0.16

## Installation

**[Download All Tools · DS-Bifrost-Tools.zip](https://github.com/DreamSpace-Labs/DS-Bifrost-Tools/releases/download/ds-compounds-1.1.2.1/DS-Bifrost-Tools.zip)**. Extract the ZIP, then install either or both tools using the instructions below.

<a id="install-ds-compounds"></a>

### DS Compounds

Copy the entire `DS_Compounds` folder into your personal compounds folder (or custom destination - see below), then restart Maya.

- **Windows** `%USERPROFILE%\Autodesk\Bifrost\Compounds`
- **macOS and Linux** `~/Autodesk/Bifrost/Compounds`

<details>
<summary>Use a custom compounds folder</summary>

Add the full path to `DS_Compounds/bifrost_lib_config.json` to `BIFROST_LIB_CONFIG_FILES` in either `Maya.env` or the active `bifrost.mod`. Restart Maya. [Maya.env instructions](https://help.autodesk.com/cloudhelp/2027/ENU/Maya-EnvVar/files/GUID-8EFB1AC1-ED7D-4099-9EEE-624097872C04.htm) · [bifrost.mod example](https://forums.autodesk.com/t5/bifrost-forum/mjcg-compounds/m-p/8946421/highlight/true)

</details>

<a id="install-bifrost-graph-connector"></a>

### Bifrost Graph Connector

1. In Maya, select the shelf you want, such as **Custom**.
2. Drag [Bifrost_Graph_Connector/install.mel](Bifrost_Graph_Connector/install.mel) from the extracted folder onto the **viewport**.
3. Open the shelf gear menu, choose **Shelf Editor**, and click **Save All Shelves**.
4. Click the new Maya node icon to open **Bifrost Graph Connector**.

<details>
<summary>Install the Connector manually</summary>

1. In a **MEL** tab of Maya’s Script Editor, run `internalVar -userScriptDir;`. Copy [bifrost_graph_connector.py](Bifrost_Graph_Connector/bifrost_graph_connector.py) into the folder Maya prints. Create the folder if needed.
2. Select your shelf. In a **Python** tab of the Script Editor, select these two lines and choose **File → Save Script to Shelf**. Name the button **Bifrost Graph Connector**.

   ```python
   import bifrost_graph_connector
   bifrost_graph_connector.show()
   ```

3. Right-click the button and choose **Edit**. On the **Shelves** tab, click the Maya icon beside **Icon Name** and choose `dagNode.svg`. Clear **Icon Label** and click **Save All Shelves**.

</details>

### USD render settings

After starting Maya, click the **Bifrost Graph Connector** shelf button once to refresh USD render settings. Until then, a reopened scene uses its saved resolution and device aspect ratio. If the USD file changed between sessions, click the button before rendering.

You can close the connector window. Updates continue for the rest of the Maya session, including scenes you open later. Click the shelf button again to reread changes saved to the same USD file.

New connections store values and wiring without adding a startup script. Scenes saved with earlier versions may still contain the old `dsRenderSettingsInitialize` script.

## DreamSpace Labs

Tools by Anthony Colombo. DreamSpace Labs is the public tools and demonstration brand of DreamSpace Enterprises, LLC. [Walkthroughs on YouTube](https://www.youtube.com/@DreamSpaceLabs). Scripts, compounds, demos and documentation are available under the [MIT License](LICENSE).
