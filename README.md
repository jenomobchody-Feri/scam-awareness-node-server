# scam-awareness-node-server

**Version 0.1.0** | Written for a real page, kept deliberately small.

Scammers borrow photos of real people. A quick reverse face search is one of the cheapest checks you can make.

### In this version

- Express server with the face search widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- EJS templates
- Per-route widget choice
- Docker file

### Run

1. `npm install`
2. `FACESEEK_REF=YOURCODE npm start` (or copy `.env.example` and export the variables).

```bash
FACESEEK_REF=YOURCODE npm start
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
