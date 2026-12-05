# ALU_audit literature set: SOURCES

Built 2026-11-11. Folder: `C:\work\ALU_audit\literature\`. Files are named firstauthor_year_journal; Europe PMC full-text XML is in `xml\`, supplementary files in `supp\`, preprints/slides/web pages in `other\`.
Every PDF was checked (first bytes `%PDF`, size over 50 kB, first page read); fake/challenge pages were deleted. No pirate source was used. Cloudflare challenges blocked several publisher/PMC/Europe PMC PDF routes; where Europe PMC XML was reachable it is saved instead (full text, status DOWNLOADED xml\...).

Access status values: DOWNLOADED <file> | OPEN-HTML-ONLY <url> | PAYWALLED <url> | BOT-BLOCKED <url> | NOT-IDENTIFIED.

## A. Cited in the README

| # | Citation | DOI | PMID / PMCID | Access | Needed for |
|---|---|---|---|---|---|
| 1 | Storer JM, Walker JA, Baker JN, et al. Framework of the Alu subfamily evolution in the platyrrhine three-family clade of Cebidae, Callithrichidae and Aotidae. Genes (Basel) 14(2):249, 2023 | 10.3390/genes14020249 | 36833175 / PMC9956951 | DOWNLOADED storer_2023_genes.pdf | COSEG arbitrary subfamily numbering; nomenclature standard (letter + number of diagnostic changes) |
| 2 | Carey KM, Patterson G, Wheeler TJ. Transposable element subfamily annotation has a reproducibility problem. Mobile DNA 12:4, 2021 (earlier preprint "Carey 2020": Research Square, doi 10.21203/rs.3.rs-86308/v3, not downloaded) | 10.1186/s13100-021-00232-4 | 33485368 / PMC7827986 | DOWNLOADED carey_2021_mobiledna.pdf | Subfamily labels are unstable in replicate copies; Alu 12.4 % discordant in segmental duplications |
| 3 | Wacholder AC, Cox C, Meyer TJ, et al. Inference of transposable element ancestry. PLoS Genet 10(8):e1004482, 2014 | 10.1371/journal.pgen.1004482 | 25121584 / PMC4133154 | DOWNLOADED wacholder_2014_plosgenet.pdf | Multiple source elements per subfamily; consensus-based ages biased |
| 4 | Konkel MK, Walker JA, Hotard AB, et al. Sequence analysis and characterization of active human Alu subfamilies based on the 1000 Genomes pilot project. Genome Biol Evol 7(9):2608, 2015 | 10.1093/gbe/evv167 | 26319576 / PMC4607524 | DOWNLOADED xml\konkel_2015_gbe.xml (PDF route BOT-BLOCKED: https://academic.oup.com/gbe/article/7/9/2608/592318) | AluYb7a3, AluYb8b1, AluYa4a1; 322 Alu variants; Y-lineage truth set |
| 5 | Vörösvácki D, Szakállas N, Kalmár A, et al. Active human transposable elements: long-read sequencing technologies, computational analysis (review). Biomolecules 16(9):1247, 2026 (this is the README's PMC13604091) | 10.3390/biom16091247 | 42793079 / PMC13604091 | DOWNLOADED xml\vorosvacki_2026_biomolecules.xml (PDF BOT-BLOCKED: https://pmc.ncbi.nlm.nih.gov/articles/PMC13604091/pdf/biomolecules-16-01247.pdf) | Alu 10.09 % / 308 Mbp of T2T. It is a review table; the primary source is Hoyt 2022 Table 2 (row 20) |
| 6 | Xing J, Hedges DJ, Han K, Wang H, Cordaux R, Batzer MA. Alu element mutation spectra: molecular clocks and the effect of DNA methylation. J Mol Biol 344(3):675-682, 2004 | 10.1016/j.jmb.2004.09.058 | 15533437 / none | PAYWALLED https://doi.org/10.1016/j.jmb.2004.09.058 (abstract read via PubMed only) | CpG : non-CpG substitution ratio about 6 for AluY and AluS |
| 7a | Noyes MD, Sui Y, Kwon Y, Koundinya N, et al. Long-read sequencing of families reveals increased germline and postzygotic mutation rates in repetitive DNA. Nat Commun 2026 | 10.1038/s41467-026-70342-1 | 41803180 / PMC13102968 | DOWNLOADED noyes_2026_natcommun.pdf | T2T-CHM13v2.0 de novo SNVs, Alu enrichment, callable fraction |
| 7b | Preprint of 7a: bioRxiv 2025.07.18.665621 (v1, 19 Jul 2025), "Long-read sequencing of trios reveals..." | 10.1101/2025.07.18.665621 | none | DOWNLOADED noyes_2025_biorxiv.pdf | Same numbers as 7a (checked, see claims) |
| 8 | Porubsky D, Dashnow H, Sasani TA, et al. Human de novo mutation rates from a four-generation pedigree reference. Nature, 2025 | 10.1038/s41586-025-08922-2 | 40269156 / PMC12240836 | DOWNLOADED porubsky_2025_nature.pdf | CEPH 1463 de novo SNVs on T2T-CHM13v2.0 |
| 9 | Price AL, Eskin E, Pevzner PA. Whole-genome analysis of Alu repeat elements reveals complex evolutionary history. Genome Res 14(11):2245-2252, 2004 | 10.1101/gr.2693004 | 15520288 / PMC525682 | DOWNLOADED price_2004_genomeres.pdf. Its 213 consensuses are in the online supplement, NOT retrieved (see section D) | 213 Alu subfamilies; origin of the COSEG algorithm |

## B. The paper behind "118,489 full-length AluY copies annotated in T2T-CHM13"

| # | Citation | DOI | ID | Access | Needed for |
|---|---|---|---|---|---|
| 10a | Halabian R, Storer JM, Hoyt SJ, Hartley GA, Brosius J, O'Neill RJ, Makalowski W. Exploring Alu-driven DNA transductions in the primate genomes. bioRxiv, 30 Apr 2024 (preprint; no published version found: bioRxiv API lists only v1, PubMed search found none) | 10.1101/2024.04.29.591526 | none | DOWNLOADED halabian_2024_biorxiv.pdf | Source of the number; uses CHM13v2.0_RM-2022MAR23.out; FL-AluY definition (start within 4 nt of consensus, reaches at least 267 nt) |
| 10b | Makalowski W. "How T2T human genome assembly enables better understanding of the human mobiliome" (slide deck, Univ. Münster; slide "Alu-mediated DNA transductions" lists "Full-length AluYs 118,489") | none | none | DOWNLOADED other\T2T_14agw_muenster_slides.pdf (the original URL https://bioinformatics.uni-muenster.de/home/presentations/T2T_14agw.pdf now answers 404/"Document is not found"; the file was fetched from the Wayback Machine copy of 2026-03-10) | Earlier version of the same analysis |

## C. Core background

| # | Citation | DOI | PMID / PMCID | Access | Needed for |
|---|---|---|---|---|---|
| 11 | Hoyt SJ, Storer JM, Hartley GA, et al. From telomere to telomere: the transcriptional and epigenetic state of human repeat elements. Science 376:eabk3112, 2022 | 10.1126/science.abk3112 | 35357925 / PMC9301658 | DOWNLOADED hoyt_2022_science.pdf (author manuscript, eScholarship). Preprint: other\hoyt_2021_biorxiv_preprint.pdf (10.1101/2021.07.12.451456) | T2T repeat annotation (RepeatMasker v2, Dfam 3.3); Table 2 Alu 308,309.7 kbp = 10.0926 % |
| 12 | Nurk S, Koren S, Rhie A, et al. The complete sequence of a human genome. Science 376, 2022 | 10.1126/science.abj6987 | 35357919 / PMC9186530 | DOWNLOADED xml\nurk_2022_science.xml (publisher PDF not fetched; preprint other\nurk_2021_biorxiv_preprint.pdf is a different version) | T2T-CHM13 assembly |
| 13 | Batzer MA, Deininger PL. Alu repeats and human genomic diversity. Nat Rev Genet, 2002 | 10.1038/nrg798 | 11988762 / none | PAYWALLED https://doi.org/10.1038/nrg798 | Review of Alu biology and subfamilies |
| 14 | Deininger P. Alu elements: know the SINEs. Genome Biol 12:236, 2011 | 10.1186/gb-2011-12-12-236 | 22204421 / PMC3334610 | DOWNLOADED deininger_2011_genomebiol.pdf | Review |
| 15 | Batzer MA, Deininger PL, Hellmann-Blumberg U, Jurka J, Labuda D, Rubin CM, Schmid CW, Zietkiewicz E, Zuckerkandl E. Standardized nomenclature for Alu repeats. J Mol Evol 42:3-6, 1996 | 10.1007/bf00163204 | 8576960 / none | PAYWALLED https://doi.org/10.1007/BF00163204 | The nomenclature itself |
| 16 | Jurka J, Smith T. A fundamental division in the Alu family of repeated sequences. Proc Natl Acad Sci USA 85:4775, 1988 | 10.1073/pnas.85.13.4775 | 3387438 / PMC280518 | BOT-BLOCKED https://pmc.ncbi.nlm.nih.gov/articles/PMC280518/ (PNAS and Europe PMC routes both gave Cloudflare challenge; no Europe PMC XML) | First J/S split |
| 17 | Bennett EA, Keller H, Mills RE, et al. Active Alu retrotransposons in the human genome. Genome Res 18:1875, 2008 | 10.1101/gr.081737.108 | 18836035 / PMC2593586 | BOT-BLOCKED https://pmc.ncbi.nlm.nih.gov/articles/PMC2593586/ (also https://genome.cshlp.org/content/18/12/1875.full.pdf; OpenAlex lists it as free to read) | Active source elements |
| 18 | Cordaux R, Hedges DJ, Batzer MA. Retrotransposition of Alu elements: how many sources? Trends Genet 20:464, 2004 (volume/page from memory, DOI is verified) | 10.1016/j.tig.2004.07.012 | 15363897 / none | PAYWALLED https://doi.org/10.1016/j.tig.2004.07.012 | Number of source genes |
| 19 | Roy AM, Carroll ML, Nguyen SV, Salem AH, Oyeniran OO, Batzer MA, Deininger PL. Potential gene conversion and source genes for recently integrated Alu elements. Genome Res 10:1485, 2000 | 10.1101/gr.152300 | 11042148 / none | BOT-BLOCKED https://genome.cshlp.org/content/10/10/1485.full.pdf (site returned its home page twice; OpenAlex lists it as free to read) | Gene conversion in Alu |
| 19b | Roy-Engel AM, Salem AH, Oyeniran OO, et al. Active Alu element "A-tails": size does matter. Genome Res 12:1333, 2002 (extra; not gene conversion) | 10.1101/gr.384802 | 12213770 / PMC186649 | DOWNLOADED royengel_2002_genomeres.pdf | A-tail length, only if A-tails matter |
| 20 | Styles P, Brookfield JFY. Analysis of the features and source gene composition of the AluYg6 subfamily of human retrotransposons. BMC Evol Biol 7:102, 2007 | 10.1186/1471-2148-7-102 | 17603915 / PMC1925064 | DOWNLOADED styles_2007_bmcevolbiol.pdf | Source genes, gene conversion, back mutation at diagnostic sites |
| 21 | Styles P, Brookfield JFY. Source gene composition and gene conversion of the AluYh and AluYi lineages of retrotransposons. BMC Evol Biol 9:102, 2009 | 10.1186/1471-2148-9-102 | 19442302 / PMC2686708 | DOWNLOADED styles_2009_bmcevolbiol.pdf | AluYh / AluYi, up to 14 sources in AluYi6 |
| 22 | Kojima KK. Alu monomer revisited: recent generation of Alu monomers. Mol Biol Evol 28(1):13-15, 2011 (online 2010). NOTE: the README says "Kojima 2018"; this paper is 2010/2011. | 10.1093/molbev/msq218 | 20713470 / none | PAYWALLED https://doi.org/10.1093/molbev/msq218 | FLAM/FRAM/monomer recent generation |
| 22b | Kojima KK. Human transposable elements in Repbase: genomic footprints from fish to humans. Mobile DNA 9:2, 2018 (the Kojima paper from 2018; likely what "2018" meant, owner to confirm) | 10.1186/s13100-017-0107-y | 29308093 / PMC5753468 | DOWNLOADED kojima_2018_mobiledna.pdf | Repbase Alu/FLAM/FRAM/FAM entries |
| 23 | Quentin Y. Fusion of a free left Alu monomer and a free right Alu monomer at the origin of the Alu family in the primate genomes. Nucleic Acids Res 20(3):487-493, 1992 | 10.1093/nar/20.3.487 | 1741283 / PMC310412 | DOWNLOADED quentin_1992_nar_FLAM_FRAM.pdf | FLAM/FRAM fusion origin |
| 24 | Quentin Y. Origin of the Alu family: a family of Alu-like monomers gave birth to the left and the right arms of the Alu elements. Nucleic Acids Res 20(13):3397-3401, 1992 | 10.1093/nar/20.13.3397 | 1378589 / PMC312495 | DOWNLOADED quentin_1992_nar_FAM.pdf | FAM from 7SL |
| 25 | Storer J, Hubley R, Rosen J, Wheeler TJ, Smit AF. The Dfam community resource of transposable element families, sequence models, and genome annotations. Mobile DNA 12:2, 2021 | 10.1186/s13100-020-00230-y | 33436076 / PMC7805219 | DOWNLOADED storer_2021_mobiledna.pdf | Dfam |
| 26 | Hubley R, Finn RD, Clements J, Eddy SR, Jones TA, Bao W, Smit AFA, Wheeler TJ. The Dfam database of repetitive DNA families. Nucleic Acids Res 44:D81-D89, 2016 | 10.1093/nar/gkv1272 | 26612867 / PMC4702899 | DOWNLOADED hubley_2016_nar.pdf | Dfam |
| 27 | Wheeler TJ, Clements J, Eddy SR, Hubley R, et al. Dfam: a database of repetitive DNA based on profile hidden Markov models. Nucleic Acids Res 41:D70, 2013 | 10.1093/nar/gks1265 | 23203985 / PMC3531169 | DOWNLOADED xml\wheeler_2013_nar.xml (PDF BOT-BLOCKED: https://academic.oup.com/nar/article-pdf/41/D1/D70/3714131/gks1265.pdf) | Dfam / nhmmer |
| 28 | COSEG program (no paper). Maintained by R. Hubley: https://github.com/rmhubley/coseg ("Transposable Element Subfamily Detection"); its README says it derives from Alkes Price's code for Price, Eskin, Pevzner 2004. Storer 2023 cites it as "RepeatMasker utility program COSEG" with reference Smit AFA, Hubley R, Green P. RepeatMasker Open-4.0, 2013-2015, http://www.repeatmasker.org (download page http://www.repeatmasker.org/COSEGDownload.html) | none | none | DOWNLOADED other\coseg_github_README.md | What to cite for COSEG; COSEG descends from the 213-subfamily method |

## D. Supplementary files

| Source | File / name | URL | Columns / content | Access |
|---|---|---|---|---|
| Noyes 2026 Nat Commun | Supplementary Data 1 (sheet "Supplementary Data 1" of MOESM3) 6,632 rows | https://static-content.springer.com/esm/art%3A10.1038%2Fs41467-026-70342-1/MediaObjects/41467_2026_70342_MOESM3_ESM.xlsx | Sample, Chromosome, Position (T2T-CHM13v2.0), Reference, Alternate, Variant Class, Origin (germline/postzygotic), Inheritance, MNM ID. Per-site coordinates: YES | DOWNLOADED supp\noyes_nc_MOESM3_ESM.xlsx |
| same | Supplementary Data 2 (functional annotation, 6,062 rows) | same workbook | Variant ID (sample_chr_pos_ref_alt), Role, consequence, gene, NDD flags, ... plus columns "SegDup", "RepeatMasker", "SimpleRepeat", "platinumTRs" (T2T-based repeat overlap per site) | in the same file |
| same | Supplementary Data 3 (de novo SVs, 43 rows); Data 4 (parent-of-origin counts, 146 rows); Data 5 (gnomAD v4.1 frequencies, GRCh38 positions, 5,873 rows) | same workbook | | in the same file |
| same | Source Data (MOESM6) | https://static-content.springer.com/esm/art%3A10.1038%2Fs41467-026-70342-1/MediaObjects/41467_2026_70342_MOESM6_ESM.xlsx | Sheet "Figure 4A"/"4B"/"Supp. Figure 15": per sample and region (autosomes, alu, SINE, LINE, exons, segdup classes, centromeres): variant_type (dnm/pzm), mutation_count, callable_space, total_space, mutation_rate, callable_fraction. This is the callable denominator per region per sample, NOT a per-site mask | DOWNLOADED supp\noyes_nc_MOESM6_ESM.xlsx |
| same | Description of Additional Supplementary Files (MOESM2) | .../41467_2026_70342_MOESM2_ESM.pdf | file list | DOWNLOADED supp\noyes_nc_MOESM2_description.pdf |
| same | Supplementary Information PDF (MOESM1), Reporting Summary, Transparent Peer Review | .../41467_2026_70342_MOESM1_ESM.pdf, _MOESM4_, _MOESM5_ | figures/notes; not needed | not downloaded |
| Noyes code | GitHub mdnoyes/denovo_calling (Zenodo 10.5281/zenodo.18736932); folder callable_genome holds the Snakefile that produces per-sample callable BED/TSV, but no BED output is in the repository (only a reference-interval file t2t_2.0.bed of 412 bytes). Raw reads are controlled access (SFARI Base SFARI_DS0000104, NDA 3780) | https://github.com/mdnoyes/denovo_calling | | README and Snakefile saved as supp\noyes_github_README.md and supp\noyes_github_callable_genome_Snakefile.txt. Per-site callable mask: NOT public (could not find it) |
| Porubsky 2025 Nature | Supplementary Table 10 "De novo mutations and their rates in CEPH 1463" | https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-025-08922-2/MediaObjects/41586_2025_8922_MOESM12_ESM.xlsx | Sheet "SNVs" (772 rows: 652 germline, 120 postzygotic): sample, chromosome, T2T-CHM13v2.0 position, ref, alt, variant origin, inheritance, children with allele, HiFi/ONT/Illumina AB, parental AB. Other sheets: indels (non-TR), TRs, SVs, chrY, centromeres, "mutation rates" (denominators per region; no Alu row). Per-site coordinates: YES | DOWNLOADED supp\porubsky_nature_SuppTable10.xlsx |
| same | Supplementary Information PDF (Notes incl. Note 4 on callable genome) | .../41586_2025_8922_MOESM1_ESM.pdf | | DOWNLOADED supp\porubsky_nature_SuppInfo.pdf (not read in full) |
| same | Open data (read data, assemblies, variant calls) | https://registry.opendata.aws/platinum-pedigree/ ; `aws s3 ls --no-sign-request s3://platinum-pedigree-data/` ; registry page states license CC BY 4.0 | per-site callable mask not found by me; not looked for inside the bucket | not downloaded |
| Price 2004 | Online supplement with the 213 consensus sequences ("listed elsewhere (see online Supplemental materials)") | none found: https://genome.cshlp.org/content/suppl/2004/10/18/14.11.2245.DC1 and .../content/14/11/2245/suppl/DC1 both 404; PMC page lists no supplement; Europe PMC says not an open-access article; author page http://www.cs.ucsd.edu/~aprice/alu.html redirects and Wayback is rate-limiting | | BOT-BLOCKED / could not retrieve. Owner: open https://doi.org/10.1101/gr.2693004 in a browser and look for "Supplemental Material" |

Rough count from Noyes Source Data (Figure 4A, variant_type "dnm", 73 samples): 704 germline SNVs in Alu out of 5,072 autosomal; mean callable Alu space 287.3 Mb (96 % of 298 Mb). The README estimate of 600-800 is consistent. Postzygotic ones are a separate row set.

## E. Recent papers (2020-2026) for novelty

| # | Citation | DOI | PMID / PMCID | Access | Why relevant |
|---|---|---|---|---|---|
| 29 | Nikitin D, et al. Transposable element-host genome evolutionary arms race revealed by multi-modal epigenomic profiling in a telomere-to-telomere human genome reference. R Soc Open Sci 13, 2026 | 10.1098/rsos.260639 | none | BOT-BLOCKED https://royalsocietypublishing.org/doi/10.1098/rsos.260639 (403) | Per a search summary only (NOT opened by me): reports Alu subfamilies in T2T-CHM13 (AluYb8, AluYb9 most prominent). Owner to read |
| 30 | Li S, Gozashti L, Connelly C, Goubert C, et al. Direct identification of de novo mobile element insertions from single molecule sequencing of human sperm. bioRxiv (v2, 2026); the PubMed record 41278641 lists Li S, Aston K, Gleeson JG as authors | 10.1101/2025.10.25.684559 | 41278641 / PMC12633430 | DOWNLOADED li_2025_biorxiv.pdf | Abstract: de novo Alu insertions are mainly AluYa5 and AluYb8; direct source-activity data |
| 31 | Devine SE. Emerging opportunities to study mobile element insertions and their source elements in an expanding universe of sequenced human genomes. Genes 14:1923, 2023 | 10.3390/genes14101923 | 37895272 / PMC10606232 | DOWNLOADED devine_2023_genes.pdf | Review; source elements of Alu, L1, SVA from genome data |
| 32 | Doronina L, Reising O, Schmitz J. Gene conversion amongst Alu SINE elements. Genes 12(6):905, 2021 | 10.3390/genes12060905 | 34208107 / PMC8230782 | DOWNLOADED xml\doronina_2021_genes.xml | Abstract: 68,097 Alu insertions compared in primates, 98 clear gene conversion cases; directly bears on the gene-conversion limit of subfamily calls |
| 33 | Tang W, Liang P. Alu master copies serve as the drivers of differential SINE transposition in recent primate genomes. Anal Biochem 606:113825, 2020 | 10.1016/j.ab.2020.113825 | 32712063 / none | PAYWALLED https://doi.org/10.1016/j.ab.2020.113825 | Title only seen; source (master) copies of Alu; not opened |
| 34 | Zhuo X, Tomlinson C, Belter EA Jr, et al. Characterizing cytosine methylation of polymorphic transposable element insertions using the human pangenome resources. Genome Res 36:1108-1124, 2026 | 10.1101/gr.281571.125 | 42134985 / PMC13262945 | DOWNLOADED zhuo_2026_genomeres.pdf | Methylation (therefore CpG substitutability) of new Alu insertions in pangenome assemblies |
| 35 | Halabian et al. 2024 (row 10a) | | | | AluY set in T2T-CHM13 (source of 118,489) |
| 36 | Kojima 2018 (row 22b) | | | | Repbase Alu entries |
| 37 | Shahatit S, Monlong J, Makova KD, Fiston-Lavier A-S. Patterns of transposable element variations in the human pangenome reference consortium v1 dataset. Hum Genomics, Article in Press, 2026 | 10.1186/s40246-026-01064-0 | none yet | DOWNLOADED shahatit_2026_humgenomics.pdf (full accepted text; Springer serves it as "_reference.pdf"). Supplementary workbook from github.com/asfistonlavie/HPRCv1_MEI: supp\shahatit_2026\supp_data_Rdataframes_HumGenom.xlsx | HPRC v1: 6,407 biallelic TE variants, 4,573 Alu with full inserted sequences and GRCh38 coordinates (Sheet1). Read in full; digest https://github.com/Toki-bio/knowlege/blob/main/genomics/human-pangenome-te-variants-hprc.md |

Not found: a 2020-2026 paper that analyses Alu subfamily structure or CpG decay genome-wide in T2T-CHM13 (I could not find one; searches were PubMed and web, not exhaustive). Pre-2020 but relevant and not downloaded: Konkel et al. 2017 Mobile DNA, "Discovery of rare, diagnostic AluYb8/9 elements in diverse human populations" (PMC5531096; 68 rare elements, 11 with source-element hallmarks, from a search summary).

## F. README claims checked

Section 2 and 3 literature statements. Every quote below is from a text I opened (PDF or XML text extracted locally), except where "abstract only" is stated.

1. **Storer 2023: COSEG numbers subfamilies arbitrarily, no regard to stepwise accumulation, each primate genome gets its own list.** CONFIRMED. Introduction, para 2 (PDF p. 2): "However, the COSEG output assigns subfamily names arbitrarily, starting with subfamily "0" and going through to subfamily x, in no particular order and with no regard for the step-wise accumulation of diagnostic mutations." Abstract: "this naming convention can become increasingly confusing as more genomes are independently analyzed." The words "lineage by lineage" are the README's paraphrase; the paper says COSEG "identified entire lineages of subfamilies simultaneously" (Abstract), per genome. The paper's journal data: Genes 14:249 (checked from the PDF title block and Europe PMC).
2. **"More than 10 % of replicate copies change RepeatMasker subfamily between runs (Carey 2020)".** WRONG as worded; the finding is real. Reference is Carey, Patterson, Wheeler, Mobile DNA 12:4 (2021); the 2020 item is the Research Square preprint. The 10 % is not "between runs": it is between two copies of the same insertion (segmental-duplication pairs in human, and human-chimp homologous pairs), each annotated once. Abstract: "We find that standard methods annotate over 10% of replicates as belonging to different subfamilies, despite the fact that they are expected to be annotated as belonging to the same subfamily." Results, segmental duplications: "The extent of discordant annotation varied among families (Table 1), but was high in both younger TE families (Alu, 12.4%) and older families (L1, 14.1%)." (16,962 pairs in all families.) Whether RepeatMasker gives different results when run twice on the same copy is not what is measured. I did not find the human-chimp Alu percentage in the extracted text (it is in the table).
3. **Wacholder 2014: many subfamilies contain several source elements; consensus-based ages need reassessment.** CONFIRMED. Abstract: "computational and experimental work indicates that many of the subfamilies generated by these methods contain multiple source elements." and "Our results strongly indicate that a reassessment of subfamily structures is necessary to obtain accurate estimates of mutation processes, phylogenetic relationships and historical times of activity." Discussion: "this prior widespread use of subfamily consensus sequences as the single ancestral subfamily source sequence to analyze TE mutation patterns [14] has led to over-estimation of substitution rates and TE divergence times". Note: the data are LAVA (gibbon) and human AluSc only; Results: "57 LAVA sequences (6.5%) and 19 Alu sequences (2%) are assigned to different subfamilies than their most probable ancestor."
4. **Konkel 2015: active human subfamilies keep being added, AluYb7a3, AluYb8b1, AluYa4a1.** CONFIRMED. Abstract: "Alu Ya5 is currently the most active Alu subfamily in the human lineage, followed by Alu Yb8, and many others including three newly identified subfamilies we have termed Alu Yb7a3, Alu Yb8b1, and Alu Ya4a1." Volume 7, first page 2608 confirmed in the XML.
5. **Alu is about 10.09 % of T2T-CHM13 (308 Mbp), table in PMC13604091.** CONFIRMED. Biomolecules 2026, Table 4 "TE content of the GRCh38 and T2T reference genomes. Data from [16] are rounded." row: "Alu 10.43 304 10.09 308". Reference [16] is Hoyt 2022. Primary value: Hoyt 2022 Table 2 (supplement table in the author manuscript): "Alu 308,309.7 10.0926 304,734.4 10.4283" for CHM13v1.1 RMv2 and GRCh38 RMv2. These are v1.1 annotations (the audit uses v2.0).
6. **Halabian 118,489.** FOUND (section B). Abstract: "We analyzed 118,489 full-length AluY subfamilies annotated within the first complete human reference genome, T2T-CHM13." Results (p. 7): "The initial count of AluY subfamily members from the RepeatMasker output (CHM13v2.0_RM-2022MAR23.out) provided by the T2T consortium was 166,483. However ... we extracted only 128,695 full-length AluYs ... we excluded the full-length AluYs that were located within segmental duplication regions ... Consequently, our analysis comprised 118,489 full-length AluYs". Table 1: human 166,483 / 118,489 / TSD 118,157. Thus 118,489 is full-length AluY outside segmental duplications, not all full-length AluY (128,695).
7. **Xing 2004: published Alu CpG : non-CpG ratio about 6.** CONFIRMED, abstract only (full text paywalled). "Our results indicate a relatively constant CpG versus non-CpG substitution ratio of approximately 6 for the young (AluY) and intermediate (AluS) Alu subfamilies." It is a ratio of substitution density from 5,296 elements in 20 subfamilies. The 5.8 measured value comes from the other repository and was not checked.
8. **Noyes: 73 children, 42 families, 6,030 validated de novo SNVs, T2T-CHM13v2.0.** CONFIRMED (published and preprint). Abstract: "73 children from 42 autism families (157 individuals)"; Results: "With T2T-CHM13v2.0 as a reference genome ... Ultimately, 6030 de novo SNVs passed our validation criteria". Methods: "a final callset of 6030 autosomal SNVs".
9. **Alu germline enrichment p = 9.93e-6, not in L1, in the preprint.** CONFIRMED in both. Published, Results ("DNM rate" section): "Notably, we find a germline-specific enrichment in Alus (two-sided t-test with Benjamini-Hochberg correction, p-value = 9.93 x 10-6) and SINEs (p-value = 2.35 x 10-4). LINEs, on the other hand, show no enrichment for germline or PZMs (p-value = 0.34 and 0.96, respectively)". The same sentence is in the preprint v1 (lines 285-288). Fig. 4 legend gives a different number for postzygotic Alu: "Alus 0.064".
10. **About 91.7 % of the genome was callable.** CONFIRMED. "we estimate that 91.7% (2.66/2.90 Gbp, s.d. = 23.5 Mbp) (Fig. 4a) of the human genome was assayed in this study." Source Data shows Alu callable fraction about 0.96.
11. **No per-subfamily or CpG-split analysis in the preprint text.** CONFIRMED for preprint and published text (searched for "subfamil", "AluY", "AluS", "CpG": CpG appears only in the mutation-spectrum comparison germline vs postzygotic, e.g. "23% fewer postzygotic CpG>TpG mutations"; no Alu subfamily or Alu-CpG analysis).
12. **Porubsky: four-generation CEPH 1463 pedigree; de novo calls in Supplementary Table 10.** CONFIRMED. Abstract/Results: "28 members from a four-generation family (CEPH 1463 pedigree)"; "(Fig. 2d, Supplementary Fig. 33c and Supplementary Table 10)"; the table is titled "De novo mutations and their rates in CEPH 1463" and holds per-site T2T-CHM13v2.0 SNVs (652 germline + 120 postzygotic). Open data: Data availability "AWS Open Data program (s3://platinum-pedigree-data/)"; the AWS registry page says "License CC BY 4.0".
13. **Price 2004: 213 Alu subfamilies.** CONFIRMED. "we have identified and statistically validated 213 Alu subfamilies, each defined by a consensus sequence." Also: "we exclude insertion/deletion mutations, frequent CpG mutations, and mutations to nucleotide values already present in other subfamilies as a means of identifying new subfamilies (see Methods)".
14. **Section 3 "Not verified: whether supplementary tables give per-site coordinates; whether callable mask is published".** Answered: per-site coordinates YES in Noyes Supplementary Data 1 and Porubsky Supplementary Table 10 (SNVs sheet). Callable mask: only per-sample per-region callable base counts (Noyes Source Data); per-site mask not found in the supplements or the GitHub repository (pipeline only).
15. **Expected Alu de novo SNVs 600-800.** Not a literature claim; Noyes Source Data sums to 704 germline SNVs in Alu (73 samples), postzygotic not included.

## G. Surprising points

- The 118,489 number comes from a 2024 bioRxiv preprint on Alu transductions (Halabian et al.), with Storer and Hoyt as co-authors; it is AluY outside segmental duplications, using CHM13v2.0 RepeatMasker of 2022-03-23. An earlier slide deck gives the same number twice, including for "AluYs with TSD", while the preprint has 118,157 with TSD.
- COSEG is derived from Price's own code (README of github.com/rmhubley/coseg), so Price 2004 and COSEG are one lineage of method.
- The README's "Kojima 2018 Alu monomer revisited" does not match: the Alu monomer paper is Kojima 2010 (Mol Biol Evol).
- Carey's 10 % is a replicate-pair discordance, not run-to-run variation.
- Hoyt's 10.09 % is for T2T-CHM13v1.1, not v2.0.

## G. Fetched by hand by the owner, 2026-11-11 (supersedes the BOT-BLOCKED status above)

| source | file in `literature/` | read |
|---|---|---|
| Nikitin DM 2026, R Soc Open Sci 13:260639, 10.1098/rsos.260639 (single author) | `rsos.260639.pdf` | abstract, introduction, section on subfamilies, methods |
| Bennett et al. 2008, Genome Res 18:1875 | `1875.pdf` | title page only |
| Jurka & Smith 1988, PNAS 85:4775 | `jurka-smith-1988-a-fundamental-division-in-the-alu-family-of-repeated-sequences.pdf` | title page only |
| Roy et al. 2000, Genome Res 10:1485 | `Genome Res.-2000-Roy-1485-95.pdf` | title page only |

Nikitin 2026 is not an Alu subfamily analysis. It correlates ChIP-seq signal with divergence from consensus for
3.7 million TEs in 1122 RepeatMasker subfamilies. Methods: "I used the T2T genome RepeatMasker classification without
any amendments to comply with the widely accepted RepeatMasker classification." Age proxy: Kimura CpG-adjusted
divergence from the RepeatMasker `.align` file. Alu result: AluYb8 and AluYb9 gain CTCF binding; "none of the remaining
22 AluY subfamilies or other SINEs present in the T2T RepeatMasker track displayed significant correlations".
It points to a newer RepeatMasker run of hs1 (RepeatMasker 4.2.2, Dfam 3.9, dated 2025-10-31):
<https://www.repeatmasker.org/genomes/hs1/rmsk4.2.2_dfam3.9_rb20181026_rmb/> (`hs1.fa.out.gz` 187 MB,
`hs1.fa.align.gz` 2.8 GB with per-copy alignments to the consensus).

## H. Second batch fetched by hand by the owner, 2026-11-11 (supersedes the PAYWALLED status above)

| source | file in `literature/` | read |
|---|---|---|
| Xing et al. 2004, J Mol Biol 344:675, 10.1016/j.jmb.2004.09.058 | `1-s2.0-S0022283604012161-main.pdf` | abstract, introduction, first Results section (pp. 1-3) |
| Tang & Liang 2020, Anal Biochem, 10.1016/j.ab.2020.113825 | `1-s2.0-S0003269720303572-main.pdf` | abstract, introduction, methods |
| Kojima 2010/2011, Mol Biol Evol 28:13, 10.1093/molbev/msq218 | `msq218.pdf` | title page only |
| Cordaux, Hedges, Batzer 2004, Trends Genet 20:464, 10.1016/j.tig.2004.07.012 | `1-s2.0-S0168952504002124-main.pdf` | not yet (first page starts with the previous article's references) |
| Batzer et al. 1996, J Mol Evol 42:3 | `Batzer20et20al.20199620J20Molecular20Evolution20nomenclature.pdf` | title page only |
| Batzer & Deininger 2002, Nat Rev Genet 3:370 | `alu.pdf` | title page only |

**Xing 2004, CpG : non-CpG ratio about 6: CONFIRMED from the full text** (was abstract only). Results, "Substitution
densities in Alu elements", pp. 2-3: "5296 Alu elements from 20 subfamilies"; "For most of the young AluY subfamilies,
the ratio R varies from 4.80 to 9.27. The single exception is the AluYa5a2 subfamily (R = 43.77)" (33 elements,
excluded); "an average R for AluY subfamilies of 6.72. For the intermediate AluS subfamilies, R ranged from 5.42 to 7.01
with an average of 6.18 ... By contrast, the oldest AluJ subfamilies exhibited substantially lower R values, with an
average of 3.67 (Table 1)."

**Tang & Liang 2020 does not overlap with the audit.** Six primate genomes, human as GRCh38/hg38 (not T2T), RepeatMasker
annotation from UCSC taken as given; it defines "master copies" by best-match relations between copies and reports
"5401 Alu master copies with 99% being from the AluY subfamily".

## I. Third batch fetched by the owner, 2026-12-03 (old subfamily-method papers; read for the aln_combos work)

Context: these were read for a new tool that tabulates combinations of letters at several positions carried by the
same copies (C:\work\aln_combos; notes in C:\work\SINE_discriminator\consensus_4d_idea.md). DOIs checked in Crossref
(title, year, volume/pages).

| source | DOI | file in `literature/` | read |
|---|---|---|---|
| Jurka J, Milosavljevic A. Reconstruction and analysis of human Alu genes. J Mol Evol 32:105-121, 1991 | 10.1007/bf02515383 | `jurka_1991_jmolevol.pdf` | in full except the appendix sequences (pp. 12-17) |
| Quentin Y. The Alu family developed through successive waves of fixation closely connected with primate lineage history. J Mol Evol 27:194-202, 1988 | 10.1007/bf02100074 | `quentin_1988_jmolevol.pdf` | in full |
| Quentin Y. Successive waves of fixation of B1 variants in rodent lineage history. J Mol Evol 28:299-305, 1989 | 10.1007/bf02103425 | `quentin_1989_jmolevol.pdf` | in full |
| Britten RJ, Baron WF, Stout DB, Davidson EH. Sources and evolution of human Alu repeated sequences. PNAS 85:4770-4774, 1988 | 10.1073/pnas.85.13.4770 | `britten_1988_pnas.pdf` | in full |
| Faulkner DV, Jurka J. Multiple aligned sequence editor (MASE). Trends Biochem Sci 13:321-322, 1988 | 10.1016/0968-0004(88)90129-6 | `faulkner_1988_tibs.pdf` | in full |
| Keich U, Pevzner PA. Finding motifs in the twilight zone. Bioinformatics 18:1374, 2002 (source of Price's "biprofiles") | 10.1093/bioinformatics/18.10.1374 | `keich_2002_bioinformatics.pdf` | read by an agent, not yet by me |
| Cordaux, Hedges, Batzer 2004 (row 18) | 10.1016/j.tig.2004.07.012 | `1-s2.0-S0168952504002124-main.pdf` (second copy fetched as j.tig.2004.07.012.pdf) | in full (2026-12-03); volume/pages confirmed 20:464-467 |

Also now read in full (2026-12-02/03): Jurka & Smith 1988 (row 16), Price 2004 (row 9), Quentin 1992 x2 (rows 23, 24);
Wacholder 2014 (row 3) pp. 1-4 only.

What each says about linked positions (quotes from the texts):
- **Jurka & Smith 1988**: diagnostic positions found with MASE's "column-correlation" function, "originally designed to
  perform automatic searches for compensatory mutations"; one explicit triple: "16 sequences containing simultaneously
  thymine at position 244 and adenine at position 272 ... 14 of the above 16 sequences contain an extra adenine in
  position 264"; consensus Fig. 1 marks other subfamilies' bases in capitals (major) and lowercase (minor).
- **Faulkner & Jurka 1988 (MASE)**: "COLUMN-CORRELATION lists the total number of simultaneous and non-simultaneous base
  differences between the aligned sequences in any two sequence positions. Each sequence can be compared either to a
  reference sequence (order independent), or to its nearest neighbor (order dependent). The probability ... is
  evaluated using the binominal formula." Any two columns can be displayed side by side.
- **Britten et al. 1988**: "shared differences (SD)" from the consensus; Fig. 2 = diagnostic positions sorted by sharing,
  copies ordered by divergence, CpG positions below the line "to show the lack of pattern in the sharing of mutations at
  these hot spots"; "the presence of any one of these nucleotides most often implies that the others of the set will be
  present"; "Our evidence for subfamily structure is that particular groups of mutations are correlated" (as opposed to
  slicing a divergence distribution, whose boundaries "would be totally arbitrary"); Fig. 3: non-CpG, non-diagnostic
  positions mutate independently (pair divergence vs consensus divergence slope 0.52, expected 0.50); CpG decay "~3/4 of
  the mutations" early, stops at ~33 %.
- **Quentin 1988**: consensus shown with the first, second and third most frequent base at every position, plus
  insertions and deletions, when present in more than 10 % of copies (Fig. 2); "only the very frequent base changes
  (between 10% and 50%) have been considered"; each copy coded as a binary string of these changes (Fig. 3); copies
  grouped by correspondence analysis + automatic classification; groups = changes shared by >70 % of members (Fig. 5);
  CpG changes "make little contribution to group discrimination".
- **Quentin 1989 (mouse B1)**: same method; with all very frequent changes the discrimination was poor, "related to the
  shortness (135 bp) and the low copy number (51) of B1, but also to the lability of CpG"; "A correspondence analysis on
  positions that do not occur in a CpG distinguish at least six possible B1 subfamilies".
- **Jurka & Milosavljevic 1991**: diagnostic position = majority base differs between the two subfamilies of a split;
  MASC recursive splitting; significance test by prediction: hide the most diagnostic position, assign test copies to a
  subfamily from all other positions, guess the hidden base; binomial P against always guessing the overall majority
  (example 50 of 57 vs 37/57, P = 0.0001); separate preliminary (259) and testing (369) sets; diagnostic insertions and
  deletions kept as extra evidence ("A insert after 264 in ~90 % Sp, >50 % Sq, ~4 % Sx").
- **Cordaux et al. 2004**: median-joining networks of whole sequence types per subfamily; reticulations
  ("multidimensional") from CpG homoplasy "disappeared" when CpG sites were excluded; 10-20 % of members are secondary
  source genes contributing 20-40 % of copies; method ref Bandelt et al. 1999 Mol Biol Evol 16:37.
