# Govfoto

Govfoto makes ID and visa photos from a photo taken at home, for Canadian and
US documents.

## What the plugin is

The plugin connects Claude to Govfoto's MCP server at
`https://govfoto.com/mcp` and adds one skill, `govfoto-photo`, which tells
Claude how to use the server's tools: list the documents, make a photo for
one, check a photo's pixel size and file size against a document's upload
limits, compress a photo to a file size, and convert an iPhone HEIC photo to
JPG.

## Using it

Ask Claude for a photo for a document, such as "Make me a US passport photo".
Claude opens Govfoto's window, where you upload a photo, or take one on
govfoto.com. Govfoto measures the photo against that document's photo rules
and lists what passed and what to change. When nothing fails, it shows the
finished photo, watermarked, and a link to govfoto.com, where you choose a
digital download or printed copies.

Every photo is edited the same way: the background is replaced with plain
white, the whole picture is brightened slightly, and it is cropped and resized
to the document. An issuer can refuse an edited photo. Govfoto is not a
government service.

## What it sends

The plugin sends the document you choose and the photo you give it to
govfoto.com, and nothing else. There the photo is measured and kept as a
checked photo for the time our privacy page states
(https://govfoto.com/privacy). There is no sign-in.

## Support

hello@govfoto.com
