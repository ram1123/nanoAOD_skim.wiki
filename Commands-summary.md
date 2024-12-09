### 06 December 2024

```bash
python3 scripts/condor/condor_setup_lxplus.py --input_file input_data_files/sample_list_v9_2018.dat --submission_name HZZ2l2nu_09Dec2024 --condor_queue tomorrow  --condor_file_name 'submit_condor_HZZ2l2nu_09Dec2024'

python3 scripts/condor/nanoAOD_condor_resubmit.py -d condor_logs/HZZ2l2nu_06Dec2024/241206_005153/ -s /eos/user/r/rasharma/nanoAOD_ntuples/HZZ2l2nu_06Dec2024/ -i submit_condor_2l2nu_06Dec2024_20241206_005141_HZZ2l2nu_06Dec2024.txt -n 1
```

### 03 October 2024

**Run-II 2l2nu channel**

```bash
# Main Job
python3 condor_setup_lxplus.py --submission_name HZZ2l2nu_03Oct2024 --input_file sample_list_v9_2018.dat --condor_queue tomorrow --NOsyst --condor_file_name 'submit_condor_2l2nu_03Oct2024'

# Resubmit failed jobs
python3 scripts/condor/nanoAOD_condor_resubmit.py -d condor_logs/HZZ2l2nu_03Oct2024/241003_132922/ -s /eos/user/r/rasharma/nanoAOD_ntuples/HZZ2l2nu_03Oct2024/ -i submit_condor_2l2nu_03Oct2024_20241003_132846_HZZ2l2nu_03Oct2024.txt -n 1
```

### 24 April 2024

***Run-III 4l channel for ZXCR***

```bash
python condor_setup_lxplus.py --submission_name SkimNanoAOD_2022_ZXCRv3 --input_file sample_list_v12_2022.dat --condor_queue tomorrow  --condor_file_name 'submit_condor_4lchannel_24April_ZXCR'
```

GitHub SHA: `c5c3467447e496bc5909414f6e2dc96c671fd778`

### 11 April 2024

```bash
python condor_setup_lxplus.py --submission_name HZZ2l2nu_v2 --input_file sample_list_v9_2018.dat --condor_queue tomorrow --NOsyst
```

### 8 April 2024

```bash
python condor_setup_lxplus.py --submission_name HZZ2l2nu --input_file sample_list_v9_2018.dat --condor_queue tomorrow --NOsyst
```

