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

### NOT YET RELEASED -- this is slated for the 0.2 release

### How to Use
- On a Linux/Mac machine with [OpenSSL](https://www.openssl.org/source/) installed:
- ``KEY=`openssl rand -base64 32`  # Create a random 32 bit key in Base64 format``
- `curl -X POST -F "key=$KEY" -F "body=TEST" https://www.dev.rawrify.com/encrypt  # Submit a POST request with two form elements-- a key and a body`