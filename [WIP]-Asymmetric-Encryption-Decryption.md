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
  - In reality, with the way I have timeouts set, you will likely see timeout issues with files up to ~1 MB in size (depending on your internet connection)

### How Is My Data Encrypted?
Due to [size and efficiency limitations of RSA asymmetric encryption](https://security.stackexchange.com/questions/33434/rsa-maximum-bytes-to-encrypt-comparison-to-aes-in-terms-of-security), the asymmetric encryption functionality uses the well-established principle of hybrid encryption. What this means is a random symmetric encryption key is generated, that symmetric key is used to encrypt the user-supplied data in AES-CBC, then the symmetric key is encrypted using the user-supplied public key.

The Python Cryptography library is used for all encryption procedures.

### How to use
- On a Linux/Mac machine with [OpenSSL](https://www.openssl.org/source/) installed:
- Key Generation (skip if you already have keys)
  - `openssl genrsa -out rawrify-test-private-key 4096` # Create an RSA private key with 4096 bits in the current directory and name it "rawrify-test-private-key"
  - `openssl rsa -in rawrify-test-private-key -pubout -out rawrify-test-public-key` # Generate a public key from the given "rawrify-test-private-key" and name it "rawrify-test-public-key"
- Encryption
  - Send encryption request using two form elements, a PUBLIC key and a body (message to be encrypted) -> `curl -X POST -F "key=@rawrify-test-public-key" -F "body=TEST MESSAGE" https://www.rawrify.com/asymmetric-encrypt`
  - Save this output to a file or variable for later use
- Decryption
  - Send the decryption request, supplying the PRIVATE key within the key field -> `curl -X POST -F "key=@rawrify-test-private-key" -F "body=$CIPHERTEXT" https://www.rawrify.com/asymmetric-decrypt`
    - Please note I have specified a `$CIPHERTEXT` variable above as a placeholder for an encrypted message. 
