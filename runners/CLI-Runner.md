The CLI-Runner enables you to run the WhampsChallenge on the command line.
It offers the following modes:

## Pipe mode

Assumes that your code can be started as a standalone executable from the commandline and communicates through its `STDIN` and `STDOUT` respectively. `STDERR` is directly routed through to the runners `STDERR`. This can be used for logging and debugging.

In order to run your code using pipe mode, you start the CLI-Runner with the following arguments: \
`WhampsChallenge.Runner.CLI.exe pipe [commandline]` while `[commandline]` is the full commandline to run your executable. \
You should

Please note that this will run all levels your implementation offers and it will kill and restart the program after each run.

## Assembly mode
_(.NET-Only)_

This mode runs all implementations of `IContestEntry` in a .NET-Assembly against all levels it defines.

In order to run your code using assembly mode, you start the CLI-Runner with the following arguments: \


## Entry mode