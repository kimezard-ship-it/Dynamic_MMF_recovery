# Dynamic_MMF_recovery

## Project Overview

This project explores transmission matrix prediction and cascaded input recovery for multimode fiber (MMF) imaging under varying fiber states such as bending, displacement, or deformation. Instead of directly learning an end-to-end mapping from output speckle patterns to input images, the core objective is to first estimate the state-dependent complex transmission matrix of the MMF from a limited set of fixed probe measurements. Given several known probe inputs and their corresponding output speckle amplitudes, a neural network is trained to predict the current transmission matrix in modal space. The predicted matrix is then used as a physical state condition for a downstream recovery network, which reconstructs unknown input patterns from intensity-only observations.

The framework combines supervised transmission matrix regression, probe speckle forward-consistency, and optional cascaded image recovery losses. In this design, transmission matrix prediction is treated as the primary task, while input recovery serves as a downstream validation of whether the predicted matrix is physically useful for practical MMF image reconstruction.
