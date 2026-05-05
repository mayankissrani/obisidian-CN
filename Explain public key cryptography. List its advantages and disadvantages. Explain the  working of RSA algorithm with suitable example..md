
### **Part 1: What is Public Key Cryptography?**

Public Key Cryptography (also known as Asymmetric Cryptography) is a cryptographic system that uses a mathematically linked pair of keys for securing communication:

- **Public Key:** A key that is openly distributed and known to everyone. It is used to **encrypt** data or verify digital signatures.
    
- **Private Key:** A secret key kept strictly confidential by the owner. It is used to **decrypt** incoming data or create digital signatures. Because the keys are distinct, a message encrypted with a public key can _only_ be decrypted by the corresponding private key. This eliminates the need for sender and receiver to securely share a single secret key beforehand.


### **Part 2: Advantages and Disadvantages**

**Advantages:**

- **Solves the Key Distribution Problem:** Unlike symmetric cryptography, communicating parties do not need a secure channel to exchange a secret key before communicating; they only need to exchange their public keys.
    
- **Digital Signatures and Authentication:** It allows a sender to encrypt a hash of a message with their private key. Anyone can use the sender's public key to verify it, proving the sender's identity and ensuring the message was not altered.
    
- **Non-Repudiation:** Because only the owner has access to the private key, they cannot falsely deny having sent a digitally signed message.
    
- **Scalability:** In a network of $n$ users, symmetric cryptography requires $\frac{n(n-1)}{2}$ keys, while asymmetric cryptography only requires $2n$ keys, making it highly scalable for large networks like the Internet.
    

**Disadvantages:**

- **Computationally Intensive:** Asymmetric algorithms involve complex mathematical operations (like large prime factorization or discrete logarithms) making them significantly slower (often 100x to 1000x) than symmetric algorithms. They are typically used to encrypt small amounts of data, like symmetric session keys, rather than bulk data.
    
- **Vulnerability to Man-in-the-Middle (MITM):** If a public key is intercepted and replaced by an attacker during the initial exchange, the attacker can intercept and read all communications. This necessitates a Public Key Infrastructure (PKI) and digital certificates to authenticate public keys.
    
- **Larger Key Sizes:** To achieve the same level of security as symmetric algorithms, asymmetric algorithms require much larger key sizes (e.g., 2048-bit RSA is roughly equivalent to 112-bit symmetric).



### **Part 3: Working of the RSA Algorithm**

The RSA (Rivest-Shamir-Adleman) algorithm relies on the mathematical difficulty of factoring the product of two very large prime numbers. It operates in three main phases:

**Phase 1: Key Generation (Done by the Receiver)**

1. **Select Primes:** Choose two distinct, large prime numbers, **$p$** and **$q$**.
    
2. **Calculate $n$:** Compute the modulus **$n = p \times q$**. (This value is shared as part of the public key).
    
3. **Calculate Euler’s Totient $\phi(n)$:** Compute **$\phi(n) = (p-1)(q-1)$**.
    
4. **Choose Public Exponent $e$:** Select an integer **$e$** such that $1 < e < \phi(n)$, and $e$ is strictly coprime to $\phi(n)$ (meaning their greatest common divisor is 1).
    
5. **Calculate Private Exponent $d$:** Compute **$d$** such that $(d \times e) \pmod{\phi(n)} = 1$. (Essentially, $d$ is the multiplicative inverse of $e$ modulo $\phi(n)$).
    
    - **Public Key:** $(e, n)$
        
    - **Private Key:** $(d, n)$
        

**Phase 2: Encryption (Done by the Sender)**

Given a plaintext message $M$ (where $M < n$):

$$C = M^e \pmod{n}$$

Where $C$ is the resulting ciphertext.

**Phase 3: Decryption (Done by the Receiver)**

Using the private key $d$, the receiver recovers the message:

$$M = C^d \pmod{n}$$

---

### **Part 4: Suitable Example**

Let's trace a simplified version of RSA using very small prime numbers.

**1. Key Generation:**

- Choose primes: $p = 3$, $q = 11$
    
- Calculate $n$: $n = 3 \times 11 = 33$
    
- Calculate $\phi(n)$: $\phi(n) = (3-1) \times (11-1) = 2 \times 10 = 20$
    
- Choose $e$: Let $e = 3$. (Since 3 is between 1 and 20, and the GCD of 3 and 20 is 1, it is a valid choice).
    
- Calculate $d$: We need $(d \times 3) \pmod{20} = 1$.
    
    - Testing values: If $d = 7$, then $(7 \times 3) = 21$. And $21 \pmod{20} = 1$. So, $d = 7$.
        
- **Public Key:** $(3, 33)$
    
- **Private Key:** $(7, 33)$
    

**2. Encryption:**

Let our plaintext message be **$M = 4$**.

- $C = M^e \pmod{n}$
    
- $C = 4^3 \pmod{33}$
    
- $C = 64 \pmod{33}$
    
- **Ciphertext $C = 31$**
    

**3. Decryption:**

The receiver receives $C = 31$ and uses the private key ($d=7$, $n=33$).

- $M = C^d \pmod{n}$
    
- $M = 31^7 \pmod{33}$
    
- $31^7 = 27,512,614,111$
    
- $27,512,614,111 \pmod{33} = \mathbf{4}$
    
- The original message **$M = 4$** is successfully recovered.