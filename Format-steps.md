## steps

1. Value generation for each mode

1. `--pickle`: Any to bytes
    - implemented in [#273](../issues/273)

1. `--base64`: bytes to str
    - implemented in [#30](../issues/30)

1. `--iso` and `--fmt`: Any to str

1. final print
    - `--pprint`
        - see also [#272](../issues/272)
    - `--repr`
    - write as binary data
    - `--json`
    - print as is (same to `str()`)