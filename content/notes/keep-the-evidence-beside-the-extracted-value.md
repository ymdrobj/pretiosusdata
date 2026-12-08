---
title: "Keep the evidence beside the extracted value"
date: 2026-12-08
slug: "keep-the-evidence-beside-the-extracted-value"
description: "Make AI document extraction reviewable by storing source references with each value and validating them before warehouse publication."
tags: ["ai", "data-engineering", "document-extraction", "bedrock", "data-quality"]
draft: false
---

An accounts-payable analyst opens an invoice record and sees a plausible total in the correct currency. The extraction pipeline accepted it because the model returned valid JSON. In this hypothetical workflow, however, the model copied the subtotal into the amount-due field. The analyst must reopen the PDF and search for the number before deciding what to correct.

An AI extraction pipeline uses a model to turn document content into fields that downstream systems can load. That can reduce manual entry, but the review becomes expensive when the stored value has no reliable connection to its source. I would preserve that connection at field level.

Amazon Bedrock's [structured outputs](https://docs.aws.amazon.com/bedrock/latest/userguide/structured-output.html) constrain responses to a supported JSON schema. That is useful for predictable parsing. A schema that requires an amount and currency cannot, by itself, establish whether the amount came from the invoice's subtotal, tax, or balance due. Those fields can all have the same valid data type.

For this pipeline, I would retain the original document and an immutable extraction artifact containing its recognized text. Assign the artifact an ID before asking the model to extract fields. Give the model addressable text blocks, then ask it to return the blocks supporting each value.

Amazon Textract's [Block representation](https://docs.aws.amazon.com/textract/latest/APIReference/API_Block.html) provides text, identifiers, and relationships for detected document items. Its [geometry information](https://docs.aws.amazon.com/textract/latest/dg/text-location.html) can locate those items on the page. Keeping that output lets the review interface highlight the source instead of sending the analyst back to an unmarked PDF.

This illustrative, untested record shows a proposed application format. The IDs are placeholders:

```json
{
  "field": "amount_due",
  "value": "1180.00",
  "currency": "ILS",
  "extraction_artifact_id": "artifact-42",
  "evidence_block_ids": ["label-block", "amount-block"],
  "review_status": "pending"
}
```

Attach the artifact ID in application code. Treat model-generated block references as claims to validate. Check that every referenced block belongs to the supplied artifact and that the amount in the referenced text can be parsed into the proposed value using explicit decimal and currency rules. Scope block IDs to that artifact; a later OCR run must not silently replace the evidence behind an accepted record.

Include the label or surrounding table context as evidence. Finding “1180.00” somewhere in the document proves little if the same number appears in several places. A matching source span establishes where the value came from. Determining whether it means amount due remains a separate check.

OCR can also misread the number. Highlighting the original page gives the analyst a way to catch that error, while arithmetic checks can flag disagreements between subtotal, tax, and total. I would allow missing or ambiguous values to remain unresolved. Forcing every field to contain a value makes guessing harder to distinguish from extraction.

The cost is additional storage, validation logic, and a review interface. For low-consequence indexing, that may be excessive. For amounts entering a finance warehouse, I would start with evidence on the fields whose correction requires reopening the document.

Evaluate the change with invoices containing competing totals, repeated amounts, and poor scans. Measure extraction accuracy and the time analysts need to resolve a flagged field. Publish accepted values with their evidence references intact. Keep the design if reviewers can identify and correct the wrong total faster without accepting more incorrect amounts.
