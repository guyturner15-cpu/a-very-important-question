# a-very-important-question

Two tiny one-page sites live here:

- `index.html`: the joke lunch invitation (sections 1 and 2 below).
- `for-stink/`: the lilies (section 3, at the end).

The invitation is a tiny one-page joke (`index.html`). Everything is in that one file: inline CSS and JS, no build step, no frameworks.

## 1. Get the email working (Web3Forms, free)

1. Go to <https://web3forms.com>, type your email into **Create your Access Key**, and submit.
2. Web3Forms emails you an access key that looks like `a1b2c3d4-....`.
3. Open `index.html`, find this line near the top of the `<script>`, and paste your key in:

   ```js
   const WEB3FORMS_ACCESS_KEY = "YOUR_ACCESS_KEY_HERE";
   ```

The key only lets this page send email **to you**, so it's fine for it to be public. Your email address never appears in the page.

When she taps **go**, the page posts only her time, her food and a UTC timestamp, with the subject `she said yes 💜`. If she goes back and changes her picks, it sends the update. While the key is still the placeholder, nothing is sent and the page shows "screenshot this and send it to me 😌".

Check your spam/promotions folder for the first email.

### Fallback: Formspree

Web3Forms' free plan may block sites hosted on `github.io`. If emails don't arrive, switch to Formspree:

1. Sign up at <https://formspree.io> and create a form. Its endpoint looks like `https://formspree.io/f/abcdwxyz`.
2. In `index.html`, paste it into `FORMSPREE_ENDPOINT` and set the Web3Forms key to `""`:

   ```js
   const WEB3FORMS_ACCESS_KEY = "";
   const FORMSPREE_ENDPOINT = "https://formspree.io/f/abcdwxyz";
   ```

Formspree is only used when the Web3Forms key is empty. It gets the same three fields and subject line. If both are empty, nothing is sent and she sees the screenshot line.

## 2. Put it online (GitHub Pages)

1. Merge this branch into `main`.
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, then pick **Branch: `main`** and **folder: `/ (root)`**, and click **Save**.
4. After a minute or two the site is live at <https://guyturner15-cpu.github.io/a-very-important-question/>.

The page sets `noindex` so search engines skip it. The link preview shows "a very important question" / "for stink only".

### Alternative: Netlify Drop

Go to <https://app.netlify.com/drop> and drag in a folder that contains `index.html`. You get a `*.netlify.app` link right away. Create a free account to keep it, because unclaimed drops expire after about an hour.

## 3. for stink (the lilies)

`for-stink/index.html` is the gift page. Like the invitation, it is one file with inline CSS and JS, no build step and no external requests. Two pictures sit next to it: `door.jpg` is the link preview (Dexter at the door, so the flowers stay a surprise), and `still.jpg` is a still of the bouquet that only shows if her browser can't run WebGL.

What happens: a terminal types "hi stink", Dexter sits by the button, and pressing enter starts a code rain. The rain settles into the real flower code (`bloom.js`, in the left panel), and that code runs and draws three stargazer lilies stroke by stroke. Then the flowers sway, a tap or drag sends a gust, and the last lines fade in.

- **Link:** once `main` is published on GitHub Pages (section 2), it's at <https://guyturner15-cpu.github.io/a-very-important-question/for-stink/>.
- **Music (optional):** put an mp3 called `song.mp3` in `for-stink/`. It fades in when she presses enter, and a small mute button appears in the top right corner. Without the file the page stays quiet.
- **Reduce Motion:** if her phone has Reduce Motion on, she skips the rain and the drawing and gets the finished bouquet, swaying gently.
- **Link preview:** `og:image` and `twitter:image` in the `<head>` use the GitHub Pages address. If you host the folder somewhere else, change those two to the new address so the preview keeps its picture. Apps like Instagram remember a link's preview for a while, so if an old preview sticks, add something to the end of the link (for example `?from=dexter`) to get a fresh one.
- **Netlify Drop:** drag the `for-stink` folder itself (not the whole repo) onto <https://app.netlify.com/drop>.
