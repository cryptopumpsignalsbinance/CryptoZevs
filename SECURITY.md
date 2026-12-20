# Security Policy

## Data & Privacy Principles
- **Public Data Only:** CryptoZevs operates exclusively on public cryptocurrency market APIs (Binance Spot/Futures public endpoints, Alternative.me Fear & Greed Index) and open financial RSS news feeds, with no exchange account linking.
- **Clean Native Networking:** All HTTPS requests are executed through standard Windows `WinHTTP` APIs without bundled third-party network hooks or telemetry beacons.
- **Local Storage Only:** Trade journal entries and daily AI cache files are stored locally under `%LOCALAPPDATA%\CryptoZevs`.

## Verifying Official Releases
Always verify installer integrity before running:
- Official MSI (`CryptoZevs_Setup.msi`) SHA-256: `90697455010d9cbcbc0c47f35a20a69ecab882cfdf31d877057b12f32430c083`
- VirusTotal Scan (`0 / 61` clean): https://www.virustotal.com/gui/file/90697455010d9cbcbc0c47f35a20a69ecab882cfdf31d877057b12f32430c083

## Reporting Security Issues
To report a vulnerability or distribution anomaly, contact `leadzevs@cryptopumpsignalsbinance.com` or open a GitHub issue.
