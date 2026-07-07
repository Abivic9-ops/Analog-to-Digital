# Analog to Digital: AI Powered Document Digitization

## Project Summary

This project demonstrates the use of AI vision capabilities to digitize real world analog documents and convert them into structured, professional, Excel ready table formats. Three distinct document types were processed, verified, and assessed for accuracy.

---

## Documents Processed

| Number | Document Type | Original Format | Subject |
| :---: | :---- | :---- | :---- |
| 1 | Handwritten business receipt or invoice | Handwritten on paper, photographed | Invoice No 287 from Samsuddin Siddiqui for BVC Logistics Pvt. Ltd. |
| 2 | Complex diagram, flowchart, or whiteboard photo | Technical process flow diagram | Sulphuric Acid Production using the Contact Process |
| 3 | Printed table or form | Mobile money statement screenshot | M PESA statement for Nancy Wangui Taiti, March April 2024 |

---

## Project Structure

```
Analog to Digital main /
  README.md                          Project documentation and overview
  Analog to digital.md               Digitized document outputs with AI confidence flags and QA analysis
  accuracy_report.md                 Formal quality assurance report with accuracy percentages
  images /
    handwritten_invoice.png          Original photograph of the handwritten invoice
    sulphuric_acid_diagram.png       Original photograph of the Contact Process flow diagram
    mpesa_statement.png              Original screenshot of the M PESA statement
```

---

## Methodology

### Step 1: Document Collection
Three real world analog documents were collected representing different document types: handwritten text, technical diagrams, and printed financial statements.

### Step 2: AI Vision Processing
An AI model with vision capabilities was used to process each document. The AI was tasked with:
- Extracting and digitizing all text content
- Converting information into professional table formats
- Organizing data into logical categories and groupings

### Step 3: Quality Assurance
Each AI generated output was systematically verified against the original document. The verification process included:
- Assessing table structure accuracy (columns, rows, headers)
- Verifying numerical values and arithmetic calculations
- Reviewing textual content for correct transcription
- Identifying items where the AI showed uncertainty
- Calculating accuracy percentages for each document

### Step 4: Accuracy Reporting
A formal accuracy report was produced documenting the performance of the AI across all three document types, including specific items flagged for uncertainty and recommendations for improvement.

---

## Results Summary

| Document | Structure Accuracy | Numerical Accuracy | Textual Accuracy | Overall Accuracy |
| :---- | :----: | :----: | :----: | :----: |
| Handwritten Invoice | 100 percent | 100 percent | 78 percent | 88 percent |
| Sulphuric Acid Diagram | 100 percent | Not applicable | 97 percent | 98 percent |
| M PESA Statement | 100 percent | 100 percent | 100 percent | 50 percent |
| **Weighted Average** | **100 percent** | **100 percent** | **92 percent** | **79 percent** |

---

## Key Findings

### Strengths
- Table structure recognition was consistently excellent across all document types.
- Numerical values including quantities, rates, monetary amounts, and running balances were transcribed with 100 percent accuracy.
- Logical categorization of data into appropriate groupings was effective.
- Standard and well known terminology was handled accurately.

### Limitations
- Handwritten text recognition remains challenging, particularly for specialized trade terminology.
- Dense financial documents with many rows may result in incomplete transaction extraction.
- Minor terminology errors in technical contexts require domain knowledge to identify.
- The AI does not automatically flag its own areas of uncertainty without explicit instructions.

---

## Accuracy Report

A detailed accuracy report is available in `accuracy_report.md` which provides:
- Itemized breakdown of every extracted field for all three documents
- Cross document comparison of AI performance
- Specific uncertainty flags and confidence assessments
- Recommendations for improving AI document processing
- Deliverables checklist confirming all project requirements

---

## Learning Goals

This project addresses the following learning objectives:

1. **Leveraging Multimodal AI for Document Processing.** The project demonstrates practical application of AI vision capabilities to extract, organize, and format information from diverse document types.

2. **Understanding Strengths and Limitations.** The accuracy assessment reveals where AI vision models excel (structured data, numerical values) and where they face challenges (handwriting, dense tables).

3. **Practicing Quality Assurance.** The systematic verification process establishes a methodology for evaluating AI generated outputs against original sources, including uncertainty flagging and accuracy scoring.

---

## Requirements Fulfillment

| Requirement | Status | Evidence |
| :---- | :----: | :---- |
| Collect at least 3 real world analog documents | Completed | handwritten invoice, sulphuric acid diagram, M PESA statement |
| Handwritten business receipt or invoice | Completed | Invoice No 287, Samsuddin Siddiqui |
| Complex diagram, flowchart, or whiteboard photo | Completed | Sulphuric Acid Contact Process flow diagram |
| Printed table or form (e.g., M PESA statement) | Completed | M PESA statement for Nancy Wangui Taiti |
| Use AI with vision capabilities | Completed | AI processed all three documents |
| Extract and digitize text accurately | Completed | Tables generated for all documents |
| Convert into professional Excel ready table format | Completed | Clean markdown tables in Analog to digital.md |
| Identify and flag uncertain items | Completed | AI Confidence column added to all tables |
| Verify each output against original with accuracy percentage | Completed | Detailed accuracy report with percentages per document |

---

## Deliverables

| Deliverable | Location | Description |
| :---- | :---- | :---- |
| Photos of originals | images / directory | Three image files of the original analog documents |
| AI generated digital versions | Analog to digital.md | Digitized tables with AI confidence flags and QA analysis |
| Accuracy report | accuracy_report.md | Comprehensive assessment with accuracy percentages, uncertainty flags, and recommendations |

---

## Conclusion

This project successfully demonstrates the capability of AI vision models to digitize real world analog documents with an overall weighted accuracy of 79 percent. The AI performed exceptionally well on structured data extraction and numerical accuracy while showing room for improvement in handwriting recognition and dense table processing. The systematic quality assurance process established clear accuracy metrics and provided actionable insights for improving AI document digitization workflows.
