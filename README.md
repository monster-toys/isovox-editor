# Isovox-Editor

*A GPU-accelerated voxel-based editor for isometric pixel art, inspired by Aseprite’s intuitive 2D workflow and MagicaVoxel’s powerful 3D tooling.*

## Project Status

**v0.6.0-alpha - Early development**: No binaries, installer, or usable editor yet.

## Core Concepts / Planned Features

### Multiple GPU-Powered Workspaces

Work seamlessly in 2D, isometric projection, or full 3D:

- **2D Canvas:** Edit slices along any axis (X, Y, Z) with onion-skinning for depth alignment.
- **Isometric Projection:** Paint directly in an isometric view, via real-time camera projection or layer-based editing.
- **3D Workspace:** Work with a cube-mesh representation of voxel data.
- Visualize adjacent or repeating tiles across all workspaces for seamless transitions.
- Auto-generates albedo, normal, and depth-offset maps.

### Brush System

Use familiar pixel-art tools in 2D and 3D:

- **2D Brushes:** Pencil, shapes, lines, flood fill, selection, move, etc.
- **3D Brushes:** Extend 2D tools into 3D space, painting across multiple slices at once with primitives or custom brushes.

### 3D Model Conversion

Import textured 3D models from your favorite software and convert them into fully editable isovox objects at the click of a button.

### Export Options

- **Isovox file**: Compressed format to save editor projects, including additional data (undo/redo steps and non-destructive workflow data) for seamless work over multiple sessions.
- **Isometric sprites:** Supports all common isometric tile types.
- **3D texture**: For engine integration.
- **Texture atlas**: For engine integration, if 3D textures are not supported.
- **Mesh**: For use in other 3D software.

## Roadmap

*(subject to change)*  

### Tech stack evaluation (PoC stage)

[✓] Godot engine (v0.1.0-poc1)  
[✓] C++, SDL3, Dear ImGui (0.2.0-poc2)  
[✓] Python, wgpu-py, PySide6 (0.3.0-poc3)  
[✓] C++, QT-RHI, QT (v0.4.0-poc4)  
[✓] C++. wgpu-native, QT (v0.5.2-poc5)  
[&nbsp;&nbsp;&nbsp;] Python, wgpu-py, imgui_bundle (v0.6.0-poc6)

### Alpha stage

[✓] Initial Setup (v0.7.0-alpha)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[✓] Python-Project setup (v0.6.0-poc5+pre-alpha)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;&nbsp;&nbsp;] imgui_bundle (v0.6.1-poc5+pre-alpha)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&nbsp;&nbsp;&nbsp;] WGPU-Integration (v0.6.2-poc5+pre-alpha)  
[&nbsp;&nbsp;&nbsp;] 2D workspace (v0.8.0-alpha)  
[&nbsp;&nbsp;&nbsp;] Isometric projection (v0.9.0-alpha)  
[&nbsp;&nbsp;&nbsp;] 3D workspace (v0.10.0-alpha)  
[&nbsp;&nbsp;&nbsp;] Brush system 2D (v0.11.0-alpha)  
[&nbsp;&nbsp;&nbsp;] Brush system Isometric (v0.12.0-alpha)  
[&nbsp;&nbsp;&nbsp;] Brush system 3D (v0.13.0-alpha)  
[&nbsp;&nbsp;&nbsp;] Model import & conversion (v0.14.0-alpha)  
[&nbsp;&nbsp;&nbsp;] Save & export (v0.15.0-alpha)  
[&nbsp;&nbsp;&nbsp;] Polish (v0.16.0-alpha) --> (v0.17.0-beta)  

### Beta Release  

## Screenshots

### Proofs of concept

<table>
  <tr>
    <th>
      <a href="screenshots/poc/godot.png">
        <img src="screenshots/poc/godot.png" alt="Godot" width="160">
      </a>  
    </th>
    <th>
      <a href="screenshots/poc/cpp_sdl3-gpu_dear-imgui.png">
        <img src="screenshots/poc/cpp_sdl3-gpu_dear-imgui.png" alt="C++, SDL3 GPU, Dear ImGui" width="160">
      </a>
    </th>
    <th>
      <a href="screenshots/poc/cpp_sdl3-gpu_dear-imgui.png">
        <img src="screenshots/poc/cpp_sdl3-gpu_dear-imgui.png" alt="Python, wgpu-py, PySide6" width="160">
      </a>
    </th>
    <th>
      <a href="screenshots/poc/cpp_qrhi_qt.png">
        <img src="screenshots/poc/cpp_qrhi_qt.png" alt="C++, QRhi, Qt" width="160">
      </a>
    </th>
    <th>
      <a href="screenshots/poc/cpp_wgpu-native_qt.png">
        <img src="screenshots/poc/cpp_wgpu-native_qt.png" alt="C++, wgpu-native, Qt" width="160">
      </a>
    </th>
  </tr>
  <tr>
    <td>
      <p align="left"><sup><i>Godot</i></sup></p>
    </td>
    <td>
      <p align="left"><sup><i>C++, SDL3 GPU, Dear ImGui</i></sup></p>
    </td>
    <td>
      <p align="left"><sup><i>Python, wgpu-py, PySide6</i></sup></p>
    </td>
    <td>
      <p align="left"><sup><i>C++, QRhi, Qt</i></sup></p>
    </td>
    <td>
       <p align="left"><sup><i>C++, wgpu-native, Qt</i></sup></p>
    </td>
  </tr>
</table>

## License

This project is currently closed-source and proprietary. All rights are reserved.  
The future licensing and distribution model for public release is still under consideration.

## Community & Contact

For any questions, feedback, or business inquiries, feel free to reach out:

- **Website** [isovox-editor.com](https://www.isovox-editor.com) *(As of now, this domain forwards directly to this page.)*
- **Development Repository:** [isovox-editor-dev](https://github.com/Monster-Toys/isovox-editor-dev) *(Private repository)*
- **Email:**    [hello@monster-toys.com](mailto:hello@monster-toys.com)
- **Discord:** [Monster-Toys Community Server](https://discord.gg/UmJzynyRsp)
- **GitHub:** [Monster-Toys](https://github.com/Monster-Toys)
