# Difference between Barcode and PDF417 Scanner

### Barcode Scanner
- Use [MLKit](https://github.com/googlesamples/mlkit)
- Can scan barcodes, qrcodes, PDF417
- Can't scan truncated PDF417 [issue](https://github.com/googlesamples/mlkit/issues/175)

### PDF417 Scanner 
- Use [Zxing](https://github.com/journeyapps/zxing-android-embedded)
- Can "only" scan PDF417
- Can scan both regular and truncated PDF417
<img width="524" alt="Screen Shot 2022-11-03 at 11 49 17 AM" src="https://user-images.githubusercontent.com/101313323/199644277-e6f979b5-58bf-4902-9218-36bf8b4698fd.png">


Code Reference :
- PDF417 Mode has separate process which will use Zxing library. See [here](https://github.com/newlogic/smartscanner-core/blob/develop/core-lib/src/main/java/org/idpass/smartscanner/lib/SmartScannerActivity.kt#L275)
- Other scanners will be on the else statement. See [here](https://github.com/newlogic/smartscanner-core/blob/develop/core-lib/src/main/java/org/idpass/smartscanner/lib/SmartScannerActivity.kt#L322)