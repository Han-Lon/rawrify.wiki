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


## Asymmetric Encryption/Decryption with Rawrify

### Notes
- Maximum payload size of ~10 MB (this is an AWS API Gateway hard limitation)

### How Is My Data Encrypted?
Like the symmetric encryption functions, the asymmetric encryption/decryption functionality uses the Python Cryptography library. 


### How to use
- On a Linux/Mac machine with [OpenSSL](https://www.openssl.org/source/) installed:
- Key Generation (skip if you already have keys)
  - `openssl genrsa -out rawrify-test-private-key 4096` # Create an RSA private key with 4096 bits in the current directory and name it "rawrify-test-private-key"
  - `openssl rsa -in rawrify-test-private-key -pubout -out rawrify-test-public-key` # Generate a public key from the given "rawrify-test-private-key" and name it "rawrify-test-public-key"
- Encryption
  - Send encryption request using two form elements, a PUBLIC key and a body (message to be encrypted) -> `curl -X POST -F "key=@rawrify-test-public-key" -F "body=TEST MESSAGE" https://www.rawrify.com/asymmetric-encrypt`
  - Save this output to a file or variable for later use
- Decryption
  - Send the decryption request, supplying the PRIVATE key within the key field -> `curl -X POST -F "key=@rawrify-test-private-key" -F "body=$CIPHERTEXT" https://www.rawrify.com/decrypt`
    - Please note I have specified a `$CIPHERTEXT` variable above as a placeholder for an encrypted message. 
