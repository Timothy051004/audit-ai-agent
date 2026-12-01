# Audit-AI-Agent
An AI agent built for auditors to extract information from invoices, receipts and audit documents, then cross-check data against audit working papers and flag discrepancies automatically.

##  Problem Statement
Auditors spend massive repetitive time manually extracting figures from PDF vouchers and matching them with working papers. This solution reduces manual work and lowers human error during audit sampling and evidence checking, which is a common pain point in Hong Kong accounting firms and Big Four audit teams.

##  Core Features
1. Extract structured financial data from PDF invoices / supporting documents
2. Compare extracted figures with Excel audit working papers
3. Highlight mismatched amounts, missing records and abnormal items
4. Generate simple audit summary report for auditors

##  Tech Stack
- Python
- Streamlit (Web Demo UI)
- LLM for document information extraction
- pdfplumber for PDF parsing
- Pandas for Excel data processing

##  How to Run
1. Clone this repository
2. Install dependencies: `pip install streamlit pdfplumber pandas openpyxl`
3. Run `streamlit run app.py`
4. Upload audit vouchers and working papers to start checking

##  Demo
2–3 minutes demo video link: [Paste your video link here later]

##  Team
Solo project by Timothy051004
