# Single-cell RNA sequencing (scRNA-seq): single-cell transcriptomes, cell atlases and disease heterogeneity

- Date: 2026-12-04 12:10 (Asia/Shanghai)
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved

## Background

Bulk sequencing averages thousands or millions of cells together and masks cell-to-cell heterogeneity within a tissue. Single-cell RNA sequencing (scRNA-seq) profiles the transcriptome at the level of individual cells, allowing nearby but distinct cell types, rare populations and disease-associated states to be separated.

Verifiable public milestones include:

- **First single-cell mRNA whole-transcriptome sequencing in 2009**: During his postdoctoral work at the Gurdon Institute, University of Cambridge, Tang Fuchou, together with Barbacioru, Wang, Nordman, Lee, Xu, Wang, Bodeau, Tuch, Siddiqui, Lao and his supervisor Azim Surani, published "mRNA-Seq whole-transcriptome analysis of a single cell" in Nature Methods (2009-04-06). Using a single mouse blastomere/oocyte, the assay detected more expressed genes than microarrays and identified novel splice junctions at the single-cell level. This work is regarded as the starting point of the single-cell transcriptome sequencing era.
- **Amplification and quantification schemes in the early 2010s**: A range of single-cell cDNA amplification and library-preparation protocols emerged around full-length transcript coverage, quantitative sensitivity and throughput.
- **High-throughput scaling**: Around 2015, droplet-microfluidic approaches (Drop-seq) and combinatorial-barcode approaches (such as sci-RNA-seq from the Shendure lab, University of Washington, with Junyue Cao) raised the number of cells profiled per experiment from hundreds to tens of thousands or millions; combinatorial indexing avoids cell separation and special equipment and substantially lowers cost.
- **Cell atlas programmes**: Aviv Regev and Sarah Teichmann (Wellcome Sanger Institute, UK) and others initiated the Human Cell Atlas, aiming to systematically map the major human cell types, states and developmental trajectories at single-cell resolution.
- **Developmental and disease applications**: In 2019, Tang Fuchou's group and Qiao Jie's group reported in Nature the reconstruction of human embryo implantation from single-cell transcriptome and DNA methylome maps. Related methods are widely used in developmental biology, the tumour microenvironment, immune-cell states, stem-cell differentiation and rare-cell studies.

Regarding public honours, Tang Fuchou's related work was selected for the 2014 and 2015 China Top Ten Science Progress events and the 2015 and 2019 China Life Sciences Top Ten Progress events. This round of retrieval did not verify specific international awards for Regev or Teichmann, so no such award is attributed to them here.

## Proposition

In plain language: can reproducibly measured transcriptome states be aggregated, at single-cell resolution, into interpretable and cross-sample replicable cell type and state classifications, and coherent developmental/differentiation trajectories, so as to explain cellular heterogeneity in cancer, immunity and other diseases?

The `Topic.lean` file expresses this target as an open stub: `candidateStatement : Prop`, currently a placeholder truth value, with the proof marked `sorry`. This formalization is a research placeholder only and does not mean the biological proposition has been rigorously proved.

## Expected Contribution

- A finer-grained view of tissue composition, developmental differentiation and disease progression at the cell type and state level;
- Detection of rare populations, malignant cell states and immune subsets that bulk averaging erases;
- Cell-resolution evidence for target discovery, patient stratification, treatment response and resistance mechanisms;
- Complementarity with spatial transcriptomics, single-cell genomics/epigenomics and proteomics to advance multimodal cell atlases.

## Limits and Risks

- **Endpoint snapshot**: Conventional scRNA-seq lyses cells to extract RNA, measuring a static transcriptome at one time point; continuous tracking of the same cell requires assumptions built into trajectory-inference computation.
- **Capture bias and dropout**: Low-expression genes are easily missed in single-cell amplification, and sensitivity and capture rate vary across protocols.
- **Batch effects and normalization**: Cross-sample and cross-platform integration carries batch differences, and clustering/annotation depends on the analysis pipeline.
- **Dissociation and missing spatial context**: Tissue dissociation may alter cell states, and conventional single-cell sequencing loses the spatial position of cells within the tissue.
- **Early clinical translation**: Cost, sample accessibility, reproducibility and regulatory evaluation are still maturing; single-cell atlases should not be presented as mature clinical diagnostic standards.

## References

- School of Life Sciences, Peking University: Tang Fuchou group third-generation single-molecule single-cell transcriptome method (with note on the 2009 Tang et al. origin): https://www.bio.pku.edu.cn/homes/Index/news_cont/4/15266.html
- The Paper profile: Tang Fuchou and single-cell omics (the first 2009 Nature Methods single-cell mRNA sequencing paper): https://m.thepaper.cn/baijiahao_4037115
- Tang F. et al., 2009, Nature Methods, abstract of "mRNA-Seq whole-transcriptome analysis of a single cell": http://www.shturl.cc/5dddf3f4add02ff06dbf82f7d13350631
- Life Sciences Institute, Tsinghua: Tang Fuchou lecture and biography (early single-cell technology system and honours): http://www.cls.edu.cn/info/1175/3460.htm
- Science Net / Toutiao: sci-RNA-seq high-throughput single-cell transcriptome technology (Junyue Cao, Jay Shendure lab, University of Washington): http://m.toutiao.com/group/6897119017899704839/
- Science Net / Toutiao: mouse embryo single-cell atlas and commentary on Sarah Teichmann (co-founder of the Human Cell Atlas, Wellcome Sanger Institute): http://m.toutiao.com/group/7357617823184765490/
- BIOPIC, Peking University: Tang Fuchou group together with Qiao Jie group, 2019 Nature single-cell atlas of human implantation: https://biopic.pku.edu.cn/xwzx/kyjz/107bdswyxqycxzxgb509505.htm

## Repository Structure

- `README.md`: Chinese abstract (this file's counterpart)
- `README.en.md`: English abstract, aligned section by section with the Chinese version
- `Topic.lean`: Lean 4 open-proposition stub (namespace `NobelDaily`)
- `lakefile.toml`: Lake project configuration, target library name `NobelDaily`
- `lean-toolchain`: pinned Lean toolchain version
- `.gitignore`: ignores build artifacts
- `CHANGELOG.md`: version changelog (bilingual)

## Honesty Boundary

- The "candidate" designation is a judgment based on public research visibility, impact and existing scholarly recognition; it **is not a Nobel prediction**, and this repository does not claim original scientific results.
- The cloud runtime has no Lean toolchain or Mathlib cache installed; `lake build` is **not guaranteed to pass**, and the `sorry` in `Topic.lean` does not represent a completed proof.
- People, institutions, years and conclusions follow the traceable sources above; award attributions and exact volume/issue/page details not verified in retrieval are omitted.
- Never put any access credential, token or password into repository files or commit messages.

## License

The content of this repository is released under the Apache-2.0 licence; refer to the corresponding open-source licence terms.
