# company-panorama

Enter a company name and automatically generate a structured research report covering multiple dimensions: business registration, capital, operations, equity & financing, legal risks, employer profile, recruitment & salary, marketing & sales, intellectual property, and public sentiment. It integrates with Tianyancha's official CLI (tyc-cli; a one-time `tyc login` authorization is required on first use) and pulls authoritative fields—business registration, equity, financing, risk, qualifications, IP, and more—through the official OpenAPI.

## 🎯 Core Features

Given any company name, it automatically collects and organizes the following dimensions. Full output is enabled by default—no need to select items one by one:

- **Business Registration Basics**: official website, legal representative, registered capital, establishment date, operating status, business scope, registered address
- **Capital & Qualifications**: paid-in capital, unicorn status, gazelle enterprise, high-tech enterprise (strict criteria applied—no baseless inference)
- **Operating Scale**: actual number of social-insurance-covered employees, revenue range, tax credit rating, scale classification
- **Equity & Financing**: shareholder stakes, financing rounds/amounts/investors, listing status
- **Legal Risks**: judicial cases, administrative penalties, dishonesty records, business-operation anomalies (prominently flagged in three tiers—red/orange/green)
- **Affiliated Enterprises**: outbound investments, ultimate-controller penetration analysis
- **Employer Profile (job-seeking scenarios)**: salary, stock options, anonymous employee reviews, overtime culture, headcount trends, open positions, revenue trends, benefits
- **Sales Development (client-visit scenarios)**: advertising behavior, business growth signals, decision-maker identification, competitor benchmarking
- **Intellectual Property & Public Sentiment**: number of patents/trademarks/software copyrights, media coverage and sentiment orientation over the past 90 days

## 📋 Output Formats

- A. Markdown
- B. TXT
- C. HTML
- D. PDF

## ✅ Typical Use Cases

- **Pre-visit sales research**: "I'm going to visit client XX—help me do a background check."
- **General due diligence**: "Give me a full analysis of company XX" / "Help me do a business panorama analysis of company XX."
- **Pre-employment background research**: "I want to join company XX—help me learn about it" / "Is company XX worth joining?"

## ⛳ Data Sources (partial list)

- **Business registration**: Tianyancha, Qichacha, Aiqicha, National Enterprise Credit Information Publicity System
- **Salary/Employer**: BOSS Zhipin, Maimai, Kanzhun, Liepin
- **Financials/Financing**: Cninfo, industry research reports, financing news
- **Intellectual property**: patent databases, Trademark Office
- **Public sentiment**: media coverage, announcements
