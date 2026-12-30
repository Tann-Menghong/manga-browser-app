# Manga Browser

A small Android browser for reading manga. It blocks ads, translates English in pictures to Khmer while you scroll, and reads the English and Khmer text in pictures aloud.

This page holds only the finished app. **[Download the newest version](https://github.com/Tann-Menghong/manga-browser-app/releases/latest)**

## Install

1. On an Android phone (Android 8 or newer), open the link above and download the `.apk` file.
2. Open the file and allow the installation when Android asks.
3. From version 1.6 on, the app finds new versions by itself.

## Good to know

- Tested on a virtual Android 15 phone, not yet on many real phones.
- For the Khmer translation, the text found in pictures is sent to the translation service chosen in Settings (MyMemory at first). Pictures and page addresses are not sent.
- The voice is the phone's own speech engine. It fetches the Khmer voice from the internet the first time.
- Once a day the app asks this page whether there is a new version. This can be turned off in Settings.

## Made with

- Ad filters, compiled from their public lists: [EasyList and EasyPrivacy](https://easylist.to/) by the EasyList authors, CC BY-SA 3.0; [AdGuard Mobile Ads filter](https://github.com/AdguardTeam/AdguardFilters), [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html); [Peter Lowe's list](https://pgl.yoyo.org/adservers/).
- Khmer text reader: [ThaOCR models](https://huggingface.co/Thareah/ThaOCR-models), copyright 2026 Thareah, the line finder based on [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR), [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), converted to another file format.
- [ONNX Runtime](https://github.com/microsoft/onnxruntime), copyright Microsoft Corporation, [MIT License](https://github.com/microsoft/onnxruntime/blob/main/LICENSE).
- [AndroidX](https://developer.android.com/jetpack/androidx), Apache License 2.0, and Google ML Kit text recognition, under Google's [terms](https://developers.google.com/ml-kit/terms).
