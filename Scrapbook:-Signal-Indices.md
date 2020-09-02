## Binary Representation of signal features
* Type (one head, two head, or three head) (2 binary values) `T`
* One-shot GT lamp (present, lit?) (2 binary values) `1G`
* Two-shot GT lamp (present, display S or D, lit?) (3 binary values) `2G`
* ST Lamp (present, 5,10,15,20,25,30,35,lit) (5 binary values) `ST`
* Third Yellow lamp (present, lit?) (2 binary values) `Y`

__Head aspects increase from top to bottom.__

* Head 1 Aspect (R,Y,G) (2 binary values) `H1`
* Head 2 Aspect (R,Y,G) (2 binary values) `H2`
* Head 3 Aspect (R,Y,G) (2 binary values) `H3`

Although the BVE5 documentation does not specify a limit to signal indices, assume we have a C integer's amount worth (which is a lot anyhow!).
 
                            YY1G   STST   S22G   TTH3   H2H1
     | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
     32                          16                          0

![Binary Index](https://i.imgur.com/HaW2Vn9.png)
![Binary Value Representation](https://i.imgur.com/6yKAvL0.png)


## Red Signals

| Binary |Signal ID | Signal Description |
|--------|----------|--------------------|
| 00 | 0 |` --R`|
| 01 | 1 |` --R -`|
| 10 | 2 |` --R -`|

