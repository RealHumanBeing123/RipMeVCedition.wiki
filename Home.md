Welcome to RipMe VC Edition's wiki. 

## Sites that don't work:

Cloudflare or bot protection (403): Flickr, hentai-img-xxx, Newgrounds, SpankBang and VSCO (Browser cookie import is the only thing that can help, and only for sites you are logged in to).

Server error (5xx): FapDungeon, view-comic (Cloudflare error 525) and Yuvutu, so these sites are broken on their end.

Down or unreachable (11): Baraag, Fuskator, Motherless, Nfsfw, Smutty, Zizki, 2dgalleries, Porncomixinfo and most of Xhamster (410 or timeouts). FapDungeon is also in this group, and Erome returns 410 for some albums.

Login needed: Hentai-Foundry

Timed out after 150 seconds (2): Imagebam.

Closed/EoS (1): Bato says "THIS WEBSITE HAS BEEN CLOSED."

Dead sample links (404): Jagodibuja, Myhentaicomics, Tsumino, Shesfreaky, a Pornhub video, and the Delve and Konrad Okonski comics.

## Might work:

Test cleanup bug: a cleanup step crashed with a "dir is null" error and hid the real error for ArtStation, Artstn, Chevereto and Hitomi.

Rippers whose pages changed (3): FurAffinity scrap shows a "No images found" (another one of many sites that I don't have an account for).

Needs your API key: Rule34, twitter, tumblr (included my own), and instagram needs an API key and user ID from your accounts.

Unclear: Vk "failed to download a file" tests.

## Sites that work:

- imgur (single images and albums)
- twitter (needs an API key)
- tumblr (needs an API key)
- instagram (needs an API key)
- flickr (profiles only)
- photobucket (only shared links)
- 500px (single images & galleries)
- danbooru (can do single images and entire tags)
- mastadon (profiles and posts)
- tapas (chapter links only)
- manga-up.com (chapters only)
- tonarinoyj.jp (chapters only)
- gangnaonline.com (chapters only)
- ganma.jp (chapters only)
- comic-walker.com (chapters only)
- raw.senmanga.com (chapter and series)
- mangaz (chapter only) 
- [sankaku](https://forum.sankakucomplex.com/) (original forum website but can only do threads)
- [sankaku](https://sankaku.app/) (second version of the site that does AI image gen)
- reddit (uses browser cookies)
- deviantart (can only download single images and the first 10 in a gallery)
- mangagoku.com (series+chapters)
- manganato.gg (series+chapters)
- mangasushi.org (series+chapters)
- webtoons.com (series+chapters)
- weebcentral.com (series+chapters)
- nhentai.net
- erome
- doujiva.com (albums and series links)
- 4chan.org (threads only)
- gelbooru.com (tags and single posts)
- kemono.cr (only posts & the previews are the fall back if the full size doesn't load [site doesn't allow fullsize images as of 2026])
- coomer.st (only posts & the previews are the fall back if the full size doesn't load [site doesn't allow fullsize images as of 2026])
- pawchive.pw (only posts & the previews are the fall back if the full size doesn't load for whatever reason [site currently allows fullsize images])
- babepedia.com (profiles and posts)
- balbums.st/bunkr.cr (single images & galleries [it will try not to overload their servers so it doesn't get cutoff/rate limited])
- fapello.com (profile and single images)
- thefap.net (profile and single images)
- pawoo.net (profile only)
- leakgallery.com (profile & single posts, but images only due to the website blocking video downloads specifically)
- picazor.com (profile & single posts, but images only due to the website blocking video downloads specifically)
- reddxxx.com (community links + single image/video links)
- hotleaks.tv (profile & single posts, but images only due to the website blocking video downloads specifically)
- borntobefuck.com (single videos only in the highest quality, profile downloads blocked)
- pornerome.com (profiles and posts)
- xxxcoomer.com (profiles and posts)
- coomerfans.com (profiles and posts) 
- onlyfaphouse.com (profiles and posts)
- xmegadrive.com (video links only and in the highest quality)
- Xlecx
- Myhentaigallery
- hitomi.la (also accepts non-Latin characters in the URL)

Note: For manga, manhua, and manhwa websites the ripper might be slow to start because it has to find all of the chapters for a series first, and then it starts downloading things. The websites that say chapters only means that you cannot download the entire series, only whatever chapter(s) are currently available for free (always the newest one and usually the first 3 or 5).

## Removed support

GirlsOfDesire: Each link goes to a completely different website so a ripper has to be made for dozens if not hundreds of different websites.
XcartX: Merged with xlecx
Bato: Shut down
Tapas: End of service, website is shutting down in March of 2027 (it still downloads, so support will be removed after it's shut down).

## Testing

You can use ```check-sites.bat``` to see which of these websites fail in the current tests. If you have the log saving enabled, then you can send me your logs for things that don't work along with a saved .htm file of the page itself so I can try to fix it. If it's javascript related, then try to somehow save the .htm before the javascript runs to make it easier for me thanks. You can also open the network tab and give me the request/response after you either filter for ```API``` or ```graphql``` and do copy all on the information in that. 