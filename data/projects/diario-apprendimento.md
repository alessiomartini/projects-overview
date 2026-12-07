---
title: "Diario dell'apprendimento"
status: idea
kind: self-study
summary: "Tenere traccia, in modo automatico o quasi, di cosa imparo (video didattici, PDF letti, conversazioni con i chatbot) e trasformarlo in ripasso attivo: spiegare con parole mie, trovare le lacune, ripetere nel tempo."
tags: [studio, ripetizione-spaziata, automazione, privato]
---

## Idea

Tre passi: **raccolta** → **materiale** → **consolidamento**.

1. **Raccolta (semi-automatica)**: una playlist YouTube dedicata letta con yt-dlp (la cronologia di YouTube non e' accessibile via API), i PDF della cartella Studio, gli export di cronologia di Google/Gemini (Takeout) e di Claude.
2. **Materiale**: trascrizioni con `yt-transcripts`, testo dei PDF, conversazioni; un file per fonte, con data.
3. **Consolidamento**: prima ricordo e spiego io, poi il confronto con la fonte mostra lacune ed errori; le lacune diventano schede da ripetere (in Radici o Anki).

## Metodo (evidenza)

- Retrieval practice e ripetizione spaziata: utilita' piu' alta in Dunlosky et al. 2013; testing effect (Rowland 2014, Adesope et al. 2017).
- Spiegare con parole proprie (self-explanation): utilita' moderata in Dunlosky et al. 2013.
- Riassunti fatti da altri e rilettura: utilita' bassa, quindi niente riassunti pronti come prodotto principale.

## Rapporto con gli altri progetti

- Separato da **Radici**, che resta un metodo/sito generico usabile da chiunque; questo e' personale e privato (cronologie).
- Usa **yt-transcripts** per i video; i suoi esiti (schede) vanno in Radici o Anki; il registro giornaliero puo' essere una fonte di Life Log.
