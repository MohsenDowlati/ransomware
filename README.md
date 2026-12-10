# Ransomware

[![Python](https://img.shields.io/badge/Python-100%25-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Cryptography](https://img.shields.io/badge/Cryptography-Fernet-6C3483?logo=letsencrypt&logoColor=white)](https://cryptography.io/)
[![Stars](https://img.shields.io/github/stars/MohsenDowlati/ransomware?style=social)](https://github.com/MohsenDowlati/ransomware/stargazers)
[![Forks](https://img.shields.io/github/forks/MohsenDowlati/ransomware?style=social)](https://github.com/MohsenDowlati/ransomware/forks)
[![Issues](https://img.shields.io/github/issues/MohsenDowlati/ransomware)](https://github.com/MohsenDowlati/ransomware/issues)

A Python demonstration of file encryption and decryption using the
[`cryptography`](https://cryptography.io/) package and its `Fernet` implementation.

> [!WARNING]
> This repository contains encryption software that can make files unreadable.
> Run it only in an isolated environment against test files you own. **Never** run
> it on a server or in a directory containing irreplaceable data.

## How it works

| Script | Purpose |
| --- | --- |
| [`File/darthVader.py`](File/darthVader.py) | Generates a Fernet key, saves it as `theKey.key`, and encrypts files in the current directory. |
| [`File/obiWanKenobi.py`](File/obiWanKenobi.py) | Loads `theKey.key` and decrypts files encrypted by Darth Vader. |

The scripts process regular files in their working directory while excluding:

- `darthVader.py`
- `obiWanKenobi.py`
- `theKey.key`

## Requirements

- Python 3
- `cryptography`

Install the dependency:

```bash
pip install cryptography
```

## Safe usage

1. Create a separate directory containing disposable test files.
2. Place the scripts inside that directory.
3. Run the encryption script:

   ```bash
   python darthVader.py
   ```

4. Run the decryption script to restore the test files:

   ```bash
   python obiWanKenobi.py
   ```

Keep `theKey.key` secure. Losing it means losing the ability to decrypt the files.

## Security notes

- The key is stored locally in plain form as `theKey.key`.
- The scripts modify every regular file in the current directory except their own
  protected filenames.
- They do not provide safe key recovery, confirmation prompts, backups, or
  user-controlled scope.

## License

No license is currently specified. Check with the repository owner before reuse or redistribution.

## Author

Created by [Mohsen Dowlati](https://github.com/MohsenDowlati).
