# DocumentAnchorReceipt

[配布ZIPをダウンロード](./DocumentAnchorReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline compatibility receipts for Java Swing PlainDocument live Position anchors versus saved numeric offsets, deletion collapse, end-of-document coordinates, lines and synchronous document callbacks. An annotation or edit marker stored as a Position follows an insertion before it; the same integer saved earlier does not. An anchor at positive insertion offset advances, whereas offset zero remains at the beginning. Deleting across multiple anchors may collapse them onto the same boundary; after collapse to zero they remain special. This matters when editing text and then applying a later operation at a tracked position.

Declare a known old sequence, permitted candidate operations, synthetic document fixtures and explicit observations to retain. Find the fewest allowed edits, verify every considered sequence with actual PlainDocument/Position/DocumentEvent and an independent bounded tape model, export a standalone replay. Useful in local editor-annotation regression tests. Unlike Utf16EditReceipt (StringBuilder unit operations) and BreakCursorReceipt (character iteration boundaries), it tracks persistent document positions and line/callback effects. No real documents, GUI, editor display, files containing user text, font rendering, arbitrary Java/callbacks, Unicode normalization, rich text, undo/redo, document filter, network, concurrent edit or real user data.

## Run

Python 3 standard library and trusted installed OpenJDK 21.0.13.1 source launcher (Linux / Python 3.12.16 tested, java.desktop headless). Only fixed synthetic plain ASCII letters, digits, tab, LF. No extra packages.

    python3 -B document_anchor.py plan examples/01-live-insert-versus-stale-offset.json --out receipt.json --export replay
    python3 -B document_anchor.py check examples/01-live-insert-versus-stale-offset.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir observation

New paths only. Exit 0 certified/verified, 3 HOLD, 2 invalid data/I/O. Export includes replay.py, DocumentAnchorProbe.java, recipe, trace, observations, and fixture .final/.evidence.json. The .final file is canonical ASCII JSON with LF; not a text document to overwrite. Check recomputes complete evidence.

## Concrete failures

- Initial ABCDEF; live marker and frozen number at offset2 (before C). Insert X at1 => AXBCDEF; live marker becomes3, frozen number stays2. Inserting YZ at live3 yields AXBYZCDEF, but using frozen2 gives AXYZBCDEF. Main contract repairs the edit target.
- Positions 0,2,4,7 in six-character ABCDEF. Insertion at2 of YZ advances to 0,4,6,9. Deleting [1,4) from original text instead collapses markers at2 and4 to1, yields AEF and offsets 0,1,1,4. Right deletion endpoint moves to boundary too. Delete [0,2) with anchors1/2 and then insert at0: both collapsed zero anchors stay at0.
- replace(1,3,"X\n") on ABCDEF first reports remove with doc length3 and live positions [0,1,1,4], then insert with length5 and positions [0,3,3,6]. Final text AX\nEF, line spans [0,3],[3,6]. The two actual callbacks differ from just observing final text; zero removal or insertion part gives only one event.
- PlainDocument visible ABC length3 but document positions [0,4], full backed sequence includes LF at index3, default root/line ends at4. getText(3,1) returns LF; getText(4,0) is empty. Insert at4 or remove the terminal LF fails. Empty document has one line [0,1]. Explicit LF appended at3 gives two lines [0,4],[4,5]. This implicit terminal boundary is not a visible character or editable index.
- Empty insertion and zero-length remove or replace were observed as no-op (including selected out-of-range offsets); nonempty invalid locations raise BadLocationException. mark outside harness range [0,length+1] is guarded as ScopeOffset before calling createPosition; deliberately not an assertion of native createPosition error behavior.
- A frozen offset can become larger than visible length after deletion, or refer to a different line. Re-freezing from current live restores equal numeric value. Position query by itself is not an edit.

## Contract v1

1..8 steps, 1..4 fixtures (ASCII IDs), 1..60 views, at least one hard. Step old and 1..5 distinct choices; choice0 candidate. Fixture exactly seed preset (0..13) and anchors (four initial offsets, each integer 0..visibleLength+1). Multiple anchors at same offset allowed. Live slots0..3 hold actual Position references, frozen slots0..3 hold corresponding captured integers. Initial both sets equal. Reset restores initial synthetic seed and anchors, no reset callbacks recorded (new Document instance created and seeded before listener attached).

Seed preset index order (escaped display): empty, ABC, A\nBC, AB\nCD\n, \n, \n\n, AAAA, A\tB\nC, ABCDEF, A\nB\nC, 0\n1\n, \nABC, ABC\n\nDEF, A.
Insert/replace text preset index0..10: empty, X, YZ, \n, X\n, \nY, \n\n, 0, A\tB, XYZ, AB\nCD. No arbitrary input string. Maximum visible length is 8 + 8*5 = 48; visible text units are ASCII (Java char positions equal unit indices here). Other Unicode, surrogate pairs, CRLF conversion, bidi, rich attributes and arbitrary text storage are not covered.

Policy exactly op,a,b,k, bounded integers:
- noop/reset a=b=k=0.
- mark a=slot0..3, b=offset -1..48, k=0. Valid range 0..length+1 calls createPosition and updates both live and frozen. Outside that dynamic range yields harness ScopeOffset without native mark creation.
- freeze a=slot, b=k=0 updates frozen from live.getOffset. query_live/query_frozen likewise return selected anchor position, no change.
- insert a=absolute offset -1..48, b=0, k=text preset. remove a=absolute offset, b=length0..8, k=0. replace a=absolute offset, b=length0..8, k=text preset. Native insertString/remove/replace, expected BadLocationException when nonempty edit invalid.
- insert_live/insert_frozen, remove_live/remove_frozen, replace_live/replace_frozen: same b/k as absolute operation, a=slot0..3. Resolve selected offset before native operation. For replace the target is captured once; subsequent internal anchor changes do not retarget insertion.
- query_text a=absolute offset -1..48, b=length0..8, k=0. Native getText, includes backing LF if in valid range.

## Model and observations

Independent coordinate model uses a gap-marker tape: one gap per document position including before implicit LF and after it; insert splits gap and positive-position markers move to right gap, zero stays left. Remove merges all gaps covering both deletion endpoints; marks collapse to one remaining gap. Production model performs arithmetic shift/collapse. Native PlainDocument performs real operations, actual Position offset queries, root child and paragraph queries, synchronous DocumentListener observations. Line spans end at LF including implicit terminal LF. The independent oracle chunks full text on LF and calculates cumulative line ends, vs production scanning unit positions. Actual root and document start/end queried separately, line_map and paragraph_map for 0..length+1 inclusive, frozen line lookup may clamp beyond document end like native Element.getElementIndex. No rendered lines, wrapping, visual coordinates, caret bias for arbitrary editor widgets.

Raw: units visible ASCII code-unit array; full_units visible + terminal LF obtained from native getText; length; document_positions [getStartPosition,getEndPosition]; root_span; lines (half-open [start,end]); line_map indices and paragraph_map actual line spans, for 0..length+1 inclusive. live/frozen four offset lists and live_line/frozen_line line indices. events (actual callback order, kind, offset, length, doc_length, live offsets and line spans at callback). result kind: void, offset, text (unit list), edit (resolved numeric target, even for no-op), exception (BadLocationException or harness ScopeOffset). status/ready. All expected errors represented as observations; error retention checked against complete prior state with no callback.

Derived: line_count, implicit_end, anchor_gaps (live minus frozen), anchor_differences (slot IDs), zero_live_slots, end_live_slots (live at length+1), beyond_visible_frozen (frozen>length, includes valid terminal position), anchor_line_disagreements; live_delta/frozen_delta, live_moved_slots/frozen_moved_slots, collapsed_slots (prior positive/right-interior/right-end marker moved to deletion's left edge in actual remove callback, excludes already-at-left), zero_collapse_slots, text_changed, lines_changed, retained_after_error; event_types/event_count, edit_target, edit_address_diff (whether selected live vs frozen slot addresses differed before anchored edit), selected_text_length, line_lengths, root_matches_terminal, line_map_consistent, size/output_hex of canonical raw evidence, diagnostic/mismatch. Nonapplicable fields null or event false. No native object identity claim for marks at same location (only offset values and transition observations).

Views exactly id/fixture/stage (0 initial)/metric (state/status or named above)/target old/candidate hard exact or soft secondary. Minimize edited choices from candidate choice0, then changed declared views including soft, then lexicographic choice index. Entire earliest feasible depth must finish; cap up to 10,000. Unsupported runtime, unknown mismatch, infeasible or incomplete proof -> HOLD, no replay export. A known error or stale marker may deliberately be preserved if contract requests it. Not a general editor repair, UI layout or arbitrary document behavior guarantee.

## Verify

    python3 -B tests/oracle.py
    for i in 0 1 2 3; do python3 -B tests/matrix.py --shard "$i" > "matrix-$i.json"; done
    python3 -B tests/matrix_merge.py .
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

65 synthetic CLI examples, independent exhaustive choice oracle, broad actual anchor and event coverage, literal boundary checks, standalone replay, invalid contract, cap/mismatch HOLD. See VALIDATION.md. MIT (inherited notices retained); JDK not included.

Primary API references: [Java SE 21 Document](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/text/Document.html), [Position](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/text/Position.html), [PlainDocument](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/text/PlainDocument.html), [AbstractDocument](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/text/AbstractDocument.html), [Element](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/text/Element.html). The basic Position tracking and line structure are documented; exact two-event replace sequencing, zero-length invalid-address no-ops and backing terminal read behavior are pinned native observations.
