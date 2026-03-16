# 📚 Crypto++ Wiki — C++ Криптографическая Библиотека

---

## Модуль 1. Контекст и предпосылки

---

### 1. Что такое Crypto++

**Crypto++** (также известна как CryptoPP или libcrypto++) — это бесплатная библиотека с открытым исходным кодом для криптографии на C++, созданная **Wei Dai** в 1995 году. Библиотека распространяется под лицензией **Boost Software License**, что делает её пригодной как для коммерческих, так и для некоммерческих проектов.

- Официальный сайт: https://cryptopp.com  
- GitHub: https://github.com/weidai11/cryptopp

**Что включает библиотека:**
- Симметричное шифрование (AES, ChaCha20, Salsa20, 3DES, Blowfish и др.)
- Асимметричное шифрование (RSA, ElGamal, Rabin)
- Хеш-функции (SHA-1, SHA-256, SHA-3, BLAKE2, MD5 и др.)
- Коды аутентификации сообщений (HMAC, CMAC, Poly1305)
- Аутентифицированное шифрование (AES-GCM, AES-CCM, ChaCha20-Poly1305)
- Цифровые подписи (DSA, ECDSA, Ed25519)
- Протоколы обмена ключами (DH, ECDH)
- Генераторы случайных чисел (OS_GenerateRandomBlock, AutoSeededRandomPool)
- Base64, Base32, шестнадцатеричное кодирование

---

### 2. Когда выбирать Crypto++

| Сценарий | Crypto++ | OpenSSL |
|---|---|---|
| Header-only интеграция | ✅ Да | ❌ Нет |
| Только C++ | ✅ Нативно | ⚠️ C-интерфейс |
| Широкий выбор алгоритмов | ✅ Очень широкий | ✅ Широкий |
| Производительность | ✅ Высокая | ✅ Высокая |
| Обучение / учебные проекты | ✅ Отлично | ⚠️ Сложный API |
| FIPS 140-2 | ❌ | ✅ |

---

### 3. Установка и подключение

**Linux (apt):**
```bash
sudo apt-get install libcrypto++-dev libcrypto++-doc
```

**vcpkg:**
```bash
vcpkg install cryptopp
```

**Сборка из исходников:**
```bash
git clone https://github.com/weidai11/cryptopp.git
cd cryptopp
make
sudo make install
```

**CMakeLists.txt:**
```cmake
find_package(cryptopp REQUIRED)
target_link_libraries(MyProject PRIVATE cryptopp::cryptopp)
```

**Подключение заголовков (базовый набор):**
```cpp
#include <cryptopp/aes.h>
#include <cryptopp/filters.h>
#include <cryptopp/modes.h>
#include <cryptopp/hex.h>
#include <cryptopp/sha.h>
#include <cryptopp/rsa.h>
#include <cryptopp/osrng.h>
```

---

### 4. Архитектурные идеи библиотеки

Crypto++ построена на концепции **пайплайнов (pipeline / filter chains)**. Данные текут через цепочку объектов-фильтров, каждый из которых преобразует данные.
```
Источник → Фильтр1 → Фильтр2 → ... → Приёмник
StringSource → StreamTransformationFilter → StringSink
```

Ключевые базовые классы:

| Класс | Назначение |
|---|---|
| `BufferedTransformation` | Базовый класс всей цепочки |
| `Source` | Источник данных (StringSource, FileSource) |
| `Sink` | Приёмник данных (StringSink, FileSink) |
| `Filter` | Промежуточная обработка |
| `StreamTransformationFilter` | Обёртка для блочных/потоковых шифров |
| `HashFilter` | Обёртка для хеш-функций |
| `SignatureFilter` | Обёртка для подписей |

---

## Модуль 2. Генерация случайных чисел

---

### 5. AutoSeededRandomPool

Это главный ГПСЧ (генератор псевдослучайных чисел) в Crypto++. Он автоматически инициализируется из системных источников энтропии (`/dev/urandom` на Linux, `CryptGenRandom` на Windows).
```cpp
#include <cryptopp/osrng.h>
#include <cryptopp/hex.h>
#include <iostream>

int main() {
    CryptoPP::AutoSeededRandomPool rng;

    // Генерация случайных байт
    CryptoPP::byte key[32];
    rng.GenerateBlock(key, sizeof(key));

    // Вывод в hex
    std::string hexKey;
    CryptoPP::HexEncoder encoder(new CryptoPP::StringSink(hexKey));
    encoder.Put(key, sizeof(key));
    encoder.MessageEnd();

    std::cout << "Random Key: " << hexKey << std::endl;
    return 0;
}
```

**Генерация случайного числа в диапазоне:**
```cpp
CryptoPP::AutoSeededRandomPool rng;
unsigned int n = rng.GenerateWord32(0, 100); // от 0 до 100
std::cout << "Random number: " << n << std::endl;
```

---

## Модуль 3. Хеш-функции

---

### 6. SHA-256

Самая распространённая хеш-функция. Выдаёт 256-битный (32 байта) дайджест.
```cpp
#include <cryptopp/sha.h>
#include <cryptopp/hex.h>
#include <cryptopp/filters.h>
#include <iostream>
#include <string>

int main() {
    std::string message = "Hello, Crypto++!";
    std::string digest;

    CryptoPP::SHA256 hash;
    CryptoPP::StringSource ss(message, true,
        new CryptoPP::HashFilter(hash,
            new CryptoPP::HexEncoder(
                new CryptoPP::StringSink(digest)
            )
        )
    );

    std::cout << "SHA-256: " << digest << std::endl;
    return 0;
}
```

---

### 7. SHA-3 (Keccak)

SHA-3 — стандарт NIST 2015, основан на алгоритме Keccak, принципиально отличается по структуре от SHA-2.
```cpp
#include <cryptopp/sha3.h>
#include <cryptopp/hex.h>
#include <cryptopp/filters.h>
#include <iostream>

int main() {
    std::string message = "Hello, Crypto++!";
    std::string digest;

    CryptoPP::SHA3_256 hash;
    CryptoPP::StringSource ss(message, true,
        new CryptoPP::HashFilter(hash,
            new CryptoPP::HexEncoder(
                new CryptoPP::StringSink(digest)
            )
        )
    );

    std::cout << "SHA3-256: " << digest << std::endl;
    return 0;
}
```

---

### 8. BLAKE2b

Очень быстрая хеш-функция, часто быстрее MD5 при аналогичной безопасности SHA-3.
```cpp
#include <cryptopp/blake2.h>
#include <cryptopp/hex.h>
#include <cryptopp/filters.h>
#include <iostream>

int main() {
    std::string message = "Hello, Crypto++!";
    std::string digest;

    CryptoPP::BLAKE2b hash;
    CryptoPP::StringSource ss(message, true,
        new CryptoPP::HashFilter(hash,
            new CryptoPP::HexEncoder(
                new CryptoPP::StringSink(digest)
            )
        )
    );

    std::cout << "BLAKE2b: " << digest << std::endl;
    return 0;
}
```

---

### 9. Сравнение хеш-функций

| Алгоритм | Размер дайджеста | Скорость | Безопасность | Заголовок |
|---|---|---|---|---|
| MD5 | 128 бит | Очень быстро | ❌ Сломан | `md5.h` |
| SHA-1 | 160 бит | Быстро | ❌ Уязвим | `sha.h` |
| SHA-256 | 256 бит | Средне | ✅ Надёжен | `sha.h` |
| SHA-512 | 512 бит | Быстро на 64-бит | ✅ Надёжен | `sha.h` |
| SHA3-256 | 256 бит | Медленно | ✅ Надёжен | `sha3.h` |
| BLAKE2b | 512 бит | Очень быстро | ✅ Надёжен | `blake2.h` |

---

## Модуль 4. Коды аутентификации (MAC)

---

### 10. HMAC

HMAC (Hash-based Message Authentication Code) — стандартный способ проверить целостность и подлинность сообщения с помощью общего секретного ключа.
```cpp
#include <cryptopp/hmac.h>
#include <cryptopp/sha.h>
#include <cryptopp/hex.h>
#include <cryptopp/filters.h>
#include <iostream>

int main() {
    std::string key     = "secret-key-1234567890123456";
    std::string message = "Authenticate this message";
    std::string mac;

    CryptoPP::HMAC<CryptoPP::SHA256> hmac(
        (CryptoPP::byte*)key.data(), key.size()
    );

    CryptoPP::StringSource ss(message, true,
        new CryptoPP::HashFilter(hmac,
            new CryptoPP::HexEncoder(
                new CryptoPP::StringSink(mac)
            )
        )
    );

    std::cout << "HMAC-SHA256: " << mac << std::endl;
    return 0;
}
```

---

### 11. Poly1305

Poly1305 — одноразовый MAC, используется в паре с ChaCha20. Очень быстр на современных процессорах.
```cpp
#include <cryptopp/poly1305.h>
#include <cryptopp/aes.h>
#include <cryptopp/hex.h>
#include <cryptopp/filters.h>
#include <cryptopp/osrng.h>
#include <iostream>

int main() {
    CryptoPP::AutoSeededRandomPool rng;

    CryptoPP::byte key[32];
    rng.GenerateBlock(key, sizeof(key));

    std::string message = "Message to authenticate";
    std::string mac;

    CryptoPP::Poly1305<CryptoPP::AES> poly(key, sizeof(key));

    CryptoPP::StringSource ss(message, true,
        new CryptoPP::HashFilter(poly,
            new CryptoPP::HexEncoder(
                new CryptoPP::StringSink(mac)
            )
        )
    );

    std::cout << "Poly1305: " << mac << std::endl;
    return 0;
}
```

---

## Модуль 5. Симметричное шифрование

---

### 12. AES-CBC

AES в режиме CBC — наиболее распространённый режим блочного шифрования. Требует случайный IV для каждого сообщения.
```cpp
#include <cryptopp/aes.h>
#include <cryptopp/modes.h>
#include <cryptopp/filters.h>
#include <cryptopp/osrng.h>
#include <cryptopp/hex.h>
#include <iostream>
#include <string>

int main() {
    CryptoPP::AutoSeededRandomPool rng;

    CryptoPP::byte key[CryptoPP::AES::MAX_KEYLENGTH]; // 32 байта
    CryptoPP::byte iv[CryptoPP::AES::BLOCKSIZE];      // 16 байт
    rng.GenerateBlock(key, sizeof(key));
    rng.GenerateBlock(iv,  sizeof(iv));

    std::string plaintext = "Hello, AES-CBC encryption!";
    std::string ciphertext, decrypted;

    // Шифрование
    CryptoPP::CBC_Mode<CryptoPP::AES>::Encryption enc;
    enc.SetKeyWithIV(key, sizeof(key), iv);
    CryptoPP::StringSource ss1(plaintext, true,
        new CryptoPP::StreamTransformationFilter(enc,
            new CryptoPP::StringSink(ciphertext)
        )
    );

    // Дешифрование
    CryptoPP::CBC_Mode<CryptoPP::AES>::Decryption dec;
    dec.SetKeyWithIV(key, sizeof(key), iv);
    CryptoPP::StringSource ss2(ciphertext, true,
        new CryptoPP::StreamTransformationFilter(dec,
            new CryptoPP::StringSink(decrypted)
        )
    );

    std::cout << "Plaintext:  " << plaintext  << std::endl;
    std::cout << "Decrypted:  " << decrypted  << std::endl;
    return 0;
}
```

---

### 13. AES-GCM (рекомендуется)

GCM (Galois/Counter Mode) — **аутентифицированное шифрование**. Одновременно шифрует данные и создаёт тег аутентификации, защищая от подделки шифртекста.
```cpp
#include <cryptopp/aes.h>
#include <cryptopp/gcm.h>
#include <cryptopp/filters.h>
#include <cryptopp/osrng.h>
#include <cryptopp/hex.h>
#include <iostream>
#include <string>

int main() {
    CryptoPP::AutoSeededRandomPool rng;

    CryptoPP::byte key[32];
    CryptoPP::byte iv[12]; // 96-битный nonce (рекомендован для GCM)
    rng.GenerateBlock(key, sizeof(key));
    rng.GenerateBlock(iv,  sizeof(iv));

    std::string plaintext = "Authenticated and encrypted!";
    std::string ciphertext, decrypted;
    const int TAG_SIZE = 16;

    // Шифрование
    try {
        CryptoPP::GCM<CryptoPP::AES>::Encryption enc;
        enc.SetKeyWithIV(key, sizeof(key), iv, sizeof(iv));
        CryptoPP::StringSource ss(plaintext, true,
            new CryptoPP::AuthenticatedEncryptionFilter(enc,
                new CryptoPP::StringSink(ciphertext), false, TAG_SIZE
            )
        );
    } catch (CryptoPP::Exception& e) {
        std::cerr << "Encrypt error: " << e.what() << std::endl;
        return 1;
    }

    // Дешифрование
    try {
        CryptoPP::GCM<CryptoPP::AES>::Decryption dec;
        dec.SetKeyWithIV(key, sizeof(key), iv, sizeof(iv));

        CryptoPP::AuthenticatedDecryptionFilter df(dec,
            new CryptoPP::StringSink(decrypted),
            CryptoPP::AuthenticatedDecryptionFilter::DEFAULT_FLAGS,
            TAG_SIZE
        );
        CryptoPP::StringSource ss(ciphertext, true,
            new CryptoPP::Redirector(df)
        );

        if (df.GetLastResult())
            std::cout << "Decrypted (verified): " << decrypted << std::endl;

    } catch (CryptoPP::HashVerificationFilter::HashVerificationFailed&) {
        std::cerr << "Authentication failed! Data tampered." << std::endl;
        return 1;
    }

    return 0;
}
```

---

### 14. AES-CTR

Режим счётчика (CTR) превращает блочный шифр в потоковый. Не требует выравнивания, параллелизируем.
```cpp
#include <cryptopp/aes.h>
#include <cryptopp/modes.h>
#include <cryptopp/filters.h>
#include <cryptopp/osrng.h>
#include <iostream>

int main() {
    CryptoPP::AutoSeededRandomPool rng;

    CryptoPP::byte key[32], iv[16];
    rng.GenerateBlock(key, sizeof(key));
    rng.GenerateBlock(iv,  sizeof(iv));

    std::string plaintext = "Counter mode encryption example";
    std::string ciphertext, decrypted;

    CryptoPP::CTR_Mode<CryptoPP::AES>::Encryption enc;
    enc.SetKeyWithIV(key, sizeof(key), iv);
    CryptoPP::StringSource(plaintext, true,
        new CryptoPP::StreamTransformationFilter(enc,
            new CryptoPP::StringSink(ciphertext)
        )
    );

    CryptoPP::CTR_Mode<CryptoPP::AES>::Decryption dec;
    dec.SetKeyWithIV(key, sizeof(key), iv);
    CryptoPP::StringSource(ciphertext, true,
        new CryptoPP::StreamTransformationFilter(dec,
            new CryptoPP::StringSink(decrypted)
        )
    );

    std::cout << "Decrypted: " << decrypted << std::endl;
    return 0;
}
```

---

### 15. ChaCha20

ChaCha20 — потоковый шифр Дэниэла Бернштейна. Быстрее AES на устройствах без аппаратного AES-NI.
```cpp
#include <cryptopp/chacha.h>
#include <cryptopp/filters.h>
#include <cryptopp/osrng.h>
#include <iostream>

int main() {
    CryptoPP::AutoSeededRandomPool rng;

    CryptoPP::byte key[32];
    CryptoPP::byte iv[8];
    rng.GenerateBlock(key, sizeof(key));
    rng.GenerateBlock(iv,  sizeof(iv));

    std::string plaintext = "ChaCha20 stream cipher example!";
    std::string ciphertext, decrypted;

    CryptoPP::ChaCha::Encryption enc;
    enc.SetKeyWithIV(key, sizeof(key), iv, sizeof(iv));
    CryptoPP::StringSource(plaintext, true,
        new CryptoPP::StreamTransformationFilter(enc,
            new CryptoPP::StringSink(ciphertext)
        )
    );

    CryptoPP::ChaCha::Decryption dec;
    dec.SetKeyWithIV(key, sizeof(key), iv, sizeof(iv));
    CryptoPP::StringSource(ciphertext, true,
        new CryptoPP::StreamTransformationFilter(dec,
            new CryptoPP::StringSink(decrypted)
        )
    );

    std::cout << "Decrypted: " << decrypted << std::endl;
    return 0;
}
```

---

### 16. Сравнение режимов AES

| Режим | Аутентификация | Параллелизм | Padding | Рекомендация |
|---|---|---|---|---|
| ECB | ❌ | ✅ | Нужен | ❌ Никогда |
| CBC | ❌ | ❌ | Нужен | ⚠️ Только с HMAC |
| CTR | ❌ | ✅ | Не нужен | ⚠️ Только с HMAC |
| GCM | ✅ | ✅ | Не нужен | ✅ Рекомендуется |
| CCM | ✅ | ❌ | Не нужен | ✅ Для малых данных |
| EAX | ✅ | ✅ | Не нужен | ✅ Альтернатива GCM |

---

## Модуль 6. Асимметричное шифрование

---

### 17. RSA — Генерация ключей
```cpp
#include <cryptopp/rsa.h>
#include <cryptopp/osrng.h>
#include <cryptopp/base64.h>
#include <cryptopp/filters.h>
#include <iostream>

int main() {
    CryptoPP::AutoSeededRandomPool rng;

    CryptoPP::RSA::PrivateKey privateKey;
    privateKey.GenerateRandomWithKeySize(rng, 2048);
    CryptoPP::RSA::PublicKey publicKey(privateKey);

    // Приватный ключ → Base64 DER
    std::string privateKeyStr;
    CryptoPP::Base64Encoder privSink(new CryptoPP::StringSink(privateKeyStr));
    privateKey.DEREncodePrivateKey(privSink);
    privSink.MessageEnd();
    std::cout << "Private Key:\n" << privateKeyStr << std::endl;

    // Публичный ключ → Base64 DER
    std::string publicKeyStr;
    CryptoPP::Base64Encoder pubSink(new CryptoPP::StringSink(publicKeyStr));
    publicKey.DEREncodePublicKey(pubSink);
    pubSink.MessageEnd();
    std::cout << "Public Key:\n" << publicKeyStr << std::endl;

    return 0;
}
```

---

### 18. RSA — Шифрование и дешифрование (OAEP)

> ⚠️ **Никогда не используйте PKCS#1 v1.5 для шифрования** — он уязвим к атаке Bleichenbacher.
```cpp
#include <cryptopp/rsa.h>
#include <cryptopp/oaep.h>
#include <cryptopp/sha.h>
#include <cryptopp/osrng.h>
#include <cryptopp/filters.h>
#include <iostream>

int main() {
    CryptoPP::AutoSeededRandomPool rng;

    CryptoPP::RSA::PrivateKey privateKey;
    privateKey.GenerateRandomWithKeySize(rng, 2048);
    CryptoPP::RSA::PublicKey publicKey(privateKey);

    std::string plaintext = "Secret message for RSA!";
    std::string ciphertext, decrypted;

    // Шифрование публичным ключом
    CryptoPP::RSAES_OAEP_SHA_Encryptor enc(publicKey);
    CryptoPP::StringSource ss1(plaintext, true,
        new CryptoPP::PK_EncryptorFilter(rng, enc,
            new CryptoPP::StringSink(ciphertext)
        )
    );

    // Дешифрование приватным ключом
    CryptoPP::RSAES_OAEP_SHA_Decryptor dec(privateKey);
    CryptoPP::StringSource ss2(ciphertext, true,
        new CryptoPP::PK_DecryptorFilter(rng, dec,
            new CryptoPP::StringSink(decrypted)
        )
    );

    std::cout << "Decrypted: " << decrypted << std::endl;
    return 0;
}
```

---

### 19. RSA — Цифровая подпись (PSS)

PSS (Probabilistic Signature Scheme) — рекомендованная схема подписи RSA с рандомизированным salt.
```cpp
#include <cryptopp/rsa.h>
#include <cryptopp/pssr.h>
#include <cryptopp/sha.h>
#include <cryptopp/osrng.h>
#include <cryptopp/filters.h>
#include <iostream>

int main() {
    CryptoPP::AutoSeededRandomPool rng;

    CryptoPP::RSA::PrivateKey privateKey;
    privateKey.GenerateRandomWithKeySize(rng, 2048);
    CryptoPP::RSA::PublicKey publicKey(privateKey);

    std::string message = "Sign this document";
    std::string signature;

    // Подписание
    CryptoPP::RSASS<CryptoPP::PSS, CryptoPP::SHA256>::Signer signer(privateKey);
    CryptoPP::StringSource ss1(message, true,
        new CryptoPP::SignerFilter(rng, signer,
            new CryptoPP::StringSink(signature)
        )
    );

    // Верификация
    bool valid = false;
    CryptoPP::RSASS<CryptoPP::PSS, CryptoPP::SHA256>::Verifier verifier(publicKey);
    CryptoPP::StringSource ss2(message + signature, true,
        new CryptoPP::SignatureVerificationFilter(verifier,
            new CryptoPP::ArraySink((CryptoPP::byte*)&valid, sizeof(valid)),
            CryptoPP::SignatureVerificationFilter::PUT_RESULT |
            CryptoPP::SignatureVerificationFilter::SIGNATURE_AT_END
        )
    );

    std::cout << "Signature " << (valid ? "VALID" : "INVALID") << std::endl;
    return 0;
}
```

---

## Модуль 7. Эллиптические кривые

---

### 20. ECDSA — Генерация ключей и подпись

ECDSA P-256 обеспечивает безопасность уровня RSA-3072 при размере ключа всего 256 бит.
```cpp
#include <cryptopp/eccrypto.h>
#include <cryptopp/osrng.h>
#include <cryptopp/oids.h>
#include <cryptopp/filters.h>
#include <iostream>

int main() {
    CryptoPP::AutoSeededRandomPool rng;

    // Генерация ключей на кривой secp256r1 (P-256, NIST)
    CryptoPP::ECDSA<CryptoPP::ECP, CryptoPP::SHA256>::PrivateKey privateKey;
    privateKey.Initialize(rng, CryptoPP::ASN1::secp256r1());

    CryptoPP::ECDSA<CryptoPP::ECP, CryptoPP::SHA256>::PublicKey publicKey;
    privateKey.MakePublicKey(publicKey);

    if (!privateKey.Validate(rng, 3)) {
        std::cerr << "Key validation failed!" << std::endl;
        return 1;
    }

    std::string message = "ECDSA signature example";
    std::string signature;

    // Подписание
    CryptoPP::ECDSA<CryptoPP::ECP, CryptoPP::SHA256>::Signer signer(privateKey);
    CryptoPP::StringSource ss1(message, true,
        new CryptoPP::SignerFilter(rng, signer,
            new CryptoPP::StringSink(signature)
        )
    );

    // Верификация
    bool valid = false;
    CryptoPP::ECDSA<CryptoPP::ECP, CryptoPP::SHA256>::Verifier verifier(publicKey);
    CryptoPP::StringSource ss2(message + signature, true,
        new CryptoPP::SignatureVerificationFilter(verifier,
            new CryptoPP::ArraySink((CryptoPP::byte*)&valid, sizeof(valid)),
            CryptoPP::SignatureVerificationFilter::PUT_RESULT |
            CryptoPP::SignatureVerificationFilter::SIGNATURE_AT_END
        )
    );

    std::cout << "Signature " << (valid ? "VALID" : "INVALID") << std::endl;
    return 0;
}
```

---

### 21. ECDH — Обмен ключами

ECDH позволяет двум сторонам вычислить общий секрет через незащищённый канал.
```cpp
#include <cryptopp/eccrypto.h>
#include <cryptopp/osrng.h>
#include <cryptopp/oids.h>
#include <cryptopp/hex.h>
#include <iostream>

int main() {
    CryptoPP::AutoSeededRandomPool rng;
    CryptoPP::ECDH<CryptoPP::ECP>::Domain ecdh(CryptoPP::ASN1::secp256r1());

    size_t privLen = ecdh.PrivateKeyLength();
    size_t pubLen  = ecdh.PublicKeyLength();

    // Alice
    CryptoPP::SecByteBlock alicePriv(privLen), alicePub(pubLen);
    ecdh.GenerateKeyPair(rng, alicePriv, alicePub);

    // Bob
    CryptoPP::SecByteBlock bobPriv(privLen), bobPub(pubLen);
    ecdh.GenerateKeyPair(rng, bobPriv, bobPub);

    // Общий секрет
    CryptoPP::SecByteBlock aliceShared(ecdh.AgreedValueLength());
    CryptoPP::SecByteBlock bobShared(ecdh.AgreedValueLength());

    if (!ecdh.Agree(aliceShared, alicePriv, bobPub) ||
        !ecdh.Agree(bobShared,   bobPriv,   alicePub)) {
        std::cerr << "Key agreement failed!" << std::endl;
        return 1;
    }

    std::cout << "Secrets match: " << (aliceShared == bobShared ? "YES" : "NO") << std::endl;
    return 0;
}
```

---

### 22. Поддерживаемые эллиптические кривые

| Кривая | OID | Размер | Применение |
|---|---|---|---|
| secp256r1 (P-256) | `ASN1::secp256r1()` | 256 бит | TLS, общего назначения |
| secp384r1 (P-384) | `ASN1::secp384r1()` | 384 бит | Высокая безопасность |
| secp521r1 (P-521) | `ASN1::secp521r1()` | 521 бит | Максимальная безопасность |
| secp256k1 | `ASN1::secp256k1()` | 256 бит | Bitcoin |
| brainpoolP256r1 | `ASN1::brainpoolP256r1()` | 256 бит | Европейские стандарты |

---

## Модуль 8. Деривация ключей (KDF)

---

### 23. PBKDF2

PBKDF2 — стандарт получения ключа из пароля. Тысячи итераций замедляют брутфорс.
```cpp
#include <cryptopp/pwdbased.h>
#include <cryptopp/sha.h>
#include <cryptopp/hex.h>
#include <cryptopp/osrng.h>
#include <iostream>

int main() {
    CryptoPP::AutoSeededRandomPool rng;

    std::string password = "my-strong-password";

    CryptoPP::byte salt[16];
    rng.GenerateBlock(salt, sizeof(salt));

    CryptoPP::byte derived[32];
    const int ITERATIONS = 100000; // NIST рекомендует >= 10000

    CryptoPP::PKCS5_PBKDF2_HMAC<CryptoPP::SHA256> pbkdf2;
    pbkdf2.DeriveKey(
        derived, sizeof(derived), 0,
        (CryptoPP::byte*)password.data(), password.size(),
        salt, sizeof(salt),
        ITERATIONS
    );

    std::string hexKey;
    CryptoPP::HexEncoder enc(new CryptoPP::StringSink(hexKey));
    enc.Put(derived, sizeof(derived));
    enc.MessageEnd();

    std::cout << "Derived key: " << hexKey << std::endl;
    return 0;
}
```

---

### 24. HKDF

HKDF (RFC 5869) — деривация нескольких ключей из одного общего секрета (например, после ECDH).
```cpp
#include <cryptopp/hkdf.h>
#include <cryptopp/sha.h>
#include <cryptopp/hex.h>
#include <iostream>

int main() {
    std::string ikm  = "input-key-material-from-ecdh";
    std::string salt = "optional-salt-value";
    std::string info = "aes-key-derivation-v1";

    CryptoPP::byte derived[32];

    CryptoPP::HKDF<CryptoPP::SHA256> hkdf;
    hkdf.DeriveKey(
        derived, sizeof(derived),
        (CryptoPP::byte*)ikm.data(),  ikm.size(),
        (CryptoPP::byte*)salt.data(), salt.size(),
        (CryptoPP::byte*)info.data(), info.size()
    );

    std::string hexKey;
    CryptoPP::HexEncoder enc(new CryptoPP::StringSink(hexKey));
    enc.Put(derived, sizeof(derived));
    enc.MessageEnd();

    std::cout << "HKDF key: " << hexKey << std::endl;
    return 0;
}
```

---

## Модуль 9. Кодирование и утилиты

---

### 25. Base64
```cpp
#include <cryptopp/base64.h>
#include <cryptopp/filters.h>
#include <iostream>

int main() {
    std::string data = "Hello, Base64 in Crypto++!";
    std::string encoded, decoded;

    CryptoPP::StringSource ss1(data, true,
        new CryptoPP::Base64Encoder(
            new CryptoPP::StringSink(encoded), false
        )
    );

    CryptoPP::StringSource ss2(encoded, true,
        new CryptoPP::Base64Decoder(
            new CryptoPP::StringSink(decoded)
        )
    );

    std::cout << "Encoded: " << encoded << std::endl;
    std::cout << "Decoded: " << decoded << std::endl;
    return 0;
}
```

---

### 26. HEX-кодирование
```cpp
#include <cryptopp/hex.h>
#include <cryptopp/filters.h>
#include <iostream>

int main() {
    std::string data = "\x01\x02\xAB\xCD\xEF";
    std::string hexStr, decoded;

    CryptoPP::StringSource ss1(data, true,
        new CryptoPP::HexEncoder(new CryptoPP::StringSink(hexStr))
    );

    CryptoPP::StringSource ss2(hexStr, true,
        new CryptoPP::HexDecoder(new CryptoPP::StringSink(decoded))
    );

    std::cout << "HEX: " << hexStr << std::endl;
    return 0;
}
```

---

### 27. SecByteBlock — безопасный буфер

> 💡 Используйте `SecByteBlock` вместо `std::vector<byte>` для ключей — он **обнуляет память** при удалении.
```cpp
#include <cryptopp/secblock.h>
#include <cryptopp/osrng.h>
#include <iostream>

int main() {
    CryptoPP::AutoSeededRandomPool rng;

    CryptoPP::SecByteBlock key(32);
    rng.GenerateBlock(key, key.size());

    // Безопасное сравнение в константное время (защита от timing-атак)
    CryptoPP::SecByteBlock key2(32);
    rng.GenerateBlock(key2, key2.size());

    std::cout << "Keys equal: " << (key == key2 ? "YES" : "NO") << std::endl;
    // При выходе из области видимости память обнуляется автоматически
    return 0;
}
```

---

## Модуль 10. Работа с файлами

---

### 28. Шифрование файла (AES-GCM)
```cpp
#include <cryptopp/aes.h>
#include <cryptopp/gcm.h>
#include <cryptopp/files.h>
#include <cryptopp/osrng.h>
#include <cryptopp/filters.h>
#include <iostream>

void encryptFile(const std::string& in, const std::string& out,
                 const CryptoPP::byte* key, const CryptoPP::byte* iv) {
    CryptoPP::GCM<CryptoPP::AES>::Encryption enc;
    enc.SetKeyWithIV(key, 32, iv, 12);
    CryptoPP::FileSource(in.c_str(), true,
        new CryptoPP::AuthenticatedEncryptionFilter(enc,
            new CryptoPP::FileSink(out.c_str()), false, 16
        )
    );
}

void decryptFile(const std::string& in, const std::string& out,
                 const CryptoPP::byte* key, const CryptoPP::byte* iv) {
    CryptoPP::GCM<CryptoPP::AES>::Decryption dec;
    dec.SetKeyWithIV(key, 32, iv, 12);
    CryptoPP::FileSource(in.c_str(), true,
        new CryptoPP::AuthenticatedDecryptionFilter(dec,
            new CryptoPP::FileSink(out.c_str()),
            CryptoPP::AuthenticatedDecryptionFilter::DEFAULT_FLAGS, 16
        )
    );
}

int main() {
    CryptoPP::AutoSeededRandomPool rng;
    CryptoPP::byte key[32], iv[12];
    rng.GenerateBlock(key, sizeof(key));
    rng.GenerateBlock(iv,  sizeof(iv));

    encryptFile("input.txt", "input.enc", key, iv);
    decryptFile("input.enc", "output.txt", key, iv);

    std::cout << "Done." << std::endl;
    return 0;
}
```

---

### 29. Хеш файла
```cpp
#include <cryptopp/sha.h>
#include <cryptopp/files.h>
#include <cryptopp/hex.h>
#include <cryptopp/filters.h>
#include <iostream>

int main() {
    std::string filename = "document.pdf";
    std::string digest;

    CryptoPP::SHA256 hash;
    CryptoPP::FileSource(filename.c_str(), true,
        new CryptoPP::HashFilter(hash,
            new CryptoPP::HexEncoder(
                new CryptoPP::StringSink(digest)
            )
        )
    );

    std::cout << "SHA-256: " << digest << std::endl;
    return 0;
}
```

---

## Модуль 11. Обработка ошибок

---

### 30. Иерархия исключений
```
std::exception
└── CryptoPP::Exception
    ├── CryptoPP::InvalidArgument         — неверные аргументы (размер ключа, IV)
    ├── CryptoPP::InvalidDataFormat       — неверный формат данных
    ├── CryptoPP::BadState                — неверное состояние объекта
    ├── CryptoPP::BERDecodeError          — ошибка декодирования DER/BER
    └── CryptoPP::HashVerificationFailed  — тег GCM/CCM не совпал (подделка данных!)
```
```cpp
#include <cryptopp/aes.h>
#include <cryptopp/gcm.h>
#include <cryptopp/filters.h>
#include <cryptopp/osrng.h>
#include <iostream>

int main() {
    CryptoPP::AutoSeededRandomPool rng;
    CryptoPP::byte key[32], iv[12];
    rng.GenerateBlock(key, sizeof(key));
    rng.GenerateBlock(iv,  sizeof(iv));

    std::string ciphertext = "tampered-data";
    std::string decrypted;

    try {
        CryptoPP::GCM<CryptoPP::AES>::Decryption dec;
        dec.SetKeyWithIV(key, sizeof(key), iv, sizeof(iv));
        CryptoPP::StringSource ss(ciphertext, true,
            new CryptoPP::AuthenticatedDecryptionFilter(dec,
                new CryptoPP::StringSink(decrypted)
            )
        );
    }
    catch (CryptoPP::HashVerificationFilter::HashVerificationFailed&) {
        // ВАЖНО: данные были подделаны!
        std::cerr << "[SECURITY] Authentication tag mismatch!" << std::endl;
    }
    catch (CryptoPP::InvalidArgument& e) {
        std::cerr << "[ERROR] Invalid argument: " << e.what() << std::endl;
    }
    catch (CryptoPP::Exception& e) {
        std::cerr << "[ERROR] Crypto++: " << e.what() << std::endl;
    }

    return 0;
}
```

---

## Модуль 12. Практическое применение

---

### 31. Задача: Защищённый канал связи

Полный сценарий — двое участников (Alice и Bob) обмениваются зашифрованными сообщениями:

1. **ECDH** — установление общего секрета
2. **HKDF** — деривация ключа шифрования
3. **AES-GCM** — аутентифицированное шифрование сообщений

---

### 32. Схема протокола
```
Alice                                      Bob
  |                                          |
  |<-------- обмен публичными ключами ------>|
  |                                          |
  |-- ECDH(alice_priv, bob_pub) ----------->|
  |<- ECDH(bob_priv, alice_pub) ------------|
  |                                          |
  |-- HKDF(shared_secret) --> enc_key        |
  |                                          |
  |-- AES-GCM(enc_key, plaintext) --------->|
  |                    (verify tag, decrypt) |
```

---

### 33. Реализация класса SecureChannel
```cpp
#include <cryptopp/eccrypto.h>
#include <cryptopp/oids.h>
#include <cryptopp/osrng.h>
#include <cryptopp/hkdf.h>
#include <cryptopp/sha.h>
#include <cryptopp/aes.h>
#include <cryptopp/gcm.h>
#include <cryptopp/filters.h>
#include <iostream>
#include <string>
#include <stdexcept>

class SecureChannel {
public:
    CryptoPP::AutoSeededRandomPool rng;
    CryptoPP::ECDH<CryptoPP::ECP>::Domain ecdh;
    CryptoPP::SecByteBlock privKey, pubKey, encKey;

    SecureChannel()
        : ecdh(CryptoPP::ASN1::secp256r1()),
          privKey(ecdh.PrivateKeyLength()),
          pubKey(ecdh.PublicKeyLength()),
          encKey(32)
    {
        ecdh.GenerateKeyPair(rng, privKey, pubKey);
    }

    const CryptoPP::SecByteBlock& getPublicKey() const { return pubKey; }

    bool establish(const CryptoPP::SecByteBlock& peerPub) {
        CryptoPP::SecByteBlock shared(ecdh.AgreedValueLength());
        if (!ecdh.Agree(shared, privKey, peerPub)) return false;

        const std::string info = "secure-channel-v1";
        CryptoPP::HKDF<CryptoPP::SHA256> hkdf;
        hkdf.DeriveKey(
            encKey, encKey.size(),
            shared.data(), shared.size(),
            nullptr, 0,
            (CryptoPP::byte*)info.data(), info.size()
        );
        return true;
    }

    std::string encrypt(const std::string& plaintext) {
        CryptoPP::byte iv[12];
        rng.GenerateBlock(iv, sizeof(iv));

        std::string body;
        CryptoPP::GCM<CryptoPP::AES>::Encryption enc;
        enc.SetKeyWithIV(encKey.data(), encKey.size(), iv, sizeof(iv));
        CryptoPP::StringSource ss(plaintext, true,
            new CryptoPP::AuthenticatedEncryptionFilter(enc,
                new CryptoPP::StringSink(body), false, 16
            )
        );

        // Prepend IV (12 байт) к шифртексту
        return std::string((char*)iv, sizeof(iv)) + body;
    }

    std::string decrypt(const std::string& ciphertext) {
        if (ciphertext.size() < 12 + 16)
            throw std::runtime_error("Ciphertext too short");

        const CryptoPP::byte* iv = (CryptoPP::byte*)ciphertext.data();
        std::string body = ciphertext.substr(12);
        std::string plaintext;

        CryptoPP::GCM<CryptoPP::AES>::Decryption dec;
        dec.SetKeyWithIV(encKey.data(), encKey.size(), iv, 12);
        CryptoPP::StringSource ss(body, true,
            new CryptoPP::AuthenticatedDecryptionFilter(dec,
                new CryptoPP::StringSink(plaintext),
                CryptoPP::AuthenticatedDecryptionFilter::DEFAULT_FLAGS, 16
            )
        );
        return plaintext;
    }
};

int main() {
    SecureChannel alice, bob;

    alice.establish(bob.getPublicKey());
    bob.establish(alice.getPublicKey());

    std::string msg       = "Hello Bob, this is secret!";
    std::string encrypted = alice.encrypt(msg);
    std::string decrypted = bob.decrypt(encrypted);

    std::cout << "Bob received: " << decrypted << std::endl;
    return 0;
}
```

---

## Модуль 13. Итоговая оценка

---

### 34. Сложности и ограничения

> ⚠️ **IV/Nonce уникальность** — в AES-GCM никогда не используйте один IV дважды с одним ключом. Используйте случайный IV или счётчик.

> ⚠️ **Padding Oracle** — режим CBC уязвим. Всегда предпочитайте GCM или EAX.

> ⚠️ **SecByteBlock** — используйте его вместо `std::string`/`std::vector` для хранения ключей.

> ⚠️ **Исключения** — всегда оборачивайте крипто-код в `try-catch`. `HashVerificationFailed` — это сигнал атаки.

> ⚠️ **RSA** — минимум RSA-2048 до 2030 г. Для новых проектов рекомендуется ECDSA P-256.

---

### 35. Сравнение с альтернативами

| Критерий | Crypto++ | OpenSSL | libsodium | Botan |
|---|---|---|---|---|
| Язык | C++ | C | C | C++ |
| Алгоритмов | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |
| Простота API | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Документация | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Header-only | ✅ | ❌ | ❌ | ❌ |
| Лицензия | Boost | OpenSSL | ISC | BSD |

---

### 36. Рекомендации по алгоритмам

| Задача | ✅ Рекомендуется | ❌ Избегать |
|---|---|---|
| Симметричное шифрование | AES-256-GCM, ChaCha20-Poly1305 | ECB, RC4, 3DES |
| Хеширование | SHA-256, SHA-3, BLAKE2b | MD5, SHA-1 |
| Цифровая подпись | ECDSA P-256, RSA-PSS 3072 | RSA PKCS#1 v1.5 |
| Обмен ключами | ECDH P-256 | DH с малыми группами |
| Пароли → ключи | PBKDF2-SHA256 (≥100k итераций) | MD5(pass), SHA1(pass) |
| Аутентификация сообщений | HMAC-SHA256, AES-GCM тег | CRC32, самодельный MAC |

---

### 37. Справочник заголовков

| Функциональность | Заголовок |
|---|---|
| AES | `<cryptopp/aes.h>` |
| Режимы CBC/CTR | `<cryptopp/modes.h>` |
| Режим GCM | `<cryptopp/gcm.h>` |
| RSA | `<cryptopp/rsa.h>` |
| ECDSA / ECDH | `<cryptopp/eccrypto.h>`, `<cryptopp/oids.h>` |
| SHA-2 | `<cryptopp/sha.h>` |
| SHA-3 | `<cryptopp/sha3.h>` |
| BLAKE2 | `<cryptopp/blake2.h>` |
| HMAC | `<cryptopp/hmac.h>` |
| PBKDF2 | `<cryptopp/pwdbased.h>` |
| HKDF | `<cryptopp/hkdf.h>` |
| ChaCha20 | `<cryptopp/chacha.h>` |
| Poly1305 | `<cryptopp/poly1305.h>` |
| Base64 | `<cryptopp/base64.h>` |
| HEX | `<cryptopp/hex.h>` |
| Файлы | `<cryptopp/files.h>` |
| ГПСЧ | `<cryptopp/osrng.h>` |
| Безопасный буфер | `<cryptopp/secblock.h>` |
| Фильтры / пайплайн | `<cryptopp/filters.h>` |

---

### 38. Полезные ссылки

- **Официальный сайт:** https://cryptopp.com
- **GitHub:** https://github.com/weidai11/cryptopp
- **Официальная Wiki:** https://cryptopp.com/wiki/Main_Page
- **API Reference:** https://cryptopp.com/docs/ref/
- **Примеры кода:** https://cryptopp.com/wiki/Sample_Code

---

> *Crypto++ Wiki | C++ | Составлено на основе официальной документации cryptopp.com*