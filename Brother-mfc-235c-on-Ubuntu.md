1. Follow https://www.youtube.com/watch?v=gglsQDRWkHU
 - Model name: `mfc235c`
2. Install `Scanner driver 64bit` from [here](https://www.brother.de/support/mfc-235c/downloads)
3. Check https://stackoverflow.com/questions/52998331/imagemagick-security-policy-pdf-blocking-conversion
4. Run: `scanimage -p --format=tiff | convert tiff:- scan.pdf`

