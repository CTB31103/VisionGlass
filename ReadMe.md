Vision Auto Glass

Database: Mongo
Desc:
Data is stored under path `/System/Volumes/Data/data/db`
Start Command:

- `brew services start mongodb-community` || `mongod`

Stop Command:

- `brew services stop mongodb-community`

Google Cloud ReCaptcha
<https://console.cloud.google.com/security/recaptcha/keys>
enabled: reCAPTCHA Enterprise API
from <https://www.npmjs.com/package/react-google-recaptcha>

Run from ngrok
ngrok http 5173 --host-header=localhost:5173

Moving env file from local machine to server with Tailscale:
Download Tailscale onto both machines and connect to single tailscale account
scp <<PATH_TO_FOLDER>>/.env server@<<TAILSCALE_MACHINE_NAME>>:/Users/server/Programming/VisionGlass/.env
Ex with my Macbook:
scp /Users/ctb/Programming/VisionAutoGlass/.env server@server-visionglass:/Users/server/Programming/VisionGlass/.env

IONOS & Cloudflare Domain Registration:
Create same domain name with ionos and cloudflare account
set ionos name servers to be given cloudflare name servers
ionos domain guard does not work with cloudflare avoid purchase
setup a cloudflare tunnel and replace env file cloudflare tunnel id and token with created tunnel's id and token
in cloudflare tunnel add two routes one pointing to UI (prod-ui:8080) and one pointing to the api prefixed with "api" (prod-server:3030)
replace env file domain name with choosen domain name
transfer ionos dns settings to cloudflare manually including
CNAME autodisover (proxied)
CNAME \_dmark (proxied)
CNAME \_domainconnect (proxied)
CNAME <<DOMAIN_NAME>> <<TUNNEL_ID>>.cfargotunnel.com (proxied)
MX mx00.ionos (priority 3)
MX mx01.ionos (priority 3)
TXT v=spf...
