# Submit a finding

1. Publish the materials you want readers to see under your own account or project. A repository, preprint, or public report is enough. A release, tag, or commit link helps readers locate the exact version.
2. Open **Issues → New issue → Share a research finding**. Describe the claim, explain what you used BermudaScope for, and select a research area if known. You can submit in English or Chinese. Include only material you have permission to share publicly.
3. The maintainers may ask for clarification in the issue. After review, a maintainer adds the entry to the showcase. You can also propose a correction through the original issue or a pull request.

On the public showcase, submissions and review comments are visible as soon as they are posted. Keep unpublished results, personal data, access tokens, and other private material out of the issue.

## Maintainer review

Use `is:issue is:open label:submission` in Issues to find open submissions.

1. **Check fit and attribution.** Confirm that the authors are credited as requested, have confirmed permission to share, and explain where BermudaScope contributed.
2. **Check the claim against the evidence.** Open the links and check that the summary matches the cited result, scope, and version. Describe the evidence as author-reported, with reproducibility materials, or independently verified. Use *independently verified* only when the verification record identifies what was checked and against which version.
3. **Publish the listing.** Ask for missing details in the issue. When ready, open a PR to add or update the entry under *Community findings* in both showcase READMEs. Reference the submission issue and any verification record in the PR. After merging, link the listing in the issue and close it. If you decline a submission, record the reason in the issue.

## Listing format

Team results use a table. Community findings use the following entry format, including the evidence status and research area when known.

```markdown
### Finding title

**Authors** Author or team name

**Research area** Area selected in the submission, if provided

**Finding** One or two sentences with the claim and its scope.

**BermudaScope contribution** The part of the research it helped with.

**Evidence** Evidence status and links to public materials. For independent verification, include the scope, version, and verification record.
```
