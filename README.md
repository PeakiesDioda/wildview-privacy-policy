# WildView Privacy Policy

Updated December 21, 2026

[České znění](#zásady-ochrany-osobních-údajů) · [Support / Podpora](#support)

This policy describes how the WildView app for Android and iOS handles data. For privacy questions or requests, contact [info@wildview.cz](mailto:info@wildview.cz).

## Mail accounts and trail camera photos

WildView connects directly to the mail server you configure using IMAP or POP3. It uses your username and password to sign in and reads messages and attachments to find and display trail camera photos. It stores account settings, downloaded photos, thumbnails, and gallery information on your device. Passwords are stored in the device's secure storage. WildView does not operate a server that receives your mailbox credentials or photos.

Mail connections use the security settings and capabilities of the chosen server. Enable SSL/TLS to protect credentials and messages in transit. When SSL/TLS is disabled, WildView attempts to upgrade the connection if the server supports it. A connection can remain unencrypted if that attempt fails.

When you choose to delete a message from an IMAP mailbox, WildView requests its deletion on your mail server. It can write a deletion record to the `Sysinfo` folder of that mailbox so other devices can reflect the change. Your email provider handles server-side data under its own privacy and retention policies.

## WildView account and sync

WildView can be used locally without an account. An optional WildView account supports sign-in, record sync, and sharing. This part of the policy also applies to the WildView web app.

We store your contact email, display name, and account identifier. We verify the contact email with a one-time code and use it for account recovery and security notices. If you sign in with a password, we store a one-way password hash. If you sign in with Google or Apple, we store the provider's account identifier and, when available, your name and verified provider email address. We keep the provider email separate from the account contact email. If you choose Hide My Email with Apple, Apple may supply a relay address in place of your actual address.

On the web, a secure session cookie keeps you signed in. Settings such as language and map preferences can be stored in the browser. For verification and abuse prevention, we process verification challenges and short-lived attempt counts derived from an email or IP address. Verification codes are valid for ten minutes. Our production hosting and verification email delivery use Váš Hosting.

When you use sync, the WildView server stores the records you sync to your account. Those records can contain text, saved coordinates, routes, areas, and hunting ground information. Hunting ground, group, invitation, and sharing features also process the contact and membership information you enter or use. This information may concern people without a WildView account. They can request access, correction, or deletion at the contact address in this policy. Shared records are available to others according to your access settings. Record sync does not send your IMAP or POP3 credentials or the photos from that mailbox to the WildView server.

You can delete your account in the app settings or on the [WildView website](https://wildview.cz/delete-account/). Deletion removes the account's personal information, sessions, and its own synced records. A hunting ground or group may remain with other owners or pass to a successor. Records belonging to other users remain available to their owners. The app removes local synced copies for the deleted account and retains records kept only on the device. For Sign in with Apple, WildView requests revocation. If it fails, WildView keeps the encrypted refresh token for retries. The queue entry is removed after revocation or after 30 days.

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

For questions about your data, requests to access or correct information you sent to support, or requests to delete it, write to [info@wildview.cz](mailto:info@wildview.cz). Other providers, such as your email and map services, handle requests concerning their own records.

---

# Zásady ochrany osobních údajů

Aktualizováno 21. prosince 2026

Tyto zásady popisují, jak aplikace WildView pro Android a iOS pracuje s údaji. Dotazy a žádosti týkající se soukromí posílejte na [info@wildview.cz](mailto:info@wildview.cz).

## E-mailové účty a snímky z fotopastí

WildView se připojuje přímo k vámi zadanému poštovnímu serveru přes IMAP nebo POP3. K přihlášení používá uživatelské jméno a heslo. Zprávy a přílohy čte pro vyhledání a zobrazení snímků z fotopastí. Nastavení účtů, stažené fotky, náhledy a údaje ke galerii ukládá do zařízení. Hesla ukládá do zabezpečeného úložiště v zařízení. WildView neprovozuje vlastní server, na který by odesílal přihlašovací údaje ke schránce nebo fotky.

Zabezpečení poštovního spojení závisí na nastavení a možnostech poštovního serveru. Pro ochranu přihlašovacích údajů a zpráv při přenosu zapněte SSL/TLS. Při vypnutém SSL/TLS se WildView pokusí spojení dodatečně zašifrovat, pokud to server podporuje. Pokud se to nepodaří, spojení může zůstat nešifrované.

Když v aplikaci zvolíte smazání zprávy ze schránky IMAP, WildView předá požadavek vašemu poštovnímu serveru. Do složky `Sysinfo` v téže schránce může uložit záznam o smazání pro synchronizaci dalších zařízení. Na údaje uložené na poštovním serveru se vztahují zásady vašeho poskytovatele e-mailu.

## Účet WildView a synchronizace

WildView můžete používat místně bez účtu. Volitelný účet WildView slouží k přihlášení, synchronizaci evidence a sdílení. Tato část zásad platí také pro webovou aplikaci WildView.

Pro účet ukládáme kontaktní e-mail, zobrazované jméno a identifikátor účtu. Kontaktní e-mail ověřujeme jednorázovým kódem a používáme jej také k obnově účtu a bezpečnostním oznámením. Při přihlášení heslem ukládáme jeho jednosměrný otisk. Při přihlášení přes Google nebo Apple ukládáme identifikátor od poskytovatele a podle dostupnosti také jméno a ověřený e-mail poskytovatele. Ten vedeme odděleně od kontaktního e-mailu účtu. Pokud u Applu zvolíte skrýt adresu, Apple nám může předat přeposílací adresu místo vaší skutečné adresy.

Na webu směrování relace zajišťuje zabezpečený soubor cookie a některé volby, například jazyk či nastavení mapy, zůstávají v prohlížeči. Pro ověření a ochranu proti zneužití zpracováváme ověřovací výzvy a krátkodobé počty pokusů odvozené z e-mailové nebo IP adresy. Ověřovací kód je platný deset minut. Produkční službu a doručování ověřovacích e-mailů provozujeme s poskytovatelem Váš Hosting.

Pokud používáte synchronizaci, server WildView uchovává evidenční záznamy, které do účtu synchronizujete. Mohou obsahovat text, uložené souřadnice, trasy, oblasti a údaje o honitbách. Funkce správy honiteb, skupin, pozvánek a sdílení zpracovávají také kontaktní údaje a členství, které zadáte nebo použijete. Tyto údaje mohou patřit i lidem bez účtu WildView. O přístup, opravu či výmaz údajů mohou požádat na adrese uvedené v těchto zásadách. Záznamy sdílené s dalšími osobami jsou dostupné podle nastavených oprávnění. Přístupové údaje k poštovní schránce IMAP nebo POP3 a snímky z ní se prostřednictvím synchronizace evidence na server WildView neodesílají.

Účet lze smazat v nastavení aplikace nebo na [webu WildView](https://wildview.cz/delete-account/). Výmaz odstraní osobní údaje účtu, jeho relace a vlastní synchronizované záznamy. Honitba nebo skupina může zůstat ostatním vlastníkům nebo být převedena na nástupce. Vlastní záznamy ostatních uživatelů se nemažou. Aplikace odstraní místní synchronizované kopie smazaného účtu a zachová evidenci vedenou jen v zařízení. U přihlášení přes Apple WildView požádá o odvolání autorizace. Při neúspěchu uchová obnovovací token šifrovaně pro opakování. Po odvolání nebo nejpozději po 30 dnech položka z fronty zmizí.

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

S dotazy k údajům odeslaným podpoře a se žádostmi o přístup, opravu či smazání napište na [info@wildview.cz](mailto:info@wildview.cz). Ohledně údajů zpracovávaných poskytovatelem e-mailu nebo map se obracejte na příslušného poskytovatele.

## Support

**Podpora WildView:** S dotazy k aplikaci, hlášením problémů a žádostmi týkajícími se soukromí pište na [info@wildview.cz](mailto:info@wildview.cz). Při hlášení problému pomůže verze WildView, model zařízení, verze systému a stručný postup, jak problém nastal.

**WildView support:** For help, bug reports, and privacy requests, email [info@wildview.cz](mailto:info@wildview.cz). If you are reporting a problem, include the WildView version, device model, operating system version, and the steps that led to the issue.
