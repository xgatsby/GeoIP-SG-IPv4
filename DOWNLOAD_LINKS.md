# GeoIP + GeoSite Indonesia - Download Links

## 📦 Direct Download URLs (GitHub Raw)

### GeoIP Indonesia (IP-based routing)
```
https://github.com/xgatsby/GeoIP-ID-IPv4/raw/main/output/sing-box/geoip-id-ipv4.srs
```

**Details:**
- Format: Binary (.srs) for sing-box
- Size: 37.29 KB
- Prefixes: 11,044 IP ranges
- Coverage: 20.2M IP addresses
- Sources: 9 databases (AWS, GCP, Azure, Oracle, IP2Location, IPinfo, DB-IP, ipscope, IPverse)
- Validation: 74.92% multi-source agreement

### GeoSite Indonesia (Domain-based routing)
```
https://github.com/xgatsby/GeoIP-ID-IPv4/raw/main/output/sing-box/geosite-indonesia.srs
```

**Details:**
- Format: Binary (.srs) for sing-box
- Size: 1.42 KB
- Domains: 241 entries
- Categories: Banking, E-commerce, Gaming, News, Government, Education, Telco, Streaming, Health, Travel
- Quality: 100% manually verified

---

## 🌐 Browse Files on GitHub

**Output Folder:**
```
https://github.com/xgatsby/GeoIP-ID-IPv4/tree/main/output/sing-box
```

**Available Files:**
- `geoip-id-ipv4.srs` - IP routing ruleset (binary)
- `geoip-id-ipv4.json` - IP routing ruleset (JSON source)
- `geosite-indonesia.srs` - Domain routing ruleset (binary)
- `geosite-indonesia.json` - Domain routing ruleset (JSON source)
- `manifest.json` - Build metadata

---

## 🚀 Usage in sing-box

### Method 1: Remote URL (Auto-download)

```json
{
  "route": {
    "rules": [
      {
        "rule_set": ["geosite-indonesia", "geoip-indonesia"],
        "outbound": "direct"
      }
    ],
    "rule_set": [
      {
        "type": "remote",
        "tag": "geosite-indonesia",
        "format": "binary",
        "url": "https://github.com/xgatsby/GeoIP-ID-IPv4/raw/main/output/sing-box/geosite-indonesia.srs",
        "download_detour": "direct"
      },
      {
        "type": "remote",
        "tag": "geoip-indonesia",
        "format": "binary",
        "url": "https://github.com/xgatsby/GeoIP-ID-IPv4/raw/main/output/sing-box/geoip-id-ipv4.srs",
        "download_detour": "direct"
      }
    ]
  }
}
```

### Method 2: Local File (Manual download)

**Step 1: Download files**
```bash
# Download GeoIP
wget https://github.com/xgatsby/GeoIP-ID-IPv4/raw/main/output/sing-box/geoip-id-ipv4.srs

# Download GeoSite
wget https://github.com/xgatsby/GeoIP-ID-IPv4/raw/main/output/sing-box/geosite-indonesia.srs
```

**Step 2: Configure sing-box**
```json
{
  "route": {
    "rules": [
      {
        "rule_set": ["geosite-indonesia", "geoip-indonesia"],
        "outbound": "direct"
      }
    ],
    "rule_set": [
      {
        "type": "local",
        "tag": "geosite-indonesia",
        "format": "binary",
        "path": "./geosite-indonesia.srs"
      },
      {
        "type": "local",
        "tag": "geoip-indonesia",
        "format": "binary",
        "path": "./geoip-id-ipv4.srs"
      }
    ]
  }
}
```

---

## 📊 Statistics

### GeoIP Coverage
| Metric | Value |
|--------|-------|
| IP Prefixes | 11,044 |
| Total IPs | 20,175,547 (20.2M) |
| Data Sources | 9 (cloud + GeoIP + registry) |
| Corroboration | 74.92% |
| Cloud Providers | AWS Jakarta, GCP Jakarta, Azure Jakarta, Oracle Batam |

### GeoSite Coverage
| Category | Domains |
|----------|---------|
| Banking & Finance | 45+ |
| E-Commerce | 30+ |
| Gaming | 15+ |
| News & Media | 25+ |
| Government (.go.id) | 40+ |
| Education (.ac.id) | 13+ |
| Telco & ISP | 15+ |
| Streaming | 10+ |
| Health | 10+ |
| Travel | 10+ |
| **Total** | **241** |

---

## 🔄 Update Frequency

- **GeoIP:** Can be rebuilt weekly/monthly (automated pipeline available)
- **GeoSite:** Manual updates quarterly (new domains added as needed)

---

## 📚 Documentation

- [GeoSite README](../GEOSITE_README.md) - Domain ruleset usage guide
- [GeoSite Sources](../GEOSITE_ID_SOURCES.md) - Data sources reference
- [Main README](../README.md) - Project overview

---

## 🤝 Contributing

Found missing domains or want to report issues?

1. Open an issue: https://github.com/xgatsby/GeoIP-ID-IPv4/issues
2. Submit PR with updated `data/geosite/sources/indonesia-domains-manual.txt`

---

**Repository:** https://github.com/xgatsby/GeoIP-ID-IPv4  
**Version:** GeoIP v1.3.2 | GeoSite v1.0.0  
**Last Updated:** 2026-12-27
