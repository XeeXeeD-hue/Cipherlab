# CipherLab – Classical Cipher Tool

Responsive web application for the cybersecurity club case study.

## Run
Extract the ZIP and open `index.html` in a modern browser. No backend, installation, external packages, or cryptography libraries are needed. VS Code Live Server is optional.

## Features
- Caesar encryption/decryption with positive and negative shifts, case preservation and punctuation preservation.
- Vigenère encryption/decryption; key accepts letters A–Z only and advances only on letters.
- First-ten-letter transformation tables for both ciphers.
- All 25 Caesar candidate decryptions, common-word clues, and best chi-squared frequency match.
- A–Z frequency bar display and chi-squared guess.
- Responsive desktop/mobile layout and security note.

## Test cases
| Test | Input | Expected |
|---|---|---|
| Caesar encrypt | HELLO, shift 3 | KHOOR |
| Caesar decrypt | KHOOR, shift 3 | HELLO |
| Negative shift | HELLO, shift -3, encrypt | EBIIL |
| Mixed case | Hello, World!, shift 3 | Khoor, Zruog! |
| Vigenère encrypt | ATTACK AT DAWN, key LEMON | LXFOPV EF RNHR |
| Vigenère decrypt | LXFOPV EF RNHR, key LEMON | ATTACK AT DAWN |
| Invalid key | LEMON123 | Validation message |
| Brute force | KHOOR ZRUOG | Shift 3 gives HELLO WORLD |

## Analytical questions
**Q7. Why can JavaScript remainder give a negative result and how did you fix it?** JavaScript `%` keeps the sign of the dividend, so a negative shift can produce a negative remainder. The program uses `((x % 26) + 26) % 26` to normalise the result to 0–25.

**Q8. Why is Vigenère harder to break by frequency analysis than Caesar?** Caesar uses one fixed substitution, so each plaintext letter always maps to the same ciphertext letter. Vigenère changes the shift according to a repeating key, spreading simple letter-frequency patterns. Repeated-key patterns can still be analysed.

**Q9. What does key space mean, and why is a large key space alone not enough?** Key space is the set of all possible keys. A larger key space makes exhaustive guessing harder, but security also depends on algorithm design, implementation, key generation, storage, and resistance to known attacks.

## Security
This is an educational demonstration only. Caesar and Vigenère are historical ciphers and must not be used to protect passwords, financial information, or private communications. The frequency analysis is heuristic and can be unreliable for short or non-English messages.
