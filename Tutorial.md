# Getting Started with ChatChemTS Tutorials

>[!NOTE]
>- Be sure to enter one-codeblock at a time.  
>- File and directory names for saving is arbitrary and can be freely modified.
>Consistency across the tutorial is sufficient for proper functionality.  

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
Write a config file to generate 500 molecules using the reward file, `reward_test.py` with SAscore filter set to 5.0. Output directory is set to `output_test`.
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