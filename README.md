<p align="center"><img src="https://raw.githubusercontent.com/SimuLancer/simulancer-python/main/.github/readme-banner.webp" alt="SimuLancer" width="100%"></p>

> **This package moved.** It's now developed with SimuLancer, in the [`python` folder](https://github.com/castle-suite/SimuLancer/tree/main/python) of its repository, and released with it, from 1.0 on. It's still [`simulancer` on PyPI](https://pypi.org/project/simulancer/), so `pip install simulancer` doesn't change.
>
> - **Documentation:** [castle.dev.br/SimuLancer/docs/python](https://castle.dev.br/SimuLancer/docs/python/)
> - **Questions, bugs and ideas:** [SimuLancer's issues](https://github.com/castle-suite/SimuLancer/issues)
>
> This repository keeps the code up to version 0.11.0.

**SimuLancer from Python.** Build, run, compare and calibrate [SimuLancer](https://github.com/castle-suite/SimuLancer) models from a notebook or a script, with results as pandas DataFrames. The package is an interface: SimuLancer's binary does the simulating, and every number comes from it.

```python
import simulancer

simulancer.install()  # once: downloads SimuLancer's binary and checks it (or put it on PATH)

line = simulancer.Model("line.yaml")
line.run(replications=30).mean("shipping", "throughput")  # parts per hour

comparison = simulancer.compare(line, {"queues.buffer.capacity": 20})
comparison.measures  # each result's difference, its confidence interval and a verdict
```

## License

MIT. SimuLancer itself is licensed under Apache 2.0 or MIT.
