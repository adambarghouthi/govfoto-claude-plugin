---
name: govfoto-photo
description: Make a passport, visa or ID photo with Govfoto from a photo taken at home, for Canadian and US documents. Use when someone wants a passport, visa, PR card or citizenship photo, wants to check a photo's size for an online form such as the DS-160, needs a photo under a file size, or has an iPhone HEIC photo to turn into a JPG.
---

# Making an ID photo with Govfoto

## 1. Find the document

If the person named it, use its id, such as `us-passport` or
`canadian-passport`. If you are not sure which document they mean, call
`list_documents`, which gives every document with its photo size, background
and page, and ask them to pick one.

## 2. Get the photo

- **A photo attached in this chat:** call `make_photo` with the document and
  the photo. Where `make_photo_from_file` is offered, use it for an attached
  file instead.
- **No photo yet:** call `make_photo` with only the document. Its window has
  an "Upload photo" button and, where the chat has no camera of its own, a
  "Take photo" button that opens the camera on govfoto.com.
- **An address of a photo:** give `make_photo` the https address.

## 3. Read the result

`make_photo` lists every check it ran.

- **Something failed:** say what to change, in the check's own words, and ask
  for another photo.
- **Nothing failed:** the reply has the finished photo, watermarked, and a
  link. The person opens the link to finish on govfoto.com, where they choose
  a download or prints.

## 4. A form refused a photo, or a file needs changing

- **"Is it the right size?" or an upload was refused:** `check_photo_size`
  with the document and the photo. It reports pixel size, shape and file size
  against that document's upload limits.
- **The file is too large:** `compress_photo` with the largest size wanted,
  in kB.
- **An iPhone HEIC photo:** `convert_heic` returns a JPG.

These three work on the file only: for a photo made to the document, use
`make_photo`.
