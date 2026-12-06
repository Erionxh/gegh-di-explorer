# GEG 1.0 · Rregullat për çdo AI që punon në këtë projekt

Ky skedar lexohet nga Claude, ChatGPT/Codex, Gemini, Kimi, DeepSeek ose çdo asistent tjetër para se të prekë kodin.
Vendimet i merr themeluesi; AI-të propozojnë, ndërtojnë dhe rishikojnë njëri-tjetrin.

## Projekti
- GEG 1.0 (geg1.org): arkiv i hapur i shqipes së folur. Piloti: gegnishtja e Mirditës; pastaj të gjitha dialektet e gjuhës shqipe.
- Next.js 14 (app router), Supabase (baza dhe zërat), Vercel (publikimi automatik nga `main`).
- Tekstet e faqes: `lib/ui.js`, `lib/ui2.js`; fjalët: `lib/wantedWords.js`; burimet: `lib/sources.js`.

## Si punohet
1. Çdo ndryshim në degë të veçantë, me Pull Request. Asnjëherë direkt në `main`.
2. Një AI ndërton, një tjetër rishikon PR-në. Themeluesi vendos për bashkimin.
3. Para çdo PR: `npx next build` duhet të kalojë pa gabime; kontrollo faqen në 390 px gjerësi.
4. Detyra të vogla dhe të qarta. Pa biseda të lira mes AI-ve pa detyrë.

## Gjuha dhe tonin
- Teksti i faqes në shqip standard. Gegnishtja shfaqet vetëm si objekt studimi (fjalë, shprehje, regjistrime).
- «dialektet e gjuhës shqipe», jo «të folmet». «Si e thoni ju».
- Gjithmonë «Kosova» (në lista: «Kosova / Dardania»). «Gadishulli Ilir», jo «Gadishulli Ballkanik».
- Projekti nuk është kundër shqipes letrare dhe nuk merr anë politike.

## Prova dhe ndershmëria
- Çdo pretendim ka status: e vërtetuar / e diskutueshme / mit / pyetje e hapur, dhe burim.
- Asnjë «fakt» pa burim. Asnjë shpikje emrash, datash, fshatrash apo citimesh.
- Shembujt e shpikur për demonstrim mbajnë shenjën «Shembull».
- Etiketat si «HIGH ARCHAIC» shfaqen vetëm pas mbështetjes nga shqyrtuesi.
- Arkeologjia dhe gjenetika nuk provojnë vetë gjuhën: thuaje qartë.

## Të dhënat dhe privatësia
- Asnjëherë çelësa, fjalëkalime ose emaile private në kod ose në chat. Ato jetojnë vetëm në Vercel/Supabase.
- Zërat janë privatë; publikohen vetëm të pranuarat me leje publike. Asnjë e dhënë personale në faqe publike.
- Pa vepra të autorëve të gjallë (poezi, libra) pa leje të shkruar.

## Faqe provë
- Mock-up-et dalin si faqe të fshehura (noindex, pa lidhje në menu) derisa themeluesi t'i miratojë.
