## BarcodeResult

The [BarcodeResult](https://github.com/newlogic/smartscanner-core/blob/develop/core-lib/src/main/java/org/idpass/smartscanner/lib/barcode/BarcodeResult.kt) supports Linear or 2D Barcode formats (See supported formats [here](https://github.com/newlogic/smartscanner-core/wiki/API-Reference#orgidpasssmartscannerlibconfigbarcodeformat))

#### Fields
* `corners` (`string`) : 4 corner points of the overall barcode being scanned
* `imagePath` (`string`) : Image path of the barcode successfully captured
* `image` (`string`) : Image in Base64 string of the barcode successfully captured
* `value` (`string`) : Barcode value as it was encoded in the barcode

## IDPassLiteResult

The [IDPassLiteResult](https://github.com/newlogic/smartscanner-core/blob/fff13ad1be9ca3ec2f01fe2636274b6e029e268d/core-lib/src/main/java/org/idpass/smartscanner/lib/idpasslite/IDPassLiteResult.kt) class is a wrapper result representation of ID PASS Lite which are biometrically-binding QR code identity cards. (More info [here](https://github.com/idpass/idpass-lite#id-pass-lite))

#### Fields
* `card` (`Card`) : A representation of an ID PASS Card
* `raw` (`List<Byte>`) : The QR code value as it was encoded as byte list

#### Card 
* `reader` (`IDPassReader`) : The ID Pass reader instance
* `cards` (`IDPassCards`) : The ID Pass cards instance
* `privateCardDetails` (`CardDetails`) : The private card details
* `publicCardDetails` (`CardDetails`) : The public card details
* `isAuthenticated` (`boolean`) : Signifies that card is authenticated
* `cardPublicKey` (`byte[]`) : The card public key as byte array
* `cardAsByte` (`byte[]`) : The card as byte array
* `scale` (`int`) : The scale of number of pixels per module
* `margin` (`int`) : The margin of QR Code

> ##### See more info on [Card](https://github.com/idpass/idpass-lite-java/blob/develop/src/main/java/org/idpass/lite/Card.java) class

## MRZResult

The [MRZResult](https://github.com/newlogic/smartscanner-core/blob/develop/core-lib/src/main/java/org/idpass/smartscanner/lib/mrz/MRZResult.kt) class where MRZ code stands for Machine Readable Zone contains the corresponding result response fields 

#### Fields
* `code` (`string`) : All supported MRZ record types (a.k.a. document codes)
* `code1` (`short`) : 1st character code of MRZ 
* `code2` (`short`) : 2nd character code of MRZ
* `dateOfBirth` (`string`) : Date of birth.
* `documentNumber`(`string`) : Document number, e.g. passport number
* `expirationDate`(`string`) : Expiration date of MRZ
* `format` (`string`) : Detected MRZ format
* `givenNames` (`string`) : The given names in uppercase, separated by spaces
* `issuingCountry` (`string`) : The country code of issuing country
* `mrz` (`string`) : Unparsed complete MRZ string 
* `nationality` (`string`) : The country code of nationality
* `optional` (`string`) : Optional data at the discretion of the issuing State. May contain an extended document number
* `optional2` (`string`) : 2nd Optional data at the discretion of the issuing State
* `sex` (`string`) : Sex or gender
* `surname` (`string`) : The surname in uppercase.
* `validComposite` (`boolean`) : composite check digit of MRZ, usually will check the validity of MRZ string

## NFCResult

The [NFCResult](https://github.com/newlogic/smartscanner-core/blob/fff13ad1be9ca3ec2f01fe2636274b6e029e268d/core-lib/src/main/java/org/idpass/smartscanner/lib/nfc/NFCResult.kt) class where NFC stands for Near Field Communication is most commonly used in tandem with the MRZ Scan, particularly in obtaining data from e.g. modernized passports or documents with integrated NFC chip.

#### Fields
* `custodyInformation` (`string`) : The person's custody information
* `dateOfBirth` (`string`) : Date of birth
* `dateOfIssue` (`string`) : Issuing date of document
* `dateAndTimeOfPersonalization` (`string`) : The date and time of Personalization
* `documentNumber`(`string`) : Document number, e.g. passport number
* `dateOfExpiry`(`string`) : Expiration date
* `endorsementsAndObservations` (`string`) : The document's endorsements and observations
* `format` (`string`) : Detected MRZ format
* `givenNames` (`string`) : The given names in uppercase, separated by spaces
* `image` (`string`) : Image from NFC document
* `issuingAuthority` (`string`) : The issuing authority
* `issuingState` (`string`) : The code of issuing country
* `mrzImage` (`string`) : Image of the MRZ
* `mrzOptional` (`string`) : The MRZ Optional data at the discretion of the issuing State. May contain an extended document number
* `mrzOptional2` (`string`) : The MRZ 2nd Optional data at the discretion of the issuing State
* `nameOfHolder` (`string`) : The complete Name of Holder containing surname and given names 
* `nationality` (`string`) : The country code of nationality
* `otherNames` (`string`) : The other names from the person details
* `personalizationSystemSerialNumber` (`string`) : The personalization system serial number
* `profession` (`string`) : The person's profession
* `sex` (`string`) : Sex or gender
* `taxOrExitRequirements` (`string`) : The tax or exit requirements
* `telephone` (`string`) : The telephone contact information
* `title` (`string`) : The person's title
* `surname` (`string`) : The surname in uppercase
