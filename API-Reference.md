## Packages

- `org.idpass.smartscanner.lib.config`
  - [`BarcodeFormat`](#orgidpasssmartscannerlibconfigbarcodeformat)
  - [`BarcodeOptions`](#orgidpasssmartscannerlibconfigbarcodeoptions)
  - [`Config`](#orgidpasssmartscannerlibconfigconfig)
  - [`Fonts`](#orgidpasssmartscannerlibconfigfonts)
  - [`ImageResultType`](#orgidpasssmartscannerlibconfigimageresulttype)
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
- `BarcodeFormat.default` : Default barcode formats, includes all the values above except `BarcodeFormat.ALL`.

### `org.idpass.smartscanner.lib.config.BarcodeOptions`

Data class to hold configuration for barcode scanning.

**Constructor parameters:**

| Parameter            | Type           | Default | Description |
| -------------------- | :------------: | :-----: | ----------- |
| `barcodeFormats`     | `List<String>` | `null`  | Values are valid [`BarcodeFormat`](#orgidpasssmartscannerlibconfigbarcodeformat) strings. |
| `barcodeScannerSize` | `String`       | `null`  | Value is a valid [`ScannerSize`](#orgidpasssmartscannerlibconfigscannersize) string. |
| `idPassLiteSupport`  | `Boolean`      | `null`  |             |

**Static properties:**

| Property                           | Type             | Description |
| ---------------------------------- | :--------------: | ----------- |
| `BarcodeOptions.default`           | `BarcodeOptions` | Default barcode options. |
| `BarcodeOptoins.defaultIdPassLite` | `BarcodeOptions` | Default barcode options for ID PASS Lite scanning. |

### `org.idpass.smartscanner.lib.config.Config`

Data class to hold configuration for the SmartScanner user interface.

**Constructor parameters:**

| Parameter         | Type      | Default | Description |
| ----------------- | :-------: | :-----: | ----------- |
| `background`      | `String`  | `null`  |             |
| `font`            | `String`  | `null`  |             |
| `imageResultType` | `String`  | `null`  |             |
| `label`           | `String`  | `null`  |             |
| `isManualCapture` | `Boolean` | `null`  |             |
| `branding`        | `Boolean` | `null`  |             |

**Static properties:**

| Property         | Type     | Description |
| ---------------- | :------: | ----------- |
| `Config.default` | `Config` |             |

### `org.idpass.smartscanner.lib.config.Fonts`

Enumeration of supported fonts.

- `Fonts.NOTO_SANS_ARABIC`
- `Fonts.ROBOTO`
- `Fonts.SOURCE_SANS_PRO`

### `org.idpass.smartscanner.lib.config.ImageResultType`

Enumeration of supported image result types.

- `ImageResultType.PATH` : The image will be saved in the file system and return the path to the file.
- `ImageResultType.BASE_64` : The image will be encoded in Base64 format and returned.
