# beta-burst-force-decoding
This code repository is the part of the paper tittled 'Sensorimotor beta-burst dynamics during graded force execution and imagery'


To Reproduce the analysis please follow these steps (here we used EEGLAB)
# 1. EEG data preprocessing
### 1. Apply 1 Hz High Pass 
### 2. Apply 40 Hz Low pass
### 3. Apply Common Average Reference
### 4. Decompose ICA using any suitable ICA algorithm ( like extended infomax)
### 5. Remove artifact ICs (muscle, eye blinks etc)
### 6. Use DIPFIT for dipole fitting
### 7. Now you can I either use a time series data from a suitable IC components which represent left sensory motor cortex (If participants used right hand for the force application) or Corresponding EEG channel like C3.
### 8. Epoch clean data with respect to the stimulus onset ( In our case 'S 1' -- Ready, 'S 2' -- Apply 10% Force, 'S 3' Imagine 10% Force, 'S 4' -- Apply 25% Force, 'S 5' Imagine 25% Force, 'S 6' -- Apply 50% Force, 'S 7' Imagine 50% Force, 'S 8' -- Apply 75% Force, 'S 9' Imagine 75% Force)
