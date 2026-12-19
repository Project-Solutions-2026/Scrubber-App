# What is metadata?

A plain-English guide to the hidden information in your files, and why it matters.

[Back to Scrubber](../README.md)

## The short version

Metadata is information about a file that's stored inside it, which you don't normally see. Your phone and your apps add it automatically. It's useful while the file stays with you (it's how your gallery knows where and when a photo was taken), but when the file leaves your hands, the metadata goes with it.

A single photo can tell a stranger exactly where you were, to within a few metres, the date and time to the second, which phone you own and sometimes its serial number, and what software edited it. A single Word document can tell them your full name, who else edited it, your company and manager, and how long you spent writing it.

## Photos

Photos store metadata in a few standard formats. The main one is EXIF.

| What | Example | Why it matters |
|---|---|---|
| GPS location | 51.50721, -0.12758 | Can point to your home, your child's school or your workplace |
| Date and time | 2026:12:14 18:32:12 | Shows your routine and when you're away |
| Phone make and model | Samsung SM-S928B | Narrows down who took it |
| Serial numbers | Lens or body serial | Can link different photos to the same device |
| Camera settings | f/1.8, 1/120 s, ISO 400 | Mostly harmless, but adds to a fingerprint |
| Software | Lightroom 9.1 | Shows what you use to edit |
| Thumbnail | A small copy of the photo | Can still show the original after you crop or edit the main picture |

There's more besides EXIF. Editing apps add XMP, which can hold edit history, ratings, names and keywords. Photographers and news agencies use IPTC, which can hold the creator's name, copyright, address and captions. Some phones hide a short video inside the photo file (Motion Photos and Live Photos), which can show more than the still does. And screenshots and edited PNG images can carry the software name, the author and comments in text chunks.

The thumbnail deserves a special mention. When you crop a photo, some apps only change the main picture and leave the old thumbnail inside the file, so anyone who pulls the thumbnail out sees exactly what you cropped away. Scrubber removes the thumbnail entirely.

## Videos

Video files carry much the same information as photos: the GPS location where recording started, the date and time, the phone make and model, and the editing software. Some also have a title, comment or author field.

## Documents

Word, Excel and PowerPoint files (.docx, .xlsx, .pptx) are really zip folders with several files inside, and some of those files are only there to describe the document.

| What | Where it comes from |
|---|---|
| Author | Your name from Office or your Windows account |
| Last modified by | The last person who saved it |
| Company and manager | Your Office or work account settings |
| Created and modified dates | When the file was made and last saved |
| Total editing time | How many minutes the file was open for editing |
| Revision number | How many times it was saved |
| Template | The template it was made from, sometimes with a file path |
| Custom properties | Anything your company's systems add |
| Embedded photos | Photos you pasted in keep their own GPS and EXIF |

Some things aren't strictly metadata but can still give you away: comments in the margin with the commenter's name, tracked changes that keep deleted text and who deleted it, hidden rows, columns and sheets in spreadsheets, and speaker notes in presentations.

Scrubber removes the metadata and warns you about comments and tracked changes. Those are part of the document's content, so remove them in your office app first. In Word, that's Review, Accept all changes, then Delete all comments.

OpenDocument files (.odt, .ods, .odp) work the same way, with their own metadata file.

## PDFs

PDFs keep metadata in two places. There are the document information fields (title, author, subject, keywords, the app that created it, the app that made the PDF, and dates), and there's an XMP block, which often repeats the same details and can hold more. PDFs also have a document ID that can link different versions of the same file together, and photos inside a PDF keep their own EXIF.

## File names

The name of a file is easy to forget about. `IMG_20261214_183212.jpg` gives the exact date and time. `PXL_20261214_183212.jpg` also shows it came from a Pixel phone. `Screenshot_20261214-183212_WhatsApp.jpg` shows the app as well, and `Jane_Smith_CV_final_v3.docx` gives away your name.

That's why Scrubber gives files random names by default, like `photo_k7x3q9.jpg`.

## What it has given away before

Photos sold or posted online with GPS still inside have led people straight to the seller's home. Journalists and activists have been located because a photo they published still carried its location. Leaked documents have been traced back to their author through the Author and Company fields, and supposedly anonymous reports have been linked to a particular organisation through a template path or a last-modified-by name. Cropped photos have revealed faces, names and screens that were cut out, because the original thumbnail was still inside.

You don't need to be a journalist for this to matter. Selling something online, posting in a forum, emailing a CV or sending a photo to someone you've just met are all everyday moments where a file can say more than you meant it to.

## Do apps remove it for me?

Sometimes. It varies from app to app, and apps change without telling you.

| Where you share | What usually happens |
|---|---|
| WhatsApp, Signal or Telegram, sent as a photo | Most metadata removed, and the photo is recompressed |
| WhatsApp or Telegram, sent as a file or document | The original is sent with everything in it |
| Email attachments | The original is sent with everything in it |
| Cloud links (Google Drive, Dropbox, OneDrive) | The original is shared with everything in it |
| Forums, marketplaces, small websites | It varies, and many keep it |
| Bluetooth, Nearby Share, USB | The original is sent with everything in it |

If you're not sure, clean it first. It only takes a few seconds.

## How to check your own files

In Scrubber, tap Check only and pick a file. It shows what's inside without changing anything.

In Google Photos or your phone's gallery, open a photo and swipe up (or tap the info button) to see its date, phone and location. On Windows, right-click a file and go to Properties, then Details. On a Mac, open it in Preview and choose Tools, then Show Inspector. In Microsoft Office, File, then Info shows the author, company and dates, and Check for Issues, then Inspect Document finds comments, hidden text and more.

## What cleaning can't do

Cleaning removes the hidden information, but it can't change what's actually in the picture or the document. A street sign, house number or landmark in the background, your face, a name badge, a car's number plate, a reflection in a window, or the text of a document all stay exactly as they are.

For things in the picture, use Scrubber's blur tool. Black box is the safest option for text, because it hides it completely.

## Good habits

Clean anything you share outside close friends and family. In messaging apps, send photos as photos rather than as files, or clean them first. If you never use it, turn off location in your camera app. Check documents for comments and tracked changes before you send them, and look at the background of a photo, not just the subject. Rename files before sending them, or let Scrubber do it for you.

[Back to Scrubber](../README.md)
