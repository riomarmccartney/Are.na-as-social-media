# App Store listing and review checklist

Everything App Store Connect asks for that isn't in the build. Building and
uploading is covered in [`RELEASE.md`](RELEASE.md).

## Before the first submission

- [ ] **Decide on the icon and look (see "Review risks" below).** The icon is
      half of the Are.na mark.
- [ ] **Decide on user-generated content (see "Review risks").** Other
      people's blocks and comments are shown with no way to report or hide them.
- [ ] Are.na OAuth app registered at <https://www.are.na/developers/oauth/applications>
      with redirect URI `arenapost://oauth/callback`. Its client ID is the
      `ARENA_CLIENT_ID` repository variable.
- [ ] App record created in App Store Connect (bundle ID
      `studio.upcoming.arenapost`). The name **Chirp** may already be taken.
      If it is, App Store Connect says so when you create the record.
- [ ] The release workflow is on `main`. The Actions tab only offers manual
      workflows from the default branch.
- [ ] A demo Are.na account for App Review (see "App Review information").
- [ ] Screenshots taken (see "Screenshots").
- [ ] First build uploaded with the release workflow and tested in TestFlight
      with a real Are.na account: sign-in, posting each block type, editing,
      comments, the widget and comment notifications.

## App information

| Field | Value |
| --- | --- |
| Name | Chirp |
| Subtitle (30) | Post to your Are.na channel |
| Primary category | Social Networking |
| Secondary category | Productivity |
| Content rights | Doesn't contain, show or access third-party content: **No**. It shows Are.na content the user has access to. |
| Privacy policy URL | <https://chirp-ios.vercel.app/privacy> |
| Support URL | <https://chirp-ios.vercel.app> |
| Marketing URL | <https://chirp-ios.vercel.app> |
| Copyright | 2026 (your name or company) |
| Price | Free |

Support contact on the site and in the privacy policy:
moshimoshi@upcoming.studio.

## Website

`site/` is a static page with the app description, icon and privacy policy. It
is the Vercel project `chirp` in the upcoming studio team (root directory
`site`), served at <https://chirp-ios.vercel.app>. It is connected to this
repository: pushes to `main` go live, and pull requests get a preview link.

The privacy policy in `site/privacy/index.html` is the only copy. It is also
linked from the app (Settings → About → Privacy policy). Keep it in step with
`Chirp/Resources/PrivacyInfo.xcprivacy` and the App Privacy answers below.
Change the "Coming soon" line in `site/index.html` to an App Store link once
the app is live.

## Version text

**Promotional text (170)**

> Open, type, post. Chirp turns one Are.na channel into your own feed: text, links, photos and video, each saved as a block.

**Description**

> Chirp is the quickest way to post to Are.na.
>
> It opens straight to a blank post with the keyboard up. Type a thought, paste a link, or add a photo, video or file, then tap Post. Each post becomes one block in the Are.na channel you choose.
>
> • Text, links, images, video and files, each saved as the right kind of block
> • An attached file's name becomes the block title, and your text its description
> • Browse the channel as a grid of one, two or three columns
> • Edit and remove your blocks, and read and reply to comments
> • Get notified when someone comments on your posts
> • Save any post as a 9:16 story image
> • Home Screen and Lock Screen widgets to start a post in one tap
> • Removes photo location before upload, unless you turn that off
> • Light and dark mode
>
> Chirp needs an Are.na account. It isn't made by Are.na.

**Keywords (100)**

```
microblog,journal,moodboard,notes,blog,scrapbook,collect,links,photos,channel,blocks,post,diary
```

Keywords leave out "Are.na" and "Instagram": App Review rejects other
companies' names in keywords (guideline 2.3.7). The subtitle and description
name Are.na only to say what the app works with.

**What's New**: leave empty for the first version.

## Screenshots

iPhone only (`TARGETED_DEVICE_FAMILY = 1`), so one set is enough:
**6.9" display, 1320 × 2868** portrait. App Store Connect scales it down for
smaller iPhones. Use 3 to 10 shots, e.g.:

1. Composer with text typed (the home screen)
2. Composer with a photo attached
3. Channel grid (two columns)
4. Block detail with comments
5. Home Screen and Lock Screen widgets
6. Dark mode

Take them in the iPhone 17 Pro Max simulator with **⌘S**. Use a channel with
your own content, so no one else's work or name is in the screenshots.

## App Privacy

Answer **"No, we do not collect data from this app."**

Chirp has no server, analytics or third-party SDKs. Sign-in, posts and
comments go from the device to the user's own Are.na account. Apple's
definition of "collect" covers data sent to the developer or their partners,
not to a service the user signs in to themselves. This matches
`Chirp/Resources/PrivacyInfo.xcprivacy`; change both together if that ever
changes (e.g. adding crash reporting).

## Age rating

| Question | Answer |
| --- | --- |
| All content categories (violence, sexual content, profanity, drugs, gambling, horror, medical…) | None |
| Unrestricted web access | No. Links open in Safari, not in the app. |
| User-generated content | **Yes** |
| Messaging and chat | **Yes**: comments |
| Advertising | No |
| Age assurance / parental controls | No |

## App Review information

- **Sign-in required:** yes. Enter the username and password of a demo
  **Are.na** account in the sign-in fields. Give it a channel that already has
  a few blocks and a comment, and set it as the default channel before
  submitting.
- **Contact:** your name and phone, email moshimoshi@upcoming.studio.
- **Notes:**

> Chirp is a client for Are.na (are.na), a service for collecting and connecting content. Sign in with the demo Are.na account above: tap "Sign in with Are.na" and enter the credentials on Are.na's own sign-in page.
>
> After signing in, the app opens to the composer. Type text or attach a photo and tap Post; the post is saved as a block in the channel shown at the top. The grid button shows the channel's blocks. Long-press a block to edit, remove or save it as a story image. Comments can be read and added from a block's detail view.
>
> Comment notifications are local notifications scheduled by background app refresh; Are.na has no push service, so they may take a while to appear. The app has no server of its own.

## Review risks

These could get the app rejected. They need a decision, not just a setting.

### Are.na's mark and look (guidelines 5.2.1 and 4.1)

The icon is half of the Are.na logo (`scripts/make-app-icon.swift`), and the
app copies Are.na's visual style. App Review rejects apps that use another
company's logo or look like their official app without permission. The
description already says Chirp isn't made by Are.na, but that doesn't cover
the icon. Options:

- Get written permission from Are.na (they can be reached via are.na), and
  attach it in the App Review notes.
- Or draw an icon of your own.

### User-generated content (guideline 1.2)

The grid shows everyone's blocks in a channel, and comments come from other
people. Apps that show user-generated content must offer:

1. a way to report objectionable content,
2. a way to block abusive users,
3. a way to filter objectionable material, and
4. published contact information.

Chirp has the contact email (on the support page) and lets you delete your
own comments. Are.na's API only lets a comment's author delete it, and has no
report or block endpoints, so the rest would have to be built in the app. It may pass as a personal posting tool, but
reviewers often apply 1.2 to anything with comments. The smallest fix would be:

- a **Report** action on blocks and comments that opens Are.na's report flow
  or an email,
- a **Hide this person** action that hides their blocks and comments on this
  device,
- the contact email on the support page.
