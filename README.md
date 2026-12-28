# HTM Voicepack pro WoW Forever

Chceš při hraní slyšet, co píše parta? **HTM Voicepack** přidává k addonu [Hráči taky mluví](https://github.com/HERESCZ/Hraci-mluvi-taky-WoW-Forever-addon) 18 českých hlasů, 47 anglických profilů a překlad chatu mezi češtinou a angličtinou. Čtení i překlad běží přímo na počítači. Hlas může odpovídat rase a pohlaví mluvčího.

**Stav projektu**  
Voicepack 2.0.40 a addon 2.0.39 jsou v interním testu. Veřejný instalátor zatím není k dispozici. Samotný addon umí využít i systémové hlasy.

## Jak začít po vydání

1. **Zavři WoW.** V CurseForge vyber WoW Forever a nainstaluj addon **HTM – Players Speak Too**. Pro ruční instalaci patří složka `HraciTakyMluvi` přímo do `_forever_\Interface\AddOns\`.
2. **Stáhni hlasový balíček** pro Windows x64 z [Releases](https://github.com/HERESCZ/HTM-Voicepack/releases). Vyber `HTM-Instalace-<verze>.exe`. Archivy „Source code“ jsou pro vývojáře. Připrav si 8 GB volného místa na systémovém disku a 3 GB v cílovém umístění.
3. **Zkontroluj vydavatele a kontrolní součet** uvedený u vydání. Pokud Windows instalaci zablokují nebo chybí očekávaný podpis, instalaci zruš. Nevypínej ochranu systému a nepřidávej ručně žádné certifikáty.
4. **Spusť instalační program** a zvol **Instalovat**. Ponech výchozí složku, případně vyber vlastní složku na místním pevném disku NTFS. Hlasový balíček instaluj mimo herní AddOns. Windows ho zpřístupní hře automaticky.
5. **Spusť WoW** a v chatu vyzkoušej `/htm test cz` a `/htm test en`. Přes `/htm rasy` ověříš dostupné hlasy a v `/htm chaty` vybereš čtené kanály.

## Nastavení hlasu

V `/htm hlas` vyber postavu a přehraj ukázku. Nula zachová původní znění. Výšku lze posunout až o čtyři půltóny nahoru i dolů. Samostatně lze měnit basy, zřetelnost, sílu stylizace a dozvuk. Záporný dozvuk tlumí tiché doznění, kladný přidává prostor. Oblíbené nastavení si ulož jako preset. Celkovou hlasitost upravíš v `/htm` na kartě **Cteni**.

## Překlad chatu

- **Z angličtiny do češtiny** otevři `/htm` → **Preklad** a zaškrtni **Prekladat prichozi zpravy do cestiny**.
- **Z češtiny do angličtiny** napiš zprávu do běžného chatu. Stiskni **Shift+Enter** nebo **F8**. Překlad přepíše schránku. Po potvrzení vlož text pomocí **Ctrl+V**, zkontroluj kanál i překlad a odešli **Enterem**. Samostatné pole otevřeš přes `/htm en`.

HTM zprávy samo neodesílá. Překladač kombinuje místní jazykové modely s hráčským slovníkem a pravidly pro význam slov ve větě. Například „staff“ u kořisti znamená hůl, zatímco „hotel staff“ je hotelový personál. U slangu a velmi krátkých zpráv může význam odhadnout chybně.

## Aktualizace a řešení potíží

- **Addon** aktualizuj přes CurseForge. **Voicepack s překladačem** aktualizuj novým instalátorem při zavřené hře. Rozpoznanou instalaci HTM najde podle údajů ve Windows a nahradí ji v původním umístění. Předem nic nemaž.
- **Chybí hlasy?** Úplně zavři WoW. Spusť stejnou verzi instalátoru a vyber **Ověřit hlasy**. V případě potřeby použij **Opravit balíček**. Potom znovu spusť hru.
- **Chybí Visual C++?** Nainstaluj [aktuální Visual C++ v14 x64 od Microsoftu](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) a instalaci zopakuj.
- **Odinstalace** je dostupná ve Windows v seznamu nainstalovaných aplikací. Odebrání hlasů ponechá addon i nastavení postav.

## Jak to funguje

Addon předává zvolený text hlasům dostupným ve hře přes rozhraní Windows SAPI. Windows nabízejí 36 položek pro devět ras, dvě pohlaví a dva jazyky. Některé anglické položky mají více profilů. Převod textu na řeč zajišťuje Piper VITS s ONNX Runtime. Překlad používá lokální OPUS-MT a CTranslate2. Složku s modely nemusíš ve hře hledat ani ručně nastavovat.

## Soukromí a licence

Při hraní se vybrané zprávy zpracovávají místně. Před streamem si zkontroluj čtené kanály, šeptání i titulky. Schránka může obsahovat soukromé zprávy.

Kód HTM pro hlasy a instalátor používá GPL-3.0-or-later, samostatný překladač licenci MIT. Základem češtiny je [Kasandra od Ondřeje Šimka](https://huggingface.co/ondrazarici/Cassandra-Kasandra-piper-cz), angličtina vychází z [LibriTTS-R](https://www.openslr.org/141/). Původní materiály pod [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) si zachovávají své podmínky. HTM upravuje váhy, přednes a časování jednotlivých hlasů. Výsledné modely mají vlastní oznámení o právech v `licenses/MODEL-CHANGES.txt`. Převzaté knihovny, slovníky a další části se řídí vlastními licencemi.

Projekt je nezávislý a není přidružen ke společnosti Blizzard Entertainment.
