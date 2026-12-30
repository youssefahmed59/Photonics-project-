# Dispersion and bend loss in a photonic crystal fiber

[Read the four-page study](./NANENG335_PCF.pdf) · Full-vector finite-element modeling in COMSOL

At 1550 nm, the two core modes of our five-ring silica fiber differ in effective index by only **4.25 × 10⁻⁸**. Looking at the index alone makes them hard to tell apart. Comparing the dominant transverse magnetic-field components is much more useful.

## What the wavelength sweep showed

We tracked each mode separately and used a five-point difference to estimate the curvature of its effective index. Because the silica index also changes with wavelength, the dispersion includes both material and waveguide contributions.

| Wavelength | Mean dispersion in our model |
| --- | ---: |
| 1300 nm | −0.312 ps/(nm·km) |
| 1600 nm | −3.264 ps/(nm·km) |

The published design was close to +0.10 ps/(nm·km) at 1600 nm. Our model came closest to zero at 1300 nm, so we could only reproduce part of the reported behavior.

## What happened when we bent the fiber

At 1550 nm, tightening the bend from 0.50 mm to 0.25 mm raised the calculated confinement loss by **91× and 89×** for the two modes. Section V explains how we represented the bend with an equivalent refractive-index profile.
