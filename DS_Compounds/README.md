# DS Compounds 1.1.2.1

Bifrost compounds for geometry, cameras, arrays and diagnostics by Anthony Colombo, published by DreamSpace Labs.

## Install in Maya

Copy this entire `DS_Compounds` folder, including `bifrost_lib_config.json`, into your personal compounds directory. Create the directory if needed.

- **Windows** — `%USERPROFILE%\Autodesk\Bifrost\Compounds`
- **macOS and Linux** `~/Autodesk/Bifrost/Compounds`

Restart Maya. Open the [Maya demo](graphs/BGC_and_DSC_1_demo/BGC_and_DSC_1_demo.ma).

## Compound help

| Compound | What it does |
| --- | --- |
| [`create_camera_image_plane`](docs/ENU/create_camera_image_plane.md) | Creates a projection surface that matches a perspective camera’s frame. |
| [`project_point_onto_plane`](docs/ENU/project_point_onto_plane.md) | Projects a point onto a plane along a ray from a chosen center. |
| [`find_cam_viewed_segs_intrsct_pts`](docs/ENU/find_cam_viewed_segs_intrsct_pts.md) | Finds the point on each 3D segment where the two appear to cross in camera view. |
| [`switch_camera_attributes_if_usd`](docs/ENU/switch_camera_attributes_if_usd.md) | Reads camera attributes from USD, with a wired Maya value as the fallback for each attribute. |
| [`sequence_2D_array`](docs/ENU/sequence_2D_array.md) | Builds a 2D array by repeating a numeric sequence in each row. |
| [`sequence_3D_array`](docs/ENU/sequence_3D_array.md) | Builds layers of rows, each containing the same numeric sequence. |
| [`remove_element_from_array`](docs/ENU/remove_element_from_array.md) | Removes an element by index and returns both the element and the shortened array. 3× faster than the built-in `remove_from_array`. |
| [`sort_array_by_multi_keys`](docs/ENU/sort_array_by_multi_keys.md) | Sorts an array by up to three keys. |
| [`ds_write_ports`](docs/ENU/ds_write_ports.md) | Writes values from graph ports to a text file for inspection. Accepts 2D and 3D arrays through auto ports. |

The current `ds_write_ports` has 28 automatic inputs. If a graph used `auto_1_01` through `auto_1_12`, reconnect those values to free single-value or 1D inputs, or use a second writer.

For custom install locations, the separate Bifrost Graph Connector download and installation instructions, see [DreamSpace Labs Bifrost Tools](https://github.com/DreamSpace-Labs/DS-Bifrost-Tools). This pack is distributed under the [MIT License](LICENSE).
