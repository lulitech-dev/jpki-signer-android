# Changelog

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/).

## [1.1.0] — 2026-12-01

### Added

- A toggle on the PIN field to show or hide the PIN, so it can be checked
  before it costs an attempt.
- A notice when the card is touched while the signing form is open, before
  Next is pressed, and a hint on the waiting screen to lift the card and touch
  it again if nothing happens.

### Changed

- The button that arms a signing run is now labelled 次へ / Next rather than
  カードをかざす / Hold the card, which invited touching the card too early.
- The PIN field's label is just 署名用パスワード / Signature PIN, with the
  format below it, so the empty field no longer wraps to twice the height.
  Every malformed PIN now gets the same message, stating the whole format.
- Card errors now say to press 閉じる / Close before trying again. Touching
  the card again on the error screen does nothing, which the old wording did
  not make clear.

### Fixed

- Signing a PDF shared in from the system share sheet waited for the card
  forever. Play services' Tap to Share turned reader mode off just after the
  app had resumed, so the card went to the system instead. Reader mode is now
  claimed again when Next is pressed.

## [1.0.0] — 2026-09-25

First release. Requires Android 8.0 (API 26) and a device with NFC.

### Signing

- Signs PDFs with the 署名用電子証明書 on a マイナンバーカード, read over NFC,
  entirely on the device. One card tap per signature.
- Produces a detached PKCS#7 (`adbe.pkcs7.detached`), SHA-256 with RSA,
  carrying both the signer certificate and its issuing CA.
- Output is byte-identical to jpki-pdf-signer's apart from the trailer `/ID`,
  the signing time and `/Prop_Build`. Signatures produced this way are accepted
  by 法務省's 登記・供託オンライン申請システム.
- Invisible signatures only; a visible stamp is not in this release.
- Approval signatures only. The app never writes a DocMDP certification, and
  refuses to sign a document that is certified against further change.

### Documents

- PDFs arrive by share-in (`ACTION_SEND`) or "Open with" (`ACTION_VIEW`), and
  leave through the Android share sheet under a filename you choose. There are
  no file pickers.
- Signature history is read from the PDF itself, so co-signed and imported
  documents behave exactly like ones signed here.
- Removing a signature truncates the file to a revision boundary, yielding the
  byte-identical earlier revision. Later signatures go with it, because they
  signed the bytes containing it.
- A document that cannot be read, and one too large for the device to parse,
  are reported as different things — neither is called unsigned.

### PIN safety

The 署名用 PIN blocks after five failed attempts and can only be reset in
person at a municipal window, so:

- Length and character set are checked before any command is sent.
- The remaining-attempt counter is read first, which costs nothing, and the
  run stops rather than spending the last attempt on a typo. Proceeding anyway
  is offered, and requires retyping the PIN.
- Exactly one VERIFY is sent, and never retried. If contact is lost mid-VERIFY
  the outcome is reported as unknown rather than guessed at.
- The document is fully checked before the card is touched, so nothing that
  could never have been signed costs an attempt.

### Privacy

- No `INTERNET` permission. Nothing is uploaded, and there is no timestamp
  authority. NFC is the only permission requested.
- Signed documents are excluded from cloud backup and device-to-device
  transfer.
- The app states nothing positive about a signature it cannot prove offline.
  Confirming a signature is the filing system's job.

### Interface

- Japanese and English, with an in-app language picker.
- Signatures can be removed by swipe, by long press, or by a named
  accessibility action.
