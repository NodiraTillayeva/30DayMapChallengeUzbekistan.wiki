<html><head></head><body><h1>Using Google Earth Engine (GEE)</h1>
<p><em>A beginner-friendly guide for the 30 Day Map Challenge</em></p>
<blockquote>
<p>This page is written for newcomers who want to make maps quickly with Google Earth Engine (GEE) for the 30 Day Map Challenge. It covers setup, essential concepts, and copy‑pasteable examples.</p>
</blockquote>
<hr>
<h2>Table of contents</h2>
<ol>
<li>
<p><a href="https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#what-is-gee">What is GEE?</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#set-up-your-gee-account">Set up your GEE account</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#core-concepts-in-10-minutes">Core concepts in 10 minutes</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#quickstart-tashkent-hello-world">Quickstart: Tashkent “Hello, World”</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#quickstart-uzbekistan-ndvi">Quickstart: Uzbekistan NDVI</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#exporting-maps-and-data">Exporting maps and data</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#useful-datasets">Useful datasets</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#tips-for-the-30-day-map-challenge">Tips for the 30 Day Map Challenge</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#troubleshooting">Troubleshooting</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#further-learning">Further learning</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#contributing">Contributing</a></p>
</li>
</ol>
<hr>
<h2>What is GEE?</h2>
<p>Google Earth Engine (GEE) is a cloud platform with petabytes of geospatial data (satellite imagery, climate, elevation, land cover, more) and server‑side processing. You write code directly in your browser, and GEE runs the heavy computations on Google’s servers.</p>
<p><strong>Why use it?</strong></p>
<ul>
<li>
<p>No need to download massive datasets.</p>
</li>
<li>
<p>Free for research and non‑commercial use.</p>
</li>
<li>
<p>Great for quick map ideas and daily challenges.</p>
</li>
</ul>
<hr>
<h2>Set up your GEE account</h2>
<ol>
<li>
<p>Go to <a href="https://earthengine.google.com/">https://earthengine.google.com/</a> and click <strong>Sign up</strong>. Approval may take a couple of days.</p>
</li>
<li>
<p>Once approved, open the <strong>Code Editor</strong>: <a href="https://code.earthengine.google.com/">https://code.earthengine.google.com/</a>.</p>
</li>
<li>
<p>You’ll see:</p>
<ul>
<li>
<p><strong>Scripts panel</strong> – create and save scripts.</p>
</li>
<li>
<p><strong>Map panel</strong> – visualize results.</p>
</li>
<li>
<p><strong>Console</strong> – print and debug outputs.</p>
</li>
<li>
<p><strong>Inspector</strong> – click anywhere on the map to view pixel values.</p>
</li>
</ul>
</li>
</ol>
<blockquote>
<p>Tip: Press <strong>Run</strong> to execute scripts and watch the results on the map instantly.</p>
</blockquote>
<hr>
<h2>Core concepts in 10 minutes</h2>
<ul>
<li>
<p><strong>ee.Image</strong> – a single raster (e.g., one Landsat scene).</p>
</li>
<li>
<p><strong>ee.ImageCollection</strong> – a group of images (e.g., all Sentinel‑2 scenes in 2023).</p>
</li>
<li>
<p><strong>ee.Geometry / ee.Feature / ee.FeatureCollection</strong> – points, polygons, and vector data.</p>
</li>
<li>
<p><strong>Filtering</strong> – use <code inline="">.filterDate()</code> and <code inline="">.filterBounds()</code> to select data.</p>
</li>
<li>
<p><strong>Reducers</strong> – summarize or combine data (e.g., <code inline="">.median()</code>, <code inline="">.mean()</code>).</p>
</li>
<li>
<p><strong>Map.addLayer()</strong> – visualize results.</p>
</li>
<li>
<p><strong>Export</strong> – save your results to Google Drive.</p>
</li>
</ul>
<hr>
<h2>Quickstart: Tashkent “Hello, World”</h2>
<pre><code class="language-js">// Center on Tashkent
var pt = ee.Geometry.Point(69.2401, 41.2995);
Map.centerObject(pt, 9);

// Landsat 8 Surface Reflectance, 2020 median
var l8 = ee.ImageCollection('LANDSAT/LC08/C01/T1_SR')
  .filterDate('2020-01-01', '2020-12-31')
  .filterBounds(pt)
  .median();

// True color visualization
var vis = {bands: ['B4', 'B3', 'B2'], min: 0, max: 3000};
Map.addLayer(l8, vis, 'L8 True Color 2020');

// Print image info to console
print('Landsat image:', l8);
</code></pre>
<hr>
<h2>Quickstart: Uzbekistan NDVI</h2>
<pre><code class="language-js">// Region: Uzbekistan boundary (from FAO GAUL 2015)
var gaul = ee.FeatureCollection('FAO/GAUL/2015/level0');
var uzb = gaul.filter(ee.Filter.eq('ADM0_NAME', 'Uzbekistan')).geometry();
Map.centerObject(uzb, 5);

// Sentinel-2 surface reflectance, 2023 growing season
var s2 = ee.ImageCollection('COPERNICUS/S2_SR')
  .filterDate('2023-04-01', '2023-10-01')
  .filterBounds(uzb)
  .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 20))
  .median();

// Compute NDVI = (NIR - Red) / (NIR + Red)
var ndvi = s2.normalizedDifference(['B8', 'B4']).rename('NDVI');

// Visualize NDVI
var ndviVis = {min: 0, max: 1, palette: ['white', 'yellow', 'green']};
Map.addLayer(ndvi, ndviVis, 'NDVI 2023');

// Optional: summarize mean NDVI
var meanNdvi = ndvi.reduceRegion({
  reducer: ee.Reducer.mean(),
  geometry: uzb,
  scale: 1000,
  maxPixels: 1e13
});
print('Mean NDVI (2023, UZB):', meanNdvi);
</code></pre>
<hr>
<h2>Exporting maps and data</h2>
<p><strong>Images:</strong></p>
<pre><code class="language-js">Export.image.toDrive({
  image: ndvi,
  description: 'NDVI_UZB_2023',
  folder: 'gee_exports',
  fileNamePrefix: 'ndvi_uzb_2023',
  scale: 30,
  region: uzb,
  maxPixels: 1e13
});
</code></pre>
<p><strong>Tables:</strong></p>
<pre><code class="language-js">Export.table.toDrive({
  collection: ee.FeatureCollection([ee.Feature(pt, {name: 'Tashkent'})]),
  description: 'Point_Table',
  folder: 'gee_exports',
  fileFormat: 'CSV'
});
</code></pre>
<blockquote>
<p><strong>Tips:</strong></p>
<ul>
<li>
<p>Use <code inline="">scale = 10</code> for Sentinel‑2, <code inline="">scale = 30</code> for Landsat.</p>
</li>
<li>
<p>Reduce your region size if the export task fails.</p>
</li>
<li>
<p>Exports appear under the <strong>Tasks</strong> tab.</p>
</li>
</ul>
</blockquote>
<hr>
<h2>Useful datasets</h2>

Theme | Dataset | ID
-- | -- | --
Optical | Sentinel‑2 SR | COPERNICUS/S2_SR
Optical | Landsat 8 SR | LANDSAT/LC08/C01/T1_SR
Vegetation | MODIS NDVI | MODIS/006/MOD13Q1
Elevation | SRTM 30 m | USGS/SRTMGL1_003
Land Cover | ESA WorldCover 10 m | ESA/WorldCover/v100
Climate | CHIRPS Rainfall | UCSB-CHG/CHIRPS/DAILY


<blockquote>
<p>In the Code Editor, use the <strong>Docs</strong> tab and search for these dataset IDs to see available bands and metadata.</p>
</blockquote>
<hr>
<h2>Tips for the 30 Day Map Challenge</h2>
<ul>
<li>
<p>Start small – one idea per day is enough.</p>
</li>
<li>
<p>Use <code inline="">.median()</code> to remove clouds easily.</p>
</li>
<li>
<p>Add a good color palette for storytelling (e.g., elevation → brown to white).</p>
</li>
<li>
<p>Keep your scripts named by day (e.g., <code inline="">Day05-Water.js</code>).</p>
</li>
<li>
<p>Export maps at both small (preview) and large (poster) resolutions.</p>
</li>
</ul>
<hr>
<h2>Troubleshooting</h2>
<ul>
<li>
<p><strong>Access denied?</strong> Wait for GEE signup approval.</p>
</li>
<li>
<p><strong>Memory limit error?</strong> Reduce your region or scale; use a smaller timeframe.</p>
</li>
<li>
<p><strong>Blank map?</strong> Check visualization parameters and band names.</p>
</li>
<li>
<p><strong>Export stuck?</strong> Ensure your region is valid and file name unique.</p>
</li>
</ul>
<hr>
<h2>Further learning</h2>
<ul>
<li>
<p>Official Guide: <a href="https://developers.google.com/earth-engine">https://developers.google.com/earth-engine</a></p>
</li>
<li>
<p>YouTube Tutorials: search <em>“Google Earth Engine tutorial”</em></p>
</li>
<li>
<p>Awesome Earth Engine Repo: <a href="https://github.com/gee-community/awesome-earth-engine">https://github.com/gee-community/awesome-earth-engine</a></p>
</li>
</ul>
<hr>
<h2>Contributing</h2>
<p>If you have cool examples or map ideas using GEE, feel free to share!<br>
Add your own code snippets for daily challenges (e.g., <em>Rivers</em>, <em>Population</em>, <em>Elevation</em>) in this Wiki page or through a pull request.</p>
<hr>
<p><strong>Filename suggestion:</strong> <code inline="">Using-Google-Earth-Engine-(GEE).md</code></p>
<p>Add this line in your Wiki <code inline="">_Sidebar.md</code> to link it:</p>
<pre><code class="language-md">* [[Using Google Earth Engine (GEE)]]
</code></pre></body></html># Using Google Earth Engine (GEE)

*A beginner-friendly guide for the 30 Day Map Challenge*

> This page is written for newcomers who want to make maps quickly with Google Earth Engine (GEE) for the 30 Day Map Challenge. It covers setup, essential concepts, and copy‑pasteable examples.

---

## Table of contents

1. [[What is GEE?](https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#what-is-gee)](#what-is-gee)
2. [[Set up your GEE account](https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#set-up-your-gee-account)](#set-up-your-gee-account)
3. [[Core concepts in 10 minutes](https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#core-concepts-in-10-minutes)](#core-concepts-in-10-minutes)
4. [[Quickstart: Tashkent “Hello, World”](https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#quickstart-tashkent-hello-world)](#quickstart-tashkent-hello-world)
5. [[Quickstart: Uzbekistan NDVI](https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#quickstart-uzbekistan-ndvi)](#quickstart-uzbekistan-ndvi)
6. [[Exporting maps and data](https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#exporting-maps-and-data)](#exporting-maps-and-data)
7. [[Useful datasets](https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#useful-datasets)](#useful-datasets)
8. [[Tips for the 30 Day Map Challenge](https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#tips-for-the-30-day-map-challenge)](#tips-for-the-30-day-map-challenge)
9. [[Troubleshooting](https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#troubleshooting)](#troubleshooting)
10. [[Further learning](https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#further-learning)](#further-learning)
11. [[Contributing](https://chatgpt.com/c/68f7269b-3684-8324-960b-dbcfb08b91cb#contributing)](#contributing)

---

## What is GEE?

Google Earth Engine (GEE) is a cloud platform with petabytes of geospatial data (satellite imagery, climate, elevation, land cover, more) and server‑side processing. You write code directly in your browser, and GEE runs the heavy computations on Google’s servers.

**Why use it?**

* No need to download massive datasets.
* Free for research and non‑commercial use.
* Great for quick map ideas and daily challenges.

---

## Set up your GEE account

1. Go to [https://earthengine.google.com/](https://earthengine.google.com/) and click **Sign up**. Approval may take a couple of days.
2. Once approved, open the **Code Editor**: [https://code.earthengine.google.com/](https://code.earthengine.google.com/).
3. You’ll see:

   * **Scripts panel** – create and save scripts.
   * **Map panel** – visualize results.
   * **Console** – print and debug outputs.
   * **Inspector** – click anywhere on the map to view pixel values.

> Tip: Press **Run** to execute scripts and watch the results on the map instantly.

---

## Core concepts in 10 minutes

* **ee.Image** – a single raster (e.g., one Landsat scene).
* **ee.ImageCollection** – a group of images (e.g., all Sentinel‑2 scenes in 2023).
* **ee.Geometry / ee.Feature / ee.FeatureCollection** – points, polygons, and vector data.
* **Filtering** – use `.filterDate()` and `.filterBounds()` to select data.
* **Reducers** – summarize or combine data (e.g., `.median()`, `.mean()`).
* **Map.addLayer()** – visualize results.
* **Export** – save your results to Google Drive.

---

## Quickstart: Tashkent “Hello, World”

```js
// Center on Tashkent
var pt = ee.Geometry.Point(69.2401, 41.2995);
Map.centerObject(pt, 9);

// Landsat 8 Surface Reflectance, 2020 median
var l8 = ee.ImageCollection('LANDSAT/LC08/C01/T1_SR')
  .filterDate('2020-01-01', '2020-12-31')
  .filterBounds(pt)
  .median();

// True color visualization
var vis = {bands: ['B4', 'B3', 'B2'], min: 0, max: 3000};
Map.addLayer(l8, vis, 'L8 True Color 2020');

// Print image info to console
print('Landsat image:', l8);
```

---

## Quickstart: Uzbekistan NDVI

```js
// Region: Uzbekistan boundary (from FAO GAUL 2015)
var gaul = ee.FeatureCollection('FAO/GAUL/2015/level0');
var uzb = gaul.filter(ee.Filter.eq('ADM0_NAME', 'Uzbekistan')).geometry();
Map.centerObject(uzb, 5);

// Sentinel-2 surface reflectance, 2023 growing season
var s2 = ee.ImageCollection('COPERNICUS/S2_SR')
  .filterDate('2023-04-01', '2023-10-01')
  .filterBounds(uzb)
  .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 20))
  .median();

// Compute NDVI = (NIR - Red) / (NIR + Red)
var ndvi = s2.normalizedDifference(['B8', 'B4']).rename('NDVI');

// Visualize NDVI
var ndviVis = {min: 0, max: 1, palette: ['white', 'yellow', 'green']};
Map.addLayer(ndvi, ndviVis, 'NDVI 2023');

// Optional: summarize mean NDVI
var meanNdvi = ndvi.reduceRegion({
  reducer: ee.Reducer.mean(),
  geometry: uzb,
  scale: 1000,
  maxPixels: 1e13
});
print('Mean NDVI (2023, UZB):', meanNdvi);
```

---

## Exporting maps and data

**Images:**

```js
Export.image.toDrive({
  image: ndvi,
  description: 'NDVI_UZB_2023',
  folder: 'gee_exports',
  fileNamePrefix: 'ndvi_uzb_2023',
  scale: 30,
  region: uzb,
  maxPixels: 1e13
});
```

**Tables:**

```js
Export.table.toDrive({
  collection: ee.FeatureCollection([ee.Feature(pt, {name: 'Tashkent'})]),
  description: 'Point_Table',
  folder: 'gee_exports',
  fileFormat: 'CSV'
});
```

> **Tips:**
>
> * Use `scale = 10` for Sentinel‑2, `scale = 30` for Landsat.
> * Reduce your region size if the export task fails.
> * Exports appear under the **Tasks** tab.

---

## Useful datasets

| Theme      | Dataset             | ID                       |
| ---------- | ------------------- | ------------------------ |
| Optical    | Sentinel‑2 SR       | `COPERNICUS/S2_SR`       |
| Optical    | Landsat 8 SR        | `LANDSAT/LC08/C01/T1_SR` |
| Vegetation | MODIS NDVI          | `MODIS/006/MOD13Q1`      |
| Elevation  | SRTM 30 m           | `USGS/SRTMGL1_003`       |
| Land Cover | ESA WorldCover 10 m | `ESA/WorldCover/v100`    |
| Climate    | CHIRPS Rainfall     | `UCSB-CHG/CHIRPS/DAILY`  |

> In the Code Editor, use the **Docs** tab and search for these dataset IDs to see available bands and metadata.

---

## Tips for the 30 Day Map Challenge

* Start small – one idea per day is enough.
* Use `.median()` to remove clouds easily.
* Add a good color palette for storytelling (e.g., elevation → brown to white).
* Keep your scripts named by day (e.g., `Day05-Water.js`).
* Export maps at both small (preview) and large (poster) resolutions.

---

## Troubleshooting

* **Access denied?** Wait for GEE signup approval.
* **Memory limit error?** Reduce your region or scale; use a smaller timeframe.
* **Blank map?** Check visualization parameters and band names.
* **Export stuck?** Ensure your region is valid and file name unique.

---

## Further learning

* Official Guide: [https://developers.google.com/earth-engine](https://developers.google.com/earth-engine)
* YouTube Tutorials: search *“Google Earth Engine tutorial”*
* Awesome Earth Engine Repo: [https://github.com/gee-community/awesome-earth-engine](https://github.com/gee-community/awesome-earth-engine)

---

## Contributing

If you have cool examples or map ideas using GEE, feel free to share!
Add your own code snippets for daily challenges (e.g., *Rivers*, *Population*, *Elevation*) in this Wiki page or through a pull request.

---

**Filename suggestion:** `Using-Google-Earth-Engine-(GEE).md`

Add this line in your Wiki `_Sidebar.md` to link it:

```md
* [[Using Google Earth Engine (GEE)]]
```