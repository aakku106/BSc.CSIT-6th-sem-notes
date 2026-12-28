---
{"dg-publish":true,"permalink":"/6th-sem/e-com/answers/","tags":["exam","e-com","answers"],"noteIcon":"","dg-note-properties":{"Subject":"[[6th_sem/E-commerce|E-commerce]]","Topic":"Important Questions Answers","tags":["exam","e-com","answers"]}}
---


# E-Commerce — Answers to Important Questions

Based on the tier list from the frequency analysis. Unit references link to [[6th_sem/E-Com/Syllabus\|Syllabus]].

## Contents

| Tier | Topics |
|---|---|
| Tier 1 | [[6th_sem/E-Com/Answers#1. Electronic Payment Systems\|Payment]] · [[6th_sem/E-Com/Answers#2. Security Threats and Mechanisms\|Security]] · [[6th_sem/E-Com/Answers#3. Business Models and EDI\|Business Models]] · [[6th_sem/E-Com/Answers#4. Building E-commerce Systems\|Building Systems]] · [[6th_sem/E-Com/Answers#5. Introduction to E-commerce\|Introduction]] |
| Tier 2 | [[6th_sem/E-Com/Answers#6. Digital Marketing\|Digital Marketing]] · [[6th_sem/E-Com/Answers#7. SEO and Recommendation Systems\|SEO & Recommendation]] |
| Tier 3 | [[6th_sem/E-Com/Answers#8. SET Protocol Specifics\|SET]] · [[6th_sem/E-Com/Answers#9. Auctioning\|Auctioning]] · [[6th_sem/E-Com/Answers#10. Virtual Currency\|Virtual Currency]] · [[6th_sem/E-Com/Answers#11. Exchanges vs Industry Consortia\|Exchanges]] · [[6th_sem/E-Com/Answers#12. Omni-channel E-commerce\|Omni-channel]] · [[6th_sem/E-Com/Answers#13. Competitive Advantage\|Competitive Advantage]] · [[6th_sem/E-Com/Answers#14. Legacy Topics\|Legacy]] |

---

# Tier 1 — Most Important

## 1. Electronic Payment Systems

> Unit: [[6th_sem/E-Com/Syllabus#Unit 3. Electronic Payment System (9 Hrs.)\|Unit 3]]  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2076\|2076]], [[6th_sem/E-Com/Old_sets/2078\|2078]] (×2), [[6th_sem/E-Com/Old_sets/2079\|2079]] (×2), [[6th_sem/E-Com/Old_sets/2080\|2080]] (×2), [[6th_sem/E-Com/Old_sets/2081\|2081]] (×2)  
> **Q:** Explain how digital wallet/SET/credit card transactions work; discuss pros & cons.

An **electronic payment system (EPS)** lets buyers pay online without physical cash or paper cheques.

### 1.1 Online Credit Card Transaction

**Parties:** cardholder, merchant, payment gateway, acquiring bank, card network and issuing bank.

1. Customer places an order and enters card details over SSL/TLS.
2. Merchant's site sends the details to the payment gateway.
3. Gateway forwards them to the acquiring bank, then through the card network to the issuing bank.
4. Issuer checks validity, limit and fraud signals, then approves or declines.
5. The response returns and the customer gets a confirmation.
6. **Settlement** later moves money to the merchant's account.

- **Pros:** widely accepted, fast, international, buyer can dispute charges.
- **Cons:** fees, fraud and identity theft, chargeback risk, not everyone has a card.

### 1.2 Digital and Mobile Wallet

Software that stores payment credentials or money. Examples: eSewa, Khalti, Google Pay, Apple Pay.

1. Register and verify identity (KYC).
2. Link a bank account or card, or load money.
3. Select the wallet at checkout or scan a QR code.
4. Authenticate with PIN, password, biometric or OTP.
5. Amount is transferred and both sides get confirmation.

- **Pros:** quick, convenient for small payments, no repeated card entry, cashback.
- **Cons:** needs a phone and usually internet, risk if PIN or phone is compromised, limits.

### 1.3 Online Stored Value System

The customer **prepays** into an online account and spends from that balance, e.g. PayPal balance or prepaid cards.

- **Pros:** exposure can be limited to the balance, good for small payments.
- **Cons:** must load money first, limited acceptance, usually no interest.

### 1.4 E-Check

An electronic paper cheque. The payer fills and **digitally signs** it → sends to payee → payee verifies and deposits → banks clear it.

- **Pros:** cheaper and faster than paper cheques, suits B2B.
- **Cons:** slower than cards, can bounce.

### 1.5 Digital Cash (e-cash)

Electronic tokens with unique serial numbers. The bank debits the account and issues signed tokens → customer pays merchant → bank checks **double spending** and credits the merchant.

- **Pros:** can be anonymous, suits micropayments.
- **Cons:** double-spending risk, loss on device failure, low adoption.

### 1.6 SET (Secure Electronic Transaction)

A protocol by **Visa and Mastercard** for secure card payments.

- **Features:** confidentiality, integrity, cardholder and merchant authentication.
- **Participants:** cardholder, merchant, issuer, acquirer, payment gateway, certificate authority (CA).
- **Steps:** registration → purchase request → payment authorization → payment capture.
- **Pros:** strong security, privacy, mutual authentication, nonrepudiation.
- **Cons:** complex and costly, never widely adopted; SSL/TLS and 3-D Secure are used instead.

---

## 2. Security Threats and Mechanisms

> Unit: [[6th_sem/E-Com/Syllabus#Unit 5. Security in E-Commerce (7 Hrs.)\|Unit 5]]  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2076\|2076]], [[6th_sem/E-Com/Old_sets/2078\|2078]] (×2), [[6th_sem/E-Com/Old_sets/2079\|2079]] (×2), [[6th_sem/E-Com/Old_sets/2080\|2080]] (×2), [[6th_sem/E-Com/Old_sets/2081\|2081]] (×2)  
> **Q:** Define a named threat/mechanism; explain how it secures e-commerce transactions.

### 2.1 Threats

**Malicious code:** software designed to damage systems or steal data.
- **Virus:** attaches to a file and spreads when run.
- **Worm:** spreads by itself across networks.
- **Trojan horse:** looks useful but hides harm.
- **Ransomware:** encrypts data and demands payment.
- **Bot:** gives an attacker remote control.

**Phishing:** fake messages or websites that trick users into giving passwords, OTPs or card details.

**Identity theft:** using someone's personal information without permission.

**Spoofing:** pretending to be a trusted person or system (fake email, IP or website).

**Pharming:** redirecting users to a fake site by poisoning DNS or changing host files, even when the URL is correct.

### 2.2 Cryptography

Converts plaintext into unreadable ciphertext. It provides **confidentiality**.

| Basis | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared key | Public and private pair |
| Speed | Fast | Slow |
| Key sharing | Difficult | Easier |
| Examples | AES, DES | RSA, ECC |

### 2.3 Hash Functions

Converts any data into a fixed-length, one-way digest (e.g. SHA-256). Checks **integrity** and protects stored passwords (with a salt).

### 2.4 Digital Signature

Sender signs the message hash with the **private key**; receiver verifies with the **public key**. Provides authenticity, integrity and nonrepudiation.

### 2.5 SSL (Secure Sockets Layer)

Secures browser–server communication; its modern successor is **TLS**.
1. Browser connects and server sends its certificate.
2. Browser verifies it.
3. Both establish a **session key**.
4. Data is encrypted (HTTPS).

### 2.6 Intrusion Detection System (IDS)

Monitors activity and **alerts** on suspicious behaviour.
- **Types:** network-based, host-based.
- **Methods:** signature-based, anomaly-based.

### 2.7 Access Control

Decides who can access what, after **authentication** confirms identity.
- **Types:** DAC (owner decides), MAC (system policy), RBAC (role-based).
- **Example:** only an admin can change prices.

---

## 3. Business Models and EDI

> Unit: [[6th_sem/E-Com/Syllabus#Unit 2. E-commerce Business Model (8 Hrs.)\|Unit 2]]  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2076\|2076]], [[6th_sem/E-Com/Old_sets/2078\|2078]] (×2), [[6th_sem/E-Com/Old_sets/2079\|2079]] (×2), [[6th_sem/E-Com/Old_sets/2080\|2080]] (×2), [[6th_sem/E-Com/Old_sets/2081\|2081]] (×2)  
> **Q:** Explain a named business model / EDI's role / firm value chain vs value web.

A **business model** is a plan showing how a company creates value and earns profit.

**Elements:** value proposition, revenue model, market opportunity, competitive environment, competitive advantage, market strategy, organizational development, management team.

### 3.1 Revenue Models

| Model | How it earns | Example |
|---|---|---|
| Advertising | Fees from advertisers | YouTube |
| Subscription | Recurring fee | Netflix |
| Transaction fee | Commission | eBay |
| Sales | Selling goods | Daraz (own-sold items) |
| Affiliate | Referral commission | Amazon Associates |

### 3.2 B2C Models

- **E-tailer:** online retail store (Amazon).
- **Community provider:** space to interact (Facebook).
- **Content provider:** news, music, video (Netflix).
- **Portal:** search plus many services (Yahoo).
- **Transaction broker:** processes transactions (online stock trading).
- **Market creator:** brings buyers and sellers together (eBay).
- **Service provider:** sells services online (Google Docs).

### 3.3 B2B Models

**Net marketplaces:**
- **E-distributor:** one supplier serving many businesses (Grainger).
- **E-procurement:** many suppliers for indirect goods (Ariba).
- **Exchange:** independently owned, real-time trading of direct inputs.
- **Industry consortium:** owned by major firms of an industry (Covisint).

**Private industrial networks:** invitation-only, **single-firm** (Walmart) or **industry-wide**.

### 3.4 EDI (Electronic Data Interchange)

Computer-to-computer exchange of business documents in a **standard format** (ANSI X12, EDIFACT).

**Layers:**
1. **Semantic (application):** business application.
2. **Standards translation:** converts to EDI format.
3. **Packing (transport):** email, FTP or HTTP.
4. **Physical network:** internet or value-added network.

- **Role:** less paperwork and errors, faster ordering and payment, lower cost, better supply chain coordination.
- **Limitations:** high setup cost, depends on agreed standards.

### 3.5 Value Chains

**Industry value chain:** suppliers → manufacturers → distributors → retailers → customers.

**Firm value chain:**
- **Primary:** inbound logistics → operations → outbound logistics → marketing and sales → service.
- **Support:** administration, HR, technology, procurement.

**Firm value web:** a network linking a firm's value chain with those of its partners.

| Basis | Firm Value Chain | Firm Value Web |
|---|---|---|
| Scope | Inside one firm | Firm and partners |
| Structure | Linear | Networked |
| Focus | Internal efficiency | Collaboration |
| Technology | ERP, internal systems | Extranets, EDI, internet |

---

## 4. Building E-commerce Systems

> Unit: [[6th_sem/E-Com/Syllabus#Unit 4. Building E-commerce System (5 Hrs.)\|Unit 4]]  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2076\|2076]], [[6th_sem/E-Com/Old_sets/2078\|2078]], [[6th_sem/E-Com/Old_sets/2079\|2079]], [[6th_sem/E-Com/Old_sets/2080\|2080]], [[6th_sem/E-Com/Old_sets/2081\|2081]]  
> **Q:** Explain static vs dynamic catalogs / basic elements of an e-commerce website.

### 4.1 Catalogs

An **electronic catalog** is an organized online listing of products.
- **Static:** written into fixed pages and edited manually.
- **Dynamic:** generated on request from a database.

| Basis | Static | Dynamic |
|---|---|---|
| Data source | Fixed HTML | Database |
| Updating | Manual | Update database once |
| Personalization | No | Yes |
| Search and filter | Limited | Advanced |
| Cost and complexity | Low | Higher |
| Loading | Usually faster | May be slower |
| Suitable for | Few, stable products | Large, changing stock |
| Example | Small craft shop price page | Daraz |

### 4.2 Basic Elements of a Website

1. **Home page:** introduces the store.
2. **Product catalog:** products by category.
3. **Search and navigation:** finds items quickly.
4. **Product page:** images, price, stock, reviews.
5. **User account:** login and order history.
6. **Shopping cart:** add, remove, change quantity.
7. **Checkout:** address and delivery details.
8. **Payment gateway:** card, wallet, bank.
9. **Order tracking:** delivery status.
10. **Customer support:** FAQs, chat, returns.
11. **Security:** SSL/TLS and authentication.

### 4.3 Transaction Processing

Browse → add to cart → checkout → calculate total (tax, shipping) → authorize payment → save order and update inventory → confirm → ship and track.

A transaction should satisfy **ACID**: Atomicity, Consistency, Isolation, Durability.

---

## 5. Introduction to E-commerce

> Unit: [[6th_sem/E-Com/Syllabus#Unit 1. Introduction (4 Hrs.)\|Unit 1]]  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2076\|2076]], [[6th_sem/E-Com/Old_sets/2078\|2078]], [[6th_sem/E-Com/Old_sets/2079\|2079]], [[6th_sem/E-Com/Old_sets/2080\|2080]] (×2), [[6th_sem/E-Com/Old_sets/2081\|2081]] (×2)  
> **Q:** Differentiate two e-commerce types; explain features/properties with example.

**E-commerce** is buying and selling goods, services and information through electronic networks.

### 5.1 Features

| Feature | Meaning | Example |
|---|---|---|
| Ubiquity | Anywhere, anytime | Ordering at midnight |
| Global reach | Crosses borders | AliExpress |
| Universal standards | Common standards | TCP/IP, HTTP |
| Richness | Text, audio, video | Demo videos |
| Interactivity | Two-way communication | Live chat |
| Information density | More, better information | Price comparison |
| Personalization | Fits the user | Recommendations |
| Social technology | Users create content | Reviews |

### 5.2 Pure vs Partial E-commerce

Depends on whether **product, process and delivery** are digital.

| Basis | Pure | Partial |
|---|---|---|
| Digital dimensions | All three | At least one, not all |
| Delivery | Online | Often physical |
| Organization | Pure play | Often click-and-mortar |
| Example | Buying an e-book | Ordering a printed book |

### 5.3 Types

- **B2C:** business to consumer (Daraz).
- **B2B:** business to business (Alibaba).
- **C2C:** consumer to consumer (Hamrobazar).
- **C2B:** consumer to business (freelancing).
- **M-commerce:** through mobile devices.
- **U-commerce:** anywhere, anytime through any connected device.

| Basis | B2C | B2B |
|---|---|---|
| Buyer | Individual | Organization |
| Order size | Small | Large |
| Decision | Quick | Longer, several people |
| Relationship | Often short-term | Long-term |

| Basis | M-commerce | U-commerce |
|---|---|---|
| Device | Phones, tablets | Any connected device |
| Scope | Subset of U-commerce | Broader |
| Action | Mostly user-initiated | Can be automatic |

### 5.4 Electronic Transaction Act (ETA) of Nepal, 2063

**Purpose:** make electronic transactions reliable, secure and legally valid.

- Legal recognition of **electronic records** and **digital signatures**.
- A **Controller** to license and supervise **Certifying Authorities**.
- An **IT Tribunal** to settle disputes.
- Punishment for **cybercrimes** such as unauthorized access, damaging systems, stealing source code and publishing illegal content.

---

# Tier 2 — Important

## 6. Digital Marketing

> Unit: [[6th_sem/E-Com/Syllabus#Unit 6. Digital Marketing (7 Hrs.)\|Unit 6]]  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2078\|2078]] (×2), [[6th_sem/E-Com/Old_sets/2079\|2079]] (×2), [[6th_sem/E-Com/Old_sets/2080\|2080]] (×2), [[6th_sem/E-Com/Old_sets/2081\|2081]] (×2)  
> **Q:** Explain how a named platform/metric is used for marketing.

**Digital marketing** is promoting products through digital channels.

### 6.1 Platforms

**Facebook:**
- **Page:** free business profile.
- **Ads Manager:** targets by location, age, interests, behaviour.
- **Marketplace:** local product listings.
- **Meta Pixel:** tracks conversions and supports retargeting.
- **Insights:** reach and engagement.

**Pinterest:** **Pins** (images with links), **Boards** (grouping), **Rich Pins** (price, availability), **Promoted Pins** (paid ads), **Analytics**.

**X (Twitter):** posts, hashtags, promoted ads, analytics.

**Google AdSense:** publishers show Google ads and earn money; advertisers buy them through **Google Ads**.

### 6.2 Other Types

- **Search engine marketing:** paid keyword ads.
- **Email marketing:** offers to subscribers.
- **Affiliate marketing:** commission for referred sales.
- **Mobile marketing:** SMS, notifications, in-app ads.
- **Local marketing:** nearby customers, e.g. Google Maps.

### 6.3 Metrics

| Metric | Meaning or formula | Use |
|---|---|---|
| Impressions | Times an ad is shown | Exposure |
| CTR | Clicks ÷ impressions × 100 | Ad appeal |
| Conversion rate | Conversions ÷ visitors × 100 | Effectiveness |
| Bounce rate | Single-page visits ÷ total visits × 100 | Page relevance |
| ROI | (Gain − cost) ÷ cost × 100 | Profitability |

**Example:** 10,000 impressions and 200 clicks give CTR = **2%**. If 10 of those visitors buy, conversion rate = **5%**.

### 6.4 Pricing Models

- **CPM:** per 1,000 impressions.
- **CPC:** per click.
- **CPA:** per action (sale or signup).
- **Flat rate:** fixed fee for a period.

---

## 7. SEO and Recommendation Systems

> Unit: [[6th_sem/E-Com/Syllabus#Unit 7. Optimizing E-commerce Systems (5 Hrs.)\|Unit 7]]  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2078\|2078]] (×2), [[6th_sem/E-Com/Old_sets/2079\|2079]] (×2), [[6th_sem/E-Com/Old_sets/2080\|2080]], [[6th_sem/E-Com/Old_sets/2081\|2081]]  
> **Q:** Explain on-page/off-page SEO; differentiate collaborative vs content-based filtering.

### 7.1 SEO

Improving a website to rank higher in **organic** search results.

**Search engine working:** crawling → indexing → ranking.

**On-page SEO** (within the site): keywords, title tags, meta descriptions, headings, clean URLs, image alt text, internal links, speed, mobile-friendliness.

**Off-page SEO** (outside the site): backlinks, social media, guest blogging, influencers, reviews and mentions, directory listings.

| Basis | On-Page | Off-Page |
|---|---|---|
| Location | Inside site | Outside site |
| Control | Full | Limited |
| Focus | Content and structure | Authority and trust |
| Example | Better title tag | Earning a backlink |

**PageRank:** Google's algorithm that scores a page by the number and quality of links to it.

### 7.2 Recommendation Systems

Suggest products a user is likely to want.

- **Collaborative filtering:** uses behaviour of **similar users or items**. *A and B bought a phone and cover; A also bought earphones, so they are suggested to B.*
- **Content-based filtering:** suggests items **similar in features** to what the user liked. *A Python book buyer sees more programming books.*

| Basis | Collaborative | Content-Based |
|---|---|---|
| Data used | Many users' behaviour | Item features, own history |
| Item details | Not needed | Needed |
| New item problem | Severe | Handled by features |
| New user problem | Yes | Yes |
| Variety | Can suggest unexpected items | Similar items |
| Challenge | Sparse data | Good item descriptions |

**Use:** cross-selling, up-selling, saves search time, improves loyalty.

---

# Tier 3 — If Time Remains

## 8. SET Protocol Specifics

> Unit: [[6th_sem/E-Com/Syllabus#Unit 3. Electronic Payment System (9 Hrs.)\|Unit 3]]  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2080\|2080]], [[6th_sem/E-Com/Old_sets/2081\|2081]]  
> **Q:** Describe dual signature operations / payment authorization & capture.

### 8.1 Dual Signature

Links **OI** (Order Information, for merchant) and **PI** (Payment Information, for bank).

1. $PIMD = H(PI)$
2. $OIMD = H(OI)$
3. $POMD = H(PIMD \Vert OIMD)$
4. Sign with the customer's private key:

$$DS = E_{PR_c}(POMD)$$

| Verifier | Receives | Computes | Compares with |
|---|---|---|---|
| Merchant | OI, PIMD, DS | $H(PIMD \Vert H(OI))$ | $D_{PU_c}(DS)$ |
| Bank (gateway) | PI, OIMD, DS | $H(H(PI) \Vert OIMD)$ | $D_{PU_c}(DS)$ |

A match proves the message is authentic and unaltered. The merchant cannot read PI, and the bank does not see OI.

### 8.2 Payment Authorization

1. Merchant sends an authorization request (encrypted PI, DS, OIMD, transaction details, certificates) to the gateway.
2. Gateway decrypts and verifies certificates, dual signature and transaction ID.
3. Gateway requests approval from the issuer through the card network.
4. Issuer checks the card and limit, then approves or declines.
5. Gateway sends a signed, encrypted response and a **capture token**.

### 8.3 Payment Capture

1. Merchant sends a signed capture request with amount, transaction ID and token.
2. Gateway verifies it.
3. Gateway requests fund transfer from the issuer.
4. Funds reach the merchant's account at the **acquirer**.
5. Gateway sends a capture response, kept as proof.

| Basis | Authorization | Capture |
|---|---|---|
| Purpose | Approve payment | Transfer money |
| Timing | At purchase | Later, often at shipping |
| Result | Approval and token | Funds settled |

---

## 9. Auctioning

> Unit: [[6th_sem/E-Com/Syllabus#Unit 3. Electronic Payment System (9 Hrs.)\|Unit 3]]  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2079\|2079]]  
> **Q:** Discuss different types of auctioning.

An **online auction** sets prices through competitive bidding.

- **English:** ascending price; highest bidder wins and pays that bid. *A painting rises from Rs. 1,000 to Rs. 5,000.*
- **Dutch:** descending price; first to accept wins. *Flowers drop from Rs. 500 until accepted at Rs. 350.*
- **Vickrey:** sealed bid; highest bidder wins but pays the **second-highest** bid. *Bids 900, 800, 700: winner pays Rs. 800.*
- **Double:** buyers and sellers bid together; trades occur on matching. *NEPSE.*

| Basis | English | Dutch | Vickrey | Double |
|---|---|---|---|---|
| Price | Rises | Falls | Sealed | Bids and asks match |
| Winner | Highest bidder | First to accept | Highest bidder | Matched pairs |
| Pays | Own bid | Current price | Second-highest | Matched price |

- **Advantages:** wide participation, market pricing, low transaction cost.
- **Disadvantages:** fraud, shill bidding, delivery risk, **winner's curse**.

---

## 10. Virtual Currency

> Unit: [[6th_sem/E-Com/Syllabus#Unit 3. Electronic Payment System (9 Hrs.)\|Unit 3]]  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2080\|2080]]  
> **Q:** Explain how virtual currency works and its usage.

**Virtual currency** is digital money, often not controlled by a central bank.

**Types:** closed (game coins), one-way (app credits), convertible (Bitcoin).

**Working (cryptocurrency):**
1. User creates a wallet with public and private keys.
2. Sender signs a transaction with the private key.
3. It is broadcast to a peer-to-peer network.
4. Nodes verify it and prevent double spending.
5. Valid transactions are grouped into a block.
6. The block is confirmed by consensus (Proof of Work or Stake).
7. It is added to the **blockchain**.
8. Receiver gets the funds.

Closed and one-way currencies usually use the company's central database.

**Usage:** online purchases, money transfer, in-game purchases, rewards, investment.

| Pros | Cons |
|---|---|
| Fast cross-border transfer | Volatile price |
| Can have low fees | Limited acceptance |
| Available 24/7 | Weak legal protection |
| Cryptographic security | Lost key means lost funds |
| No middleman | Fraud and money laundering |

> ⚠️ Cryptocurrency trading, mining and payment are **illegal** in Nepal (Nepal Rastra Bank).

---

## 11. Exchanges vs Industry Consortia

> Unit: [[6th_sem/E-Com/Syllabus#Unit 2. E-commerce Business Model (8 Hrs.)\|Unit 2]]  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2081\|2081]]  
> **Q:** Differentiate the two B2B net marketplace models.

Both are B2B net marketplaces mainly for **direct inputs**.

- **Exchange:** independently owned, open, real-time **spot purchasing** (ChemConnect).
- **Industry consortium:** owned by major firms of an industry, supports **long-term contracts** (Covisint).

| Basis | Exchange | Consortium |
|---|---|---|
| Ownership | Independent third party | Large industry firms |
| Purchasing | Spot | Contractual |
| Participants | Open, many | Selected suppliers |
| Favours | Buyers, via price competition | Owner-buyers |
| Relationship | Short-term | Long-term |
| Revenue | Commission | Transaction and service fees |
| Challenge | Liquidity | Supplier trust, antitrust |

---

## 12. Omni-channel E-commerce

> Unit: [[6th_sem/E-Com/Syllabus#Unit 1. Introduction (4 Hrs.)\|Unit 1]]  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2081\|2081]]  
> **Q:** Explain what omni-channel means with an example.

An approach where **all channels** (website, app, store, social media, call centre) are connected to give one continuous experience.

**Features:** shared customer data, unified inventory, consistent prices and service, seamless switching.

**Example:** a customer sees a jacket in a Facebook ad → adds it to the app cart → pays on the website → picks it up in store → exchanges it at another branch.

| Basis | Multi-channel | Omni-channel |
|---|---|---|
| Channels | Separate | Connected |
| Focus | Product and channel | Customer |
| Data | Separate | Shared |
| Experience | May be inconsistent | Seamless |

- **Benefits:** satisfaction, loyalty, more sales.
- **Challenges:** high cost, complex integration.

---

## 13. Competitive Advantage

> Unit: [[6th_sem/E-Com/Syllabus#Unit 2. E-commerce Business Model (8 Hrs.)\|Unit 2]]  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2080\|2080]]  
> **Q:** Explain how a firm achieves competitive advantage using these dimensions.

A firm has **competitive advantage** when it offers a better product, a lower price, or both.

- **Asymmetry:** one firm has more capital, knowledge, information, technology or power. *Amazon's customer data.*
- **Complementary resources:** assets outside the product needed to sell it, such as marketing, finance, distribution, reputation. *Apple's brand and stores.* A first mover without them can be overtaken by followers.
- **Perfect market:** no advantage or asymmetry, so competition pushes profit down. Real markets are imperfect.
- **Leverage:** using one advantage to gain another. *Amazon moving from books to many products.*

**How to achieve it:** create asymmetry → build complementary resources → differentiate → leverage into new markets.

**Unfair competitive advantage:** based on something others cannot buy or easily copy, such as a strong brand.

---

## 14. Legacy Topics

> Not in the current [[6th_sem/E-Com/Syllabus\|Syllabus]] (2076 only). Low priority.  
> **Asked in:** [[6th_sem/E-Com/Old_sets/2076\|2076]]  

### 14.1 Media Convergence
Merging of **content, computing and communication** on digital platforms: convergence of content, transmission and devices.

### 14.2 I-way (Information Superhighway)
High-speed network carrying data, voice and video.
- Consumer access equipment
- Local on-ramps
- Global information distribution networks

### 14.3 WWW Architecture
Client-server model:

```
Browser → DNS → HTTP/HTTPS request → Web server → Application server → Database
Browser ← HTML/CSS/JavaScript response
```

- **URL:** address of a resource.
- **HTTP:** communication protocol.
- **HTML:** structures pages.

### 14.4 Digital Documents in Corporate Library
Electronic files storing organizational knowledge (reports, manuals, policies).
- **Types:** static and dynamic.
- **Uses:** easy search, sharing, less paper.
- **Challenges:** security, version control, copyright.

---

Related: [[6th_sem/E-Com/Syllabus\|Syllabus]] · [[6th_sem/E-Com/Old_sets/2076\|2076]] · [[6th_sem/E-Com/Old_sets/2078\|2078]] · [[6th_sem/E-Com/Old_sets/2079\|2079]] · [[6th_sem/E-Com/Old_sets/2080\|2080]] · [[6th_sem/E-Com/Old_sets/2081\|2081]]
