# 60 GHz indoor radio paths

Explore **10,609 components at 45 receiver positions** in Kampusareena, Tampere University, Finland.

[Download the offline 3D viewer](https://github.com/BaiLiping/60GHz_Indoor_Data/raw/refs/heads/main/visualizations/index.html) · [All 45 positions in PDF](visualizations/frames.pdf) · [Frame index](frame_mapping.csv) · [Survey coordinates](survey.csv)

Open the downloaded HTML file in a browser. **Orange arrows leave the base station (BS / TX)** and **turquoise arrows enter the receiver (UE / RX)**. Select either ray, a delay point or a table row to highlight both sides of that component. Use **Pair only** to isolate it. Drag to orbit, use **Pan** to move, and zoom with the wheel or a pinch. The upper right controls fit the rays, switch to an overhead view or reset the camera.

The surveyed floor plan is flat. **Split levels** separates the two sets of horizontal rays for readability. Turn it off to use a common plane. The vertical offsets have no physical meaning. Each ray spans the full calibrated path length. Endpoints show range along a bearing. The separate interaction view shows possible direct and single-bounce paths.

## Compare path sources

Use **Path source** at the top of the viewer to switch sources at the same receiver position. **Survey components** keeps the original four selections. Choose **IEEE · 99.9%** to inspect the published paths directly, or select an I/Q run to compare its results with the published values. **Frame CSV** exports the current selection.

| Path source | Rows over 45 positions | Origin |
| --- | ---: | --- |
| [IEEE · 99%](path_sets/ieee-p99.csv) | 267 | Published measurements |
| [IEEE · 99.9%](path_sets/ieee-p99.9.csv) | 362 | Published measurements |
| [IEEE · 99.99%](path_sets/ieee-p99.99.csv) | 362 | Published measurements |
| [I/Q · MATLAB strongest beam](path_sets/iq-strongest.csv) | 45 | One coarse result per sweep using the supplied example |
| [I/Q · 99.9% multipath](path_sets/iq-peaks.csv) | 152 | Independent run from the original recordings |

These are separate views of the same recordings. They do not increase the survey component count. The [path tables and processing notes](path_sets/) describe the differences. For a bearing check, switch between **Arrivals** and **Departures**. The caption gives the selected direction in map coordinates.

## What is included

| Viewer selection | Rows across 45 frames | Description |
| --- | ---: | --- |
| All rows | 10,609 | All original and additional components, with no display cutoff |
| Below −40 dB | 8,125 | Rows weaker than −40 dB relative to the strongest component in that frame |
| Paths | 565 | Original representative paths |
| Extra peaks | 1,171 | Additional candidate peaks from a wider search of the same recordings |

The last three selections are subsets of **All rows**. A weak component may be a sidelobe, a split peak, a delay-wrapped value or noise. A row is not a confirmed physical reflector. Long delays use a compressed axis in the profile by default. **Linear axis** restores a uniform scale. Within **Survey components**, the IEEE comparison uses the original representative paths only.

![Survey delay and gain across 45 positions](visualizations/overview.png)

## Radio setup

The campaign used two Sivers EVK06002 units with a shared clock, a 60 GHz carrier and 400 MHz nominal bandwidth. The two sides swept 31,752 beam pairs per position. The receiver stayed stationary during each sweep. No elevation was recorded.

| | Base station (TX) | Receiver (RX) |
| --- | --- | --- |
| Map coordinates | Fixed at (2.25, 2.50) m | 45 surveyed locations |
| Orientation | −90° | 0° |
| Mechanical pointings | 2 | 4 |
| Beams per pointing | 63 | 63 |
| Total beams | 126 | 252 |
| Horizontal field of view | 180° | 360° |
| 3 dB beamwidth | 8.6° | 12.8° |

## Data layout

Frame 000 corresponds to position 1 and frame 044 to position 45. Position numbers define the order. The recordings span two days and local clock times do not provide motion intervals.

Each frame has two NumPy archives with aligned arrays. The original 3,892 rows in `parameters.npz` are unchanged. The supplementary 6,717 rows are in `additional.npz`. To reproduce the viewer order, concatenate the common fields from the original file and then the additional file. Frame CSV exports include the file name and zero-based row within it.

| Common field | Meaning |
| --- | --- |
| delay_s, path_length_m | Calibrated propagation delay in seconds and equivalent path length in metres |
| rx_azimuth_rad, tx_azimuth_rad | Local arrival and departure azimuths in radians, positive counterclockwise |
| alpha_carrier | Complex gain relative to the reference waveform. Phase across switched beams is not coherent |

In the original file, **canonical_measurement_row** identifies the representative paths. In the additional file, **additional_path_row** identifies extra peaks. Nonnegative values give the zero-based path index in the corresponding subset. A value of −1 means the component is outside that subset.

The original file also includes **rx_row_column_cosines** and **tx_row_column_cosines**, the horizontal projections (0, sin azimuth), with **rx_direction_valid** and **tx_direction_valid** flags. Use the azimuth fields to distinguish front and rear arrivals. File checksums are listed in [SHA256SUMS](SHA256SUMS).

## Source and attribution

This collection adapts recordings, survey coordinates, floor geometry and reference
measurements from Elizaveta Rastorgueva-Foi, Ossi Kaltiokallio, Yu Ge, Matias
Turunen, Jukka Talvitie, Bo Tan, Musa Furkan Keskin, Henk Wymeersch and Mikko
Valkama, [Millimeter-Wave Radio SLAM: 60 GHz Indoor Sensing Dataset](https://doi.org/10.21227/xskh-dk87),
IEEE DataPort, 2024, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Changes include derived path measurements, frame organization, unit conversions,
plots and an interactive presentation. The IEEE p99.9 paths are separately
marked for comparison. Original I/Q recordings are available from the source.
