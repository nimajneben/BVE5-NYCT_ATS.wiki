## Binary Representation of signal features
* Type (one head, two head, or three head) (2 binary values)
* One-shot GT lamp (present, lit?) (2 binary values)
* Two-shot GT lamp (present, display S or D, lit?) (3 binary values)
* ST Lamp (present, 5,10,15,20,25,30,35) (4 binary values)
* Third Yellow lamp (present, lit?) (2 binary values)

* Head 1 Aspect (R,Y,G) (2 binary values)
* Head 2 Aspect (R,Y,G) (2 binary values)
* Head 3 Aspect (R,Y,G) (2 binary values)

Although the BVE5 documentation does not specify a limit to signal indices, assume we have an C-style integer's amount worth (which is a lot anyhow!).

     | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
     32                          16                          0

## Red Signals

| Binary |Signal ID | Signal Description |
|--------|----------|--------------------|
| 00 | 0 |` --R`|
| 01 | 1 |` --R -`|
| 10 | 2 |` --R -`|

