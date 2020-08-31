**Note: the information here is not final and can change at any moment.**

**This is merely my scrapbook for notes.**

**Consult the (upcoming) official documentation when I finally finish it**

Suppose we have a stretch of track. Each section houses a one-shot GT signal.
                     
        ---S----S----S----S
           4    3    2    1

We only need two types of beacons here.

| Beacon # | Beacon # Desc | Beacon Data |
| -------- | ------------- | ----------- |
| 11 | Starts One-Shot GT Timing | Time (in deciseconds) it takes to clear. Add 1000 to the value to denote a chained sequence of timers
| 12 | Ends One-Shot GT Timing | No data. The plugin calculates whether the train did NOT make it to this beacon in the time defined by a previous Beacon 11.

Implementation goes like this:

                    P12  P11
               P12  P11
          P12  P11
        ---S----S----S----S
           4    3    2    1

P11 - Beacon.Put(11,...);
P12 - Beacon.Put(12);