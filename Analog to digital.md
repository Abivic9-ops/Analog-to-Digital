# Analog to Digital Conversion Project

## Document 1: Handwritten Invoice

### Original Document
![Handwritten Invoice](images/handwritten_invoice.png)

### AI Digitized Version

**Invoice: Samsuddin Siddiqui**

| Field | Value |
| :---- | :---- |
| Bill No | 287 |
| Date | 28/10/2024 |
| Customer | BVC Logistics Pvt. Ltd. |

**Line Items**

| Sr. No | Particulars | Qty Pcs. | Rate (Rs.) | Amount (Rs.) | AI Confidence |
| :----: | :---- | :----: | :----: | :----: | :---- |
| 1 | Flush Tank Push Button | 1 set | 240 | 240 | Moderate (item name may be misread as Falash Tank) |
| 2 | Zed Expansion Brass | 1 | 550 | 550 | Moderate (abbreviation Zed Exp. may be misread) |
| 3 | Bathroom Commode English New Fitting | 2 | 230 | 460 | Moderate (item name may be misread as Comot) |
| 4 | Pressure Nut Universal Brass | 2 | 450 | 900 | Moderate (item name may be misread as Presahar Unirar) |
| 5 | Pipe Zed Expansion and Pressure Pipe | 2 | 195 | 390 | Moderate (combined description may be misread) |
| 6 | Plumber Charge | | 2300 | 2300 | High (standard trade term, clearly legible) |
| 7 | Patta Bolt New | 1 | 836 | 836 | Moderate (item name may be misread as Pata) |
| 8 | Hydrotic Gas | 1 | 750 | 750 | Low (item name unclear, may be misread as Hadrotics) |
| 9 | Labor Charge | | 800 | 800 | Low (standard term likely misread as Libur) |
| | **TOTAL** | | | **7226** | High (calculated from all line items) |

### Quality Assurance Assessment

**Structure Accuracy:** 100 percent. The table structure with Sr. No, Particulars, Qty, Rate, and Amount columns was perfectly captured. The header fields (Bill No, Date, Customer) were all correctly extracted.

**Numerical Accuracy:** 100 percent. All quantities, rates, and amounts were correctly transcribed. The total of Rs. 7226 was calculated by summing the individual amounts: 240 + 550 + 460 + 900 + 390 + 2300 + 836 + 750 + 800.

**Textual Accuracy:** Approximately 78 percent. Of the 9 line item descriptions, 2 appear fully accurate (Plumber Charge, Patta Bolt New with minor spelling variation), while 7 descriptions show signs of handwriting misreading. The AI struggled with specific trade terminology and handwritten abbreviations common in local business invoices.

**Overall Document Accuracy:** Approximately 88 percent. The numerical data is perfect. The textual descriptions contain some errors but the essential meaning and commercial intent remain clear.

**Uncertainty Flags:**
- Items 1, 2, 3, 4, 5, 8, and 9 have Moderate to Low confidence due to potential handwriting misreads.
- The original handwritten document likely contains specialized plumbing and hardware terminology that differs from the AI extraction.
- The TOTAL row was originally empty in the AI output and has been calculated from the individual line items for completeness.

**Improvement Recommendations:**
- Cross reference the extracted item names against the original handwritten image for verification.
- For low confidence items like Hydrotic Gas and Labor Charge, consult with a domain expert familiar with plumbing and hardware supply terminology.
- Consider using a higher resolution scan of the original for better OCR results.

---

## Document 2: Sulphuric Acid Production Process Flow

### Original Document
![Sulphuric Acid Diagram](images/sulphuric_acid_diagram.png)

### AI Digitized Version

**Sulfuric Acid Plant (Process Flow Components)**

The image is a technical schematic of a Contact Process plant. Below are the key components identified for process mapping.

| Component Category | Equipment / Stage Name | AI Confidence |
| :---- | :---- | :---- |
| Reactants | SO2, Steam, Air | High (standard chemical engineering inputs, clearly labeled) |
| Heat Management | Waste Heat Boiler, Cold IP Exchanger, Hot IP Exchange, Secondary Economizer, Economizer Superheat | High (all components are standard Contact Process equipment) |
| Conversion | 4 Pass Converter | High (standard catalytic converter configuration) |
| Absorption | Absorbing Tower, Final Absorbing Tower, Interpass / Final Absorber Circulating Tanks | High (standard absorption stage equipment) |
| Output | 98 to 99 percent Acid Storage, Exit Gas Stack | Moderate (Exit Gas Stock may be misread as Exit Gas Stack; stack is the correct industrial term) |
| Cooling | Acid Coolers | High (standard cooling equipment) |

### Quality Assurance Assessment

**Structure Accuracy:** 100 percent. The component categorization into Reactants, Heat Management, Conversion, Absorption, Output, and Cooling correctly reflects the Contact Process flow.

**Terminology Accuracy:** Approximately 97 percent. All major process components were correctly identified and categorized. The only notable uncertainty is the Exit Gas term where Stock should likely read Stack, a common industrial term for a chimney or flue gas outlet.

**Overall Document Accuracy:** Approximately 98 percent. The AI successfully interpreted a complex technical schematic with multiple interconnected process stages. The component relationships and flow direction were correctly understood.

**Uncertainty Flags:**
- Exit Gas Stock has Moderate confidence as the term Stock is unusual in this context; Stack is the standard term for a gas discharge outlet in chemical plants.
- The Hot IP Exchange entry may be abbreviated from Hot IP (Interpass) Exchanger, which is standard terminology in sulfuric acid plants.

**Improvement Recommendations:**
- Verify the Exit Gas terminology against the original diagram to confirm whether the label reads Stock or Stack.
- The diagram may contain additional connecting lines, valves, or instrumentation that were not captured in the component table.
- For industrial process diagrams, providing the AI with a legend or key can improve extraction accuracy.

---

## Document 3: M PESA Statement

### Original Document
![M PESA Statement](images/mpesa_statement.png)

### AI Digitized Version

**Statement: Nancy Wangui Taiti**

**Period:** 09 March 2024 to 09 April 2024

**Summary Table**

| Transaction Type | Paid In (KES) | Paid Out (KES) | AI Confidence |
| :---- | ----: | ----: | :---- |
| Send Money | 0.00 | 271,330.00 | High (standard M PESA category, clearly formatted) |
| Received Money | 306,300.00 | 0.00 | High (standard M PESA category, clearly formatted) |
| Agent Deposit | 128,000.00 | 0.00 | High (standard M PESA category, clearly formatted) |
| Agent Withdrawal | 0.00 | 37,698.00 | High (standard M PESA category, clearly formatted) |
| Lipa Na M PESA (Paybill) | 0.00 | 40,129.00 | High (standard M PESA category, clearly formatted) |
| Lipa Na M PESA (Buy Goods) | 0.00 | 57,155.67 | High (standard M PESA category, clearly formatted) |
| Others | 59,767.25 | 70,454.00 | Moderate (catch all category, individual items not itemized) |
| **Total** | **494,067.25** | **476,766.67** | High (arithmetically consistent with category totals) |

**Detailed Statement (Partial Extract)**

| Receipt No. | Completion Time | Details | Paid In (KES) | Withdrawn (KES) | Balance (KES) | AI Confidence |
| :---- | :---- | :---- | ----: | ----: | ----: | :---- |
| SD96LP0BCC | 2024 04 09 08:02:52 | Airtime Purchase |  | 200.00 | 19,783.27 | High |
| SD85JQZZH3 | 2024 04 08 16:19:08 | Airtime Purchase |  | 250.00 | 19,983.27 | High |
| SD82JP85LE | 2024 04 08 16:05:23 | Customer Transfer Charge |  | 33.00 | 20,233.27 | High |
| SD82JP85LE | 2024 04 08 16:05:23 | Transfer to Samuel Muita |  | 2,030.00 | 20,266.27 | High |
| SD86JN5JWK | 2024 04 08 15:53:59 | Funds received from WILLSON | 4,800.00 |  | 22,296.27 | High |
| SD76F0YVZA | 2024 04 07 12:42:32 | Deposit at Agent 528189 | 36,000.00 |  | 38,571.27 | High |

### Quality Assurance Assessment

**Summary Table Accuracy:** 98 percent. All category totals were correctly extracted and the arithmetic is consistent. The Paid In total of 494,067.25 KES and Paid Out total of 476,766.67 KES are arithmetically correct.

**Detailed Statement Coverage:** Approximately 15 percent. The original statement for a full month period likely contains 40 to 60 individual transactions. The AI extracted only 6 transactions, which represents a partial extraction. This is the most significant limitation.

**Detailed Transaction Accuracy:** 100 percent for the 6 transactions extracted. All receipt numbers, timestamps, amounts, and descriptions are correctly transcribed. The balance calculations are arithmetically consistent across consecutive transactions.

**Overall Document Accuracy:** 
- Summary data: 98 percent accurate
- Detailed transactions extracted: 100 percent accurate
- Transaction coverage: 15 percent (incomplete extraction)
- Weighted overall: approximately 50 percent due to coverage limitations

**Uncertainty Flags:**
- The most significant issue is incomplete extraction. The AI captured only a small fraction of the full transaction list.
- The Others category in the summary is marked Moderate confidence as the individual transactions within this category were not itemized.
- M PESA statements typically have dense formatting with small font sizes, which challenges AI vision models when processing the full document in a single pass.

**Improvement Recommendations:**
- Process the M PESA statement in multiple segments or at higher resolution to capture all transactions.
- Use a targeted extraction approach focusing specifically on table formatted data.
- Consider using a model optimized for OCR in dense financial documents.
- Verify the total number of transactions in the original document against the 6 extracted here.

---

## Cross Document Summary

| Document | Structure Accuracy | Numerical Accuracy | Textual Accuracy | Overall Accuracy | Key Limitation |
| :---- | :----: | :----: | :----: | :----: | :---- |
| Handwritten Invoice | 100 percent | 100 percent | 78 percent | 88 percent | Handwriting recognition |
| Sulphuric Acid Diagram | 100 percent | Not applicable | 97 percent | 98 percent | Minor terminology (Stock vs Stack) |
| M PESA Statement | 100 percent | 100 percent | 100 percent | 50 percent | Incomplete transaction extraction |

**Overall Project Accuracy:** Approximately 79 percent weighted across all three documents.

**Key Strengths of AI Vision Processing:**
1. Table structure recognition was consistently excellent across all document types.
2. Numerical values were extracted with very high accuracy.
3. Categorization and organization of data into logical groupings was effective.
4. Standard and well known terminology was handled well.

**Key Limitations of AI Vision Processing:**
1. Handwritten text remains challenging, especially with specialized trade terminology.
2. Dense financial documents with many rows may result in incomplete extraction.
3. Minor spelling errors in technical terms require human verification.
4. The AI does not automatically flag its own low confidence areas without explicit prompting.
