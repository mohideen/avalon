# Avalon Test Plan Checklist

## 1) Avalon Home Page

- [ ] 1.1) Go to https://av-test.lib.umd.edu/
- [ ] 1.2) Verify UMD favicon, "Avalon" tab text, and SSDR environment banner
- [ ] 1.3.1) Click "Give Now" → verify "Giving to Maryland" page
- [ ] 1.3.2) Click "Privacy policy" → verify UMD Libraries privacy policy page
- [ ] 1.3.3) Click "Web Accessibility" → verify university web accessibility page

## 2) CAS Login

- [ ] 2.1) Click "Sign in" → verify redirect to CAS
- [ ] 2.2) Log in via CAS → verify email address, "Sign out" link, and success notification

## 3) Collection Creation

- [ ] 3.1) Navigate to "Manage | Manage Content" → verify "My Collections" page
- [ ] 3.2) Click "Create Collection" → verify "New collection" page
- [ ] 3.3) Fill in Name: "SSDR Test Collection", Unit: "Special Collections in Performing Arts" → click "Create Collection" → verify success notification

## 4) Item Submission

- [ ] 4.1) Click "Create an Item" → verify "Edit Media Object > Manage files" page
- [ ] 4.2) Upload a video file → verify video notification → click "Continue"
- [ ] 4.3) Fill in Name: "SSDR Test Item", Publication Date (YYYY-MM-DD) → click "Save and continue"
- [ ] 4.4) On Structure page, click "Continue"
- [ ] 4.5) Verify "UMD IP Manager" dropdown is populated → click "Save and continue"
- [ ] 4.6) Wait for conversion, click "Publish" → verify success notification
- [ ] 4.7) Click "Share" → verify handle URL format `https://hdl-test.lib.umd.edu/1903.1/<HANDLE_SUFFIX>`
- [ ] 4.8) Click "Request from Special Collections" → verify Aeon "New Duplication Request" opens with Title, Date, Catalog Record ID, and Location pre-filled → click "Cancel" and close tab

## 5) Access Token

- [ ] 5.1) Click "Edit" → verify "Edit Media Object > Access Control" page
- [ ] 5.2) Click "Create a new token" → verify access token form
- [ ] 5.3) Set "Access" to "Streaming and Download" → click "Save" → verify access token detail page
- [ ] 5.4) Copy token URL → open in private window → verify item page loads, video streams, and "Files" tab is visible
- [ ] 5.5) Click "Files" tab → download file → verify download succeeds
- [ ] 5.6) Click "Revoke" → verify status shows "Revoked"
- [ ] 5.7) Refresh private window → verify "Playback Restricted" panel shown and "Files" tab gone → close private window
- [ ] 5.8) Click "Access Tokens List" → verify "Access Tokens" page
- [ ] 5.9) Verify revoked token is not in default list → filter by "revoked" → verify token appears

## 6) robots.txt *(Kubernetes only)*

- [ ] 6.1) Go to https://av-test.lib.umd.edu/robots.txt → verify contents displayed

## 7) sitemap.xml *(Kubernetes only)*

- [ ] 7.1) Go to https://av-test.lib.umd.edu/sitemap.xml → verify sitemap returned

## 8) Item Deletion

- [ ] 8.1) Go to the item detail page
- [ ] 8.2) Click "Edit" → verify "Edit Media Object > Access Control" page
- [ ] 8.3) Click "Delete this item" → verify confirmation page
- [ ] 8.4) Click "Yes, I am sure" → verify home page shown with deletion notification

## 9) Collection Deletion

- [ ] 9.1) Navigate to "Manage | Manage Content" → verify "My Collections" page
- [ ] 9.2) Find "SSDR Test Collection" → click "Delete" → verify confirmation page
- [ ] 9.3) Click "Yes, I am sure" → verify "SSDR Test Collection" no longer in list
