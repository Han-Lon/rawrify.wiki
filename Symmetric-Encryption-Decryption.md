          ___           ___           ___           ___                       ___
         /\  \         /\  \         /\  \         /\  \                     /\__\
        /::\  \       /::\  \       _\:\  \       /::\  \       ___         /:/ _/_         ___
       /:/\:\__\     /:/\:\  \     /\ \:\  \     /:/\:\__\     /\__\       /:/ /\__\       /|  |
      /:/ /:/  /    /:/ /::\  \   _\:\ \:\  \   /:/ /:/  /    /:/__/      /:/ /:/  /      |:|  |
     /:/_/:/__/___ /:/_/:/\:\__\ /\ \:\ \:\__\ /:/_/:/__/___ /::\  \     /:/_/:/  /       |:|  |
     \:\/:::::/  / \:\/:/  \/__/ \:\ \:\/:/  / \:\/:::::/  / \/\:\  \__  \:\/:/  /      __|:|__|
      \::/~~/~~~~   \::/__/       \:\ \::/  /   \::/~~/~~~~   ~~\:\/\__\  \::/__/      /::::\  \
       \:\~~\        \:\  \        \:\/:/  /     \:\~~\          \::/  /   \:\  \      ~~~~\:\  \
        \:\__\        \:\__\        \::/  /       \:\__\         /:/  /     \:\__\          \:\__\
         \/__/         \/__/         \/__/         \/__/         \/__/       \/__/           \/__/


## Encryption and Decryption with Rawrify

### Notes
- Maximum payload size of ~10 MB (this is an AWS API Gateway hard limitation)
- Binary files (e.g. .jpg, .png) are a little wonky at the moment. I'm working on a hotfix for them, check the Issues section of the project

### How Is My Data Encrypted?
- Behind the scenes, Rawrify uses the Python Cryptography library, specifically its Fernet submodule. Fernet is essentially [AES-128 encryption in CBC mode](https://github.com/fernet/spec/blob/master/Spec.md). People much smarter than I [have great debates](https://crypto.stackexchange.com/a/77002) on AES-128 vs AES-256 [and how strong AES-128 still is.](https://crypto.stackexchange.com/a/76746) 

Don't encrypt nuclear launch codes with this, or I'll be very mad 😡

### How to Use
- On a Linux/Mac machine with [OpenSSL](https://www.openssl.org/source/) installed:
- Encryption
  - Create a random 32 bit key -> `KEY=$(openssl rand -base64 32)`
  - Send encryption request using two form elements, a key and a body -> `curl -X POST -F "key=$KEY" -F "body=TEST MESSAGE" https://www.rawrify.com/encrypt`
  - Save this output to a file or variable for later use
- Decryption
  - Do not generate a new key! You must provide the original key that was used to encrypt the message. Otherwise, decryption will fail.
  - Send the decryption request, supplying the previously generated key -> `curl -X POST -F "key=$KEY" -F "body=$CIPHERTEXT" https://www.rawrify.com/decrypt`
    - Please note I have specified a `$CIPHERTEXT` variable above as a placeholder for an encrypted message. 