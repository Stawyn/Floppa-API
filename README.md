![Floppa API · Python and Flask integrations for WhatsApp](.github/readme/floppa.svg)

**[Try the offline demo](https://github.com/Stawyn/Stawyn/tree/main/examples/floppa-lastfm)** &nbsp; · &nbsp; [Browse routes](app/routes/) &nbsp; · &nbsp; [Explore services](app/services/)

Floppa is a WhatsApp bot. I built its **Flask API** so the bot can ask a short question like *“What am I listening to?”* and get structured data back, ready for a chat reply.

## One message, end to end

1. A listener links a Last.fm profile to their WhatsApp account.
2. The bot forwards a music request. The [Last.fm route](app/routes/lastfm.py) resolves the linked profile.
3. The [music service](app/services/lastfm.py) looks up the track and listening data.
4. The API sends JSON back to the bot, which formats the reply.

> **Sample reply from the demo**  
> Now playing **Night Drive** by **Demo Artist**  
> *City Lights* · 12 plays

## Explore the integrations

| Area | What the bot can request |
| :--- | :--- |
| [Last.fm](app/routes/lastfm.py) | Recent tracks, top artists, albums and play counts |
| [Game alerts](app/routes/alerts.py) | Free game offers and previews for a group chat |
| [AI chat](app/routes/ai.py) | Conversation and text responses from external providers |
| [Media](app/routes/downloads.py) | Media links the bot can use in a reply |

## Test the music flow

The [standalone example](https://github.com/Stawyn/Stawyn/tree/main/examples/floppa-lastfm) uses sample data and Python’s standard library. You can compare a successful lookup with two common failures and run six automated checks. The full Flask application depends on external services and configuration.

<details>
<summary><strong>Em português</strong></summary>

Desenvolvi esta API em **Python e Flask** para um bot de WhatsApp. Ela associa cada conta ao perfil do Last.fm, consulta o histórico musical e devolve os dados em JSON. Também reúne alertas de jogos gratuitos, respostas de IA e recursos de mídia.

A [demonstração local](https://github.com/Stawyn/Stawyn/tree/main/examples/floppa-lastfm) usa dados fictícios e não exige uma conta do WhatsApp ou do Last.fm.

</details>

---

[João Victor Brandini](https://github.com/Stawyn) · [LinkedIn](https://www.linkedin.com/in/joaovictorbrandini/)
