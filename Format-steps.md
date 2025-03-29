When the command is executed, values of different types are generated for each mode. In all cases, the output is sent to standard output or a file, so it is converted to some form (mainly a string).

The conversion method can be specified as an option, but since multiple options can be specified, the order of processing defines the specification.

## steps

The values are converted in the following order.

1. Value generation for each mode

1. `--list` if `--pickle` is specified
    - see also [#273](../issues/273)

1. `--pickle`: Any to bytes
    - implemented in [#273](../issues/273)

1. `--base64`: bytes to str
    - implemented in [#30](../issues/30)

1. `--iso` and `--fmt`: Any to str

1. `--list` if `--pickle` is NOT specified

1. final print (--repeat)
    - `--pprint`
        - see also [#272](../issues/272)
    - `--repr`
    - write as binary data
    - `--json`
    - print as is (same to `str()`)