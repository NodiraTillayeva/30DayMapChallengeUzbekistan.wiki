<html>
<body>
<!--StartFragment--><h1 data-start="258" data-end="303">🗺️ Interactive Maps with Python &amp; Folium</h1>
<p data-start="304" data-end="363"><em data-start="304" data-end="361">A beginner-friendly notebook for the #30DayMapChallenge</em></p>

https://colab.research.google.com/drive/10RhjL552ycJHRccc8QVG913dNjexIJ98?usp=sharing

<hr data-start="365" data-end="368">
<h2 data-start="370" data-end="393">🎯 What You’ll Learn</h2>
<ul data-start="394" data-end="559">
<li data-start="394" data-end="421">
<p data-start="396" data-end="421">Create interactive maps</p>
</li>
<li data-start="422" data-end="450">
<p data-start="424" data-end="450">Add markers and tooltips</p>
</li>
<li data-start="451" data-end="479">
<p data-start="453" data-end="479">Load data from CSV files</p>
</li>
<li data-start="480" data-end="523">
<p data-start="482" data-end="523">Color regions by data (choropleth maps)</p>
</li>
<li data-start="524" data-end="559">
<p data-start="526" data-end="559">Save and share your own web map</p>
</li>
</ul>
<hr data-start="561" data-end="564">
<h2 data-start="566" data-end="586">🧰 Step 1 – Setup</h2>
<p data-start="587" data-end="607">Run this cell first:</p>
<pre class="overflow-visible!" data-start="608" data-end="646"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>!pip install folium pandas
</span></span></code></div></div></pre>
<hr data-start="648" data-end="651">
<h2 data-start="653" data-end="689">🌍 Step 2 – Create Your First Map</h2>
<pre class="overflow-visible!" data-start="690" data-end="778"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">import</span></span><span> folium
m = folium.Map(location=[</span><span><span class="hljs-number">41.3111</span></span><span>, </span><span><span class="hljs-number">69.2797</span></span><span>], zoom_start=</span><span><span class="hljs-number">12</span></span><span>)
m
</span></span></code></div></div></pre>
<p data-start="779" data-end="832">✅ You’ll see an interactive map centered on Tashkent.</p>
<hr data-start="834" data-end="837">
<h2 data-start="839" data-end="866">📍 Step 3 – Add a Marker</h2>
<pre class="overflow-visible!" data-start="867" data-end="989"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>folium.Marker(
    [</span><span><span class="hljs-number">41.3275</span></span><span>, </span><span><span class="hljs-number">69.2817</span></span><span>],
    popup=</span><span><span class="hljs-string">"Chorsu Bazaar"</span></span><span>,
    tooltip=</span><span><span class="hljs-string">"Click for info"</span></span><span>
).add_to(m)
m
</span></span></code></div></div></pre>
<hr data-start="991" data-end="994">
<h2 data-start="996" data-end="1027">🎨 Step 4 – Change Map Style</h2>
<pre class="overflow-visible!" data-start="1028" data-end="1121"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>m = folium.Map(location=[</span><span><span class="hljs-number">41.3</span></span><span>, </span><span><span class="hljs-number">69.28</span></span><span>], zoom_start=</span><span><span class="hljs-number">12</span></span><span>, tiles=</span><span><span class="hljs-string">'Stamen Terrain'</span></span><span>)
m
</span></span></code></div></div></pre>
<p data-start="1122" data-end="1194">🗺️ Try also: <code data-start="1136" data-end="1153">'OpenStreetMap'</code>, <code data-start="1155" data-end="1175">'CartoDB positron'</code>, <code data-start="1177" data-end="1193">'Stamen Toner'</code>.</p>
<hr data-start="1196" data-end="1199">
<h2 data-start="1201" data-end="1246">📂 Step 5 – Create a CSV File of Locations</h2>
<pre class="overflow-visible!" data-start="1247" data-end="1795"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">import</span></span><span> pandas </span><span><span class="hljs-keyword">as</span></span><span> pd

data = {
  </span><span><span class="hljs-string">"name"</span></span><span>: [
    </span><span><span class="hljs-string">"Chorsu Bazaar"</span></span><span>, </span><span><span class="hljs-string">"Amir Timur Square"</span></span><span>, </span><span><span class="hljs-string">"Tashkent Tower"</span></span><span>,
    </span><span><span class="hljs-string">"Minor Mosque"</span></span><span>, </span><span><span class="hljs-string">"Magic City Park"</span></span><span>, </span><span><span class="hljs-string">"Broadway Street"</span></span><span>,
    </span><span><span class="hljs-string">"Botanical Garden"</span></span><span>, </span><span><span class="hljs-string">"Eco Park"</span></span><span>, </span><span><span class="hljs-string">"Alisher Navoi Theatre"</span></span><span>, </span><span><span class="hljs-string">"National Museum of Uzbekistan"</span></span><span>
  ],
  </span><span><span class="hljs-string">"lat"</span></span><span>: [</span><span><span class="hljs-number">41.3275</span></span><span>, </span><span><span class="hljs-number">41.3111</span></span><span>, </span><span><span class="hljs-number">41.3386</span></span><span>, </span><span><span class="hljs-number">41.3365</span></span><span>, </span><span><span class="hljs-number">41.3053</span></span><span>, </span><span><span class="hljs-number">41.3132</span></span><span>, </span><span><span class="hljs-number">41.3489</span></span><span>, </span><span><span class="hljs-number">41.3041</span></span><span>, </span><span><span class="hljs-number">41.3148</span></span><span>, </span><span><span class="hljs-number">41.3120</span></span><span>],
  </span><span><span class="hljs-string">"lon"</span></span><span>: [</span><span><span class="hljs-number">69.2817</span></span><span>, </span><span><span class="hljs-number">69.2797</span></span><span>, </span><span><span class="hljs-number">69.3342</span></span><span>, </span><span><span class="hljs-number">69.2745</span></span><span>, </span><span><span class="hljs-number">69.2764</span></span><span>, </span><span><span class="hljs-number">69.2827</span></span><span>, </span><span><span class="hljs-number">69.3322</span></span><span>, </span><span><span class="hljs-number">69.2524</span></span><span>, </span><span><span class="hljs-number">69.2794</span></span><span>, </span><span><span class="hljs-number">69.2640</span></span><span>]
}
df = pd.DataFrame(data)
df.to_csv(</span><span><span class="hljs-string">"locations.csv"</span></span><span>, index=</span><span><span class="hljs-literal">False</span></span><span>)
df.head()
</span></span></code></div></div></pre>
<p data-start="1797" data-end="1816"><strong data-start="1797" data-end="1816">Output preview:</strong></p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
name | lat | lon
-- | -- | --
Chorsu Bazaar | 41.3275 | 69.2817
Amir Timur Square | 41.3111 | 69.2797
… | … | …

</div></div>
<hr data-start="2832" data-end="2835">
<h2 data-start="2837" data-end="2875">🌍 Step 8 – Create a Simple GeoJSON</h2>
<pre class="overflow-visible!" data-start="2876" data-end="3541"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">import</span></span><span> json
uzbek_regions = {
 </span><span><span class="hljs-string">"type"</span></span><span>: </span><span><span class="hljs-string">"FeatureCollection"</span></span><span>,
 </span><span><span class="hljs-string">"features"</span></span><span>: [
  {</span><span><span class="hljs-string">"type"</span></span><span>:</span><span><span class="hljs-string">"Feature"</span></span><span>,</span><span><span class="hljs-string">"properties"</span></span><span>:{</span><span><span class="hljs-string">"name"</span></span><span>:</span><span><span class="hljs-string">"Tashkent"</span></span><span>},
  </span><span><span class="hljs-string">"geometry"</span></span><span>:{</span><span><span class="hljs-string">"type"</span></span><span>:</span><span><span class="hljs-string">"Polygon"</span></span><span>,</span><span><span class="hljs-string">"coordinates"</span></span><span>:[[[</span><span><span class="hljs-number">69.0</span></span><span>,</span><span><span class="hljs-number">41.0</span></span><span>],[</span><span><span class="hljs-number">69.8</span></span><span>,</span><span><span class="hljs-number">41.0</span></span><span>],[</span><span><span class="hljs-number">69.8</span></span><span>,</span><span><span class="hljs-number">41.4</span></span><span>],[</span><span><span class="hljs-number">69.0</span></span><span>,</span><span><span class="hljs-number">41.4</span></span><span>],[</span><span><span class="hljs-number">69.0</span></span><span>,</span><span><span class="hljs-number">41.0</span></span><span>]]]}},
  {</span><span><span class="hljs-string">"type"</span></span><span>:</span><span><span class="hljs-string">"Feature"</span></span><span>,</span><span><span class="hljs-string">"properties"</span></span><span>:{</span><span><span class="hljs-string">"name"</span></span><span>:</span><span><span class="hljs-string">"Samarkand"</span></span><span>},
  </span><span><span class="hljs-string">"geometry"</span></span><span>:{</span><span><span class="hljs-string">"type"</span></span><span>:</span><span><span class="hljs-string">"Polygon"</span></span><span>,</span><span><span class="hljs-string">"coordinates"</span></span><span>:[[[</span><span><span class="hljs-number">66.7</span></span><span>,</span><span><span class="hljs-number">39.4</span></span><span>],[</span><span><span class="hljs-number">67.3</span></span><span>,</span><span><span class="hljs-number">39.4</span></span><span>],[</span><span><span class="hljs-number">67.3</span></span><span>,</span><span><span class="hljs-number">39.9</span></span><span>],[</span><span><span class="hljs-number">66.7</span></span><span>,</span><span><span class="hljs-number">39.9</span></span><span>],[</span><span><span class="hljs-number">66.7</span></span><span>,</span><span><span class="hljs-number">39.4</span></span><span>]]]}},
  {</span><span><span class="hljs-string">"type"</span></span><span>:</span><span><span class="hljs-string">"Feature"</span></span><span>,</span><span><span class="hljs-string">"properties"</span></span><span>:{</span><span><span class="hljs-string">"name"</span></span><span>:</span><span><span class="hljs-string">"Fergana"</span></span><span>},
  </span><span><span class="hljs-string">"geometry"</span></span><span>:{</span><span><span class="hljs-string">"type"</span></span><span>:</span><span><span class="hljs-string">"Polygon"</span></span><span>,</span><span><span class="hljs-string">"coordinates"</span></span><span>:[[[</span><span><span class="hljs-number">71.4</span></span><span>,</span><span><span class="hljs-number">40.2</span></span><span>],[</span><span><span class="hljs-number">72.1</span></span><span>,</span><span><span class="hljs-number">40.2</span></span><span>],[</span><span><span class="hljs-number">72.1</span></span><span>,</span><span><span class="hljs-number">40.6</span></span><span>],[</span><span><span class="hljs-number">71.4</span></span><span>,</span><span><span class="hljs-number">40.6</span></span><span>],[</span><span><span class="hljs-number">71.4</span></span><span>,</span><span><span class="hljs-number">40.2</span></span><span>]]]}}
  ]
}
</span><span><span class="hljs-keyword">with</span></span><span> </span><span><span class="hljs-built_in">open</span></span><span>(</span><span><span class="hljs-string">"uzbek_regions.geojson"</span></span><span>,</span><span><span class="hljs-string">"w"</span></span><span>) </span><span><span class="hljs-keyword">as</span></span><span> f:
  json.dump(uzbek_regions,f)
</span></span></code></div></div></pre>
<p data-start="3543" data-end="3563"><strong data-start="3543" data-end="3563">Excerpt preview:</strong></p>
<pre class="overflow-visible!" data-start="3564" data-end="3797"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
 </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"FeatureCollection"</span></span><span><span class="hljs-punctuation">,</span></span><span>
 </span><span><span class="hljs-attr">"features"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
  </span><span><span class="hljs-punctuation">{</span></span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span><span class="hljs-string">"Feature"</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"properties"</span></span><span><span class="hljs-punctuation">:</span></span><span><span class="hljs-punctuation">{</span></span><span><span class="hljs-attr">"name"</span></span><span><span class="hljs-punctuation">:</span></span><span><span class="hljs-string">"Tashkent"</span></span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"geometry"</span></span><span><span class="hljs-punctuation">:</span></span><span><span class="hljs-punctuation">{</span></span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span><span class="hljs-string">"Polygon"</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"coordinates"</span></span><span><span class="hljs-punctuation">:</span></span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-number">69.0</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-number">41.0</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-number">69.8</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-number">41.0</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-number">69.8</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-number">41.4</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-number">69.0</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-number">41.4</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-number">69.0</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-number">41.0</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
  …
 </span><span><span class="hljs-punctuation">]</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3799" data-end="3802">
<h2 data-start="3804" data-end="3833">🗾 Step 9 – Choropleth Map</h2>
<pre class="overflow-visible!" data-start="3834" data-end="4209"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>data = pd.read_csv(</span><span><span class="hljs-string">"uzbek_regions_population.csv"</span></span><span>)
m = folium.Map(location=[</span><span><span class="hljs-number">41.3</span></span><span>, </span><span><span class="hljs-number">69.3</span></span><span>], zoom_start=</span><span><span class="hljs-number">6</span></span><span>)

folium.Choropleth(
 geo_data=</span><span><span class="hljs-string">"uzbek_regions.geojson"</span></span><span>,
 data=data,
 columns=[</span><span><span class="hljs-string">"region"</span></span><span>,</span><span><span class="hljs-string">"population"</span></span><span>],
 key_on=</span><span><span class="hljs-string">"feature.properties.name"</span></span><span>,
 fill_color=</span><span><span class="hljs-string">"YlOrRd"</span></span><span>,
 fill_opacity=</span><span><span class="hljs-number">0.7</span></span><span>,
 line_opacity=</span><span><span class="hljs-number">0.2</span></span><span>,
 legend_name=</span><span><span class="hljs-string">"Population by Region (Uzbekistan)"</span></span><span>
).add_to(m)
m
</span></span></code></div></div></pre>
<hr data-start="4211" data-end="4214">
<h2 data-start="4216" data-end="4243">🔥 Step 10 – Add Plugins</h2>
<pre class="overflow-visible!" data-start="4244" data-end="4400"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">from</span></span><span> folium.plugins </span><span><span class="hljs-keyword">import</span></span><span> MiniMap, HeatMap, MarkerCluster

MiniMap().add_to(m)
MarkerCluster(data[[</span><span><span class="hljs-string">"lat"</span></span><span>,</span><span><span class="hljs-string">"lon"</span></span><span>]].values.tolist()).add_to(m)
m
</span></span></code></div></div></pre>
<hr data-start="4402" data-end="4405">
<h2 data-start="4407" data-end="4436">💾 Step 11 – Save Your Map</h2>
<pre class="overflow-visible!" data-start="4437" data-end="4491"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>m.save(</span><span><span class="hljs-string">"uzbekistan_population_map.html"</span></span><span>)
</span></span></code></div></div></pre>
<p data-start="4492" data-end="4557">Open or share the HTML file — your interactive map works offline!</p>
<hr data-start="4559" data-end="4562">
<h2 data-start="4564" data-end="4580">🎉 Conclusion</h2>
<p data-start="4581" data-end="4596">You’ve created:</p>
<ul data-start="4597" data-end="4692">
<li data-start="4597" data-end="4625">
<p data-start="4599" data-end="4625">A custom interactive map</p>
</li>
<li data-start="4626" data-end="4658">
<p data-start="4628" data-end="4658">Marker and choropleth layers</p>
</li>
<li data-start="4659" data-end="4692">
<p data-start="4661" data-end="4692">Your own GeoJSON and CSV data</p>
</li>
</ul>
<p data-start="4694" data-end="4786">Now you can explore your own datasets and make your own maps for the <strong data-start="4763" data-end="4785">#30DayMapChallenge</strong>!</p>
https://python-visualization.github.io/folium/latest/getting_started.html
<!--EndFragment-->
</body>
</html>