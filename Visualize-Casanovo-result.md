#### Input files

Two types of files are needed: the MS/MS data in **MGF** or **mzML** format and the denovo result in **mzTab** format. For example:

```
b1906_293T_proteinID_01A_QE3_122212.mgf
dda.mztab
```

#### Load the files into PDV:

##### Click "Denovo Sequencing" in the welcome panel:

<img width="60%" alt="image" src="https://github.com/wenbostar/PDV/assets/5302110/767f5757-5d1c-494a-9112-d96e6a12471f">

<img width="60%" alt="image" src="https://github.com/wenbostar/PDV/assets/5302110/b9dd663a-8472-467e-8410-212d24fc9d2b">

##### Load MS/MS data (.mgf or .mzML, multiple files are supported) and identification result (.mztab):

<img width="60%" alt="image" src="https://github.com/wenbostar/PDV/assets/5302110/021653a6-68da-433b-b1bb-8086586a469f">

#### Visualization panel:

After click the "Start" button as shown in the above panel, the visualization panel will be shown in less than 30 seconds for most of datasets:

<img width="80%" alt="image" src="https://github.com/wenbostar/PDV/assets/5302110/16ed9261-91c0-4f64-bf9b-dee2fa4c0a78">

#### Validate denovo result using deep learning predicted spectrum

For a denovo peptide, to compare deep learning predicted spectrum (bottom) of this peptide with its associated experimental spectrum (top), PDV could use Prosit or AlphaPeptDeep to predict spectrum and generate a mirror plot like below to facilitate this process. The following tutorial shows how to do this in PDV:

[Mirror plot: observed vs predicted spectra](https://github.com/wenbostar/PDV/wiki/Mirror-plot:-observed-vs-predicted-spectra)
 
![b1906_293T_proteinID_01A_QE3_122212 2082 2082 3](https://github.com/wenbostar/PDV/assets/5302110/bc81deac-1c42-45dd-af9c-1ccfdba9ac5b)

