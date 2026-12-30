# get-publish-queue: Completion Payload Gate

Run against the assembled payload (step 6). Every box must be truthfully
checkable, or the payload is **not** ready to return.

## Output contract

- [ ] The response is a single raw JSON object: first character `{`, last character `}`, no prose, markdown or code fences.
- [ ] All keys from `references/output-schema.md` are present with the right types.
- [ ] `status` agrees with the counts: `success` iff `failedFiles` is 0, `partial` iff `failedFiles` > 0, `failed` only when discovery could not complete.

## Scope and counts

- [ ] `summary.failedFiles` equals the length of `failed[]`; `summary.backfilledFiles` equals the length of `backfilled[]`.
- [ ] In `backlog` mode, `totalEpics` + `totalStories` in `summary` match the epic and story entries in `artifacts`.
- [ ] Every artifact has all eleven keys; no key is missing, `null` is used where there is no value.
- [ ] Artifact types match the mode (epic/story/userStory for `backlog`; prd/architecture/product-brief/document for `publish-queue`).
- [ ] No file outside the requested epic slice, or outside the targeted patterns, was read.

## Pagination

- [ ] `pagination` is present in `backlog` mode and omitted entirely in `publish-queue` mode.
- [ ] `pagination.batchOffset` and `batchSize` echo the values used (defaults 0 and 15 when omitted).
- [ ] `pagination.hasMore` equals `(batchOffset + batchSize) < totalEpics`.

## Read and write limits

- [ ] No file was read beyond line 40, except fallback re-reads (to line 200) counted in `fallbackReads`.
- [ ] `totalLinesRead` equals the sum of lines actually read.
- [ ] Every backfilled file appears in `backfilled[]`, and its original body was preserved.

---

**Any box unchecked => the payload is not ready. Fix it before returning.**
