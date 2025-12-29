BinForge includes two CLI tools, `blobgen` and `ESP32-BinForge-CLI`

`blobgen`  
This tool is used to create blobs of specific sizes.

Usage: 
```
blobgen <num_bytes> <output.h>
```

`ESP32-BinForge-CLI`  
This tool has 3 possible functions depending on the arguments.
  
Usage:  
```
ESP32-BinForge-CLI <input.bin>                          # Analyze .bin file  
ESP32-BinForge-CLI <input.bin> <output.bin>             # regenerate CRC only  
ESP32-BinForge-CLI <input.bin> <data.bin> <output.bin>  # merge data and regenerate  
```