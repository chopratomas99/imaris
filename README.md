<h1 align="center">Imaris - 3D/4D Microscopy Image Analysis for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0969da?style=flat" alt="Release v1.0"></p>
​
<p align="center"><i>Imaris - 3D image visualization, filament tracing, spot detection, light-sheet microscopy</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Imaris on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://chopratomas99.github.io/imaris/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Imaris

Imaris is microscopy visualization and analysis software from Oxford Instruments (Andor). It renders 3D and 4D datasets from confocal, light-sheet, and other fluorescence microscopes, and provides measurement tools for spots, surfaces, filaments, and cell tracking.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core x86-64 | 8+ cores, high clock speed |
| RAM | 16 GB | 64 GB or more for large 4D volumes |
| GPU | OpenGL 3.3, 4 GB VRAM | Discrete GPU, 8+ GB VRAM, recent drivers |
| Storage | 20 GB free | NVMe SSD, plus scratch space for HDF5 caches |
| Data formats | Imaris (.ims), TIFF, LIF, CZI, ND2 | Imaris .ims with HDF5 compression |

## Recipes

### Recipe N: Open a confocal stack and render it in 3D

Goal: load a multichannel Z-stack and get a clean 3D view.

1. Use `File > Open` and select the .czi, .lif, or .nd2 file.
2. In the import dialog, choose the channel-to-color mapping and voxel size source.
3. Press `Surpass` in the view mode toolbar to switch to 3D rendering.
4. Adjust the display adjustment sliders per channel to set lower and upper thresholds.
​
**Gotcha:** If voxel size is missing from metadata, set it manually at import or all measurements are wrong.

### Recipe N: Detect and count nuclei with the Spots tool

Goal: produce spot counts per channel across a volume.

1. Select `Surpass > Spots` and click the Add new spots button.
2. Set the estimated XY diameter and enable `Background Subtraction`.
3. Uncheck `Different Spot Sizes (Region Growing)` for uniform nuclei.
4. Filter results in the wizard and finish, then read counts under the Statistics tab.

**Gotcha:** The estimated diameter is in microns, so verify voxel size before running detection.

### Recipe N: Build surfaces for a membrane channel

Goal: segment and measure a surface object from a fluorescent boundary.

1. Select `Surpass > Surfaces` and click Add new surfaces.
2. Use `Source Channel` on the membrane channel, then enable `Smooth`, `Absolute Intensity`, and `Split Touching Objects`.
3. Adjust the threshold slider until the object preview matches the signal.
4. Exclude small or low-quality objects by volume and voxel count, then finish.

**Gotcha:** Background subtraction and threshold are linked. Changing one after filtering usually requires re-running the surface.

### Recipe N: Trace and measure filaments in a neuron

Goal: extract dendrite or axon traces with length and branching metrics.

1. Select `Surpass > Filaments` and click Add new filaments.
2. Pick the algorithm (`AutoPath`, `AutoDepth`, or `Manual`) that fits signal quality.
3. Set the largest sphere diameter and enable `Dendrite diameter` if needed.
4. Inspect, correct, and accept the trace, then read statistics such as total length and number of branch points.

**Gotcha:** AutoPath handles crossing neurites poorly. Use AutoDepth or add manual segments at intersections.

### Recipe N: Track moving cells in a 4D time series

Goal: follow spots over time and get track statistics.

1. Create `Spots` on the time-series dataset and run detection as in the counting recipe.
2. Switch to the `Track` tab and choose `Autoregressive Motion` or `Brownian Motion`.
3. Set the maximum distance and gap size to match your frame rate.
4. In the track editor, fix broken or merged tracks, then read track length and speed in Statistics.

**Gotcha:** Frame-to-frame drift breaks the tracker. Run `Edit > Correct Drift` first if the stage moved.

### Recipe N: Export a publication figure or animation

Goal: save a high-resolution snapshot or rotating movie for a paper or talk.

1. Frame the 3D view, then open `File > Snapshot`.
2. Choose output size and resolution, and enable the settings for transparency if needed.
3. For an animation, use `Animation` in the Surpass view and define keyframes.
4. Export as TIFF, PNG, or MP4 from the export dialog.

**Gotcha:** The snapshot resolution is limited by the on-screen render. Use `Render Settings` and batch rendering for print quality.

## FAQ

### How does Imaris handle very large light-sheet datasets?

It writes large files to .ims with HDF5 compression and caches data to disk during analysis. Keep a fast SSD for scratch space and enable the ImarisHDF cache for datasets over a few GB.

### Can Imaris read CZI and LIF files directly?

Yes, CZI (Zeiss), LIF (Leica), ND2 (Nikon), and many other vendor formats import through the file dialog. Voxel size and channel metadata are read from the file header where present.

### Does Imaris support automated batch processing?

It includes an ImarisBatch and a Python/matlab API for scripted pipelines, so repeated spot, surface, or filament analysis can run without the GUI. Batch jobs still require a valid license on the machine.

### What is the difference between Surpass and Vantage view modes?

Surpass is the 3D rendering and object creation workspace. Vantage is the 2D slice viewer used for inspecting raw images and drawing measurement regions. Recipes that create objects are run in Surpass.

## Notes

Imaris is a commercial product of Oxford Instruments (Andor). Windows, Zeiss, Leica, and Nikon are trademarks of their respective owners. File format support and feature availability depend on the Imaris version and license tier.

<!-- m:6cd6616833 -->
