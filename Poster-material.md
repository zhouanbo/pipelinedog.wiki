```
1-1: {
  name: bwa_mem
  in: $input_reads
  run: > 
    bwa mem 
    -t $bwa_mem.threads
    -k $bwa_mem.min_seed_length
    -I $bwa_mem.min_std_max_min
    $bwa_mem.reference
    ~reads > output.sam
   ~reads:
    line: -:0
    sep: ' '
  out: output.sam
```