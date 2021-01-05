## Packages

- `org.idpass.smartscanner.lib.config`
  - [`BarcodeFormat`](#orgidpasssmartscannerlibconfigbarcodeformat)
  - [`BarcodeOptions`](#orgidpasssmartscannerlibconfigbarcodeoptions)
  - [`Config`](#orgidpasssmartscannerlibconfigconfig)
  - [`Fonts`](#orgidpasssmartscannerlibconfigfonts)
  - [`ImageResultType`](#orgidpasssmartscannerlibconfigimageresulttype)
  - [`Modes`](#orgidpasssmartscannerlibconfigmodes)
  - [`MrzFormat`](#orgidpasssmartscannerlibconfigmrzformat)
  - [`ScannerOptions`](#orgidpasssmartscannerlibconfigscanneroptions)
  - [`ScannerSize`](#orgidpasssmartscannerlibconfigscannersize)
  - [`ScannerType`](#orgidpasssmartscannerlibconfigscannertype)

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

| Property         | Type                                              | Description |
| ---------------- | :-----------------------------------------------: | ----------- |
| `Config.default` | [`Config`](#orgidpasssmartscannerlibconfigconfig) |             |

### `org.idpass.smartscanner.lib.config.Fonts`

Enumeration of supported fonts.

- `Fonts.NOTO_SANS_ARABIC`
- `Fonts.ROBOTO`
- `Fonts.SOURCE_SANS_PRO`

### `org.idpass.smartscanner.lib.config.ImageResultType`

Enumeration of supported image result types.

- `ImageResultType.PATH` : The image will be saved in the file system and return the path to the file.
- `ImageResultType.BASE_64` : The image will be encoded in Base64 format and returned.

### `org.idpass.smartscanner.lib.config.Modes`

Enumeration of supported SmartScanner capturing mode.

- `Modes.BARCODE` : Capture barcode and ID PASS Lite cards.
- `Modes.MRZ` : Capture MRZ.

### `org.idpass.smartscanner.lib.config.MrzFormat`

Enumeration of supported MRZ formats.

- `MrzFormat.MRP`
- [`MrzFormat.MRTD_TD1`](https://www.doubango.org/SDKs/mrz/docs/MRZ_parser.html#parsing-td1-format)
- [`MrzFormat.MRTD_TD2`](https://www.doubango.org/SDKs/mrz/docs/MRZ_parser.html#parsing-td2-format)
- [`MrzFormat.MRV_A`](https://www.doubango.org/SDKs/mrz/docs/MRZ_parser.html#parsing-mrva-format)
- [`MrzFormat.MRV_B`](https://www.doubango.org/SDKs/mrz/docs/MRZ_parser.html#parsing-mrvb-format)

### `org.idpass.smartscanner.lib.config.ScannerOptions`

Data class for configuration for the SmartScanner.

**Constructor parameters:**

| Parameter        | Type                                                              | Default     | Description |
| ---------------- | :---------------------------------------------------------------: | :---------: | ----------- |
| `mode`           | [`Modes`](#orgidpasssmartscannerlibconfigmodes)                   | `Modes.MRZ` |             |
| `config`         | [`Config`](#orgidpasssmartscannerlibconfigconfig)                 | `null`      |             |
| `mrzFormat`      | [`MrzFormat`](#orgidpasssmartscannerlibconfigmrzformat)           | `null`      |             |
| `barcodeOptions` | [`BarcodeOptions`](#orgidpasssmartscannerlibconfigbarcodeoptions) | `null`      |             |

**Static properties:**

| Property                              | Type                                                              | Description  |
| ------------------------------------- | :---------------------------------------------------------------: |              |
| `ScannerOptions.defaultForBarcode`    | [`ScannerOptions`](#orgidpasssmartscannerlibconfigscanneroptions) | Default options when scanning for barcode. |
| `ScannerOptions.defaultForMRZ`        | [`ScannerOptions`](#orgidpasssmartscannerlibconfigscanneroptions) | Default options when scanning for MRZ. |
| `ScannerOptions.defaultForIdPassLite` | [`ScannerOptions`](#orgidpasssmartscannerlibconfigscanneroptions) | Default options when scanning ID PASS Lite cards. |

**Static methods:**

- `ScannerOptions.sampleMrz()` : Creates a new `ScannerOptions` for MRZ scanning configured with the provided parameters.
  - **Parameters**:
    - `config` : [`Config`](#orgidpasssmartscannerlibconfigconfig)
    - `mrzFormat` : [`MrzFormat`](#orgidpasssmartscannerlibconfigmrzformat)

- `ScannerOptions.sampleBarcode()` : Creates a new `ScannerOptions` for barcode and ID PASS Lite scanning configured with the provided parameters.
  - **Parameters:**
    - `config` : [`Config`](#orgidpasssmartscannerlibconfigconfig)
    - `barcodeOptions` : [`BarcodeOptions`](#orgidpasssmartscannerlibconfigbarcodeoptions)

### `org.idpass.smartscanner.lib.config.ScannerSize`

Enumeration of supported sizes for the scanner UI.

- `ScannerSize.SMALL`
- `ScannerSize.MEDIUM`
- `ScannerSize.LARGE`
- `ScannerSize.CUSTOM_QR`

### `org.idpass.smartscanner.lib.config.ScannerType`

Enumeration of supported scanner types.

- `ScannerType.BARCODE` : For barcode scanning.
- `ScannerType.IDPASS_LITE` : For ID PASS Lite scanning.
- `ScannerType.MRZ` : For MRZ scanning.

**Static properties:**

| Property                        | Type                                                              | Description  |
| ------------------------------- | :---------------------------------------------------------------: |              |
| `ScannerType.barcodeOptions`    | [`ScannerOptions`](#orgidpasssmartscannerlibconfigscanneroptions) | Default options when scanning for barcode. |
| `ScannerType.idPassLiteOptions` | [`ScannerOptions`](#orgidpasssmartscannerlibconfigscanneroptions) | Default options when scanning ID PASS Lite cards. |
| `ScannerType.mrzOptions`        | [`ScannerOptions`](#orgidpasssmartscannerlibconfigscanneroptions) | Default options when scanning for MRZ. |
