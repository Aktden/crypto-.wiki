## Модуль 1. Контекст и предпосылки



### 1. Что такое Crypto++

**Crypto++** (также известна как CryptoPP или libcrypto++) — это бесплатная библиотека с открытым исходным кодом для криптографии на C++, созданная **Wei Dai** в 1995 году. Библиотека распространяется под лицензией **Boost Software License**, что делает её пригодной как для коммерческих, так и для некоммерческих проектов.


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


### 2. Когда выбирать Crypto++

| Сценарий | Crypto++ | OpenSSL |
|---|---|---|
| Header-only интеграция |  Да |  Нет |
| Только C++ |  Нативно |  C-интерфейс |
| Широкий выбор алгоритмов |  Очень широкий |  Широкий |
| Производительность |  Высокая |  Высокая |
| Обучение / учебные проекты |  Отлично |  Сложный API |
| FIPS 140-2 | Да | Да |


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


## Модуль 2. Генерация случайных чисел


### 5. AutoSeededRandomPool

Это главный ГПСЧ (генератор псевдослучайных чисел) в Crypto++. Он автоматически инициализируется из системных источников энтропии (`/dev/urandom` на Linux, `CryptGenRandom` на Windows).

<img width="616" height="361" alt="image" src="https://github.com/user-attachments/assets/922fe98d-7412-47f0-b1d4-fd8a8f346289" />

**Генерация случайного числа в диапазоне:**
```cpp
CryptoPP::AutoSeededRandomPool rng;
unsigned int n = rng.GenerateWord32(0, 100); // от 0 до 100
std::cout << "Random number: " << n << std::endl;
```


## Модуль 3. Хеш-функции


### 6. SHA-256

Самая распространённая хеш-функция. Выдаёт 256-битный (32 байта) дайджест.

<img width="522" height="351" alt="image" src="https://github.com/user-attachments/assets/c6072f2c-73b9-4d47-adcd-1e319b23544f" />


### 7. SHA-3 (Keccak)

SHA-3 — стандарт NIST 2015, основан на алгоритме Keccak, принципиально отличается по структуре от SHA-2.

<img width="467" height="336" alt="image" src="https://github.com/user-attachments/assets/65f2e6b9-9a44-4029-940c-c336b18c9151" />



### 8. BLAKE2b

Очень быстрая хеш-функция, часто быстрее MD5 при аналогичной безопасности SHA-3.

<img width="428" height="336" alt="image" src="https://github.com/user-attachments/assets/eafc6f2d-1bfe-407c-8040-76b990cfec50" />


### 9. Сравнение хеш-функций

| Алгоритм | Размер дайджеста | Скорость | Безопасность | Заголовок |
|---|---|---|---|---|
| MD5 | 128 бит | Очень быстро | Сломан | `md5.h` |
| SHA-1 | 160 бит | Быстро |  Уязвим | `sha.h` |
| SHA-256 | 256 бит | Средне |  Надёжен | `sha.h` |
| SHA-512 | 512 бит | Быстро на 64-бит |  Надёжен | `sha.h` |
| SHA3-256 | 256 бит | Медленно |  Надёжен | `sha3.h` |
| BLAKE2b | 512 бит | Очень быстро |  Надёжен | `blake2.h` |


## Модуль 4. Коды аутентификации (MAC)


### 10. HMAC

HMAC (Hash-based Message Authentication Code) — стандартный способ проверить целостность и подлинность сообщения с помощью общего секретного ключа.

<img width="774" height="401" alt="image" src="https://github.com/user-attachments/assets/d624191f-b2a0-4325-b793-7d35a27aac53" />



### 11. Poly1305

Poly1305 — одноразовый MAC, используется в паре с ChaCha20. Очень быстр на современных процессорах.

<img width="708" height="455" alt="image" src="https://github.com/user-attachments/assets/0cdfb83b-6df2-49c0-9823-4a49e04d8f8d" />



## Модуль 5. Симметричное шифрование


### 12. AES-CBC

AES в режиме CBC — наиболее распространённый режим блочного шифрования. Требует случайный IV для каждого сообщения.

<img width="612" height="649" alt="image" src="https://github.com/user-attachments/assets/4b9992f2-7681-466b-9fdd-271037925587" />



### 13. AES-GCM (рекомендуется)

GCM (Galois/Counter Mode) — **аутентифицированное шифрование**. Одновременно шифрует данные и создаёт тег аутентификации, защищая от подделки шифртекста.

<img width="619" height="773" alt="image" src="https://github.com/user-attachments/assets/81becaa9-e14d-4f60-a360-a5beb2066134" />



### 14. AES-CTR

Режим счётчика (CTR) превращает блочный шифр в потоковый. Не требует выравнивания, параллелизируем.

<img width="535" height="585" alt="image" src="https://github.com/user-attachments/assets/f6fe3e6e-7d9f-4636-b979-ba8d68281228" />



### 15. ChaCha20

ChaCha20 — потоковый шифр Дэниэла Бернштейна. Быстрее AES на устройствах без аппаратного AES-NI.

<img width="555" height="554" alt="image" src="https://github.com/user-attachments/assets/a4638ecb-f743-4bd1-b7e2-aa41f83bfa8a" />


### 16. Сравнение режимов AES

| Режим | Аутентификация | Параллелизм | Padding | Рекомендация |
|---|---|---|---|---|
| ECB | ❌ | ✅ | Нужен | ❌ Никогда |
| CBC | ❌ | ❌ | Нужен | ⚠️ Только с HMAC |
| CTR | ❌ | ✅ | Не нужен | ⚠️ Только с HMAC |
| GCM | ✅ | ✅ | Не нужен | ✅ Рекомендуется |
| CCM | ✅ | ❌ | Не нужен | ✅ Для малых данных |
| EAX | ✅ | ✅ | Не нужен | ✅ Альтернатива GCM |


## Модуль 6. Асимметричное шифрование


### 17. RSA — Генерация ключей

<img width="640" height="470" alt="image" src="https://github.com/user-attachments/assets/dcfb4b36-d0d2-4b8b-9ace-2e8599c2c957" />



### 18. RSA — Шифрование и дешифрование (OAEP)

>  **Никогда не используйте PKCS#1 v1.5 для шифрования** — он уязвим к атаке Bleichenbacher.

<img width="667" height="586" alt="image" src="https://github.com/user-attachments/assets/433ed92a-602c-474e-9c45-5194a4f1e10c" />



### 19. RSA — Цифровая подпись (PSS)

PSS (Probabilistic Signature Scheme) — рекомендованная схема подписи RSA с рандомизированным salt.

<img width="763" height="667" alt="image" src="https://github.com/user-attachments/assets/e2a3412e-abcc-4588-96ca-b5f37e8cc72b" />


## Модуль 7. Эллиптические кривые


### 20. ECDSA — Генерация ключей и подпись

ECDSA P-256 обеспечивает безопасность уровня RSA-3072 при размере ключа всего 256 бит.

<img width="789" height="742" alt="image" src="https://github.com/user-attachments/assets/a71b67dd-fdb1-4c4d-a6f9-009f52eb01b3" />



### 21. ECDH — Обмен ключами

ECDH позволяет двум сторонам вычислить общий секрет через незащищённый канал.

<img width="735" height="547" alt="image" src="https://github.com/user-attachments/assets/d0221b15-177d-474e-a24c-ff624aacf644" />



### 22. Поддерживаемые эллиптические кривые

| Кривая | OID | Размер | Применение |
|---|---|---|---|
| secp256r1 (P-256) | `ASN1::secp256r1()` | 256 бит | TLS, общего назначения |
| secp384r1 (P-384) | `ASN1::secp384r1()` | 384 бит | Высокая безопасность |
| secp521r1 (P-521) | `ASN1::secp521r1()` | 521 бит | Максимальная безопасность |
| secp256k1 | `ASN1::secp256k1()` | 256 бит | Bitcoin |
| brainpoolP256r1 | `ASN1::brainpoolP256r1()` | 256 бит | Европейские стандарты |


## Модуль 8. Деривация ключей (KDF)


### 23. PBKDF2

PBKDF2 — стандарт получения ключа из пароля. Тысячи итераций замедляют брутфорс.

<img width="570" height="558" alt="image" src="https://github.com/user-attachments/assets/584bedc9-afe2-4be9-bcc2-37946ed38f7e" />



### 24. HKDF

HKDF (RFC 5869) — деривация нескольких ключей из одного общего секрета (например, после ECDH).

<img width="594" height="444" alt="image" src="https://github.com/user-attachments/assets/039bacc0-f09b-4d44-b4e7-caa9c930e54c" />



## Модуль 9. Кодирование и утилиты


### 25. Base64

<img width="498" height="389" alt="image" src="https://github.com/user-attachments/assets/832593b0-5889-43dd-bc0b-d70e93e1d61d" />



### 26. HEX-кодирование

<img width="601" height="340" alt="image" src="https://github.com/user-attachments/assets/93a04ba5-d69f-4cd9-aeb5-4753cdbbdaef" />



### 27. SecByteBlock — безопасный буфер

> Используйте `SecByteBlock` вместо `std::vector<byte>` для ключей — он **обнуляет память** при удалении.

<img width="627" height="293" alt="image" src="https://github.com/user-attachments/assets/dabd5fe6-11b8-4164-838b-f76bd351c320" />



## Модуль 10. Работа с файлами


### 28. Шифрование файла (AES-GCM)

<img width="634" height="665" alt="image" src="https://github.com/user-attachments/assets/11290ebe-d27e-4839-8620-e5bdd9375522" />



### 29. Хеш файла

<img width="597" height="404" alt="image" src="https://github.com/user-attachments/assets/d1be4210-527f-4307-b7e7-92009b599a82" />



## Модуль 11. Обработка ошибок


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

<img width="605" height="598" alt="image" src="https://github.com/user-attachments/assets/399ba3fd-71cf-416f-acda-58f90fc0ec82" />



## Модуль 12. Практическое применение


### 31. Задача: Защищённый канал связи

Полный сценарий — двое участников (Alice и Bob) обмениваются зашифрованными сообщениями:

1. **ECDH** — установление общего секрета
2. **HKDF** — деривация ключа шифрования
3. **AES-GCM** — аутентифицированное шифрование сообщений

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


### 33. Реализация класса SecureChannel

<img width="735" height="531" alt="image" src="https://github.com/user-attachments/assets/ae1aab74-b680-4d4b-9e3e-d786ce4da24d" />



## Модуль 13. Итоговая оценка


### 34. Сложности и ограничения

>  **IV/Nonce уникальность** — в AES-GCM никогда не используйте один IV дважды с одним ключом. Используйте случайный IV или счётчик.

>  **Padding Oracle** — режим CBC уязвим. Всегда предпочитайте GCM или EAX.

>  **SecByteBlock** — используйте его вместо `std::string`/`std::vector` для хранения ключей.

>  **Исключения** — всегда оборачивайте крипто-код в `try-catch`. `HashVerificationFailed` — это сигнал атаки.

>  **RSA** — минимум RSA-2048 до 2030 г. Для новых проектов рекомендуется ECDSA P-256.


### 35. Сравнение с альтернативами

| Критерий | Crypto++ | OpenSSL | libsodium | Botan |
|---|---|---|---|---|
| Язык | C++ | C | C | C++ |
| Алгоритмов | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ |
| Простота API | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Документация | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Header-only | ✅ | ❌ | ❌ | ❌ |
| Лицензия | Boost | OpenSSL | ISC | BSD |


### 36. Рекомендации по алгоритмам

| Задача | Рекомендуется | Избегать |
|---|---|---|
| Симметричное шифрование | AES-256-GCM, ChaCha20-Poly1305 | ECB, RC4, 3DES |
| Хеширование | SHA-256, SHA-3, BLAKE2b | MD5, SHA-1 |
| Цифровая подпись | ECDSA P-256, RSA-PSS 3072 | RSA PKCS#1 v1.5 |
| Обмен ключами | ECDH P-256 | DH с малыми группами |
| Пароли → ключи | PBKDF2-SHA256 (≥100k итераций) | MD5(pass), SHA1(pass) |
| Аутентификация сообщений | HMAC-SHA256, AES-GCM тег | CRC32, самодельный MAC |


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


### 38. Полезные ссылки

- **Официальный сайт:** https://cryptopp.com
- **GitHub:** https://github.com/weidai11/cryptopp
- **Официальная Wiki:** https://cryptopp.com/wiki/Main_Page
- **API Reference:** https://cryptopp.com/docs/ref/
- **Примеры кода:** https://cryptopp.com/wiki/Sample_Code

