# Stochastic examples

## Stochastically driven harmonic oscillator

Here we can see an ensemble of stochastically driven harmonic oscillator trajectories, with `mcenvelope` left on the default of `false`:

![mcenvelope = false](https://i.imgur.com/kQROMzJ.png)

Here we set `mcenvelope` to `true`, and see the min, 20th percentile, mean, 80th percentile, and max as an envelope. Observe that the underlying harmonic oscillator behavior appears again in the average over the ensemble.

![mcenvelope = true](https://i.imgur.com/zzGuWjg.png)