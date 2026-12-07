<p align="center">
  <img src="assets/banner.svg" alt="Usman Ahmad, Co-Founder and Global CEO of Bilytica" width="100%"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/usmanahmad"><img src="https://img.shields.io/badge/LinkedIn-Usman%20Ahmad-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://bilytica.sa"><img src="https://img.shields.io/badge/Bilytica-bilytica.sa-1a1a2e?style=flat" alt="Bilytica"/></a>
  <a href="https://huggingface.co/usmanbilytica"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-usmanbilytica-FFD21E?style=flat" alt="Hugging Face"/></a>
  <a href="https://www.kaggle.com/usmanahmad"><img src="https://img.shields.io/badge/Kaggle-usmanahmad-20BEFF?style=flat&logo=kaggle&logoColor=white" alt="Kaggle"/></a>
</p>

## About me

I've spent more than 25 years in data: first at Teradata and Accenture, and since then building companies of my own. I co-founded **[Bilytica](https://bilytica.sa)**, a data and AI company based in Riyadh with teams in Saudi Arabia, Australia and Pakistan. We help government and enterprise teams across the GCC get trusted data and put AI to work on it.

My view is simple. Most AI projects in the region don't fail because of the model. They fail because of the data under it: unclear ownership, poor quality, and Arabic that most tools still don't handle well. That's the problem I work on.

## What I work on

- **Data foundations:** data engineering, data governance, quality rules and access control for large public-sector and enterprise estates
- **Arabic-first AI:** asking business data questions in Arabic, Text-to-SQL over messy real-world schemas, and RAG over policy and legal documents
- **Agentic AI in production:** multi-agent decision support with rule engines, audit trails and role-based redaction, built for regulated environments
- **BI and analytics:** turning operational systems into decisions leaders actually use

## Open source

- **[Gulf Text-to-SQL Bench](https://github.com/usmanbilytica/arabic-text-to-sql-bench):** can an LLM turn the same business question into correct SQL when it's asked in English, Modern Standard Arabic or Gulf dialect? 30 questions × 3 variants over a Saudi public-sector database, scored by execution accuracy. Also on [Hugging Face](https://huggingface.co/datasets/usmanbilytica/gulf-text-to-sql-bench), and as a [Kaggle dataset](https://www.kaggle.com/datasets/usmanahmad/gulf-text-to-sql-bench-arabic-and-gulf-dialect) and [Kaggle Benchmarks task](https://www.kaggle.com/benchmarks/tasks/usmanahmad/gulf-text-to-sql). Contributions from Gulf Arabic speakers are welcome.
- **[Awesome GCC Data & AI](https://github.com/usmanbilytica/awesome-gcc-data-ai):** a practical guide to building with data and AI in Saudi Arabia and the Gulf: open data portals, NDMO and PDPL rules, Arabic models, evaluation and tools.
- **[gulf-pii-scanner](https://github.com/usmanbilytica/gulf-pii-scanner):** finds Saudi and UAE personal data (National ID, Iqama, Emirates ID, IBAN, mobile) in your tables with real check-digit validation, the first step of PDPL data classification. No dependencies, masked reports, Arabic-Indic digits supported. Also on GitHub Marketplace as [Gulf PII Guard](https://github.com/marketplace/actions/gulf-pii-guard), a GitHub Action and pre-commit hook that block commits containing real IDs.
- **[qiyas · قياس](https://github.com/usmanbilytica/qiyas):** a metrics engine and report builder that cannot double count. Joining orders to their lines and installment payments silently inflates totals (the fan and chasm traps); on the sample Saudi retailer a typical one-join report shows 1,444 orders instead of 400. qiyas compiles metric definitions into SQL that gets them right, explains what a naive query would have got wrong, and renders reports in English or Arabic, right to left.
- **[arabic-name-match](https://github.com/usmanbilytica/arabic-name-match):** is `محمد بن عبدالله القحطاني` the same person as `MOHAMAD ABDULLA ALQAHTANI`? Matches person names across Arabic and English spellings for KYC, patient matching and master data, while keeping look-alikes such as Mohammed and Mahmoud apart. 99.2% accuracy on a 119-pair labelled benchmark, where fuzzy matching at its best threshold reaches 68.9%.
- **[zatca-qr-lint](https://github.com/usmanbilytica/zatca-qr-lint):** checks Saudi e-invoice (ZATCA / Fatoora) QR codes for the mistakes that make them fail, from Arabic seller names with lengths counted in characters instead of bytes to VAT amounts entered before tax. Scans a whole month of invoices from an ERP export in one command.
- **[gulf-date-dim](https://github.com/usmanbilytica/gulf-date-dim):** the date table every Gulf BI team rebuilds by hand, done once. Umm al-Qura Hijri dates, the weekend that actually applied on each day (Saudi Arabia changed in 2013, the UAE in 2022), Saudi holidays, Ramadan flags and Arabic labels, as CSV, SQL or pandas.

<p align="center">
  <img src="assets/results.png" alt="Gulf Text-to-SQL Bench results: accuracy by model in English, MSA and Gulf dialect" width="100%"/>
</p>

**What the first run showed:** leading models are close to the ceiling overall, but not equally robust. gpt-oss-120b answered every English question correctly and dropped to 76.7% when the same questions were asked in Gulf dialect. If your users write in dialect, test in dialect.

## Contributions

I send fixes, additions and code reviews to privacy, Arabic NLP and Text-to-SQL projects, including [Saudi and UAE ID recognizers for Microsoft Presidio](https://github.com/data-privacy-stack/presidio/pull/2588) a [review of the Saudi VAT number recognizer](https://github.com/data-privacy-stack/presidio/pull/2594) and work toward [Arabic digit support](https://github.com/data-privacy-stack/presidio/issues/2378), and pull requests open on [PyArabic](https://github.com/linuxscout/pyarabic), TII's [Arabic LLM Benchmarks](https://github.com/tiiuae/Arabic-LLM-Benchmarks) list and [Awesome-Text2SQL](https://github.com/eosphoros-ai/Awesome-Text2SQL).

## Products and ventures

| | |
|---|---|
| **Bilytica** | Data, cloud and AI for KSA, GCC and beyond. Products include Idrak (enterprise AI), Sawal (Arabic data queries), Qalumi (tender responses), Miyar (bid evaluation), Burhan (data compliance) and Watheeq (contracts) |
| **Sabeq** | AI help desk, [sabeq.care](https://sabeq.care) |
| **PayPeople** · **Ojoor** | HR and payroll technology |
| **Cloudpital** | Health-tech platform I co-founded |

## Writing and community

- I write the weekly **AI Insights** newsletter on [LinkedIn](https://www.linkedin.com/in/usmanahmad): practical notes on data and AI, with a Gulf lens
- Active on [Hugging Face](https://huggingface.co/usmanbilytica) (Arabic LLMs, evaluation, Text-to-SQL) and [Kaggle](https://www.kaggle.com/usmanahmad)
- Member of data and AI communities in Riyadh, Dubai and the San Francisco Bay Area, including Gulf Minds, Silicon Valley Generative AI and DataTalks.Club
- Interested in Arabic NLP, data quality, open government data and evaluation of LLM systems

## Let's build together

I'm open to collaborating on Arabic language datasets and benchmarks, open data tooling for the region, and anything that makes enterprise AI more trustworthy. The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/usmanahmad).
