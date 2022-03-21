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

## Steganographic Embedding and Retrieval with Rawrify

### Notes
- Maximum payload size of ~10 MB (this is an AWS API Gateway hard limitation)
  - In reality, with the way I have timeouts set, you will likely see timeout issues with files up to ~1 MB in size (depending on your internet connection)
- Don't try to embed binary files/data directly into the image-- use base64 encoding first and then embed the base64 text (whether you implement it yourself or use Rawrify's own /base64 encoding route)

### What is Steganography?
Broadly speaking, Steganography is simply hiding a secret within something that is not secret. You could hide IP addresses inside image files, entire scripts or applications within audio files, and so on. To an outside observer, the embedded file appears totally normal. Within Rawrify, I've used the stegano Python library to implement image-based Steganography.

[Portswigger has a great writeup on Steganography](https://portswigger.net/daily-swig/what-is-steganography-a-complete-guide-to-the-ancient-art-of-concealing-messages)

Steganography by itself is NOT encryption-- the data within can still be retrieved by someone who knows it's there. Steganography can be combined with encryption (encrypt plaintext data -> package encrypted data into image using steganography) for added security.

### How To Use
- Embedding
  - Supply three form elements in a POST request-- an "image" pointing to the image file to embed into, a "body" with the data to embed, and a "format" to specify the image file format (not needed if using jpg format) -> `curl -X POST -F "image=@original_image.png" -F "body=Test message" -F "format=png" https://www.rawrify.com/steg-embed > embedded_image.png`
- Retrieving
  - Supply only one form element in a POST request-- the "image" pointing to the image file that has data embedded into it -> `curl -X POST -F "image=@embedded_image.png" https://www.rawrify.com/steg-retrieve`