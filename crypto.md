# CRYPTOGRAPHY AND NETWORK SECURITY
## Complete University Examination Answer Book
### B.Tech CSE | Unit 1–4 | Descriptive Questions

**How to write high-scoring answers**

For a 7–10 mark question, follow this structure:

1. Definition and introduction
2. Main concept and technical explanation
3. Labelled diagram or flowchart
4. Working with steps or an example
5. Advantages, limitations or applications
6. Short conclusion

---

# UNIT 1: CLASSICAL AND SYMMETRIC ENCRYPTION TECHNIQUES

## Q1. Describe the OSI Security Architecture and illustrate its major components with appropriate examples.

### 1. Introduction

The **OSI Security Architecture**, defined in ITU-T X.800, provides a systematic framework for understanding and implementing security in network communication.

It classifies security into three major components:

1. Security attacks
2. Security services
3. Security mechanisms

Its main objective is to protect information from unauthorized access, modification, disclosure and disruption.

### 2. Major Components

**A. Security Attacks**

A security attack is an action that compromises the confidentiality, integrity or availability of information.

Two major categories are:

| Passive attacks | Active attacks |
|---|---|
| Monitor information without changing it | Modify, disrupt or inject information |
| Difficult to detect | Often easier to detect |
| Eavesdropping | Masquerade |
| Traffic analysis | Replay attack |
| Message disclosure | Message modification |
| | Denial of Service |

**B. Security Services**

Security services protect communication and information resources.

| Service | Meaning | Example |
|---|---|---|
| Authentication | Verifies identity | Login verification |
| Access control | Restricts unauthorized access | File permissions |
| Confidentiality | Prevents unauthorized disclosure | Encryption |
| Integrity | Detects unauthorized modification | Hash/MAC |
| Non-repudiation | Provides evidence of an action | Digital signature |

**C. Security Mechanisms**

Mechanisms are techniques used to provide security services.

Examples:
- Encryption
- Digital signatures
- Access control mechanisms
- Authentication exchange
- Data integrity mechanisms
- Traffic padding
- Routing control
- Notarization

### 3. Architecture Diagram

```mermaid
flowchart TD
    A["OSI Security Architecture"] --> B["Security Attacks"]
    A --> C["Security Services"]
    A --> D["Security Mechanisms"]
    B --> E["Passive"]
    B --> F["Active"]
    C --> G["Authentication"]
    C --> H["Confidentiality"]
    C --> I["Integrity"]
    C --> J["Access Control"]
    C --> K["Non-repudiation"]
    D --> L["Encryption"]
    D --> M["Digital Signature"]
    D --> N["Authentication Exchange"]
    D --> O["Access Control"]
```

### 4. Real-World Example

Consider online banking:

- Authentication verifies the customer's identity.
- Access control restricts account access.
- Encryption protects financial information.
- Integrity checks help detect unauthorized modification.
- Digital signatures can provide evidence of an approved transaction.

### 5. Conclusion

The OSI Security Architecture provides a structured approach to network security by identifying attacks, defining security services and specifying mechanisms to protect communication.

**Remember:** Attack = Threat, Service = Protection required, Mechanism = How protection is implemented.

---

## Q2. Differentiate between substitution and transposition techniques in classical cryptography.

### 1. Introduction

Classical cryptography uses mathematical techniques to transform plaintext into ciphertext to prevent unauthorized reading.

Two fundamental techniques are substitution and transposition.

### 2. Substitution Technique

**Definition:** Substitution replaces each plaintext character or group of characters with another character or group according to a predefined rule.

The position of the symbols generally remains the same, but their identities change.

Example: Caesar Cipher

Encryption formula:

\[
C=(P+K)\bmod 26
\]

Where:
- P = Plaintext letter position
- K = Secret key
- C = Ciphertext letter position

For key K = 3:

```text
Plaintext : HELLO
Ciphertext: KHOOR
```

### 3. Transposition Technique

**Definition:** Transposition rearranges the positions of plaintext characters without changing the characters themselves.

Example:

```text
Plaintext : ATTACK
Ciphertext: TATKAC
```

The characters remain identical, but their positions change.

### 4. Visual Difference

```mermaid
flowchart TD
    A["Plaintext: HELLO"] --> B{"Encryption Technique"}
    B --> C["Substitution"]
    B --> D["Transposition"]
    C --> E["Replace characters"]
    E --> F["KHOOR"]
    D --> G["Rearrange positions"]
    G --> H["Reordered characters"]
```

### 5. Comparison

| Basis | Substitution | Transposition |
|---|---|---|
| Meaning | Replaces characters | Rearranges characters |
| Character identity | Changes | Remains same |
| Character position | Generally preserved | Changes |
| Example | Caesar cipher | Rail Fence cipher |
| Main operation | Replacement | Permutation |
| Frequency | Letter frequencies are transformed | Letter frequencies are preserved |

### 6. Conclusion

Substitution changes the identity of plaintext symbols, whereas transposition changes their positions. Both techniques are fundamental concepts in classical cryptography and contribute to the historical development of modern encryption.

**Memory trick:** Substitution = Replace; Transposition = Rearrange.

---

## Q3. Discuss the structure, functioning, and encryption process of the DES algorithm.

### 1. Introduction

**DES (Data Encryption Standard)** is a symmetric-key block cipher developed by IBM and adopted as a U.S. federal standard in 1977.

It encrypts data in fixed-size blocks using the same secret key for encryption and decryption.

### 2. Main Features

- Block size: 64 bits
- Effective key size: 56 bits
- Input key representation: 64 bits, including 8 parity bits
- Number of rounds: 16
- Structure: Feistel network

### 3. DES Encryption Process

The plaintext block first passes through an Initial Permutation (IP).

It is then divided into two 32-bit halves:

- L0: Left half
- R0: Right half

The algorithm performs 16 Feistel rounds.

Finally, the two halves are swapped and passed through the inverse permutation.

### 4. DES Flowchart

```mermaid
flowchart TD
    A["64-bit Plaintext"] --> B["Initial Permutation"]
    B --> C["Split into L0 and R0"]
    C --> D["16 Feistel Rounds"]
    D --> E["Swap Left and Right"]
    E --> F["Final Permutation"]
    F --> G["64-bit Ciphertext"]
```

### 5. Feistel Round Operation

Each round uses a 48-bit round key.

\[
L_i=R_{i-1}
\]

\[
R_i=L_{i-1}\oplus F(R_{i-1},K_i)
\]

Where:
- L = Left half
- R = Right half
- K = Round key
- F = Round function
- XOR = Exclusive OR

The round function performs:

1. Expansion: 32-bit input expanded to 48 bits.
2. Key mixing: XOR with round key.
3. Substitution: Eight S-boxes convert 48 bits into 32 bits.
4. Permutation: Rearranges the 32-bit output.

### 6. DES Key Generation

The 56 effective key bits undergo permutation and splitting into two 28-bit halves.

These halves are shifted according to the round schedule and passed through a compression permutation to produce sixteen 48-bit round keys.

### 7. Decryption

DES decryption uses the same Feistel structure but applies round keys in reverse order:

\[
K_{16},K_{15},\ldots,K_1
\]

### 8. Conclusion

DES introduced an important practical block cipher design based on a Feistel structure. However, its 56-bit effective key is too short for modern security requirements.

**Remember:** DES = 64-bit block + 56-bit key + 16 rounds.

---

## Q4. Analyze the advantages, limitations, and possible cryptanalytic attacks on DES.

### 1. Introduction

DES was historically important because it provided a standardized symmetric encryption method. However, advances in computing power exposed weaknesses in its short key size.

### 2. Advantages

1. Simple and well-defined algorithm.
2. Efficient hardware implementation.
3. Same structure supports encryption and decryption.
4. Extensive historical cryptanalysis.
5. Important foundation for modern block cipher studies.

### 3. Limitations

1. The effective key size is only 56 bits.
2. Vulnerable to exhaustive key search with sufficient computational resources.
3. The 64-bit block size is small for modern large-volume encryption.
4. It is no longer considered secure for protecting sensitive modern information.

### 4. Major Cryptanalytic Attacks

**A. Brute-Force Attack**

An attacker systematically tries possible keys until the correct key is found.

**B. Differential Cryptanalysis**

This technique studies how differences in plaintext pairs affect differences in corresponding ciphertexts.

**C. Linear Cryptanalysis**

This technique uses statistical linear approximations involving plaintext, ciphertext and key bits.

### 5. Attack Concept Diagram

```mermaid
flowchart TD
    A["DES Ciphertext Available"] --> B["Cryptanalysis"]
    B --> C["Brute Force"]
    B --> D["Differential Analysis"]
    B --> E["Linear Analysis"]
    C --> F["Key Recovery Attempt"]
    D --> F
    E --> F
```

### 6. DES, 3DES and AES

| Feature | DES | 3DES | AES |
|---|---|---|---|
| Block size | 64 bits | 64 bits | 128 bits |
| Key size | 56 bits | 112 or 168 nominal bits | 128, 192 or 256 bits |
| Structure | Feistel | Repeated DES | Substitution-permutation |
| Modern status | Insecure | Legacy/deprecated | Widely used |

### 7. Conclusion

DES is historically significant but should not be selected for new security systems. AES is the preferred modern block cipher for most applications.

**Remember:** DES's biggest weakness is its short key, not the absence of a complicated algorithm.

---

## Q5. Explain the fundamental design concepts of block ciphers and discuss their different operating modes.

### 1. Introduction

A block cipher is a symmetric encryption algorithm that processes plaintext in fixed-size blocks using a secret key.

Examples include DES and AES.

### 2. Fundamental Design Concepts

**A. Confusion**

Confusion makes the relationship between the encryption key and ciphertext complex.

**B. Diffusion**

Diffusion spreads the influence of each plaintext bit across many ciphertext bits.

**C. Substitution**

Replaces input values with different values.

**D. Permutation**

Rearranges bits or symbols.

### 3. Block Cipher Architecture

```mermaid
flowchart TD
    A["Plaintext Block"] --> B["Substitution"]
    B --> C["Permutation"]
    C --> D["Key Mixing"]
    D --> E["Repeated Rounds"]
    E --> F["Ciphertext Block"]
```

### 4. Modes of Operation

Modes define how a block cipher processes messages longer than one block.

**A. Electronic Codebook (ECB)**

Each plaintext block is encrypted independently.

\[
C_i=E_K(P_i)
\]

Advantages:
- Simple
- Parallelizable

Limitation:
- Identical plaintext blocks produce identical ciphertext blocks under the same key.
- Reveals patterns.

**B. Cipher Block Chaining (CBC)**

Each plaintext block is XORed with the previous ciphertext block before encryption.

\[
C_i=E_K(P_i\oplus C_{i-1})
\]

The first block uses an initialization vector (IV).

Advantages:
- Hides repeated block patterns better than ECB.
- Requires unpredictable or appropriate IV handling.

Limitations:
- Encryption is sequential.
- Padding is required for block-aligned processing.

**C. Cipher Feedback (CFB)**

Uses the block cipher to generate a feedback-based keystream, which is XORed with plaintext.

**D. Output Feedback (OFB)**

Generates a keystream independently of plaintext and ciphertext feedback.

**E. Counter Mode (CTR)**

Encrypts successive counter values to generate a keystream.

\[
C_i=P_i\oplus E_K(CTR_i)
\]

### 5. Mode Comparison

| Mode | Main feature | Parallel encryption |
|---|---|---|
| ECB | Independent blocks | Yes |
| CBC | Chains ciphertext blocks | No |
| CFB | Cipher feedback | No |
| OFB | Output feedback | Yes, keystream generation can be prepared |
| CTR | Counter-based keystream | Yes |

### 6. Visual Comparison

```mermaid
flowchart TD
    A["Block Cipher"] --> B["ECB: Independent Blocks"]
    A --> C["CBC: Previous Ciphertext"]
    A --> D["CFB: Cipher Feedback"]
    A --> E["OFB: Output Feedback"]
    A --> F["CTR: Counter"]
```

### 7. Modern Security Note

AES-GCM is an authenticated encryption mode that provides confidentiality and integrity together. For new systems, authenticated encryption is generally preferred over unauthenticated modes.

### 8. Conclusion

Block cipher modes allow a fixed-block encryption algorithm to protect messages of different lengths. The choice of mode directly affects security, performance and error propagation.

**Remember:** ECB = Independent; CBC = Chain; CTR = Counter; GCM = Encryption + Authentication.

---

## Q6. What are stream ciphers? Describe the internal working and encryption mechanism of the RC4 algorithm.

### 1. Introduction

A stream cipher is a symmetric encryption algorithm that encrypts data one bit or byte at a time using a generated keystream.

The plaintext is combined with the keystream, commonly using XOR.

\[
C=P\oplus K
\]

Where:
- P = Plaintext
- K = Keystream
- C = Ciphertext

### 2. RC4 Algorithm

RC4 (Rivest Cipher 4) is a historically important stream cipher designed by Ron Rivest.

It generates a pseudorandom byte stream that is XORed with plaintext.

### 3. Main Components

RC4 uses:

1. A 256-byte state array S.
2. Key Scheduling Algorithm (KSA).
3. Pseudo-Random Generation Algorithm (PRGA).

### 4. Working

**A. Initialization**

The state array is initialized with values from 0 to 255.

**B. Key Scheduling Algorithm**

The supplied key is used to permute the state array.

**C. Pseudo-Random Generation Algorithm**

The algorithm updates its state and generates keystream bytes.

**D. Encryption**

Each plaintext byte is XORed with a generated keystream byte.

### 5. RC4 Flowchart

```mermaid
flowchart TD
    A["Secret Key"] --> B["Key Scheduling Algorithm"]
    B --> C["Initialize and Permute State Array"]
    C --> D["Pseudo-Random Generation Algorithm"]
    D --> E["Generate Keystream"]
    E --> F["XOR with Plaintext"]
    F --> G["Ciphertext"]
```

### 6. Decryption

The same keystream is XORed with ciphertext:

\[
P=C\oplus K
\]

Since XOR is reversible, the original plaintext is recovered.

### 7. Advantages and Limitations

Advantages:
- Simple software implementation.
- Fast historical performance.
- Low memory requirements.

Limitations:
- Keystream biases and design weaknesses.
- Unsafe key and initialization practices can expose information.
- Reuse of a keystream can compromise confidentiality.

### 8. Security Status

RC4 is considered insecure and deprecated. It should not be used in modern applications. AES-based authenticated encryption is a better choice.

### 9. Conclusion

RC4 demonstrates the working principle of stream ciphers, but its cryptographic weaknesses make it unsuitable for modern secure communication.

**Remember:** RC4 = KSA → PRGA → Keystream → XOR.

---

## Q7. Discuss the IDEA encryption technique, focusing on its key generation process and round operations.

### 1. Introduction

IDEA stands for **International Data Encryption Algorithm**. It is a symmetric block cipher designed by Xuejia Lai and James Massey.

It uses a 64-bit block size and a 128-bit key.

### 2. Main Features

- Block size: 64 bits
- Key size: 128 bits
- Eight full rounds
- One output transformation
- Uses 52 subkeys of 16 bits each

### 3. Key Generation

The 128-bit user key is divided into eight 16-bit subkeys.

Further subkeys are generated by repeatedly rotating the 128-bit key left by 25 bits and extracting additional 16-bit portions.

A total of 52 subkeys are required.

### 4. Three Important Operations

IDEA combines three operations:

1. XOR: Bitwise exclusive OR.
2. Addition modulo \(2^{16}\).
3. Multiplication modulo \(2^{16}+1\), with zero represented by \(2^{16}\) in this operation.

These operations are mathematically different, which contributes to the cipher's design.

### 5. Encryption Structure

The 64-bit plaintext is divided into four 16-bit words.

Each of the eight rounds uses six subkeys and combines the words through multiplication, addition and XOR operations.

A final output transformation uses four additional subkeys.

### 6. Flow Diagram

```mermaid
flowchart TD
    A["128-bit Secret Key"] --> B["Generate 52 Subkeys"]
    C["64-bit Plaintext"] --> D["Split into Four 16-bit Words"]
    B --> E["Eight Encryption Rounds"]
    D --> E
    E --> F["Output Transformation"]
    F --> G["64-bit Ciphertext"]
```

### 7. Advantages and Limitations

Advantages:
- Strong historical design.
- Combines multiple algebraic operations.
- 128-bit key was substantial for its time.

Limitations:
- More complex than simple substitution methods.
- 64-bit block size is small by modern standards.
- AES is generally preferred in modern applications.

### 8. Conclusion

IDEA is an important symmetric encryption algorithm because of its combination of XOR, modular addition and modular multiplication.

**Remember:** IDEA = 64-bit block + 128-bit key + 8 rounds + 52 subkeys.

---

## Q8. Describe the AES encryption process, its internal structure, and major features. How does it differ from DES?

### 1. Introduction

AES stands for **Advanced Encryption Standard**. It is a symmetric block cipher established by NIST in 2001, based on the Rijndael algorithm.

AES is widely used to protect digital information.

### 2. Main Features

| Feature | AES |
|---|---|
| Block size | 128 bits |
| Key size | 128, 192, 256 bits |
| Rounds | 10, 12, 14 respectively |
| Structure | Substitution-Permutation Network |
| Encryption type | Symmetric |

### 3. AES Internal Structure

AES processes a 128-bit block as a 4 × 4 byte matrix called the State.

### 4. Encryption Steps

**Step 1: Initial AddRoundKey**

The plaintext state is XORed with the initial round key.

**Step 2: SubBytes**

Each byte is substituted using a nonlinear substitution box (S-box).

**Step 3: ShiftRows**

Rows of the state are cyclically shifted by different offsets.

**Step 4: MixColumns**

Each column undergoes a mathematical transformation over a finite field.

**Step 5: AddRoundKey**

The state is XORed with the round key.

These four operations are repeated in the main rounds. The final round omits MixColumns.

### 5. AES Flowchart

```mermaid
flowchart TD
    A["128-bit Plaintext"] --> B["Initial AddRoundKey"]
    B --> C["SubBytes"]
    C --> D["ShiftRows"]
    D --> E["MixColumns"]
    E --> F["AddRoundKey"]
    F --> G{"Final Round?"}
    G -->|No| C
    G -->|Yes| H["SubBytes"]
    H --> I["ShiftRows"]
    I --> J["AddRoundKey"]
    J --> K["Ciphertext"]
```

### 6. Key Expansion

The original secret key is expanded into round keys.

The number of round keys depends on the AES key size:

- AES-128: 11 round keys
- AES-192: 13 round keys
- AES-256: 15 round keys

### 7. AES vs DES

| Feature | DES | AES |
|---|---|---|
| Block size | 64 bits | 128 bits |
| Key size | 56 effective bits | 128/192/256 bits |
| Structure | Feistel | Substitution-permutation |
| Rounds | 16 | 10/12/14 |
| Security today | Insecure | Widely trusted when correctly implemented |
| Performance | Legacy | Efficient in modern software and hardware |

### 8. Applications

- Secure web communication
- File and disk encryption
- Wireless network security
- Cloud data protection
- VPNs

### 9. Conclusion

AES provides strong modern symmetric encryption with larger key sizes and block size than DES. It is widely used in current security systems.

**Remember:** AES = SubBytes → ShiftRows → MixColumns → AddRoundKey. The final round skips MixColumns.

---

# UNIT 2: PUBLIC KEY CRYPTOGRAPHY AND AUTHENTICATION

## Q1. Discuss the basic concepts of asymmetric cryptography and distinguish it from symmetric encryption.

### 1. Introduction

Asymmetric cryptography, also known as public-key cryptography, uses two mathematically related keys:

1. Public key: Shared openly.
2. Private key: Kept secret by its owner.

It enables secure communication without requiring both parties to share a secret key in advance.

### 2. Working

For confidentiality, a sender encrypts information using the receiver's public key. The receiver decrypts it using the corresponding private key.

```mermaid
flowchart LR
    A["Sender"] --> B["Plaintext"]
    B --> C["Encrypt with Receiver Public Key"]
    C --> D["Ciphertext"]
    D --> E["Receiver"]
    E --> F["Decrypt with Private Key"]
    F --> G["Original Plaintext"]
```

For digital signatures, the private key is used to sign and the corresponding public key is used to verify.

### 3. Symmetric vs Asymmetric

| Feature | Symmetric | Asymmetric |
|---|---|---|
| Keys | Shared secret key | Public and private keys |
| Speed | Generally faster | Generally slower |
| Key distribution | Secret must be shared securely | Public key can be distributed |
| Scalability | Key management becomes difficult | Easier public-key distribution |
| Examples | AES | RSA, ECC |
| Typical use | Bulk data encryption | Key establishment, signatures |

### 4. Applications

- Secure web communication
- Digital signatures
- Key exchange
- Secure email
- Authentication

### 5. Conclusion

Asymmetric cryptography solves important key distribution and digital signature problems, while symmetric cryptography efficiently protects large amounts of data. Modern systems commonly combine both approaches.

**Remember:** Symmetric = One shared secret; Asymmetric = Public + Private key.

---

## Q2. Explain the importance of number theory in cryptography, including prime numbers and modular arithmetic.

### 1. Introduction

Number theory is a branch of mathematics that studies integers and their properties. It is fundamental to public-key cryptography because many cryptographic algorithms depend on prime numbers, divisibility and modular arithmetic.

### 2. Prime Numbers

A prime number is a natural number greater than 1 that has exactly two positive divisors: 1 and itself.

Examples: 2, 3, 5, 7, 11, 13.

Prime numbers are important in RSA key generation.

### 3. Modular Arithmetic

Modular arithmetic deals with remainders after division by a number called the modulus.

\[
a\bmod n=r
\]

Example:

\[
17\bmod 5=2
\]

Because 17 divided by 5 leaves remainder 2.

### 4. Modular Exponentiation

It calculates large powers modulo a number without directly computing the enormous power.

Example:

\[
2^5\bmod 7=32\bmod 7=4
\]

### 5. Greatest Common Divisor

The greatest common divisor (GCD) is the largest integer that divides two numbers exactly.

Example:

\[
GCD(12,18)=6
\]

The Euclidean algorithm efficiently calculates GCD.

### 6. Euler's Totient Function

Euler's totient function \(\phi(n)\) counts the positive integers up to n that are relatively prime to n.

For two distinct primes p and q:

\[
\phi(pq)=(p-1)(q-1)
\]

This is used in RSA.

### 7. Cryptographic Applications

| Mathematical concept | Application |
|---|---|
| Prime numbers | RSA key generation |
| Modular arithmetic | RSA and Diffie–Hellman |
| GCD | RSA key validity |
| Euler's totient | RSA mathematics |
| Discrete logarithm | Diffie–Hellman |
| Elliptic curve groups | ECC |

### 8. Conclusion

Number theory provides the mathematical foundation for public-key cryptography. Prime factorization and discrete logarithm problems are particularly important to the security of widely used algorithms.

**Remember:** Prime numbers + Modular arithmetic + Hard mathematical problems = Public-key cryptography foundation.

---

## Q3. Illustrate the RSA cryptosystem by explaining its key generation, encryption, and decryption procedures.

### 1. Introduction

RSA is an asymmetric cryptographic algorithm developed by Rivest, Shamir and Adleman in 1977.

It uses a public key for encryption and a private key for decryption.

### 2. Key Generation

**Step 1:** Select two distinct prime numbers:

\[
p=3,\quad q=11
\]

**Step 2:** Calculate:

\[
n=pq=3\times11=33
\]

**Step 3:** Calculate Euler's totient:

\[
\phi(n)=(p-1)(q-1)=2\times10=20
\]

**Step 4:** Select e such that:

\[
1<e<20,\quad GCD(e,20)=1
\]

Choose:

\[
e=3
\]

**Step 5:** Find d such that:

\[
ed\bmod\phi(n)=1
\]

Choose:

\[
d=7
\]

Because:

\[
3\times7=21\bmod20=1
\]

Public key = (3, 33)

Private key = (7, 33)

### 3. Encryption

Formula:

\[
C=M^e\bmod n
\]

Suppose plaintext M = 4.

\[
C=4^3\bmod33
\]

\[
C=64\bmod33=31
\]

Ciphertext = 31.

### 4. Decryption

Formula:

\[
M=C^d\bmod n
\]

\[
M=31^7\bmod33=4
\]

Original message = 4.

This is a deliberately tiny educational example. Real RSA uses much larger keys and secure padding.

### 5. RSA Flowchart

```mermaid
flowchart TD
    A["Choose Prime Numbers p and q"] --> B["Calculate n = p × q"]
    B --> C["Calculate φ(n)"]
    C --> D["Choose Public Exponent e"]
    D --> E["Calculate Private Exponent d"]
    E --> F["Generate Public and Private Keys"]
    F --> G["Encrypt: C = M^e mod n"]
    G --> H["Decrypt: M = C^d mod n"]
```

### 6. Advantages

- Solves key distribution problems.
- Supports digital signatures.
- Widely standardized and studied.
- Provides asymmetric cryptographic functionality.

### 7. Limitations

- Slower than symmetric encryption.
- Requires careful key management.
- Unsafe padding or poor implementation can compromise security.
- Vulnerable to sufficiently capable quantum computers in principle.

### 8. Applications

- Digital signatures
- Key establishment
- Secure certificates
- Hybrid encryption systems

### 9. Conclusion

RSA is an important public-key algorithm based on the mathematical difficulty of factoring large composite integers. It supports secure key management and digital signatures.

**Remember:** RSA = Choose primes → Calculate n and φ(n) → Find e and d → Encrypt → Decrypt.

---

## Q4. Describe the Diffie–Hellman key agreement mechanism and discuss its practical applications.

### 1. Introduction

Diffie–Hellman is a key agreement algorithm that allows two parties to establish a shared secret over an insecure communication channel.

It was introduced by Whitfield Diffie and Martin Hellman in 1976.

### 2. Working Principle

Two public parameters are selected:
- Prime number p
- Generator g

Alice selects private value a and calculates:

\[
A=g^a\bmod p
\]

Bob selects private value b and calculates:

\[
B=g^b\bmod p
\]

They exchange A and B.

Alice calculates:

\[
K=B^a\bmod p
\]

Bob calculates:

\[
K=A^b\bmod p
\]

Both obtain:

\[
K=g^{ab}\bmod p
\]

### 3. Numerical Example

Take:

\[
p=23,\quad g=5
\]

Alice's private value:

\[
a=6
\]

Bob's private value:

\[
b=15
\]

Public values:

\[
A=5^6\bmod23=8
\]

\[
B=5^{15}\bmod23=19
\]

Shared secret:

\[
K=19^6\bmod23=2
\]

Bob also obtains:

\[
K=8^{15}\bmod23=2
\]

Both parties establish the same secret.

### 4. Flowchart

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    Note over A,B: Public parameters p and g
    A->>A: Choose private a
    B->>B: Choose private b
    A->>B: Send A = g^a mod p
    B->>A: Send B = g^b mod p
    A->>A: Calculate B^a mod p
    B->>B: Calculate A^b mod p
    Note over A,B: Both derive shared secret K
```

### 5. Advantages

- Establishes a shared secret over an insecure channel.
- Private values are not transmitted.
- Supports ephemeral key agreement and forward secrecy when appropriately implemented.

### 6. Limitations

- Basic Diffie–Hellman does not authenticate participants.
- Vulnerable to man-in-the-middle attacks without authentication.
- Requires suitable parameter and implementation choices.

### 7. Applications

- TLS key exchange
- VPNs
- Secure messaging
- SSH
- Secure network protocols

### 8. Conclusion

Diffie–Hellman enables two parties to derive a common secret without transmitting the secret itself. Authentication is required to prevent man-in-the-middle attacks.

**Remember:** Exchange public values, keep private values secret, calculate the same shared key.

---

## Q5. What is Elliptic Curve Cryptography? Explain its working principles and benefits over traditional public key techniques.

### 1. Introduction

Elliptic Curve Cryptography (ECC) is a public-key cryptographic technique based on the mathematical properties of elliptic curves over finite fields.

It provides strong security with comparatively smaller key sizes.

### 2. Elliptic Curve Equation

A commonly used elliptic curve form over a suitable finite field is:

\[
y^2=x^3+ax+b
\]

The curve parameters must satisfy the required non-singularity condition.

### 3. Working Principle

ECC uses points on an elliptic curve and operations such as point addition and scalar multiplication.

A private key is a secret integer d.

The public key is:

\[
Q=dG
\]

Where:
- G = Public base point
- d = Private key
- Q = Public key

The security is based on the difficulty of finding d from G and Q.

### 4. Working Diagram

```mermaid
flowchart TD
    A["Select Elliptic Curve Parameters"] --> B["Select Base Point G"]
    B --> C["Choose Private Key d"]
    C --> D["Calculate Q = dG"]
    D --> E["Public Key Q"]
    D --> F["Private Key d remains secret"]
```

### 5. Advantages

1. Smaller keys for comparable security levels.
2. Efficient bandwidth and storage usage.
3. Useful for mobile and embedded devices.
4. Supports digital signatures and key agreement.
5. Efficient implementations are available.

### 6. ECC vs RSA

| Feature | ECC | RSA |
|---|---|---|
| Mathematical basis | Elliptic curve discrete logarithm | Integer factorization |
| Key size | Smaller for comparable security | Larger |
| Performance | Often efficient | Depends on operation and key size |
| Applications | ECDH, ECDSA | Encryption, signatures |
| Bandwidth | Generally lower | Generally higher |

### 7. Applications

- TLS certificates and key exchange
- Digital signatures
- Mobile security
- Secure messaging
- Cryptocurrency systems

### 8. Conclusion

ECC provides strong public-key security with smaller keys, making it useful for modern systems where performance, storage and bandwidth matter.

**Remember:** ECC = Smaller keys + Elliptic curve mathematics + Strong public-key cryptography.

---

## Q6. Discuss Message Authentication Codes (MACs) and explain the different approaches used for message authentication.

### 1. Introduction

A Message Authentication Code (MAC) is a cryptographic value generated from a message and a shared secret key.

It helps verify message integrity and authenticity.

### 2. Working

The sender and receiver share a secret key K.

The sender calculates:

\[
MAC=MAC(K,M)
\]

The sender transmits the message and MAC.

The receiver calculates a new MAC using the same key and compares the result.

### 3. Diagram

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>S: Calculate MAC(K, Message)
    S->>R: Send Message + MAC
    R->>R: Recalculate MAC using shared key
    R->>R: Compare MAC values
    alt Match
        R->>R: Accept message
    else Mismatch
        R->>R: Reject message
    end
```

### 4. Approaches to Message Authentication

**A. Using Encryption**

Encryption can protect messages from disclosure. Depending on the design, it may also contribute to authentication, but encryption alone does not automatically guarantee integrity.

**B. Using a Cryptographic Hash**

A hash function produces a fixed-length digest. However, an unkeyed hash alone does not authenticate the sender because anyone can calculate it.

**C. Using MAC**

A secret key is combined with the message to generate an authentication code.

Examples:
- HMAC
- CMAC

**D. Digital Signatures**

A sender signs a message digest using a private key. The receiver verifies the signature using the corresponding public key.

### 5. MAC vs Hash vs Digital Signature

| Feature | Hash | MAC | Digital Signature |
|---|---|---|---|
| Secret key required | No | Yes | Private key for signing |
| Integrity | Yes, if digest is trusted | Yes | Yes |
| Authentication | Not by itself | Shared-key authentication | Public-key verification |
| Non-repudiation | No | No | Can provide evidence under suitable conditions |

### 6. Applications

- API request authentication
- Secure network protocols
- Banking communication
- Data integrity verification
- Message authentication

### 7. Conclusion

MACs provide message integrity and shared-secret authentication. HMAC and CMAC are common approaches, while digital signatures provide a different public-key authentication mechanism.

**Remember:** Hash = Integrity digest; MAC = Secret-key integrity and authenticity; Signature = Public-key verification.

---

## Q7. Examine the working principles of MD5 and SHA hash algorithms and compare their security features and applications.

### 1. Introduction

A cryptographic hash function converts input data of arbitrary length into a fixed-length output called a message digest.

Important properties include:
- Deterministic output
- Fixed-length digest
- Preimage resistance
- Second-preimage resistance
- Collision resistance

### 2. MD5

MD5 (Message Digest Algorithm 5) was designed by Ronald Rivest.

Features:
- Produces a 128-bit digest.
- Processes data in 512-bit blocks.
- Uses padding and iterative compression operations.

MD5 is no longer secure against collision attacks and should not be used for security-sensitive applications.

### 3. SHA Family

SHA stands for Secure Hash Algorithm.

| Algorithm | Digest length |
|---|---|
| SHA-1 | 160 bits |
| SHA-224 | 224 bits |
| SHA-256 | 256 bits |
| SHA-384 | 384 bits |
| SHA-512 | 512 bits |

SHA-1 is deprecated for collision-resistant security applications. SHA-2 and SHA-3 are modern standardized families.

### 4. General Hashing Flow

```mermaid
flowchart TD
    A["Input Message"] --> B["Padding"]
    B --> C["Divide into Blocks"]
    C --> D["Compression Function"]
    D --> E["Update Internal State"]
    E --> F{"More Blocks?"}
    F -->|Yes| D
    F -->|No| G["Fixed-Length Hash Digest"]
```

### 5. Comparison

| Feature | MD5 | SHA-1 | SHA-256 |
|---|---|---|---|
| Digest size | 128 bits | 160 bits | 256 bits |
| Security status | Broken | Broken for collision resistance | Currently accepted for many uses |
| Collision resistance | Inadequate | Inadequate | Stronger |
| Recommended today | No | No | Yes, where appropriate |

### 6. Applications

- File integrity verification
- Digital signatures
- Certificate systems
- Message authentication constructions
- Data fingerprinting

**Important:** Passwords should not be stored using plain MD5 or ordinary SHA hashing. Use password hashing algorithms such as Argon2id, bcrypt or scrypt with appropriate salts and parameters.

### 7. Conclusion

MD5 and SHA demonstrate the development of cryptographic hashing. Modern systems should use secure hash families such as SHA-256 or SHA-3 where suitable, and dedicated password hashing algorithms for passwords.

**Remember:** Hash = Fixed-size fingerprint; MD5 = 128 bits; SHA-256 = 256 bits.

---

## Q8. Explain digital signatures, various authentication protocols, and the Digital Signature Standard (DSS).

### 1. Introduction

A digital signature is a cryptographic mechanism used to verify the authenticity and integrity of digital information.

It can also provide non-repudiation under suitable legal, technical and key-management conditions.

### 2. Working of Digital Signature

**Signing process:**

1. Sender calculates a hash of the message.
2. Sender signs the digest using a private key.
3. Message and signature are transmitted.

**Verification process:**

1. Receiver calculates the message hash.
2. Receiver verifies the signature using the sender's public key.
3. The receiver checks whether the verification succeeds.

### 3. Diagram

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>S: Hash message
    S->>S: Sign digest with private key
    S->>R: Message + Signature
    R->>R: Hash received message
    R->>R: Verify signature with public key
    R->>R: Check verification result
```

### 4. Authentication Protocols

**A. Password-Based Authentication**

The user proves identity using a password.

**B. Challenge-Response Authentication**

The verifier sends a challenge. The user proves knowledge of a secret by generating a valid response.

**C. Kerberos**

A network authentication protocol that uses tickets and a trusted Key Distribution Center.

**D. Certificate-Based Authentication**

Digital certificates bind identities to public keys and are validated through a certificate trust system.

**E. Multi-Factor Authentication**

Uses multiple factor categories:
- Something you know
- Something you have
- Something you are

### 5. Digital Signature Standard (DSS)

DSS is a U.S. standard specifying digital signature techniques.

The Digital Signature Algorithm (DSA) is historically associated with DSS. Modern DSS standards also specify other signature algorithms, including RSA and elliptic-curve-based approaches in applicable versions.

### 6. Advantages

- Authentication
- Integrity
- Evidence of signing
- Supports secure electronic transactions

### 7. Conclusion

Digital signatures are essential for secure electronic documents, software distribution and financial transactions. DSS provides standardized methods for creating and verifying digital signatures.

**Remember:** Private key signs; public key verifies.

---

# UNIT 3: NETWORK AND INTERNET SECURITY PROTOCOLS

## Q1. Discuss the techniques used to secure electronic mail and explain the working of PGP and S/MIME.

### 1. Introduction

Electronic mail is vulnerable to interception, modification, impersonation and unauthorized disclosure.

Email security mechanisms provide:
- Confidentiality
- Integrity
- Authentication
- Non-repudiation support

### 2. PGP (Pretty Good Privacy)

PGP is an email security system that combines symmetric encryption, public-key cryptography, hashing and digital signatures.

### 3. PGP Working

1. Sender creates the message.
2. Sender calculates a message digest and signs it when required.
3. Sender compresses the message.
4. Sender generates a temporary symmetric session key.
5. Message is encrypted using the session key.
6. Session key is encrypted using the recipient's public key.
7. Both encrypted components are transmitted.

### 4. PGP Flowchart

```mermaid
flowchart TD
    A["Original Email"] --> B["Create Digital Signature"]
    B --> C["Compress Message"]
    C --> D["Generate Session Key"]
    D --> E["Encrypt Message with Session Key"]
    D --> F["Encrypt Session Key with Recipient Public Key"]
    E --> G["Send Encrypted Message"]
    F --> G
```

### 5. S/MIME

S/MIME stands for Secure/Multipurpose Internet Mail Extensions.

It provides email confidentiality, integrity and authentication using cryptographic techniques and digital certificates.

### 6. PGP vs S/MIME

| Feature | PGP | S/MIME |
|---|---|---|
| Trust model | Commonly decentralized trust models | Certificate Authority-based PKI |
| Key management | User-managed | Certificate-based |
| Applications | Email encryption and signing | Secure enterprise email |
| Standardization | OpenPGP standards | MIME-based standards |

### 7. Conclusion

PGP and S/MIME protect email through encryption and authentication. PGP commonly uses user-managed trust, whereas S/MIME relies on certificate-based public-key infrastructure.

**Remember:** PGP = Flexible trust model; S/MIME = Certificate-based email security.

---

## Q2. Describe the IPSec framework, its architecture, and the major components involved in providing network security.

### 1. Introduction

IPSec (Internet Protocol Security) is a collection of protocols that protects IP communication at the network layer.

It provides authentication, integrity, confidentiality and replay protection depending on the selected protocols and configuration.

### 2. Main Components

1. Authentication Header (AH)
2. Encapsulating Security Payload (ESP)
3. Security Associations (SA)
4. Internet Key Exchange (IKE)
5. Security Policy Database (SPD)
6. Security Association Database (SAD)

### 3. IPSec Architecture

```mermaid
flowchart TD
    A["IPSec Architecture"] --> B["AH"]
    A --> C["ESP"]
    A --> D["Security Associations"]
    A --> E["Key Management: IKE"]
    A --> F["Security Policy Database"]
    A --> G["Security Association Database"]
```

### 4. Modes of Operation

**Transport Mode**

Protects the payload of the original IP packet. The original IP header remains visible.

**Tunnel Mode**

Protects the entire original IP packet by encapsulating it inside a new IP packet.

### 5. Transport vs Tunnel Mode

| Feature | Transport | Tunnel |
|---|---|---|
| Protected portion | IP payload | Entire original IP packet |
| Original IP header | Remains visible | Encapsulated |
| Typical use | Host-to-host | VPN gateway-to-gateway |
| New IP header | No new outer header required | New outer header |

### 6. Working Diagram

```mermaid
flowchart TD
    A["Original IP Packet"] --> B{"IPSec Mode"}
    B --> C["Transport Mode"]
    B --> D["Tunnel Mode"]
    C --> E["Protect Payload"]
    D --> F["Encapsulate Entire Original Packet"]
    E --> G["Protected IP Communication"]
    F --> G
```

### 7. Applications

- VPNs
- Secure remote access
- Site-to-site connectivity
- Network-layer protection

### 8. Conclusion

IPSec secures IP communication using AH, ESP, security associations and key management. It is widely used in VPN architectures.

**Remember:** AH = Authentication and integrity; ESP = Encryption plus optional authentication/integrity; Tunnel = Entire original packet protected.

---

## Q3. Differentiate between Authentication Header (AH) and Encapsulating Security Payload (ESP) protocols.

### 1. Introduction

AH and ESP are two important IPSec protocols that provide different security services.

### 2. Authentication Header (AH)

AH provides:
- Data origin authentication
- Connectionless integrity
- Anti-replay protection

It does not provide confidentiality through encryption.

### 3. Encapsulating Security Payload (ESP)

ESP provides:
- Confidentiality through encryption
- Optional data origin authentication and integrity
- Anti-replay protection when configured

### 4. Comparison

| Feature | AH | ESP |
|---|---|---|
| Confidentiality | No | Yes |
| Integrity | Yes | Optional/configurable |
| Authentication | Yes | Optional/configurable |
| Anti-replay | Yes | Yes, when enabled |
| NAT compatibility | Poorer | Better with NAT traversal |
| Practical use | Limited | Widely used |

### 5. Diagram

```mermaid
flowchart TD
    A["IPSec Protocols"] --> B["AH"]
    A --> C["ESP"]
    B --> D["Authentication"]
    B --> E["Integrity"]
    C --> F["Encryption"]
    C --> G["Optional Authentication and Integrity"]
```

### 6. Conclusion

AH focuses on authentication and integrity, while ESP can provide confidentiality along with integrity and authentication. ESP is more widely used in modern VPN deployments.

**Remember:** AH = No encryption; ESP = Encryption available.

---

## Q4. Explain Security Associations (SA) and describe the key management mechanism used in IPSec.

### 1. Introduction

A Security Association is a logical relationship that defines the security parameters used to protect communication between IPSec peers.

An SA is unidirectional, so two-way communication generally requires at least two SAs.

### 2. SA Parameters

An SA includes:
- Security Parameter Index (SPI)
- Destination IP address
- Security protocol identifier (AH or ESP)
- Encryption and authentication algorithms
- Keys
- Lifetime
- Sequence number and anti-replay information

### 3. Security Association Diagram

```mermaid
flowchart TD
    A["Security Association"] --> B["SPI"]
    A --> C["Destination IP"]
    A --> D["AH or ESP"]
    A --> E["Cryptographic Algorithms"]
    A --> F["Keys"]
    A --> G["Lifetime"]
```

### 4. Key Management

IPSec uses Internet Key Exchange (IKE) to negotiate security associations and establish keying material.

IKE generally involves:
1. Negotiating cryptographic parameters.
2. Performing a key exchange.
3. Authenticating peers.
4. Establishing IKE security associations.
5. Negotiating child/IPSec SAs.

### 5. IKE Flow

```mermaid
sequenceDiagram
    participant A as IPSec Peer A
    participant B as IPSec Peer B
    A->>B: Propose security parameters
    B-->>A: Select acceptable parameters
    A->>B: Key exchange information
    B-->>A: Key exchange response
    A->>B: Authenticate peer
    B-->>A: Authentication response
    Note over A,B: Establish secure IPSec SAs
```

### 6. Advantages

- Automated key negotiation.
- Supports secure key establishment.
- Reduces manual key management.
- Supports rekeying and SA lifetime management.

### 7. Conclusion

Security Associations define how IPSec traffic is protected, while IKE establishes and manages the cryptographic keys and security parameters.

**Remember:** SA = Security rules for a direction; IKE = Negotiates keys and SAs.

---

## Q5. Discuss the architecture of SSL and TLS protocols and explain the sequence of steps involved in the SSL handshake.

### 1. Introduction

SSL (Secure Sockets Layer) and TLS (Transport Layer Security) are cryptographic protocols designed to protect communication over networks.

TLS is the modern successor to SSL. SSL versions are obsolete and insecure.

### 2. Main Objectives

- Confidentiality
- Integrity
- Server authentication
- Optional client authentication

### 3. TLS Architecture

Important components include:

1. Record Protocol
2. Handshake Protocol
3. Alert Protocol
4. Change Cipher Spec (in legacy TLS versions and specific compatibility contexts)

### 4. TLS Handshake

A simplified TLS 1.2-style handshake:

1. Client sends ClientHello.
2. Server responds with ServerHello.
3. Server sends certificate.
4. Key exchange and authentication are performed.
5. Both sides derive session keys.
6. Finished messages verify handshake integrity.
7. Encrypted application data begins.

The exact handshake differs in TLS 1.3, which uses a more streamlined sequence.

### 5. Handshake Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello
    S->>C: ServerHello
    S->>C: Certificate
    S->>C: Key Exchange Information
    C->>S: Key Exchange / Finished
    S->>C: Finished
    Note over C,S: Secure application data
```

### 6. SSL vs TLS

| Feature | SSL | TLS |
|---|---|---|
| Status | Deprecated | Modern protocol family |
| Security | Insecure | Secure when properly configured |
| Algorithms | Older cryptographic choices | Modern cryptographic choices |
| Applications | Historical | HTTPS, secure APIs, email transport |

### 7. Applications

- HTTPS websites
- Secure APIs
- Online banking
- Email transport security
- Secure application communication

### 8. Conclusion

TLS protects network communication through authentication, key establishment and encryption. SSL is obsolete, so modern applications must use properly configured TLS.

**Remember:** Hello → Authenticate → Establish Keys → Finished → Encrypted Data.

---

## Q6. Describe the Secure Electronic Transaction (SET) protocol and explain how it ensures secure online financial transactions.

### 1. Introduction

Secure Electronic Transaction (SET) is a historical protocol designed by Visa and Mastercard to secure payment card transactions over open networks.

It uses encryption, digital certificates and digital signatures.

### 2. Participants

1. Cardholder
2. Merchant
3. Issuer bank
4. Acquirer bank
5. Payment gateway
6. Certificate Authority

### 3. Working Process

1. Cardholder selects products.
2. Merchant sends transaction information.
3. Cardholder provides payment information securely.
4. Merchant verifies relevant information.
5. Payment gateway communicates with the acquiring bank.
6. Issuer authorization is obtained.
7. Transaction result is returned.

### 4. SET Flowchart

```mermaid
flowchart TD
    A["Cardholder"] --> B["Merchant"]
    B --> C["Payment Gateway"]
    C --> D["Acquirer Bank"]
    D --> E["Card Issuer"]
    E --> F["Authorization Result"]
    F --> C
    C --> B
    B --> G["Transaction Confirmation"]
```

### 5. Important Security Features

- Digital certificates
- Digital signatures
- Encryption
- Authentication
- Confidentiality of payment details
- Integrity of transaction information

### 6. Dual Signature Concept

SET introduced a dual signature mechanism to link order information and payment information while allowing different parties to see only the information relevant to them.

### 7. Limitations

- Complex implementation.
- Requires certificate infrastructure.
- Computational and operational overhead.
- Did not achieve broad adoption compared with simpler payment architectures.

### 8. Conclusion

SET was an important historical attempt to secure card payments using public-key cryptography and digital certificates. Its design illustrates confidentiality, integrity and authentication in electronic commerce.

**Remember:** SET = Cardholder + Merchant + Gateway + Banks + Certificates.

---

## Q7. Compare packet-filtering firewalls, application-level gateways, and encrypted tunneling techniques based on their functionality and security features.

### 1. Introduction

A firewall is a network security system that monitors and controls traffic based on predefined security policies.

Different techniques protect networks at different layers.

### 2. Packet-Filtering Firewall

A packet-filtering firewall checks packet headers such as:
- Source IP
- Destination IP
- Port number
- Protocol

It allows or blocks packets according to rules.

### 3. Application-Level Gateway

An application-level gateway, also called a proxy firewall, inspects application-layer communication.

It can understand application protocols and apply more detailed security policies.

### 4. Encrypted Tunneling

Encrypted tunneling creates a protected communication path over an untrusted network.

VPNs commonly use encryption and authentication to protect data in transit.

### 5. Comparison

| Feature | Packet Filtering | Application Gateway | Encrypted Tunnel |
|---|---|---|---|
| Inspection | Packet headers | Application data | Tunnel traffic |
| OSI level | Network/transport | Application | Depends on tunnel protocol |
| Speed | Generally fast | More processing overhead | Encryption overhead |
| Security | Basic filtering | Detailed application inspection | Protects traffic in transit |
| Example | Router ACL | HTTP proxy | IPSec VPN |

### 6. Diagram

```mermaid
flowchart TD
    A["Network Traffic"] --> B["Security Mechanism"]
    B --> C["Packet Filter"]
    B --> D["Application Gateway"]
    B --> E["Encrypted Tunnel"]
    C --> F["Filter by IP, Port, Protocol"]
    D --> G["Inspect Application Requests"]
    E --> H["Encrypt and Protect Traffic"]
```

### 7. Conclusion

Packet filters provide basic traffic control, application gateways provide deeper inspection, and encrypted tunnels protect data during transmission. These techniques can be combined for stronger network security.

**Remember:** Packet filter = Header; Proxy = Application; VPN tunnel = Encrypted communication.

---

# UNIT 4: SYSTEM SECURITY AND CYBER THREATS

## Q1. Identify and explain the various categories of computer intruders. Also, discuss the working of Intrusion Detection Systems (IDS).

### 1. Introduction

A computer intruder is an individual who attempts to access computer systems or resources without proper authorization.

Intrusion Detection Systems (IDS) monitor systems or networks to identify suspicious activities and possible security violations.

### 2. Categories of Intruders

**A. Masquerader**

An unauthorized person who gains access by pretending to be an authorized user.

**B. Misfeasor**

An authorized user who misuses their legitimate privileges.

**C. Clandestine User**

A user who gains supervisory control and attempts to hide their activities or bypass security controls.

### 3. Intrusion Detection System

An IDS monitors system activity and identifies suspicious patterns.

Types:

**Network-based IDS (NIDS)**

Monitors network traffic for malicious or abnormal activity.

**Host-based IDS (HIDS)**

Monitors individual systems, logs, files and processes.

### 4. IDS Detection Approaches

**A. Signature-Based Detection**

Compares activity against known attack patterns.

**B. Anomaly-Based Detection**

Identifies deviations from established normal behaviour.

### 5. IDS Architecture

```mermaid
flowchart TD
    A["System or Network Activity"] --> B["IDS Sensors"]
    B --> C["Data Collection"]
    C --> D["Detection Engine"]
    D --> E{"Suspicious Activity?"}
    E -->|Yes| F["Generate Alert"]
    E -->|No| G["Continue Monitoring"]
    F --> H["Security Administrator"]
```

### 6. IDS vs IPS

| IDS | IPS |
|---|---|
| Detects suspicious activity | Detects and can block activity |
| Primarily monitoring and alerting | Active prevention |
| Usually operates out-of-band | Often inline |
| Reports security events | Can automatically enforce actions |

### 7. Conclusion

Intruders may be outsiders or authorized users misusing privileges. IDS helps organizations detect attacks early and improve security monitoring.

**Remember:** Masquerader = Pretends; Misfeasor = Misuses privileges; Clandestine = Hides activity.

---

## Q2. Describe effective password management practices and examine different user authentication techniques.

### 1. Introduction

Authentication is the process of verifying the identity of a user, device or system.

Password management is an essential part of authentication because weak or reused passwords can expose systems to unauthorized access.

### 2. Effective Password Management

1. Use long and unique passwords.
2. Avoid predictable personal information.
3. Use a password manager.
4. Enable multi-factor authentication.
5. Avoid password reuse.
6. Use secure password reset mechanisms.
7. Store passwords using strong salted password-hashing algorithms.
8. Monitor for compromised credentials.

### 3. Authentication Factors

**A. Something You Know**

Password, PIN or passphrase.

**B. Something You Have**

Security key, authenticator device or registered token.

**C. Something You Are**

Fingerprint, facial recognition or iris recognition.

### 4. Authentication Flow

```mermaid
flowchart TD
    A["User Requests Access"] --> B["Enter Credentials"]
    B --> C["Verify Password"]
    C --> D{"Password Valid?"}
    D -->|No| E["Reject Access"]
    D -->|Yes| F["Verify Additional Factor"]
    F --> G{"MFA Successful?"}
    G -->|No| E
    G -->|Yes| H["Grant Access"]
```

### 5. Authentication Techniques

- Password-based authentication
- OTP authentication
- Biometric authentication
- Certificate-based authentication
- Token-based authentication
- Multi-factor authentication

### 6. Advantages of MFA

- Adds an extra security layer.
- Reduces the impact of stolen passwords.
- Helps prevent unauthorized account access.

### 7. Conclusion

Strong password practices and multi-factor authentication reduce the risk of unauthorized access. Authentication systems should combine usability with secure credential storage and verification.

**Remember:** Know + Have + Are = Three major authentication factor categories.

---

## Q3. Discuss different forms of malicious software, including computer viruses, malware, ransomware, and spyware. Also, explain phishing attacks.

### 1. Introduction

Malicious software, commonly called malware, is software designed to damage systems, steal information, disrupt operations or gain unauthorized access.

### 2. Types of Malware

**A. Virus**

A virus attaches itself to a host file or program and spreads when the infected host executes.

**B. Worm**

A worm is self-replicating malware that can spread between systems, often through networks.

**C. Trojan Horse**

A Trojan appears legitimate but performs malicious activities when executed.

**D. Ransomware**

Ransomware blocks access to data or systems, often through encryption, and demands payment.

**E. Spyware**

Spyware secretly collects user information or monitors activities.

**F. Rootkit**

A rootkit attempts to hide malicious activity and maintain privileged access.

### 3. Malware Comparison

| Type | Main behaviour |
|---|---|
| Virus | Attaches to host files |
| Worm | Self-replicates |
| Trojan | Disguises malicious functionality |
| Ransomware | Restricts access and demands payment |
| Spyware | Secretly monitors or collects information |
| Rootkit | Hides malicious presence |

### 4. Malware Flow

```mermaid
flowchart TD
    A["Malicious Software"] --> B["Virus"]
    A --> C["Worm"]
    A --> D["Trojan"]
    A --> E["Ransomware"]
    A --> F["Spyware"]
    A --> G["Rootkit"]
```

### 5. Phishing

Phishing is a social engineering attack in which an attacker impersonates a trusted entity to trick users into revealing sensitive information or performing unsafe actions.

Examples:
- Fake bank emails
- Fraudulent login pages
- Fake delivery messages
- Impersonation messages

### 6. Phishing Prevention

1. Verify the sender.
2. Avoid suspicious links.
3. Check website domains.
4. Use MFA.
5. Keep software updated.
6. Report suspicious messages.
7. Use email security filtering.

### 7. Conclusion

Malware threatens confidentiality, integrity and availability. Phishing exploits human trust, so technical controls and user awareness are both necessary.

**Remember:** Virus attaches; Worm spreads; Trojan disguises; Ransomware locks; Spyware spies.

---

## Q4. Explain Distributed Denial of Service (DDoS) attacks and discuss effective strategies for their detection and prevention.

### 1. Introduction

A Distributed Denial of Service (DDoS) attack attempts to make a server, application or network unavailable by overwhelming it with traffic or resource-consuming requests from multiple sources.

### 2. Working Principle

An attacker may use many compromised devices, often called a botnet, to generate large volumes of traffic toward a target.

### 3. DDoS Architecture

```mermaid
flowchart TD
    A["Attacker"] --> B["Botnet"]
    B --> C["Compromised Device 1"]
    B --> D["Compromised Device 2"]
    B --> E["Compromised Device 3"]
    C --> F["Target Server"]
    D --> F
    E --> F
    F --> G["Service Degradation"]
```

### 4. Types of DDoS Attacks

**A. Volumetric Attacks**

Consume network bandwidth using large traffic volumes.

**B. Protocol Attacks**

Exhaust resources in network protocol handling.

**C. Application-Layer Attacks**

Overload application services using resource-intensive requests.

### 5. Detection Techniques

- Traffic volume monitoring
- Rate and request pattern analysis
- Abnormal connection detection
- Network flow analysis
- Behavioural anomaly detection
- Application performance monitoring

### 6. Prevention and Mitigation

1. Use firewalls and DDoS protection services.
2. Apply rate limiting.
3. Use load balancing.
4. Deploy Content Delivery Networks (CDNs).
5. Filter malicious traffic.
6. Use traffic scrubbing services.
7. Maintain redundancy and scalable infrastructure.
8. Prepare incident response procedures.

### 7. Mitigation Flow

```mermaid
flowchart TD
    A["Monitor Network Traffic"] --> B["Detect Abnormal Pattern"]
    B --> C["Classify Attack"]
    C --> D["Filter Malicious Traffic"]
    D --> E["Rate Limit / Scrub Traffic"]
    E --> F["Maintain Legitimate Service"]
    F --> G["Review and Improve Defences"]
```

### 8. Conclusion

DDoS attacks threaten service availability. Effective protection requires traffic monitoring, filtering, scalable infrastructure and specialized mitigation services.

**Remember:** DDoS = Multiple sources → Excessive traffic → Service unavailable.

---

## Q5. Discuss the role of SSL and TLS protocols in protecting data communication and maintaining system security.

### 1. Introduction

SSL and TLS are cryptographic protocols that secure communication between clients and servers.

TLS is the modern successor to SSL and is widely used in HTTPS.

### 2. Security Objectives

**Confidentiality:** Encrypts transmitted information.

**Integrity:** Detects unauthorized changes to protected data.

**Authentication:** Verifies server identity using digital certificates and may also authenticate clients.

### 3. TLS Working

1. Client connects to server.
2. Client and server negotiate supported cryptographic parameters.
3. Server provides its certificate.
4. The client validates the certificate.
5. Key establishment is performed.
6. Both sides derive session traffic keys.
7. Application data is protected.

### 4. TLS Communication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Establish connection
    C->>S: ClientHello
    S->>C: ServerHello + Certificate
    C->>C: Validate certificate
    C->>S: Key establishment messages
    S->>C: Handshake completion
    Note over C,S: Encrypted communication
```

### 5. Applications

- HTTPS websites
- Online banking
- Secure email transport
- Cloud services
- API communication

### 6. SSL vs TLS

SSL is obsolete. Modern secure systems should use properly configured TLS versions and strong cryptographic suites.

### 7. Conclusion

TLS protects communication against eavesdropping, tampering and impersonation when correctly configured. It is a fundamental component of modern Internet security.

**Remember:** TLS = Confidentiality + Integrity + Authentication.

---

## Q6. Explain the essential principles of firewall design and examine the latest firewall technologies used in network protection.

### 1. Introduction

A firewall is a hardware-based or software-based security control that monitors and filters network traffic according to a defined security policy.

It acts as a barrier between trusted and untrusted network environments.

### 2. Essential Firewall Design Principles

**A. All Traffic Must Be Controlled**

Traffic entering or leaving the protected network should pass through appropriate security controls.

**B. Only Authorized Traffic Is Allowed**

The firewall should enforce access rules based on security policy.

**C. Firewall Must Be Secure**

The firewall itself must be hardened, updated and protected against unauthorized modification.

**D. Default Deny**

Traffic should be denied unless explicitly permitted by policy, where practical.

### 3. Firewall Architecture

```mermaid
flowchart TD
    A["Internet / Untrusted Network"] --> B["Firewall"]
    B --> C{"Security Policy"}
    C -->|Allowed| D["Internal Network"]
    C -->|Blocked| E["Drop / Reject Traffic"]
    D --> F["Protected Resources"]
```

### 4. Types of Firewalls

**A. Packet-Filtering Firewall**

Filters packets using source and destination addresses, ports and protocols.

**B. Stateful Inspection Firewall**

Tracks connection state and evaluates packets in the context of established sessions.

**C. Proxy Firewall**

Acts as an intermediary and inspects application-level communication.

**D. Next-Generation Firewall (NGFW)**

Combines traditional firewall capabilities with features such as:
- Deep packet inspection
- Application awareness
- Intrusion prevention
- Threat intelligence integration
- User identity awareness

**E. Web Application Firewall (WAF)**

Protects web applications by inspecting HTTP/HTTPS requests and blocking malicious application-layer traffic.

### 5. Firewall Technology Comparison

| Technology | Main purpose |
|---|---|
| Packet filtering | Header-based traffic filtering |
| Stateful firewall | Connection-aware filtering |
| Proxy firewall | Application-level inspection |
| NGFW | Integrated network threat protection |
| WAF | Web application protection |
| Cloud firewall | Security controls for cloud networks |

### 6. Conclusion

Firewalls are essential network security controls. Modern protection combines traditional filtering with application awareness, intrusion prevention, cloud controls and continuous monitoring.

**Remember:** Firewall = Inspect → Compare with policy → Allow or block.

---

## Q7. Describe Trusted Computing Systems and explain the principles and implementation of Zero Trust Security Architecture.

### 1. Introduction

A Trusted Computing System is a computing environment designed to enforce defined security policies and provide confidence that system operations and protected resources behave as expected.

Trusted computing uses hardware and software mechanisms to support system integrity and secure execution.

### 2. Trusted Computing Concepts

Important concepts include:

- Secure boot
- Trusted Platform Module (TPM)
- Hardware-backed key storage
- Platform integrity measurement
- Secure configuration
- Attestation

### 3. Trusted Platform Module

A TPM is a specialized hardware component that can securely store cryptographic material and support platform integrity measurement.

### 4. Trusted Computing Flow

```mermaid
flowchart TD
    A["System Startup"] --> B["Secure Boot Verification"]
    B --> C["Measure Platform Components"]
    C --> D["TPM Stores Measurements"]
    D --> E["Attestation / Integrity Check"]
    E --> F["Trusted System State"]
```

### 5. Zero Trust Security Architecture

Zero Trust is a security model based on the principle:

**Never trust automatically; always verify explicitly.**

It assumes that no user, device or network location should receive implicit trust.

### 6. Core Principles

1. Verify explicitly.
2. Use least-privilege access.
3. Assume breach.
4. Continuously evaluate risk.
5. Enforce strong identity verification.
6. Segment networks and resources.
7. Monitor access and system activity.

### 7. Zero Trust Architecture

```mermaid
flowchart TD
    A["User / Device Request"] --> B["Identity Verification"]
    B --> C["Device Health Check"]
    C --> D["Policy Engine"]
    D --> E{"Access Allowed?"}
    E -->|Yes| F["Grant Limited Access"]
    E -->|No| G["Deny Access"]
    F --> H["Continuous Monitoring"]
    H --> D
```

### 8. Traditional Security vs Zero Trust

| Traditional perimeter model | Zero Trust |
|---|---|
| Trust often based on network location | No implicit trust based on location |
| Strong perimeter focus | Identity and resource focus |
| Access may be broad after entry | Least-privilege access |
| Periodic checks | Continuous evaluation |
| Internal network often trusted | Internal traffic also verified |

### 9. Benefits

- Reduces unauthorized access.
- Limits lateral movement.
- Improves visibility.
- Supports remote work and cloud environments.
- Strengthens identity-based security.

### 10. Conclusion

Trusted computing helps establish confidence in platform integrity, while Zero Trust controls access through continuous verification and least privilege. Together, they support modern security architectures.

**Remember:** Zero Trust = Never trust automatically + Always verify + Least privilege + Continuous monitoring.

---

# FINAL EXAM REVISION SHEET

## Important Full Forms

| Short form | Full form |
|---|---|
| DES | Data Encryption Standard |
| AES | Advanced Encryption Standard |
| RSA | Rivest–Shamir–Adleman |
| IDEA | International Data Encryption Algorithm |
| RC4 | Rivest Cipher 4 |
| IPSec | Internet Protocol Security |
| AH | Authentication Header |
| ESP | Encapsulating Security Payload |
| IKE | Internet Key Exchange |
| SA | Security Association |
| PGP | Pretty Good Privacy |
| S/MIME | Secure/Multipurpose Internet Mail Extensions |
| SSL | Secure Sockets Layer |
| TLS | Transport Layer Security |
| MAC | Message Authentication Code |
| IDS | Intrusion Detection System |
| IPS | Intrusion Prevention System |
| DDoS | Distributed Denial of Service |
| ECC | Elliptic Curve Cryptography |
| DSS | Digital Signature Standard |
| TPM | Trusted Platform Module |
| WAF | Web Application Firewall |

## Important Formula Sheet

| Topic | Formula |
|---|---|
| Caesar cipher | \(C=(P+K)\bmod26\) |
| XOR encryption | \(C=P\oplus K\) |
| RSA modulus | \(n=pq\) |
| RSA totient | \(\phi(n)=(p-1)(q-1)\) |
| RSA encryption | \(C=M^e\bmod n\) |
| RSA decryption | \(M=C^d\bmod n\) |
| Diffie–Hellman public value | \(A=g^a\bmod p\) |
| Diffie–Hellman shared secret | \(K=g^{ab}\bmod p\) |
| ECC public key | \(Q=dG\) |
| MAC | \(MAC(K,M)\) |

## High-Priority Diagrams to Practise

1. DES 16-round Feistel structure.
2. AES encryption flow.
3. RSA key generation and encryption.
4. Diffie–Hellman key agreement.
5. Digital signature process.
6. PGP email encryption.
7. IPSec architecture.
8. TLS handshake.
9. IDS architecture.
10. DDoS architecture.
11. Firewall architecture.
12. Zero Trust architecture.

## How to Impress the Examiner

- Start with a precise definition.
- Underline technical keywords.
- Draw a labelled diagram wherever possible.
- Explain the diagram step by step.
- Include one numerical example for mathematical algorithms.
- Use comparison tables for questions asking to differentiate.
- Mention real-world applications.
- Add a short conclusion that directly answers the question.

**Golden rule:** A clear definition + technically correct explanation + labelled diagram + comparison/example + conclusion creates a strong descriptive answer.

**Security note:** DES, RC4, MD5, SHA-1 and SSL are important for understanding historical cryptography, but they should not be presented as secure choices for new systems. Prefer modern algorithms and protocols such as AES-GCM, SHA-256/SHA-3 and TLS 1.3 where appropriate.
