Project Overview

This project implements a local encrypted chat system that enables two clients to securely exchange messages over a local communication channel. The system focuses on ensuring confidentiality, correct key usage, and robust message handling, while keeping the overall design simple and understandable.

The primary objective of the project is to demonstrate practical application of encryption and decryption in a real-world communication workflow, rather than implementing cryptographic algorithms from scratch.

Problem Statement

Plain-text communication systems expose sensitive information to interception, even in local or controlled environments. A secure messaging system must ensure that:

Messages are unreadable without the correct secret key

Encryption and decryption are handled correctly and consistently

Invalid or corrupted messages do not cause system failures

Security mechanisms rely on standard cryptographic primitives

The goal of this project is to design a secure yet lightweight encrypted messaging system that adheres to these principles.

System Design
Architecture Overview

The system consists of two local clients communicating through a shared channel (e.g., sockets or inter-process communication). Each message follows a structured pipeline:

Message input by sender

Encryption using a symmetric key

Secure transmission of encrypted data

Decryption at the receiver end

Message validation and display

The design avoids unnecessary complexity and focuses on correct data flow and security boundaries.

Cryptographic Design
Encryption Approach

The system uses symmetric encryption, where the same secret key is used for both encryption and decryption.

Key design choices:

Standard cryptographic libraries are used

A secure encryption mode is selected

A random initialization vector (IV) is generated for each message

Keys are never hardcoded or exposed in logs

This ensures that even if two messages contain the same content, their encrypted representations differ.

Key Management

A shared secret key is established before communication begins. The key is derived securely and stored only in memory for the duration of the session.

Design considerations:

Keys are not persisted to disk

Incorrect keys result in controlled decryption failure

No fallback to insecure behavior

This approach prioritizes safety over convenience, which is critical in secure systems.

Message Flow
Encryption Pipeline

Plain-text message is converted to bytes

Encryption algorithm encrypts the data using the secret key and IV

Encrypted payload is serialized for transmission

Metadata required for decryption (e.g., IV) is included safely

Decryption Pipeline

Encrypted message is received and deserialized

Decryption is attempted using the shared key

Decrypted bytes are converted back to text

Errors are handled gracefully if decryption fails

This strict pipeline ensures predictable behavior under both normal and error conditions.

Integrity and Validation

To prevent malformed or corrupted messages from breaking the system:

Messages are validated before decryption

Decryption errors are caught and reported safely

Invalid messages are discarded without affecting the session

This design choice improves robustness and stability, which are key qualities in backend systems.

Error Handling and Edge Cases

The system explicitly handles:

Incorrect or mismatched keys

Corrupted encrypted payloads

Empty or malformed messages

Unexpected termination of communication

All failures are handled gracefully without leaking sensitive information or crashing the application.

Performance Considerations

Encryption and decryption are performed only on message-sized data

No unnecessary recomputation of keys

Minimal memory footprint

Suitable for real-time local communication

The system is optimized for clarity and correctness, not premature performance tuning.

Security Considerations

Important security decisions include:

Avoiding custom cryptographic implementations

Using random IVs for each message

Keeping keys in memory only

Explicitly failing on invalid cryptographic operations

These decisions align with industry best practices for secure software development.

Limitations

The system operates in a local environment only

Key exchange is assumed to be secure and out of scope

No persistent user authentication

No protection against replay attacks

These limitations are intentionally accepted to keep the project focused and beginner-appropriate.

Conclusion

This project demonstrates a clean and correct implementation of encrypted communication using standard cryptographic primitives. It highlights the importance of proper encryption usage, safe key handling, and robust error management in secure systems.