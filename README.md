<div align="center">

# Approval Office · 결재함

**Send a PDF through an office approval chain.<br>Get back the same form with signatures in the right boxes.**

![Windows](https://img.shields.io/badge/Windows-64--bit-1967bd) ![Network](https://img.shields.io/badge/Network-office_LAN-087669) ![Status](https://img.shields.io/badge/Release-pilot-925011)

**English** · [한국어](README.ko.md) · [Latest update](https://github.com/sapsalian/approval-office-releases/releases/latest)

![A sample inspection report is returned, corrected, signed and ready to print](docs/demo.en.gif)

<sub>Staged example with fictional staff, a sample report and test signatures. The app interface is in Korean.</sub>

</div>

A reviewer asks for the inspection scope to be added. The author replaces the PDF, keeps the same reviewers and sends it back. The team sees one entry in the document list. Open it to see both versions and the reason for the change.

**[First sign-in](docs/usage.md) · [Moving the server](docs/usage.md#move-to-another-pc) · [How it works](docs/how-it-works.md)**

## What changes on the page?

| On the form | In Approval Office |
|---|---|
| Four empty signature boxes | Preview the signing positions before sending. Adjust the boxes if detection misses the form. |
| A manager signs for the final approver | A diagonal line marks the skipped box. The manager’s signature appears in the final box. |
| A corrected report | The latest PDF opens first. Earlier copies and their review history stay available until removal. |
| A stack of finished reports | Select the set in **결재 완료** to print in order or download a ZIP. |

## Getting started

This is the **public update and documentation repository** for the Windows pilot. The release asset `ApprovalServer.update` is consumed by an installed server. For a first installation, get the server ZIP from your office administrator.

1. **Administrator** · Extract the server ZIP on one PC and run `전자결재 서버.exe`. Choose **서버 시작**, then add two test users.
2. **Employee** · Get `전자결재 직원용.zip` from that server. Extract it, run `전자결재.exe`, set a password and register a test signature.
3. **Try a round trip** · Drop a sample PDF on Home, choose a reviewer and send it. Sign in as the reviewer, return it with a comment, then check the corrected copy and approve it.

Already installed? Open **업데이트 → 지금 확인**. Once everyone has saved their work, choose **지금 다시 시작**. Refresh the employee browser after the server restarts.

## Before using real documents

- Use test data until your organization has approved the pilot. Anyone who knows an unused ID can set its first password. Create accounts when the intended users are present.
- A signature is a rendered image. With an unchanged route, the default resubmission policy reuses earlier approvals. Choose a full review if the change needs renewed consent.
- A new server enables cleanup after **90 days from final approval**. Check the setting before relying on the server for retention. Keep separate backups.
- Keep employee packages, reports, migration files and codes off GitHub.

## Read more

| Guide | Covers |
|---|---|
| [Operator and employee guide](docs/usage.md) · [한국어](docs/usage.ko.md) | Account setup, review, corrections and troubleshooting |
| [Server handover checklist in Korean](docs/server-transfer.ko.md) | Move the office to another PC and verify access |
| [Design and checks](docs/how-it-works.md) | Signing positions, storage, recovery and the update path |
