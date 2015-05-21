This is the current roadmap for the project. Note that this is probably going to shift and change **a lot** before it ever gets past the next couple versions. Also, as it gets further out, it is going to get more high level.

## Table of Contents
 * [Future](#future-releases)
   * [v.1](#version-0.1)
   * [v.2](#version-0.2)
   * [v.3](#version-0.3)
   * [v.4](#version-0.4)
   * [v.5](#version-0.5)
   * [v.6](#version-0.6)
   * [v.7](#version-0.7)
   * [v.8](#version-0.8)
   * [v.9](#version-0.9)
   * [v1.0](#version-1.0)
 * [Features to be Scheduled](#to-be-scheduled)
 * [Release History](#release-history)

## <a name="future-releases"></a>Future releases

### <a name="version-0.1"></a>Version 0.1
**Single account inbox list mail**. Email will not be rendered yet, but the headers for messages can be seen only for the inbox

 * Welcome Screen
 * Single account adding
 * Password Prompt at start up
 * List of email details in primary pane
 * Inbox loads from server
 * Inbox updates from server when new message is received

### <a name="version-0.2"></a>Version 0.2
**Single account multi-folder list mail**. No rendering of email, but the user can list email in each of the folders and switch between folders which will list it for the given account.

 * Visual folder switching
 * Switching folders show emails from that folder
 * Folder list pulled from server and displayed in UI
 * All folders update from server
 * Folders display unread count
 * Folders show new messages when received

### <a name="version-0.3"></a>Version 0.3
**Single account read-only email client**. Should pull down the folders, and be able to list and read email for a single account. This will include rendering E-mail as HTML and or plain-text depending on the header parsing. Already have a library for this, but will need to sandbox things with an `<iframe>` rendering

 * Displays email contents in primary pane
 * Renders HTML and plain-text emails based on headers
 * Rendering sandboxed and not allowed access to Node functionality. No JS
 * Inline attachments are rendered in the email
 * Email attachments are downloadable
 * External images and content are not loaded (configurable in the future)

### <a name="version-0.4"></a>Version 0.4
**Single account read-write email client**. Can add an SMTP server to send email. Also needs an editor (likely just a library) and a context for that. Simple context is acceptable for this release, as opposed to an inline or embedded one. Also, likely no outbox/offline support at this point.

 * SMTP Servers added
 * Can write email
 * Can reply to email
 * Can CC and BCC to email addresses
 * Emails can be plain-text or HTML
 * Emails can be sent
 * Emails sent are added to the Sent email folder

### <a name="version-0.5"></a>Version 0.5
**Base mail client functionality. Multi-account read-write**. This will require *at least* a simplified settings panel that will allow account management. Will need some UI thought/design.

 * Settings UI
 * Account management
 * Server adding/remove/modifying
 * Enabled support for not default known servers (gmail, outlook, yahoo, etc) <br /> *Hopefully this happens sooner*
 * Combined folders/inbox view
 * Emails can be sent from any attached account
 * Replies default to account email was sent to

### <a name="version-0.6"></a>Version 0.6
TBD

### <a name="version-0.7"></a>Version 0.7
TBD

### <a name="version-0.8"></a>Version 0.8
TBD

### <a name="version-0.9"></a>Version 0.9
TBD

### <a name="version-1.0"></a>Version 1.0
TBD

## <a name="to-be-scheduled"></a>Features to be Scheduled
These are planned features that will be scheduled as things go along. These may need more thought or planning, may be large features that require breaking down, or may be pipe-dream ideas that need validation or investigation. 

Feature | Status | Notes
--- | --- | ---
**Calendar** | :white_check_mark:  Planned | 
**Theming/styling** | :grey_question: Likely | 
**Chat** | :grey_question: Maybe | If there's interest? Not sure what protocols would be supported though
**Extensions** | :grey_question: Maybe | Would require serious consideration and planning. Not something soon

## <a name="release-history"></a>Release History

Currently no releases. Very early in the process still :shipit: 