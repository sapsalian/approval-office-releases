# How Approval Office works

[Overview](../README.md) · [한국어 안내](../README.ko.md) · [Operations](usage.md)

## Where a report goes

```text
Employee browser         Employee helper        Office server
on the same PC     <-->  localhost         <--> HTTPS on the LAN
                                                      |
                                               SQLite + backups
                                                      |
                                        optional separate archive
```

The browser opens a local helper. The employee ZIP contains the connection information and a certificate for the office server. The helper uses it to check the server when connecting. A new server PC creates a new certificate, so employees need the new ZIP even if the address stays the same.

The Windows account running the server also controls the management window. Protect that account and restrict access to its files. The app is designed for a local office network. It does not provide an Internet-facing login service.

## A box on the form is different from a step in the queue

A four-column form may need only three reviewers including the author. The last person can sign in the final column on behalf of the next role. In that case the intermediate cell gets a diagonal line and the word 전결. The preview shows where signatures will land, while the route shows who actually receives the document.

A returned item goes to its author. A revision has its own file and points to its predecessor. The list groups revisions under the latest item. If an unchanged route resumes at the returning reviewer, earlier approvals retain their source version and time. A reused signature does not certify that the signer reviewed the new content. Require a fresh review when appropriate.

## Storage and recovery

- The office database stores accounts, signature images, preferences, document versions and events. Identical file data can be shared across records. Retrieval checks reconstructed document bytes.
- A backup stores a dated snapshot plus the file data it references. An ordinary restore exports a recovery database. Review its retention policy before using it.
- A planned handover first stops incoming work. The server assembles a self-contained snapshot, including referenced archived files, and encrypts the transfer with AES-GCM using a key derived from a random transfer code with scrypt. It reads the file back before showing the code.
- The destination checks the file before opening its contents, checks the database and referenced documents, then shows a preview. It refuses to replace existing server data. Only transfer files from your own trusted administrator should be used.
- The migration carries the automatic startup choice and 90-day cleanup setting. Existing external vaults are checked against the office identity before reconnection. Earlier backup dates remain on the original backup device.

## Public releases

The Windows server checks this repository for a signed update. It verifies the expected publisher and the package contents, runs a self-test against temporary data and replaces the executable after a successful check. The office database and keys stay out of the release. A network interruption can delay an update while local approvals continue.

## What was checked for v2026122608

| Scenario | Expected result |
|---|---|
| Cancel before export or after preview | No destination database is installed. |
| Simulated USB write failure | The running source service can resume. |
| Wrong code, shortened or edited file | Import stops before installation. |
| Existing database or SQLite sidecar | Existing files remain unchanged. |
| Old destination build | Import requests a newer build. |
| Archived document with the archive disconnected after export | The imported PDF still opens from the reconstructed data. |
| New server with the generated employee ZIP | A test user can sign in with the old password and access the stored signature. |

The handover exercise used isolated directories and a loopback connection on one Windows PC. It cannot establish that a particular office router, removable drive, firewall or signature pad is configured correctly. Check these on your own network with a practice file.
