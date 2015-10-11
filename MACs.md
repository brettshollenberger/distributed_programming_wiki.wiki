Message-Authentication Codes (MACs) authenticate data between two entities using a shared symmetric key. Messages encrypted with symmetric keys (as opposed to asymmetric keys) use the same key for encryption and decryption. Since the encryption/decryption algorithm (e.g. a substitution cipher) applies the same key on both ends, both the sender and receiver of the message must have a copy of the key to encrypt and decrypt the message.

For instance, one of the simplest ciphers--the Caeser cipher--will shift each character in a message by a known number of characters. The shared, symmetric key would, in this case, be the number of characters used to shift the message. 

In contrast, asymmetric encryption uses two keys--a private key for encryption, and a public key for decryption. This approach allows any number of receivers to confirm the identity of the sender without being able to create valid, decryptable messages using the decryption key. 

This means that MACs only provide security so long as the symmetric key is kept private between the two parties that wish to communicate privately. 