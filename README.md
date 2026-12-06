# Mood Music: AI Vibes Engine

**Type how you feel, get a playlist that fits.**

A small Streamlit app that matches a free-text mood ("tired but hopeful", "need to focus", "post-breakup energy") to a Spotify playlist. Instead of keyword rules, it uses **sentence embeddings**: the mood you type and each playlist's description are turned into vectors with `sentence-transformers`, and the app recommends the playlist whose meaning is closest by cosine similarity.

## How it works

1. A curated set of playlists, each with a short description of its vibe
2. `SentenceTransformer('all-MiniLM-L6-v2')` encodes the playlist descriptions once (cached)
3. Your mood is encoded the same way and compared with `util.cos_sim`
4. The best match comes back as a Spotify link, with a quote from a modern artist, in a dark Spotify-inspired UI

## Run it

```bash
pip install -r requirements.txt
streamlit run mood_music.py
```

A `.devcontainer` is included, so it also opens directly in GitHub Codespaces.

## Ideas for next

- Pull live playlists from the Spotify Web API instead of a fixed list
- Return the top three matches and let users rate them to re-rank

---

[Tasnim Shairy](https://github.com/tshairy) · Python · Streamlit · sentence-transformers · NLP
