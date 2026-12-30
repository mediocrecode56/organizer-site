# Organizer privacy policy

Last updated: 30 December 2026

Organizer is a desktop app that runs on your own Windows PC. There is no Organizer server, account or analytics: nothing you do in Organizer is sent to the makers of Organizer.

## Google Drive

If you connect Google Drive (to send books to an e-reader running KOReader), Organizer asks Google for the `drive.file` permission, and for your email address so it can show which account is connected. With `drive.file`, Organizer can see and change only the files it created itself, kept in one folder named "Organizer". It cannot read, list or change any other file in your Drive.

What Organizer keeps in that folder: the books you choose to send, a list of those books, and one small file per e-reader with its reading progress, stars and highlights. A book is moved to Drive's trash once every linked e-reader has it.

How the data is used: only to move your books to your e-reader and your progress, stars and highlights back into Organizer on your PC. It is not sold, shared, used for advertising, or used to train AI models.

Where the permission is kept: Google's permission token is stored encrypted on your PC (protected by Windows), and a copy is written to the e-reader you link so it can sync on its own. That copy is not encrypted. The token is sent only to Google.

How to stop: press "disconnect Google Drive" in Organizer's e-reader window, or remove Organizer at https://myaccount.google.com/permissions. This also stops the linked e-readers. The files in the "Organizer" folder stay in your Drive until you delete them.

Organizer's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Everything else

Your library (files, tags, ratings, notes, highlights, settings) is stored on your PC. When you tidy up a book, its title, author and ISBN are sent to openlibrary.org to look up its details and cover. Nothing else is sent.

## Contact

Questions: open an issue at https://github.com/mediocrecode56/organizer-site/issues.
