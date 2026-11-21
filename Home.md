Welcome to the RipMeVCedition wiki!

Sites that don't work right now (you can use ```check-sites.bat``` to see which of these fail in the current tests):

## Sites blocking or are unreachable (not fixable in the code)

Cloudflare or bot protection (403): Flickr, hentai-img-xxx, Newgrounds, SpankBang and VSCO (Browser cookie import is the only thing that can help, and only for sites you are logged in to.)

Server error (5xx): FapDungeon, view-comic (Cloudflare error 525) and Yuvutu, so these sites are broken on their end.

Down or unreachable: Baraag, Coomer, Fuskator, Motherless, Nfsfw, Smutty, Zizki, 2dgalleries, Pichunter, Porncomixinfo and most of Xhamster (410 or timeouts). FapDungeon is also in this group, and Erome returns 410 for some albums.

Login needed: Hentai-Foundry, and Gelbooru's API.

Timed out after 150 seconds: E621 (3 tests) and Imagebam.

Closed: Bato says "THIS WEBSITE HAS BEEN CLOSED."

Dead sample links (404): Jagodibuja, Myhentaicomics, Tsumino, Shesfreaky, a Pornhub video, and the Delve and Konrad Okonski comics.

Imgur's API returns 404, probably because Imgur blocks your region.

The Reddit .json pages and Redgifs search also return 404 without being logged in. You said Reddit is already fixed, so I left it.

Twitter/X: all four tests fail because X refuses the old developer API. Instagram fails for the same kind of reason, because it changed its website.

## Fixed in the code:

Webtoons: URLs with categories like super-hero were rejected.

GirlsOfDesire: the link pattern could never match, so every gallery link failed.

Myhentaigallery: image addresses containing spaces caused "Illegal character in path". I fixed this for every ripper that downloads from a web page.

Xlecx and Xcartx: they now accept the .com, .org and .one addresses, since the site moved to xlecx.one.

Test cleanup bug: a cleanup step crashed with a "dir is null" error and hid the real error for ArtStation, Artstn, Chevereto and Hitomi. Their next run will show why they actually fail.

Left alone for now:

Rippers whose pages changed (21): Mastodon, Pawoo, Thechive, Tapastic, Furaffinity scraps, Cfake, Vidble and others show "No images found".

Broken data lookups: Mangadex, Photobucket and 500px get HTML where they expect data.

Login required: Sankaku and Deviantart.

Needs your key: Rule34 needs an API key and user ID from your Rule34 account.

Unclear: the Tumblr, Vk and Danbooru "failed to download a file" tests.

Unexplained failures: the Nhentai tag-blacklist test fails with an unexplained null, and the YouPorn ripper gets an "Index 0 out of bounds" error.