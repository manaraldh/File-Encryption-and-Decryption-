## AES-256 File Security Tool

### Overview
This is a Python-based utility for secure file encryption and decryption using AES-256 in Cipher Feedback (CFB) mode. It was developed as part of a Computer and Systems Engineering as a project at Abdullah Al Salem University.

### Technical Specifications
*   **Algorithm**: AES-256.
*   **Mode**: CFB (Cipher Feedback).
*   **Key Derivation**: PBKDF2HMAC with 100,000 iterations.
*   **Key Size**: 32 bytes (256 bits).
*   **Salt/IV**: 16-byte random values generated via the `secrets` module.

### How It Works

#### Encryption
1.  Generates a unique 16-byte Seed and IV.
2.  Derives a 256-bit key from your password.
3.  Writes the Seed + IV to the top of the file, followed by the ciphertext.

#### Decryption
1.  Reads the Seed and IV from the encrypted file header.
2.  Reconstructs the key using the password provided.
3.  Outputs the result to `decrypted_result.txt` (or a specified output file) to keep the original encrypted data safe from corruption.

### Safety Note
This tool uses Immutable I/O. It never modifies your encrypted source file. If decryption fails due to an incorrect password, your encrypted data remains untouched, allowing for further attempts.