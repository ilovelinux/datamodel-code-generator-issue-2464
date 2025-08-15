# Fixed with [PR #2465](https://github.com/koxudaxi/datamodel-code-generator/pull/2465)

## [datamodel-code-generator](https://github.com/koxudaxi/datamodel-code-generator/) reproducible example for [issue #2464](https://github.com/koxudaxi/datamodel-code-generator/issues/2464) and [issue #1466](ilovelinux/datamodel-code-generator-issue-2460)

|Inputs|Outputs|
|-|-|
|[inputs/commons.json](inputs/commons.json)|[outputs/commons.py](outputs/commons.py)|
|[inputs/forwarding.json](inputs/forwarding.json)|[outputs/forwarding.py](outputs/forwarding.py)|
|[inputs/schema.json](inputs/schema.json)|[outputs/schema.py](outputs/schema.py)|

[Debug logs HERE](debug_logs.txt)

### Description of the problem

- I use `collapse-root-models = True`
- I have `pets` -> $ref -> `forwardingArray` -> $ref -> `customArray`
- I try to generate the models

### Goal

The generated models should be valid.

### Issue

1. `commons.py` has no definition other than the Root
2. `forwarding.py` has no definition other than the Root
3. `schema.py` is referencing `CustomArray` which hasn't been generated either in `commons.py` nor in `schema.py`

The output file is invalid.

### Generate models

```sh
$ pip install -r requirements.txt
$ datamodel-codegen
```