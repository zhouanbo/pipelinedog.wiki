```
$bwa.step: {
  name: bwa_mem
  in: $input_reads

  run: >-
    bwa mem 
    -t $bwa.threads
    -k $bwa.min_seed_length
    -I $bwa.min_std_max_min
    $bwa.reference
    ~reads > output.sam

   ~reads:
    line: -:0
    sep: ' '
  
  out: output.sam
```