This section explains what the `easy_train.py` script actually does, its quirks, and how to use if effectively.

# What is `easy_train.py`

`easy_train.py` is a python script that manages combined network training and network testing in an organized and self-contained way. It is made to require only minimal knowledge to run according to existing specification while also keeping customizability for experienced users. The output is aggregated and displayed either in a TUI (Terminal User Interface) for human user consumption or directly into the terminal to allow pipes. It is tested on Windows (>=7) and Linux.

![easy_train.py TUI](https://user-images.githubusercontent.com/8037982/176677909-7d36b6e1-6ac9-43f1-8965-c6394988cdca.png)

## Basic concepts

The script organizes training sessions into "experiments". Each "experiment" sets up the trainer, players, logging, and other prerequisites (for example start network models) locally, so that it's possible to determine exactly how an experiment was ran. Experiments can be resumed mid-way so they are not strictly individual sessions.

Even though the `easy_train.py` script is placed in the `scripts` directory of the `nnue-pytorch` repo, it does not require anything else to from the repo to run. It a single, self-contained python source file.

## Dependencies and requirements

TODO: what globally available software is required. Clarify msys2 requirement/setup

## Workspace and experiment setup

TODO: what the script sets up on the workspace level, and on the experiment level. Also specify how it does it and when it does (not) do it.

## Workspace directory structure

The script creates a workspace in the specified path on first invocation. This workspace has the following directory tree:

- **workspace_dir**
  - **books** - contains all the .epd opening books that were used at least once. May also contain then in an archived format, depending on how they were acquired.
  - **c-chess-cli** - contains a clone of [c-chess-cli](https://github.com/lucasart/c-chess-cli) at a specific commit to minimize compatibility issues. It is built from source on first use.
  - **ordo** - contains a clone of [ordo](https://github.com/michiguel/Ordo) at a specific commit to minimize compatibility issues. It is built from source on first use.
  - **experiments** - contains all training sessions (experiments), one directory per session
    - **experiment_1** - contains all the data for a single experiment, here the experiment is named "1"
      - **logging** - contains a dump of the CLI arguments and an execution log
      - **nnue-pytorch** - contains a clone of a specified trainer repository. All the tasks that this script manages use scripts from this directory. The data loader is built on first use.
      - **start_models** - if the training is based on some other experiment, or an existing model, this directory will contain the model that is used to seed the training
      - **stockfish_base** - contains a clone of a specified repo containing the baseline playing engine. It is expected to be stockfish-like. The player is built from source on first use.
      - **stockfish_test** - contains a clone of a specified repo containing the playing engine that corresponds to the networks being produced. In particular it will be a different player than the baseline when the network architecture changes. It is expected to be stockfish-like. The player is built from source on first use.
      - **training** - contains the trainer output, including tensorboard events, network checkpoints, c-chess-cli output, ordo output
        - **run_0** - contains output from a single train.py instance, in particular converted networks in .nnue format
          - **lightning_logs**
            - **version_0** - usually only version "0" will be present. One directory is created for each time training is invoked with the same log directory, this a pytorch-lightning thing. This directory contains the tfevents file that's readable by tensorboard.
              - **checkpoints** - contains raw .ckpt full checkpoints of the training, including optimizer state. These can be converted to .pt/.nnue or used directory for further training.
        - **run_1** - each run gets a separate directory, and it is possible to do multiple runs per experiment. If that's the case then multiple "run_\*" directories are present.
          - **...**
        - **...**
    - **experiment_2**
      - **...**
    - **...**

## Basic behaviour switches

TODO: from scratch/continue/retrain

## Example invocation

TODO: use an example invocation (different than in the repo, closer to master) and explain each thing separately. Provide equivalent linux invocation.