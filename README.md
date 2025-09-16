# Hizitiv Blockchain

Dieses Repository enthält die Implementierung der Hizitiv Blockchain, die aus zwei Hauptkomponenten besteht:

1. **Private Blockchain**: Eine leistungsstarke, private Blockchain-Implementierung mit erweiterten Sicherheitsfunktionen.
2. **Public Blockchain**: Eine öffentliche Blockchain mit Fokus auf Skalierbarkeit und Interoperabilität durch Sharding.

## Build-Status

| Komponente | Status | Fortschritt |
|------------|--------|-------------|
| Private Blockchain | ✅ Kompiliert | 100% |
| Public Blockchain | ✅ Kompiliert | 70% |
| Dokumentation | ✅ Aktualisiert | 95% |
| Tests | ✅ Bestanden | 100% (Private) / 20% (Public) |

## Projektstruktur

```
hizitiv_blockchain/
├── Cargo.toml (Workspace-Manifest)
├── common/           # Gemeinsam genutzte Komponenten
├── private/          # Private Blockchain-Implementierung
├── public/           # Öffentliche Blockchain mit Sharding
│   ├── src/          # Quellcode
│   ├── docs/         # Dokumentation
│   └── benches/      # Benchmarks
└── docs/             # Allgemeine Dokumentation
```

## Highlights

### Private Blockchain

- **Post-Quantum-Sicherheit**: Implementierung mit XMSS-MT, Kyber und ZK-STARKs
- **HIZIV8 Security Suite**: Umfassendes Sicherheitsframework
- **High-Performance Merkle-Tree**: Optimiert für schnelle Validierung
- **Vollständig implementiert und getestet**

### Public Blockchain

- **Sharding-Architektur**: Horizontale Skalierung durch dynamisches Sharding
- **Adaptive Lastverteilung**: Automatische Anpassung der Ressourcenzuweisung
- **Ed25519-Signaturen**: Schnelle und sichere digitale Signaturen
- **Modularer Aufbau**: Klare Trennung der Komponenten für einfache Erweiterbarkeit
- **Konsensus-Mechanismus**: In Entwicklung

## Abhängigkeiten

- Rust 1.70.0 oder höher
- OpenSSL 1.1.1 oder höher
- Protobuf Compiler (für libp2p)

## Build und Test

```bash
# Build der gesamten Workspace
cargo build

# Build der privaten Blockchain
cd private && cargo build

# Build der öffentlichen Blockchain
cd public && cargo build

# Tests für die private Blockchain
cd private && cargo test

# Tests für die öffentliche Blockchain
cd public && cargo test
```

## Dokumentation

Die ausführliche Dokumentation finden Sie in den jeweiligen Dokumentationsordnern:

- [Private Blockchain Dokumentation](docs/private_blockchain.md)
- [HIZIV8 Sicherheitsframework](docs/hiziv8.md)
- [Öffentliche Blockchain Dokumentation](public/docs/public_blockchain.md)
- [Sharding-Implementierung](public/docs/sharding.md)

## Nächste Schritte

1. **Private Blockchain**: Optimierungen und Performance-Verbesserungen
2. **Public Blockchain**: 
   - Implementierung des Konsensus-Mechanismus
   - Cross-Shard-Transaktionen
   - Erweiterte Tests
3. **Integration**: Brücke zwischen privater und öffentlicher Blockchain

## Lizenz

Dieses Projekt steht unter der MIT oder Apache 2.0 Lizenz, je nach Ihrer Wahl.

## 🚀 Features

- Post-Quantum Kryptographie (XMSS, Kyber, ZK-STARKs)
- Private Blockchain mit adaptiver Blockgröße
- Sichere P2P-Netzwerkkommunikation
- Dynamische Snapshot-Verwaltung
- Parallele Transaktionsverarbeitung

## 📋 Voraussetzungen

- Rust 1.70 oder höher
- OpenSSL 1.1.1 oder höher
- pkg-config
- Git

## 🛠 Installation

1. Rust installieren:
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

2. System-Abhängigkeiten installieren:

Für macOS:
```bash
brew install openssl pkg-config
```

Für Ubuntu/Debian:
```bash
sudo apt-get update
sudo apt-get install pkg-config libssl-dev
```

3. Repository klonen:
```bash
git clone https://github.com/yourusername/hizitiv_prototyp.git
cd hizitiv_prototyp
```

4. Projekt bauen:
```bash
cargo build --release
```

## 🔧 Konfiguration

Die Blockchain kann über Umgebungsvariablen konfiguriert werden:

```bash
export HIZITIV_MAX_BLOCK_SIZE=10000000
export HIZITIV_BLOCK_TIME=10
export HIZITIV_SNAPSHOT_INTERVAL=1000
```

## 🧪 Tests ausführen

```bash
cargo test
cargo test --release  # Für Performance-Tests
```

## 📊 Benchmarks

```bash
cargo bench
```

## 🔐 Sicherheit

- XMSS für Quantencomputer-resistente Signaturen
- Kyber für Post-Quantum-Verschlüsselung
- ZK-STARKs für Zero-Knowledge Proofs
- SHA3-512 für kryptographische Hashes im Merkle-Tree
- SHA3-256 für HKDF und ZK-STARK-Komponenten
- AES-256-GCM für hybride Verschlüsselung mit Kyber

## 📝 Lizenz

MIT License - Siehe LICENSE.md für Details.

## 🤝 Beitragen

1. Fork erstellen
2. Feature Branch erstellen (`git checkout -b feature/AmazingFeature`)
3. Änderungen committen (`git commit -m 'Add some AmazingFeature'`)
4. Branch pushen (`git push origin feature/AmazingFeature`)
5. Pull Request erstellen

## ⚠️ Wichtige Hinweise

- Die Post-Quantum Kryptographie-Bibliotheken sind vollständig implementiert
- Private Blockchain-Implementierung ist abgeschlossen
- Öffentliche Blockchain-Implementierung ist in Bearbeitung
- Nicht für Produktivumgebungen geeignet

## 📞 Support

Bei Fragen oder Problemen bitte ein Issue erstellen. # Opzion_Prototyp
