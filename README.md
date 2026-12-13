<h1 align="center">Hec Ras - River Hydraulics and Flood Modeling on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ea580c?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><i>Hec Ras - river hydraulics, flood simulation, hydraulic modeling, HEC-RAS project</i></p>

<p align="center"><img src="./assets/cover.png" alt="Hec Ras on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows Setup Button</h2>

<p align="center">
  <a href="https://forgelaketech09.github.io/hec-ras/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Hec Ras

Hec Ras is a Windows desktop application developed by the US Army Corps of Engineers Hydrologic Engineering Center for one-dimensional and two-dimensional river hydraulics, steady and unsteady flow analysis, and floodplain simulation from surveyed cross sections and terrain data.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz |
| RAM | 4 GB | 16 GB |
| GPU | DirectX 11 compatible | Dedicated GPU with 2 GB VRAM |
| Storage | 2 GB free space | 20 GB SSD for terrain and result files |
| Project files | Single RAS project (.prj) | Terrain, geometry, and flow folders on same drive |

## Recipes

### Recipe 1: Build a 1D geometry from surveyed cross sections

Create a river reach geometry from field survey data.

1. Open Hec Ras and go to File, New Project, then browse to a folder and name the project.
2. In the Geometric Data editor, click River Reach and draw the reach between upstream and downstream junctions.
3. Click Cross Section, enter the river station, and fill in station, elevation, and bank station fields.
4. Save geometry, then use Tools, Cross Section Check to confirm expansion ratios and levees.

**Gotcha:** Stations must increase monotonically; a misplaced decimal in the station column silently corrupts the cross section plot but not the check report.

### Recipe 2: Attach a terrain model for 2D flow areas

Load a raster terrain to support a 2D flow area.

1. Open Geometric Data and click 2D Flow Area to draw the perimeter polygon.
2. Click Terrain, then Add Terrain Data from a GeoTIFF or .tif file.
3. In the 2D Area editor, set cell size and click Generate Computational Grid.
4. Review the grid, then apply Land Cover layers to assign Manning n values per cell.

**Gotcha:** A grid generated before terrain is attached produces flat cells; regenerate the grid after the terrain load, not before.

### Recipe 3: Run a steady flow profile

Compute a steady water surface profile for a design event.

1. Open Flow Data and enter discharge values for each profile in the Steady Flow File.
2. Set the downstream boundary condition in the Reach Boundary Conditions dialog, choosing Normal Depth and entering a slope.
3. Go to Run, Unsteady/Steady, and select Steady Flow Analysis; pick the subcritical mode.
4. After the run, open View, Profile and plot the resulting water surface.

**Gotcha:** A Normal Depth slope of zero aborts the run; use a small positive value like 0.001 when the bed is nearly flat.

### Recipe 4: Set up an unsteady flow with a hydrograph

Simulate a flood wave over time with a hydrograph boundary.
​
1. Open Flow Data, Unsteady Flow Data, then enter a Flow Hydrograph at the upstream junction.
2. Add initial conditions in the same dialog, setting flow and stage for every reach.
3. Choose a downstream boundary, typically a Stage Hydrograph or Rating Curve.
4. Run Unsteady Flow Analysis and review the Time Series plot for the peak.

**Gotcha:** The computation interval must divide evenly into the hydrograph interval; a 30-minute hydrograph with a 20-minute interval throws a fatal error.

### Recipe 5: Compute a floodplain inundation map

Produce a flood extent map from 2D results.

1. After a successful 2D run, open View, RAS Mapper.
2. Under Results, add a Map Layer and select the water surface maximum from the run.
3. Set the depth threshold to classify inundation areas.
4. Export the layer to GeoTIFF using the Export menu.

**Gotcha:** The projection of the results is inherited from the terrain; mismatched terrain and map projections yield a rotated or offset flood extent.

### Recipe 6: Run a dam breach analysis
​
Model a dam breach outflow and downstream routing.

1. Open the geometry editor and add an inline structure at the dam location.
2. Open the Dam editor, select the breach method, and enter breach width, side slope, and breach time.
3. In the Unsteady Flow Data editor, set the breach trigger, typically a water surface elevation.
4. Run Unsteady Flow Analysis and check the breach hydrograph under View, Stage and Flow Hydrographs.

**Gotcha:** A breach trigger set below the dam crest elevation fires immediately at the start of the run and floods the entire simulation.

## FAQ

### How do I import survey data into a Hec Ras geometry?

Use the Cross Section editor's Import function, or build a text file in the RAS GIS import format and load it through File, Import. Confirm station and elevation columns align before saving.

### Why does my unsteady run report an instability error?

Instability usually comes from too large a computation interval, steep cross section transitions, or missing initial conditions. Tighten the interval and set initial flows that approximate the hydrograph start.

### What file formats does Hec Ras terrain loading accept?

RAS Mapper reads GeoTIFF, FLT, and ASCII grid rasters. Reproject to the project projection first; the terrain is assumed to share the geometric projection.

### Can I run Hec Ras on the same project from two machines?

Yes, but keep the project folder and all terrain, geometry, and result subfolders together. Moving only the .prj file breaks relative paths to the flow and geometry files.

## Notes

Hec Ras is developed and distributed by the US Army Corps of Engineers Hydrologic Engineering Center. Windows, GeoTIFF, and other product names are trademarks of their respective owners. Interface labels and file formats may change between releases; check the HEC documentation for your installed version.

<!-- m:2ad65397b0 -->
