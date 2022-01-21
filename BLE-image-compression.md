Adding compression in the client and decompression in the ESL Firmware sounds like an interesting option. 
It should send a differentiated command, so we don't break any backward compatibility with our Quirk

```
Size of the bitmap: 4062 Jan 21 09:55 122x250.bmp
After compression : 2303 Jan 21 09:56 122x250.z
```

miniz compression test from a 122x250 bitmap image (About 45% size reduction)