# traditional-configurations-USNIC

Traditional encoding configurations used in USNIC.

At the request of the reviewers, we have provided all the traditional encoder configurations used to ensure the reproducibility of the experiments.

## Explanation of parameters

| Parameter | Meaning | Explanation |
| --- | --- | --- |
| $qp$ | Quantization parameter value of the last (highest) enhancement layer | Sets the overall bitrate range of one R–D point and serves as the reference QP of all layers |
| $\Delta qp$ | Quantization step between two neighbouring layers | The QP of a lower layer is $qp+k\cdot\Delta qp$ ($k\ge 0$); a positive value means a coarser lower layer and thus a lower bitrate. Some steps are skipped in the mixed setting |
| $H\times W$ | Original image resolution | Height $\times$ width of the input image |
| $s$ | Downsampling ratio | The current layer is coded at $H/s \times W/s$; $s=1$ means the original resolution |
| $i$ | Layer index | Layer 0 is the lowest layer and the last layer is the highest (last enhancement) layer |
| $input_i$ | Input of layer $i$ | YUV file of layer $i$ at resolution $H/s \times W/s$ |
| $rec_i$, $rec$ | Reconstruction | SHM writes one reconstruction file per layer ($rec_i$); VTM writes a single file ($rec$) containing all layers |

In all commands below, $qp$ denotes the QP of the last enhancement layer, $H$ and $W$ denote the original resolution, `input_i.yuv` is the input of layer $i$, and `rec_i.yuv` / `rec.yuv` are the reconstruction files.

## Encoder commands

### SHM

**1. Two-layer Spatial Setting**

The $s$ is set to 1.5 and 2.0, and $\Delta qp$ is set to $-2$, which corresponds to SHVC CTC.

| Layer $i$ | $s$ | Height $\times$ Width | QP |
| --- | --- | --- | --- |
| 0 | 1.5 | $H/1.5 \times W/1.5$ | $qp+\Delta qp$ |
| 1 | 1 | $H \times W$ | $qp$ |

```
TAppEncoderStatic -c cfg/SHM/encoder_intra_scalable_2ls.cfg \
--NumLayers=2 --NonHEVCBase=0 --ScalabilityMask1=0 --ScalabilityMask2=1 --ScalabilityMask3=0 --AdaptiveResolutionChange=0 --SkipPictureAtArcSwitch=0 --MaxTidRefPresentFlag=1 --CrossLayerPictureTypeAlignFlag=1 --CrossLayerIrapAlignFlag=1 --SEIDecodedPictureHash=1 --FrameSkip=0 --FramesToBeEncoded=1 \
--Level0=4.1 --Level1=3.1 --Level2=4.1 --MaxTidIlRefPicsPlus10=7 \
--InputFile0=input0.yuv --InputBitDepth0=8 --RepFormatIdx0=0 --ConformanceMode0=1 --LayerPTLIndex0=1 --IntraPeriod0=1 --SourceWidth0=W/1.5 --SourceHeight0=H/1.5 --QP0=qp+Δqp --ReconFile0=rec0.yuv \
--InputFile1=input1.yuv --InputBitDepth1=8 --NumSamplePredRefLayers1=1 --SamplePredRefLayerIds1=0 --NumMotionPredRefLayers1=1 --MotionPredRefLayerIds1=0 --NumActiveRefLayers1=1 --PredLayerIds1=0 --NumRefLocationOffsets1=1 --RefLocationOffsetLayerId1=0 --ScaledRefLayerOffsetPresentFlag1=0 --RefRegionOffsetPresentFlag1=1 --RefRegionBottomOffset1=2 --ResamplePhaseSetPresentFlag1=0 --RepFormatIdx1=1 --ConformanceMode1=1 --LayerPTLIndex1=2 --IntraPeriod1=1 --SourceWidth1=W --SourceHeight1=H --QP1=qp --ReconFile1=rec1.yuv \
--NumLayerSets=2 --NumLayerInIdList1=2 --LayerSetLayerIdList1="0 1" --NumAddLayerSets=0 --NumOutputLayerSets=2 --DefaultTargetOutputLayerIdc=1 --NumOutputLayersInOutputLayerSet=1 --ListOfOutputLayers1=1 --ListOfProfileTierLevelOls1="1 2" \
--BitstreamFile=out.bin > output.log
```

For $s=2.0$, replace $H/1.5$ and $W/1.5$ by $H/2$ and $W/2$; all other parameters are unchanged.

**2. Two-layer Quality Setting**

$\Delta qp$ is set to 2, which corresponds to SHVC CTC.

| Layer $i$ | $s$ | Height $\times$ Width | QP |
| --- | --- | --- | --- |
| 0 | 1 | $H \times W$ | $qp+\Delta qp$ |
| 1 | 1 | $H \times W$ | $qp$ |

```
TAppEncoderStatic -c cfg/SHM/encoder_intra_scalable_2ls.cfg \
--NumLayers=2 --NonHEVCBase=0 --ScalabilityMask1=0 --ScalabilityMask2=1 --ScalabilityMask3=0 --AdaptiveResolutionChange=0 --SkipPictureAtArcSwitch=0 --MaxTidRefPresentFlag=1 --CrossLayerPictureTypeAlignFlag=1 --CrossLayerIrapAlignFlag=1 --SEIDecodedPictureHash=1 --FrameSkip=0 --FramesToBeEncoded=1 \
--Level0=4.1 --Level1=3.1 --Level2=4.1 --MaxTidIlRefPicsPlus10=7 \
--InputFile0=input0.yuv --InputBitDepth0=8 --RepFormatIdx0=0 --ConformanceMode0=1 --LayerPTLIndex0=1 --IntraPeriod0=1 --SourceWidth0=W --SourceHeight0=H --QP0=qp+Δqp --ReconFile0=rec0.yuv \
--InputFile1=input1.yuv --InputBitDepth1=8 --NumSamplePredRefLayers1=1 --SamplePredRefLayerIds1=0 --NumMotionPredRefLayers1=1 --MotionPredRefLayerIds1=0 --NumActiveRefLayers1=1 --PredLayerIds1=0 --NumRefLocationOffsets1=1 --RefLocationOffsetLayerId1=0 --ScaledRefLayerOffsetPresentFlag1=0 --RefRegionOffsetPresentFlag1=1 --RefRegionBottomOffset1=2 --ResamplePhaseSetPresentFlag1=0 --RepFormatIdx1=1 --ConformanceMode1=1 --LayerPTLIndex1=2 --IntraPeriod1=1 --SourceWidth1=W --SourceHeight1=H --QP1=qp --ReconFile1=rec1.yuv \
--NumLayerSets=2 --NumLayerInIdList1=2 --LayerSetLayerIdList1="0 1" --NumAddLayerSets=0 --NumOutputLayerSets=2 --DefaultTargetOutputLayerIdc=1 --NumOutputLayersInOutputLayerSet=1 --ListOfOutputLayers1=1 --ListOfProfileTierLevelOls1="1 2" \
--BitstreamFile=out.bin > output.log
```

**3. Three-layer Spatial Setting**

The $s$ is set to 4, 2 and 1, and $\Delta qp$ is set to 0.

| Layer $i$ | $s$ | Height $\times$ Width | QP |
| --- | --- | --- | --- |
| 0 | 4 | $H/4 \times W/4$ | $qp$ |
| 1 | 2 | $H/2 \times W/2$ | $qp$ |
| 2 | 1 | $H \times W$ | $qp$ |

```
TAppEncoderStatic -c cfg/SHM/encoder_intra_scalable_3ls.cfg \
--NumLayers=3 --NonHEVCBase=0 --ScalabilityMask1=0 --ScalabilityMask2=1 --ScalabilityMask3=0 --AdaptiveResolutionChange=0 --SkipPictureAtArcSwitch=0 --MaxTidRefPresentFlag=1 --CrossLayerPictureTypeAlignFlag=1 --CrossLayerIrapAlignFlag=1 --SEIDecodedPictureHash=1 --FrameSkip=0 --FramesToBeEncoded=1 \
--Level0=4.1 --Level1=4.1 --Level2=4.1 --Level3=4.1 --MaxTidIlRefPicsPlus10=1 \
--InputFile0=input0.yuv --InputBitDepth0=8 --InternalBitDepth0=8 --RepFormatIdx0=0 --ConformanceMode0=1 --LayerPTLIndex0=1 --IntraPeriod0=1 --SourceWidth0=W/4 --SourceHeight0=H/4 --QP0=qp --ReconFile0=rec0.yuv \
--InputFile1=input1.yuv --InputBitDepth1=8 --InternalBitDepth1=8 --NumSamplePredRefLayers1=1 --SamplePredRefLayerIds1=0 --NumMotionPredRefLayers1=1 --MotionPredRefLayerIds1=0 --NumActiveRefLayers1=1 --PredLayerIds1=0 --RepFormatIdx1=1 --ConformanceMode1=1 --LayerPTLIndex1=2 --IntraPeriod1=1 --SourceWidth1=W/2 --SourceHeight1=H/2 --QP1=qp --ReconFile1=rec1.yuv \
--InputFile2=input2.yuv --InputBitDepth2=8 --InternalBitDepth2=8 --NumSamplePredRefLayers2=1 --SamplePredRefLayerIds2=1 --NumMotionPredRefLayers2=1 --MotionPredRefLayerIds2=1 --NumActiveRefLayers2=1 --PredLayerIds2=0 --RepFormatIdx2=2 --ConformanceMode2=1 --LayerPTLIndex2=3 --IntraPeriod2=1 --SourceWidth2=W --SourceHeight2=H --QP2=qp --ReconFile2=rec2.yuv \
--NumLayerSets=3 --NumLayerInIdList1=2 --LayerSetLayerIdList1="0 1" --NumLayerInIdList2=3 --LayerSetLayerIdList2="0 1 2" --NumAddLayerSets=0 --NumOutputLayerSets=3 --DefaultTargetOutputLayerIdc=1 --NumOutputLayersInOutputLayerSet="1 1" --ListOfOutputLayers1=1 --ListOfProfileTierLevelOls1="1 2" --ListOfOutputLayers2=2 --ListOfProfileTierLevelOls2="1 2 2" \
--BitstreamFile=out.bin > output.log
```

**4. 8-layer Spatial Setting**

The 8 layers span a total downsampling range of 16, with $s$ = 16, 12, 8, 6, 4, 3, 1.5 and 1, and $\Delta qp$ is set to 0.

| Layer $i$ | $s$ | Height $\times$ Width | QP |
| --- | --- | --- | --- |
| 0 | 16 | $H/16 \times W/16$ | $qp$ |
| 1 | 12 | $H/12 \times W/12$ | $qp$ |
| 2 | 8 | $H/8 \times W/8$ | $qp$ |
| 3 | 6 | $H/6 \times W/6$ | $qp$ |
| 4 | 4 | $H/4 \times W/4$ | $qp$ |
| 5 | 3 | $H/3 \times W/3$ | $qp$ |
| 6 | 1.5 | $H/1.5 \times W/1.5$ | $qp$ |
| 7 | 1 | $H \times W$ | $qp$ |

```
TAppEncoderStatic -c cfg/SHM/encoder_intra_scalable_8ls.cfg \
--NumLayers=8 --NonHEVCBase=0 --ScalabilityMask1=0 --ScalabilityMask2=1 --ScalabilityMask3=0 --AdaptiveResolutionChange=0 --SkipPictureAtArcSwitch=0 --MaxTidRefPresentFlag=1 --CrossLayerPictureTypeAlignFlag=1 --CrossLayerIrapAlignFlag=1 --SEIDecodedPictureHash=1 --FrameSkip=0 --FramesToBeEncoded=1 \
--Level0=4.1 --Level1=4.1 --Level2=4.1 --Level3=4.1 --Level4=4.1 --Level5=4.1 --Level6=4.1 --Level7=4.1 --Level8=4.1 --MaxTidIlRefPicsPlus10=1 \
--InputFile0=input0.yuv --InputBitDepth0=8 --InternalBitDepth0=8 --RepFormatIdx0=0 --ConformanceMode0=1 --LayerPTLIndex0=1 --IntraPeriod0=1 --SourceWidth0=W/16 --SourceHeight0=H/16 --QP0=qp --ReconFile0=rec0.yuv \
--InputFile1=input1.yuv --InputBitDepth1=8 --InternalBitDepth1=8 --NumSamplePredRefLayers1=1 --SamplePredRefLayerIds1=0 --NumMotionPredRefLayers1=1 --MotionPredRefLayerIds1=0 --NumActiveRefLayers1=1 --PredLayerIds1=0 --RepFormatIdx1=1 --ConformanceMode1=1 --LayerPTLIndex1=2 --IntraPeriod1=1 --SourceWidth1=W/12 --SourceHeight1=H/12 --QP1=qp --ReconFile1=rec1.yuv \
--InputFile2=input2.yuv --InputBitDepth2=8 --InternalBitDepth2=8 --NumSamplePredRefLayers2=1 --SamplePredRefLayerIds2=1 --NumMotionPredRefLayers2=1 --MotionPredRefLayerIds2=1 --NumActiveRefLayers2=1 --PredLayerIds2=0 --RepFormatIdx2=2 --ConformanceMode2=1 --LayerPTLIndex2=3 --IntraPeriod2=1 --SourceWidth2=W/8 --SourceHeight2=H/8 --QP2=qp --ReconFile2=rec2.yuv \
--InputFile3=input3.yuv --InputBitDepth3=8 --InternalBitDepth3=8 --NumSamplePredRefLayers3=1 --SamplePredRefLayerIds3=2 --NumMotionPredRefLayers3=1 --MotionPredRefLayerIds3=2 --NumActiveRefLayers3=1 --PredLayerIds3=0 --RepFormatIdx3=3 --ConformanceMode3=1 --LayerPTLIndex3=4 --IntraPeriod3=1 --SourceWidth3=W/6 --SourceHeight3=H/6 --QP3=qp --ReconFile3=rec3.yuv \
--InputFile4=input4.yuv --InputBitDepth4=8 --InternalBitDepth4=8 --NumSamplePredRefLayers4=1 --SamplePredRefLayerIds4=3 --NumMotionPredRefLayers4=1 --MotionPredRefLayerIds4=3 --NumActiveRefLayers4=1 --PredLayerIds4=0 --RepFormatIdx4=4 --ConformanceMode4=1 --LayerPTLIndex4=5 --IntraPeriod4=1 --SourceWidth4=W/4 --SourceHeight4=H/4 --QP4=qp --ReconFile4=rec4.yuv \
--InputFile5=input5.yuv --InputBitDepth5=8 --InternalBitDepth5=8 --NumSamplePredRefLayers5=1 --SamplePredRefLayerIds5=4 --NumMotionPredRefLayers5=1 --MotionPredRefLayerIds5=4 --NumActiveRefLayers5=1 --PredLayerIds5=0 --RepFormatIdx5=5 --ConformanceMode5=1 --LayerPTLIndex5=6 --IntraPeriod5=1 --SourceWidth5=W/3 --SourceHeight5=H/3 --QP5=qp --ReconFile5=rec5.yuv \
--InputFile6=input6.yuv --InputBitDepth6=8 --InternalBitDepth6=8 --NumSamplePredRefLayers6=1 --SamplePredRefLayerIds6=5 --NumMotionPredRefLayers6=1 --MotionPredRefLayerIds6=5 --NumActiveRefLayers6=1 --PredLayerIds6=0 --RepFormatIdx6=6 --ConformanceMode6=1 --LayerPTLIndex6=7 --IntraPeriod6=1 --SourceWidth6=W/1.5 --SourceHeight6=H/1.5 --QP6=qp --ReconFile6=rec6.yuv \
--InputFile7=input7.yuv --InputBitDepth7=8 --InternalBitDepth7=8 --NumSamplePredRefLayers7=1 --SamplePredRefLayerIds7=6 --NumMotionPredRefLayers7=1 --MotionPredRefLayerIds7=6 --NumActiveRefLayers7=1 --PredLayerIds7=0 --RepFormatIdx7=7 --ConformanceMode7=1 --LayerPTLIndex7=8 --IntraPeriod7=1 --SourceWidth7=W --SourceHeight7=H --QP7=qp --ReconFile7=rec7.yuv \
--NumLayerSets=8 --NumLayerInIdList1=2 --LayerSetLayerIdList1="0 1" --NumLayerInIdList2=3 --LayerSetLayerIdList2="0 1 2" --NumLayerInIdList3=4 --LayerSetLayerIdList3="0 1 2 3" --NumLayerInIdList4=5 --LayerSetLayerIdList4="0 1 2 3 4" --NumLayerInIdList5=6 --LayerSetLayerIdList5="0 1 2 3 4 5" --NumLayerInIdList6=7 --LayerSetLayerIdList6="0 1 2 3 4 5 6" --NumLayerInIdList7=8 --LayerSetLayerIdList7="0 1 2 3 4 5 6 7" \
--NumAddLayerSets=0 --NumOutputLayerSets=8 --DefaultTargetOutputLayerIdc=1 --NumOutputLayersInOutputLayerSet="1 1 1 1 1 1 1" \
--ListOfOutputLayers1=1 --ListOfOutputLayers2=2 --ListOfOutputLayers3=3 --ListOfOutputLayers4=4 --ListOfOutputLayers5=5 --ListOfOutputLayers6=6 --ListOfOutputLayers7=7 \
--ListOfProfileTierLevelOls1="1 2" --ListOfProfileTierLevelOls2="1 2 2" --ListOfProfileTierLevelOls3="1 2 2 2" --ListOfProfileTierLevelOls4="1 2 2 2 2" --ListOfProfileTierLevelOls5="1 2 2 2 2 2" --ListOfProfileTierLevelOls6="1 2 2 2 2 2 2" --ListOfProfileTierLevelOls7="1 2 2 2 2 2 2 2" \
--BitstreamFile=out.bin > output.log
```

**5. 8-layer Quality Setting**

The $s$ is kept as 1, and $\Delta qp$ is set to 1.

| Layer $i$ | $s$ | Height $\times$ Width | QP |
| --- | --- | --- | --- |
| 0 | 1 | $H \times W$ | $qp+7\Delta qp$ |
| 1 | 1 | $H \times W$ | $qp+6\Delta qp$ |
| 2 | 1 | $H \times W$ | $qp+5\Delta qp$ |
| 3 | 1 | $H \times W$ | $qp+4\Delta qp$ |
| 4 | 1 | $H \times W$ | $qp+3\Delta qp$ |
| 5 | 1 | $H \times W$ | $qp+2\Delta qp$ |
| 6 | 1 | $H \times W$ | $qp+\Delta qp$ |
| 7 | 1 | $H \times W$ | $qp$ |

```
TAppEncoderStatic -c cfg/SHM/encoder_intra_scalable_8ls.cfg \
--NumLayers=8 --NonHEVCBase=0 --ScalabilityMask1=0 --ScalabilityMask2=1 --ScalabilityMask3=0 --AdaptiveResolutionChange=0 --SkipPictureAtArcSwitch=0 --MaxTidRefPresentFlag=1 --CrossLayerPictureTypeAlignFlag=1 --CrossLayerIrapAlignFlag=1 --SEIDecodedPictureHash=1 --FrameSkip=0 --FramesToBeEncoded=1 \
--Level0=4.1 --Level1=4.1 --Level2=4.1 --Level3=4.1 --Level4=4.1 --Level5=4.1 --Level6=4.1 --Level7=4.1 --Level8=4.1 --MaxTidIlRefPicsPlus10=1 \
--InputFile0=input0.yuv --InputBitDepth0=8 --InternalBitDepth0=8 --RepFormatIdx0=0 --ConformanceMode0=1 --LayerPTLIndex0=1 --IntraPeriod0=1 --SourceWidth0=W --SourceHeight0=H --QP0=qp+7Δqp --ReconFile0=rec0.yuv \
--InputFile1=input1.yuv --InputBitDepth1=8 --InternalBitDepth1=8 --NumSamplePredRefLayers1=1 --SamplePredRefLayerIds1=0 --NumMotionPredRefLayers1=1 --MotionPredRefLayerIds1=0 --NumActiveRefLayers1=1 --PredLayerIds1=0 --RepFormatIdx1=1 --ConformanceMode1=1 --LayerPTLIndex1=2 --IntraPeriod1=1 --SourceWidth1=W --SourceHeight1=H --QP1=qp+6Δqp --ReconFile1=rec1.yuv \
--InputFile2=input2.yuv --InputBitDepth2=8 --InternalBitDepth2=8 --NumSamplePredRefLayers2=1 --SamplePredRefLayerIds2=1 --NumMotionPredRefLayers2=1 --MotionPredRefLayerIds2=1 --NumActiveRefLayers2=1 --PredLayerIds2=0 --RepFormatIdx2=2 --ConformanceMode2=1 --LayerPTLIndex2=3 --IntraPeriod2=1 --SourceWidth2=W --SourceHeight2=H --QP2=qp+5Δqp --ReconFile2=rec2.yuv \
--InputFile3=input3.yuv --InputBitDepth3=8 --InternalBitDepth3=8 --NumSamplePredRefLayers3=1 --SamplePredRefLayerIds3=2 --NumMotionPredRefLayers3=1 --MotionPredRefLayerIds3=2 --NumActiveRefLayers3=1 --PredLayerIds3=0 --RepFormatIdx3=3 --ConformanceMode3=1 --LayerPTLIndex3=4 --IntraPeriod3=1 --SourceWidth3=W --SourceHeight3=H --QP3=qp+4Δqp --ReconFile3=rec3.yuv \
--InputFile4=input4.yuv --InputBitDepth4=8 --InternalBitDepth4=8 --NumSamplePredRefLayers4=1 --SamplePredRefLayerIds4=3 --NumMotionPredRefLayers4=1 --MotionPredRefLayerIds4=3 --NumActiveRefLayers4=1 --PredLayerIds4=0 --RepFormatIdx4=4 --ConformanceMode4=1 --LayerPTLIndex4=5 --IntraPeriod4=1 --SourceWidth4=W --SourceHeight4=H --QP4=qp+3Δqp --ReconFile4=rec4.yuv \
--InputFile5=input5.yuv --InputBitDepth5=8 --InternalBitDepth5=8 --NumSamplePredRefLayers5=1 --SamplePredRefLayerIds5=4 --NumMotionPredRefLayers5=1 --MotionPredRefLayerIds5=4 --NumActiveRefLayers5=1 --PredLayerIds5=0 --RepFormatIdx5=5 --ConformanceMode5=1 --LayerPTLIndex5=6 --IntraPeriod5=1 --SourceWidth5=W --SourceHeight5=H --QP5=qp+2Δqp --ReconFile5=rec5.yuv \
--InputFile6=input6.yuv --InputBitDepth6=8 --InternalBitDepth6=8 --NumSamplePredRefLayers6=1 --SamplePredRefLayerIds6=5 --NumMotionPredRefLayers6=1 --MotionPredRefLayerIds6=5 --NumActiveRefLayers6=1 --PredLayerIds6=0 --RepFormatIdx6=6 --ConformanceMode6=1 --LayerPTLIndex6=7 --IntraPeriod6=1 --SourceWidth6=W --SourceHeight6=H --QP6=qp+Δqp --ReconFile6=rec6.yuv \
--InputFile7=input7.yuv --InputBitDepth7=8 --InternalBitDepth7=8 --NumSamplePredRefLayers7=1 --SamplePredRefLayerIds7=6 --NumMotionPredRefLayers7=1 --MotionPredRefLayerIds7=6 --NumActiveRefLayers7=1 --PredLayerIds7=0 --RepFormatIdx7=7 --ConformanceMode7=1 --LayerPTLIndex7=8 --IntraPeriod7=1 --SourceWidth7=W --SourceHeight7=H --QP7=qp --ReconFile7=rec7.yuv \
--NumLayerSets=8 --NumLayerInIdList1=2 --LayerSetLayerIdList1="0 1" --NumLayerInIdList2=3 --LayerSetLayerIdList2="0 1 2" --NumLayerInIdList3=4 --LayerSetLayerIdList3="0 1 2 3" --NumLayerInIdList4=5 --LayerSetLayerIdList4="0 1 2 3 4" --NumLayerInIdList5=6 --LayerSetLayerIdList5="0 1 2 3 4 5" --NumLayerInIdList6=7 --LayerSetLayerIdList6="0 1 2 3 4 5 6" --NumLayerInIdList7=8 --LayerSetLayerIdList7="0 1 2 3 4 5 6 7" \
--NumAddLayerSets=0 --NumOutputLayerSets=8 --DefaultTargetOutputLayerIdc=1 --NumOutputLayersInOutputLayerSet="1 1 1 1 1 1 1" \
--ListOfOutputLayers1=1 --ListOfOutputLayers2=2 --ListOfOutputLayers3=3 --ListOfOutputLayers4=4 --ListOfOutputLayers5=5 --ListOfOutputLayers6=6 --ListOfOutputLayers7=7 \
--ListOfProfileTierLevelOls1="1 2" --ListOfProfileTierLevelOls2="1 2 2" --ListOfProfileTierLevelOls3="1 2 2 2" --ListOfProfileTierLevelOls4="1 2 2 2 2" --ListOfProfileTierLevelOls5="1 2 2 2 2 2" --ListOfProfileTierLevelOls6="1 2 2 2 2 2 2" --ListOfProfileTierLevelOls7="1 2 2 2 2 2 2 2" \
--BitstreamFile=out.bin > output.log
```

**6. 8-layer Mixed Setting**

The eight layers are organized into three spatial levels ($s=4$ for layers 0–1, $s=2$ for layers 2–4, and $s=1$ for layers 5–7). The quantization offset grows by $\Delta qp$ from one layer to the next, except at the two spatial transitions (layers 1–2 and layers 4–5), where the QP is kept unchanged.

| Layer $i$ | $s$ | Height $\times$ Width | QP |
| --- | --- | --- | --- |
| 0 | 4 | $H/4 \times W/4$ | $qp+5\Delta qp$ |
| 1 | 4 | $H/4 \times W/4$ | $qp+4\Delta qp$ |
| 2 | 2 | $H/2 \times W/2$ | $qp+4\Delta qp$ |
| 3 | 2 | $H/2 \times W/2$ | $qp+3\Delta qp$ |
| 4 | 2 | $H/2 \times W/2$ | $qp+2\Delta qp$ |
| 5 | 1 | $H \times W$ | $qp+2\Delta qp$ |
| 6 | 1 | $H \times W$ | $qp+\Delta qp$ |
| 7 | 1 | $H \times W$ | $qp$ |

```
TAppEncoderStatic -c cfg/SHM/encoder_intra_scalable_8ls.cfg \
--NumLayers=8 --NonHEVCBase=0 --ScalabilityMask1=0 --ScalabilityMask2=1 --ScalabilityMask3=0 --AdaptiveResolutionChange=0 --SkipPictureAtArcSwitch=0 --MaxTidRefPresentFlag=1 --CrossLayerPictureTypeAlignFlag=1 --CrossLayerIrapAlignFlag=1 --SEIDecodedPictureHash=1 --FrameSkip=0 --FramesToBeEncoded=1 \
--Level0=4.1 --Level1=4.1 --Level2=4.1 --Level3=4.1 --Level4=4.1 --Level5=4.1 --Level6=4.1 --Level7=4.1 --Level8=4.1 --MaxTidIlRefPicsPlus10=1 \
--InputFile0=input0.yuv --InputBitDepth0=8 --InternalBitDepth0=8 --RepFormatIdx0=0 --ConformanceMode0=1 --LayerPTLIndex0=1 --IntraPeriod0=1 --SourceWidth0=W/4 --SourceHeight0=H/4 --QP0=qp+5Δqp --ReconFile0=rec0.yuv \
--InputFile1=input1.yuv --InputBitDepth1=8 --InternalBitDepth1=8 --NumSamplePredRefLayers1=1 --SamplePredRefLayerIds1=0 --NumMotionPredRefLayers1=1 --MotionPredRefLayerIds1=0 --NumActiveRefLayers1=1 --PredLayerIds1=0 --RepFormatIdx1=1 --ConformanceMode1=1 --LayerPTLIndex1=2 --IntraPeriod1=1 --SourceWidth1=W/4 --SourceHeight1=H/4 --QP1=qp+4Δqp --ReconFile1=rec1.yuv \
--InputFile2=input2.yuv --InputBitDepth2=8 --InternalBitDepth2=8 --NumSamplePredRefLayers2=1 --SamplePredRefLayerIds2=1 --NumMotionPredRefLayers2=1 --MotionPredRefLayerIds2=1 --NumActiveRefLayers2=1 --PredLayerIds2=0 --RepFormatIdx2=2 --ConformanceMode2=1 --LayerPTLIndex2=3 --IntraPeriod2=1 --SourceWidth2=W/2 --SourceHeight2=H/2 --QP2=qp+4Δqp --ReconFile2=rec2.yuv \
--InputFile3=input3.yuv --InputBitDepth3=8 --InternalBitDepth3=8 --NumSamplePredRefLayers3=1 --SamplePredRefLayerIds3=2 --NumMotionPredRefLayers3=1 --MotionPredRefLayerIds3=2 --NumActiveRefLayers3=1 --PredLayerIds3=0 --RepFormatIdx3=3 --ConformanceMode3=1 --LayerPTLIndex3=4 --IntraPeriod3=1 --SourceWidth3=W/2 --SourceHeight3=H/2 --QP3=qp+3Δqp --ReconFile3=rec3.yuv \
--InputFile4=input4.yuv --InputBitDepth4=8 --InternalBitDepth4=8 --NumSamplePredRefLayers4=1 --SamplePredRefLayerIds4=3 --NumMotionPredRefLayers4=1 --MotionPredRefLayerIds4=3 --NumActiveRefLayers4=1 --PredLayerIds4=0 --RepFormatIdx4=4 --ConformanceMode4=1 --LayerPTLIndex4=5 --IntraPeriod4=1 --SourceWidth4=W/2 --SourceHeight4=H/2 --QP4=qp+2Δqp --ReconFile4=rec4.yuv \
--InputFile5=input5.yuv --InputBitDepth5=8 --InternalBitDepth5=8 --NumSamplePredRefLayers5=1 --SamplePredRefLayerIds5=4 --NumMotionPredRefLayers5=1 --MotionPredRefLayerIds5=4 --NumActiveRefLayers5=1 --PredLayerIds5=0 --RepFormatIdx5=5 --ConformanceMode5=1 --LayerPTLIndex5=6 --IntraPeriod5=1 --SourceWidth5=W --SourceHeight5=H --QP5=qp+2Δqp --ReconFile5=rec5.yuv \
--InputFile6=input6.yuv --InputBitDepth6=8 --InternalBitDepth6=8 --NumSamplePredRefLayers6=1 --SamplePredRefLayerIds6=5 --NumMotionPredRefLayers6=1 --MotionPredRefLayerIds6=5 --NumActiveRefLayers6=1 --PredLayerIds6=0 --RepFormatIdx6=6 --ConformanceMode6=1 --LayerPTLIndex6=7 --IntraPeriod6=1 --SourceWidth6=W --SourceHeight6=H --QP6=qp+Δqp --ReconFile6=rec6.yuv \
--InputFile7=input7.yuv --InputBitDepth7=8 --InternalBitDepth7=8 --NumSamplePredRefLayers7=1 --SamplePredRefLayerIds7=6 --NumMotionPredRefLayers7=1 --MotionPredRefLayerIds7=6 --NumActiveRefLayers7=1 --PredLayerIds7=0 --RepFormatIdx7=7 --ConformanceMode7=1 --LayerPTLIndex7=8 --IntraPeriod7=1 --SourceWidth7=W --SourceHeight7=H --QP7=qp --ReconFile7=rec7.yuv \
--NumLayerSets=8 --NumLayerInIdList1=2 --LayerSetLayerIdList1="0 1" --NumLayerInIdList2=3 --LayerSetLayerIdList2="0 1 2" --NumLayerInIdList3=4 --LayerSetLayerIdList3="0 1 2 3" --NumLayerInIdList4=5 --LayerSetLayerIdList4="0 1 2 3 4" --NumLayerInIdList5=6 --LayerSetLayerIdList5="0 1 2 3 4 5" --NumLayerInIdList6=7 --LayerSetLayerIdList6="0 1 2 3 4 5 6" --NumLayerInIdList7=8 --LayerSetLayerIdList7="0 1 2 3 4 5 6 7" \
--NumAddLayerSets=0 --NumOutputLayerSets=8 --DefaultTargetOutputLayerIdc=1 --NumOutputLayersInOutputLayerSet="1 1 1 1 1 1 1" \
--ListOfOutputLayers1=1 --ListOfOutputLayers2=2 --ListOfOutputLayers3=3 --ListOfOutputLayers4=4 --ListOfOutputLayers5=5 --ListOfOutputLayers6=6 --ListOfOutputLayers7=7 \
--ListOfProfileTierLevelOls1="1 2" --ListOfProfileTierLevelOls2="1 2 2" --ListOfProfileTierLevelOls3="1 2 2 2" --ListOfProfileTierLevelOls4="1 2 2 2 2" --ListOfProfileTierLevelOls5="1 2 2 2 2 2" --ListOfProfileTierLevelOls6="1 2 2 2 2 2 2" --ListOfProfileTierLevelOls7="1 2 2 2 2 2 2 2" \
--BitstreamFile=out.bin > output.log
```

### VTM

**1. Two-layer Spatial Setting**

The $s$ is set to 1.5 and 2.0, and $\Delta qp$ is set to $-2$, which corresponds to SHVC CTC.

| Layer $i$ | $s$ | Height $\times$ Width | QP |
| --- | --- | --- | --- |
| 0 | 1.5 | $H/1.5 \times W/1.5$ | $qp+\Delta qp$ |
| 1 | 1 | $H \times W$ | $qp$ |

```
EncoderAppStatic -c cfg/VTM/encoder_intra_vtm.cfg \
--MultiLayerEnabledFlag=1 --MaxLayers=2 --MaxSublayers=1 --DefaultPtlDpbHrdMaxTidFlag=0 --AllIndependentLayersFlag=0 --EachLayerIsAnOlsFlag=0 --OlsModeIdc=2 --NumOutputLayerSets=2 --NumPTLsInVPS=2 --Level=4 --OutputBitDepth=8 --InputChromaFormat=444 \
--OlsOutputLayer1=1,0 --OlsPTLIdx0=0 --LevelPTL1=6.2 --OlsPTLIdx1=1 \
-l0 --LayerId=0 -l0 --InputBitDepth=8 -l0 --FrameSkip=0 -l0 -f 1 -l0 -ip 1 -l0 -wdt W/1.5 -l0 -hgt H/1.5 -l0 -i input0.yuv -l0 -q qp+Δqp \
-l1 --LayerId=1 -l1 --NumRefLayers=1 -l1 --RefLayerIdx=0 -l1 --InputBitDepth=8 -l1 --FrameSkip=0 -l1 -f 1 -l1 -ip 1 -l1 -wdt W -l1 -hgt H -l1 -i input1.yuv -l1 -q qp \
-b out.bin -o rec.yuv > output.log
```

For $s=2.0$, replace $H/1.5$ and $W/1.5$ by $H/2$ and $W/2$; all other parameters are unchanged.

**2. Two-layer Quality Setting**

$\Delta qp$ is set to 2, which corresponds to SHVC CTC.

| Layer $i$ | $s$ | Height $\times$ Width | QP |
| --- | --- | --- | --- |
| 0 | 1 | $H \times W$ | $qp+\Delta qp$ |
| 1 | 1 | $H \times W$ | $qp$ |

```
EncoderAppStatic -c cfg/VTM/encoder_intra_vtm.cfg \
--MultiLayerEnabledFlag=1 --MaxLayers=2 --MaxSublayers=1 --DefaultPtlDpbHrdMaxTidFlag=0 --AllIndependentLayersFlag=0 --EachLayerIsAnOlsFlag=0 --OlsModeIdc=2 --NumOutputLayerSets=2 --NumPTLsInVPS=2 --Level=4 --OutputBitDepth=8 --InputChromaFormat=444 \
--OlsOutputLayer1=1,0 --OlsPTLIdx0=0 --LevelPTL1=6.2 --OlsPTLIdx1=1 \
-l0 --LayerId=0 -l0 --InputBitDepth=8 -l0 --FrameSkip=0 -l0 -f 1 -l0 -ip 1 -l0 -wdt W -l0 -hgt H -l0 -i input0.yuv -l0 -q qp+Δqp \
-l1 --LayerId=1 -l1 --NumRefLayers=1 -l1 --RefLayerIdx=0 -l1 --InputBitDepth=8 -l1 --FrameSkip=0 -l1 -f 1 -l1 -ip 1 -l1 -wdt W -l1 -hgt H -l1 -i input1.yuv -l1 -q qp \
-b out.bin -o rec.yuv > output.log
```

**3. Three-layer Spatial Setting**

The $s$ is set to 4, 2 and 1, and $\Delta qp$ is set to 0.

| Layer $i$ | $s$ | Height $\times$ Width | QP |
| --- | --- | --- | --- |
| 0 | 4 | $H/4 \times W/4$ | $qp$ |
| 1 | 2 | $H/2 \times W/2$ | $qp$ |
| 2 | 1 | $H \times W$ | $qp$ |

```
EncoderAppStatic -c cfg/VTM/encoder_intra_vtm.cfg \
--MultiLayerEnabledFlag=1 --MaxLayers=3 --MaxSublayers=2 --DefaultPtlDpbHrdMaxTidFlag=0 --AllIndependentLayersFlag=0 --EachLayerIsAnOlsFlag=0 --OlsModeIdc=2 --NumOutputLayerSets=3 --NumPTLsInVPS=3 --Level=4 --OutputBitDepth=8 --InputChromaFormat=444 \
--OlsOutputLayer1=1,0 --OlsOutputLayer2=2,1,0 --OlsPTLIdx0=0 --LevelPTL1=6.2 --OlsPTLIdx1=1 --LevelPTL2=6.2 --OlsPTLIdx2=2 \
-l0 --LayerId=0 -l0 --InputBitDepth=8 -l0 --FrameSkip=0 -l0 -f 1 -l0 -ip 1 -l0 -wdt W/4 -l0 -hgt H/4 -l0 -i input0.yuv -l0 -q qp \
-l1 --LayerId=1 -l1 --NumRefLayers=1 -l1 --RefLayerIdx=0 -l1 --InputBitDepth=8 -l1 --FrameSkip=0 -l1 -f 1 -l1 -ip 1 -l1 -wdt W/2 -l1 -hgt H/2 -l1 -i input1.yuv -l1 -q qp \
-l2 --LayerId=2 -l2 --NumRefLayers=1 -l2 --RefLayerIdx=1 -l2 --InputBitDepth=8 -l2 --FrameSkip=0 -l2 -f 1 -l2 -ip 1 -l2 -wdt W -l2 -hgt H -l2 -i input2.yuv -l2 -q qp \
-b out.bin -o rec.yuv > output.log
```

**4. 8-layer Spatial Setting**

The 8 layers span a total downsampling range of 16, with $s$ = 16, 12, 8, 6, 4, 3, 1.5 and 1, and $\Delta qp$ is set to 0.

| Layer $i$ | $s$ | Height $\times$ Width | QP |
| --- | --- | --- | --- |
| 0 | 16 | $H/16 \times W/16$ | $qp$ |
| 1 | 12 | $H/12 \times W/12$ | $qp$ |
| 2 | 8 | $H/8 \times W/8$ | $qp$ |
| 3 | 6 | $H/6 \times W/6$ | $qp$ |
| 4 | 4 | $H/4 \times W/4$ | $qp$ |
| 5 | 3 | $H/3 \times W/3$ | $qp$ |
| 6 | 1.5 | $H/1.5 \times W/1.5$ | $qp$ |
| 7 | 1 | $H \times W$ | $qp$ |

```
EncoderAppStatic -c cfg/VTM/encoder_intra_vtm.cfg \
--MultiLayerEnabledFlag=1 --MaxLayers=8 --MaxSublayers=7 --DefaultPtlDpbHrdMaxTidFlag=0 --AllIndependentLayersFlag=0 --EachLayerIsAnOlsFlag=0 --OlsModeIdc=2 --NumOutputLayerSets=8 --NumPTLsInVPS=8 --Level=4 --OutputBitDepth=8 --InputChromaFormat=444 \
--OlsOutputLayer1=1,0 --OlsOutputLayer2=2,1,0 --OlsOutputLayer3=3,2,1,0 --OlsOutputLayer4=4,3,2,1,0 --OlsOutputLayer5=5,4,3,2,1,0 --OlsOutputLayer6=6,5,4,3,2,1,0 --OlsOutputLayer7=7,6,5,4,3,2,1,0 \
--OlsPTLIdx0=0 --LevelPTL1=6.2 --OlsPTLIdx1=1 --LevelPTL2=6.2 --OlsPTLIdx2=2 --LevelPTL3=6.2 --OlsPTLIdx3=3 --LevelPTL4=6.2 --OlsPTLIdx4=4 --LevelPTL5=6.2 --OlsPTLIdx5=5 --LevelPTL6=6.2 --OlsPTLIdx6=6 --LevelPTL7=6.2 --OlsPTLIdx7=7 \
-l0 --LayerId=0 -l0 --InputBitDepth=8 -l0 --FrameSkip=0 -l0 -f 1 -l0 -ip 1 -l0 -wdt W/16 -l0 -hgt H/16 -l0 -i input0.yuv -l0 -q qp \
-l1 --LayerId=1 -l1 --NumRefLayers=1 -l1 --RefLayerIdx=0 -l1 --InputBitDepth=8 -l1 --FrameSkip=0 -l1 -f 1 -l1 -ip 1 -l1 -wdt W/12 -l1 -hgt H/12 -l1 -i input1.yuv -l1 -q qp \
-l2 --LayerId=2 -l2 --NumRefLayers=1 -l2 --RefLayerIdx=1 -l2 --InputBitDepth=8 -l2 --FrameSkip=0 -l2 -f 1 -l2 -ip 1 -l2 -wdt W/8 -l2 -hgt H/8 -l2 -i input2.yuv -l2 -q qp \
-l3 --LayerId=3 -l3 --NumRefLayers=1 -l3 --RefLayerIdx=2 -l3 --InputBitDepth=8 -l3 --FrameSkip=0 -l3 -f 1 -l3 -ip 1 -l3 -wdt W/6 -l3 -hgt H/6 -l3 -i input3.yuv -l3 -q qp \
-l4 --LayerId=4 -l4 --NumRefLayers=1 -l4 --RefLayerIdx=3 -l4 --InputBitDepth=8 -l4 --FrameSkip=0 -l4 -f 1 -l4 -ip 1 -l4 -wdt W/4 -l4 -hgt H/4 -l4 -i input4.yuv -l4 -q qp \
-l5 --LayerId=5 -l5 --NumRefLayers=1 -l5 --RefLayerIdx=4 -l5 --InputBitDepth=8 -l5 --FrameSkip=0 -l5 -f 1 -l5 -ip 1 -l5 -wdt W/3 -l5 -hgt H/3 -l5 -i input5.yuv -l5 -q qp \
-l6 --LayerId=6 -l6 --NumRefLayers=1 -l6 --RefLayerIdx=5 -l6 --InputBitDepth=8 -l6 --FrameSkip=0 -l6 -f 1 -l6 -ip 1 -l6 -wdt W/1.5 -l6 -hgt H/1.5 -l6 -i input6.yuv -l6 -q qp \
-l7 --LayerId=7 -l7 --NumRefLayers=1 -l7 --RefLayerIdx=6 -l7 --InputBitDepth=8 -l7 --FrameSkip=0 -l7 -f 1 -l7 -ip 1 -l7 -wdt W -l7 -hgt H -l7 -i input7.yuv -l7 -q qp \
-b out.bin -o rec.yuv > output.log
```

**5. 8-layer Quality Setting**

The $s$ is kept as 1, and $\Delta qp$ is set to 1.

| Layer $i$ | $s$ | Height $\times$ Width | QP |
| --- | --- | --- | --- |
| 0 | 1 | $H \times W$ | $qp+7\Delta qp$ |
| 1 | 1 | $H \times W$ | $qp+6\Delta qp$ |
| 2 | 1 | $H \times W$ | $qp+5\Delta qp$ |
| 3 | 1 | $H \times W$ | $qp+4\Delta qp$ |
| 4 | 1 | $H \times W$ | $qp+3\Delta qp$ |
| 5 | 1 | $H \times W$ | $qp+2\Delta qp$ |
| 6 | 1 | $H \times W$ | $qp+\Delta qp$ |
| 7 | 1 | $H \times W$ | $qp$ |

```
EncoderAppStatic -c cfg/VTM/encoder_intra_vtm.cfg \
--MultiLayerEnabledFlag=1 --MaxLayers=8 --MaxSublayers=7 --DefaultPtlDpbHrdMaxTidFlag=0 --AllIndependentLayersFlag=0 --EachLayerIsAnOlsFlag=0 --OlsModeIdc=2 --NumOutputLayerSets=8 --NumPTLsInVPS=8 --Level=4 --OutputBitDepth=8 --InputChromaFormat=444 \
--OlsOutputLayer1=1,0 --OlsOutputLayer2=2,1,0 --OlsOutputLayer3=3,2,1,0 --OlsOutputLayer4=4,3,2,1,0 --OlsOutputLayer5=5,4,3,2,1,0 --OlsOutputLayer6=6,5,4,3,2,1,0 --OlsOutputLayer7=7,6,5,4,3,2,1,0 \
--OlsPTLIdx0=0 --LevelPTL1=6.2 --OlsPTLIdx1=1 --LevelPTL2=6.2 --OlsPTLIdx2=2 --LevelPTL3=6.2 --OlsPTLIdx3=3 --LevelPTL4=6.2 --OlsPTLIdx4=4 --LevelPTL5=6.2 --OlsPTLIdx5=5 --LevelPTL6=6.2 --OlsPTLIdx6=6 --LevelPTL7=6.2 --OlsPTLIdx7=7 \
-l0 --LayerId=0 -l0 --InputBitDepth=8 -l0 --FrameSkip=0 -l0 -f 1 -l0 -ip 1 -l0 -wdt W -l0 -hgt H -l0 -i input0.yuv -l0 -q qp+7Δqp \
-l1 --LayerId=1 -l1 --NumRefLayers=1 -l1 --RefLayerIdx=0 -l1 --InputBitDepth=8 -l1 --FrameSkip=0 -l1 -f 1 -l1 -ip 1 -l1 -wdt W -l1 -hgt H -l1 -i input1.yuv -l1 -q qp+6Δqp \
-l2 --LayerId=2 -l2 --NumRefLayers=1 -l2 --RefLayerIdx=1 -l2 --InputBitDepth=8 -l2 --FrameSkip=0 -l2 -f 1 -l2 -ip 1 -l2 -wdt W -l2 -hgt H -l2 -i input2.yuv -l2 -q qp+5Δqp \
-l3 --LayerId=3 -l3 --NumRefLayers=1 -l3 --RefLayerIdx=2 -l3 --InputBitDepth=8 -l3 --FrameSkip=0 -l3 -f 1 -l3 -ip 1 -l3 -wdt W -l3 -hgt H -l3 -i input3.yuv -l3 -q qp+4Δqp \
-l4 --LayerId=4 -l4 --NumRefLayers=1 -l4 --RefLayerIdx=3 -l4 --InputBitDepth=8 -l4 --FrameSkip=0 -l4 -f 1 -l4 -ip 1 -l4 -wdt W -l4 -hgt H -l4 -i input4.yuv -l4 -q qp+3Δqp \
-l5 --LayerId=5 -l5 --NumRefLayers=1 -l5 --RefLayerIdx=4 -l5 --InputBitDepth=8 -l5 --FrameSkip=0 -l5 -f 1 -l5 -ip 1 -l5 -wdt W -l5 -hgt H -l5 -i input5.yuv -l5 -q qp+2Δqp \
-l6 --LayerId=6 -l6 --NumRefLayers=1 -l6 --RefLayerIdx=5 -l6 --InputBitDepth=8 -l6 --FrameSkip=0 -l6 -f 1 -l6 -ip 1 -l6 -wdt W -l6 -hgt H -l6 -i input6.yuv -l6 -q qp+Δqp \
-l7 --LayerId=7 -l7 --NumRefLayers=1 -l7 --RefLayerIdx=6 -l7 --InputBitDepth=8 -l7 --FrameSkip=0 -l7 -f 1 -l7 -ip 1 -l7 -wdt W -l7 -hgt H -l7 -i input7.yuv -l7 -q qp \
-b out.bin -o rec.yuv > output.log
```

**6. 8-layer Mixed Setting**

The eight layers are organized into three spatial levels ($s=4$ for layers 0–1, $s=2$ for layers 2–4, and $s=1$ for layers 5–7). The quantization offset grows by $\Delta qp$ from one layer to the next, except at the two spatial transitions (layers 1–2 and layers 4–5), where the QP is kept unchanged.

| Layer $i$ | $s$ | Height $\times$ Width | QP |
| --- | --- | --- | --- |
| 0 | 4 | $H/4 \times W/4$ | $qp+5\Delta qp$ |
| 1 | 4 | $H/4 \times W/4$ | $qp+4\Delta qp$ |
| 2 | 2 | $H/2 \times W/2$ | $qp+4\Delta qp$ |
| 3 | 2 | $H/2 \times W/2$ | $qp+3\Delta qp$ |
| 4 | 2 | $H/2 \times W/2$ | $qp+2\Delta qp$ |
| 5 | 1 | $H \times W$ | $qp+2\Delta qp$ |
| 6 | 1 | $H \times W$ | $qp+\Delta qp$ |
| 7 | 1 | $H \times W$ | $qp$ |

```
EncoderAppStatic -c cfg/VTM/encoder_intra_vtm.cfg \
--MultiLayerEnabledFlag=1 --MaxLayers=8 --MaxSublayers=7 --DefaultPtlDpbHrdMaxTidFlag=0 --AllIndependentLayersFlag=0 --EachLayerIsAnOlsFlag=0 --OlsModeIdc=2 --NumOutputLayerSets=8 --NumPTLsInVPS=8 --Level=4 --OutputBitDepth=8 --InputChromaFormat=444 \
--OlsOutputLayer1=1,0 --OlsOutputLayer2=2,1,0 --OlsOutputLayer3=3,2,1,0 --OlsOutputLayer4=4,3,2,1,0 --OlsOutputLayer5=5,4,3,2,1,0 --OlsOutputLayer6=6,5,4,3,2,1,0 --OlsOutputLayer7=7,6,5,4,3,2,1,0 \
--OlsPTLIdx0=0 --LevelPTL1=6.2 --OlsPTLIdx1=1 --LevelPTL2=6.2 --OlsPTLIdx2=2 --LevelPTL3=6.2 --OlsPTLIdx3=3 --LevelPTL4=6.2 --OlsPTLIdx4=4 --LevelPTL5=6.2 --OlsPTLIdx5=5 --LevelPTL6=6.2 --OlsPTLIdx6=6 --LevelPTL7=6.2 --OlsPTLIdx7=7 \
-l0 --LayerId=0 -l0 --InputBitDepth=8 -l0 --FrameSkip=0 -l0 -f 1 -l0 -ip 1 -l0 -wdt W/4 -l0 -hgt H/4 -l0 -i input0.yuv -l0 -q qp+5Δqp \
-l1 --LayerId=1 -l1 --NumRefLayers=1 -l1 --RefLayerIdx=0 -l1 --InputBitDepth=8 -l1 --FrameSkip=0 -l1 -f 1 -l1 -ip 1 -l1 -wdt W/4 -l1 -hgt H/4 -l1 -i input1.yuv -l1 -q qp+4Δqp \
-l2 --LayerId=2 -l2 --NumRefLayers=1 -l2 --RefLayerIdx=1 -l2 --InputBitDepth=8 -l2 --FrameSkip=0 -l2 -f 1 -l2 -ip 1 -l2 -wdt W/2 -l2 -hgt H/2 -l2 -i input2.yuv -l2 -q qp+4Δqp \
-l3 --LayerId=3 -l3 --NumRefLayers=1 -l3 --RefLayerIdx=2 -l3 --InputBitDepth=8 -l3 --FrameSkip=0 -l3 -f 1 -l3 -ip 1 -l3 -wdt W/2 -l3 -hgt H/2 -l3 -i input3.yuv -l3 -q qp+3Δqp \
-l4 --LayerId=4 -l4 --NumRefLayers=1 -l4 --RefLayerIdx=3 -l4 --InputBitDepth=8 -l4 --FrameSkip=0 -l4 -f 1 -l4 -ip 1 -l4 -wdt W/2 -l4 -hgt H/2 -l4 -i input4.yuv -l4 -q qp+2Δqp \
-l5 --LayerId=5 -l5 --NumRefLayers=1 -l5 --RefLayerIdx=4 -l5 --InputBitDepth=8 -l5 --FrameSkip=0 -l5 -f 1 -l5 -ip 1 -l5 -wdt W -l5 -hgt H -l5 -i input5.yuv -l5 -q qp+2Δqp \
-l6 --LayerId=6 -l6 --NumRefLayers=1 -l6 --RefLayerIdx=5 -l6 --InputBitDepth=8 -l6 --FrameSkip=0 -l6 -f 1 -l6 -ip 1 -l6 -wdt W -l6 -hgt H -l6 -i input6.yuv -l6 -q qp+Δqp \
-l7 --LayerId=7 -l7 --NumRefLayers=1 -l7 --RefLayerIdx=6 -l7 --InputBitDepth=8 -l7 --FrameSkip=0 -l7 -f 1 -l7 -ip 1 -l7 -wdt W -l7 -hgt H -l7 -i input7.yuv -l7 -q qp \
-b out.bin -o rec.yuv > output.log
```
