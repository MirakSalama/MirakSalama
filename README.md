<p align="center">
  <img src="banner.svg" alt="Karim Salama — Windows systems · On-device AI · AMD XDNA 1 NPU" width="100%">
</p>

## Hi, I’m Karim 👋

I’m a developer in Egypt. I build Windows tools for local AI, graphics, and hardware monitoring. [Personal website](https://miraksalama.github.io/) · [Project directory](https://miraksalama.github.io/#projects).

## Local AI on AMD XDNA 1

**[Phoenix AI](https://github.com/MirakSalama/Phoenix-AI)** brings local chat and voice to Windows laptops with a first-generation Ryzen AI processor. I use the NPU for language inference and speech recognition. The experiment logs show how I split work across processors and which approaches fell short.

**[Phoenix Core](https://github.com/MirakSalama/phoenix-core)** is my Windows inference runtime for AMD XDNA 1. In a six-task LFM3 replay, removing repeated source material cut uncached input by 32% while keeping every visible answer the same. [See the measurements](https://miraksalama.github.io/phoenix-core/)

**[Phoenix XDNA 1 Runtime](https://github.com/MirakSalama/phoenix-xdna1-runtime)** lets Bionic use the NPU for part of the work of reading a prompt. On one Ryzen 5 8645HS laptop, version 0.4.0 cut the median wait for the first visible answer **from 7.93 seconds on CPU alone to 4.24 seconds with NPU assistance**. That was a warm run on LFM3-1.7B across four documents of roughly 1,000 tokens each. [Benchmark and GPU comparison](https://github.com/MirakSalama/phoenix-xdna1-runtime#what-gets-faster)

**[XDNA First Gen Is Alive](https://github.com/MirakSalama/xdna-first-gen-is-alive)** is my research notebook on AMD’s first-generation Ryzen AI NPU. Follow the benchmarks from a single tile to all 20, including where memory traffic slows down local language models.

## Windows utilities

- **[Fold](https://github.com/MirakSalama/Fold)** transfers files between Windows PCs using lossless compression. Compare it with Windows copy on the same file and see where the time goes. [Portable preview](https://github.com/MirakSalama/Fold/releases/tag/v0.4.0)
- **[System Bio Mon](https://github.com/MirakSalama/System-Bio-Mon)** shows hardware readings and game frame times in a desktop overlay. Scan a QR code to follow them on your phone while you play.
- **[Smart GPU Switcher](https://github.com/MirakSalama/Smart-GPU-Switcher)** sets the preferred GPU for a whole game at once, including games with separate launchers. You can also set a preference for an individual executable.
- **[Timezone Switcher](https://github.com/MirakSalama/TimezoneSwitcher)** keeps US clocks in view, converts meeting times and restores your original Windows time zone when you close the app.

I’m open to collaborating on NPU tooling and Windows utilities.
