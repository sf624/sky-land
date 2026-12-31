# sky-land

The fine colour, elevation and land cover grids used by [Sky](https://github.com/sf624/sky).
Each published folder is immutable. A new build gets a new folder.

## Ground colour and water

- Level 2 of the tiles: about 0.46 km a texel.
- 1831 tiles of 1112 x 1112 texels, as WebP at quality 90.
- RGB is the colour of the ground and of the water. Alpha is the share of land.
- Made with `tools/make-land-tiles.py` of that repository.
- A tile is at `v1/2/X_Y.webp`. `v1/tiles.json` is the index, for reference.

## Surface elevation

The 570 lossless WebP tiles in `relief-v1/4/` cover the world at
30 arc seconds per sample. A tile spans 9° by 9°. Its 1080 by 1080 cells
have a border of 16 samples on each side. The first tile starts at
180° W, 90° N. In `X_Y.webp`, X increases eastwards and Y southwards.
Both start at zero. Missing tiles have zero height throughout their
padded area.

Decode each grey value with the sRGB transfer function and multiply
the linear result by 9,000 to get metres. Interpolate the heights
after decoding. The matching index is the second entry of `relief`
in Sky's `land/tiles.json`. The generator is `tools/make-relief.py` in
the same project. Its `--base` for this release is
`https://sf624.github.io/sky-land/relief-v1/`.

### Elevation source and terms

NOAA National Centers for Environmental Information. 2022. ETOPO 2022 15
Arc-Second Global Relief Model. NOAA National Centers for Environmental
Information. <https://doi.org/10.25921/fd45-gt74>. Accessed 2026-12-31.

MacFerrin, M., Amante, C., Carignan, K., Love, M., and Lim, E. (2025).
The Earth Topography 2022 (ETOPO 2022) global DEM dataset. Earth System
Science Data, 17, 1835–1849. <https://doi.org/10.5194/essd-17-1835-2025>.

Sky uses the [30 arc-second Ice Surface GeoTIFF](https://www.ngdc.noaa.gov/mgg/global/relief/ETOPO2022/data/30s/30s_surface_elev_gtif/ETOPO_2022_v1_30s_N90W180_surface.tif)
that NOAA derived from the 15 arc-second grid. Sky clips negative heights
to zero, averages cells for the coarse grid and quantizes both grids to
eight bits. The [NOAA metadata](https://www.ncei.noaa.gov/access/metadata/landing-page/bin/iso?id=gov.noaa.ngdc.mgg.dem%3Aetopo_2022)
dedicates NOAA's rights worldwide under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
For visualization only. Do not use for navigation.

## Shorelines, fields and settlements

The 5,162 lossless WebP tiles in `cover-v1/5/` keep the water mask
of the Copernicus 2017 land cover map at its native spacing of 1/1008°.
A cell is about 110 m from north to south. The classes describe land
use. They do not locate individual buildings or streets.

- The origin and the X and Y directions match the elevation grid.
  A tile spans 2° by 2°. There are 2,016 cells on each axis and a
  border of 16 cells on each side, sampled at their centres. The source
  spans 80° N to 60° S. There are no tiles beyond it.
- Each 1,024 by 1,024 image stores one byte per 2 by 2 block. Read
  the red channel without a colour conversion. The low four bits
  mark water (classes 80 and 200), from bit 0 at the northwest corner
  to bit 3 at the southeast corner, row by row.
- The high four bits store `u * (11 - u) / 2 + c`, where `u` counts
  built-up cells (50) and `c` counts cropland (40). Code 14 with any
  water bit set marks a block containing sea. In that case the counts
  are omitted. With no water, 14 means four built-up cells.
- Code 15 and absent tiles leave the existing map in place. This
  includes blocks with missing data and open sea away from the shore,
  where the coarser map may show an island from Natural Earth.

The `cover` entry of Sky's `land/tiles.json` lists the tiles.
Rebuild with Sky's `tools/make-cover.py` and
`--base https://sf624.github.io/sky-land/cover-v1/`. The input is the
same [CC BY 4.0 map](https://doi.org/10.5281/zenodo.3518036) as the
alpha channel of the colour tiles. See the Copernicus credit below.

## Water in and around Japan

The 2,096 lossless WebP tiles in `water-v1/6/` describe water and
land at 1/12000° intervals. At 35° N a sample spans about 7.6 m from
west to east and 9.2 m from north to south. Coverage is limited to
parts of 22 source sheets. Some islands and small waterways are missing.
The map describes persistent water in 2021. It cannot follow the tide
or distinguish every bridge, shadow or recent change to a harbour.

- The origin and directions match level 5. Tile `X_Y.webp` begins
  at longitude `X/6 - 180` and latitude `90 - Y/6`. It has 2,000
  cells per side plus a border of 24 cells on each edge. Adjacent
  sheets supply the border where available.
- Read the 2,048 × 2,048 images as data. Red is 255 for permanent
  water (class 80), green is 255 for any classified cell. All other
  channels and values are zero. After filtering, divide red by green
  where green is positive. This keeps missing samples out of the mean.
- Only tiles containing both water and land are present, including
  their borders. With no tile or no classification, use the coarser map.

Sky's `tools/make-water.py` extracts these two masks from the Map layer
of the [source GeoTIFFs](https://registry.opendata.aws/esa-worldcover-vito/).
Its `tools/worldcover-2021.sha256` lists the inputs. Rebuild with
`--base https://sf624.github.io/sky-land/water-v1/`. The `water` entry
of Sky's `land/tiles.json` lists the output tiles.

© ESA WorldCover project 2021 / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium

Zanaga, D., Van De Kerchove, R., Daems, D., De Keersmaecker, W.,
Brockmann, C., Kirches, G., Wevers, J., Cartus, O., Santoro, M.,
Fritz, S., Lesiv, M., Herold, M., Tsendbazar, N.E., Xu, P., Ramoino, F.,
Arino, O., 2022. [ESA WorldCover 10 m 2021 v200](https://doi.org/10.5281/zenodo.7254221).
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
[Source and terms](https://esa-worldcover.org/en/data-access).

## Colour and land cover sources and terms

The colour tiles in `v1/2/` are derived from the sources below. Their
alpha channel contains modified Copernicus Service information (CC BY 4.0).
Keep that notice and the credits when redistributing the colour or land cover tiles.

#### Blue Marble: Next Generation

NASA's images are not subject to copyright in the United States; the
collection asks for a credit. From NASA's guidelines for its images and
media (https://www.nasa.gov/nasa-brand-center/images-and-media/, read
2026-12-02): NASA content "generally are not subject to copyright in the
United States", and "NASA should be acknowledged as the source of the
material". The use here is factual and implies no endorsement by NASA; no
NASA insignia or logo is used. From the collection's page
(https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/):

```text
Anyone using or republishing Blue Marble: Next Generation please credit
"NASA Earth Observatory."
Blue Marble: Next Generation was produced by Reto Stöckli, NASA Earth
Observatory
```

Credit: NASA Earth Observatory (Reto Stöckli). Processing
(`tools/make-land-tiles.py`): the land mask is the share of land of each
pixel from Copernicus's Land Cover map and Natural Earth (below), and ice
in the image (the ice shelves); on the land within 2 pixels of water or
of the colour of water, the colour is that of the land further in; on the
water, the image's own flat open sea is kept as that flat colour, and its
measured water as its colour where that is a colour of its own (brown,
green, tea-black, turquoise; mixed into the flat colour where it meets the
open sea, and filled from the water further out within 2 pixels of land and
where the image shows it in the colour of the land round it),
else as the flat colour; a pixel's colour is the mean of its land's and its
water's by the share of land; the image is cut into tiles of three levels
(the source's, and its means over 4 x 4 and 20 x 20 pixels), each
re-encoded as WebP (lossy colour at quality 90, lossless alpha).

#### Copernicus Global Land Service: Land Cover 100 m

The record (https://zenodo.org/records/3518036, read 2026-12-03) gives its
licence as "Creative Commons Attribution 4.0 International"
(https://creativecommons.org/licenses/by/4.0/). The product's user manual
(Copernicus Global Land Operations, CGLOPS1_PUM_LC100m-V3, issue I3.4,
31 March 2021, doi:10.5281/zenodo.3606295, section 3.5) asks:

```text
Where the user has adapted or modified the products, the statement should
be: Contains modified Copernicus Service information [Year]
```

Contains modified Copernicus Service information 2020.

The land cover year is 2017. The source GeoTIFF gives 2020 as the
copyright year. Generated using European Union's Copernicus Land
Monitoring Service information ([source](https://doi.org/10.5281/zenodo.3518036)).

The product was generated by the Global component of the Land Service of
Copernicus, the Earth Observation programme of the European Commission. The
research leading to the current version of the product has received funding
from various European Commission Research and Technical Development
programs. The product is based on PROBA-V data provided by Belgian Science
Policy Office (BELSPO) and distributed by VITO.

Buchhorn, M.; Smets, B.; Bertels, L.; De Roo, B.; Lesiv, M.;
Tsendbazar, N.-E.; Herold, M.; Fritz, S. (2020). Copernicus Global Land
Service: Land Cover 100m: collection 3: epoch 2017: Globe (Version V3.0.1)
[Data set]. Zenodo. doi:10.5281/zenodo.3518036.

Processing (`tools/make-land-tiles.py`): of the discrete classification
(1/1008 degree, 80 N to 60 S), the classes permanent water bodies (80) and
open sea (200) are water, no data (0) is left to Natural Earth, every other
class is land; the share of land of each pixel of Blue Marble's grid (4.2 x
4.2 cells) is taken by area. The colour tiles store that share as alpha.
The separate land cover tiles preserve the water mask and combine
the cropland and settlement counts as described above.

#### Natural Earth

From the terms of use of Natural Earth
(https://www.naturalearthdata.com/about/terms-of-use/, read 2026-12-02):

```text
All versions of Natural Earth raster + vector map data found on this website
are in the public domain. You may use the maps in any manner, including
modifying the content and design, electronic dissemination, and offset
printing. The primary authors, Tom Patterson and Nathaniel Vaughn Kelso, and
all other contributors renounce all financial claim to the maps and invites
you to use them for personal, educational, and commercial purposes.
```

Made with Natural Earth. Free vector and raster map data @
naturalearthdata.com. Processing (`tools/make-land-tiles.py`): the polygons
of land, less those of lakes, drawn at 720 cells a degree and counted over
3 x 3 cells a pixel of Blue Marble's grid; used, as a share of land of
each pixel, where the Land Cover map has no land (see above): on the
islands it leaves out, where it has no data, and north of 78.25 N and south
of 60 S (mixed with it over the last 0.25 degree inside those lines), less
what Blue Marble shows as its own flat open sea, and less the islands of
which Blue Marble shows no colour of land at all.
