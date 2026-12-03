# Creating a plot

beNNch-plot retrieves values from benchmark runs stored in a datadump, extracts the variables needed for the analysis,
and generates a plot from the current set of runs.
Creating a scaling plot takes these steps:

1. [Set up the configuration](#1-set-up-the-configuration): specify where the data lives.
2. [Define the variables](#2-define-the-variables): specify how to extract the required values.
3. [Build a set of runs](#3-build-a-set-of-runs): select the benchmark runs to analyze.
4. [Create the plot](#4-create-the-plot).

For a first complete example, see the {doc}`/quickstart`.

The plot style and the output file type are currently fixed in the plot class and cannot be configured.

## 1. Set up the configuration

The configuration is read from `config.yaml` in the current working directory, see {doc}`/concepts`.
The datadump `source:` section is described in {doc}`/remote-setup`.

A ready-to-use `config.yaml` is provided in the `examples/doc-plots` directory of
[this fork of the beNNch-plot repository](https://github.com/rihammohamed666/beNNch-plot).
It already contains the variable definitions required for the thread scaling plot, including the detailed
simulation phase timers.
When using this configuration, no additional variable definitions are needed and you can proceed directly to
building a set of runs ({doc}`/user-guide/sets`).

:::{warning}
The repository location above is a temporary draft location.
:::

Besides the `source:` section, plotting requires the variable definitions described in the next section.

## 2. Define the variables

The `vars` section of `config.yaml` defines which values are extracted from individual benchmark runs
and how they are retrieved.
If you are using the provided example configuration, no additional variable definitions are required.

### How variable extraction works

The simplest extraction mechanism uses a shell-based `parser`.
Each variable is defined through three parameters:

| Parameter | Purpose |
| --- | --- |
| `path` | Path or file pattern within the benchmark archive. |
| `parser` | Shell command that extracts the desired value from the selected file. |
| `cast` | Data type to which the extracted value is converted (for example `int`, `float`, `str`). |

beNNch-plot feeds the contents of the selected file to the standard input of the parser
and casts its standard output to the specified data type.

For example, to extract the time spent connecting the network:

```yaml
vars:
  py_time_connect:
    path: 0*_bench/work/data/logfile_0
    parser: awk '/^py_time_connect[[:space:]]/ {print $2; exit}'
    cast: float
```

In this example, beNNch-plot retrieves `logfile_0` from the benchmark archive, extracts the value associated with
`py_time_connect`, and converts it to a floating-point number.

A configuration can contain many such definitions, for example:

```yaml
source:
  host: hambach
  path: /projects/bennch-data/bennch-datadump/
vars:
  local_spike_counter:
    path: 0*_bench/work/stdout
    parser: grep -i local_spike_counter | cut -f2
    cast: int
  PIPELINE_ID:
    path: 0*_bench/work/metadata/env-vars.out
    parser: grep -i CI_PIPELINE_ID= | cut -d= -f2
    cast: int
# ...
```

The `parser` extractor is the simplest one.
Extractors implemented in Python are described in {doc}`/user-guide/extending`.

### Variables needed for scaling plots

The thread scaling plot (`ThreadScalingPlot`) needs the following variables:

| Purpose | Variables |
| --- | --- |
| Scaling dimension (x axis) | `local_num_threads` |
| Runtime and real-time factor | `py_time_create`, `py_time_connect`, `time_simulate`, `model_time_sim` |
| Simulation phase breakdown (optional) | `time_update`, `time_collocate_spike_data`, `time_communicate_spike_data`, `time_deliver_spike_data`, `time_omp_synchronization_simulation`, `time_mpi_synchronization` |

The phase breakdown timers are optional.
If any of them is unavailable for any run, the figure is generated without the detailed breakdown panel.

:::{note} Planned: task and node scaling variables
The plot classes `TaskScalingPlot` and `NodeScalingPlot` are currently only stubs and cannot be used to create plots.
They are planned to need the variables `tasks_per_node`, `num_nodes` and `threads_per_task`.
:::

### Defining and testing a new variable

1. **Locate the file** inside a benchmark archive that contains the desired value.
2. **Test the parser manually** on one run until it prints exactly the value to extract.
   For example, to extract a simulation timer (replace `<uuid>` with an actual run UUID):

   ```shell
   ssh hambach "cd /projects/bennch-data/bennch-datadump/; \
     tar --wildcards -zxOf <uuid>.tgz 0*_bench/work/data/logfile_0 | grep '^time_simulate_cpu ' | cut -f2 -d' '"
   ```

3. **Add the variable definition** under `vars` in `config.yaml`, using the tested `path`, `parser` and an
   appropriate `cast`.
4. **Verify the extraction through beNNch-plot**:

   ```shell
   bennch-plot get variable <uuid> time_simulate
   ```

## 3. Build a set of runs

The plot uses the runs in the current set. How to create a set and add runs to it is described in
{doc}`/user-guide/sets`.

## 4. Create the plot

Once the configuration and the current set are ready, run the plot command from the directory containing
`config.yaml`:

```shell
bennch-plot ThreadScalingPlot
```

The command fetches all variables required by the plot for every run in the current set and writes the figure
`thread_scaling_plot.png` to the current directory.
If something goes wrong, see {doc}`/user-guide/debugging`.

:::{note} Planned: automatic scaling detection
The command `bennch-plot scaling-auto` described here does not exist yet.
Currently only the thread scaling plot is available, through `bennch-plot ThreadScalingPlot`.
`TaskScalingPlot` and `NodeScalingPlot` exist only as stubs.

The planned behavior is as follows.
The command first retrieves `num_nodes`, `tasks_per_node` and `local_num_threads` for every run in the current set,
checks which of these variables varies across the runs and selects the corresponding plot.

| Variable that varies | Plot type | Output file |
| --- | --- | --- |
| `num_nodes` | Node scaling | `node_scaling_plot.png` |
| `tasks_per_node` | Task scaling | `task_scaling_plot.png` |
| `local_num_threads` | Thread scaling | `thread_scaling_plot.png` |

If more than one variable varies, the priority is nodes > tasks > threads, and a warning is issued.
If none varies, the command stops because there is no scaling dimension in the selected runs.

Automatic detection would only identify the varying resource dimension;
it does not establish that the runs constitute a scientifically controlled strong- or weak-scaling experiment.
Select comparable runs appropriate to the intended analysis.
:::

### Reading the figure

beNNch-plot averages repeated runs with the same number of threads and saves the figure in the current directory.
The example figure is shown in the {doc}`/quickstart`.

| Panel | What it shows |
| --- | --- |
| Left | Wall-clock time for network construction and state propagation. |
| Top right | Real-time factor (simulation runtime divided by simulated model time), with a reference line for ideal scaling. |
| Bottom right | Relative time spent in each simulation phase, when detailed phase timers are available. |

The set ID is printed along the right edge of the figure, so the selection of benchmark runs can be identified later.
See {doc}`/user-guide/sets` for what the set ID does and does not allow you to reconstruct.
