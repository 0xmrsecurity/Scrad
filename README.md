# Scrad+
 
A JavaScript bookmarklet that discovers **URL endpoints** and finds **Important keywords** in the source code of live websites.

> [!TIP]
>  Updated File [Scrad+](https://github.com/0xmrsecurity/Scrad/blob/main/Scrad%2B.js)
 
> [!NOTE]
> Scrad+ has been updated with new features.
 
<details open>
<summary><b>Tool Overview</b></summary>
 
<br>
 
> **Language:** `JavaScript` &nbsp;|&nbsp; **Type:** `Bookmarklet`
>
> **Features:** `Endpoint Discovery` and `Keyword Finder`
>
> **Objective:** Scrad+ scans a page's source code and JavaScript files for URL endpoints using regular expressions. It also flags lines containing keywords such as API keys, Cognito configuration, client IDs and secrets, for manual review.
 
</details>
 
## Features
 
- Extracts absolute and root-relative URLs, grouped by path or as external
- Searches inline scripts, page HTML and loaded script files for keywords
- Shows each matching line once, with its source and all matched keywords
- Trims very long (minified) lines around the match
- Displays results in an overlay on the current page
 
## Proof of Concept
 
Tested on my own website, `0xmr.qzz.io`.
 
<img width="1199" alt="Scrad+ results on the test website" src="Img/Scrad%2B.png" />
 
## Setup (Firefox)
 
### 1. Open the bookmarks sidebar
 
Press <kbd>Ctrl</kbd> + <kbd>B</kbd>.
 
### 2. Select a bookmark
 
Pick any existing bookmark to reuse (this example uses **Kali Docs**). Its URL will be replaced, so don't choose one you need.
 
<img width="1199" alt="Selecting a bookmark" src="Img/step2.png" />
 
### 3. Edit the bookmark
 
Right-click it and choose **Edit Bookmark…**
 
<img width="1199" alt="Edit Bookmark menu option" src="Img/step3.png" />
 
### 4. Add the Scrad+ code
 
Paste the Scrad+ code into the **URL** field and rename the bookmark to `Scrad`.
 
<img width="1199" alt="Pasting the code into the URL field" src="Img/step4.png" />
 
### 5. Save and run
 
Save the bookmark, open a website (for example, `0xmrsecurity.github.io`) and click the **Scrad** bookmark.
 
<img width="1199" alt="Running the Scrad bookmark" src="Img/final.png" />
 
### 6. View the results
 
The results appear within a few seconds. Pages with many or slow script files can take up to about 15 seconds.
 
<img width="1199" alt="Scrad+ results" src="Img/scrad.png" />
 
## Limitations
 
- Script files blocked by CORS are skipped.
- Only scripts present in `<script>` tags at the time of the scan are fetched.
- A keyword match is not proof of a vulnerability. Verify each finding manually.
 
## Disclaimer
 
> [!WARNING]
> Use this tool only on applications you own or have written permission to test.
 
