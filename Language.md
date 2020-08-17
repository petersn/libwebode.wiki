## Type system
Conceptually, there are three phases to evaluation:
* **Compile-time** values are known completely statically at compile time, and can be used to affect the generated code.
  For example, the length of an array must be known at compile time.
* **Constant** values are known at the beginning of each simulated trajectory, but can be changed between trajectories.
  For example, the output value of a slider is constant, as is the output of a random variable like `Gaussian()`.
* **Dynamic** values vary over the course of a simulation, and include all of your state variables, and also expressions thereof.

There is the following main hierarchy of base types:

1. Compile-time types: `int`, `float`, `str`, `bool`, `Function`
2. Constant type: `const` (implicitly always a float)
3. Dynamic type: `dyn` (always a float)

Any value of any type somewhere in this hierarchy may always be used at any later level, with the exception of `str`s and `Function`s not being allowed to be used as floats, of course.
For example, a compile-time float can of course also be used as a `const` or `dyn` value, and likewise a `const` can be used as a `dyn`.

There are two additional types that break this strict hierachy:
* `var` is the special case of `dyn` where the dynamic value is precisely just a state variable, and not some expression of state variables.
* `[var]` is the type of an array variable.

So, we can always use a `var` as a `dyn`, but we can't necessarily use a `dyn` as a `var` unless it happens to just be a variable.

## Built-in functions
With the above types in mind, here are all of the built-in functions and terms:

### Terms
* `e: float`
  Euler's constant.
* `pi: float`
  One half of τ.
* `globalTime: dyn`
  The time elapsed so far in the simulation. Useful for setting as the x-axis on plots.
* `globalStepSize: dyn`
  The size of the last step that was taken by the integrator.
* `false: bool`
* `true: bool`

### Widgets
* `Slider([name: str,] low: float, high: float, $default: float, $log: bool, $format: str) -> const`

  Produces a slider widget that returns an adjustable parameter between `low` and `high`.
  Optionally, `Slider` may be called with three positional arguments (like `Slider("damping", 0, 3)`) to set the name of the parameter.
  If a parameter of the given name already exists, the slider will automatically chose a new non-conflicting name.
  
  The `$default` parameter sets the slider's initial value before the user adjusts it.

  The `$log` parameter makes the slider map its range on a log scale, so the middle of the slider is the geometric mean of `low` and `high`.
  This log setting also affects how the optimizer treats this parameter, so it's not just an aesthetic thing!

  The `$format` parameter should be a d3.format string representing how to display the slider values, like `$format=".2f"`.
  (For more details see [d3-format](https://github.com/d3/d3-format).)

  (Warning: I might change the name parameter to work like `Slider(0, 3, $name="damping")` instead of being positional)
* `Checkbox([name: str]) -> bool`

  Produces a checkbox widget that returns a compile-time bool.
  Because this bool is compile time it may be used to direct arbitrary compile-time actions, like choosing how to compile the ODEs.
  However, the flip side of this is that adjusting the checkbox in the GUI triggers a recompile.
* `Selector([name: str,] function1: Function, function2: Function, ...) -> Function`

  Produces a radio-button style selector widget that allows the user to select which of several functions to use.
  This function is returned at compile-time, and thus this widget also triggers a recompile every time it is adjusted.

### Distributions
Each distribution takes in compile-time parameters, and returns a `const` value, suitable for use initializing state variables, or anywhere else one might want stochastic behavior.
Note that each call to a distribution samples one value at the beginning of each simulation trajectory, and then the value remains fixed across the trajectory.

For example, `x ~ Uniform(0, 1);` initializes `x` uniformly between 0 and 1, while `x'' <- -Uniform(1, 10) * x;` picks a random frequency 1 to 10 for `x`.
This frequency will be sampled randomly at the start of the simulation, but won't vary during the simulation.

However, separate calls to a distribution (for example, in a loop) yield separate values.
For example the following code picks ten random frequencies:
```
array x[10];
for $i in 0 .. len(array) {
  x[$i]'' <- -Uniform(1, 10) * x[$i];
}
```
While this code picks one random frequency and uses it for all ten variables:
```
array x[10];
freq <- Uniform(1, 10);
for $i in 0 .. len(array) {
  x[$i]'' <- -freq * x[$i];
}
```
(Equivalently, `$freq := Uniform(1, 10);` outside the loop would also result in one frequency being used for all ten variables.)

* `Uniform(low: float, high: float) -> const`

  Samples a value uniformly at random between `low` and `high`.
* `Gaussian() -> const`

  Samples a value from a normal distribution with zero mean and unit variance.
* `Gamma(alpha: float, beta: float) -> const`

  Samples from the [gamma distribution](https://en.wikipedia.org/wiki/Gamma_distribution) with PDF: x^(ɑ-1) exp(-βx) β^ɑ / Γ(ɑ)

  Requires ɑ > 0 and β > 0.
* `Beta(alpha: float, beta: float) -> const`

  Samples from the [beta distribution](https://en.wikipedia.org/wiki/Gamma_distribution) with PDF: x^(ɑ-1) (1 - x)^(β-1) / B(ɑ, β)

  Requires ɑ > 0 and β > 0.
* `Frechet(alpha: float) -> const`

  Samples from the [Fréchet distribution](https://en.wikipedia.org/wiki/Fr%C3%A9chet_distribution) with PDF: exp(-x^(-ɑ))

  Requires ɑ > 0.

### Processes
Random process functions are exactly like the random distribution functions, in that each call results in its own unique realization of the process (selected randomly for each simulation trajectory), however random processes return a `dyn` value that varies over the course of the simulation.
These random processes are realized randomly at the beginning of each simulation, and stored in lookup tables to be accessed during the simulation.
This lookup table consists of a timeseries for the process, where the time between lookup table samples is controlled by the global option `processscale`, which defaults to 0.01.

* `PoissonProcess(rate: float) -> dyn`

  Produces a random process that randomly increments by one unit from time to time, with the gaps between the jumps being exponentially distributed.
* `WienerProcess() -> dyn`

  Produces a Wiener process that accumulates one unit of variance in one unit of time.
* `WienerDerivative() -> dyn`

  Produces a process whose integral should look like a `WienerProcess()`.

  Note that a `WienerDerivative()` is an approximation to white noise, and thus jumps around spectacularly every `processscale` units of time.
  In particular, the smaller `processscale` is the large the values in a realization of `WienerDerivative()` become in order to compensate.
  As a consequence, using a `WienerDerivative()` at all in a way that the integrator can see will cause adaptive integrators (like the default of Cash-Karp) to go a bit nuts, and it will often just get stuck at its minimum step size.
  If you are going to use this process you are encouraged to either manually set the global options `minstep` and `maxstep` relatively tightly around `stepsize`, or just use a non-adaptive integrator.
* `WienerDerivativeUnstable() -> dyn`

  **This function is not a proper process, and should be avoided.**

  This function cheats, and simply returns a normally distributed value divided by the square root of the adaptive step size.
  This result is okay for Euler integration, but just returns inconsistent results for any other integrator, because they don't just request derivatives at regularly spaced monotonically increasing times.
  (However, it sort of works okay anyway for the `rk4` integrator. It basically doesn't work with `cash-karp`.)

  Also, use of this function with an adaptive integrator messes up the random call counts in ways that subtly break optimization with Monte-Carlo sampling.
  Even worse, this function has weird subtle gotchas with how its codegen gets inlined. For example, `$x := WienerDerivativeUnstable(); plot $x - $x;` bizarrely plots something nonzero(!), while `x <- WienerDerivativeUnstable(); plot x - x;` produces the sane, expected constant zero plot.
  (Don't worry, nothing else has this behavior where `$x - $x` can be nonzero.)

  Just don't use this function.

### Maths functions
I have dropped the type annotations for these maths functions, because they are actually polymorphic between compile-time, `const`, and `dyn` values.
In particular, they always return a value that is as dynamic as their most dynamic argument.

For example, if you call `sin` on a compile-time value then the constant is folded and the result is another compile-time value, but you may also call it on a `const` or `dyn` value and get back a `const` or `dyn` value.

* `x % y` (floating point modulo)
* `x ^ y` (exponentiation)
* `sin(x)`
* `cos(x)`
* `exp(x)`
* `log(x)`
* `sqrt(x)`
* `abs(x)`
* `floor(x)`
* `ceil(x)`
* `round(x)`
* `min(x, y, z...)` (takes in one or more arguments, but only the binary form is supported on the `native-c` backend)
* `max(x, y, z...)` (same properties as min)
* `select(cond, true_case, false_case)`

  Returns the `true_case` value if the condition is true, and the `false_case` value otherwise.
  For floating point values "true" means "nonzero".
  All three of the arguments can be any of compile-time, const, or dyn.
  If `cond` is compile-time then `select` constant-folds away at compile time, and thus the return type is the type of the corresponding branch.
  Otherwise, the return type is the most dynamic type of all three arguments.

  For example, `select(true, something_const, something_dyn)` will be `const`, while `select(something_const, something_const, something_dyn)` will be `dyn`.

### Special functions
* `print(...)`

  Prints out any values whatsoever into the response dialog.
  For example, try: `print("Hello, world!");` or `print("Variable value:", $some_var);`
* `str(x) -> str`

  Turns a value of any type into a string.
  For state variables this gives their name, which can be useful for automatically making plot titles.
* `len(arr: [var]) -> int`

  Gives the length of an array.
* `addDeriv(v: var) -> var`

  Takes a variable and applies one more derivative. This isn't super useful, because you can just use the `'` operator.
* `subDeriv(v: var) -> var`

  Takes a variable and strips off one derivative. If the variable already had no derivatives then this causes an exception.

### Global simulator options

* `backend`

  One of `js`, `native-c`, or `native-numba` (default: `js`)
* `integrator`

  One of `euler`, `rk4`, or `cash-karp` (default: `cash-karp`)
* `stepsize`

  For `euler` and `rk4` integrators, this sets the step size exactly, as those integrators are non-adaptive.
  For `cash-karp` this sets the initial guess step size, and sets the default bounds for `minstep` and `maxstep` (see below), but ultimately for `cash-karp` this setting isn't nearly as important as just adjusting `minstep`, `maxstep`, and `tolerance` directly. (default: 0.1)
* `minstep`

  Only used by `cash-karp`; sets the minimum sized step that can be taken. (default: whatever you set `stepsize` to, divided by 100)
* `maxstep`

  Only used by `cash-karp`; sets the maximum sized step that can be taken.
  Sometimes Cash-Karp will take steps that are too big and make your plots ugly.
  If this happens consider setting  (default: whatever you set `stepsize` to, times 100)
* `tolerance`

  Only used by `cash-karp`; sets the error tolerance Cash-Karp uses for choosing adaptive steps.
  Lower values result in more steps. (default: 1e-6)
* `maxplotpoints`

  With very finely sampled steps there can be some plotting overhead.
  This parameter causes the system to only grab a snapshot of the state for rendering plots once every `simtime / maxplotpoints` units of time.
  This parameter also sets the pitch with which `mcenvelope` resamples functions for producing an envelope. (default: 1000)
* `simtime`

  Total duration of the simulation. (default: 10)
* `mcsamples`

  Number of distinct samples used for computing objective averages in the optimizer. (default: 1)
* `mctraces`

  This option controls the maximum number of parallel traces that will be rendered when using `mcsamples`.
  For example, with `mcsamples` = 10 and `mctraces` = 3 the simulator will always run 10 traces, but only 3 will be rendered.
  (default: 100)
* `mcenvelope`

  Set to `true` to aggregate the samples' traces into a rendering of the envelope of min, 20th percentile, mean, 80th percentile, and max.
  (default: `false`)
* `processscale`

  Grid spacing of the lookup tables random processes are realized into.
  That is, the total size of one of these lookup tables will be `simtime` / `processscale`. (default: 0.01)
* `randomseed`

  Set this option to a natural number <2^31 to fix all the randomness in the simulator.
  This setting properly interacts with `mcsamples`; it'll cause the sequence of MC samples to get distinct seeds, but the same distinct seeds each time. (default: none)

### Optimizer

TODO: Properly document the differential evolution optimizer.

For now, here is a simple example:
```
$damping := Slider(0, 5, $format=".2f");
x ~ 1;
x'' <- -x - $damping * x';
energy <- x^2 + x'^2;

plot x;

plot {
  title "energy";
  trace globalTime, log(energy) {}
  layout {
    yaxis: {
      range: [-15, 1],
    },
  }
}

optim {
  tunable { $damping }
  objective log(energy);
  options {
    redrawperiod: 0.1,
  }
}
```

Valid options in the `options` block:

* `crossoverprob` (default: 0.9)
* `diffweight` (default: 0.8)
* `populationsize` (default: 20)
* `maxsteps` (default: 100)
* `patience` (default: 10)
* `patiencefactor` (default: 0.0)
* `redrawperiod` (default: 0.2)
* `objectiveaggregation`

  Must be `mean`, `min`, or `max`. Only has an effect if `mcsamples` > 1.
  Sets how the objective values across various trajectories are aggregated to form the overall objective.
  (default: `mean`)

If you are optimizing many parameters you are almost certainly going to want to increase the population size from the default of 20.
If you want to disable the patience mechanism (which causes early stopping), set `patience` to 0; then the optimizer will always run to the full `maxsteps` number of steps.
