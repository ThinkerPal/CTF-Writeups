# Lock and Unlock

- Category: Forensics
- Points: 300 

## Challenge Description:
[Challenge Description]

## Files Attached:
[If any, list them here - paste source code but link binaries]

## Solution:

### Tools used:
- FTK
- Chrome
- Fakenet-NG

We are given an `ad1` image, which, after poking around, has some data in the `Wire` messaging app's `AppData\Roaming` directory, as well as a encrypted sqlite3 database in a `db` folder on the Desktop named `members_list.db`

I did not find this article until I was trying to retrieve the image sent in the conversation, but this article has almost everything of what is needed to get this flag: [Forensics Analysis of Wire Messenger in Windows OS](https://velog.io/@hunjison/Forensic-Analysis-of-Wire-Messenger-in-Windows-OS)

Since the Wire Desktop app is an electron app, it uses the IndexedDB which can be found in the `IndexedDB` folder. Inside, there is a folder labelled `https_app.wire.com_0.indexeddb.leveldb`. Since IndexedDBs are origin-locked, we need to emulate an environment such that the Chrome Browser thinks its visiting `https://app.wire.com` in order for it to load the IndexedDB and allow us to view the data within.

### You may be wondering, why not use the leveldb parsers available on GitHub?
The `leveldb` uses the `ldb_cmp1` comparator implemented by Chromium-backed leveldb implementations that are not implemented in most leveldb parser tools. Hence, the only way I managed to explore the data was to use Chrome to load it

We can export the `IndexedDB` and `Service Worker` Folders from the disk image (foreshadowing here) and load it in a Chrome profile in the `<chromeprofile>/Default/<Folders>` path.

We can then use openssl to generate a certificate for `app.wire.com` and turn on Fakenet to redirect all traffic to ourselves

Browsing to `https://app.wire.com`, we can now see that the indexeddb has data when we visit the `Applications` Tab in Chrome Devtools. After looking around at the `events` table, I finally saw something interesting in the conversation as seen below

![](./messages.png)

There appears to be an image sent regarding some sort of data/script, which might prove interesting for us. At this point, I found the article linked above, which mentions how to decrypt attachments sent in a Wire private message. First, the correct file was identified (by the filesize)

![](./correct-file.png)

The message event has the otr_key that is used as the encryption key for the image. The encrypted image can be retrived from the above file, where the first 0x18 bytes are teh header, followed by the URL and then the photo, before the end of file signature which is `D8 41 0D 97`. Extracting the bytes into its own file, we can then decrypt the image with the following parameters

- The first 0x10 bytes in the extracted bytes is the IV, so we remove that
- The key used is the otr_key, which needs to be converted from decimal to hex
- The data is the rest of the bytes retrieved.

![](./cyberchef-decrypt.png)

Using AES-CBC mode to decrypt the image and then rendering it, we can see that the original image is actually the code used for producing the `members_list.db` file, and contains the password required to open the databse.

![](./decrypt_db.jpg)

Using DB Browser for SQLCipher and the password obtained, we can finally open `members_list.db` and find the vvip as seen below:

![](./vvip.png)
## Flag:
`CDDC2025{j4ckp07777}`