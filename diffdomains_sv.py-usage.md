# README
diffdomains_sv.py is the diffdomain adjusted for svs

### Usage
- `python diffdomains_sv.py dvsd one <chrn> <start> <end> <hic0> <hic1> [options] `

- `python difdddomains_sv.py dvsd multiple <hic0> <hic1> <tadlist_of_hic0.bed> [options]`

### options:
-   --ofile filepath for output file  [default: stdout]
-    --oprefix prefix for output files
-    --oprefixFig prefix for output figures
-    --sep deliminator for hicfile  [default: \t]
-    --hicnorm hic matrix normalization method  [default: KR]
-    --chrn chromosome number  [default: ALL]
-    --reso resolution for hicfile  [default: 100000]
-    --ncore number of parallel process  [default: 10]
-    --min_nbin effective number of bin  [default: 10]
-    --f parameters for filtering the null values of the matrix[0~1)  [default: 0.5]
-    --filter As long as the pvalue of TADs is less than 0.05 after adjustment if argument is true  [default: false]
-    --svsfile is the choice to judge whether you have a file of sv,only two choice "svsfile" and "nosvsfile" [default: nosvsfile]
-    --fsvs is the bed file which has four columns as :chromosome,breakpoint1,breakpoint2,type [default: None] 



