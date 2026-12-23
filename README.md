# Dinner Spinner

Can't agree on dinner? Say what you like to eat and drink, and Dinner Spinner fills a wheel with real places near you. Then spin.

- Finds restaurants, pubs and bars around a town, ZIP code or your current location
- Claude picks the eight best fits, says why, and suggests something to order
- Works without AI too, by matching your choices to each place's cuisine
- Leaves out places listed as closed when you plan to eat
- Add your own places, and share a wheel with a link
- Installs to a phone's home screen
- "Not this one" drops a place and spins again
- Every slice has an equal chance of winning
- No build step and no dependencies

## Put it online

1. Create the repository. With the [GitHub CLI](https://cli.github.com), from this folder:

   ```sh
   git init -b main
   git add .
   git commit -m "Dinner Spinner"
   gh repo create dinner-spinner --public --source . --push
   ```

2. On GitHub, open **Settings > Pages** and set **Source** to **GitHub Actions**.
3. Open the **Actions** tab and re-run **Test and deploy** if the first run failed because Pages was off.

Your site will be at `https://YOUR-USERNAME.github.io/dinner-spinner/`. Each push to `main` runs the tests and redeploys.

## Add the keys

| Key | What it does | Where it goes |
| --- | --- | --- |
| [Geoapify](https://myprojects.geoapify.com) | Reliable restaurant search. The free plan has a daily limit. | `geoapifyKey` in `site/js/config.js` |
| [Claude API](https://platform.claude.com) | AI picks. Usage is billed to the key's owner. | The app's **Settings**, or the worker below |

The Geoapify key is visible to visitors, so restrict it to your site's address in their dashboard.

**Never commit a Claude API key.** Anyone could read it and spend your money. There are two safe ways to use one:

- **Just you:** paste it into Settings in the app. It stays in your browser until you close the tab, or longer if you tick "Remember keys on this device". All of your `github.io` project sites share browser storage, so only do that if you trust the code on all of them.
- **Everyone who visits:** run the worker, which keeps the key on a server.

### Share AI picks with visitors

The worker in `worker/` runs on [Cloudflare Workers](https://workers.cloudflare.com).

1. Set `ALLOWED_ORIGIN` in `worker/wrangler.toml` to `https://YOUR-USERNAME.github.io`.
2. Deploy it and add your key:

   ```sh
   cd worker
   npx wrangler deploy
   npx wrangler secret put ANTHROPIC_API_KEY
   ```

3. Put the address it prints in `aiProxyUrl` in `site/js/config.js`, and in the `connect-src` list at the top of `site/index.html`.

You pay for every visitor's AI picks. The worker limits each visitor to ten fills a minute, but someone determined can fake the site check, so set a monthly spend limit in the Claude Console too.

## Run it on your computer

```sh
npm start    # http://localhost:8080 (needs Python 3)
npm test     # needs Node 20 or newer
```

## How it works

| File | Job |
| --- | --- |
| `site/js/places.js` | Looks up the town and finds nearby places |
| `site/js/picker.js` | Scores places against tastes, and picks without AI |
| `site/js/ai-request.js` | The prompt and model sent to Claude |
| `site/js/ai.js` | Calls Claude and drops anything not on the real list |
| `site/js/hours.js` | Works out which places are open |
| `site/js/share.js` | Packs a wheel into a link and reads it back |
| `site/js/wheel.js` | Draws and spins the wheel |
| `site/js/app.js` | Connects it all to the page |

To change the food and drink choices, edit the lists at the top of `picker.js`.

## Privacy

There are no accounts, analytics or cookies. Your town goes to Open-Meteo, and your position (rounded to about a block) goes to the restaurant search. Claude gets your tastes and a list of place names, cuisines and distances, but not your position. Choices are saved in your browser. A shared link contains the places on that wheel, including their addresses, but not your location.

## Good to know

- Place data comes from OpenStreetMap. Volunteers maintain it, so small towns can have gaps and hours can be out of date. It has no ratings or prices.
- Many places have no hours listed. Those can still land on the wheel, marked "Not listed". Holiday hours aren't checked.
- AI order ideas are typical of the cuisine. They aren't read from a menu.
- "Skip these" is a preference filter, not allergy protection.
- Without a Geoapify key, the app uses a free community server, [overpass.private.coffee](https://overpass.private.coffee), that is sometimes down.
- Town lookup uses [Open-Meteo](https://open-meteo.com/en/terms), which is free for non-commercial use only. If you make money from the app, get their paid plan or use another geocoder. Keep the credits in the footer either way.

## License

MIT. The fonts in `site/fonts` have their own open licenses, included there.
