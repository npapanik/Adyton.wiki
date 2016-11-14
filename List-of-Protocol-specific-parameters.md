[This page is under construction. Frequent updates are expected.]

This page contains a list of protocol specific parameters that can be used for a more detailed customization through the -PROFILE option.
 
## PRoPHET
| Parameter ID      | Valid Values      | Default Value | Description                                                      |
| :----------------:|:-----------------:|:-------------:|:----------------------------------------------------------------:|
| DPT               | v1, v2, v3        | v3            | Defines the protocol version. There are three published versions: [v1](http://dx.doi.org/10.1145/961268.961272), [v2](http://dx.doi.org/10.1145/2030652.2030661) and [v3](https://datatracker.ietf.org/doc/rfc6693/) the latest RFC version |
| DPT_Pinit         | &#8476; &#8712; [0,1] | 0.5           | Determines the Pinit parameter of the [protocol](https://datatracker.ietf.org/doc/rfc6693/) |
| DPT_Pmin          | &#8476; &#8712; [0,1] | 0.1           | Determines the Pmin parameter of the [protocol](https://datatracker.ietf.org/doc/rfc6693/) |
| DPT_Pmax          | &#8476; &#8712; [0,1] | 0.7           | Determines the Pmax parameter of the [protocol](https://datatracker.ietf.org/doc/rfc6693/) |
| DPT_beta          | &#8476; &#8712; [0,1] | 0.9           | Determines the beta parameter of the [protocol](https://datatracker.ietf.org/doc/rfc6693/) |
| DPT_gamma         | &#8476; &#8712; [0,1] | 0.999         | Determines the gamma parameter of the [protocol](https://datatracker.ietf.org/doc/rfc6693/) |
| DPT_delta         | &#8476; &#8712; [0,1] | 0.01          | Determines the delta parameter of the [protocol](https://datatracker.ietf.org/doc/rfc6693/) |
| DPT_agingTimeUnit | &#8476; , >0   | 3600.0        | Determines the time unit (in secs) used for ageing the metric. Used for calculating K in the [protocol](https://datatracker.ietf.org/doc/rfc6693/) |

## SimBet
| Parameter ID      | Valid Values      | Default Value | Description                                                      |
| :----------------:|:-----------------:|:-------------:|:----------------------------------------------------------------:|
| AggregationType   | MF, MR            | -             | Contact graph aggregation techniques discussed [here](http://dx.doi.org/10.1109/INFCOM.2010.5462135) |
| Density           | &#8476; &#8712; [0,1] | -             | The target density for the contact aggregation graph  |
Note: By default SimBet does not use a contact graph aggregation technique. This is equivalent to setting the Density value equal  to 1.0 for both contact aggregation techniques or not using the -PROFILE option at all. 