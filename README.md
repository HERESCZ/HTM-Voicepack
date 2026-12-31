# HTM Voicepack pro WoW Forever

Ve WoW se potkávají hráči z celého světa. **HTM jsem vytvořil, aby ses s nimi mohl domluvit v češtině.** Když se s partou radíš o taktice nebo si s někým jen tak povídáš, anglické zprávy uslyšíš česky. Odpověď napíšeš vlastními slovy a HTM ji přeloží do angličtiny. Co odešleš, je na tobě.

**HTM Voicepack** přidává k addonu [Hráči taky mluví](https://www.curseforge.com/wow/addons/htm-players-speak-too) 18 českých hlasů, 47 anglických profilů a překlad chatu mezi češtinou a angličtinou. Čtení i překlad běží přímo na počítači. Hlas může odpovídat rase a pohlaví mluvčího.

**Stav projektu**  
Ukázky všech 18 českých hlasů najdeš na [webu HTM](https://htm-wow.pages.dev/). Addon 2.0.41 jsem odeslal na [CurseForge](https://www.curseforge.com/wow/addons/htm-players-speak-too). [Stáhnout HTM 2.0.41 pro Windows x64](https://github.com/HERESCZ/HTM-Voicepack/releases/download/v2.0.41/HTM-Instalace-2.0.41.exe) (1,72 GiB). Samotný addon umí využít i systémové hlasy.

## Jak vypadá HTM ve hře

| Čtení a hlasitost | Nastavení hlasu orka |
| --- | --- |
| [![Hlasitost a jazyk čtení v herním okně](docs/ukazky/01-cteni.jpg)](docs/ukazky/01-cteni.jpg) | [![Zvýrazněné ovládání hlasu orka](docs/ukazky/02-hlas.jpg)](docs/ukazky/02-hlas.jpg) |
| **Výběr kanálů** | **Překlad zpráv** |
| [![Zvýrazněný výběr kanálů pro čtení](docs/ukazky/03-chaty.jpg)](docs/ukazky/03-chaty.jpg) | [![Překlad příchozích zpráv a odpovědí](docs/ukazky/04-preklad.jpg)](docs/ukazky/04-preklad.jpg) |

Kliknutím obrázek zvětšíš. Záběry z verze 2.0.35 pocházejí z mého videa. Ve verzi 2.0.39 najdeš také posuvník výšky hlasu v půltónech, volbu **Guilda** místo **Cech** a klávesu **F8** pro překlad odpovědi.

## Jak začít po vydání

1. **Zavři WoW.** V CurseForge vyber WoW Forever a nainstaluj addon **HTM – Players Speak Too**. Pro ruční instalaci patří složka `HraciTakyMluvi` přímo do `_forever_\Interface\AddOns\`.
2. **Stáhni hlasový balíček** pro Windows x64 z [Releases](https://github.com/HERESCZ/HTM-Voicepack/releases). Vyber `HTM-Instalace-2.0.41.exe`. Archivy „Source code“ jsou pro vývojáře. Připrav si 8 GB volného místa na systémovém disku a 3 GB v cílovém umístění.
3. **Ověř SHA-256** podle souboru `SHA256SUMS.txt` v příslušném vydání. Instalačka 2.0.41 nemá veřejný podpis vydavatele. Při neshodě ji nespouštěj. Nevypínej ochranu Windows.
4. **Spusť instalační program** a zvol **Instalovat**. Ponech výchozí složku, případně vyber vlastní složku na místním pevném disku NTFS. Hlasový balíček instaluj mimo herní AddOns. Windows ho zpřístupní hře automaticky.
5. **Spusť WoW** a v chatu vyzkoušej `/htm test cz` a `/htm test en`. Přes `/htm rasy` ověříš dostupné hlasy a v `/htm chaty` vybereš čtené kanály.

## Nastavení hlasu

V `/htm hlas` vyber postavu a přehraj ukázku. Nula zachová původní znění. Výšku lze posunout až o čtyři půltóny nahoru i dolů. Samostatně lze měnit basy, zřetelnost, sílu stylizace a dozvuk. Záporný dozvuk tlumí tiché doznění, kladný přidává prostor. Oblíbené nastavení si ulož jako preset. Celkovou hlasitost upravíš v `/htm` na kartě **Cteni**.

## Překlad chatu

- **Z angličtiny do češtiny** otevři `/htm` → **Preklad** a zaškrtni **Prekladat prichozi zpravy do cestiny**.
- **Z češtiny do angličtiny** napiš zprávu do běžného chatu. Stiskni **Shift+Enter** nebo **F8**. Překlad přepíše schránku. Po potvrzení vlož text pomocí **Ctrl+V**, zkontroluj kanál i překlad a odešli **Enterem**. Samostatné pole otevřeš přes `/htm en`.

HTM zprávy samo neodesílá. Překladač kombinuje místní jazykové modely s hráčským slovníkem a pravidly pro význam slov ve větě. Například „staff“ u kořisti znamená hůl, zatímco „hotel staff“ je hotelový personál. U slangu a velmi krátkých zpráv může význam odhadnout chybně.

## Aktualizace a řešení potíží

- **Addon** aktualizuj přes CurseForge. **Voicepack s překladačem** aktualizuj novým instalátorem při zavřené hře. Rozpoznanou instalaci HTM najde podle údajů ve Windows a nabídne její umístění. Při přechodu ze staršího MSI můžeš vybrat i novou prázdnou složku. Předem nic nemaž.
- **Chybí hlasy?** Úplně zavři WoW. Spusť stejnou verzi instalátoru a vyber **Ověřit hlasy**. V případě potřeby použij **Opravit balíček**. Potom znovu spusť hru.
- **Chybí Visual C++?** Nainstaluj [aktuální Visual C++ v14 x64 od Microsoftu](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) a instalaci zopakuj.
- **Odinstalace** je dostupná ve Windows v seznamu nainstalovaných aplikací. Odebrání hlasů ponechá addon i nastavení postav.

## Jak to funguje

Addon předává zvolený text hlasům dostupným ve hře přes rozhraní Windows SAPI. Windows nabízejí 36 položek pro devět ras, dvě pohlaví a dva jazyky. Některé položky mají více profilů. Ork a troll mají dvě volby. Gnóm, tauren, nemrtvý a nemrtvá si zachovávají původní hlas a nabízejí i druhý hlas na vyzkoušení. Převod textu na řeč zajišťuje Piper VITS s ONNX Runtime. Překlad používá lokální OPUS-MT a CTranslate2. Složku s modely nemusíš ve hře hledat ani ručně nastavovat.

## Soukromí a licence

Při hraní se vybrané zprávy zpracovávají místně. Před streamem si zkontroluj čtené kanály, šeptání i titulky. Schránka může obsahovat soukromé zprávy.

Kód HTM pro hlasy a instalátor používá GPL-3.0-or-later, samostatný překladač licenci MIT. České hlasy vycházejí z modelů [Jirka](https://huggingface.co/rhasspy/piper-voices/tree/main/cs/cs_CZ/jirka/medium), [Joe](https://huggingface.co/rhasspy/piper-voices/tree/main/en/en_US/joe/medium) a [Kasandra od Ondřeje Šimka](https://huggingface.co/ondrazarici/Cassandra-Kasandra-piper-cz), angličtina vychází z [LibriTTS-R](https://www.openslr.org/141/). Původní materiály pod [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) si zachovávají své podmínky. HTM upravuje váhy, přednes a časování jednotlivých hlasů. Výsledné modely mají vlastní oznámení o právech v `licenses/MODEL-CHANGES.txt`. Převzaté knihovny, slovníky a další části se řídí vlastními licencemi.

Projekt je nezávislý a není přidružen ke společnosti Blizzard Entertainment.

## English guide

I built HTM so that language doesn't get in the way of playing together. Whether you're planning a boss fight, trading or just chatting, the voicepack lets you hear English messages in Czech and write your reply in Czech. HTM translates it into English for you to review and send.

### Install and test

1. Close WoW. Install **HTM – Players Speak Too** for **WoW Forever** through [CurseForge](https://www.curseforge.com/wow/addons/htm-players-speak-too). For manual installation, extract the `HraciTakyMluvi` folder into `_forever_\Interface\AddOns\`. The folder should contain `HraciTakyMluvi.toc`.
2. System voices work on their own. The optional **HTM Voicepack** adds 18 Czech voices, 47 English profiles and local translation. [Download HTM 2.0.41 for Windows x64](https://github.com/HERESCZ/HTM-Voicepack/releases/download/v2.0.41/HTM-Instalace-2.0.41.exe). Version 2.0.41 has no public publisher signature. Verify the SHA-256 checksum before running it. Do not disable Windows protections.
3. Install the voicepack outside AddOns on a local NTFS drive. Start WoW and enable HTM. Try `/htm test cz` and `/htm test en`. Use `/htm rasy` to list voices and `/htm hlas` to preview a profile. Zero preserves the original sound.
4. Choose channels with `/htm chaty`. Check whispers and subtitles before streaming. Use `/htm stop` to stop playback.

### Translate and update

- In `/htm`, open **Preklad** to enable English-to-Czech translation for incoming messages. For Czech-to-English replies, type in chat, press **Shift+Enter** or **F8**, then paste with **Ctrl+V** when prompted. Check the text and channel before pressing **Enter**. Translation replaces your clipboard. HTM never sends the message for you.
- Update the addon through CurseForge. Close WoW before running a newer voicepack installer. If voices are missing, use **Ověřit hlasy** to verify them, then **Opravit balíček** to repair the installation if needed. Restart the game.
- The screenshots above show 2.0.35 with highlights from my video. Version 2.0.39 also supports pitch adjustments in semitones, labels guild chat **Guilda** and adds **F8** as a translation shortcut.
