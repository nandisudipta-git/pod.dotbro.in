# pod.BRO

A private one-to-one video session from .BRO, at https://pod.dotbro.in.

The host opens the site, taps **Start a session** and sends the link (for example `https://pod.dotbro.in/?s=k7x2qp`, or a readable code like `?s=srv`) to one guest. The guest opens it, allows camera and mic, and joins. There's no app, no login and no accounts. Each room holds two people. A third visitor sees "This session is full".

Video and audio travel peer-to-peer over WebRTC. Supabase Realtime is used only for the handshake: a broadcast channel `pod:<code>` carries the signaling, and presence shows who is in the room. Nothing goes into a database. Each person can record their own camera and mic, and the file stays on their device until they save it.

## Files

- `index.html` is the whole app: markup, styles and script in one file. All settings are in the **CONFIG** block at the top of the script.
- `CNAME` contains `pod.dotbro.in` for GitHub Pages.

## TURN (important for Indian mobile networks)

Two Wi-Fi or broadband users usually connect directly with STUN alone. Mobile networks in India (Jio, Airtel and others using carrier-grade NAT) often block direct connections. Without a TURN relay, those calls get stuck on "Connecting…". Add TURN before sharing links widely.

**Option A, Metered (simplest for a static site).** Create a TURN app at metered.ca. Copy the static username and credential into `TURN_SERVERS` in CONFIG, or set `TURN_CREDENTIALS_URL` to Metered's credentials endpoint (`https://YOURAPP.metered.live/api/v1/turn/credentials?apiKey=...`). The app fetches it once per join and accepts either an array of ICE servers or `{ iceServers: [...] }`.

**Option B, Cloudflare Calls TURN.** Cloudflare issues short-lived credentials generated from a TURN key and API token. Don't put the API token in this page. Either run a tiny Worker that returns `{ iceServers: [...] }` and point `TURN_CREDENTIALS_URL` at it, or paste generated credentials into `TURN_SERVERS` and rotate them before they expire.

The shape of each entry is shown in a comment inside CONFIG.

## Supabase

The publishable key in CONFIG is meant for browsers. The only requirement is that Realtime allows public channels. Check under Project Settings → Realtime and make sure "Allow public access" isn't switched off (it is on by default). No tables or policies are needed.

## Deploy (GitHub Pages)

1. Create a repo for this subdomain (for example `pod.dotbro.in`) and push `index.html`, `CNAME` and `README.md` to `main`.
2. In the repo, go to Settings → Pages → Source and choose "Deploy from a branch", then `main` / root.
3. At your DNS provider, add a `CNAME` record: `pod` → `<your-github-username>.github.io`.
4. Back in Settings → Pages, wait for the DNS check, then tick **Enforce HTTPS**. Camera and mic only work over HTTPS.
5. Test with two real phones on mobile data, one on Jio or Airtel if possible.

## Testing locally

Serve the folder (`python3 -m http.server 8765`) and open `http://localhost:8765/?local=1` in two tabs of the same browser. With `&local=1`, signaling runs over the browser's BroadcastChannel instead of Supabase, so it's for testing only. `&debug=1` turns on console logs with the normal Supabase transport.

## Screen sharing

On a computer, the **Share** button sends your screen to the other person in place of your camera. Phones cannot share their screen from a browser, so the button is hidden there. Your own recording still captures your camera and mic.
