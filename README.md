# 78 E Loka traveller app

The traveller side of 78 E Loka (first called RainPlan), which connects travellers with locals for real experiences, starting in Goa.

![The app's home screen](docs/tourist-app-home.png)

## Status

An early version. The app opens on a sign-up screen where people join as an explorer or a host and carry on over WhatsApp. The repo also has sample experiences and parts for browsing them, including a weather banner and host profiles, but `App.tsx` doesn't show those yet. There is no server.

## Stack

Expo 54, React Native and TypeScript. Runs on Android, iOS and the web.

## Run it

```bash
npm install
npm start        # scan the code with Expo Go
npm run web      # or open it in a browser
```

## Where things are

- `App.tsx`: the current screen.
- `src/data/experiencesData.ts`: sample experiences and hosts.
- `src/utils/whatsapp.ts`: WhatsApp number and messages.

## Related repos

[rainplan](https://github.com/atreyakamat/rainplan) is the landing page and [rainplan-host](https://github.com/atreyakamat/rainplan-host) is the host app.
