## Packages

- `org.idpass.smartscanner.lib.config`
  - [`BarcodeFormat`][BarcodeFormat]
  - [`BarcodeOptions`][BarcodeOptions]
  - [`Config`][Config]
  - [`Fonts`][Fonts]
  - [`ImageResultType`][ImageResultType]
  - [`MrzFormat`][MrzFormat]
  - [`ScannerOptions`][ScannerOptions]
  - [`ScannerSize`][ScannerSize]
  - [`OCROptions`][OCROptions]

- `org.idpass.smartscanner.lib.extensions`
  - [`Context`][Context]
  - [`Image`][Image]
  - [`Network`][Network]
  - [`Number`][Number]
  - [`String`][String]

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
| `barcodeFormats`     | `List<String>` | `null`  | Values are valid [`BarcodeFormat`][BarcodeFormat] strings. |
| `barcodeScannerSize` | `String`       | `null`  | Value is a valid [`ScannerSize`][ScannerSize] string. |
| `idPassLiteSupport`  | `Boolean`      | `null`  |             |

**Static properties:**

| Property                           | Type                               | Description |
| ---------------------------------- | :--------------------------------: | ----------- |
| `BarcodeOptions.default`           | [`BarcodeOptions`][BarcodeOptions] | Default barcode options. |
| `BarcodeOptoins.defaultIdPassLite` | [`BarcodeOptions`][BarcodeOptions] | Default barcode options for ID PASS Lite scanning. |

### `org.idpass.smartscanner.lib.config.OCROptions`

Data class to hold configuration for the SmartScanner user interface.

**Constructor parameters:**

| Parameter         | Type                                  | Default | Description |
| ----------------- | :-----------------------------------: | :-----: | ----------- |
| `regex`           | `String`                              | `null`  |  returns text if it matches regex.|
| `type`            | `String`                              | `null`  |             |
| `analyzeStart`    | [`ImageResultType`][ImageResultType]  | `null`  |  Delays analyzing the image to give time for user to focus.|

**Static properties:**

| Property                           | Type                               | Description |
| ---------------------------------- | :--------------------------------: | ----------- |
| `OCROptions.default`               | [`OCROptions `][OCROptions]        | Default OCR options. |


### `org.idpass.smartscanner.lib.config.Config`

Data class to hold configuration for the SmartScanner user interface.

**Constructor parameters:**

| Parameter         | Type                                  | Default | Description |
| ----------------- | :-----------------------------------: | :-----: | ----------- |
| `background`      | `String`                              | `null`  |             |
| `font`            | `String`                              | `null`  |             |
| `imageResultType` | [`ImageResultType`][ImageResultType]  | `null`  |             |
| `label`           | `String`                              | `null`  |             |
| `isManualCapture` | `Boolean`                             | `null`  |             |
| `branding`        | `Boolean`                             | `null`  |             |
| `showGuide`       | `Boolean`                             | `null`  | Show MRZ target guide. |
| `showOcrGuide`    | `Boolean`                             | `null`  | Show OCR target guide. |
| `xGuide`          | `Number`                              | `null`  | Sets MRZ and OCR target guide's offset horizontally. Takes values 0.0-1.0.|
| `yGuide`          | `Number `                             | `null`  | Sets MRZ and OCR target guide's offset vertically. Takes values 0.0-1.0.|
| `widthGuide`      | `Number `                             | `null`  | Sets the width of target guide for MRZ and OCR.|
| `heightGuide`     | `Number `                             | `null`  | Sets the height of target guide for MRZ and OCR.|

**Static properties:**

| Property         | Type               | Description |
| ---------------- | :----------------: | ----------- |
| `Config.default` | [`Config`][Config] |             |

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

- `Modes.BARCODE` : Capture barcodes.
- `Modes.IDPASS_LITE` : Capture ID PASS Lite cards.
- `Modes.PDF_417` : Capture PDF417.
- `Modes.MRZ` : Capture MRZ.
- `Modes.OCR` : Capture OCR.
- `Modes.NFC_SCAN` : Capture NFC.
- `Modes.QRCODE` : Capture QRCode.

Enumeration of supported MRZ formats.

- [`MrzFormat.MRP`](https://www.doubango.org/SDKs/mrz/docs/MRZ_parser.html#parsing-td3-format)
- [`MrzFormat.MRTD_TD1`](https://www.doubango.org/SDKs/mrz/docs/MRZ_parser.html#parsing-td1-format)
- [`MrzFormat.MRTD_TD2`](https://www.doubango.org/SDKs/mrz/docs/MRZ_parser.html#parsing-td2-format)
- [`MrzFormat.MRV_A`](https://www.doubango.org/SDKs/mrz/docs/MRZ_parser.html#parsing-mrva-format)
- [`MrzFormat.MRV_B`](https://www.doubango.org/SDKs/mrz/docs/MRZ_parser.html#parsing-mrvb-format)

### `org.idpass.smartscanner.lib.config.ScannerOptions`

Data class for configuration for the SmartScanner.

**Constructor parameters:**

| Parameter        | Type                               | Default     | Description |
| ---------------- | :--------------------------------: | :---------: | ----------- |
| `mode`           | [`Modes`][Modes]                   | `Modes.MRZ` |             |
| `config`         | [`Config`][Config]                 | `null`      |             |
| `mrzFormat`      | [`MrzFormat`][MrzFormat]           | `null`      |             |
| `barcodeOptions` | [`BarcodeOptions`][BarcodeOptions] | `null`      |             |

**Static properties:**

| Property                              | Type                               | Description |
| ------------------------------------- | :--------------------------------: | ----------- |
| `ScannerOptions.defaultForBarcode`    | [`ScannerOptions`][ScannerOptions] | Default options when scanning for barcode. |
| `ScannerOptions.defaultForMRZ`        | [`ScannerOptions`][ScannerOptions] | Default options when scanning for MRZ. |
| `ScannerOptions.defaultForIdPassLite` | [`ScannerOptions`][ScannerOptions] | Default options when scanning ID PASS Lite cards. |

**Static methods:**

- `ScannerOptions.sampleMrz()` : Creates a new [`ScannerOptions`][ScannerOptions] for MRZ scanning configured with the provided parameters.
  - **Parameters**:
    - `config` : [`Config`][Config]
    - `mrzFormat` : [`MrzFormat`][MrzFormat]
  - **Returns:** [`ScannerOptions`][ScannerOptions]

- `ScannerOptions.sampleBarcode()` : Creates a new [`ScannerOptions`][ScannerOptions] for barcode and ID PASS Lite scanning configured with the provided parameters.
  - **Parameters:**
    - `config` : [`Config`][Config]
    - `barcodeOptions` : [`BarcodeOptions`][BarcodeOptions]
  - **Returns:** [`ScannerOptions`][ScannerOptions]

### `org.idpass.smartscanner.lib.config.ScannerSize`

Enumeration of supported sizes for the scanner UI.

- `ScannerSize.SMALL`
- `ScannerSize.MEDIUM`
- `ScannerSize.LARGE`
- `ScannerSize.CUSTOM_QR`

### `org.idpass.smartscanner.lib.extensions.Context`

Extends the [`Context`][android:Context] class with additional methods.

#### Context extension methods

- `hideKeyboard()` : Hides the virtual keyboard for the given [`View`][android:View].
  - **Parameters:**
    - `view` : [`View`][android:View]
  - **Returns:** `void`

### `org.idpass.smartscanner.lib.extensions.Image`

Extends the [`Bitmap`][android:Bitmap], [`Image`][android:Image], and `String` classes with additional methods.

#### Bitmap extension methods

- `cacheImageToLocal()` : Caches a [`Bitmap`][android:Bitmap] into the file system, with rotation and quality modifications.
  - **Parameters:**
    - `localPath` : `String`. The path where the image will be written to.
    - `rotation` : `Int`, default: `0`. How much to rotate, in degrees. Accepts values from `0` to `360`.
    - `quality` : `Int`, default: `100`. Accepts values from `0` to `100`.
  - **Return:** `void`

- `resizeBitmap()` : Resizes a [`Bitmap`][android:Bitmap] into the provided dimensions.
  - **Parameters:**
    - `newWidth` : `Int`
    - `newHeight` : `Int`
  - **Return:** : [`Bitmap`][android:Bitmap]

- `encodeBase64()` : Encodes a [`Bitmap`][android:Bitmap] into Base64.
  - **Parameters:**
    - `rotation` : `Int`, default: `0`. How much to rotate, in degrees. Accepts values from `0` to `360`.
  - **Return:** `String`, the Base64 representation of the image.

- `rotate()` : Rotates a [`Bitmap`][android:Bitmap].
  - **Parameters:**
    - `rotation`: `Int`, default: `0`. How much to rotate, in degrees. Accepts values from `0` to `360`.
  - **Return:**: [`Bitmap`][android:Bitmap]

#### Image extension methods

- `toBitmap()` : Converts an [`Image`][android:Image] object into a [`Bitmap`][android:Bitmap] object.
  - **Parameters:**
    - `rotation`: `Int`, default: `0`. How much to rotate, in degrees. Accepts values from `0` to `360`.
  - **Return:** [`Bitmap`][android:Bitmap]

#### String extension methods

- `decodeBase64()` : Decodes a [`Bitmap`][android:Bitmap] from a Base64 `String`.
  - **Parameters:** None
  - **Return:** [`Bitmap`][android:Bitmap], the decoded image.

- `toBitmap()` : Reads the file in file system path represented by the `String` as a [`Bitmap`][android:Bitmap].
  - **Parameters:** None
  - **Return:** [`Bitmap`][android:Bitmap], the read image.

### `org.idpass.smartscanner.lib.extensions.Network`

Extends the [`Context`][android:Context] class with additional methods related to network connectivity.

#### Context extension methods

- `getConnectionType()` : Returns the current connection type.
  - **Parameters:** None
  - **Return:** `Int`
    - `0`: No connection
    - `1`: Cellular / mobile data
    - `2`: Wifi
    - `3`: VPN

### `org.idpass.smartscanner.lib.extensions.Number`

Extends the `Int` and `Double` classes with additional methods.

### Int extension methods

- `Int.noValue()` : Static method that returns `0`.

### Double extension methods

- `Double.noValue()` : Static method that returns `0.0`.

### `org.idpass.smartscanner.lib.extensions.String`

Extends the `String` class with additional methods.

### String extension methods

- `String.empty()`: Static method that returns an empty string `""`.
- `String.space()`: Static method that returns a space `" "`.
- `String.formatToSimpleDate()` : Static method that formats a given date.
  - **Parameters:**
    - `date` : [`Date`][android:Date]
  - **Return:** `String` representation of the date in `yyyyMMddHHmmss` format.

<!-- Links -->
[BarcodeFormat]: #orgidpasssmartscannerlibconfigbarcodeformat
[BarcodeOptions]: #orgidpasssmartscannerlibconfigbarcodeoptions
[Config]: #orgidpasssmartscannerlibconfigconfig
[Fonts]: #orgidpasssmartscannerlibconfigfonts
[ImageResultType]: #orgidpasssmartscannerlibconfigimageresulttype
[Modes]: #orgidpasssmartscannerlibconfigmodes
[MrzFormat]: #orgidpasssmartscannerlibconfigmrzformat
[ScannerOptions]: #orgidpasssmartscannerlibconfigscanneroptions
[ScannerSize]: #orgidpasssmartscannerlibconfigscannersize
[OCROPtions]: #orgidpasssmartscannerlibconfigocroptions

[Context]: #orgidpasssmartscannerlibextensionscontext
[Image]: #orgidpasssmartscannerlibextensionsimage
[Network]: #orgidpasssmartscannerlibextensionsnetwork
[Number]: #orgidpasssmartscannerlibextensionsnumber
[String]: #orgidpasssmartscannerlibextensionsstring

[android:Context]: https://developer.android.com/reference/android/content/Context
[android:View]: https://developer.android.com/reference/android/view/View
[android:Bitmap]: https://developer.android.com/reference/android/view/View
[android:Image]: https://developer.android.com/reference/android/media/Image
[android:Date]: https://developer.android.com/reference/java/util/Date
