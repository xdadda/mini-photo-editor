# mini-img-editor

Online webgl2 photo editor  
(https://mini2-photo-editor.netlify.app)  


![Screenshot](screenshot.jpg)  

100% privacy! images are edited locally in the browser, no uploads to backend server.

Current features: 
* Crop
* Perspective correction
* Image resize
* Lights and colors adjustments
* Vignette
* Clarity/ sharpening
* Noise reduction
* Color curves
* Insta-like filters
* Image blender
* Bokeh/lens and gaussian blur
* Heal brush (telea inpaint algorithm)
* Split view before-after
* Color histogram
* Exif/Tiff/GPS info
* Display-P3 color space
* sRGB correct workflow (linear sRGB)
  
  
Notes: 
* file formats support depends on the browser/ platform being used (eg HEIC open natively in MacOS Safari, JPEG-XL and AVIF in Safari and Chrome, ...)
* 16-bit images can be opened but shaders and download is currently limited to 8-bit due to webgl limitations

Please leave feature requests in the issues section (ideally showing a real life example) and I'll see what I can do.  
 
 
Powered by [mini-js](https://github.com/xdadda/minijs), [mini-gl](https://github.com/xdadda/mini-gl) and [mini-exif](https://github.com/xdadda/mini-exif)

## Optional host generator

A local host can define `window.generateRaster` before the editor starts. The loading screen then offers **Generate image** and discloses that generation may use a paid online service. No image or other arguments are sent to the host. Return a promise for a PNG, JPEG or WebP Blob, resolve to null to cancel, or reject on failure. Keep prompts, credentials and payment confirmation in the host.

To test without a service, put this script before the app scripts in index.html. Click Generate image and check that a 320 × 180 blue image opens. Remove the script to restore the usual loading screen.

```html
<script>
window.generateRaster = () => new Promise(resolve => {
  const canvas = document.createElement('canvas')
  canvas.width = 320
  canvas.height = 180
  const ctx = canvas.getContext('2d')
  ctx.fillStyle = 'blue'
  ctx.fillRect(0, 0, canvas.width, canvas.height)
  canvas.toBlob(resolve)
})
</script>
```
