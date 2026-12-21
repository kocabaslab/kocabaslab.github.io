---
layout: page
title: TrChemAtlas
permalink: /trchematlas/
description: Multimodal Cheminformatics Atlas of Turkish Chemistry Dissertations (1983–2026)
nav: true
nav_order: 3
---

**TrChemAtlas** is an open-science multimodal cheminformatics platform developed by the **Organoid and Drug Discovery Laboratory (ODD Lab)** at Boğaziçi University to recover, standardize, and map 44 years (1983–2026) of synthetic organic and medicinal chemistry research from **7,945 Turkish graduate dissertations**.

<div class="my-4">
  <a href="https://kocabaslab.github.io/TrChemAtlas/" target="_blank" class="btn btn-primary btn-sm mr-2">Launch 2D Chemical Space Portal</a>
  <a href="https://github.com/kocabaslab/TrChemAtlas" target="_blank" class="btn btn-outline-primary btn-sm">GitHub Repository &amp; Pipeline</a>
</div>

### Key Dataset & Discovery Highlights

<div class="table-responsive">
<table class="table table-sm table-borderless">
  <thead>
    <tr>
      <th scope="col" style="width: 35%">Metric / Resource</th>
      <th scope="col" style="width: 65%">Current Release Summary</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Curated Thesis Corpus</strong></td>
      <td>7,945 national chemistry theses cataloged (1983–2026); 2,370 curated in the 1983–2012 cohort (2,090 with extracted chemical structures)</td>
    </tr>
    <tr>
      <td><strong>Unique Chemical Entities</strong></td>
      <td>&gt;70,673 standardized unique small molecules with stereochemistry-aware canonical SMILES and InChIKeys</td>
    </tr>
    <tr>
      <td><strong>Dark Chemical Space</strong></td>
      <td>66.4% (46,928 compounds) absent from both PubChem and ChEMBL; 91.4% (64,575 compounds) unindexed in ChEMBL bioactivity records</td>
    </tr>
    <tr>
      <td><strong>Open-Science Deliverables</strong></td>
      <td>Interactive 2D SVG chemical space browser, MMFF94-minimized 3D SDF conformer libraries, and master Excel/JSON datasets</td>
    </tr>
  </tbody>
</table>
</div>

### Methodology Overview

1. **Multimodal Structure Extraction:** Combines hybrid Optical Chemical Structure Recognition (DECIMER/MolScribe) with systematic IUPAC-to-SMILES parsing across thesis PDFs.
2. **Cheminformatics Standardization:** Applies RDKit salt stripping, valence sanitization, tautomer canonicalization, and Murcko scaffold decomposition.
3. **Novelty & Bioactivity Benchmarking:** Cross-references every unique InChIKey against PubChem (>118M compounds) and ChEMBL (>2.4M bioactive molecules) to delineate previously unexploited chemical scaffolds.
