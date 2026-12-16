# 60 GHz indoor radio paths

45 stationary receiver positions in Kampusareena, Tampere University, Finland.
The dataset contains 565 representative paths and 3,892 components.

[Interactive viewer](visualizations/index.html) · [All 45 positions in PDF](visualizations/frames.pdf) · [Frame index](frame_mapping.csv) · [Survey coordinates](survey.csv)

Download the viewer and open it locally in a browser. It works offline and includes
the floor plan, arrival and departure bearings, beam power, delay profiles and
a CSV download for each position. The interaction view shows geometric hypotheses.
The floor plan and the IEEE reference overlay provide context.

![Path delays and counts across the survey](visualizations/overview.png)

## Data layout

Frame 000 corresponds to position 1 and frame 044 to position 45.
Position numbers define the order. The recordings span two days and local clock
times do not provide motion intervals.

Each `frames/frame_NNN/parameters.npz` contains aligned NumPy arrays.
Use rows with `canonical_measurement_row >= 0` for the representative paths.

| Field | Meaning |
| --- | --- |
| `delay_s`, `path_length_m` | Calibrated propagation delay in seconds and equivalent path length in metres |
| `rx_azimuth_rad`, `tx_azimuth_rad` | Local arrival and departure azimuths in radians, positive counterclockwise |
| `alpha_carrier` | Complex gain relative to the reference waveform. Phase across switched beams is not coherent |
| `rx_row_column_cosines`, `tx_row_column_cosines` | Horizontal projections in the order (0, sin azimuth) |
| `rx_direction_valid`, `tx_direction_valid` | Validity flags for the horizontal projections |
| `canonical_measurement_row` | Zero-based path index within this frame, or −1 for an additional component |

Use the azimuth fields to distinguish front and rear arrivals. Elevation is
unavailable. The transmitter points at −90° in map coordinates, and the
receiver points at 0°. The full component set includes weak and delay-wrapped
values. File checksums are listed in [SHA256SUMS](SHA256SUMS).

## Source and attribution

This collection adapts recordings, survey coordinates, floor geometry and reference
measurements from Elizaveta Rastorgueva-Foi, Ossi Kaltiokallio, Yu Ge, Matias
Turunen, Jukka Talvitie, Bo Tan, Musa Furkan Keskin, Henk Wymeersch and Mikko
Valkama, [Millimeter-Wave Radio SLAM: 60 GHz Indoor Sensing Dataset](https://doi.org/10.21227/xskh-dk87),
IEEE DataPort, 2024, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Changes include derived path measurements, frame organization, unit conversions,
plots and an interactive presentation. The IEEE p99.9 paths are separately
marked for comparison. Original I/Q recordings are available from the source.
