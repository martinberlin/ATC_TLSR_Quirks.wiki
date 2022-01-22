Adding compression in the client and decompression in the ESL Firmware sounds like an interesting option. 
It should send a differentiated command, so we don't break any backward compatibility with our Quirk

```
Size of the bitmap: 4062 Jan 21 09:55 122x250.bmp
After compression : 2303 Jan 21 09:56 122x250.z
```

miniz compression test from a 122x250 bitmap image (About 45% size reduction)

### Analysis of how are the image commands sent

In the current Web image upload this is done like this:

```javascript
	function sendIMGpart(){
		if(imgArray.length > 0){
			let currentpart = "03"+ imgArray.substring(0, 38);
			imgArray = imgArray.substring(38);

			console.log('Curr Part: '+ currentpart);
			sendCommand(hexToBytes(currentpart)).then(() => {			
			sendIMGpart();
			})
		} else {	
			console.log('Last Part: '+ imgArray);
                        sendCommand(hexToBytes("01")).then(() => {
                        console.log('Update was send');
			})
		}
		}
```

It's sending a 0x03 command followed by 38 full bytes of the image array. 
When it arrives to the end is sending a 0x01 that is the "Push buffer to display" command.

### LZF deflate (success)

LZF compression is working both on the small ESL tag and also in the CALE.es backend:
[Twitter thread](https://twitter.com/martinfasani/status/1484963069830873094)

### Failed tries

https://github.com/martinberlin/ATC_TLSR_Quirks/tree/failed/miniz Miniz was a failed implementation probably embedded in too much German white wine.
A better approach is to use a compression method that does not use memory allocation.