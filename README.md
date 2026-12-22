# Child Brainnetome Atlas (CHILD_BN)

**[Download the full atlas (ZIP, ~65 MB)](https://github.com/wenlii/Child-Brainnetome-Atlas/archive/refs/heads/main.zip)** · [Versioned releases](https://github.com/wenlii/Child-Brainnetome-Atlas/releases) · [Individual files](#individual-files) · [How to cite](#citation)

The Child Brainnetome Atlas is a **pediatric brain atlas for preadolescent children**. It divides the brain into **224 regions** based on anatomical connectivity profiles. The volume includes 188 cortical and 36 subcortical regions. The surface maps cover the 188 cortical regions.

Li et al. (2023). [Brainnetome atlas of preadolescent children based on anatomical connectivity profiles](https://doi.org/10.1093/cercor/bhac415). *Cerebral Cortex*, 33(9), 5264–5275. [PubMed](https://pubmed.ncbi.nlm.nih.gov/36255322/) · [Full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC10151881/)

![Left and right lateral and medial views of the Child Brainnetome Atlas cortical parcellation](child-brainnetome-atlas.png)
*The 188 cortical regions on the supplied fsLR 164k midthickness surfaces. Colors come from the GIFTI label tables. Gray marks unlabeled vertices.*

## Individual files

For whole-brain analyses, download the **2 mm atlas** and its matching **2 mm template**. For cortical surface analyses, choose the space and mesh density that match your data.

### Volume and templates

| File | Contents |
| --- | --- |
| [Whole-brain atlas, 2 mm](nifti/CHILD_BN_Atlas_nparc224.nii.gz?raw=true) | NIfTI label image. IDs 1–188 are cortical, 189–224 are subcortical, and 0 is background. |
| [Child template, 2 mm](nifti/CHILD_ATLAS_template.nii.gz?raw=true) | Anatomical reference on the same voxel grid as the atlas. |
| [Child template, 1 mm](nifti/childbrain_template_1mm.nii.gz?raw=true) | Higher-resolution anatomical reference. The atlas labels are distributed at 2 mm. |
| [Gray matter](nifti/childbrain_gm_1mm.nii.gz?raw=true) · [White matter](nifti/childbrain_wm_1mm.nii.gz?raw=true) · [CSF](nifti/childbrain_csf_1mm.nii.gz?raw=true) · [PD reference](nifti/childbrain_pdw_1mm.nii.gz?raw=true) | Tissue maps and reference image on the 1 mm grid. |

### Cortical surfaces

Each GIFTI file contains 94 regions in one hemisphere and an embedded label table.

| Space | Vertices per hemisphere | Left labels | Right labels |
| --- | ---: | --- | --- |
| fsLR 32k | 32,492 | [Left](surface/fsLR.L.CHILD_BN_Atlas.den-32k.label.gii?raw=true) | [Right](surface/fsLR.R.CHILD_BN_Atlas.den-32k.label.gii?raw=true) |
| fsLR 164k | 163,842 | [Left](surface/fsLR.L.CHILD_BN_Atlas.den-164k.label.gii?raw=true) | [Right](surface/fsLR.R.CHILD_BN_Atlas.den-164k.label.gii?raw=true) |
| fsaverage 10k | 10,242 | [Left](surface/fsaverage.L.CHILD_BN_Atlas.den-10k.label.gii?raw=true) | [Right](surface/fsaverage.R.CHILD_BN_Atlas.den-10k.label.gii?raw=true) |

The [reference surfaces](surface/surf/) provide the geometry for viewing the labels. The [registration spheres](surface/sphere/) support resampling between meshes.

### Region names and functional networks

| File | Coverage |
| --- | --- |
| [Region names and abbreviations (DOCX)](Brain_Atlas_Ontology_Nomenclature_Abbreviations.docx?raw=true) | All 224 regions. Table S1 lists the anatomical descriptions and hemisphere-specific IDs. |
| [Cortical labels and colors (TXT)](CHILD_BN_Atlas_LUT.txt?raw=true) | IDs 1–188. Each label name is followed by a line containing `ID R G B A` with color values from 0 to 255. |
| [Yeo 7- and 17-network assignments (XLSX)](CHILD_BN_Yeo7_Yeo17.xlsx?raw=true) | One row per cortical region. Match the `ROI_ID` column to the atlas label ID. |

## Viewing the atlas

**Volume.** Open `nifti/CHILD_ATLAS_template.nii.gz` as the anatomical image and load `nifti/CHILD_BN_Atlas_nparc224.nii.gz` as a label overlay. To identify a subcortical region, look up its ID in Table S1.

**Surface.** With Connectome Workbench installed, run this example from the extracted atlas directory to view the left hemisphere in fsLR 32k.

```bash
wb_view surface/surf/fsLR_32k_hemi-L_midthickness.surf.gii surface/fsLR.L.CHILD_BN_Atlas.den-32k.label.gii
```

## Childhood and adolescence

**Is this an adolescent brain atlas?** CHILD_BN is a child atlas designed for preadolescence. The [original study](https://pmc.ncbi.nlm.nih.gov/articles/PMC10151881/) used scans from 60 children at ages 9–10 and again two years later. For studies spanning childhood and adolescence, this release provides a preadolescent reference. It does not include separate parcellations for later stages of adolescence.

## Citation

If you use any of these files, cite the original atlas paper.

Li W, Fan L, Shi W, Lu Y, Li J, Luo N, Wang H, Chu C, Ma L, Song M, Li K, Cheng L, Cao L, Jiang T. Brainnetome atlas of preadolescent children based on anatomical connectivity profiles. *Cerebral Cortex*. 2023, 33(9), 5264–5275. [doi:10.1093/cercor/bhac415](https://doi.org/10.1093/cercor/bhac415)

GitHub’s **Cite this repository** button uses [CITATION.cff](CITATION.cff) to export the paper citation in APA or BibTeX format. Please also report the [release version](https://github.com/wenlii/Child-Brainnetome-Atlas/releases) or commit used in your analysis.
