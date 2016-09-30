##Example 1: Create three files.

- Modify "Default List":
```
f1.txt
f2.txt
f3.txt
```

- Modify "Default Step":
```yaml
1-1:
  name: Create files
  in: $Default_List
  run: touch ~files
  ~files: {}
```

- Click "Export Pipeline" to save the pipeline command to your local machine. You get:
```bash
#!/bin/bash

# Step ID: 1-1
# Step Name: Create files
# Command: 
touch f1.txt
touch f2.txt
touch f3.txt
```

- Run `bash pipeline.sh` to execute the pipeline.

##Example 2: Create three files with content, rename them, and merge them into one file.

- Remove Default List

- Create List "file names":
```
f1.txt
f2.txt
f3.txt
```

- Create List "file contents":
```
content1
content2
content3
```

- Create Step 1:
```yaml
1-1:
  name: Create files
  in: 
    - $file_names
    - $file_contents
  run: echo '~content' > ~files
  ~content:
    file: 2
  ~files:
    file: 1
  out: ~files
```

- Create Step 2:
```yaml
2-1:
  name: Change names
  in: $1-1.out
  run: mv ~oldFiles ~newFiles
  ~oldFiles: {}
  ~newFiles: 
    mods: $FILENAME_NOEXT_new.txt
  out: ~newFiles
```

- Create Step 3:
```yaml
3-1:
  name: Combine files
  in: $2-1.out
  run: cat ~allFiles > combinedFile.txt
  ~allFiles:
    line: -:0
```

- Click "Export Pipeline" to save the pipeline command to your local machine.

- Run `bash pipeline.sh` to execute the pipeline.

##Example 3: Adjust Example 1 to follow the best practice.

- Go to "Global Variables" and modify the content:
```yaml
create:
  step: 1-1
  in: 
    - $file_names
    - $file_contents
  command: echo
  
change:
  step: 2-1
  in: $1-1.out
  command: mv
  
combine:
  step: 3-1
  in: $2-1.out
  command: cat
```

- Modify each step to reflect the changed variables:

*Step 1*
```yaml
$create.step:
  name: Create files
  in: $create.in
  run: $create.command '~content' > ~files
  ~content:
    file: 2
  ~files:
    file: 1
  out: ~files
```
*Step 2*
```yaml
$change.step:
  name: Change names
  in: $change.in
  run: $change.command ~oldFiles ~newFiles
  ~oldFiles: {}
  ~newFiles: 
    mods: $FILENAME_NOEXT_new.txt
  out: ~newFiles
```
*Step 3*
```yaml
$combine.step:
  name: Combine files
  in: $combine.in
  run: $combine.command ~allFiles > combinedFile.txt
  ~allFiles:
    line: -:0
```

- You should get the exact same command as in Example 1 when exporting the pipeline.

##Example 4: Flow control: paralleled unzipping and gunzipping files with data integrity check.

- Create List "zipped files":
```
zipfile1.txt.zip
zipfile2.txt.zip
zipfile3.txt.zip
```

- Create List "gzipped files":
```
gzfile1.txt.gz
gzfile2.txt.gz
gzfile3.txt.gz
```

*Step 1*
```yaml
1-1:
  name: unzip
  in: $zipped_files
  run: unzip ~input
  ~input: {}
  ~output:
    mods: $FILENAME_NOEXT
  out: ~output
```

*Step 2*
```yaml
1-2:
  name: gunzip
  in: $gzipped_files
  run: gunzip ~input
  ~input: {}
  ~output:
    mods: $FILENAME_NOEXT
  out: ~output
```

*Step 3*
```yaml
2-1:
  name: unzip
  in: 
    - $1-1.out
    - $1-2.out
  run: md5sum ~input
  ~input:
    line: -:0
```