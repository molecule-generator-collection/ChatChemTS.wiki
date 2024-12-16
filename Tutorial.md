# Getting Started with ChatChemTS Tutorials

>[!NOTE]
>- Be sure to enter one-codeblock at a time.  
>- File and directory names for saving is arbitrary and can be freely modified.
>Consistency across the tutorial is sufficient for proper functionality.  

>[!TIP]
>Occasionally, STEP 1 may not output the reward code. 
>If this happens, click "New Chat" and try again.

## Designing Molecules with a LogP of around 5.0

### STEP 1. Generate and Save Reward File

```text
I want to design molecules with a LogP value of 5.0.
```

```text
Save the above reward script as `reward_test.py`.
```

### STEP 2. Generate and Save Configuration File

```text
Write a config file to generate 5000 molecules using the reward file, `reward_test.py` with SAscore filter set to 5.0. Output directory is set to `output_test`.
```

```text
Save the above configuration as `config_test.yaml`.
```

>[!NOTE]
>Supported filter functions in ChemTSv2 are described [here](https://github.com/molecule-generator-collection/ChemTSv2/tree/master/filter). 

### STEP 3. Run ChemTSv2

```text
Run ChemTSv2 using `config_test.yaml`.
```

### STEP 4. Analyze Result

```text
I want to analyze the molecule generation result.
```

## Designing Molecules with a absorption wavelength of 400 using a prediction model

### STEP 1. Create Prediction Model

```text
I want to create a prediction model using my own dataset.
```

### STEP 2. Generate and Save Reward File

>[!NOTE]
>Assuming the output file name of the created prediction model is `flaml_model_test.pkl`.

```text
I want to design molecules with [YOUR_SPECIFIED_PROPERTY]. Use the prediction model named `flaml_model_test.pkl` to estimate [YOUR_SPECIFIED_PROPERTY].
```

```text
Save the above reward script as `reward_test2.py`.
```

### STEP 3. Generate and Save Configuration File

```text
Write a config file to generate 5000 molecules using the reward file, `reward_test.py` with SAscore filter set to 5.0. Output directory is set to `output_test2`.
```

```text
Save the above configuration as `config_test2.yaml`.
```

### STEP 4. Run ChemTSv2

```text
Run ChemTSv2 using `config_test2.yaml`.
```

### STEP 5. Analyze Result

```text
I want to analyze the molecule generation result.
```
