Task #56: Support legacy binary .doc uploads in Quote Processor
Original bug: uploading the JOE BUSH legacy .doc to /api/quote/parse
silently failed with "Could not extract any line items" because mammoth
only reads .docx (the OOXML zip variant), not OLE2 binary .doc.

Fix:
- detectWordFormat() sniffs magic bytes (PK = docx, D0CF11E0 = legacy
  .doc) so dispatch ignores misnamed files.
- parseQuoteLegacyDoc() shells out to antiword (already on PATH) with
  -w 0, 20s timeout, 20MB buffer; pipes the text through the existing
  parsePipeDelimited / parseQuoteText.
- normalizeJoeBushPipeRows() rewrites the JOE BUSH 9-pipe-field layout
  `|qty|mark|grade| |size|length|weight|` into the 6-column form
  parsePipeDelimited already handles. Strict gate: SIZE column must
  match INLINE_SIZE_PATTERN before any rewrite (prevents false-positives
  on unrelated 9-column pipe tables).
- New UserFacingParseError class; route handler echoes its message
  back as HTTP 400 (instanceof check, not regex on err.message — avoids
  leaking internal library errors).
- replit.md updated with antiword + magic-byte detection notes.

End-to-end HTTP verified:
  - real Joe Bush .doc → HTTP 200, 411 items, 40 distinct sizes
    (C12X20.7, C15X33.9, HSS3X3X1/4, HSS6X6X1/2, W12X19, W14X22 …)
  - existing .docx fixture → HTTP 200, 44 items (no regression)
  - bogus .doc → HTTP 400 with actionable "save as .docx in Word" msg

Out of scope (per task plan): touching parseQuoteText / parsePipeDelimited
themselves, or supporting other legacy .doc templates.

Architect-flagged hardenings applied: typed UserFacingParseError class
in place of regex error-surfacing, and INLINE_SIZE_PATTERN gate on the
JOE BUSH normalizer to prevent misrewriting unrelated 9-col pipe tables.
