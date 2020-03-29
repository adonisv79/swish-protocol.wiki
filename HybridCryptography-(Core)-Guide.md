# Interfaces
* AESKeySet - An object containing necessary values used for AES cryptography
  * key (Buffer) - the 16 byte AES encryption key
  * iv (Buffer) - the 16 byte AES initialization vector
* SwishHeaders - defines the structure of the Swish headers that is passed between client browser and the server
  * swish_action (string) - defines the action being rendered
  * swish_iv (string) - the initialization vector to be used for the AES encryption
  * swish_key (string) - the AES key
  * swish_next (string) - 
  * swish_sess_id (string) - the session identifier used by a server implementing swish to identify user session

* SwishBody - defines the structure of a swish body message
  * enc_body (string or undefined) - this is the encrypted payload content in base64 format
  * is_json (boolean) - indicates if the payload is originally a JSON object

# Functions
## createAESEncryptionKey
Creates an randomized AESKeySet 

## aesEncrypt
Applies AES Encryption using an AES key and iv and returns the encrypted data (in base64 string form)

### Parameters

* data (crypto.BinaryLike) - The data to encrypt
* aes (AESKeySet ) - The AES Key Set which contains the key and initialization vector values

## aesDecrypt
Applies AES Decryption to the base64+AES encrypted data using an AES key and iv and returns the decrypted data in its string or JSON object form)

### Parameters
* encData (string) - The encrypted data to unpack
* isJson (boolean) - Indicates if it was originally a JSON object
* aes (AESKeySet ) - The AES Key Set which contains the key and initialization vector values

