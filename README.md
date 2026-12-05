# Email Threat Investigation & Digital Forensics – CoCanDa Scenario

## Project Overview

This project demonstrates a practical email security investigation based on a simulated cyber threat scenario from **Blue Team Labs Online (BTLO)**.

The investigation involved analyzing a suspicious email, examining its headers, identifying email authentication issues, decoding the email content, and investigating multiple attachments to uncover hidden information.

The objective was to understand how a SOC Analyst investigates suspicious emails and identifies potential indicators of phishing, email spoofing, and malicious communication.

## Objectives

- Analyze suspicious email headers.
- Investigate sender and reply-to address mismatches.
- Understand SPF, DKIM, and DMARC authentication results.
- Decode Base64-encoded email content.
- Identify file types using file signatures (magic bytes).
- Investigate suspicious email attachments.
- Extract hidden information from an Excel workbook.
- Document findings in a structured investigation report.

## Tools Used

| Tool | Purpose |
|---|---|
| CyberChef | Base64 decoding and data analysis |
| HxD | Hexadecimal and file signature analysis |
| HexEd.it | Online hexadecimal file inspection |
| Microsoft Excel | Spreadsheet investigation |
| Email Header Analysis | Sender and authentication investigation |
| File Signature Analysis | Identifying actual file formats |

## Investigation Scenario

CoCanDa is a fictional planet experiencing a series of citizen abductions.

An individual claiming to be responsible sends an email to a military representative. The sender claims to have abducted several citizens, including the President's daughter, and demands a ransom.

The email contains an attachment with clues that must be investigated to discover the sender's intended location.

The email also contains the following instruction:

**"Don't Trust Your Eyes."**

This suggests that the attachments may contain information that is not immediately visible.

---

# Investigation Process

## 1. Email Header Analysis

I started by examining the email headers to understand the sender information, delivery path, and authentication results.

### Important Findings

| Header | Observed Value |
|---|---|
| From | billjobs@microapple.com |
| Reply-To | negeja3921@pashter.com |
| Return-Path | billjobs@microapple.com |
| SPF | FAIL |

### Observations

**1. Sender and Reply-To Mismatch**

The From address uses the domain:

`microapple.com`

However, the Reply-To address uses:

`pashter.com`

This is suspicious because replies may be directed to a different domain from the one displayed as the sender.

**2. SPF Authentication Failure**

The email authentication result indicated:

`spf=fail`

This means the sending IP was not authorized by the sender domain's SPF policy.

An SPF failure is a warning sign that requires further investigation. It does not independently prove that an email is malicious.

**3. Other Authentication Checks**

DKIM and DMARC results were not established from the available investigation notes.

### Conclusion

The mismatched Reply-To address and SPF failure are suspicious indicators that should be considered during email threat investigation.

---

## 2. Email Body Analysis – Base64 Decoding

The email body was encoded using Base64.

I used CyberChef to decode the content into readable text.

### Decoded Message Summary

The sender claimed:

- The abducted CoCanDians were safe.
- The President's daughter was among the abducted citizens.
- A ransom of one billion CoCanDs was demanded.
- A puzzle was attached to the email.
- The sender claimed to be approximately 12.8 light minutes away from the Sun.

The sender also provided the instruction:

**"Don't Trust Your Eyes."**

### Finding

The decoded message indicated that the attachment was important to the investigation and required further examination.

---

## 3. Attachment Analysis – Identifying the Real File Type

The email contained an attachment named:

`PuzzleToCoCanDa.pdf`

However, the attachment was not actually a PDF file.

I decoded the Base64 attachment and examined its hexadecimal file signature.

### File Signature Analysis

The first bytes were:

`50 4B 03 04`

This is a ZIP file signature.

Therefore, the attachment was actually a ZIP archive disguised with a `.pdf` extension.

### Extracted Files

The archive contained three files:

| File | Actual File Type | File Signature |
|---|---|---|
| DaughtersCrown | JPEG | FF D8 FF E0 |
| GoodJobMajor | PDF | 25 50 44 46 |
| Money | XLSX | 50 4B 03 04 |

### Key Learning

File extensions should not be trusted when investigating suspicious attachments.

The actual file format should be verified using file signatures or magic bytes.

---

## 4. PDF Analysis – GoodJobMajor

I opened the extracted PDF file named:

`GoodJobMajor.pdf`

The document contained the following clues:

- The CoCanDians were safe.
- The proof was inside the file named `DaughtersCrown`.
- The location information was inside `Money.xlsx`.

### Finding

The PDF directed the investigation towards the JPEG image and Excel spreadsheet.

---

## 5. Excel Analysis – Money.xlsx

I opened the extracted Excel workbook and investigated its worksheets.

The workbook contained two worksheets.

After examining the spreadsheet contents and clearing the cell formatting, I discovered a Base64-encoded string.

### Extracted Base64 String

```text
VGhlIE1hcnRpYW4gQ29sb255LCBCZXNpZGUgSW50ZXJwbGFuZXRhcnkgU3BhY2Vwb3J0Lg==
```

I decoded the string using CyberChef.

### Decoded Result

```text
The Martian Colony, Beside Interplanetary Spaceport.
```

### Additional Spreadsheet Messages

The workbook also contained messages indicating that:

- The ransom demand was not the actual intention.
- The sender described the situation as the beginning of a war with CoCanDians.
- The sender challenged the investigators to find their location.

### Finding

The spreadsheet revealed the location clue:

**The Martian Colony, Beside Interplanetary Spaceport.**

---

## 6. JPEG Analysis – DaughtersCrown

The PDF identified `DaughtersCrown` as the file containing proof.

I verified its file signature:

```text
FF D8 FF E0
```

This confirmed that the file was a JPEG image.

The email's instruction, "Don't Trust Your Eyes," suggested that the image should be investigated for possible hidden information.

### Investigation Status

The image was identified as an important investigation target.

Further steganography analysis is required to establish whether it contains hidden data.

No hidden payload or final message is claimed in this project.

---

# Investigation Findings

| Investigation Area | Finding | Status |
|---|---|---|
| Email Header | From and Reply-To addresses use different domains | Identified |
| SPF Authentication | SPF failure observed | Identified |
| Email Body | Base64-encoded message decoded | Completed |
| Attachment Identification | PDF extension concealed a ZIP archive | Completed |
| PDF Investigation | Identified the next investigation targets | Completed |
| Excel Investigation | Extracted and decoded the location clue | Completed |
| JPEG Investigation | Image identified as a possible steganography target | Further analysis required |

## Key Indicators and Evidence

| Indicator | Value |
|---|---|
| Sender Address | billjobs@microapple.com |
| Reply-To Address | negeja3921@pashter.com |
| SPF Result | FAIL |
| Disguised Attachment | PuzzleToCoCanDa.pdf |
| Actual Attachment Type | ZIP |
| ZIP Signature | 50 4B 03 04 |
| JPEG Signature | FF D8 FF E0 |
| PDF Signature | 25 50 44 46 |
| Extracted Location | The Martian Colony, Beside Interplanetary Spaceport |

*These values are investigation evidence from the simulated scenario, not verified real-world threat indicators.*

---

# Skills Demonstrated

Through this investigation, I practiced:

- Email header analysis
- Suspicious sender identification
- Reply-To mismatch investigation
- SPF authentication analysis
- Base64 decoding
- File signature analysis
- File extension verification
- ZIP archive investigation
- PDF and Excel document analysis
- Basic steganography investigation concepts
- Evidence documentation and reporting

## SOC Analyst Relevance

This project demonstrates several tasks performed by a SOC Analyst during suspicious email investigation:

1. Examine sender details and email headers.
2. Identify suspicious email authentication results.
3. Decode and inspect email content.
4. Investigate attachments safely.
5. Identify suspicious file formats.
6. Extract relevant indicators and evidence.
7. Document findings for further investigation.

## Project Structure

```text
Email-Threat-Investigation-CoCanDa/
│
├── README.md
│
├── evidence/
│   ├── email_headers.txt
│   ├── decoded_email_body.txt
│   ├── file_signatures.txt
│   └── investigation_notes.txt
│
├── attachments/
│   ├── GoodJobMajor.pdf
│   ├── Money.xlsx
│   └── DaughtersCrown.jpeg
│
├── screenshots/
│   ├── email_header_analysis.png
│   ├── base64_decoding.png
│   ├── file_signature_analysis.png
│   ├── pdf_analysis.png
│   └── excel_analysis.png
│
└── report/
    └── investigation_report.pdf
```

*Only include evidence files and screenshots that you are permitted to redistribute. Do not upload original challenge files if the platform's rules prohibit sharing them.*

## Conclusion

This project provided practical experience in investigating suspicious emails and analyzing their attachments.

I identified suspicious email characteristics, decoded the email content, discovered that a PDF-named attachment was actually a ZIP archive, verified the extracted file types using their signatures, and recovered a location clue from an Excel workbook.

The investigation also introduced the importance of examining image files for possible hidden information rather than relying only on their visible content.

**This project strengthened my understanding of email threat investigation, digital forensics fundamentals, and SOC L1 investigation workflows.**

---

**Project Category:** Cybersecurity | Email Security | Digital Forensics | Blue Team

**Lab Platform:** Blue Team Labs Online (BTLO)
