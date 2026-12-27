HIMKAR PRODUCTIONS WEBSITE
==========================

WHAT'S IN THIS FOLDER
  index.html            the whole website (every page)
  videos/showreel.mp4   home-page showreel (1080p H.264, 4.5 MB)
  images/stills/        stills taken from your showreel (WebP), used across the site
  images/product/       product photography (placeholders now)
  images/model/         fashion photography (placeholders now)
  images/og.jpg         preview image when the link is shared (WhatsApp, LinkedIn, etc.)
  images/favicon.png, apple-touch-icon.png   browser and phone icons
  logos/                client logos (white PNG)
  robots.txt, sitemap.xml   for Google

EVERYTHING YOU EDIT IS IN ONE PLACE
  Open index.html in Notepad or VS Code and search for:  EDIT HERE
  The settings and content lists below are all there.

1) WHATSAPP (needed)
  const WHATSAPP='';   put your number with country code, digits only, e.g. '919876543210'
  While it's empty, every WhatsApp button stays hidden.

2) CONTACT FORM (works now, one activation step)
  Enquiries are sent through FormSubmit (free) to info@himkarproductions.com.
  The FIRST enquiry sent from the live site triggers an activation email from FormSubmit
  to info@himkarproductions.com. Open it and click "Activate Form". Every enquiry after that
  arrives in your inbox.
  If a send ever fails, the visitor is told plainly that nothing was sent, and is given an email link.
  (Optional) To use Web3Forms instead, paste its access key into FORM_KEY.

3) FILMS
  FILMS = the Work page. HOME_FILMS = which ones show on Home (by position, starting at 0).
  PERF_FILMS = Performance page. ECOM_FILMS = E-commerce section.
  Each film is a YouTube video ID, e.g. youtu.be/B_JhwO9SFbo  ->  yt:'B_JhwO9SFbo'

4) VERTICAL 9:16 ADS
  1080x1920 MP4 under 10 MB each in videos/reels/, then list them in VERTICAL:
    const VERTICAL=[{src:'videos/reels/bodyshop-ugc.mp4',brand:'The Body Shop',fmt:'UGC ad'}];
  Or use a YouTube Short: {yt:'SHORT_ID',brand:'Colorbar',fmt:'Reel'}
  8 or 12 videos fill the grid rows evenly.

5) PHOTOS (WebP)
  WebP, about 1600 px on the long side, quality 80 (squoosh.app is free).
  Replace images/product/product-01.webp ... and images/model/model-01.webp ... using the same names.
  More or fewer photos: change [1,2,3,4,5,6] in the PH line.
  E-commerce photos: add them to PHOTOS.ecommerce. The grid stays hidden while that list is empty.
  When real photos are in, set PHOTOS_ARE_PLACEHOLDERS=false.

6) FOUNDING MEMBER: PAYMENT TERMS
  FM_TERMS holds the payment terms and conditions shown on the Founding Member page.
  These are DRAFTS. Confirm or edit every line before going live.

7) PUT IT ONLINE: Cloudflare Pages (free) + your GoDaddy domain
  a. dash.cloudflare.com: Workers & Pages > Create > Pages > Upload assets
  b. Name it himkar-productions and drag in this whole folder. You get himkar-productions.pages.dev
  c. Check every page on your phone using that link.
  d. Add a domain: Cloudflare > Add a domain > himkarproductions.com > Free plan.
     Check the MX (email) records were copied. Then in GoDaddy: My Products > domain > DNS >
     Nameservers > Change > "I'll use my own nameservers", and paste Cloudflare's two nameservers.
  e. Once it shows Active: Pages project > Custom domains > add himkarproductions.com and www.himkarproductions.com
  f. To update later: Create new deployment and drag the folder in again.
  The sharing preview, sitemap and canonical link assume the site lives at https://himkarproductions.com/
  If you use a different address, search index.html for himkarproductions.com/ and change it.

8) LINKS FOR ADS
  /#performance      Performance & UGC
  /#d2c              Complete D2C solution
  /#white-label      White-label production for agencies
  /#founding-member  Founding Member Plan
  /#contact          Contact form
