# Image Processing from Scratch

A set of four university-course assignments in which we implemented classic **digital image processing algorithms by hand in Python**: point operations, noise removal, histogram analysis, convolution filters, mathematical morphology, region-growing segmentation, and a **from-scratch FFT** with frequency-domain filtering.

> **No OpenCV, no SciPy, no `numpy.fft`.** The only dependencies are **NumPy** (arrays) and **Pillow** (reading and writing image files). Every algorithm in this repository is written out explicitly.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-array%20math-013243?logo=numpy&logoColor=white)
![Pillow](https://img.shields.io/badge/Pillow-image%20I%2FO-orange)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<!-- TODO: add the course name and semester, e.g. "Image Processing course, Lodz University of Technology, Oct 2024 to Jan 2025" -->
Built as a two-person project (see [Team and contributions](#team-and-contributions)) between October 2024 and January 2025, with 87 commits.

---

## At a glance: what this repository covers

| Area | What is implemented | Where |
|---|---|---|
| **Point operations** | Brightness, contrast, negative (grayscale and RGB, clamped to 0-255) | `functions/elementary.py` |
| **Geometric operations** | Horizontal, vertical and diagonal flip, shrink, enlarge | `functions/geometric.py` |
| **Noise removal** | Alpha-trimmed mean filter, geometric mean filter (any odd kernel size) | `functions/noise_removal.py` |
| **Image quality metrics** | MSE, PMSE, SNR, PSNR, maximum difference | `functions/similarity_measures.py` |
| **Histogram analysis** | Histogram computation and rendering to PNG (gray and per-channel RGB), without plotting libraries | `functions/histogram.py` |
| **Histogram-based statistics** | Mean, variance, standard deviation, variation coefficients I and II, asymmetry (skewness), flattening (excess kurtosis), entropy | `functions/characteristics.py` |
| **Image enhancement** | Histogram-based "power 2/3 final PDF" transformation | `functions/improvement.py` |
| **Linear filtering** | Generic 3x3 convolution (directional N / NE / E / SE detail-extraction masks or a custom mask) and a **vectorised NumPy** version | `functions/linear_filtration.py` |
| **Non-linear filtering** | Roberts II cross-gradient operator (explicit 2x2 masks) | `functions/non_linear_filtration.py` |
| **Mathematical morphology** | Dilation, erosion, opening, closing, **hit-or-miss transform**, iterative conditional dilation (connected-component extraction) | `functions/morphological.py` |
| **Segmentation** | **Region growing** with multiple seeds, 4/8-connectivity and three homogeneity criteria | `functions/segmentation.py` |
| **Fourier analysis** | **DFT from the definition (O(N²)) and recursive radix-2 FFT (O(N log N))**, inverse transforms, 2-D row-column decomposition, log-magnitude spectrum | `functions/fourier.py` |
| **Frequency-domain filtering** | Low-pass, high-pass, band-pass, band-cut, **directional high-pass** (angular sectors), **phase-modifying filter** | `functions/low_high_pass_filter.py` |
| **Tooling** | Hand-written command-line argument parser, help text, image I/O helpers | `utils/` |

**Concepts exercised:** 1-D / 2-D index mapping on flat pixel buffers, grayscale / RGB / binary image modes, border handling (replicate vs zero padding), separable 2-D transforms, algorithmic complexity, NumPy vectorisation, numerical validation, and collaboration in git (branches, merges, 87 commits).

---

## Quick start

```bash
git clone https://github.com/wmcqueensky/image-processing.git
cd image-processing
pip install -r requirements.txt     # numpy, Pillow
cd program                          # run all commands from here
```

Every task is a standalone script driven by `--flag` / `--flag=value` arguments:

```bash
python3 task1.py <original_image> <noisy_image> [flags]
python3 task2.py <input_image>    <output_image> [flags]
python3 task3.py <input_image>    <output_image> [flags]
python3 task4.py <input_image>    <output_image> [flags]
```

Sample images (Lena, Boat, Mandrill, Pentagon, binary versions, and noisy variants) are in `program/images/`.

---

## Task 1: Point operations, geometry, noise removal and quality metrics

![Elementary and geometric operations](docs/images/task1-elementary-geometric.png)

**Implemented**
- `--brightness=N` adds N to every channel, `--contrast=F` scales the distance from mid-gray (128), `--negative` inverts. All results are clamped to [0, 255].
- `--hflip`, `--vflip`, `--dflip`. The diagonal flip is implemented as a vertical flip followed by a horizontal flip (equivalent to a 180° rotation).
- `--shrink=N` keeps one pixel per NxN block, `--enlarge=N` replicates each pixel NxN times.
- `--alpha=A [--kernel_size=K]`: **alpha-trimmed mean filter**. It sorts each neighbourhood, discards the A lowest and A highest values, and averages the rest. `A=0` is a plain mean filter and the maximum A for the kernel gives a median filter. Borders are handled by clamping coordinates (edge replication).
- `--gmean [--kernel_size=K]`: **geometric mean filter**.
- Quality metrics `--mse --pmse --snr --psnr --md` compare the original image with the alpha-trimmed-filtered noisy image (the second argument). Use the `_gmean` variants (`--mse_gmean`, `--psnr_gmean`, ...) for the geometric mean filter.

<!-- TODO: confirm that the PMSE / SNR / PSNR formulas match the definitions given in the course material and add them here -->

Operations are applied in a fixed order (point operations, geometry, filters) and chain on the same image. The result of each stage is saved (`output_brightness.bmp`, `output_hflip.bmp`, `output_alpha.bmp`, ...).

```bash
python3 task1.py images/grayscale/lena.bmp images/greyscale_noise/lena_impulse3.bmp --brightness=50
python3 task1.py images/grayscale/lena.bmp images/greyscale_noise/lena_impulse3.bmp --alpha=2 --kernel_size=3 --mse
python3 task1.py images/lenac.bmp images/color_noise/lenac_impulse3.bmp --alpha=2 --snr --psnr   # RGB
```

### Experiment: which filter suits which noise?

![Noise removal results](docs/images/task1-noise-removal.png)

Mean square error against the clean Lena image (lower is better; 3x3 kernel):

| Noise type | Noisy input | Alpha-trimmed (α = 2) | Geometric mean |
|---|---:|---:|---:|
| Impulse | 1606.7 | **35.2** | 5438.6 |
| Gaussian | 1191.1 | **59.6** | 832.1 |
| Uniform | 1243.7 | **88.9** | 764.9 |

Findings:
- The alpha-trimmed filter is robust for all three noise types because it discards outliers before averaging.
- The geometric mean filter **makes impulse noise worse** (MSE 1607 to 5439): a single zero-valued ("pepper") pixel drags the whole neighbourhood product towards zero and darkens the image.
- Sweeping α on the impulse-noise image shows the transition from mean to median filtering:

| α | 0 (mean) | 1 | 2 | 3 | 4 (median) |
|---|---:|---:|---:|---:|---:|
| MSE | 224.9 | 84.7 | 35.2 | 24.4 | **23.0** |

---

## Task 2: Histograms, statistics, enhancement, linear and non-linear filters

![Histograms and filters](docs/images/task2-histogram-filters.png)

**Implemented**
- `--histogram [--channel red|green|blue]` renders a histogram as a PNG, drawing the bars pixel by pixel with Pillow (no matplotlib).
- Histogram-based statistics, for grayscale and per RGB channel:
  `--cmean`, `--cvariance`, `--cstdev`, `--cvarcoi` (variation coefficient I), `--casyco` (asymmetry), `--flaco` (flattening), `--cvarcoii` (variation coefficient II), `--centropy`.
- `--hpower [--gmin=0 --gmax=255]` applies the **power 2/3 final probability density function** transformation: `g(f) = (gmin^(1/3) + (gmax^(1/3) - gmin^(1/3)) · CDF(f))^3`, using the cumulative histogram.
- `--sexdeti` runs detail extraction with the **N** mask using a **vectorised NumPy** convolution built from shifted array slices (no per-pixel Python loop).
- `--sexdeti_universal --filter=N|NE|E|SE` or `--custom_mask=a,b,c,d,e,f,g,h,i` runs the **generic 3x3 convolution** (loop-based, any mask).
- `--orobertsii` applies the **Roberts II** edge operator with explicit 2x2 masks, `|Gx| + |Gy|`.
- The script detects binary images and RGB images that are really grayscale, and switches to the single-channel path automatically.

```bash
python3 task2.py images/grayscale/lena.bmp out.bmp --cmean --cvariance --cstdev --casyco --flaco --centropy
python3 task2.py images/lenac.bmp out.bmp --histogram --channel red
python3 task2.py images/grayscale/lena.bmp out.bmp --sexdeti_universal --filter=NE
python3 task2.py images/grayscale/lena.bmp out.bmp --orobertsii
```

---

## Task 3: Mathematical morphology and segmentation

![Morphology and segmentation](docs/images/task3-morphology-segmentation.png)

**Implemented** (binary, 1-bit images; one operation per run)
- `--dilation`, `--erosion`, `--opening` (erosion then dilation), `--closing` (dilation then erosion) written from scratch with explicit structuring-element loops. Erosion pads with 1s and dilation with 0s so objects touching the border behave correctly. The structuring elements are defined inside `task3.py` (3x1 vertical line for dilation and closing, 3x3 cross for erosion, 3x3 square for opening).
- `--hit-or-miss`: **hit-or-miss transform** with separate foreground and background kernels, computed as `erosion(A, B_fg) AND erosion(NOT A, B_bg)`.
- `--m3 --p=row,col`: **connected-component extraction** by iterative conditional dilation, `X_k = (X_(k-1) ⊕ B) ∩ A`, starting from point `p` until the set stops changing.
- `--region_growing --seeds="x,y;x,y" --threshold=T --connectivity=4|8`: **region growing segmentation** on a grayscale image. Each seed starts a labelled region that grows through neighbours whose intensity is within `T` of the seed. The label image is rescaled to 0-255 for viewing. The function also implements `relative` and `texture` (local standard deviation) homogeneity criteria.

```bash
python3 task3.py images/binary_images/lenabw.bmp out.bmp --opening
python3 task3.py images/binary_images/100x100_blackBackground.bmp out.bmp --hit-or-miss
python3 task3.py images/binary_images/100x100_blackBackground.bmp out.bmp --m3 --p=50,50
python3 task3.py images/grayscale/lena.bmp out.bmp --region_growing --seeds="100,100;300,300;400,100" --threshold=15 --connectivity=8
```

---

## Task 4: Fourier transform and frequency-domain filtering

![Fourier filtering](docs/images/task4-fourier.png)

**Implemented**
- `slow_dft` / `slow_idft`: the **discrete Fourier transform straight from the definition**, O(N²).
- `fast_fft` / `fast_ifft`: a recursive **radix-2 Cooley-Tukey FFT** (decimation in time), O(N log N). Sizes must be powers of two, otherwise a clear `ValueError` is raised.
- 2-D transforms through **row-column decomposition** (1-D transform along every row, then every column), per channel for RGB. `--fast=false` switches to the slow DFT, so the two can be compared.
- `--fourier` saves the **log-magnitude spectrum** (zero frequency centred for display) and the IFFT reconstruction.
- Ideal filters in the frequency domain: `--lowpass=R`, `--highpass=R`, `--bandpass --bandpass_low=A --bandpass_high=B`, `--bandcut --bandcut_low=A --bandcut_high=B`.
- `--directional_highpass --cutoff=R --angles="a:b c:d"`: a high-pass filter restricted to **angular sectors** of the spectrum (ranges wrapping through 0° are supported, and each sector is mirrored by 180° so the result stays real).
- `--phase_filter --k=K --l=L`: **phase-modifying filter** that changes the spectrum's phase with the term `exp(i(-2πkU/N - 2πlV/M + (k+l)π))`. By the Fourier shift theorem this cyclically translates the image (visible as wrap-around in the example).

```bash
python3 task4.py images/grayscale/lena.bmp out.bmp --fourier
python3 task4.py images/grayscale/lena.bmp out.bmp --lowpass=40
python3 task4.py images/grayscale/lena.bmp out.bmp --bandpass --bandpass_low=20 --bandpass_high=80
python3 task4.py images/f5_images/f5_example1.png out.bmp --directional_highpass --cutoff=10 --angles="70:110"
python3 task4.py images/grayscale/lena.bmp out.bmp --phase_filter --k=50 --l=100
```

### Directional high-pass filter

The angle ranges select edge orientations: `0:20` keeps the vertical edges and `70:110` keeps the horizontal lines.

![Directional high-pass](docs/images/task4-directional.png)

### Validation and performance of the hand-written FFT

| Check | Result |
|---|---|
| `fast_fft` vs `numpy.fft.fft` (N = 256, max absolute error) | 5.7 × 10⁻¹⁵ |
| `slow_dft` vs `numpy.fft.fft` (N = 256, max absolute error) | 1.2 × 10⁻¹² |
| `fast_ifft(fast_fft(x))` round trip (max absolute error) | 5.6 × 10⁻¹⁶ |
| 2-D 512x512 transform vs `numpy.fft.fft2` (max relative error) | 6.6 × 10⁻¹⁷ |
| Full spectrum + reconstruction, 512x512 grayscale (CLI, end to end) | about 6 s |
| 128x128 RGB image, `--fast=true` vs `--fast=false` | 1.3 s vs 12.5 s |

Timing of one 1-D transform (pure Python / NumPy, single run on a development machine, so absolute numbers vary):

| N | Direct DFT, O(N²) | FFT, O(N log N) | Speed-up |
|---|---:|---:|---:|
| 512 | 146 ms | 2.5 ms | ~59x |
| 2048 | 2217 ms | 9.0 ms | ~247x |

`numpy.fft` is not used for any transform. The only `np.fft` call left is `fftshift`, which just re-centres the spectrum for display.

---

## Project structure

```
image-processing/
├── requirements.txt
├── docs/images/                  # example outputs used in this README
└── program/
    ├── task1.py                  # point ops, geometry, noise removal, metrics
    ├── task2.py                  # histogram, statistics, enhancement, filters
    ├── task3.py                  # morphology, hit-or-miss, region growing
    ├── task4.py                  # FFT and frequency-domain filters
    ├── functions/
    │   ├── elementary.py         ├── geometric.py
    │   ├── noise_removal.py      ├── similarity_measures.py
    │   ├── histogram.py          ├── characteristics.py
    │   ├── improvement.py        ├── linear_filtration.py
    │   ├── non_linear_filtration.py
    │   ├── morphological.py      ├── segmentation.py
    │   ├── fourier.py            └── low_high_pass_filter.py
    ├── utils/
    │   ├── file_operations.py    # load / save images as flat pixel lists
    │   ├── parse_arguments.py    # --flag / --flag=value parser
    │   └── help.py
    └── images/                   # test images (grayscale, color, binary, noisy, F5 set)
```

**Design choices**
- Images are loaded into **flat pixel lists** and addressed as `y * width + x`. This keeps the algorithms explicit. Grayscale pixels are ints and RGB pixels are tuples, and every function handles both.
- Algorithms live in `functions/` (pure functions, no I/O) and the task scripts handle the command line, which keeps the algorithms reusable and testable.
- Both loop-based and vectorised variants exist for convolution, which makes the cost of per-pixel Python loops easy to see.

## Limitations and ideas for future work

- Per-pixel Python loops (alpha-trimmed mean, morphology, region growing) are slow on large images. These are the first candidates for NumPy vectorisation.
- The FFT requires power-of-two image dimensions (padding or the Bluestein algorithm would lift this).
- Convolution leaves the 1-pixel border at zero in the generic version, while the vectorised version zero-pads.
- Morphology structuring elements are hard-coded in `task3.py` and could be passed on the command line.
- The scripts use a small custom argument parser. `argparse` plus automated tests (for example against `numpy.fft` and SciPy reference implementations) would be a natural next step.

## Team and contributions

This was a pair project with [@TymPiwowar](https://github.com/TymPiwowar). We both worked on every task and reviewed each other's code. The table shows who wrote the bulk of each module, based on `git blame`.

<!-- TODO: adjust this table if it does not match your recollection -->

| Module | Primary author |
|---|---|
| Point and geometric operations, file I/O helpers, help text | [@wmcqueensky](https://github.com/wmcqueensky) |
| Linear filtration (convolution, detail extraction), Roberts II operator | [@wmcqueensky](https://github.com/wmcqueensky) |
| Region growing segmentation | [@wmcqueensky](https://github.com/wmcqueensky) |
| **DFT / FFT implementation** and spectrum visualisation | [@wmcqueensky](https://github.com/wmcqueensky) |
| Frequency-domain filters (low / high / band-pass, band-cut, directional, phase) | [@wmcqueensky](https://github.com/wmcqueensky) (most), [@TymPiwowar](https://github.com/TymPiwowar) |
| Histogram rendering, statistical characteristics, power 2/3 enhancement | [@TymPiwowar](https://github.com/TymPiwowar) |
| Noise-removal filters, similarity measures | [@TymPiwowar](https://github.com/TymPiwowar) (most), [@wmcqueensky](https://github.com/wmcqueensky) |
| Mathematical morphology, hit-or-miss, task 3 script | [@TymPiwowar](https://github.com/TymPiwowar) |

## License

Released under the [MIT License](LICENSE).
