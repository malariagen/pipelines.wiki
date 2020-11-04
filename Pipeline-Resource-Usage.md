Below are the bare minimum resource usage requirements for running upcoming malariagen pipelines.  They do not include resource usage for Copy Number Variation calling, but those pipelines will presumably be less intensive as the original alignment.  

 
# Resource Required to Process All Mosquito Samples for AG3.2
15k mosquito samples

### RAM: 
Nodes with at least 10GB RAM per sample

### Runtime:
750k hrs = 50 hr/sample x 15k samples   for mosquito

### Disk:
300 TB = 20GB/sample x 15k samples
 
 
# Resource Required to Process All Parasite Samples for PF8.0:

### RAM:
1 machine with at least 175GB RAM.  We would only need this large RAM machine for a couple of weeks.
Many smaller nodes with at least 20 GB RAM to process remainder of parasite pipelines

### Runtime:
56K days

### Disk:
360TB
 

 
# Per-Sample, Per-Cohort Resource Breakdown
 
Total Mosquito Samples = 15k, Total Parasite Samples = 35k
 
From VRpipe Pipelines for AG3.1, PF6.0:
 
## Mosquito: 

### RAM: 
- Max RAM Per Sample:  ~70 GB
- Mean RAM per Sample: ~10GB
- Walltime, single threaded jobs:
- Max Runtime Per Sample:  ~70hr
- Mean Runtime Per Sample: ~50hr

### Disk:
- Mean Final Size Per Sample:  ~20GB
- Mean Peak Size Per Sample (before intermediate files deleted):  ~80GB
- Mean Final File & Directory Count Per Sample:  ~520
- Mean Peak File & Directory Count Per Sample:  ~2300

## Parasite: 

### RAM: 
- Mean RAM for Alignment, BQSR, HaplotypeCaller per sample: ~10GB
- Mean RAM for Joint. Genotyping Per 20k sample Cohort:  ~10GB
- Mean RAM for Variant Recalibration Model Building Per 20k sample Cohort-10kbp Interval:  ~100GB
- Mean RAM for ApplyRecalibration & VariantFiltration Per 20k sample Cohort-10kbp Interval Variant Filtration:  ~10GB
- RAM for all 35k samples = 175GB RAM = 100GB per 20k samples x 35k samples  for VariantRecalibration Model Building. 
- For all 35k samples:  20 GB RAM = 10 GB per 20k samples x 35k samples   to process remainder of parasite pipelines
 
### Walltime, single threaded jobs:
- Mean walltime for Alignment, BQSR, & HaplotypeCaller per sample:  35 hours
- Mean walltime for Joint Genotyping per 20k sample cohort Per 10kbp interval:   30 hours
- Mean walltime for VariantRecalibration Model Building per 20k sample cohort:  30 hours
- Mean walltime for ApplyRecalibration & VariantFiltration per 20k sample cohort Per 10kbp interval: 2 hours
- For all 35k samples:  1337052 hrs = 56K days = [35 hr per sample x 35k samples for Alignment & BQSR & HaplotypeCaller] + [30hr per 20k samples per interval  x 35k samples x 2k intervals for Joint Genotyping ] + [30hr per 20k samples   x 35k samples for Variant Recalibration Model Building] + [2hr per 20k sample cohort per  interval x 35k samples x 2k intervals for ApplyRecalibration & VariantFiltration]
 
### Disk: 
- Mean Final Size For Alignment &BQSR Per Sample:  10 GB BAM
- Mean Final Size for HaplotypeCaller Per Sample:  0.1GB
- Mean Final Size for JointGenotyping Per 20k Sample Cohort Per 10kbp Interval:  0.6GB
- Mean Final Size for VariantRecalibration Model Building Per 20k Sample Cohort:  1GB
- Mean Final Size For ApplyRecalibration & VariantFiltration Per 20k Sample Cohort Per 10kbp Interval:  0.6 GB
- For all 35k samples:    358 TB = 357701.75 GB = [10 GB per sample x 35k samples for Alignment] + [0.1GB per sample x 35k samples for HaplotypeCaller] + [0.6GB per 20k samples per interval  x 35k samples X 2k intervals for Joint Genotyping] + [1GB per 20k samples x 35k samples for VariantRecalibration] + [0.6GB per 20k samples per interval  x 35k samples x 2000 intervals for ApplyRecalibration & Variantfiltration]
 
 
 
 
I’ve rounded all values up.  Resource usage based on past reports:
https://github.com/malariagen/vector-ops/blob/master/work/184_pipeline_resource_usage/Vector_Pipeline_Resource_Usage.ipynb
https://docs.google.com/spreadsheets/d/1rpnnCYUEiD8uz-owhBnvUaoc5-91OtQfZfn3C5tG9cg/edit#gid=0
 
 