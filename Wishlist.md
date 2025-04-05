# Wishlist

- [ ] SPC wants conditional sig-severe guidance
    Naively, conditional prob is $p(sigtor)/p(tor)$
    Problem: Nadocast sigtor is sometimes higher than tor
    Possible solutions:
    - adapt sigtor trees to reg tor
        adapt tor trees to sigtor
        Use both both ensembles for prediction
        Both predictors will be hitting the same tree leaves and therefore sigtor will always be less than tor
        Annoyance: May have to rework the calibration process to keep that property
    - Just do multi-varate training on the decision trees
        Requires modifying the decision tree lib
        May yield better predictions in general
        (May need to reweight data so that sigtors don't get ignored in the learning)
- [ ] Add the HRRR back, to make Nadocast RR
    - [ ] download a chunk
    - [ ] make the dataset, figure the subsetting params so it's 200GB
    - [ ] train each model
    - [ ] combine and calibrate
    - [ ] test against old model
- [ ] Add current obs
- [ ] Make retraining end-to-end automated so it's easy to do every year
- [ ] finish the Nadocast paper
    - [ ] figure out the case studies
- [ ] add `latest.png`  to data.nadocast.com
- [ ] compare 2020 14Z (w/HRRR) to New New 2022 models 12Z

## Todo for orientation

- [ ] charts of climatology
- [ ] 



## How training happens now

1. Build the dataset
    1. loads each forecast
    2. does the feature engineering
    3. subset and reweight the data points to focus on severe areas
    4. bin each feature to 1 byte
    5. save on disk (~200GB)
2. training
    1. loads the dataset chunks
    2. runs the tree learning
3. calibration

