# Using Approval Office

[Overview](../README.md) · [한국어](usage.ko.md) · [Server handover checklist in Korean](server-transfer.ko.md)

The app uses Korean labels. The labels below match the buttons you will see.

## Set up your staff

1. Connect two 64-bit Windows PCs to the same office network. Extract the server ZIP on just one. Open `전자결재 서버.exe` and choose **서버 시작**. The network is chosen automatically. If the app asks, select the one shared by the employee PC.
2. Add each person with **직원 추가**. Create IDs only when the intended users can claim them immediately. The first person to claim an unused ID sets its password.
3. Choose **직원용 파일 전달**. Share only `전자결재 직원용.zip`. The server PC can use **내 결재함 열기** directly.
4. On the other PC, extract the entire employee ZIP. Keep `office.json` beside `전자결재.exe`. Run the app, enter the ID and set a password twice. Add a signature by drawing, uploading a photo or using a supported pad.

## Send and review a PDF

| Step | In the Korean interface |
|---|---|
| Upload | Drop a PDF on **홈** or click **새 결재**. Each file can have up to 60 pages and 15 MB. |
| Pick documents | **작성 중** selects all drafts on entry, including older ones. Deselect anything that should stay behind. |
| Route | Choose **결재선 지정**. If boxes are missing, use **위치 지정**. Check the signer and the preview before **서명으로 상신**. |
| Review | In **내 결재 대기**, deselect any exceptions and click **검토 시작**. Choose **승인** to approve or **반려** to return with a reason. The next selected item opens automatically. |
| Correct | The author opens **반려·회수 → 수정하기**, chooses **PDF 교체** if the file changed, checks the route and clicks **수정 후 재상신**. |
| Finish | Under **결재 완료**, open a document and download the signed PDF or print it. |

A return goes directly to the author. Reusing a route normally resumes at the reviewer who returned the file. An earlier signature may come from the prior revision. If the change calls for fresh approval, choose a complete review in **내 설정**. Use **이전 버전 · 처리 이력** to compare revisions.

## Operate the server

Closing with **X** hides the window. Click the green pen icon near the clock to open it again. Automatic startup requires signing in to the same Windows account. Keep the PC awake. For connection issues, check **설정 → 연결 점검** and the network address before redistributing an employee ZIP.

Backups run on startup, every 15 minutes and at normal shutdown. Keep a separate device for backups. The last successful snapshot for each of the seven latest backup dates is retained. New databases enable cleanup 90 days after final approval. Check **설정 → 저장공간 관리** for the active policy. Cleanup can remove the entire completed revision chain after a successful backup, even if it was never printed.

## Move to another PC

1. Use version 2026122608 or later. Have employees save their work and pause. Attach backup and archive devices. Select **설정 → 서버 이전 파일 만들기** on the old PC and pick an approved USB folder. This stops the server. Record the 16-character transfer code separately.
2. On a clean Windows profile with the same or a newer version, open the server app. Before starting a blank server, choose **기존 서버 자료 가져오기**. Select the `.approval` file and enter the code. Verify the date, counts and retention settings before confirming.
3. Reconnect existing storage devices if prompted. If you defer, backups use the new PC until reconfigured. Choose the local address if needed. Check a pending document, a signature, a finished PDF and a fresh backup.
4. The new server issues a new certificate. Give everyone the newly generated employee ZIP even if the IP address stayed the same. Sign out of Windows on employee PCs, sign in, extract into a new folder and test one connection first.

Keep the old server stopped. Keep the old backups safe. The transfer file holds the current snapshot, not the full backup timeline. Never run both servers for live work.
