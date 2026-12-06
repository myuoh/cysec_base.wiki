# OSINT

The practice of collecting, analyzing and deciding on data that is publicly available — sold or free — and legally accessible. Information comes from the internet and government & public records. Does not involve hacking, spying or stealing restricted data. Relies entirely on data found in the public domain.

## Data Vectors — Where does the information come from?

**The Internet (surface & deep web):**
- Search engines, social media (LinkedIn, X, Instagram, Facebook)
- Discussion boards (Reddit, Hacker News)
- Domain registrations (Whois data)

**Government & public records:**
- Court filings, property records, census data
- FCC licenses, patent databases
- Financial records, annual reports

**Grey literature:**
- Technical reports, whitepapers, conference proceedings
- CS relevance: metadata in PDFs, GitHub commit history

**Mass media:** news broadcasts, print media, radio

## Applications in Cyber Security
- **Red team** – penetration testing
- **Blue team** – defense

## Applications in Other Sectors

**Law Enforcement & Intelligence:**
- Counter-terrorism and tracking criminal networks without needing warrants for private data

**Business Intelligence:**
- Competitive analysis (Mergers & Acquisitions due diligence)
- Supply chain verification

**Journalism:**
- Fact-checking and geolocation of events
- Verifying war zone footage using satellite imagery and landmarks

## How Malicious Actors (Black Hats) Utilize OSINT

**Target Profiling:**
- Using LinkedIn to identify SysAdmins and their tech stack (e.g., "Expert in AWS" implies the company uses AWS)

**Social Engineering:**
- Crafting spear-phishing emails based on hobbies or recent events posted on social media

**Doxing (doc dropping):**
- Aggregating disparate data points to reveal a user's real-world identity and address
- Typically used to intimidate, harass, or endanger a target

## Tools and Techniques

### Advanced Search ("Dorking")

Google Dorks use operators to filter results for specific data types:

```
site:linkedin.com "project manager"   — search only inside a domain
filetype:pdf "confidential"           — find specific file types
intitle:"index of"                    — find unprotected server directories
```

### Tools
- **Accounts by username/email:** Sherlock, Epieos
- **Reverse image search:** Yandex Images, Google Lens, TinEye
- **Image metadata (EXIF):** camera model, time, date, GPS coordinates
- **Whois:** domain registration (owner, registration date)
- **DNSDumpster:** finds (hidden) subdomains
- **Wayback Machine:** deleted or older versions of pages
- **Google Earth:** timeline slider over the years
- **SunCalc:** does the shadow match time and place?

### DNS Records as Intelligence

Published DNS records describe a company's suppliers, not only its addresses:

| Record | Reveals |
|--------|---------|
| MX | Who handles mail: Google, Microsoft, or their own host |
| TXT / SPF | Which senders may use the domain |
| TXT / DMARC | Policy for mail that fails (none, quarantine, reject) |
| NS | Who runs DNS |
| A / AAAA / CNAME | Hosting and SaaS endpoints |

```bash
dig target.is MX
dig target.is TXT
dig +short target.is NS
```

### Certificate Transparency
A publicly-trusted CA must publish every certificate it issues to public logs — so the logs can be searched without sending the target a single packet.

### Documents Carry Metadata
A published file describes how it was made, in fields the author rarely sanitises.

### Technology Stack Fingerprinting
What a site already serves tells you what it runs — before anything is tested.

## OPSEC

The process of protecting individual pieces of data that could be grouped together to give away critical information (like your identity or location).

### Hiding Location and Identity
- **Location:** use a VPN, Tor, or a network that isn't yours
- **Fingerprinting:** screen size, fonts, and user agent identify a device even without cookies
- **Identity:** use a sock puppet — a fake persona (AI photo) — so LinkedIn doesn't alert the target

### Behavioral OPSEC (Human Factors)
- **Avoid cross-contamination:** never log into a personal account (Gmail, Facebook) inside your investigation VM
- **Physical separation:** do not conduct investigations on personal devices
- **Copy/paste discipline:** ensure you don't accidentally paste a personal URL or password into a research window