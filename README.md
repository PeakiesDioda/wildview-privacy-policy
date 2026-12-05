# WildView Privacy Policy

Updated December 5, 2026

[České znění](#zásady-ochrany-osobních-údajů) · [Support / Podpora](#support)

This policy describes how the WildView app for Android and iOS handles data. For privacy questions or requests, contact [wildview@racetimeflow.net](mailto:wildview@racetimeflow.net).

## Mail accounts and trail camera photos

WildView connects directly to the mail server you configure using IMAP or POP3. It uses your username and password to sign in and reads messages and attachments to find and display trail camera photos. It stores account settings, downloaded photos, thumbnails, and gallery information on your device. Passwords are stored in the device's secure storage. WildView does not operate a server that receives your mailbox credentials or photos.

Mail connections use the security settings and capabilities of the chosen server. Enable SSL/TLS to protect credentials and messages in transit. When SSL/TLS is disabled, WildView attempts to upgrade the connection if the server supports it. A connection can remain unencrypted if that attempt fails.

When you choose to delete a message from an IMAP mailbox, WildView requests its deletion on your mail server. It can write a deletion record to the `Sysinfo` folder of that mailbox so other devices can reflect the change. Your email provider handles server-side data under its own privacy and retention policies.

## Maps, location, and Android permissions

If you allow location access, WildView uses it while the map is open to show your position and center the map. The app does not keep a location history. You can use the map without granting location permission and change that permission in the device settings.

Online map requests go directly to the selected map providers, including BKG, ČÚZK, basemap.at, and NLI. A provider can receive your IP address and the requested map area or tile coordinates. If the map is centered on your position, those requests can indicate the area you are viewing. Providers apply their own privacy and retention policies. [BKG privacy information](https://bkg.bund.de/datenschutz) · [ČÚZK privacy information](https://cuzk.gov.cz/Je-dobre-vedet/Ochrana-osobnich-udaju/Uzivatel-webovych-aplikaci-a-on-line-sluzeb-CUZK.aspx)

On Android, WildView uses the `READ_PHONE_STATE` permission to check mobile network and roaming status and respect your attachment download preferences. WildView does not use this permission to identify or track you.

## Sharing, diagnostics, and support

If you save a photo to your photo library or share a photo or diagnostic log, the device sends a copy to the location, app, or recipient you select. WildView keeps technical logs on the device to help diagnose issues.

The optional Android feature for sharing trail camera settings with a nearby device transfers configuration and mailbox login details to the device you choose. It uses Google Play services Nearby Connections. Google describes its collection of device information and performance metrics for this feature and how to control it in Android settings. WildView does not use an advertising SDK or send app usage analytics to its own server. [Google Nearby Connections data collection](https://developers.google.com/nearby/connections/overview#data_collection)

If you email support, the developer receives your email address and the content you send. This information is used to respond and follow up on your request. Please keep mailbox passwords and other sensitive information out of support messages.

## Retention and deletion

Local photos and settings are kept so they remain available to you in WildView. You can delete downloaded photos in the app, remove a mail account to delete its saved credentials, and clear diagnostic logs. You can revoke location access in the device settings. Copies saved or shared elsewhere are managed in the destination app, device, or service.

For questions about your data, requests to access or correct information you sent to support, or requests to delete it, write to [wildview@racetimeflow.net](mailto:wildview@racetimeflow.net). Other providers, such as your email and map services, handle requests concerning their own records.

---

# Zásady ochrany osobních údajů

Aktualizováno 5. prosince 2026

Tyto zásady popisují, jak aplikace WildView pro Android a iOS pracuje s údaji. Dotazy a žádosti týkající se soukromí posílejte na [wildview@racetimeflow.net](mailto:wildview@racetimeflow.net).

## E-mailové účty a snímky z fotopastí

WildView se připojuje přímo k vámi zadanému poštovnímu serveru přes IMAP nebo POP3. K přihlášení používá uživatelské jméno a heslo. Zprávy a přílohy čte pro vyhledání a zobrazení snímků z fotopastí. Nastavení účtů, stažené fotky, náhledy a údaje ke galerii ukládá do zařízení. Hesla ukládá do zabezpečeného úložiště v zařízení. WildView neprovozuje vlastní server, na který by odesílal přihlašovací údaje ke schránce nebo fotky.

Zabezpečení poštovního spojení závisí na nastavení a možnostech poštovního serveru. Pro ochranu přihlašovacích údajů a zpráv při přenosu zapněte SSL/TLS. Při vypnutém SSL/TLS se WildView pokusí spojení dodatečně zašifrovat, pokud to server podporuje. Pokud se to nepodaří, spojení může zůstat nešifrované.

Když v aplikaci zvolíte smazání zprávy ze schránky IMAP, WildView předá požadavek vašemu poštovnímu serveru. Do složky `Sysinfo` v téže schránce může uložit záznam o smazání pro synchronizaci dalších zařízení. Na údaje uložené na poštovním serveru se vztahují zásady vašeho poskytovatele e-mailu.

## Mapa, poloha a oprávnění na Androidu

Pokud povolíte přístup k poloze, WildView ji používá při otevřené mapě k zobrazení a vycentrování vaší polohy. Aplikace historii polohy neuchovává. Mapu můžete používat i bez tohoto oprávnění, které lze změnit v nastavení zařízení.

Požadavky na online mapu míří přímo k poskytovatelům vybraných podkladů, mezi které patří BKG, ČÚZK, basemap.at a NLI. Poskytovatel může získat IP adresu a údaje o požadovaném výřezu nebo dlaždicích. Při vycentrování mapy na vaši polohu mohou požadavky vypovídat o oblasti, kterou sledujete. Poskytovatelé používají vlastní zásady ochrany soukromí a uchování údajů. [Zásady BKG](https://bkg.bund.de/datenschutz) · [Zásady ČÚZK](https://cuzk.gov.cz/Je-dobre-vedet/Ochrana-osobnich-udaju/Uzivatel-webovych-aplikaci-a-on-line-sluzeb-CUZK.aspx)

Na Androidu slouží oprávnění `READ_PHONE_STATE` ke zjištění stavu mobilní sítě a roamingu. Podle těchto údajů WildView uplatňuje vaše nastavení stahování příloh. WildView toto oprávnění nepoužívá ke zjištění vaší identity ani ke sledování.

## Sdílení, diagnostika a podpora

Pokud fotku uložíte do Fotek nebo sdílíte fotku či diagnostický log, vznikne kopie v místě, aplikaci nebo u příjemce, kterého jste zvolili. WildView ukládá technické logy do zařízení pro diagnostiku.

Volitelné sdílení nastavení fotopasti na Androidu přenáší konfiguraci a přihlašovací údaje k poštovnímu účtu do vámi vybraného zařízení v okolí. Používá službu Google Play Nearby Connections. Google popisuje, jak při použití této služby zpracovává informace o zařízení a metriky výkonu a jak to lze ovládat v nastavení Androidu. WildView nepoužívá reklamní SDK ani neodesílá analytiku používání aplikace na vlastní server. [Sběr údajů v Google Nearby Connections](https://developers.google.com/nearby/connections/overview#data_collection)

Pokud napíšete podpoře, vývojář obdrží vaši e-mailovou adresu a obsah zprávy. Tyto údaje slouží k vyřízení dotazu a navazující komunikaci. Hesla ke schránkám ani jiné citlivé údaje do zpráv podpoře nepřikládejte.

## Uchování a mazání

Fotky a nastavení zůstávají v zařízení, abyste je měli ve WildView dostupné. V aplikaci můžete stažené fotky smazat, odebrat e-mailový účet včetně jeho uloženého hesla a vymazat diagnostické logy. Souhlas s přístupem k poloze můžete odvolat v nastavení zařízení. Kopie uložené nebo sdílené jinam spravujte v cílové aplikaci, zařízení nebo službě.

S dotazy k údajům odeslaným podpoře a se žádostmi o přístup, opravu či smazání napište na [wildview@racetimeflow.net](mailto:wildview@racetimeflow.net). Ohledně údajů zpracovávaných poskytovatelem e-mailu nebo map se obracejte na příslušného poskytovatele.

## Support

**Podpora WildView:** S dotazy k aplikaci, hlášením problémů a žádostmi týkajícími se soukromí pište na [wildview@racetimeflow.net](mailto:wildview@racetimeflow.net). Při hlášení problému pomůže verze WildView, model zařízení, verze systému a stručný postup, jak problém nastal.

**WildView support:** For help, bug reports, and privacy requests, email [wildview@racetimeflow.net](mailto:wildview@racetimeflow.net). If you are reporting a problem, include the WildView version, device model, operating system version, and the steps that led to the issue.
