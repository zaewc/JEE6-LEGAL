# JEE6 Privacy Policy

> This draft is based on code and public configuration in the repository. Actual deployment settings, host security and retention policies, and legal determinations cannot be verified from source code alone.


SONG JAEWOOK (the "Operator") publishes this Privacy Policy to explain how personal information is handled while operating the Discord bot JEE6 ("JEE6").

This policy describes how the JEE6 source code actually behaves. JEE6 is free and has no sign-up, payment, or advertising features.

## At a glance

- JEE6 receives messages and server information from Discord to run commands. Most of it is handled only in memory while it is being processed and is not stored.
- The following is stored: mini-game balances, punishment (timeout) records, Flooding account link data, **the original text of messages in channels where natural-language mode is on**, **the original text of messages the Operator marks for profanity-filter training**, channel settings, and server logs.
- The profanity model runs in the filter service deployed for JEE6. The default deployment connects the language model to a vLLM service on the same host, but the repository cannot establish whether the production endpoint has been changed.
- Stored information has no automatic deletion deadline. A deletion request or feature shutdown does not automatically delete it; the Operator must delete it separately.
- Information is never sold or provided for advertising.

## Before you start: what Discord processes and what JEE6 processes

JEE6 is a bot that runs on Discord. The information each service handles is split as follows.

| Category | What it covers | Policy that applies |
|---|---|---|
| Information Discord processes and keeps | Your Discord account, message text and attachments, server membership, reactions, voice state, and similar data | [Discord Privacy Policy](https://discord.com/privacy) |
| Information created by JEE6's actions but kept by Discord | Messages JEE6 posts in channels or DMs (punishment notices, rankings, lookup results, and so on), reactions JEE6 adds, nicknames and roles JEE6 changes, timeout reasons (Discord audit log) | Discord Privacy Policy. JEE6 has no feature to delete these in bulk afterwards; they must be removed on Discord. |
| Information JEE6 processes or stores itself | The information listed in Section 2 of this policy | This Privacy Policy |

If you delete a message on Discord, leave a server, delete your account, or remove JEE6 from a server, **copies JEE6 has already stored are not deleted automatically.** To delete them, send a request as described in Section 10.

---

## 1. Purposes of processing

The Operator processes personal information only for these purposes:

1. **Running bot commands**: running the commands you enter (meal lookup, mini-games, game stats, and so on) and showing the results.
2. **Server management features**: running the timeout (punishment), channel cleanup, slow mode, and grade/class role features that server admins use, and keeping their records.
3. **Profanity filter**: checking messages in channels where the filter is on for profanity, and retraining the filter model to improve accuracy.
4. **Natural-language (AI) features**: understanding requests written as everyday sentences, running the matching feature or giving a short answer, and improving quality. Stored ordinary chat messages may be exported as AI training data.
5. **Outside service integrations**: linking a Flooding (GSM student service) account or looking up Riot Games game data when you ask.
6. **Operations and troubleshooting**: finding the cause of failures and keeping the service stable.

The code does not designate or record a specific legal basis for each processing activity. The Operator processes information only as necessary for the stated purposes and on a basis permitted by applicable law. The specific legal basis cannot be determined from this repository alone.

## 2. Personal information processed, by feature

### 2-1. All features: information received from Discord (not stored)

JEE6 uses the Message Content and Server Members permissions. As a result, it receives the following for channels it can see and for DMs sent to JEE6:

- Message text, the author's Discord ID and username, server and channel IDs, attachment information
- Reactions, voice state, typing indicators, server and channel information
- The server member list (Discord ID, username, server nickname, roles)

This information is handled only in the bot program's memory. Up to about 1,000 recent messages stay in memory until newer messages push them out or the program restarts. The member list stays in memory while the program runs. Apart from what the features in Sections 2-2 and later store, JEE6 does not store this information.

Commands are processed not only in server channels but **also in DMs with JEE6.** Discord does not pass your IP address to JEE6, so JEE6 does not collect it.

### 2-2. Profanity filter (only in channels the Operator turns on)

| Information | How it is processed | Stored? |
|---|---|---|
| Text of ordinary messages in channels where the filter is on | Sent to a profanity-detection model that runs on the Operator's server for a verdict. The author's name and ID are not sent. | Not stored. Discarded once the verdict is made. |
| Messages judged to contain profanity | JEE6 adds a 🤬 reaction to the message. Everyone in the channel can see it. The text of the flagged message is kept in memory so the Operator can correct mistakes. | In memory, up to about 1,000 items; lost when the program restarts |
| Full text of messages the Operator marks for training, the correct label (profanity/clean), and the time it was marked | Stored when the Operator marks a wrong verdict (❌) or missed profanity (🤬) with a reaction. This data is used to **retrain** the filter model. The trained model is kept on the Operator's server and is not uploaded anywhere. | **Stored.** The author's ID and name are not stored, but any names or mentions inside the text remain. |
| Server and channel IDs, whether the filter is on | Used to remember which channels have the filter on. | Stored |

- Messages that are not checked: messages written by bots, DMs, commands starting with `!`, and attachments, images, and stickers. Edited messages are not checked again.
- The filter does not delete messages or sanction users automatically. Its verdict is shown only as a 🤬 reaction.
- Messages can be marked for training even in channels where the filter is off or in other servers. Only recent messages still in JEE6's memory can be marked.
- Only the JEE6 Operator account can turn the filter on or off and mark messages for training.

### 2-3. Natural-language mode and `!질문` (ask) (only in channels a server admin turns on)

Natural-language features are implemented in the code and can be enabled or disabled through deployment and channel settings. They are disabled in the example configuration; the repository cannot establish their current production status.

In channels where a server admin with Manage Channels permission has turned on natural-language mode with `!lang`, processing works as follows.

| Information | How it is processed | Stored? |
|---|---|---|
| Text of ordinary messages two characters or longer | Some are handled directly by fixed rules; the rest are sent to a language model (AI) that runs on the Operator's server. Only the message text is sent to the AI, not names, IDs, or conversation history. | — |
| Processing record: original message text (up to 2,000 characters), author's Discord ID, server and channel IDs, AI response, the feature run and its inputs, success or failure, time | Every processed message is recorded, **including everyday chat** the AI decided not to answer. | **Stored** |
| Original text of `!` command messages entered in this channel | Recorded as typed, whether or not the command exists. | **Stored** |
| Messages sent again within 15 seconds | Recorded as a retry when the first message got no response. | Stored |
| Discord ID of the person who pressed ❌ on a bot answer, and the original question text | Recorded as a wrong answer. The person who asked and the person who pressed ❌ may be different. | Stored |

- Of the records above, **the text of ordinary chat messages** (including everyday chat the AI did not answer, and messages containing the self-harm or suicide expressions described below) **can be exported to a JSONL training file.** The export code includes message text and responses but excludes Discord IDs. Messages starting with `!`, retry records, and ❌ wrong-answer reports are excluded. The repository cannot establish whether an export or training run has actually occurred, or where any generated file is kept and for how long.
- Messages containing **expressions related to self-harm or suicide** are stored with the author's ID like any other message and may be exported as training data, and an automatic reply is posted in the channel according to fixed rules. Because such content may be sensitive health information, we recommend not writing it in natural-language mode channels. If you need help, in Korea you can call the suicide prevention hotline **109** (24 hours).
- In natural-language mode channels, commands are also stored as typed (though not exported as training data), so **do not enter commands containing sensitive information such as passwords in these channels.**
- If you ask for something like "wake-up music" in natural language and you have linked a Flooding account, JEE6 may query the Flooding service with your link data (see 2-6).
- `!질문` (ask): sends the question to the language model and posts the answer in the channel together with the start of the question (up to 100 characters). The question itself is stored in the record above only when used in a natural-language mode channel.
- Turning natural-language mode off stops further recording, but records already stored remain.
- There is no feature that lets you opt out of natural-language recording yourself. If you do not want it stored, avoid natural-language mode channels or request deletion as described in Section 10.

### 2-4. Server management: timeouts (`!심판` judge, `!석방` release)

Only server admins with the Timeout Members permission can use these.

| Information | Stored? |
|---|---|
| Target's Discord ID, server ID, cumulative punishment count, time of last punishment | Stored |
| Punishment history: target's Discord ID, Discord ID of the admin who acted, server ID, reason (entered by the admin), duration, time | Stored (one entry per punishment) |

- When a punishment is issued, JEE6 DMs the target the server name, duration, cumulative count, and reason, and posts the target mention, cumulative count, reason, and the acting admin's name in the channel. The reason is also recorded in the Discord audit log. Discord keeps these messages and records.
- `!석방 @target True` lowers the cumulative count by 1 **only while the target is currently timed out.** The punishment history is not deleted.

### 2-5. Mini-games (virtual currency)

The code implements virtual-currency games; the currency cannot be exchanged for cash or real goods. The example configuration disables mini-games, and actual availability depends on deployment settings.

| Information | Stored? |
|---|---|
| Discord ID, server ID, virtual currency balance | Stored (a record is created even if you only check your balance or receive a transfer) |
| Discord ID, last play time per game type | Stored (shared across all servers) |
| Jackpot amount per server | Stored (not personal information) |

Ranking commands publicly post the Discord usernames and balances of top users in the channel. For this, usernames are kept in memory for about 5 minutes.

### 2-6. Flooding account link (when the feature is enabled)

The Flooding integration is available only when an external API endpoint is configured. The repository does not establish the production setting or identify the operator of the Flooding service.

| Information | How it is processed | Stored? |
|---|---|---|
| Flooding email and password (entered in `!플러딩.로그인`, login) | Sent to the Flooding service to log in. If entered in a server channel, the bot tries to delete the command message (it stays if the bot lacks permission). | Not stored separately by JEE6. However, if entered in a natural-language mode channel, the command text is stored under 2-3. **Log in through a DM with the bot.** |
| Discord ID, Flooding account ID, login tokens, token expiry time, link time, link status | Used to query the Flooding service on your behalf. | Stored |
| Flooding profile (name, gender, student number, grade/class/number, role, department) | Running `!플러딩.내정보` (my info) **posts it publicly in the channel where you used the command.** | Kept in memory for about 5 minutes |
| Wake-up music list (song details, name and student number of the student who requested it) | Posted in the channel when you run `!플러딩.음악` (music). | Kept in memory for about 10 minutes |
| Video URL entered when requesting music | Sent to the Flooding service. | Not stored |

`!플러딩.로그아웃` (logout) deletes the stored login tokens. The link between your Discord ID and Flooding account ID, and the link time, remain. To delete these too, send a request as described in Section 10.

### 2-7. Grade/class role management (`!역할` roles, `!등업` promotion, `!졸업` graduation)

Only people with the Discord Administrator permission in the server can use these.

- JEE6's program files include a GSM student roster with names, gender, grade, class, and number, and may include students who do not use JEE6. The code uses it to match nicknames and assign roles. The roster's source and legal basis for its use are not recorded in the repository.
- When an admin runs the command, JEE6 matches server members' display names against the roster. On a match, it changes the nickname to the "grade-class-number name" format and assigns grade, class, and gender (male/female student) roles. The result message may post the names of students who share a name and the display names of members it could not process.
- `!졸업` (graduation) changes the nicknames of members with the graduate role to a cohort format.
- The roster is part of the JEE6 program files and is not stored in the database. Changed nicknames and roles are visible in the Discord server and kept by Discord.

### 2-8. Game stats lookup (`!롤` LoL and `!발로` Valorant commands)

- The Riot ID you enter (game name#tag) is sent to Riot Games to look up the account identifier (PUUID), rank, and last 5 matches. You can also enter someone else's Riot ID.
- Results are posted in the channel. If an error occurs, the Riot ID you entered may appear in the error message.
- Results are cached by Riot ID for about 10 minutes (about 1 minute when there is no result). Depending on how often the cache is saved to the server disk, a copy may remain for up to about an hour or more, or until the server program restarts.

### 2-9. Other features

- `!멘션` (mention): looks up who reacted to the replied-to message and mentions them all at once. The list is not stored.
- Channel cleanup (`!청소`, `!청소.주기`) and slow mode (`!슬로우`): store server and channel IDs, channel names, and settings (not personal information). Channel cleanup deletes and recreates the channel, so **all messages in that channel are permanently deleted from Discord.**
- Meals, school dismissal time, time, Han River water temperature, song recommendations, LoL champion rotation: these look up public information only and do not send your personal information anywhere.
- Performance metrics: only command names and success or failure are counted; nothing that identifies users is included.

### 2-10. Server logs (generated automatically)

JEE6 keeps program logs to deal with errors. The logs may contain:

- Server name, channel name, and username when some commands are used
- The start (up to 50 characters) of natural-language mode messages and `!질문` (ask) questions
- The start (up to 30 characters) of messages marked for filter training and of messages reported as wrong answers
- The start (up to 200 characters) of an AI response that could not be interpreted
- Riot IDs you enter (including the tag)
- Discord IDs of timeout targets and acting admins, and command inputs (including the reason)
- Discord ID and Flooding account ID when an account is linked
- Part of the data being saved when an error occurs (such as message text)
- Records of requests between internal services (including the game name for Riot lookups)

JEE6 does not use any outside error-reporting service.

### 2-11. Information not processed

JEE6 does not collect your email (it is only passed along for Flooding login and not stored), phone number, physical address, payment information, location, or IP address, and it does not use cookies or other web tracking tools.

## 3. How information is collected

- **Automatically through Discord**: when messages, commands, or reactions happen in a server JEE6 is in, or in a DM with JEE6, Discord delivers them to JEE6.
- **Entered by you**: Riot IDs, Flooding email and password, punishment reasons, and other values typed into commands
- **Actions by server admins and the Operator**: timeout commands, marking messages for filter training, channel settings
- **Responses from outside services**: information Riot Games and the Flooding service return when you make a request
- **Material added to the program files**: the student roster. Its source and legal basis for use are not recorded in the repository.
- **Generated automatically**: server logs

## 4. Processing and retention periods

The JEE6 code has no feature that automatically deletes stored information after a set period or when a feature is shut down. Unless a specific period is listed below, information may remain until the Operator deletes it manually. It is not deleted automatically when JEE6 is removed from a Discord server or when you leave a server.

| Information | Retention period |
|---|---|
| Messages and member information received from Discord (2-1) | Handled in memory only; gone when pushed out by newer messages or when the program restarts |
| Message text sent for profanity checks | Discarded immediately after the verdict |
| Text of messages judged to be profanity (in memory) | Up to about 1,000 items, until the program restarts |
| Original text of messages marked for filter training, and the trained filter model | Until deletion is requested or the feature is shut down. The accumulated data is reused in each later training run. |
| Natural-language mode records (original message text, author ID, and so on) | Until deletion is requested or the feature is shut down. Kept even after natural-language mode is turned off |
| Natural-language message files exported for training | The export code does not set an expiry or automatically delete output files. The repository cannot establish whether a file has been created or how long any file is retained; generated files must be deleted separately. |
| Timeout records and punishment history | Until deletion is requested or the feature is shut down |
| Mini-game balances and last play times | Until deletion is requested or the feature is shut down |
| Flooding login tokens | Until `!플러딩.로그아웃` (logout) |
| Flooding link record (Discord ID, Flooding account ID, link time) | Kept after logout, until deletion is requested or the feature is shut down |
| Flooding profile and music list (in memory) | About 5–10 minutes. Expired copies may stay in memory until the program restarts |
| Student roster | Until removed from the program files and deployment images that contain it. No automatic deletion is implemented. |
| Riot lookup cache | About 10 minutes (about 1 minute with no result). A disk copy may remain for up to about an hour or more, and a memory copy until the program restarts |
| Channel settings | Until deletion is requested or the feature is shut down |
| Server logs | The application repository does not set a log retention or cleanup period. Host container-log policy and actual deletion dates cannot be verified from the repository. If deployment fails, some recent logs may appear in GitHub Actions job logs. |
| Backup copies | No automatic backup code is present in the repository. Whether the host or an external service makes separate backups, and their retention period, cannot be verified. |

## 5. Deletion procedure and method

- **Reasons for deletion**: you request deletion; the related feature is shut down or JEE6 stops operating; Discord asks; or the law requires it
- **Procedure**: the Operator checks the request and the requester, then finds and deletes the records directly. There is currently no automatic deletion, so the Operator does this by hand.
- **Method**: the application has no automated purge or feature that guarantees unrecoverable deletion. Manually deleting database records, files, or caches does not establish whether separate host backups or log copies have also been removed.
- **Filter training data**: training messages are stored without author information, so when you ask for deletion you need to tell us the message content or roughly when it was sent so it can be found. The application cannot automatically remove one message's influence from an already-trained model. Retraining from the remaining data is not automatically triggered by a deletion request.
- **Logs**: there is no feature to delete only the lines about a particular user. Requests sent by email are reviewed by the Operator; the code has no separate processing deadline or bulk deletion feature for log copies.
- Messages JEE6 posted on Discord, nicknames and roles it changed, and audit log entries are kept by Discord, so they must be deleted on Discord directly or through the server admin.

## 6. Provision to third parties

The Operator does not sell personal information, provide it in exchange for payment, or provide it for advertising. Information is passed elsewhere only in these cases:

| Recipient | Information passed | Reason |
|---|---|---|
| Riot Games | The Riot ID you entered and the account identifier (PUUID) looked up from it | To run the game stats lookup you asked for |
| External Flooding API | When configured: email and password at login, login tokens for lookups, video URL for music requests | To run the account link and lookups you asked for. The service operator is not identified in the repository. |
| Discord | Result messages JEE6 posts in channels and DMs (rankings, punishment notices, Flooding profiles, game stats, and so on), nickname and role changes | To show the results of features |
| Authorities requesting it under the law | The information requested | To meet legal obligations |

## 7. Outsourcing of processing

- **Server hosting**: the repository configures deployment with Docker Compose but does not identify the provider, owner, or location of the production host. Hosting processors and outsourced work cannot be established from this code.
- **Code hosting and deployment automation (GitHub)**: if the bot container is not running during deployment, the workflow prints up to 80 recent bot log lines to the GitHub Actions job log. Depending on the error context, those lines may contain personal information. GitHub's log-retention settings apply.
- **AI processing**: profanity detection runs in the deployed filter service. The default Compose configuration connects the language model to vLLM on the same host, but the endpoint is configurable. The repository cannot establish the production endpoint or whether an external cloud is used. Model files are downloaded from an external model repository.

## 8. International transfers

**Discord's own processing**: Discord is a U.S. company, and information created while you use Discord is processed under Discord's policy. This is not a transfer made by JEE6.

**Information JEE6 sends abroad**

| Item | Details |
|---|---|
| Recipient | Riot Games, Inc. For inquiries about Riot Games' independent processing, use Riot Games' own privacy information. The JEE6 code does not provide a separate Riot contact. |
| Information transferred | The Riot ID you entered (game name#tag). Riot Games returns the PUUID in its response. |
| Country, timing, and method | Sent to Riot Games' Asia and Korea regional servers over encrypted internet connections (HTTPS) each time a lookup command runs. The actual storage location follows Riot Games' policy. |
| Purpose and retention | Looking up game data. Retention follows Riot Games' policy. |
| How to refuse, and the effect | If you do not use the `!롤` or `!발로` commands, nothing is transferred. The only effect is that you cannot use game stats lookup. |

- **GitHub**: deployment logs described in Section 7 may be transferred to GitHub Actions. The repository does not specify the processing region; GitHub's operating policies apply.
- **Location of JEE6's servers**: the country and hosting type of the production server are not specified in the repository. The Operator must verify the deployment environment and comply with applicable international-transfer requirements.
- AI model downloads and the anonymous usage statistics of the AI software contain no user information.

## 9. Your rights and how to exercise them

You can exercise the following rights at any time:

- The right to **access** the information JEE6 has stored about you
- The right to ask for incorrect information to be **corrected** or **deleted**
- The right to ask for processing to be **suspended**

**How to exercise them**: send a request to the email address in Section 12. We may ask for your Discord ID or ask you to contact us through the relevant Discord account to verify ownership. The application has no automated identity-verification process or separate processing deadline; requests are handled within applicable legal deadlines.

- A legal representative or an authorized person can also make a request. Documents showing the authorization may be needed.
- If a request must be refused or limited under the law, we will tell you why, and you can object.

**Things you can do yourself**

- `!플러딩.로그아웃` (logout): deletes your stored Flooding login tokens.
- Avoid natural-language mode and profanity filter channels: this avoids processing and recording of your messages in those channels.
- Server admins can turn natural-language mode off with `!lang`. Recording stops after that, but records already stored remain.

**Children**: JEE6 has no feature to verify or restrict a user's age. It is described as intended mainly for high-school students, but the code cannot determine the age of individual users. A legal representative may use the contact in Section 12 to make a request concerning a child under 14.

## 10. How to request deletion

1. Send deletion requests to the email address in Section 12 (me@zaewc.site).
2. Please include:
   - Your Discord username and Discord ID
   - What to delete (everything, or specific items such as mini-game data, timeout records, natural-language records, Flooding link, or filter training data)
   - For filter training data, the message content or roughly when it was sent (because it is stored without author information)
3. After any necessary identity check, the Operator reviews the request and tells you the result. The application has no automated process or separate response deadline; requests are handled within applicable legal deadlines.

Server admins can use the same method to request deletion of server-level information (channel settings, records of users in the server, and so on).

Messages, nicknames, roles, and audit log entries that remain on Discord cannot be deleted by JEE6. Delete them on Discord directly or ask the server admin.

## 11. Security measures

The measures actually in place now are:

- **Default AI deployment**: the default Compose configuration connects the language model to vLLM on the same host and runs the profanity model in the filter service. The endpoint can be changed, so the repository alone cannot guarantee whether an external AI service is used in production.
- **Minimal data passed on**: the language model and profanity-detection model receive only message text, not names or IDs. Filter training data does not store author information.
- **Passwords not kept**: Flooding login passwords are not stored in the link records in JEE6's database, and JEE6 tries to delete login command messages entered in server channels (see 2-3 for the natural-language mode exception).
- **Limited permissions**: timeouts require the Timeout Members permission; channel cleanup, slow mode, and natural-language mode settings require Manage Channels; grade/class role management requires Administrator. Only the Operator account can change profanity filter settings and mark training data.
- **Credentials kept separate**: the bot token and outside service keys are not in the source code; they are kept in separate settings on the server.

- The application does not configure database-field encryption at rest or automatic deletion. Disk encryption, server access permissions, firewall rules, and host backups are managed outside the application and cannot be verified from this repository.
- Database passwords and external-service credentials are read from runtime settings. The repository does not establish how those settings are access-controlled or encrypted on the host.
- If deployment fails, some bot logs may be included in GitHub Actions job logs. Host log rotation and retention periods are not defined in this repository.

## 12. Contact and privacy officer

| Item | Details |
|---|---|
| Operator | SONG JAEWOOK |
| Privacy officer | No separate appointment is recorded in the repository. Send privacy inquiries to the Operator, SONG JAEWOOK, at me@zaewc.site. |
| Contact | me@zaewc.site |
| Other contact channels | None. Send all inquiries to me@zaewc.site. |

If you need help with a privacy violation, you can also contact these Korean agencies:

- Personal Information Dispute Mediation Committee: 1833-6972 (www.kopico.go.kr)
- Privacy Infringement Report Center (Korea Internet & Security Agency): 118 (privacy.kisa.or.kr)
- Korean National Police Agency Cyber Bureau: 182 (ecrm.police.go.kr)

## 13. Changes to this Privacy Policy

- This policy is updated whenever JEE6's features or data handling change.
- Changes and their effective dates will be published on this public page. The repository does not define a separate automated notification channel or a statutory notice period; advance notice follows applicable law and the Terms of Service.
- Previous versions and change details are available in the [GitHub repository history](https://github.com/zaewc/JEE6-LEGAL/commits/main/docs/legal/PRIVACY_POLICY.en.md).

## 14. Effective date

This Privacy Policy takes effect on December 20, 2026.
