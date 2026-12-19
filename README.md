# traditional-configurations-USNIC
Traditional encoding configurations used in USNIC.

At the request of the reviewers, we have provided all the traditional encoder configurations used to ensure the reproducibility of the experiments.

## Explanation of parameters
| Parameter | Meaning | Explanation |
| --- | --- | --- |
| QP | Encoder quantization parameter for the last enhancement layer | Determines the overall bitrate range |
| ΔQP | Relative quantization step size | Determines the relative bitrate change between layers. A positive value indicates a reduction in bit rate. |
| HxW | Height x Width | Original image resolution |
| $s$ | Downsampling ratio | Downsampling ratio for the height and width of the current layer relative to the original image |

## Encoder commands
### SHM
**1. Two-layer Spatial Setting**

The $s$ is set to 1.5 and 2.0, and ΔQP is set to $-2$, which corresponds to SHVC CTC.



**2. Two-layer Quality Setting**

ΔQP is set to $4$, which corresponds to SHVC CTC.

**3. Three-layer Spatial Setting**

**4. 8-layer Spatial Setting**

**5. 8-layer Quality Setting**

**6. 8-layer Mixed Setting**


### VTM
**1. Two-layer Spatial Setting**

The $s$ is set to 1.5 and 2.0, and ΔQP is set to $-2$, which corresponds to SHVC CTC.


**2. Two-layer Quality Setting**

ΔQP is set to $4$, which corresponds to SHVC CTC.

**3. Three-layer Spatial Setting**

**4. 8-layer Spatial Setting**

**5. 8-layer Quality Setting**

**6. 8-layer Mixed Setting**
