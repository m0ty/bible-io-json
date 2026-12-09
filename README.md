# bible-io-json

JSON Bible texts for Bible-IO packages, with a growing catalog of freely reusable Bible translations and editions in every language.

The goal is to track **which texts we can reuse, which we have as JSON, and which still need importing**. A file being present does not establish its license.

**Research checked: 2026-09-21.** The repository contains **19 JSON files**. This is a research snapshot, not an exhaustive worldwide list: it covers the scripture editions marked public domain in eBible’s catalog, additional open-license texts, and our existing collection. **Only editions with both Old and New Testaments and at least 66 books are included.** Larger canons are welcome. NT-only, OT-only, selected-book, and unfinished partial editions are excluded.

## What counts as free to use?

For this collection, free to use means permission to redistribute the **entire Bible**, including commercially, and to adapt it. Attribution and share-alike requirements are acceptable. A translation must also meet the **66-book minimum with both Testaments**; an open license alone is not sufficient.

| Rights | Eligible? | Conditions |
| --- | --- | --- |
| Public domain (PD) | Yes, where that status applies | Check the exact edition and territory. Modern revisions, annotations, and digitizations may have separate rights. |
| [CC0](https://creativecommons.org/publicdomain/zero/1.0/) | Yes | Public-domain dedication with fallback permissions. |
| [CC BY](https://creativecommons.org/licenses/by/4.0/) | Yes | Preserve attribution, link the license, identify changes, and record the actual license version. |
| [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/) | Yes | Attribution and change notices; distribute adaptations under the required share-alike license. |
| GPL or another open license | Review the exact grant | Record its version and satisfy applicable source-distribution and other obligations. |
| Noncommercial (NC), NoDerivatives (ND), personal-use, or quotation-only terms | Outside this open-use scope | These permissions do not grant all the uses above. |
| Unknown or conflicting terms | Pending | Find edition-specific evidence before treating the text as eligible. |

Free reading, a download button, an API subscription, or a repository’s software license is not by itself permission to redistribute the Bible text. eBible’s `Redistributable` flag alone is insufficient: it distributes texts with different restrictions. See [eBible’s distribution policy](https://ftp.ebible.org/about.php) and [public-domain explanation](https://ebible.org/publicdomain.htm).

## JSON files already in this repository

All **19 existing JSON files contain 66 books**. Their license status is tracked separately below.

**Present** means the file exists. **PD reported** records a distributor’s rights statement, not a completed audit of our file’s provenance. **Review** means the edition or rights remain unresolved. **Restricted** means the cited terms do not provide an open full-text redistribution license.

| Language | Version / edition | JSON file | Rights evidence and remaining work |
| --- | --- | --- | --- |
| Arabic | Smith-Van Dyck Arabic Bible (SVD) | Present: [arb-svd-1865](Arabic/arb-svd-1865.json) | **PD reported** — [eBible](https://ebible.org/details.php?id=arb-vd). |
| Chinese | Chinese Union Version — Traditional | Present: [zho-cuv-trad-shen](Chinese/zho-cuv-trad-shen.json) | **PD reported** — [CrossWire ChiUn](https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=ChiUn). Match the script and divine-name variant when recording provenance. |
| Chinese | New Chinese Version (NCV) | Present: [zho-ncv-trad-shen](Chinese/zho-ncv-trad-shen.json) | **Restricted** — [CrossWire ChiNCVt](https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=ChiNCVt) identifies Worldwide Bible Society copyright and permission granted to CrossWire. That is not a general redistribution grant to this project. |
| English | Bible in Basic English | Present: [eng-bbe-1965](English/eng-bbe-1965.json) | **PD reported; edition/territory review** — [eBible BBE](https://ebible.org/details.php?id=engBBE). Its PD statement does not establish worldwide status for every printing. |
| English | King James Version | Present: [eng-kjv-1769](English/eng-kjv-1769.json) | **PD with UK exception** — [KJV rights explanation](https://ebible.org/publicdomain.htm). UK Crown printing rights require separate consideration. |
| Esperanto | La Sankta Biblio — Londona eldono (1926), Esperanto (x-sistemo) | Present: [epo-londona-1926-x](Esperanto/epo-londona-1926-x.json) | **PD reported** — [eBible](https://ebible.org/details.php?id=epo). Record the x-system conversion separately from the source edition. |
| Finnish | Biblia 1776 (Finnish Church Bible) | Present: [fin-biblia-1776](Finnish/fin-biblia-1776.json) | **PD reported** — [CrossWire FinBiblia](https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=FinBiblia). |
| Finnish | Kirkkoraamattu 1992 (KR92/FB92) | Present: [fin-kr92-1992](Finnish/fin-kr92-1992.json) | **Restricted** — Kirkon keskusrahasto copyright; see [KR92 copyright information](https://www.raamattu.fi/kaannokset/raamattu-1992/tekijanoikeudet-kirkkoraamattu-1992) and the [redistribution notice](https://raamatunopetus.fi/wp-content/uploads/2020/07/Raamattu-1992.pdf). |
| French | La Bible de l'Épée — Version Marginale (2010) | Present: [fra-epee-2010-vm](French/fra-epee-2010-vm.json) | **Review** — no edition-specific open license verified. Rights in older Martin/Ostervald texts do not establish rights in this 2010 revision. |
| German | Elberfelder Bibel — Originalausgabe (1871) | Present: [deu-elberfelder-1871](German/deu-elberfelder-1871.json) | **PD reported** — [CrossWire GerElb1871](https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=GerElb1871). Keep distinct from the 1905 edition. |
| Greek | Greek Vamvas Bible (Νεόφυτος Βάμβας) | Present: [ell-vamvas-1850](Greek/ell-vamvas-1850.json) | **PD reported** — [CrossWire GreVamvas](https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=GreVamvas). |
| Korean | Korean Revised Version (KRV) — 개역한글 | Present: [kor-krv-1938](Korean/kor-krv-1938.json) | **Review edition** — [CrossWire KorRV](https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=KorRV) reports PD but describes a **1952/1961** text. Resolve our 1938 label/source mismatch. |
| Portuguese | Almeida Atualizada (AA) | Present: [por-aa](Portuguese/por-aa.json) | **Review** — AA does not identify an edition or license. [CrossWire Almeida 1911](https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=PorAlmeida1911) is a specifically identified GPL module, not proof about this file. |
| Portuguese | Almeida Corrigida Fiel (ACF) | Present: [por-acf](Portuguese/por-acf.json) | **Restricted** — SBTB [quotation terms](https://static1.squarespace.com/static/6852fb6556492d1d06b0895f/t/6925bb90c6bca40d2eb2d2d4/1764080528660/Autoriza%C3%A7%C3%A3o%2Bde%2Bcita%C3%A7%C3%A3o%2Bdo%2Btexto%2BACF.pdf) permit limited quotation; full-text reuse needs permission. |
| Portuguese | Nova Versão Internacional (NVI) — Português do Brasil | Present: [por-nvi-br](Portuguese/por-nvi-br.json) | **Restricted / exact edition review** — [Biblica permissions](https://www.biblica.com/permissions/) do not generally authorize unrestricted full-text redistribution. Any Open.Bible release needs its own matching license. |
| Romanian | Dumitru Cornilescu (VDC) — 1924, Old Orthography | Present: [ron-cornilescu-1924](Romanian/ron-cornilescu-1924.json) | **Review** — [eBible's PD entry](https://ebible.org/details.php?id=ron1924) is Cyrillic; [SBIR documents later revisions and the translator’s 1975 death](https://societateabiblica.org/proiecte/edcr/). Resolve the exact edition and territorial rights; do not transfer a PD label between editions. |
| Russian | Russian Synodal Translation (RST) — Синодальный перевод | Present: [rus-synodal-1876](Russian/rus-synodal-1876.json) | **PD reported** — [eBible](https://ebible.org/details.php?id=russyn). |
| Spanish | Reina-Valera Antigua (RVA) | Present: [spa-rva-1602](Spanish/spa-rva-1602.json) | **Review edition** — [CrossWire SpaRV](https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=SpaRV) reports PD for its **1909** edition. A reference to Valera’s 1602 revision does not date the digital text to 1602. |
| Vietnamese | Kinh Thánh — Bản Truyền Thống (1925/1934) | Present: [vie-btt-1934](Vietnamese/vie-btt-1934.json) | **PD reported** — [eBible](https://ebible.org/details.php?id=vie1934). |

## Public-domain catalog

This table covers **66 editions with at least 66 books and both Testaments**, filtered from the **111 rows labeled `public domain`** in [eBible’s translation metadata](https://ebible.org/Scriptures/translations.csv), checked on the research date above. Each source ID links to edition details and downloads. **PD means source-reported**, subject to the review notes; these are not 66 independently verified worldwide rights clearances.

**Present** links to an existing translation file; exact source provenance still needs recording. **Related** means a file exists for a related translation, but its edition, script, spelling, or canon differs or has not been matched. **Missing** means no corresponding repository JSON was found. Source IDs are not proposed repository filenames.

Coverage is the source’s reported number of books in **OT / NT / DC** (Old Testament / New Testament / deuterocanonical or apocryphal books). The minimum is **66 total books**, including all 27 NT books and an OT. Larger canons may group OT books differently, so the OT count need not be exactly 39. Counts screen candidates; verify the full book list and text completeness before importing.

| Language | Translation / edition | Source ID and downloads | OT / NT / DC | Total books | Rights / review | Repository JSON |
| --- | --- | --- | --- | --- | --- | --- |
| Arabic | Smith–Van Dyck (1865) | [arb-vd](https://ebible.org/details.php?id=arb-vd) | 39 / 27 / 0 | 66 | PD reported | Present: [arb-svd-1865](Arabic/arb-svd-1865.json) |
| Burmese | Common Language Bible | [mya](https://ebible.org/details.php?id=mya) | 39 / 27 / 0 | 66 | PD reported; identify edition and rights holder | Missing |
| Burmese | Judson Burmese Bible (1840) | [myajvb](https://ebible.org/details.php?id=myajvb) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Chin, Eastern Khumi | Asang Khongca Bible (2019) | [cekak](https://ebible.org/details.php?id=cekak) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Chin, Matu | Baibal Olcim | [hlt](https://ebible.org/details.php?id=hlt) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Chin, Matu | Baibal Olcim | [hltmcsb](https://ebible.org/details.php?id=hltmcsb) | 39 / 27 / 17 | 83 | PD reported | Missing |
| Chinese | Chinese Union Version, new punctuation, simplified | [cmn-cu89s](https://ebible.org/details.php?id=cmn-cu89s) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Chinese | Chinese Union Version, new punctuation, traditional | [cmn-cu89t](https://ebible.org/details.php?id=cmn-cu89t) | 39 / 27 / 0 | 66 | PD reported | Related: [zho-cuv-trad-shen](Chinese/zho-cuv-trad-shen.json) |
| Chinese, Mandarin | World Chinese Bible | [cmnswcb](https://ebible.org/details.php?id=cmnswcb) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Croatian | Ivan Šarić Croatian Bible | [hrv](https://ebible.org/details.php?id=hrv) | 38 / 27 / 8 | 73 | PD reported; verify edition/territorial rights | Missing |
| Czech | Bible Kralická 1613 | [ces1613](https://ebible.org/details.php?id=ces1613) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Dutch | Dutch Bible (1917 source edition) | [nld](https://ebible.org/details.php?id=nld) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Dutch | Petrus Canisius Dutch Bible (1939) | [nld1939](https://ebible.org/details.php?id=nld1939) | 38 / 27 / 8 | 73 | PD reported; verify territorial rights | Missing |
| English | American Standard Version (1901) | [eng-asv](https://ebible.org/details.php?id=eng-asv) | 39 / 27 / 0 | 66 | PD reported | Missing |
| English | American Standard Version Byzantine Text | [engasvbt](https://ebible.org/details.php?id=engasvbt) | 39 / 27 / 18 | 84 | PD reported | Missing |
| English | Berean Standard Bible | [engbsb](https://ebible.org/details.php?id=engbsb) | 39 / 27 / 0 | 66 | PD reported | Missing |
| English | Bible in Basic English | [engBBE](https://ebible.org/details.php?id=engBBE) | 39 / 27 / 0 | 66 | PD reported; edition/territory review | Present: [eng-bbe-1965](English/eng-bbe-1965.json) |
| English | Darby Translation | [engDBY](https://ebible.org/details.php?id=engDBY) | 39 / 27 / 0 | 66 | PD reported | Missing |
| English | Douay-Rheims 1899 | [engDRA](https://ebible.org/details.php?id=engDRA) | 39 / 27 / 7 | 73 | PD reported | Missing |
| English | Geneva Bible 1599 | [enggnv](https://ebible.org/details.php?id=enggnv) | 39 / 27 / 0 | 66 | PD reported | Missing |
| English | King James (Authorized) Version | [eng-kjv2006](https://ebible.org/details.php?id=eng-kjv2006) | 39 / 27 / 0 | 66 | PD; UK Crown-rights exception | Related: [eng-kjv-1769](English/eng-kjv-1769.json) |
| English | King James Version + Apocrypha | [eng-kjv](https://ebible.org/details.php?id=eng-kjv) | 39 / 27 / 14 | 80 | PD; UK Crown-rights exception | Related: [eng-kjv-1769](English/eng-kjv-1769.json) |
| English | KJV Cambridge Paragraph Bible | [engkjvcpb](https://ebible.org/details.php?id=engkjvcpb) | 39 / 27 / 14 | 80 | PD; UK Crown-rights exception | Related: [eng-kjv-1769](English/eng-kjv-1769.json) |
| English | Majority Standard Bible | [engmsb](https://ebible.org/details.php?id=engmsb) | 39 / 27 / 0 | 66 | PD reported | Missing |
| English | Noah Webster Bible | [engwebster](https://ebible.org/details.php?id=engwebster) | 39 / 27 / 0 | 66 | PD reported | Missing |
| English | Revised Version with Apocrypha (1895) | [eng-rv](https://ebible.org/details.php?id=eng-rv) | 39 / 27 / 14 | 80 | PD reported | Missing |
| English | World English Bible | [engwebp](https://ebible.org/details.php?id=engwebp) | 39 / 27 / 0 | 66 | PD reported | Missing |
| English | World English Bible (Catholic) | [eng-web-c](https://ebible.org/details.php?id=eng-web-c) | 37 / 27 / 9 | 73 | PD reported | Missing |
| English | World English Bible British Edition | [engwebpb](https://ebible.org/details.php?id=engwebpb) | 39 / 27 / 0 | 66 | PD reported | Missing |
| English | World English Bible British Edition with Deuterocanon | [eng-webbe](https://ebible.org/details.php?id=eng-webbe) | 39 / 27 / 15 | 81 | PD reported | Missing |
| English | World English Bible Classic | [eng-web](https://ebible.org/details.php?id=eng-web) | 39 / 27 / 15 | 81 | PD reported | Missing |
| English | World English Bible Updated | [engwebu](https://ebible.org/details.php?id=engwebu) | 39 / 27 / 15 | 81 | PD reported | Missing |
| English | World Messianic Bible | [engwmb](https://ebible.org/details.php?id=engwmb) | 39 / 27 / 0 | 66 | PD reported | Missing |
| English | World Messianic Bible British Edition | [engwmbb](https://ebible.org/details.php?id=engwmbb) | 39 / 27 / 0 | 66 | PD reported | Missing |
| English | Young's Literal Translation | [engylt](https://ebible.org/details.php?id=engylt) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Esperanto | Londona Biblio | [epo](https://ebible.org/details.php?id=epo) | 39 / 27 / 0 | 66 | PD reported | Related: [epo-londona-1926-x](Esperanto/epo-londona-1926-x.json) |
| French | J. N. Darby French Bible | [frajnd](https://ebible.org/details.php?id=frajnd) | 39 / 27 / 0 | 66 | PD reported | Missing |
| French | Louis Segond 1910 | [fraLSG](https://ebible.org/details.php?id=fraLSG) | 39 / 27 / 0 | 66 | PD reported | Missing |
| French | Ostervald French Bible (source edition) | [fra_fob](https://ebible.org/details.php?id=fra_fob) | 39 / 27 / 0 | 66 | PD reported | Missing |
| French | Sainte Bible libre pour le monde | [frasbl](https://ebible.org/details.php?id=frasbl) | 39 / 27 / 15 | 81 | PD reported | Missing |
| German, Standard | Lutherbibel 1912 | [deu1912](https://ebible.org/details.php?id=deu1912) | 39 / 27 / 0 | 66 | PD reported | Missing |
| German, Standard | Textbibel von Kautzsch und Weizsäcker | [deutkw](https://ebible.org/details.php?id=deutkw) | 39 / 27 / 0 | 66 | PD reported | Missing |
| German, Standard | Unrevised Elberfelder (1905) | [deuelo](https://ebible.org/details.php?id=deuelo) | 39 / 27 / 0 | 66 | PD reported | Related: [deu-elberfelder-1871](German/deu-elberfelder-1871.json) |
| Haitian | Bib La | [hat](https://ebible.org/details.php?id=hat) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Hawaiian | Baibala Hemolele | [haw1868](https://ebible.org/details.php?id=haw1868) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Hebrew | Modern Hebrew Bible (edition unspecified) | [heb](https://ebible.org/details.php?id=heb) | 39 / 27 / 0 | 66 | PD reported; identify translation/revision | Missing |
| Italian | Diodati Bibbia 1885 | [ita1885](https://ebible.org/details.php?id=ita1885) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Italian | Riveduta Bibbia 1927 | [ita1927](https://ebible.org/details.php?id=ita1927) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Japanese | Japanese Freedom Bible | [jpnm](https://ebible.org/details.php?id=jpnm) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Korean | Korean Bible (source edition) | [kor](https://ebible.org/details.php?id=kor) | 39 / 27 / 0 | 66 | PD reported; resolve edition date | Related: [kor-krv-1938](Korean/kor-krv-1938.json) |
| Kosraean | BIBLE MUTAL | [kos](https://ebible.org/details.php?id=kos) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Latin | Clementine Vulgate (1598) | [latVUC](https://ebible.org/details.php?id=latVUC) | 39 / 27 / 7 | 73 | PD reported | Missing |
| Persian | Persian Old Version | [pesOPV](https://ebible.org/details.php?id=pesOPV) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Portuguese | Bíblia Portuguesa Mundial | [porbrbsl](https://ebible.org/details.php?id=porbrbsl) | 39 / 27 / 15 | 81 | PD reported | Missing |
| Romanian | Biblia Traducerea Fidela | [ronbtf](https://ebible.org/details.php?id=ronbtf) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Romanian | Cornilescu 1924, Cyrillic script | [ron1924](https://ebible.org/details.php?id=ron1924) | 39 / 27 / 0 | 66 | PD reported; edition/territory review | Related: [ron-cornilescu-1924](Romanian/ron-cornilescu-1924.json) |
| Russian | Russian Synodal (1876) | [russyn](https://ebible.org/details.php?id=russyn) | 39 / 27 / 0 | 66 | PD reported | Present: [rus-synodal-1876](Russian/rus-synodal-1876.json) |
| Serbian | Daničić–Karadžić Serbian Bible (1868) | [srp1868](https://ebible.org/details.php?id=srp1868) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Serbian | Serbian Bible (1865) | [srp1865](https://ebible.org/details.php?id=srp1865) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Spanish | Reina-Valera (1909) | [spaRV1909](https://ebible.org/details.php?id=spaRV1909) | 39 / 27 / 0 | 66 | PD reported | Related: [spa-rva-1602](Spanish/spa-rva-1602.json) |
| Spanish | Santa Biblia libre Latinoamericano | [spabll](https://ebible.org/details.php?id=spabll) | 39 / 27 / 16 | 82 | PD reported | Missing |
| Spanish | Santa Biblia libre para el mundo | [spablm](https://ebible.org/details.php?id=spablm) | 39 / 27 / 15 | 81 | PD reported | Missing |
| Tongan | Tongan Revised West Translation | [ton](https://ebible.org/details.php?id=ton) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Ukrainian | Kulish–Puliui Ukrainian Bible (1905 source title) | [ukr1871](https://ebible.org/details.php?id=ukr1871) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Ukrainian | Біблія свободи | [ukrfb](https://ebible.org/details.php?id=ukrfb) | 39 / 27 / 0 | 66 | PD reported | Missing |
| Vietnamese | Vietnamese Traditional Bible (1934) | [vie1934](https://ebible.org/details.php?id=vie1934) | 39 / 27 / 0 | 66 | PD reported | Present: [vie-btt-1934](Vietnamese/vie-btt-1934.json) |

The WEB and World Messianic names have [trademark conditions](https://ebible.org/publicdomain.htm) even though their texts are PD. The [Berean publisher’s dedication](https://berean.bible/terms.htm) independently confirms PD status for Berean and Majority Bible texts. Review modern revisions and territorial claims before importing, particularly flagged entries.


## Open-license additions

These **17 editions contain 66 books (OT + NT)** and have explicit **CC BY-SA 4.0** text licenses in the linked sources. All are currently **Missing** as repository JSON. Preserve each edition’s copyright/attribution statement, license link, and change notices. The text grants do not automatically cover accompanying pictures, recordings, or third-party annotations.

| Language | Translation / edition | Available coverage | Total books | License evidence and source | Repository JSON |
| --- | --- | --- | --- | --- | --- |
| Assamese | Indian Revised Version (IRV) | OT + NT | 66 | [CC BY-SA 4.0 — asmfb](https://ebible.org/details.php?id=asmfb) | Missing |
| Bengali | Indian Revised Version (IRV) | OT + NT | 66 | [CC BY-SA 4.0 — benirv](https://ebible.org/details.php?id=benirv) | Missing |
| English | Free Bible Version (FBV) | OT + NT | 66 | [CC BY-SA 4.0 — engfbv](https://ebible.org/details.php?id=engfbv) | Missing |
| English | unfoldingWord Literal Text (ULT) | OT + NT; ongoing revisions | 66 | [CC BY-SA 4.0 — publisher resources](https://unfoldingword.org/for-translators/content/) | Missing |
| English | unfoldingWord Simplified Text (UST) | OT + NT; ongoing revisions | 66 | [CC BY-SA 4.0 — publisher resources](https://unfoldingword.org/for-translators/content/) | Missing |
| Gujarati | Indian Revised Version (IRV) | OT + NT | 66 | [CC BY-SA 4.0 — guj2017](https://ebible.org/details.php?id=guj2017) | Missing |
| Hindi | Indian Revised Version (IRV) | OT + NT | 66 | [CC BY-SA 4.0 — hin2017](https://ebible.org/details.php?id=hin2017) | Missing |
| Kannada | Indian Revised Version (IRV) | OT + NT | 66 | [CC BY-SA 4.0 — kanirv](https://ebible.org/details.php?id=kanirv) | Missing |
| Malayalam | Indian Revised Version (IRV) | OT + NT | 66 | [CC BY-SA 4.0 — mal](https://ebible.org/details.php?id=mal) | Missing |
| Malayalam | Malayalam 1910, contemporary orthography (2015) | OT + NT | 66 | [CC BY-SA 4.0 — mal2015](https://ebible.org/details.php?id=mal2015) | Missing |
| Marathi | Indian Revised Version (IRV) | OT + NT | 66 | [CC BY-SA 4.0 — mar](https://ebible.org/details.php?id=mar) | Missing |
| Odia (Oriya) | Indian Revised Version (IRV) | OT + NT | 66 | [CC BY-SA 4.0 — ory](https://ebible.org/details.php?id=ory) | Missing |
| Punjabi (Eastern) | Indian Revised Version (IRV) | OT + NT | 66 | [CC BY-SA 4.0 — pan](https://ebible.org/details.php?id=pan) | Missing |
| Spanish | Versión Biblia Libre | OT + NT | 66 | [CC BY-SA 4.0 — spavbl](https://ebible.org/details.php?id=spavbl) | Missing |
| Tamil | Indian Revised Version (IRV) | OT + NT | 66 | [CC BY-SA 4.0 — tam2017](https://ebible.org/details.php?id=tam2017) | Missing |
| Telugu | Indian Revised Version (IRV) | OT + NT | 66 | [CC BY-SA 4.0 — tel2017](https://ebible.org/details.php?id=tel2017) | Missing |
| Urdu | Indian Revised Version (IRV) | OT + NT | 66 | [CC BY-SA 4.0 — urd](https://ebible.org/details.php?id=urd) | Missing |

The unfoldingWord [ULT](https://git.door43.org/unfoldingWord/en_ult/raw/branch/master/manifest.yaml) and [UST](https://git.door43.org/unfoldingWord/en_ust/raw/branch/master/manifest.yaml) source manifests list all 66 Bible books; front matter is not counted. Ongoing revisions do not mean these editions are missing books.

The [Free Bible Version publisher](https://www.freebibleversion.org/) provides the complete Bible; older descriptions of an NT-only release should not be used to infer current coverage.


## Further research and additions

The worldwide catalog is still incomplete. Continue checking [eBible’s full catalog](https://ebible.org/Scriptures/), [CrossWire modules](https://www.crosswire.org/sword/modules/), [Biblica Open.Bible](https://open.bible/), and [Door43](https://git.door43.org/). Inspect each edition’s terms: none of these collections has one license covering every Bible text it hosts. Track NC/ND or permission-only texts separately from eligible open texts.

An additional edition to assess is the [Almeida 1911 GPL module](https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=PorAlmeida1911), whose precise GPL version and source obligations need recording. Its repository JSON is **Missing** as an identified edition; `por-aa` is not yet a verified Almeida 1911 match. Apply the same 66-book minimum to all further research.

For every import:

1. Confirm that the edition contains both Testaments and at least 66 books, including all 27 NT books. Verify its book list and completeness. Identify the language, script, translation, revision/year, canon, and source release. Do not merge editions merely because they share a name.
2. Record the source/download URL, rights holder, exact license and version or PD basis, territorial exceptions, required attribution, and date checked. Retain the source’s license notice with the data.
3. Resolve **Review** or **Restricted** status before counting a file as eligible. Record a source checksum or release identifier so the rights evidence is tied to the actual text.
4. Convert the permitted text to JSON, preserve its verse identifiers, and record transformations such as spelling or script conversion.
5. Update the JSON status and link. Validate against that edition’s own structure: the [current tests](Tests/test_bible_structure.py) assume the bundled KJV book/chapter inventory and need adjustment before importing larger canons or editions with different book/chapter divisions.

This README tracks research and file availability. It does not relicense texts already in the repository.
