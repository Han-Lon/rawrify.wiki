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