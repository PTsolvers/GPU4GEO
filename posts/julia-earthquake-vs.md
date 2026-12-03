+++
using Dates

title = "A 1946-like earthquake in Valais/Wallis on GPUs"
date = Date(2026, 12, 3)
reading_time = "2-minutes read"

tags = ["activities", "Julia", "coding", "HPC"]
+++

*Thibault Duretz, Boris Kaus, Ludovic Räss*

A follow-up on the [outcome of our 10th Julia hackathon](/posts/julia-hackathon-v10-2026-news_1/): a high-performance computation of a 1946-like earthquake in canton Valais/Wallis.

Together with the release of [SeismicWavePC.jl](https://github.com/JuliaGeodynamics/SeismicWavePC.jl), which runs on GPU clusters, [GeoValaisWallis3D.jl](https://github.com/tduretz/GeoValaisWallis3D.jl) allowed us to run a 3D wave-propagation simulation of a scenario resembling the damaging 1946 Valais (Sion) earthquake, of moment magnitude 5.8 ([ValaisRawilWaves](https://github.com/tduretz/ValaisRawilWaves)). The source is placed in the Rawil fault zone north of Sion–Sierre, at 6 km depth. The model covers the whole canton (130 × 95 km, down to 60 km depth) with 8.4 billion cells, 25 m apart horizontally and, near the surface, vertically. This resolves frequencies up to 2 Hz, even in the soft Quaternary sediments of the Rhône valley (Vs ≈ 350 m/s). The model includes the effect of the topography, but also of the complex geological structure of the Valais/Wallis, which leads to local site amplification in the valleys. The simulation covers 40 seconds of wave propagation. It was run on [Daint](https://www.cscs.ch/computers/alps) on the Alps infrastructure of CSCS, with access granted through the ∂GPU4GEO project. At this resolution the simulation needs 16 NVIDIA GH200 GPUs (4 nodes) for about 45 minutes.

{{youtube cGpXdz-sTz0}}

## Following the mountains

In a second run, the grid follows the Alpine topography, including the sediments of the Rhône valley. This simulation resolves frequencies up to 2 Hz on 9 billion grid points. It ran on 48 GH200 GPUs of Daint at 100 billion grid-point updates per second: 40 seconds of shaking in 5.5 hours.

{{youtube XqogthchFas}}

This is a research scenario, not a hazard assessment. More movies on our [YouTube channel](https://www.youtube.com/@gpu4geo) and on the [Videos](/videos/) page.
