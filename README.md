# traditional-configurations-USNIC
Traditional encoding configurations used in USNIC.

At the request of the reviewers, we have provided all the traditional encoder configurations used to ensure the reproducibility of the experiments.

## Explanation of parameters
| Parameter | Meaning | Explanation |
| --- | --- | --- |
| QP | Encoder quantization parameter | Determines the overall bitrate range |
| ΔQP | Relative quantization step size | Determines the relative bitrate change between layers |
| HxW | Height x Width | Original image resolution |
| $s$ | Downsampling ratio | Downsampling ratio for the height and width of the current layer relative to the original image |

## Encoder commands
### SHM
1. Two-layer Spatial Setting

The scale_ratio is set to 1.5 and 2.0.



2. Two-layer Quality Setting


### VTM
