# Samples generated from tensorflow-wavenet (by ibab)
Audio can be heard here:
[Samples generated from tensorflow-wavenet](https://soundcloud.com/adroit_91/sets/tensorflow-wavenet-generated-samples)

Data used for training was complete VCTK corpus. Code was fresh as of 26th September, and parameters used were:

```json
{

    "filter_width": 2,

    "sample_rate": 16000,

    "dilations": [1, 2, 4, 8, 16, 32, 64, 128, 256, 512,

                  1, 2, 4, 8, 16, 32, 64, 128, 256, 512,

                  1, 2],

    "residual_channels": 32,

    "dilation_channels":32,

    "quantization_channels": 256,

    "skip_channels": 1024,

    "use_biases": true

}
```

Learning rate = 0.002

NUM_STEPS = 240000 -- But, GPU (Titan X 12GB) went out of memory at 36423 steps.

SAMPLE_SIZE = 100000

Loss was between 2 & 2.1