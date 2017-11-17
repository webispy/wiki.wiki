### Naming Scheme
    {Protocol}_{Key exchange/agreement}_{Authentication}_WITH_{Block/Stream Ciphers}_{Message Authentication}
#### Key exchange / aggrement
* RSA
* DH: Diffie-Hellman
* ECDH: Elliptic curve Diffie-Hellman
* ECDHE: Elliptic Curve Diffie-Hellman Exchange, Elliptic curve Diffie-Helman (Ephemeral)
* SRP
* PSK
#### Authentication
* RSA
* DSA
* ECDSA
#### Block / Stream Ciphers
* RC4
* Triple DES
* AES(Advanced Encryption Standard)
* IDEA
* DES
* Camellia
* AES_128_CBC(AES block cipher 128 bits key side, Cipher Block Chaining)
#### Message Authentication
* Hash-based MD5
* SHA Hash Function

### Examples
#### MBEDTLS_TLS_ECDH_ANON_WITH_AES_128_CBC_SHA256
* IoTivity Justworks onboarding
* IANA Value: 0xFF00 (IANA assigned after OIC1.1 draft.)
* Protocol: TLS
* ECDH
* ANON
* AES_128_CBC
* SHA256
#### MBEDTLS_TLS_ECDHE_PSK_WITH_AES_128_CBC_SHA256
* ECDHE_PSK Cipher Suites Using SHA-2 Hashes
* IANA Value: 0xC037
* Protocol: TLS
* ECDHE
* PSK
* AES_128_CBC
* SHA256
#### MBEDTLS_TLS_ECDHE_ECDSA_WITH_AES_128_CCM_8
* IANA 0xC0AE
* Protocol: TLS
* ECDHE
* ECDSA
* AES_128_CCM_8

# Reference
* https://en.wikipedia.org/wiki/Cipher_suite
* https://www.ecdhe.com
* https://en.wikipedia.org/wiki/Advanced_Encryption_Standard
* http://www.joshianlindsay.com/index.php?id=169
* https://www.iana.org/assignments/tls-parameters/tls-parameters.xhtml
