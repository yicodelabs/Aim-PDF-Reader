# AIM PDF READER

A Windows PDF tool for people who work with shipping and office documents: bills of lading, invoices, customs papers and SDS files.

**[Download the latest version](../../releases/latest)** · [Microsoft Store](https://apps.microsoft.com/detail/9p1bp3nj3ncs) · [中文](#中文)

Every feature is free for 30 days. The trial starts the first time you open the app. No account or credit card is needed.

## What it does

- **Finds the number you need.** One key finds container numbers (with check-digit validation), B/L, invoice, booking and UN numbers, even when the number sits under its label or has a space after the carrier code.
- **Edits text on the page.** Fix a word or rewrite a whole Shipper or Consignee block.
- **Erases and redacts.** Remove the text itself, not just cover it.
- **Reads scans.** OCR makes scanned pages searchable. QR codes and barcodes work too.
- **Compares two PDFs** side by side and lists every difference.
- **Works in batches.** Print, compress, watermark, or rename PDFs by their container or B/L number.
- **Signs, fills in forms and protects files** with a password.

## After 30 days

| | Free | Pro |
| --- | --- | --- |
| Read, search and print | Yes | Yes |
| Highlight, pen, underline | Yes | Yes |
| Rotate, delete, reorder, extract pages | Yes | Yes |
| Edit text, OCR, compare, redact, preset search, batch tools and more | 1 document a day | Unlimited |

Pro is a one-time purchase, not a subscription. It is sold in the [Microsoft Store edition](https://apps.microsoft.com/detail/9p1bp3nj3ncs).

## Install

1. Download `AIM_PDF_READER_x.y.z_x64-setup.exe` from [Releases](../../releases/latest).
2. Run it. Needs 64-bit Windows 10 (version 1809 or later) or Windows 11.

Windows may show "Windows protected your PC" because the installer is not code-signed yet. To check your download, compare its SHA-256 with `SHA256SUMS.txt` on the release page:

```powershell
Get-FileHash .\AIM_PDF_READER_2.0.8_x64-setup.exe
```

If you would rather not see that warning, install from the Microsoft Store.

## Good to know

- OCR accuracy depends on the quality and language of the scan.
- The signature tool places a handwritten or image signature. It is not a certificate-based digital signature.

## Help

Open an [issue](../../issues) or write to yicodelabs@gmail.com. Please do not attach customer documents to a public issue.

The source code is not in this repository. © 2026 YiCodeLabs. All rights reserved. The app uses PDFium, QPDF, PDF.js and pdf-lib under their own licenses.

---

## 中文

给货代、外贸和办公用的 Windows PDF 工具，适合每天处理提单、发票、报关文件和 SDS 的人。

**[下载最新版](../../releases/latest)** · [Microsoft Store](https://apps.microsoft.com/detail/9p1bp3nj3ncs)

全部功能免费用 30 天，第一次打开时开始计算，不用注册，也不用信用卡。

- **找号码**：一个快捷键找出柜号（带检查码验证）、B/L、发票、订舱号和 UN 号。
- **改字**：直接在页面上改，或整块重写 Shipper、Consignee。
- **擦除和涂黑**：真正删掉文字，不只是盖住。
- **扫描件**：OCR 变成可搜索，也能读二维码和条码。
- **对比**：两份 PDF 并排，列出所有差异。
- **批量**：打印、压缩、加水印，或用柜号、B/L 号改文件名。

30 天后，阅读、打印、高亮和页面整理仍然免费，每天还有 1 份文件可以用 Pro 功能。Pro 一次买断，在 Microsoft Store 版里购买。

安装时 Windows 可能提示「Windows 已保护你的电脑」，因为安装包还没有代码签名。可以用 `SHA256SUMS.txt` 核对下载的文件，或改从 Microsoft Store 安装。
