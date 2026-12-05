# Diagrams

Mermaid diagrams for the research memo. Each diagram is also kept as a standalone `.mmd` file in `diagrams/` so it can be edited or exported separately.

These are analytical rendering of the notes, not legal conclusions. Dashed links mark unsettled questions or moving status.

## Peta kewenangan. Rezim yang bersinggungan dan titik temu pada aset penyelesaian.
Source: `diagrams/01-perimeter-map.mmd`

```mermaid
flowchart LR
  AKT["Token aset atau komoditas"] --> SCF
  AKT --> AKD
  AKT --> BMKS
  AKT --> BAP
  AKT --> DSN

  subgraph OJK["OJK"]
    SCF["Sukuk SCF, POJK 17/2025"]
    AKD["Aset keuangan digital, POJK 27/2024 jo 23/2025"]
    RPOJK["RPOJK penawaran aset ditokenisasi, belum final"]
    BMKS["BMKS, POJK 15 dan 16/2026, 1 Jan 2027"]
    SCF --> AKD
    AKD -.->|"status bergerak"| RPOJK
    BMKS -.->|"dua fungsi, satu otoritas"| AKD
  end

  subgraph BI["Bank Indonesia"]
    SPB["Sistem pembayaran dan nilai rupiah"]
    RD["Rupiah Digital, hanya diterbitkan BI"]
    SPB --> RD
  end

  subgraph OTHER["Otoritas lain"]
    BAP["Bappebti, PBK, SRG, pasar lelang"]
    DSN["DSN-MUI dan DPS, kesesuaian syariah"]
  end

  SCF -->|"subscribe dengan stablecoin"| SPB
  AKD -->|"pilihan aset penyelesaian"| SPB
```

## Alur studi kasus anonim, dengan pertanyaan terbuka di setiap tahap.
Source: `diagrams/02-case-study-flow.mmd`

```mermaid
flowchart TD
  V1["1 Verify wallet, klaim ERC-3643"] --> V2
  V2["2 Subscribe stablecoin ke escrow kampanye"] --> V3
  V3["3 Invest di sukuk lewat wallet Safe"] --> V4
  V4["4 Terbitkan unit token"] --> V5
  V5["5 Holdings ledger mencatat holding dan valuasi"] --> V6
  V6["6 NAV mencerminkan profit"] --> V7
  V7["7 Redeem pada NAV dalam jendela"]

  Q1["Siapa penerbit klaim identitas?"] -.-> V1
  Q2["Kapan stablecoin berubah fungsi menjadi alat pembayaran?"] -.-> V2
  Q3["Apa bentuk hukum kampanye?"] -.-> V3
  Q4["Apakah token melanggar sifat nontradable aset dasar?"] -.-> V4
  Q5["Siapa atestor dan standar audit data?"] -.-> V5
  Q6["Metodologi valuasi dan auditor independen?"] -.-> V6
  Q7["Sumber likuiditas bila redeem melebihi kas?"] -.-> V7
```

## Aset penyelesaian sebagai titik masuk mandat Bank Indonesia.
Source: `diagrams/03-settlement-mandate.mmd`

```mermaid
flowchart TD
  T["Token aset, perimeter OJK"] --> C{"Media penyelesaian"}
  C --> S["Stablecoin"]
  C --> D["Deposit token"]
  C --> R["Uang bank sentral tertokenisasi"]

  S --> M["Mandat BI, stabilitas sistem pembayaran dan nilai rupiah"]
  D --> M
  R --> M

  S -.->|"alat transaksi, bukan alat pembayaran"| G["Celah hukum, kapan fungsi masuk sistem pembayaran?"]
  G --> Q{"Siapa yang menilai?"}
  Q --> BI["Bank Indonesia"]
  Q --> OJK["OJK"]
  Q --> K["Koordinasi BI dan OJK"]
```

## Empat model token komoditas dan kualifikasi otoritasnya.
Source: `diagrams/04-token-models.mmd`

```mermaid
flowchart TD
  ROOT["Tokenisasi aset nyata"] --> A
  ROOT --> B
  ROOT --> C
  ROOT --> D

  A["A Klaim atas komoditas fisik yang disimpan, misalnya emas"] --> AO["OJK, aset keuangan digital, kustodi dan validasi aset"]
  B["B Unit dalam kontrak pengelolaan dana, misalnya SBN lewat KPD"] --> BO["OJK pasar modal, manajer investasi dan bank kustodian"]
  C["C Klaim atas sukuk SCF"] --> CO["OJK, sifat nontradable dan kendaraan kampanye"]
  D["D Token terkait bursa komoditas atau derivatif"] --> DO1["OJK, BMKS, mulai 1 Jan 2027"]
  D --> DO2["Bappebti, PBK dan SRG"]
  DO1 -.->|"batas belum dipetakan"| AO
```

## Jalur kepercayaan proof of reserve, serta beda verifiabilitas dan validitas.
Source: `diagrams/05-proof-of-reserve.mmd`

```mermaid
flowchart LR
  subgraph OFF["Off-chain, penyedia data yang diandalkan"]
    CORE["Core banking BPRS atau platform mitra"]
    MID["Middleware API"]
  end

  subgraph ON["On-chain publik"]
    ROOT["Anchor contract, Merkle root"]
    GATE["Mint gate, hanya leaf terverifikasi"]
    TOK["Suplai token"]
  end

  CORE --> MID --> ROOT --> GATE --> TOK

  ROOT -.->|"membuktikan integritas setelah diposting"| V["Verifiabilitas"]
  CORE -.->|"harus dinilai keberadaannya"| W["Validitas"]
  V --- W
```

## Garis waktu transisi regulasi sampai tenggat JCLI 2027.
Source: `diagrams/06-timeline.mmd`

```mermaid
timeline
  title Garis waktu regulasi, 2024 sampai 2027
  2024 : Des, BI rampungkan PoC wholesale Rupiah Digital
  2025 : Jan, peralihan Bappebti ke OJK dan BI
       : Jul, POJK 17/2025 berlaku
       : Des, POJK 23/2025 dan tiga model sandbox
  2026 : Jun, target Q3 untuk POJK tokenisasi aset nyata
       : Sep, POJK 15 dan 16/2026 tentang BMKS
       : Nov, target akhir 2026 untuk rancangan POJK penawaran
       : Nov, IOSCO Monitoring Report dan MAS guide
  2027 : Jan, BMKS dijadwalkan beroperasi
       : Feb, tenggat full paper JCLI
       : Mei, konferensi JCLI di Bali
```

## Kepatuhan sebagai kode pada ERC-3643 dan titik akuntabilitas hukum.
Source: `diagrams/07-compliance-as-code.mmd`

```mermaid
flowchart LR
  GOV["Keputusan tata kelola, siapa trusted issuer dan topik klaim apa"] --> TIR["Trusted Issuers Registry"]
  GOV --> CTR["Claim Topics Registry"]
  TIR --> IR["Identity Registry"]
  CTR --> IR
  IR --> IRS["Identity Registry Storage"]
  IRS --> ID["ONCHAINID, klaim terverifikasi"]
  ID --> COMP["Compliance"]
  COMP --> TOK["Token ERC-3643, transfer hanya ke penerima terverifikasi"]
  AG["Peran agent"] -->|"freeze, forced transfer, recovery, perlu konfirmasi teks EIP"| TOK
  TOK --> ACC["Akuntabilitas hukum menempel pada pemegang peran"]
```

