## Packages

- `org.idpass.smartscanner.lib.config`
  - [`BarcodeFormat`](#orgidpasssmartscannerlibconfigbarcodeformat)
  - `BarcodeOptions`
  - `Config`
  - `Fonts`
  - `ImageResultType`
  - `Modes`
  - `MrzFormat`
  - `ScannerOptions`
  - `ScannerSize`
  - `ScannerType`

- `org.idpass.smartscanner.lib.extensions`
  - `Context`
  - `Image`
  - `Network`
  - `Number`
  - `String`

- `org.idpass.smartscanner.lib.platform`
  - `AnalyzerType`
  - `BarcodeResult`
  - `MRZCleaner`
  - `MRZResult`
  - `SmartScannerAnalyzer`

- `org.idpass.smartscanner.lib.utils`
  - `CameraUtils`
  - `DateUtils`
  - `FileUtils`

## Exceptions

- `org.idpass.smartscanner.lib.exceptions`
  - `SmartScannerException`

-----

### `org.idpass.smartscanner.lib.config.BarcodeFormat`

Enumeration of supported barcode formats, from [com.google.mlkit.vision.barcode](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/package-summary).

- [`BarcodeFormat.ALL`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_all_formats)
- [`BarcodeFormat.AZTEC`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_aztec)
- [`BarcodeFormat.CODABAR`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_codabar)
- [`BarcodeFormat.CODE_39`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_code_39)
- [`BarcodeFormat.CODE_93`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_code_93)
- [`BarcodeFormat.CODE_128`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_code_128)
- [`BarcodeFormat.DATA_MATRIX`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_data_matrix)
- [`BarcodeFormat.EAN_8`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_ean_8)
- [`BarcodeFormat.EAN_13`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_ean_13)
- [`BarcodeFormat.ITF`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_itf)
- [`BarcodeFormat.PDF_417`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_pdf417)
- [`BarcodeFormat.QR_CODE`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_qr_code)
- [`BarcodeFormat.UPC_A`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_upc_a)
- [`BarcodeFormat.UPC_E`](https://developers.google.com/android/reference/com/google/mlkit/vision/barcode/Barcode#public-static-final-int-format_upc_e)
