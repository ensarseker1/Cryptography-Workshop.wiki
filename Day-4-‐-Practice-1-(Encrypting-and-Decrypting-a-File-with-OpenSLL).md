### Encrypt a File

`openssl enc -aes-256-cbc -salt -in plaintext.txt -out encrypted.txt -pass pass:yourpassword`

* `enc`: Command used for file encryption.
* `-aes-256-cbc`: Specifies the encryption algorithm (AES-256 in CBC mode).
* `-salt`: Adds a salt to the encryption process to make it more secure.
* `-in plaintext.txt`: The input file to encrypt.
* `-out encrypted.txt`: The output file to save the encrypted data.
* `-pass pass:yourpassword`: Specifies the encryption password directly.

> What Happens: The file `plaintext.txt` will be encrypted using AES-256 and saved as `encrypted.txt`.

### Decrypt the File

`openssl enc -d -aes-256-cbc -in encrypted.txt -out decrypted.txt -pass pass:yourpassword`

* `-d`: Indicates that we want to decrypt the file.
* The rest of the parameters are the same as used in the encryption step.

> What Happens: The file `encrypted.txt` will be decrypted using the provided password and saved as `decrypted.txt`.