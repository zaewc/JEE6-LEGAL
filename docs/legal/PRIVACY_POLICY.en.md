# JEE6 Privacy Policy

> This document is a draft. Items marked `[OWNER TO CONFIRM]` are not final yet; this document will be updated once they are confirmed.


[OWNER TO CONFIRM: operator name] (the "Operator") publishes this Privacy Policy to explain how personal information is handled while operating the Discord bot JEE6 ("JEE6").

This policy describes how the JEE6 source code actually behaves. JEE6 is free and has no sign-up, payment, or advertising features.

## At a glance

- JEE6 receives messages and server information from Discord to run commands. Most of it is handled only in memory while it is being processed and is not stored.
- The following is stored: mini-game balances, punishment (timeout) records, Flooding account link data, **the original text of messages in channels where natural-language mode is on**, **the original text of messages the Operator marks for profanity-filter training**, channel settings, and server logs.
- The profanity filter and the natural-language (AI) features do not use outside AI services. Messages are processed by models that run on servers the Operator manages. [OWNER TO CONFIRM: where the AI models run]
- Stored information has no automatic deletion deadline. It is deleted when you ask for deletion or when the related feature is shut down.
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

JEE6 has no separate consent step. [OWNER TO CONFIRM: whether to state the legal basis for processing (consent, legitimate interest, etc.) and what it is]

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

[OWNER TO CONFIRM: whether the natural-language/AI features are running. If not, change this section to "not currently offered".]

In channels where a server admin with Manage Channels permission has turned on natural-language mode with `!lang`, processing works as follows.

| Information | How it is processed | Stored? |
|---|---|---|
| Text of ordinary messages two characters or longer | Some are handled directly by fixed rules; the rest are sent to a language model (AI) that runs on the Operator's server. Only the message text is sent to the AI, not names, IDs, or conversation history. | — |
| Processing record: original message text (up to 2,000 characters), author's Discord ID, server and channel IDs, AI response, the feature run and its inputs, success or failure, time | Every processed message is recorded, **including everyday chat** the AI decided not to answer. | **Stored** |
| Original text of `!` command messages entered in this channel | Recorded as typed, whether or not the command exists. | **Stored** |
| Messages sent again within 15 seconds | Recorded as a retry when the first message got no response. | Stored |
| Discord ID of the person who pressed ❌ on a bot answer, and the original question text | Recorded as a wrong answer. The person who asked and the person who pressed ❌ may be different. | Stored |

- Of the records above, **the text of ordinary chat messages** (including everyday chat the AI did not answer, and messages containing the self-harm or suicide expressions described below) **may be exported as training data to improve the AI.** Exports contain only the message text and the matching response, not Discord IDs. The Operator may read the original text directly to label correct answers. Command messages starting with `!`, retry records, and ❌ wrong-answer reports are not exported as training data. [OWNER TO CONFIRM: whether it is actually used for training, and where exported data is kept]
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

These are virtual-currency games; the currency cannot be exchanged for cash or real goods. [OWNER TO CONFIRM: whether the mini-game features are running]

| Information | Stored? |
|---|---|
| Discord ID, server ID, virtual currency balance | Stored (a record is created even if you only check your balance or receive a transfer) |
| Discord ID, last play time per game type | Stored (shared across all servers) |
| Jackpot amount per server | Stored (not personal information) |

Ranking commands publicly post the Discord usernames and balances of top users in the channel. For this, usernames are kept in memory for about 5 minutes.

### 2-6. Flooding account link (when the feature is enabled)

[OWNER TO CONFIRM: whether the Flooding link feature is running, and who operates the Flooding service]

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

- JEE6 contains a GSM student roster (name, gender, grade, class, number). This roster **includes students who do not use JEE6.** [OWNER TO CONFIRM: source of the roster and basis for using it]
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
- **Material added by the Operator**: the student roster [OWNER TO CONFIRM: how the roster was obtained]
- **Generated automatically**: server logs

## 4. Processing and retention periods

The JEE6 code has no feature that automatically deletes stored information after a set period. Information marked below as "until deletion is requested or the feature is shut down" is kept until you request deletion or the Operator shuts the feature down. It is not deleted automatically when JEE6 is removed from a Discord server or when you leave a server.

| Information | Retention period |
|---|---|
| Messages and member information received from Discord (2-1) | Handled in memory only; gone when pushed out by newer messages or when the program restarts |
| Message text sent for profanity checks | Discarded immediately after the verdict |
| Text of messages judged to be profanity (in memory) | Up to about 1,000 items, until the program restarts |
| Original text of messages marked for filter training, and the trained filter model | Until deletion is requested or the feature is shut down. The accumulated data is reused in each later training run. |
| Natural-language mode records (original message text, author ID, and so on) | Until deletion is requested or the feature is shut down. Kept even after natural-language mode is turned off |
| Natural-language message text exported for training | [OWNER TO CONFIRM: whether it is exported and how long it is kept] |
| Timeout records and punishment history | Until deletion is requested or the feature is shut down |
| Mini-game balances and last play times | Until deletion is requested or the feature is shut down |
| Flooding login tokens | Until `!플러딩.로그아웃` (logout) |
| Flooding link record (Discord ID, Flooding account ID, link time) | Kept after logout, until deletion is requested or the feature is shut down |
| Flooding profile and music list (in memory) | About 5–10 minutes. Expired copies may stay in memory until the program restarts |
| Student roster | Until removed from the program files [OWNER TO CONFIRM: retention period] |
| Riot lookup cache | About 10 minutes (about 1 minute with no result). A disk copy may remain for up to about an hour or more, and a memory copy until the program restarts |
| Channel settings | Until deletion is requested or the feature is shut down |
| Server logs | No retention limit is set; logs are erased when the server program is redeployed. [OWNER TO CONFIRM: log retention period and automatic cleanup settings] |
| Backup copies | The JEE6 code has no backup feature. [OWNER TO CONFIRM: whether separate backups exist and how long they are kept] |

## 5. Deletion procedure and method

- **Reasons for deletion**: you request deletion; the related feature is shut down or JEE6 stops operating; Discord asks; or the law requires it
- **Procedure**: the Operator checks the request and the requester, then finds and deletes the records directly. There is currently no automatic deletion, so the Operator does this by hand.
- **Method**: the records are deleted from the database, stored files, and caches. [OWNER TO CONFIRM: how deletion is made unrecoverable]
- **Filter training data**: training messages are stored without author information, so when you ask for deletion you need to tell us the message content or roughly when it was sent so it can be found. The effect of one message cannot be removed from an already-trained model on its own; the message must be deleted and the model retrained. [OWNER TO CONFIRM: whether and when the model is retrained after deletion]
- **Logs**: there is no feature to delete only the lines about a particular user. [OWNER TO CONFIRM: how log deletion requests are handled]
- Messages JEE6 posted on Discord, nicknames and roles it changed, and audit log entries are kept by Discord, so they must be deleted on Discord directly or through the server admin.

## 6. Provision to third parties

The Operator does not sell personal information, provide it in exchange for payment, or provide it for advertising. Information is passed elsewhere only in these cases:

| Recipient | Information passed | Reason |
|---|---|---|
| Riot Games | The Riot ID you entered and the account identifier (PUUID) looked up from it | To run the game stats lookup you asked for |
| Flooding service [OWNER TO CONFIRM: operator of the service] | Email and password at login, login tokens for lookups, video URL for music requests | To run the account link and lookups you asked for |
| Discord | Result messages JEE6 posts in channels and DMs (rankings, punishment notices, Flooding profiles, game stats, and so on), nickname and role changes | To show the results of features |
| Authorities requesting it under the law | The information requested | To meet legal obligations |

## 7. Outsourcing of processing

- **Server hosting**: [OWNER TO CONFIRM: hosting provider and the work outsourced to it; if the Operator owns the hardware, "no outsourcing"]
- **Code hosting and deployment automation (GitHub)**: if a deployment fails, part of the recent server logs may be included in the deployment record for diagnosis. These logs may contain the information listed in 2-10. [OWNER TO CONFIRM: whether this behaviour will be kept. If it is stopped, delete this paragraph.]
- **AI processing**: profanity detection and natural-language processing are not outsourced to outside AI services; they run on servers the Operator manages. JEE6 contacts an outside model repository to download AI model files, but no user data is sent. [OWNER TO CONFIRM: whether the language model runs on an outside cloud]

## 8. International transfers

**Discord's own processing**: Discord is a U.S. company, and information created while you use Discord is processed under Discord's policy. This is not a transfer made by JEE6.

**Information JEE6 sends abroad**

| Item | Details |
|---|---|
| Recipient | Riot Games, Inc. (a U.S. company) [OWNER TO CONFIRM: Riot Games privacy contact] |
| Information transferred | The Riot ID you entered (game name#tag) and the account identifier (PUUID) |
| Country, timing, and method | Sent to Riot Games' Asia and Korea regional servers over encrypted internet connections (HTTPS) each time a lookup command runs. The actual storage location follows Riot Games' policy. |
| Purpose and retention | Looking up game data. Retention follows Riot Games' policy. |
| How to refuse, and the effect | If you do not use the `!롤` or `!발로` commands, nothing is transferred. The only effect is that you cannot use game stats lookup. |

- **GitHub (United States)**: part of the logs may be included in deployment records as described in Section 7. [OWNER TO CONFIRM: whether this will be kept]
- **Location of JEE6's servers**: [OWNER TO CONFIRM: country where the servers are and the hosting type. If they are outside Korea, add the transfer details here.]
- AI model downloads and the anonymous usage statistics of the AI software contain no user information.

## 9. Your rights and how to exercise them

You can exercise the following rights at any time:

- The right to **access** the information JEE6 has stored about you
- The right to ask for incorrect information to be **corrected** or **deleted**
- The right to ask for processing to be **suspended**

**How to exercise them**: send a request to the contact in Section 12. To confirm that you own the Discord account, we may ask for your Discord ID or ask you to contact us through Discord. [OWNER TO CONFIRM: identity verification method and response deadline]

- A legal representative or an authorized person can also make a request. Documents showing the authorization may be needed.
- If a request must be refused or limited under the law, we will tell you why, and you can object.

**Things you can do yourself**

- `!플러딩.로그아웃` (logout): deletes your stored Flooding login tokens.
- Avoid natural-language mode and profanity filter channels: this avoids processing and recording of your messages in those channels.
- Server admins can turn natural-language mode off with `!lang`. Recording stops after that, but records already stored remain.

**Children under 14**: JEE6 is not aimed at children under 14 and has no age check. If you learn that information about a child under 14 has been processed, the child's legal representative can ask for deletion. [OWNER TO CONFIRM: user age range and how this is handled]

## 10. How to request deletion

1. Contact the address in Section 12. [OWNER TO CONFIRM: channel for deletion requests (email, support server, etc.)]
2. Please include:
   - Your Discord username and Discord ID
   - What to delete (everything, or specific items such as mini-game data, timeout records, natural-language records, Flooding link, or filter training data)
   - For filter training data, the message content or roughly when it was sent (because it is stored without author information)
3. After confirming your identity, the Operator deletes the records and tells you the result. [OWNER TO CONFIRM: response deadline]

Server admins can use the same method to request deletion of server-level information (channel settings, records of users in the server, and so on).

Messages, nicknames, roles, and audit log entries that remain on Discord cannot be deleted by JEE6. Delete them on Discord directly or ask the server admin.

## 11. Security measures

The measures actually in place now are:

- **No outside AI services**: message content is not sent to outside AI services; it is processed by models that run on servers the Operator manages. [OWNER TO CONFIRM: where the AI models run]
- **Minimal data passed on**: the language model and profanity-detection model receive only message text, not names or IDs. Filter training data does not store author information.
- **Passwords not kept**: Flooding login passwords are not stored in the link records in JEE6's database, and JEE6 tries to delete login command messages entered in server channels (see 2-3 for the natural-language mode exception).
- **Limited permissions**: timeouts require the Timeout Members permission; channel cleanup, slow mode, and natural-language mode settings require Manage Channels; grade/class role management requires Administrator. Only the Operator account can change profanity filter settings and mark training data.
- **Credentials kept separate**: the bot token and outside service keys are not in the source code; they are kept in separate settings on the server.

The following will be filled in after the Operator confirms them:

- [OWNER TO CONFIRM: who can access the servers and how access is controlled]
- [OWNER TO CONFIRM: whether stored data is encrypted]
- [OWNER TO CONFIRM: firewall or other measures blocking outside access to the servers]
- [OWNER TO CONFIRM: how backups and logs are managed]

## 12. Contact and privacy officer

| Item | Details |
|---|---|
| Operator | [OWNER TO CONFIRM: operator name] |
| Privacy officer | [OWNER TO CONFIRM: privacy officer] |
| Contact | [OWNER TO CONFIRM: contact email] |
| Other contact channels | [OWNER TO CONFIRM: Discord support server, etc.] |

If you need help with a privacy violation, you can also contact these Korean agencies:

- Personal Information Dispute Mediation Committee: 1833-6972 (www.kopico.go.kr)
- Privacy Infringement Report Center (Korea Internet & Security Agency): 118 (privacy.kisa.or.kr)
- Korean National Police Agency Cyber Bureau: 182 (ecrm.police.go.kr)

## 13. Changes to this Privacy Policy

- This policy is updated whenever JEE6's features or data handling change.
- Changes will be announced before they take effect through [OWNER TO CONFIRM: notice method (e.g., support server announcement, the published page)]. [OWNER TO CONFIRM: advance notice period]
- Previous versions and change details will remain available at [OWNER TO CONFIRM: where previous versions are published].

## 14. Effective date

This Privacy Policy takes effect on [OWNER TO CONFIRM: effective date].
