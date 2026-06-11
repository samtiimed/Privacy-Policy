# Privacy Policy for Medical Assistant Portal

**Last Updated: June 11, 2026**

This Privacy Policy describes how the **Medical Assistant Portal** (referred to as "the Application", "we", "us", or "our") handles patient and user data. The Application is a clinical support assistant tool designed to assist healthcare professionals in compiling prescriptions and medical records.

We are committed to protecting the privacy of healthcare professionals and their patients. Because of this commitment, **the Application is designed as a fully offline-first, local-only utility.**

---

## 1. No Data Collection or Transmission (Offline-First)
Unlike traditional medical software, the Application does not collect, harvest, or transmit any personal data, health information, or diagnostics to external servers.
* **Local Storage:** All patient demographics, clinical notes, vital signs, and prescriptions are stored locally on the sandboxed storage of your device.
* **No Cloud Syncing:** There is no remote backup, cloud sync, or external API transmitting clinical data.
* **No Trackers or Analytics:** The Application does not contain any analytics SDKs, trackers, or advertising networks.

## 2. Security & Local Encryption
To ensure HIPAA and GDPR compliance requirements for data security, the Application features secure local encryption:
* **AES-256 GCM Encryption:** Database backups are encrypted locally on the device using native Web Crypto API cryptography.
* **User-Defined Passwords:** Encryption keys are derived via PBKDF2 (100,000 iterations) from a password specified by the user. We do not store or have access to this password.

## 3. Device Permissions
The Application may request specific permissions on your device to enable local features:
* **Microphone/Audio Recording:** Used solely to enable the local **Voice Dictation** feature (Speech-to-Text) to record clinical notes. Audio is processed on-device (or via native system speech APIs) and is never transmitted or saved by us.
* **Storage / Files Access:** Used solely to export/import encrypted database backups or download PDF reports (tabular/text formats) to your local downloads folder.
* **Camera Access:** Used solely to scan clinical QR codes for patient details verification (if applicable).

## 4. Third-Party Services
The Application is built using the **Capacitor** runtime framework. It does not integrate any third-party services that collect or share data.

## 5. Data Deletion & Retention
Since all data is stored locally on your device:
* You have complete control over data retention.
* You can permanently delete all data at any time via the **Reset Database** option in the app Settings.
* Uninstalling the Application from your device will permanently erase all local patient files and databases.

## 6. Children's Privacy
The Application is a professional tool intended solely for use by adult healthcare professionals. It does not target children under the age of 18. While patient records can include pediatric data (entered by the medical professional), this data remains strictly local and is never collected or accessed by us.

## 7. Changes to This Privacy Policy
We may update our Privacy Policy from time to time. We will notify you of any changes by posting the new Privacy Policy in this repository and updating the "Last Updated" date.

## 8. Contact Us
If you have any questions or suggestions about this Privacy Policy, do not hesitate to contact us at:
* **Developer:** IMEDIA Labs
* **Contact Email:** samtiimed@users.noreply.github.com
