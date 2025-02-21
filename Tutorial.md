# Getting Started with ChatChemTS Tutorials

## Table of Contents

[Tutorial 1: Designing Molecules with a LogP of around 5.0](#designing-molecules-with-a-logp-of-around-50)  
[Tutorial 2: Designing Molecules with an absorption wavelength of 400 using a prediction model](#designing-molecules-with-an-absorption-wavelength-of-400-using-a-prediction-model)

---

>[!NOTE]
>- Be sure to enter one-codeblock at a time.  
>- File and directory names for saving is arbitrary and can be freely modified.
>Maintaining consistency across the tutorial is the user's responsibility and is essential for proper functionality, even when adapting ChatChemTS for their own use.  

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
>ChatChemTS currently supports the below filter functions in ChemTSv2.  
> `Lipinski filter`, `Radical filter`, `PubChem filter`, `SAScore filter`

### STEP 3. Run ChemTSv2

```text
Run ChemTSv2 using `config_test.yaml`.
```

### STEP 4. Analyze Result

```text
I want to analyze the molecule generation result.
```

## Designing Molecules with an absorption wavelength of 400 using a prediction model

>[!NOTE]
> At first, download an example file from the [ChatChemTS](https://github.com/molecule-generator-collection/ChatChemTS/blob/main/example_data/dft_B3LYP_6-31Gx_zinc_for-sale_50000_sampled.csv) repository.

### STEP 1. Create Prediction Model

```text
I want to create a prediction model using my own dataset.
```
>[!NOTE]
> In this case, you must turn off the Target Value Standardization.

### STEP 2. Generate and Save Reward File

>[!NOTE]
>Assuming the output file name of the created prediction model is `flaml_model.pkl`.

```text
I want to design molecules with an absorption wavelength of 400 nm. Use the prediction model named `flaml_model.pkl` to estimate the absorption wavelength.
```

```text
Save the above reward script as `reward_aw400.py`.
```

### STEP 3. Generate and Save Configuration File

```text
Write a config file to generate 1000 molecules using the reward file, `reward_aw400.py` with SAscore filter set to 5.0 and Radical filter. Output directory is set to `output_aw400`.
```

```text
Save the above configuration as `config_aw400.yaml`.
```

### STEP 4. Run ChemTSv2

```text
Run ChemTSv2 using `config_aw400.yaml`.
```

### STEP 5. Analyze Result

```text
I want to analyze the molecule generation result.
```

## Tips

### Reuse and modify the files from an old chat for a new chat

Files and directories specified by a user during interactions with ChatChemTS are stored under the `ChatChemTS/shared_dir` directory. 
So, a user can reuse and modify these reward and configuration files directly using a text editor and then running ChemTSv2 by specifying the edited configuration file, which may include a setting for the edited reward file, in the prompt, following the same steps as in the above tutorials.
