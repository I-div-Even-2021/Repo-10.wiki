# PUGH CHART
|                          Objectives                         | Weights |
|:-----------------------------------------------------------:|:-------:|
|                         Portability                         |    9    |
|             It should be aesthetically  pleasing            |       7 |
| The materials used must  be hard,durable  and light weight. |       5 |
|                        User friendly                        |    4    |




|                      Design Objectives                     | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
|:----------------------------------------------------------:|:-------:|:--------:|:--------:|:--------:|:--------:|
|                         Portability                        |       9 |  +       | Datum    |  ++      |  -       |
|             It should be aesthetically pleasing            |       7 |  ++      | Datum    |  +       |  +       |
| The materials used must be hard, durable and light weight. |       5 |  +       | Datum    | -        |  +       |
|                        User friendly                       |       4 |  +       | Datum    | -        |  --      |
| Score(+)                                                   |         |       32 |        0 |       25 |       12 |
| Score (-)                                                  |         |        0 |        0 |        9 |       17 |
| Total                                                      |         |       32 |        0 |    16    |       -5 |


## Justification for the given scores
| Design No. |                          Objective                         | Score Allocated |               Justification for the Score               |
|:----------:|:----------------------------------------------------------:|:---------------:|:-------------------------------------------------------:|
|      1     |                         Portability                        |        9        | Easy to move Using wheels                               |
|            |             It should be aesthetically pleasing            |        14       | It has Attractive design                                |
|            | The materials used must be hard, durable and light weight. |        5        | It has compact design                                   |
|            |                        User friendly                       |        4        | easily operatable                                       |
|            |                                                            |                 |                                                         |
|      2     |                         Portability                        |        0        | datum                                                   |
|            |             It should be aesthetically pleasing            |        0        | datum                                                   |
|            | The materials used must be hard, durable and light weight. |        0        | datum                                                   |
|            |                        User friendly                       |        0        | datum                                                   |
|            |                                                            |                 |                                                         |
|      3     |                         Portability                        |        18       | Track system of wheels makes it easier to move          |
|            |             It should be aesthetically pleasing            |        7        | It is good looking                                      |
|            | The materials used must be hard, durable and light weight. |        -5       | some heavy mateials are used                            |
|            |                        User friendly                       |        -4       | There are many units to control                         |
|            |                                                            |                 |                                                         |
|      4     |                         Portability                        |        -9       | due to usage of heavy materials it is difficult to move |
|            |             It should be aesthetically pleasing            |        7        | It is quite good looking                                |
|            | The materials used must be hard, durable and light weight. |        5        | Materials used and quite heavy                          |
|            |                        User friendly                       |        -8       | There are many units to control                         |
|            |                                                            |                 |                                                         |


# PRODUCT ARCHITECTURE
## Function Clustering




| Activity 2.2  : Subsystem List |                |
|:------------------------------:|:--------------:|
|             SL. No.            |    Subsystem   |
|                1               | Handling unit  |
|                2               | Mobile unit    |
|                3               | Interface unit |
|                4               | Casing         |

### Interaction details
| Subsystem 1 | Subsystem 2  | Subsystem 3 | Subsystem 4 |
|-------------|--------------|-------------|-------------|
| Data        |              | ✓           |             |
| Material    |              |             |             |
| Spatial     |       ✓      |             | ✓           |
|             |              |             |             |
| Subsystem 2 |  Subsystem 1 | Subsystem 3 | Subsystem 4 |
| Data        |              | ✓           |             |
| Material    |              |             |             |
| Spatial     | ✓            | ✓           | ✓           |
|             |              |             |             |
| Subsystem 3 |  Subsystem 1 | Subsystem 2 | Subsystem 4 |
| Data        | ✓            | ✓           |             |
| Material    |              |             |             |
| Spatial     |              | ✓           | ✓           |
|             |              |             |             |
| Subsystem 4 | Subsystem 1  | Subsystem 2 | Subsystem 3 |
| Data        |              |             |             |
| Material    |              |             |             |
| Spatial     | ✓            | ✓           | ✓           |



