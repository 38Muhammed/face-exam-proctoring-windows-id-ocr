# Remote Exam Proctoring Identity Check using FaceOnLive SDK Windows .NET ID OCR

## Where this fits

Proctoring checks run at the start of an exam and at random points during it. Store each result with a timestamp and let reviewers see the match outcome rather than the full video.

Verify test takers at the start of an online exam and during the session.

Start here if you need remote exam proctoring identity check in a Windows (.NET ID OCR) app. It wires the FaceOnLive SDK into a simple capture flow you can extend.

## Getting started

1. Download the SDK files from [ID-Card-Passport-Recognition-SDK-Windows releases](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows).
4. Start the on-premise SDK service on port 8082, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Flat surfaces and even lighting give cleaner MRZ and OCR reads.

## Key features

- Identity check before the exam starts
- Periodic liveness checks during the session
- Matching against the registered student photo
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows), written in C#
- Includes a browser capture page in `frontend/` and a backend in C#

## What you need

- .NET SDK
- Windows 10 or Windows 11
- The FaceOnLive ID Card and Passport package

## See also

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## What's inside

```
face-exam-proctoring-windows-id-ocr/
├── README.md
├── .gitignore
├── Program.cs
├── Controllers/VerifyController.cs
├── Services/DocumentReader.cs
├── RemoteExamProctoringIdentity.csproj
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Security and privacy

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

Built to explore on-premise and on-device face checks. It is not hardened for production, so review the security notes before you ship.
