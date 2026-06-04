# 0. Background

This tutorial assumes you are already familiar with the basic concepts of E-Hentai archiving.
<br/><br/>
The archive bot is maintained by independent enthusiasts who provide users with a free E-Hentai archive parsing service. After registering in the archive Bot via a Telegram account, users can use the obtained apikey to parse galleries at specified links, thereby obtaining archive links for free. JHenTai has the archive Bot parsing feature built in.

# 1. Usage

1. **Apply for an apikey from the archive bot**. There are currently 3 archive bots available to choose from; you can use any one of them. Start a conversation with the corresponding bot, link your Telegram account, and use commands like `/myinfo` to get your apikey.

| Bot                                                 | API Protocol  | Channel                 | API Endpoint                            |
|-----------------------------------------------------|---------------|-------------------------|-----------------------------------------|
| [ArchiveAtHome_bot](https://t.me/ArchiveAtHome_bot) | ArchiveAtHome | https://t.me/a_eh_arbot | https://api.archive-at-home.org/jhentai |
| [EH_Ar_bot](https://t.me/EH_Ar_bot)                | EH_Ar_bot     | https://t.me/a_eh_arbot | https://eh-arc-api.mhdy.icu             |
| [NTR_EH_Bot](https://t.me/NTR_EH_Bot)              | EH_Ar_bot     | https://t.me/NTR_EH     | https://ehbot-api.ntr.you               |

2. **Configure the API settings in the app**. Go to `Download Settings` - `Archive Bot Settings`, click to open the API settings dialog, and fill in the API protocol, API endpoint, and apikey for the bot you are using. Note that the API endpoint may be updated; always refer to the latest address in the channel or bot.

3. **Verify API validity**. After filling in the settings, the app will automatically retrieve the current GP balance for your apikey. If the balance is displayed successfully, it means the server is working properly and the apikey is valid.
   ![image](https://github.com/user-attachments/assets/5904e37a-de9d-43e8-8a3c-589947415304)

4. **Use the archive bot**. On any gallery page, click the archive button and select the last 🤖 icon to start downloading via the archive bot.
   ![image](https://github.com/user-attachments/assets/d2ff9064-6d85-488e-abd8-9a438f1d8023)

5. **Change the archive parsing source**. Galleries downloaded using the archive bot will display an extra 🤖 icon in the download list. You can long-press a gallery to change the parsing source for galleries that have not yet finished downloading.

