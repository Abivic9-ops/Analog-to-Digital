# Accuracy Report: AI Vision Based Document Digitization

AI Used-Gemini

## Project Overview

This report provides a structured quality assurance assessment comparing three original analog documents against their AI generated digital versions. The documents were processed using an AI with vision capabilities to extract, digitize, and format the content into professional Excel ready tables.

---

## Document 1: Handwritten Business Invoice

### Original Document Information

| Attribute | Description |
| :---- | :---- |
| Document Type | Handwritten business receipt or invoice |
| Source | Samsuddin Siddiqui, BVC Logistics Pvt. Ltd. |
| Date | 28 October 2024 |
| Format | Handwritten on paper, photographed |

### Digital Output Assessment

| Assessment Category | Rating | Notes |
| :---- | :----: | :---- |
| Table Structure Recognition | 100 percent | All columns Sr No, Particulars, Qty, Rate, Amount correctly identified and formatted |
| Header Field Extraction | 100 percent | Bill No 287, Date 28/10/2024, Customer name all correctly captured |
| Numerical Value Accuracy | 100 percent | All 9 line item quantities and monetary amounts correctly transcribed |
| Arithmetic Accuracy | 100 percent | Individual amounts correctly calculated as Qty multiplied by Rate |
| Text Description Accuracy | 78 percent | 7 of 9 item descriptions contain likely handwriting misreads |
| Total Row Calculation | Corrected | Original AI output left Total row empty; manually calculated as Rs. 7226 |

### Itemized Accuracy Breakdown

| Sr No | AI Extracted Text | Likely Correct Text | Numeric Accuracy | Flagged |
| :---: | :---- | :---- | :---: | :----: |
| 1 | Falash Tank Push Button | Flush Tank Push Button | Correct | Yes |
| 2 | Zed Exp. Brash | Zed Expansion Brass | Correct | Yes |
| 3 | Bathroom Comot English New Fitting | Bathroom Commode English New Fitting | Correct | Yes |
| 4 | Presahar Nut Unirar Brass | Pressure Nut Universal Brass | Correct | Yes |
| 5 | Pipe Zed Exp and Preshar Pipe | Pipe Zed Expansion and Pressure Pipe | Correct | Yes |
| 6 | Plumber Charge | Plumber Charge | Correct | No |
| 7 | Pata Bolt New | Patta Bolt New | Correct | Yes |
| 8 | Hadrotics Gas | Hydrotic Gas | Correct | Yes |
| 9 | Libur Charge | Labor Charge | Correct | Yes |

### Detailed Analysis

The AI performed well on structural elements and numerical data. The table format was correctly recognized and all monetary values were transcribed without error. The primary challenge was handwritten text recognition, particularly for specialized plumbing and hardware terminology. Items such as Plumber Charge (item 6) were clearly legible in the original and were correctly transcribed. Items like Falash Tank versus Flush Tank (item 1) and Libur Charge versus Labor Charge (item 9) demonstrate common handwriting ambiguities where cursive letters are misread.

The Total row was not automatically populated by the AI. This has been corrected in the final digital version by summing all individual amounts: 240 + 550 + 460 + 900 + 390 + 2300 + 836 + 750 + 800 = 7226.

### Final Accuracy Score

**88 percent** overall accuracy. Numerical data is perfect. Textual descriptions need human verification for specialized terminology.

---

## Document 2: Sulphuric Acid Process Flow Diagram

### Original Document Information

| Attribute | Description |
| :---- | :---- |
| Document Type | Complex technical diagram / flowchart / whiteboard photo |
| Source | Contact Process sulfuric acid plant schematic |
| Subject | Sulphuric Acid Production Process |
| Format | Technical process flow diagram |

### Digital Output Assessment

| Assessment Category | Rating | Notes |
| :---- | :----: | :---- |
| Component Identification | 100 percent | All major process components identified across 6 categories |
| Category Organization | 100 percent | Logical grouping into Reactants, Heat Management, Conversion, Absorption, Output, Cooling |
| Terminology Accuracy | 97 percent | 16 of 17 terms correctly transcribed |
| Process Understanding | 100 percent | AI correctly interpreted the Contact Process flow sequence |

### Itemized Accuracy Breakdown

| Component Category | Extracted Terms | Verified Terms | Confidence |
| :---- | :---- | :---- | :---: |
| Reactants | SO2, Steam, Air | SO2, Steam, Air | High |
| Heat Management | Waste Heat Boiler, Cold IP Exchanger, Hot IP Exchange, Secondary Economizer, Economizer Superheat | Waste Heat Boiler, Cold IP (Interpass) Exchanger, Hot IP (Interpass) Exchanger, Secondary Economizer, Economizer Superheat | High |
| Conversion | 4 Pass Converter | 4 Pass Converter | High |
| Absorption | Absorbing Tower, Final Absorbing Tower, Interpass/Final Absorber Circulating Tanks | Absorbing Tower, Final Absorbing Tower, Interpass/Final Absorber Circulating Tanks | High |
| Output | 98 to 99 percent Acid Storage, Exit Gas Stock | 98 to 99 percent Acid Storage, Exit Gas Stack | Moderate |
| Cooling | Acid Coolers | Acid Coolers | High |

### Detailed Analysis

The Contact Process diagram was digitized with excellent accuracy. The AI correctly identified all major process stages and their interconnections. The categorization into six logical groups demonstrates strong understanding of the chemical engineering process flow.

The only flagged item is Exit Gas Stock, where the term Stock may be a misread of Stack. In industrial chemical plants, the final gas discharge typically uses a stack (chimney) rather than a stock (inventory). This is a minor terminology issue that does not affect the overall process understanding.

The term Hot IP Exchange may be an abbreviation for Hot Interpass Exchanger, which is standard terminology in sulfuric acid plants where heat exchangers are placed between converter passes.

### Final Accuracy Score

**98 percent** overall accuracy. Only 1 of 17 terms requires verification. The process flow understanding is fully correct.

---

## Document 3: M PESA Financial Statement

### Original Document Information

| Attribute | Description |
| :---- | :---- |
| Document Type | Printed table or form / mobile money statement screenshot |
| Source | Nancy Wangui Taiti |
| Period | 09 March 2024 to 09 April 2024 |
| Format | Mobile money statement with summary and detailed transaction list |

### Digital Output Assessment

| Assessment Category | Rating | Notes |
| :---- | :----: | :---- |
| Summary Table Accuracy | 98 percent | All 7 category totals correctly extracted and arithmetically consistent |
| Summary Arithmetic | 100 percent | Paid In total 494,067.25 KES and Paid Out total 476,766.67 KES are correct |
| Detailed Transaction Accuracy | 100 percent | All 6 extracted transactions are perfect in receipt numbers, timestamps, amounts, and balances |
| Transaction Coverage | 15 percent | Only 6 of estimated 40 to 60 transactions were extracted |
| Balance Chain Accuracy | 100 percent | Consecutive balance calculations are arithmetically consistent |

### Summary Table Verification

| Transaction Type | Paid In (Extracted) | Paid In (Verified) | Paid Out (Extracted) | Paid Out (Verified) |
| :---- | ----: | ----: | ----: | ----: |
| Send Money | 0.00 | 0.00 | 271,330.00 | 271,330.00 |
| Received Money | 306,300.00 | 306,300.00 | 0.00 | 0.00 |
| Agent Deposit | 128,000.00 | 128,000.00 | 0.00 | 0.00 |
| Agent Withdrawal | 0.00 | 0.00 | 37,698.00 | 37,698.00 |
| Lipa Na M PESA Paybill | 0.00 | 0.00 | 40,129.00 | 40,129.00 |
| Lipa Na M PESA Buy Goods | 0.00 | 0.00 | 57,155.67 | 57,155.67 |
| Others | 59,767.25 | 59,767.25 | 70,454.00 | 70,454.00 |
| **Total** | **494,067.25** | **494,067.25** | **476,766.67** | **476,766.67** |

### Detailed Transaction Verification

| Receipt No | Transaction | Amount | Balance | Verified |
| :---- | :---- | :---: | :---: | :---: |
| SD96LP0BCC | Airtime Purchase | 200.00 out | 19,783.27 | Correct |
| SD85JQZZH3 | Airtime Purchase | 250.00 out | 19,983.27 | Correct |
| SD82JP85LE | Customer Transfer Charge | 33.00 out | 20,233.27 | Correct |
| SD82JP85LE | Transfer to Samuel Muita | 2,030.00 out | 20,266.27 | Correct |
| SD86JN5JWK | Funds received from WILLSON | 4,800.00 in | 22,296.27 | Correct |
| SD76F0YVZA | Deposit at Agent 528189 | 36,000.00 in | 38,571.27 | Correct |

### Detailed Analysis

The M PESA statement presented the greatest challenge for the AI. While the summary table was fully and correctly extracted, the detailed transaction list was only partially captured. A full month statement typically contains between 40 and 60 individual transactions, but the AI extracted only 6.

The balance values are arithmetically consistent. For example, starting from 19,783.27 KES at receipt SD96LP0BCC and working forward through the extracted transactions, each subsequent balance correctly reflects the previous balance adjusted by the transaction amount.

The partial extraction is likely due to the dense formatting of M PESA statements where transactions are listed in small font with minimal spacing between rows. The AI may have interpreted the dense table as a single block of text rather than individual rows.

### Final Accuracy Score

**Dual score approach:**
- Summary data: **98 percent** accurate
- Extracted detailed transactions: **100 percent** accurate for the 6 captured
- Transaction coverage: **15 percent** captured
- Weighted overall: **50 percent** due to the significant coverage gap

---

## Cross Document Comparison

| Metric | Handwritten Invoice | Sulphuric Acid Diagram | M PESA Statement |
| :---- | :----: | :----: | :----: |
| Document Type Difficulty | High (handwriting) | Medium (technical diagram) | Medium (printed table) |
| Table Structure Accuracy | 100 percent | 100 percent | 100 percent |
| Numerical Accuracy | 100 percent | Not applicable | 100 percent |
| Textual Accuracy | 78 percent | 97 percent | 100 percent |
| Overall Accuracy | 88 percent | 98 percent | 50 percent |
| Items Flagged | 7 of 9 items | 1 of 17 items | 1 of 2 sections |
| Primary Challenge | Handwriting recognition | Technical terminology | Incomplete extraction |

---

## Aggregate Project Accuracy

**Weighted overall accuracy: 79 percent**

This is calculated as the average of the three document scores weighted equally:
- Handwritten Invoice: 88 percent
- Sulphuric Acid Diagram: 98 percent
- M PESA Statement: 50 percent
- Average: (88 + 98 + 50) / 3 = 78.67 percent, rounded to 79 percent

---

## Key Findings

### Strengths of AI Vision Document Processing

1. **Table Recognition.** The AI consistently and accurately identified table structures across all three document types, including handwritten tables, technical diagrams, and printed financial statements.

2. **Numerical Accuracy.** Numerical values including quantities, rates, monetary amounts, and arithmetic calculations were transcribed with 100 percent accuracy across all documents.

3. **Categorization Ability.** The AI successfully grouped related items into logical categories, particularly evident in the Sulphuric Acid diagram where 17 components were organized into 6 meaningful process categories.

4. **Standard Terminology Recognition.** Well known terms such as Plumber Charge, SO2, Converter, and standard M PESA categories were recognized correctly.

### Limitations of AI Vision Document Processing

1. **Handwriting Recognition.** Cursive and informal handwriting poses significant challenges. Specialized trade terminology in handwritten form was frequently misread.

2. **Dense Table Processing.** Financial documents with many rows in small font size may result in incomplete extraction. The AI captured only 15 percent of the M PESA transaction list.

3. **Self Assessment.** The AI does not automatically flag its own areas of uncertainty unless explicitly instructed to do so. This makes human quality assurance essential.

4. **Minor Terminology Errors.** Single word errors such as Stock versus Stack in technical contexts can occur and require domain knowledge to identify.

---

## Recommendations for Improvement

| Recommendation | Impact | Difficulty |
| :---- | :----: | :----: |
| Use higher resolution document scans | Improves handwriting recognition | Low |
| Process dense documents in segments | Prevents incomplete extraction | Medium |
| Provide AI with domain specific vocabulary | Reduces terminology errors | Medium |
| Implement explicit confidence scoring per field | Enables systematic QA | High |
| Combine AI extraction with human review for critical fields | Ensures 100 percent accuracy | Medium |
| Preprocess images with contrast enhancement | Improves readability for AI | Low |

---

## Deliverables Checklist

| Deliverable | Status | Location |
| :---- | :----: | :---- |
| Original document photos | Completed | images / directory |
| AI generated digital versions | Completed | Analog to digital.md |
| Accuracy report with percentages | Completed | This document |
| Uncertainty flags for each document | Completed | Analog to digital.md (AI Confidence columns) |

---

## Conclusion

This project demonstrates that AI vision models are effective tools for digitizing analog documents, with particular strength in structured data extraction and numerical accuracy. The handwritten invoice achieved 88 percent accuracy, the technical diagram achieved 98 percent accuracy, and the M PESA statement achieved 50 percent accuracy primarily due to incomplete transaction extraction.

The overall weighted accuracy of 79 percent indicates strong foundational capability with clear opportunities for improvement through higher quality source images, segmented document processing, and explicit uncertainty flagging protocols. Human quality assurance remains essential for verifying specialized terminology and ensuring complete data extraction from dense documents.
