# Snapchat Memories export checker · Mendroll

**Which photos are missing from my Snapchat download?** Check one group of ZIPs for missing originals and damaged files, or compare two downloads from the same account to see what the second one can supply. Works in a desktop browser. No login or media upload.

[Try the free checker](https://mendroll.prettylace32.chatgpt.site/?from=github) · [View a sample CSV](./expected.csv) · [中文说明](./README.zh-CN.md)

![Synthetic comparison showing two missing originals, one missing overlay and one conflicting copy](./checker-report.png)

## Try it without sharing anything

- **Online** — Open the [checker](https://mendroll.prettylace32.chatgpt.site/?from=github) and click **Try a sample**. All ten rows are fictional.
- **Offline** — From this repository select **Code → Download ZIP**. Extract that package, then open `Mendroll-Check.html` in a current desktop browser. You can disconnect from the internet. The two sample ZIPs stay zipped.
- **Reproduce the screenshot** — Put [A](./A-mydata~10001.zip) in the first box and [B](./B-mydata~20001.zip) in the second, turn on file integrity checking, then compare. Select **Full CSV** to compare your results with [expected.csv](./expected.csv).

## Why the file count can be misleading

One Memory may have a photo or video and a separate transparent image for text or stickers. File extensions and dates alone can be misleading. Look for the same media ID in both filenames.

| Sample day in August | What you can see | What to do |
| --- | --- | --- |
| 4 | A has the overlay. B has the original. | Keep both files together. |
| 5 | A has the photo. B has an additional overlay. | Keep the overlay. It can hold the caption. |
| 6 | Only B has the files for this entry in A's index. | Check the preview and copy both files. |
| 8 | Neither ZIP contains the original. | Check other download parts or request the date range again. |
| 9 | Two files with the same ID differ. | Inspect both versions before deciding what to keep. |

The sample has **3 patchable entries**, 1 missing, 1 to review, 1 only in B and 4 already in A. Three entries would require copying four files. The original and its overlay stay separate.

## Check your own archive

1. Use [Snapchat My Data](https://help.snapchat.com/hc/en-us/articles/7012305371156-How-do-I-download-my-data-from-Snapchat) to request Memories and include JSON when available. Keep all parts of a single export together.
2. Choose all the ZIPs from the first request in A. If you have another request covering the same dates, put all its parts in B. Leave the Snapchat ZIPs packed.
3. Check warnings before trusting a result. Use the **Full CSV** to find the source ZIP and filename. A1 and B1 mean the first ZIP selected in each group. Copy missing files into a new folder and keep the original backups.

**When to skip the paid download** — For a handful of files, locating them manually using the free CSV may be enough. If there are no matching files in B, buying anything here will not help. For many matches, the optional [full offline edition ($5 once)](https://haozyan.gumroad.com/l/mendroll?utm_source=github&utm_medium=readme&utm_campaign=mendroll_launch&utm_content=bulk) saves the matched files in a new ZIP.

## Limits and privacy

- Stable media IDs are required for automatic matching. Export layouts vary. This early version has been tested with synthetic files.
- The checker cannot retrieve deleted or unbacked Snaps, confirm the number in your cloud account, or flatten captions into photos. Files over 512 MiB are flagged. Browser support affects previews.
- The offline HTML includes the checker and [zip.js 2.29.0](./zip.js-LICENSE.txt). It runs locally. The hosted version needs a page request. Neither version asks for your Snapchat credentials.
- For bug reports, share only the browser version, a short description and a made-up example. Keep ZIPs, CSVs, media IDs, download links, photos and videos private.

Independent tool. No affiliation with Snapchat or Snap Inc.
