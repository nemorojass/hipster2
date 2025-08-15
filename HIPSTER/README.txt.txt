HIPSTER Setup Instructions:

1) Update play.html:
   - Replace YOUR_SPOTIFY_CLIENT_ID with your Spotify Client ID.
   - Replace YOUR_VERCEL_REDIRECT_URI with your deployed Vercel URL + /callback.

Example:
   const clientId = "abc123456def789";
   const redirectUri = "https://hipster.vercel.app/callback";

2) Deploy:
   - Upload both play.html and index.html to Vercel.
   - Make sure your redirect URI in Spotify Dashboard matches exactly.

3) Create QR Codes:
   - Use a free QR generator.
   - Each QR points to: https://hipster.vercel.app/play.html?song=SPOTIFY_TRACK_ID
   - Example: https://hipster.vercel.app/play.html?song=3n3Ppam7vgaVa1iaRUc9Lp

4) First-time users:
   - They must log in with Spotify and approve permissions.
   - After that, scanning QR codes plays songs instantly.
