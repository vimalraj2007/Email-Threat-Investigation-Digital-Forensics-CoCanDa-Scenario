# Email Threat Investigation – CoCanDa

## Project Overview

This project documents my hands-on investigation of the **CoCanDa email analysis scenario**. The task involved examining a suspicious email, reviewing its headers, decoding its Base64 content, identifying the real format of a disguised attachment, and extracting a location clue from an Excel workbook.

The investigation demonstrates practical skills relevant to a SOC Analyst L1 workflow: email triage, authentication-result review, attachment identification, data decoding, and evidence documentation.

> **Scope note:** This repository documents the findings recorded during my investigation. The JPEG file named `DaughtersCrown` was identified as a follow-up investigation target, but this write-up does not claim that a hidden payload was successfully extracted from it.

## Scenario

In the fictional CoCanDa scenario, a representative of the planet's military receives an email from an individual claiming responsibility for abducting citizens, including the President's daughter. The sender demands a ransom and directs the recipient to inspect an attachment for further instructions.

The email includes the clue:

**"Don't Trust Your Eyes."**

## Tools and Techniques

| Tool / Technique | How it was used |
|---|---|
| Email header inspection | Reviewed sender, Reply-To, Return-Path, Received and authentication information |
| CyberChef | Decoded the Base64 email body and the Base64 string found in the workbook |
| HxD / HexEd.it | Inspected file signatures (magic bytes) to identify actual file formats |
| Microsoft Excel | Examined workbook sheets and cell contents |
| File signature analysis | Compared file headers with known file signatures |

## Investigation Walkthrough

### 1. Email Header Analysis

The email showed the following sender information:

| Field | Observed value |
|---|---|
| From | `billjobs@microapple.com` |
| Reply-To | `negeja3921@pashter.com` |
| Return-Path | `billjobs@microapple.com` |
| SPF result | `fail` |

**Observations**

- The `From` and `Reply-To` addresses use different domains. This is suspicious because a reply may be sent to a different address from the displayed sender.
- SPF returned `fail`, indicating that the sending host was not authorized by the domain's SPF policy.
- An SPF failure is an indicator that deserves investigation; by itself, it does not prove malicious intent.
- DKIM and DMARC outcomes were not established in the investigation notes and are therefore not reported as pass or fail.

### 2. Base64 Email Body Decoding

The email body was Base64-encoded. I used CyberChef to decode it into readable text.

The decoded message claimed that the abducted citizens were safe, demanded one billion CoCanDs, and instructed the recipient to solve the attached puzzle. It also stated that the sender was approximately **12.8 light minutes away from the Sun** and included the clue **"Don't Trust Your Eyes."**

**Finding:** The message directed the investigation towards the attachment rather than providing a complete answer in the email itself.

### 3. Attachment Format Verification

The attachment was named `PuzzleToCoCanDa.pdf` and was presented with a PDF content type. After decoding the Base64 attachment, I inspected its file signature.

The first bytes were:

```text
50 4B 03 04
```

This is the signature of a ZIP archive. The attachment was therefore a ZIP file disguised with a `.pdf` filename.

After extraction, I identified three files:

| Extracted file | Observed signature | Identified format |
|---|---|---|
| `DaughtersCrown` | `FF D8 FF E0` | JPEG |
| `GoodJobMajor` | `25 50 44 46` | PDF |
| `Money.xlsx` | `50 4B 03 04` | XLSX / ZIP-based Office format |

**Finding:** File extensions and declared content types should not be trusted without verifying the actual file format.

### 4. PDF Investigation – GoodJobMajor

I examined `GoodJobMajor.pdf`. It provided directions to investigate the file named `DaughtersCrown` and stated that the location information was in `Money.xlsx`.

**Finding:** The PDF acted as a pointer to the image and spreadsheet evidence.

### 5. Spreadsheet Investigation – Money.xlsx

I examined the workbook and its worksheets. The investigation notes record that the second sheet did not visibly contain ordinary content. After clearing the cell formatting, a Base64-encoded string was recovered:

```text
VGhlIE1hcnRpYW4gQ29sb255LCBCZXNpZGUgSW50ZXJwbGFuZXRhcnkgU3BhY2Vwb3J0Lg==
```

I decoded this string using CyberChef.

**Decoded result:**

```text
The Martian Colony, Beside Interplanetary Spaceport.
```

The workbook also contained messages saying that the ransom was not the actual intention and describing the situation as the beginning of a war with CoCanDians.

**Finding:** The spreadsheet revealed the scenario's location clue: **The Martian Colony, Beside Interplanetary Spaceport.**

### 6. JPEG Investigation – DaughtersCrown

The image file was identified as a JPEG using its signature:

```text
FF D8 FF E0
```

The email's instruction, "Don't Trust Your Eyes," and the PDF's reference to this file made it a logical target for further steganography analysis.

**Status:** Identified as a follow-up investigation target. A hidden message or payload was not confirmed in the documented work.

## Key Findings Summary

| Investigation area | Result |
|---|---|
| Sender / Reply-To | Different domains observed |
| SPF | `fail` |
| Email body | Base64 decoded successfully |
| Attachment disguise | File named `.pdf` was actually a ZIP archive |
| Extracted files | JPEG, PDF and XLSX identified by signatures |
| PDF | Pointed to the image and spreadsheet |
| Excel workbook | Base64 clue recovered and decoded |
| Location clue | `The Martian Colony, Beside Interplanetary Spaceport.` |
| JPEG steganography | Further investigation required |

## SOC Analyst Skills Practiced

- Email header analysis and email triage
- Reviewing SPF authentication results
- Identifying suspicious sender and Reply-To differences
- Base64 decoding
- File signature / magic-byte analysis
- Detecting a file-type mismatch
- Inspecting ZIP, PDF, JPEG and XLSX attachments
- Extracting and documenting investigation evidence
- Recording findings and unresolved investigation tasks

## Repository Contents

```text
Email-Threat-Investigation-CoCanDa/
├── download/PuzzuleToCoCanDa
    ├──DaughtersCrown.jpeg
    ├──GoodJobMajor.pdf
    ├──Money.xlsx
├── README.md
├── scenario.txt
├── Explaination.txt
├── A Hope to CoCanDa.eml
└── screenshots/
    ├── 01-investigation-step.png
    ├── 02-investigation-step.png
    ├── 03-investigation-step.png
    └── ... additional investigation screenshots
```

## Conclusion

In this investigation, I reviewed a suspicious email and its attachments, identified a sender/Reply-To mismatch and SPF failure, decoded the email body, discovered that an attachment labelled as a PDF was actually a ZIP archive, and used file signatures to identify its extracted contents. I then recovered and decoded a Base64 location clue from the Excel workbook.

This exercise strengthened my practical understanding of email threat investigation, attachment analysis, and evidence handling in a blue-team / SOC context.

## Disclaimer

This is a fictional training scenario completed for cybersecurity learning. The email addresses and scenario indicators are presented as lab evidence and should not be treated as verified real-world threat intelligence. Do not upload challenge files or solutions if the lab platform's terms prohibit redistribution.
