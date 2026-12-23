# siapUTBK

Static web portal for UTBK SNBT 2027 tryout and drill practice, hosting 1,877 active questions across core subtests (`PU`, `PPU`, `PK`, `LBE`) along with structured study modules.

**Live:** https://stim-blip.github.io/siapUTBK/

## Highlights

- **Client-Side Encryption:** Question banks and study assets are packaged in an `AES-256-GCM` encrypted vault (`vault.enc.json`) and decrypted strictly in the browser via the Web Crypto API.
- **Zero Backend:** Deployed as a pure static site on GitHub Pages with no external database or server runtime.
- **Coverage:** 1,877 curated active questions (Penalaran Umum, Pengetahuan & Pemahaman Umum, Pengetahuan Kuantitatif, Literasi dalam Bahasa Inggris) plus topic summaries.
