# Lockyer Labs

Open-source projects by [Daniel Lockyer](https://daniellockyer.com).

## Projects

- **[github-actions-hacks](https://github.com/lockyer-labs/github-actions-hacks)**: measured tweaks that make GitHub-hosted Linux runners faster in one step: mounting without `discard` (file deletion up to 10.4× faster), Docker with overlay metacopy and an optional RAM disk (up to 4.9× on `chown -R` layers), and a faster `apt-get update` (2.2×).
- **[runnersbench](https://github.com/lockyer-labs/runnersbench)**: weekly benchmarks of GitHub Actions runner providers, covering queue time, CPU, memory, disk, network, caching and build speed. Results are published at [runnersbench.com](https://runnersbench.com/).
- **[setup-build-caching](https://github.com/lockyer-labs/setup-build-caching)**: GitHub Action that installs [sccache](https://github.com/mozilla/sccache) and caches Rust, C, C++ and CUDA compilations in the GitHub Actions cache or S3-compatible storage such as Cloudflare R2. Warm-cache builds of typst ran about 5× faster.
- **[setup-eatmydata](https://github.com/lockyer-labs/setup-eatmydata)**: GitHub Action that installs [eatmydata](https://www.flamingspork.com/projects/libeatmydata/) and turns `fsync()` into a no-op for the rest of the job, speeding up databases used by tests by up to 9×.

## Sponsoring

These projects are free and open source. If they save you time, CI minutes or money, consider [sponsoring Daniel Lockyer on GitHub](https://github.com/sponsors/daniellockyer) to support their upkeep.
