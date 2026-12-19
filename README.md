# Scrubber

Clean the hidden details out of your photos, videos and documents before you share them.

Most people don't know their photos carry the exact GPS spot they were taken, the phone model and the date and time, or that a Word document carries the author's name and company. Scrubber shows you what's hidden in a file, removes it, and gives you a clean copy with a random name, ready to share or save. It works entirely offline and doesn't even have permission to use the internet.

Version 0.10 is a beta. Expect a few rough edges, and if something seems off, say so in [Discussions](../../discussions).

[Download scrubber.apk](../../releases/latest) · [What is metadata?](docs/what-is-metadata.md) · [Discussions](../../discussions)

## Who owns it

Nobody, apart from you. Scrubber is free and public: anyone can download it from this page, and there's nothing to buy or sign up for. There's no company, no server and no account behind it, and once it's on your phone we can't change it or switch it off.

It never goes online. The internet permission was removed from the app on purpose, so it couldn't upload your files even if it wanted to. You can check this yourself under Settings, Apps, Scrubber, Permissions. There are no analytics, ads or trackers. Scrubber works on a temporary copy of each file, gives you the clean version, then deletes its working files. Your originals are never changed.

## Videos

Promo (53 s):

https://github.com/user-attachments/assets/fd0d1312-618c-486e-82de-cf9f748ba789

Full tutorial for 0.9 (3 min 35 s). It starts with why metadata matters (what your photos, documents and even file names give away), then covers downloading the app, cleaning, checking, blurring, and sharing:

https://github.com/user-attachments/assets/f3c14eab-18ac-46ef-bf9c-5ee980043a5c

## Contents

- [What it does](#what-it-does)
- [Download and install](#download-and-install)
- [Using Scrubber](#using-scrubber)
- [What gets cleaned](#what-gets-cleaned)
- [The blur tool](#the-blur-tool)
- [Settings](#settings)
- [Permissions](#permissions)
- [Known limitations](#known-limitations)
- [What's in this repository](#whats-in-this-repository)
- [FAQ](#faq)
- [Support the project](#support-the-project)
- [Feedback](#feedback)
- [Version history](#version-history)

## What it does

Scrubber removes GPS location, phone make and model, serial numbers, dates and times, editing software, hidden thumbnails, comments, author names and more. It cleans photos (JPEG, PNG, WebP, and HEIC, which is converted to JPEG), videos (MP4, MOV saved as MP4, and WebM), PDFs, and documents (Word, Excel, PowerPoint and OpenDocument). Photos embedded inside documents and PDFs are cleaned too.

You can clean one file or a whole batch. If you only want to see what a file gives away, Check only shows you without changing anything. Scrubber warns you when a file contains your location, and when a document has comments or tracked changes you might want to deal with before sending it.

Clean copies get random names like `photo_k7x3q9.jpg`, so the file name doesn't give anything away either. When you're done you can share them straight to WhatsApp, Signal, Gmail, Outlook, Messages or any other app, save them to your phone (Pictures/Scrubber or Download/Scrubber), or both. You can also start from another app: tap Share, pick Scrubber, and it cleans the file and takes you back when you're finished.

There's a blur tool for faces, number plates, addresses and anything else in the picture. Each box can be a blur, pixelation or a solid black box, and the hidden detail is thrown away rather than covered with a layer.

## Download and install

1. Download scrubber.apk from the [latest release](../../releases/latest). It's under Assets at the bottom of the release.
2. Open it on your Android phone. If Android asks, allow your browser or file manager to install unknown apps.
3. Open Scrubber and tap Clean files.

You need Android 8.0 or newer, and Android 9 or newer for HEIC photos.

If you use [Obtainium](https://github.com/ImranR98/Obtainium), you can add this page's address (`https://github.com/Project-Solutions-2026/Scrubber-App`) and it will tell you when a new version comes out. It never updates anything unless you choose to.

This beta is signed with a development key. A future version signed with a release key may need you to uninstall this one first. Scrubber doesn't store anything you'd lose, so that's safe to do.

On a computer, Scrubber is part of [Solutions Hub](https://github.com/Project-Solutions-2026/Solutions-Hub), a free desktop app for Windows and Linux. Add Scrubber from its Home page, then drop in files or whole folders. It works offline there too, and your originals are never changed.

## Using Scrubber

### Cleaning files

Tap Clean files and pick one or more photos, videos or documents. Scrubber checks them and lists what it found in each one: location, phone model, dates, author and so on. Files that contain your location are flagged at the top. Tap Clean, and each file gets a clean copy with a new random name. On the Done screen, choose Share to send them to any messaging or email app, Save to keep them on your phone, or Both.

### Starting from another app

In your gallery, file manager or anywhere else, tap Share and choose Scrubber. It goes straight to the check, cleans the files, and once you've shared or saved them, takes you back to the app you came from.

### Check only

Tap Check only on the home screen to see what a file gives away without changing anything. If you decide to clean it after all, tap Clean these.

### Renaming

Names are random by default. On the Done screen, tap Rename next to a file to give it a name of your own.

### Deleting originals

If you want the originals gone once the clean copies are saved, turn on Delete originals after saving in Settings. Android will ask you to confirm. Originals are only ever deleted after the clean copy has been saved.

## What gets cleaned

| File | What's removed | What's kept |
|---|---|---|
| JPEG photos | EXIF (GPS, phone model, serial numbers, dates, settings), XMP, IPTC, comments, hidden thumbnails, Motion Photo video and any other data tucked after the image | The picture itself, untouched and not re-compressed, the colour profile, and the rotation tag so it stays the right way up (optional) |
| PNG | Text chunks (software, author, comments), timestamps, EXIF | The picture and colour information |
| WebP | EXIF and XMP | The picture |
| HEIC | Everything, because it's converted to a clean JPEG | The picture |
| Videos | GPS location, phone model, dates, editing software and other tags | Video and sound, copied without re-encoding so no quality is lost, and the rotation |
| PDF | Author, title, subject, keywords, creator app, producer, dates, XMP metadata, document ID, and metadata in embedded photos | The pages, text and images |
| Word, Excel, PowerPoint | Author, last modified by, company, manager, template, editing time, revision count, custom properties, dates, and metadata in embedded photos. Internal file dates are reset | The content |
| OpenDocument | Author, generator, dates, editing time, custom properties, and metadata in embedded photos | The content |

Comments and tracked changes in documents are flagged but not deleted, because they're part of the content. If you don't want them seen, remove them in your office app first.

If you want to know more about metadata and why it matters, read [What is metadata?](docs/what-is-metadata.md)

## The blur tool

On the results screen, tap Blur on any photo, then drag over the part you want hidden. Pick a style for that box: Blur is a strong blur that can't be sharpened back, Pixelate uses large blocks, and Black box is solid black. Black box hides text completely, so use it for writing, numbers and signatures. Tap a box to change its style or delete it, and drag again to add another. When you're happy, tap Use this blur, and the blurred version is the one that gets saved when you clean.

The detail inside each box is thrown away, not hidden under a layer, so nobody can remove the blur later.

## Settings

File names can be random (the default), the original name, or you can be asked each time. You can keep originals or have them deleted after saving. High-quality HEIC conversion gives the best quality, and turning it off makes smaller files. Keep photos the right way up keeps only the rotation tag, and you can turn it off to remove that too. Go back after sharing returns you to the app you came from once you've shared or saved. Photos and videos are saved to Pictures/Scrubber, and documents to Download/Scrubber.

## Permissions

Scrubber has no permission to use the internet. It was removed on purpose so that no library can add it back. On Android 9 and older it asks for storage permission to save clean copies; newer versions of Android don't need it. Scrubber only sees the files you pick or share to it and can't browse your gallery on its own.

## Known limitations

- It's a beta, so please test it on copies of files you care about first.
- Text inside a photo, like a street sign or a name badge, isn't metadata. Use the blur tool for that.
- Video cleaning works on MP4, MOV and WebM. Other formats aren't supported yet.
- Password-protected PDFs can't be cleaned.
- Old Office formats (.doc, .xls, .ppt) aren't supported. Save them as .docx, .xlsx or .pptx first.
- Comments and tracked changes in documents are flagged but not removed.
- Very large videos (over 2 GB) may be slow or run out of space.
- Files that only exist in the cloud (Google Drive, OneDrive) need to download first.

## What's in this repository

| Path | What it is |
|---|---|
| `README.md` | This guide |
| `docs/what-is-metadata.md` | A plain-English guide to metadata: what it is, what it reveals, and how to check your own files |
| [Releases](../../releases) | The app itself, scrubber.apk |

## FAQ

**Does Scrubber upload my files anywhere?**
No. It has no internet permission, so it can't. Everything happens on your phone.

**Does it change my original photo?**
No. It makes a clean copy. The original stays as it is unless you choose to delete it after saving.

**Does cleaning make photos look worse?**
No. JPEG photos are cleaned without re-compressing, so every pixel stays the same. Only HEIC photos are converted, because most apps can't open HEIC anyway.

**Why does it rename my files?**
File names often give things away, like `IMG_20261214_183212.jpg` (the exact time) or `John_Smith_CV_final.docx`. Random names fix that. You can change this in Settings, or tap Rename on the Done screen.

**Don't WhatsApp and other apps already remove metadata?**
Some do, some don't, and it changes without notice. Email, cloud links, forums, marketplaces and "send as document" options often send the original file with everything in it. With Scrubber you don't have to guess.

**Can blurred parts be un-blurred?**
No. The detail inside the box is thrown away when the new image is made. For text, use Black box to be completely sure.

**Is it free?**
Yes. Download the APK from Releases and it's yours.

**Can I use it on my computer?**
Yes. Scrubber is in [Solutions Hub](https://github.com/Project-Solutions-2026/Solutions-Hub) for Windows and Linux.

**Can I use it on an iPhone?**
Not yet. On phones it's Android only for now.

## Support the project

Scrubber is free, with no ads, no tracking and no account. If you'd like to help keep it going, you can [donate in Bitcoin](https://github.com/Project-Solutions-2026/.github/blob/main/DONATE.md), or use the Sponsor button at the top of this page. It's always optional, and nothing in the app is locked behind paying.

## Feedback

Questions, ideas and bug reports go in [Discussions](../../discussions), which has sections for ideas, FAQ and bug reports. If you're reporting a bug, it helps to include your Android version and phone model, the type of file (for example "a JPEG from the camera" or "a Word document"), and what you did, what you expected and what actually happened.

Please don't attach files that still contain your own metadata. That's what Scrubber is for.

## Version history

**A note on this repository:** this repository was started fresh in December 2026 to clean up its history. Older releases are no longer available here, and the newest version includes everything listed below.

### 0.10 (beta)
- Minor bug fixes.

### 0.9 (beta), the first public test release
- Cleans photos (JPEG, PNG, WebP, HEIC), videos (MP4, MOV, WebM), PDFs and Office and OpenDocument files.
- Check only mode.
- Blur tool with blur, pixelate and black box styles.
- Random file names, share, save or both, batches, and sharing into Scrubber from any app.
- No internet permission, no trackers, no ads.
