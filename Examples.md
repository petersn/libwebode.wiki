# Stochastic examples

## Stochastically driven harmonic oscillator

Here we can see an ensemble of stochastically driven harmonic oscillator trajectories, with `mcenvelope` left on the default of `false`:

![mcenvelope = false](https://i.imgur.com/rDcHnC4.png)

Here we set `mcenvelope` to `true`, and see the min, 20th percentile, mean, 80th percentile, and max as an envelope. Observe that the underlying harmonic oscillator behavior appears again in the average over the ensemble.

![mcenvelope = true](https://i.imgur.com/zzGuWjg.png)

Here is the same simulation run a little longer.

![simtime = 50](https://i.imgur.com/LwMk6bB.png)

## Use of boolean functions

One can use boolean values and the `select` function to achieve discrete behavior in time.
Here is an example that drives an exponentially decaying variable for 5 units of time, then stops for 5 units of time, and alternates.

![example 1](https://i.imgur.com/IjyPPcS.png)
