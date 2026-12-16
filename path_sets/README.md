# Path sources at the 45 survey positions

Each table covers frames 0 through 44 in survey order. The [offline viewer](../visualizations/index.html) embeds the same rows. The **Path source** menu changes the rays, interaction hypotheses, selected measurements, delay profile, all-frame view and CSV export. The beam-power background always shows the measured sweep.

## Published tables

The [99%](ieee-p99.csv), [99.9%](ieee-p99.9.csv) and [99.99%](ieee-p99.99.csv) tables come from the corresponding MATLAB files in `TAU_postprocessed_measurements.zip`. Each percentage refers to the power ratio in the original study. The last two tables have equal counts but differ at 11 positions. The CSVs retain the original ordering, angles, delays and linear power values. Path length is delay times 299,792,458 m/s.

## Runs from the recordings

**[MATLAB strongest beam](iq-strongest.csv)** follows the supplied `load_measurements_IQ_example.m`. At each position, the beam pair with the highest mean squared magnitude across the 6,305 samples is chosen from the 126 × 252 grid. The example applies frequency correction and finds the peak of the correlation with the known PRS waveform. This gives one coarse path even when a reflection is strongest.

The table preserves the example's one-based peak sample convention. One sample corresponds to about 0.610 m at 491.52 MHz. Positions 16 and 39 use PRS ID 62 at the sequence wrap, confirmed by a full search of the 63 IDs. The position 42 result matches the supplied example at −7.3° departure, 81.3° arrival and 7.146 m path length.

**[I/Q multipath](iq-peaks.csv)** is a separate 99.9% run following [Section III of the original study](https://arxiv.org/abs/2312.13741). The release supplies the published tables and a single-beam example. The full multipath implementation is not part of that example. The independent run uses the measured beam-pair power map, a cutoff of 1.1 times its median, complete-link clustering with 8.6° and 12.8° angular scales, a local power-weighted quadratic fit, and frequency-domain delay refinement within one sample of the coarse lag. These choices give 152 paths. Of those, 146 match the 362 published 99.9% paths under the tolerances below. The published table remains the reference for reproducing the released measurements.

## Reading the CSVs

- `frame_index` and `row` start at zero. `position` starts at one. Rows are local to each frame and source.
- `tx_azimuth_deg` and `rx_azimuth_deg` are local angles. Add −90° at TX and 0° at RX for map bearings, then wrap to [−180°, 180°). The arrival bearing points back toward the source.
- `delay_s` and `path_length_m` are calibrated propagation time and path length. `power` retains the published value. `beam_power_mw` is the beam-pair power for the two I/Q runs. The viewer shows relative power in dB using the maximum within each frame and source.
- The I/Q tables use one-based MATLAB beam indices and zero-based PRS IDs. The multipath table uses a zero-based lag plus the fractional refinement.
- `ieee_p999_index` links to the zero-based row in the published 99.9% table. A value of −1 means unmatched. The one-to-one assignment uses gates of 1 m in path length, 4.3° in departure and 6.4° in arrival. It minimizes squared differences scaled by those tolerances. Matches describe proximity in measurement space and do not establish reflector identity.

The recordings, scripts and reference tables are from Rastorgueva-Foi et al., [IEEE DataPort, 2024](https://doi.org/10.21227/xskh-dk87), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the [dataset credits](../README.md#source-and-attribution) for the full author list. Changes include CSV conversion, path-length conversion, frequency and delay processing, path matching and visualization.
